---
title: 'RPC on Lambda: tRPC, Foobara, and the harness that makes it work'
description: 'Why procedure-shaped APIs fit Lambda so well, why they fall apart without a local harness, and how I would build one in Ruby with Foobara, Floci and the CDK.'
pubDate: 'Nov 28 2026'
---

There is a style of serverless backend I keep coming back to. Instead of designing REST resources and mapping them onto API Gateway routes, you expose **procedures**: named, typed operations like `Posts.CreatePost` or `examSitting.submit`. The contract is the function signature, not the URL. On Lambda that turns into something pleasingly small: a handful of functions, each owning a bounded set of procedures, behind one API.

I've now built or worked on this shape three times, in two languages:

- a TypeScript **tRPC** backend at a consultancy client, split one Lambda per router;
- **PencilsDown**, my 11+ exam platform, also tRPC, and the most complete local harness I've built;
- **bookface-rpc**, a small social app rebuilt on **Foobara** in Ruby, one domain per Lambda, with the deployment *derived* from the framework's manifest.

This post is about what they taught me. The short version: **RPC on Lambda is a great architecture whose value you only get if you can run it on your laptop.** Without a local harness you keep the costs and lose the point.

## What "RPC Lambda" means

```mermaid
graph LR
    Client["Client<br/><i>typed SDK</i>"]
    GW["API Gateway<br/>/rpc/{Group}/*"]
    A["Lambda: Posts<br/>CreatePost, ListPosts, …"]
    B["Lambda: Comments<br/>CreateComment, ListThread, …"]
    C["Lambda: Profiles<br/>GetProfile, UpdateProfile"]
    DB[("DynamoDB")]
    Client --> GW
    GW --> A --> DB
    GW --> B --> DB
    GW --> C --> DB
```

Three properties make it worth doing:

1. **The contract is code.** Inputs and outputs are declared once, in the language the server is written in, and the client gets them for free. That's inference in tRPC's case and a manifest in Foobara's. No hand-written OpenAPI to drift.
2. **The unit of deployment is a group of procedures, not a route.** One function per router or domain keeps bundles small, cold starts short, and IAM tight. The function that signs S3 upload URLs never needs to read a post.
3. **Routing is trivial.** One proxy route per group (`/rpc/Posts/{proxy+}`), and the function dispatches on the procedure name. You aren't maintaining fifty API Gateway resources.

What you give up is mostly HTTP semantics. Everything is a `POST` (or a `GET` with the input in a query string), so CDN caching and conditional requests take deliberate work. For an application behind a login, that's rarely what you were going to optimise anyway.

## tRPC, at a client

The first time I worked on this architecture was a tRPC backend at a consultancy client. On paper it was exactly the shape above: **one Lambda per tRPC router**, behind **API Gateway REST (v1)**, each function confined to a small, explicit set of procedures.

That confinement is the thing I liked most, and it pays for itself in a way that's easy to overlook: **the AWS Free Tier**. Lambda's free allowance doesn't expire, at 1M requests and 400,000 GB-seconds a month. A small function with a small bundle can run at 128–256 MB, and at 128 MB that's about 3.2 million seconds of compute before you pay anything. Many small, tightly scoped functions go a very long way.

