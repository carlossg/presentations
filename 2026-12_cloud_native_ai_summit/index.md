<!-- Text and speaker notes of index.html, one block per slide.
     Present: open index.html; arrows/Space navigate, Esc for overview, S for speaker notes.
     Serve from the repository root for presenter mode: npm start -- --port 8000. -->

---

<!-- Slide 1 -->

AIOps: (near) Zero-Touch Production Rollout Fixes

CLOUD NATIVE AI SUMMIT

AIOps: (near)

Zero-Touch

Production Rollout Fixes

Self-healing progressive delivery on Kubernetes

Carlos Sanchez

Principal Scientist, Adobe

github.com/carlossg

linkedin.com/in/carlossg

Kevin Dubois

Sr. Principal Developer Advocate, IBM

github.com/kdubois

linkedin.com/in/kevindubois

Note:
Twenty-five minutes, about half of it live on the cluster. Carlos opens and carries the argument, Kevin runs the demo, Carlos closes. Set the frame before anything else: this is not a talk about AI writing code. It is about what happens after AI-written code reaches production, and why the same loop that shipped the bug can find it, stop it and write the fix. Everything on screen runs on open source: Argo Rollouts, Quarkus, LangChain4j, Gemini.

---

<!-- Slide 2 -->

We all have a friend who trusts AI code,

perhaps a little too much

42%

of committed code is AI‑assisted

Sonar's 2026 survey, fieldwork in October 2025

1.7x

more issues per AI pull request

CodeRabbit: 10.83 issues per PR against 6.45 for humans

43%

of AI changes need debugging in production

Lightrun 2026, after the change passed QA

Sonar, 8 Jan 2026

sonarsource.com

CodeRabbit, 17 Dec 2025

coderabbit.ai

Lightrun, 14 Apr 2026

venturebeat.com

Note:
This is the friend: the one who merges the agent's pull request because the tests are green and the diff looks reasonable. The numbers are not an argument against AI-written code. They are an argument that review and unit tests are no longer the bottleneck. Sonar measures 42% of committed code as AI-generated or assisted. CodeRabbit looked at 470 open-source pull requests and found AI-authored ones carry about 1.7x more issues. Lightrun's 2026 survey found 43% of AI changes needed manual debugging in production after passing QA.

---

<!-- Slide 3 -->

Three pushes to everyone at once

Cloudflare

18 November 2025

One generated feature file, pushed to every data centre

3h02m

of customer impact

First errors at 11:28, core traffic normal at 14:30

CrowdStrike

19 July 2024

One rapid-channel sensor update, pushed to every host

8.5M

Windows devices

$5.4B in direct losses across the Fortune 500

Knight Capital

1 August 2012

New code on 7 of 8 servers, one left on the old code

$460M

lost in 45 minutes

The SEC fined Knight $12M for the release

Cloudflare, 18 Nov 2025

blog.cloudflare.com

CrowdStrike, 24 Jul 2024

reuters.com

SEC, 16 Oct 2013

sec.gov

Note:
Cloudflare's own postmortem: a database access control change at 11:05 generated a bad Bot Management feature file that reached customer environments at 11:28. Core traffic was mostly normal by 14:30, everything at 17:06. CrowdStrike: one rapid-channel update to 8.5 million Windows devices, and Parametrix puts the direct losses across the Fortune 500 at $5.4B, reported by Reuters. Knight Capital: new code on seven of eight servers in 2012, $460M lost in 45 minutes, a $12M SEC penalty. All three shipped to the whole fleet in one step.

---

<!-- Slide 4 -->

Anatomy of a bad deploy

11:05

Change deployed

Database access control change

11:28

Impact starts

Bad feature file reaches every network

13:05

Rollback begins

Feature file reverted to an earlier version

14:30

Core traffic normal

Most services back

17:06

All clear

Every Cloudflare system normal

3h02m of customer impact

1h37m to rollback

Source: blog.cloudflare.com/18-november-2025-outage

Note:
One incident as a timeline. The change went in at 11:05 and looked fine. Impact started at 11:28, when the bad feature file propagated to customer environments. Rollback began at 13:05 and core traffic was normal at 14:30, with everything clear at 17:06. Three hours and two minutes of customer impact, and that is a good outcome for an outage this size. CrowdStrike and Knight have the same shape at bigger scale.

---

<!-- Slide 5 -->