(One caveat, because it bites people: API Gateway REST's free 1M calls a month lasts only for the **first twelve months**. After that REST APIs list at roughly $3.50 per million requests against roughly $1.00 for HTTP APIs. That's one of the reasons I'd now default to HTTP APIs; more on that below.)

The architecture was right. What let it down was how the team worked with it.

**There was no local harness.** No way to run a router on your machine against something that behaved like DynamoDB, no way to call one service from another without deploying both. So local testing was, in practice, shunned. To try a change you pushed it, waited for CI, and tried it on a **shared staging environment**. That loop could take a long time, and because staging was shared, your test data was everyone's test data.

The second problem compounded the first: **service-to-service communication was barely documented.** tRPC's type inference is wonderful *inside* a monorepo, where the client imports `typeof appRouter`. Across a service boundary, where one backend calls another backend's router, there is no published artefact to read. The answer to "what does this procedure take and return?" was to go and read another team's source.

That's the sense in which tRPC wasn't used to its fullest. Its whole value proposition is a tight edit → call → see-the-type-error loop. Put CI and a shared staging stack in the middle of that loop and you've kept the framework's constraints while discarding its payoff.

## PencilsDown: the same idea, with a harness

[PencilsDown](https://www.pencilsdown.co.uk) is my own 11+ examination platform, and it's tRPC too. I built it partly to answer the question the client left me with: what does this look like when the local loop is a first-class citizen?

It runs fully offline. `pnpm harness:up` starts a Docker Compose stack, and nothing needs an AWS account:

| AWS service | Local stand-in |
|---|---|
| API Gateway + tRPC Lambda | The same router on tRPC's standalone HTTP adapter |
| DynamoDB | DynamoDB Local, one per stack: dev, test, a "factory" stack for automated work, and a review stack |
| Cognito | A user pool in **Floci**, with the real pre-token-generation Lambda running as its trigger |
| S3 | Floci, buckets per stack |
| SES | Mailpit |
| EventBridge Scheduler | `pnpm jobs:run <job> --at <iso>`; jobs take an injectable clock |
| Stripe, Polly, the Anthropic API | Fakes behind the same interfaces |

[Floci](https://github.com/floci-io/floci) deserves an introduction. It's a free, MIT-licensed local AWS emulator, a drop-in replacement for LocalStack, which matters now that LocalStack's community edition has been sunset. It speaks the AWS APIs on one port and runs Lambda functions in real Docker containers using AWS's own runtime images. In PencilsDown it hosts the Cognito pool, so local sign-in goes through a real (emulated) user pool and the *real* trigger code, not a mocked JWT.

One judgement call from that table: I kept **DynamoDB Local over Floci's DynamoDB**, for fidelity. It's AWS's own emulator. An emulator is a model of the service, and where the vendor ships one, I use it.

The testing tiers follow from the harness:

1. **In-process.** Procedures, repositories and Lambda handlers called directly, against DynamoDB Local. Every change.
2. **Browser end-to-end.** Playwright journeys against the factory stack, running locally. Every change that touches the web app.
3. **Staging smoke.** Sign-in, claims, roles, a write and its audit entry, after each deploy.

Staging is the *third* tier, not the first. That ordering is the whole difference from the client.

### Where PencilsDown diverges, and what I'd change

Deployed, PencilsDown is *not* split per router. It's **one tRPC Lambda serving the whole `appRouter`**: 22 sub-routers (`examSitting`, `examAccess`, `tutorResults`, `dataRights` and so on) in a single 512 MB function, behind an **API Gateway HTTP API** with a Cognito JWT authoriser on `/trpc/{proxy+}`. Webhooks, scheduled jobs, queue consumers and the Cognito trigger are separate Lambdas, but every procedure shares one function.

It's cheap, and API Gateway, Lambda and the scheduler together come to under a dollar a month at launch volumes. But it gives up the properties I said I wanted. Every procedure shares one IAM role, so the data-rights code can do anything the exam-sitting code can. Every cold start pays for the whole router's bundle. And one router's memory or timeout needs set everyone's.

The interesting part is that the stack *already* contains the routing trick a split needs. Some procedures must be callable signed out (registration, the free sample paper), but a JWT authoriser is all-or-nothing. So the CDK adds an **exact route per public procedure, with no authoriser**, and lets API Gateway's most-specific-match rule do the rest:

```typescript
// The procedures a signed-out visitor calls: one exact route each, with no
// authoriser. API Gateway picks the most specific route, so every other path,
// a batched one included, still meets the authoriser.
const publicRoutes = PUBLIC_PROCEDURES.map(({ path: procedure, kind }) => {
  const method = kind === 'query' ? apigw.HttpMethod.GET : apigw.HttpMethod.POST;
  const [route] = api.addRoutes({ path: `/trpc/${procedure}`, methods: [method], integration });
  return { key: `${method} /trpc/${procedure}`, route };
});
```

Each public route also gets its own throttle (10 requests a second, burst 20) with no WAF involved. Splitting per router is the same move with a different integration on each prefix: `/trpc/examSitting.{proxy+}` goes to its own function, and so on. It's the natural next step for PencilsDown, and it's exactly what the Foobara version below does from the start.

(My CRM, another app I'm working on, uses the same tRPC-on-Lambda pattern and runs its own Floci next door. That's why PencilsDown's Floci listens on 4567.)

## Foobara: the same architecture, in Ruby

tRPC's weakness at the client was the service boundary: types that exist only inside a TypeScript compiler, and nothing published for anyone else to read. [Foobara](https://github.com/foobara/foobara) is a Ruby framework whose central idea answers that directly. Everything is a **command** with declared inputs, result and possible errors. Commands are grouped into **domains**. And the whole thing is **discoverable**: a connector serves a machine-readable **manifest** describing every command it exposes.

A command looks like this:

```ruby
module Posts
  foobara_domain!

  class GetPost < Foobara::Command
    inputs do
      id :string, :required
    end
    result PostModel
    possible_error :not_found, context: { id: :string }

    def execute
      record = Post.find(id)
      Present.post(record, Shared::Viewer.current)
    rescue Dynamoid::Errors::RecordNotFound
      add_runtime_error :not_found, "No such post", id:
    end
  end
end
```

The mapping onto tRPC is close:

| tRPC | Foobara |
|---|---|
| procedure | command |
| router | domain |
| Zod input schema | `inputs do … end` |
| inferred output type | `result`, which is *validated* at runtime too |
| `TRPCError` codes | `possible_error`, declared and published |
| `typeof appRouter` (compile time, TS only) | `GET /manifest` (runtime, any language) |

That last row is the one that matters. The manifest is a document, not a type. Another service, in any language, can fetch it and know exactly what it may call. Foobara's own generator turns it into a typed TypeScript SDK; bookface's React UI runs entirely on the 175 generated files.

### bookface-rpc

To find out whether this holds up on Lambda, I rebuilt a small social app called bookface (posts, comments, reactions, profiles, image uploads) as five Foobara domains with 14 commands, deployed **one Lambda per domain**:

```
comments   /run/Comments/{proxy+}    4 commands   public 1
posts      /run/Posts/{proxy+}       5 commands   public 2
profiles   /run/Profiles/{proxy+}    2 commands   public 0
reactions  /run/Reactions/{proxy+}   2 commands   public 1
uploads    /run/Uploads/{proxy+}     1 command    public 0
authorizer                           0 commands
```

The headline finding was that **the manifest is a good deployment IR** (intermediate representation). Almost everything a deployment needs is already in it:

| Deployment needs | Manifest field |
|---|---|
| Unit identity and grouping | `domain`, `organization` |
| The route | `scoped_full_path` |
| Which commands are public | `requires_authentication` |
| What a per-command unit must contain | `depends_on` |
| Client generation | `inputs_type`, `result_type`, `possible_errors` |

`requires_authentication` is the quiet win. In PencilsDown, `PUBLIC_PROCEDURES` is a list in infrastructure code that has to agree with what the procedures enforce. In bookface the public routes are *derived* from the one place a command is connected, so the two cannot disagree.

The packaged units are subsets *by construction*. Each unit's generated handler connects only its own domain's commands, so a request for another domain's command doesn't need refusing. It was never registered, so it 404s:

```ruby
# Generated by foobara-aws for unit "posts". Do not edit.
require_relative "vendor/bundle/bundler/setup"   # standalone: no Bundler runtime at boot
require "foobara/aws/handler"
require_relative "config/boot"
require "foobara/rack_connector"

PUBLIC_COMMANDS = ["Posts::GetPost", "Posts::ListPosts"].freeze

CONNECTOR = Foobara::CommandConnectors::Http::Rack.new(
  authenticator: -> { Foobara::AWS.current_caller }
)

["Posts::CreatePost", "Posts::DestroyPost", "Posts::GetPost",
 "Posts::ListPosts", "Posts::UpdatePost"].each do |name|
  CONNECTOR.connect(Object.const_get(name),
                    requires_authentication: !PUBLIC_COMMANDS.include?(name))
end

HANDLER = Foobara::AWS::Handler.new(CONNECTOR, dev_identity: ENV["FOOBARA_DEV_IDENTITY"] == "1")

def handle(event:, context:) = HANDLER.call(event, context)
```

The numbers, measured:

- **Cold start is about 2 seconds**, against 7–12 seconds for the Rails monolith bookface replaced. That's not a like-for-like framework comparison. It comes from no Rails, a bundle holding only one domain's gems, and `bundle install --standalone` so Bundler itself never loads.
- **Per-unit gem slicing works.** Units that never touch S3 are 35 MB; those that do are 43 MB. The authoriser, which runs on *every* request, is 660 KB.
- **Most of the remaining 2 seconds is Foobara's own load.** That's the argument for domains, not commands, as the unit: splitting further divides the work but not that constant.

Commands that need more can say so. `DestroyPost` fans out across a comment tree, so it declares `aws_lambda vcpu: 1, timeout: 60`. That travels through the manifest onto its function, which ends up at 1769 MB and 60 seconds while everything else gets 1024 MB and 10 seconds.

All of the deployment machinery turned out to be application-agnostic, so it's now a gem, [foobara-aws](https://github.com/omarqureshi/foobara-aws): a plan derived from the manifest, a packager producing one artefact per unit, a CDK construct, and the runtime handler and authoriser.

### Optional identity, two ways

Both apps hit the same problem from opposite directions, which makes for a nice comparison. Some procedures are **public but viewer-aware**. Bookface's `ListPosts` is readable signed out, but when you *are* signed in it has to mark your own posts as editable.

An API Gateway v2 JWT authoriser can't express "verify if present": it rejects a request with no token, and a route without one receives no claims at all. PencilsDown sidesteps that with exact unauthenticated routes for procedures that never need a caller. Bookface needed the caller *and* the public access, so it uses a **Lambda authoriser** that treats a missing or invalid token as anonymous rather than refusing.

Foobara itself has a gap here. It only runs the authenticator for commands declaring `requires_authentication`, so a public command can never learn who is calling. The fix is about four lines in `Request#authenticate` (always run the authenticator, enforce only when asked), and it's backward compatible; I verified it by monkey-patching exactly that change against bookface. Until something like it lands upstream, bookface carries the caller in a thread-local.

## The harness ladder for an RPC Lambda app

Here's how I'd structure the local side of an app like this, rung by rung, cheapest first:

```mermaid
graph TD
    R1["1. In-process<br/>commands and procedures called directly<br/><i>DynamoDB Local</i>"]
    R2["2. One process, real HTTP<br/>every domain on one connector<br/><i>Rack / tRPC standalone adapter</i>"]
    R3["3. Packaged artefacts<br/>each unit invoked in the Lambda runtime image"]
    R4["4. Emulated AWS<br/>the real CDK stack, deployed to Floci"]
    R5["5. Real AWS<br/>staging, plus a post-deploy contract check"]
    R1 --> R2 --> R3 --> R4 --> R5
```

Bookface has rungs 1, 2, 3 and 5 today. Locally, `script/dev.sh up` starts DynamoDB Local, creates the tables and serves **all five domains on one Rack connector** at `:9292`. With no API Gateway and so no authoriser, identity comes from dev headers that the deployed units ignore. Twenty-seven Cucumber scenarios drive a real browser against it.

And then the first deploy found **eight defects the green suite had missed**:

| # | Defect | Symptom |
|---|---|---|
| 1 | Authoriser declared an `identity_source` | Every anonymous caller got a 401; the Lambda was never invoked |
| 2 | CloudFront `error_responses` are distribution-wide | The API's 403 came back as a 200 serving `index.html` |
| 3 | Tables built with no GSIs | The feed returned 500s: the query on its GSI was refused |
| 4 | CDK omits index ARNs unless a table declares an index | Same failure, one layer down |
| 5 | `dynamodb:ListTables` never granted | Every write returned 500: Dynamoid probes for the table first |
| 6 | S3 presigning and delete never implemented | `NotImplementedError` |
| 7 | `require` inside an argument expression | `uninitialized constant Aws::S3` |
| 8 | Ruby 4.0 ships no XML library as a default gem | The unit booted, then died on its first S3 call |

Every one of them lives in a seam the local loop doesn't have: real S3 instead of an in-process stub, verified claims instead of dev headers, API Gateway, CloudFront, IAM, and tables created by the CDK rather than by the app's own `Dynamoid.create_table`. That last one is the subtle one. The suite passed *because* it built its tables from the same models the stack was failing to restate. A test can only catch drift between two things it actually compares.

Some of these are now caught without any emulator:

- **Rung 3**, invoking one real command per packaged unit (not just booting it), catches 6, 7 and 8 before deploying.
- **Asserting the synthesised template**, for example "does the authoriser declare an identity source? do the tables declare their models' indexes?", catches 1, 2 and 3 with no AWS at all.
- **A post-deploy contract check**, `Foobara::AWS::Check`, is driven by the plan, so it knows which commands should be public without being told. It runs 48 checks in seconds. Replaying defects 1 and 2 through it fails 44 of them.

### Rung 4: Floci

What's left is the rung bookface doesn't have yet and PencilsDown only partly has: **deploying the actual CDK stack to an emulator**, so the topology (API Gateway routes, Lambda functions in their real runtime images, DynamoDB tables with the indexes *the stack* declares, S3 buckets and SQS queues) exists locally exactly as synthesised.

The appeal is that it changes what's being compared. The app's tests would run against tables the *infrastructure* created, so defect 3 can't hide. Units would talk to emulated S3 rather than a stub, so 6–8 surface on the first call. Point the same contract check at the Floci endpoint and you have a deploy rehearsal on every change, with no account and nothing shared.

The plan for bookface is:

1. Add Floci to `compose.yaml` beside DynamoDB Local (port 4566, the Docker socket mounted so Lambda functions run in containers).
2. Package as normal, then `cdk deploy` the same `BookfaceStack` against Floci's endpoint, with S3 and SQS real (emulated) rather than stubbed.
3. Run `script/check_deploy.rb` against the emulated API, then the Cucumber suite against it.

I want to be precise about what this won't buy, because an emulator is a model and models have edges:

- **IAM.** Floci accepts any non-empty credentials by default, so missing grants like defects 4 and 5 would sail through. Least-privilege is still something only real AWS, or a policy-level assertion on the template, will tell you about.
- **Edge behaviour.** Floci lists CloudFront and API Gateway v2 with JWT authorisers. Whether it reproduces CloudFront's distribution-wide error responses, or the identity-source semantics of a v2 *Lambda* authoriser (defects 2 and 1), is something I haven't verified. Template assertions remain the dependable guard there.
- **Unverified plumbing.** A Ruby runtime, SQS → Lambda event source mappings, S3 event notifications and a full `cdk deploy` with asset publishing are all things I'll confirm against Floci rather than assume.

That's the honest shape of rung 4. It's very good at "does the thing I declared exist and wire together?", and silent on "is it allowed to?".

## Getting it onto AWS

Real AWS is where the stack lands unchanged. Bookface's CDK app is Ruby (via the [jsii bindings I've written about](/blog/ruby-cdk/)) and reads two files the packager emits: `units.json` for topology, derived from the manifest, and `tables.json` for storage, derived from the Dynamoid models. Synthesis needs no running server, installs neither Foobara nor Dynamoid, and cannot route to a Lambda whose artefact was never built.

The deployment shape:

```mermaid
graph LR
    U["Browser"] --> CF["CloudFront<br/>staging.thebookface.net"]
    CF -->|"/*"| S3["S3: SPA"]
    CF -->|"/media/*"| M["S3: media"]
    CF -->|"/run/*"| GW["API Gateway HTTP API"]
    GW --> AU["Lambda authoriser<br/>660 KB, optional auth"]
    GW --> P["posts"]
    GW --> C["comments"]
    GW --> R["reactions"]
    GW --> PR["profiles"]
    GW --> UP["uploads"]
    Q["SQS"] --> PS["profiles-sqs"]
    Q2["S3 events"] --> US["uploads-sqs"]
```

A few decisions worth copying:

- **HTTP API (v2), not REST (v1).** At the client we used REST. For an RPC app, v2 does everything needed (proxy routes, JWT or Lambda authorisers, throttling) at under a third of the price, and REST's free tier expires after a year anyway. Reach for REST only if you need usage plans and API keys, request validation, or edge-optimised endpoints. A Lambda Function URL is cheaper still, but you give up authorisers and per-route throttling, which an RPC API with public and gated procedures wants.
- **The API on the same CloudFront distribution as the SPA**, at `/run/*`. The client is same-origin, so there's no CORS and no preflight, and the bundle ships with no environment-specific URL. PencilsDown does the same with `/trpc/*`.
- **SPA history fallback as a viewer-request CloudFront Function** on the default behaviour only, never as `error_responses` (defect 2).
- **Least privilege per unit**, which is the payoff for one Lambda per domain: `uploads` can sign S3 URLs but can't read a post. The manifest says which commands a unit serves, not which tables they touch, so the grants stay in the app's stack.
- **X-Ray on every function**, so a cold start shows up as an `Initialization` subsegment rather than being inferred from `REPORT` lines.
- **Configuration in code, not the shell.** One deploy without the custom-domain environment variable produced a stack with no certificate and no alias, and the next would have deleted them.

## Where that leaves me

RPC on Lambda is the architecture I'd pick for most small-to-medium applications behind a login. Group procedures into routers or domains, give each its own function, and you get small bundles, tight IAM and a bill that rounds to zero.

But the client taught me the lesson the rest of this post is built on: the architecture is only as good as the loop around it. tRPC without a local harness is a slower REST. Foobara's manifest fixes the cross-service documentation problem tRPC can't, and its deployment metadata lets the infrastructure be *derived* rather than restated. Neither framework does anything about the seams between your app and AWS: permissions, routing, edge behaviour. That's the harness's job, rung by rung, with Floci filling the gap between "it passes on my laptop" and "it works in staging".

Next up: actually building rung 4 for bookface, and reporting which of those eight defects Floci catches, and which it doesn't.