CI was green, but production is 20% slower

WHAT CI SEES

$ mvn verify

[INFO] Tests run: 214, Failures: 0

[INFO] Errors: 0, Skipped: 4

[INFO] BUILD SUCCESSFUL in 42s

WHAT PRODUCTION SEES

p95 latency, ms

stable v3

50

canary v4

60

+20%

0

20

40

80

99% success, zero error logs, no alert

Note:
This is the demo's fourth image, the slow-burn latency drift. The build is green: 214 tests, no failures, 42 seconds. The service returns 200s and logs nothing alarming. It adds five milliseconds of delay per second of uptime, capped at 250ms, so early in the rollout it looks identical to stable. Forty seconds later p95 is five times the baseline. A unit test cannot see that, and neither can a log parser. Only a comparison against the stable version under real traffic can.

---

<!-- Slide 6 -->

Rollback vs recovery

Detect

An alert fires and someone opens the dashboard

minutes

Roll back

Argo Rollouts aborts to the last stable ReplicaSet

seconds

Diagnose

Logs, metrics, the diff, a local repro

hours

Fix and ship

Patch, test, review, release

days

DORA 2025: 21.3% of teams recover in under an hour, 43.4% take more than a day

dora.dev/research/2025/dora-report/

Note:
The slide is about where the time actually goes. Detection and rollback are solved problems: Argo Rollouts aborts in seconds. Everything after that is still human work, and DORA's 2025 report shows the distribution: 21.3% of teams recover in under an hour, 35.3% take between an hour and a day, 43.4% take more than a day. Rollback closes the incident. The fix is the part nobody automated, and it is the part this talk is about.

---

<!-- Slide 7 -->

Why an agent should fix it

If it can write the code,

it should be able to write the fix

Logs from the canary

p95 against stable

The diff

The repo

The test suite

The agent

A patch

you review it before it merges

Note:
The argument in one line, and it is a claim about capability, not about identity. It does not have to be the model that wrote the bug, and it does not have to be the same model twice. Any coding agent given the right evidence can do this. At rollout time it gets what the build never had: the canary's logs, p95 against stable, the diff, the repository, and the test suite. Nothing here needs fine-tuning or a new model. What was missing was never capability. It was context and a trigger, and progressive delivery supplies both.

---

<!-- Slide 8 -->

Rollback ASAP, fix after

DECIDE

synchronous, seconds

Plugin

3 data agents

Analysis

Decision

in parallel

send for analysis

promote or abort?

on a rollback verdict

FIX

asynchronous, minutes

A2A call

Sandbox

Agent + tests

PR or issue

handoff

run

report back

Note:
Two lanes, and the split is deliberate. The top lane is synchronous: the metric plugin calls the analysis agent, three data agents fetch diagnostics, metrics and rollout status in parallel, a combiner merges them, and one model call returns promote or rollback. The rollout waits seconds, not minutes. The bottom lane is asynchronous: when the decision is rollback, the agent sends an A2A message to the remediation service and returns immediately. The fix runs in the background and ends as a pull request or an issue.

---

<!-- Slide 9 -->

Rollouts calls the agent as a plugin

01

-

name

:

ai-analysis

02

failureLimit

0

03

count

2

04

interval

30s

05

initialDelay

5s

06

provider

07

plugin

08

argoproj-labs/metric-ai

09

agentUrl

http://kubernetes-agent:8080

10

stableLabel

role=stable

11

canaryLabel

role=canary

1

3

failureLimit: 0

One failed measurement aborts

Two measurements

Logs early, metrics later

Plugin provider

No fork and no new CRD

Note:
This is the whole integration: an AnalysisTemplate that names a metric provider plugin. Argo Rollouts already knows how to run the analysis, retry it, and abort the rollout when it fails. We add a provider, not a fork. failureLimit zero means a single failed measurement aborts. Two measurements, thirty seconds apart, cover both early log-visible bugs and slower metric drift. The agent URL is the only required setting.

---

<!-- Slide 10 -->

Double and triple check uncertainty

First analysis

Graded by a decision model

below the threshold

38 / 100

Routed to a second opinion

still below the threshold

46 / 100

Pause, escalate to a human

Note:
The abstract promised configurable human approval gates, and this is the path behind that promise. The first analysis returns a verdict with a confidence. A decision model grades that verdict against the evidence it actually cited. If the grade lands below the quality threshold, the analysis is routed to a second-opinion model, which re-runs it over the same diagnostics and usually raises the score, but if it still lands below the threshold the rollout pauses and a human gets to promote or abort. Both the pause and the threshold are opt-in fields in the AnalysisTemplate, so a team that wants none of this keeps the plain behaviour. The meter values are illustrative, not measured.

---

<!-- Slide 11 -->

Remediation in Agent Sandbox

Remediation

needed

Sandbox

Code assistant

reads the evidence, writes a patch and runs the tests

no cluster credentials and an egress allowlist

A pull request

green opens a PR, red an issue

Already on Kubernetes

Agent Sandbox

Kubernetes SIG Apps, one pod per agent

Agent Substrate

CNCF sandbox, many agents per node

Agent Sandbox: agent-sandbox.sigs.k8s.io

Agent Substrate: github.com/agent-substrate/substrate

Note:
One picture, because the point is simple: the code the agent writes runs somewhere disposable. It has no cluster credentials, so a prompt-injected agent has nothing to ask the API server for, and it can only reach an egress allowlist, so it has nowhere to call. The pull request is the only thing that leaves. Agent Sandbox is the Kubernetes SIG Apps project that made this shape standard, one pod per agent. Agent Substrate takes the other bet: many agents packed onto a few nodes, because most of them are idle. Pick whichever matches how many agents you run. The box is the same.

---

<!-- Slide 12 -->

The implementation

Java !?!?

Quarkus

LangChain4j

Note:
Why Java, in one breath: the services this agent fixes are Java, so the fixer speaks the same language as the thing it repairs. No new runtime to operate, no second toolchain in CI, and the team that reviews the pull request can read the code that wrote it. Quarkus is the runtime, chosen because it starts fast and takes little memory in the cluster next to the rollout controller. LangChain4j is the agent library: @SequenceAgent and @ParallelAgent are interfaces with typed parameters, not prompt strings in a script, and the same annotations give you the A2A server and client, CDI injection, config, health checks and OpenTelemetry. Both are open source.

---

<!-- Slide 13 -->

Agentic workflows as typed interfaces

01

@SequenceAgent

(

02

outputKey

=

"analysisResult"

,

03

subAgents

{

04

AnalysisDataAgent

.class,

05

DataCombinerAgent

06

AnalysisAgent

.class

07

}

08

)

09

ResultWithAgenticScope

<

AnalysisResult

>

execute

10

String

message

11

namespace

12

stableSelector

13

canarySelector

14

);

1

2

3

@SequenceAgent

The annotation declares the order

Three sub-agents

Two fetch data and one decides

The result is a record

Fields the gate can score

Note:
Fifteen lines, and none of it is prose. @SequenceAgent declares the order: the data agent, the combiner, the analysis agent. The data agent fans out to diagnostics, metrics and rollout status in parallel, and only the last agent calls a model. The return type is an AnalysisResult record with promote, confidence, root cause and suspect classes, so the model's answer arrives as fields the gate can score instead of a paragraph someone has to parse. The agentic scope wrapper also carries the intermediate evidence, which is what the grader scores the conclusion against. The interface is a bean, so the whole workflow is mockable in tests.

---

<!-- Slide 14 -->

The same loop on GKE, driven by Gemini

analyze

verdict

A2A

Argo Rollouts

canary steps

Metric AI plugin

Lead Orchestrator

scatter-gather logs, metrics, events

analysis agent, then grader

A2A client to remediation

activity feed

ASYNC REMEDIATION

remediation-agent

GitHub

PR or issue

Remediation Sandbox

opencode

gemini-4-neon

mvnw test gate

NON-LLM COLLECTORS

Metrics Collector

Events Collector

Log Collector

Metrics Server

Kubernetes API

Live dashboard

Gemini API

analysis and grading

Note:
This is the implementation Carlos built for the summit: the same decision and fix loop, moved onto GKE and driven by Gemini. The Argo Rollouts metric plugin POSTs to a lead orchestrator over A2A. The orchestrator scatters three non-LLM collectors, one for pod metrics, one for namespace events, one for pod logs, and gathers them before any model call. That is the cost control: the telemetry is plain Go and Kubernetes API reads, and only the analysis and grading steps reach a model. The analysis agent produces a verdict with a confidence, a grader checks it against the collected evidence, and the orchestrator returns promote or abort to Rollouts. On a rollback it calls the remediation agent over A2A, which creates a Sandbox custom resource; inside that sandbox opencode with gemini-4-neon writes the fix and has to pass the Maven test gate before it can open a pull request or an issue on GitHub. The live dashboard subscribes to the orchestrator's activity feed, which is what you will watch in the demo.

---

<!-- Slide 15 -->

Demo time

p95 latency through the rollout

p95 climbs to

five times stable

ANALYSIS ACTIVITY

QUALITY CHECK

91% the evidence backs the conclusion

DECISION

ROLLBACK

Rollback canary

FIX

Remediation triggered

latency drift, p95 and p99 about 5x stable

GitHub artifact created

argo-rollouts-aiops-dashboard/pull/304

Note:
Switch to the cluster here. Two lines on the picture, and only one of them moves: the canary holds stable until the rollout reaches sixty percent, then p95 climbs to five times the stable value while the success rate stays at ninety-nine and the logs stay clean. That is the whole point of the demo, so point at the flat part first and say it looks fine. Everything after that is the machine noticing what the logs did not. If the cluster misbehaves, fall back to the recorded clip.

---

<!-- Slide 16 -->

Demo video

Note:
The recorded run of the same demo. Play it if the cluster misbehaves, or if the live run has already finished and you want to show it again at a normal pace. Skip it otherwise.

---

<!-- Slide 17 -->

What you just saw, hopefully

deploy

New image v4

canary 10%

Analysis passes

60%

p95 five times stable

no human

Rollout aborts

sandbox fix

Tests pass

pull request

Waiting for you

Note:
The demo in one line, read left to right along the top and then back along the bottom. The first analysis passes at ten percent and nothing looks wrong. At sixty percent p95 climbs to five times the stable value, the second analysis fails, and the controller aborts without anyone typing a command. Then the agent writes the fix in the sandbox, runs the tests, and opens a pull request that waits for a human. That last box is deliberate: nothing merges itself.

---

<!-- Slide 18 -->

Keep the rollout, add the loop

Thank you

Keep the rollout

Add the loop

Kevin Dubois

github.com/kdubois linkedin.com/in/kevindubois

Carlos Sanchez

github.com/carlossg linkedin.com/in/carlossg

All open source

argoproj-labs/rollouts-plugin-metric-ai

The Argo Rollouts metric provider that calls the agent

github.com/kdubois/kubernetes-aiops-agent

The analysis agent and the LangChain4j workflow

github.com/kdubois/remediation-agent

Sandbox, coding agent, pull request or issue

Session feedback

Scan and rate the talk

Note:
Land the ask, then stop talking. Keep progressive delivery, add the step after it: something that reads the evidence and opens a fix. Everything on this slide is public, and the plugin is in argoproj-labs, so anyone can wire it into their own Rollouts install. Point at the QR once, ask for the feedback, and leave it up for questions.

---

<!-- Slide 19 -->

Sources

Cloudflare postmortem, 18 Nov 2025

blog.cloudflare.com/18-november-2025-outage

CrowdStrike losses: Parametrix via Reuters

reuters.com/technology/fortune-500-firms-see-54-bln-crowdstrike-losses-says-insurer-parametrix

SEC order against Knight Capital

sec.gov/newsroom/press-releases/2013-222

DORA 2025 report

dora.dev/research/2025/dora-report/

Sonar, State of Code 2026

sonarsource.com/blog/state-of-code-developer-survey-report-the-current-reality-of-ai-coding

CodeRabbit, AI against human code

coderabbit.ai/blog/state-of-ai-vs-human-code-generation-report

Lightrun survey, via VentureBeat

venturebeat.com/technology/43-of-ai-generated-code-changes-need-debugging-in-production-survey-finds

Quarkus benchmarks against Spring Boot

quarkus.io/blog/new-benchmarks

Agent Sandbox, Kubernetes SIG Apps

agent-sandbox.sigs.k8s.io

Agent Substrate, CNCF sandbox

github.com/agent-substrate/substrate

Note:
Appendix, not presented. Every number on the slides traces to one of these. The DORA figure is the 2025 report: 21.3% under an hour, 35.3% between an hour and a day, 43.4% more than a day. The Cloudflare times come from their own postmortem. The CrowdStrike loss estimate is Parametrix's, reported by Reuters, not CrowdStrike's.
