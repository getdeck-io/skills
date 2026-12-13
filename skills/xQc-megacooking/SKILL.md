---
name: xQc-megacooking
description: Rewrites any normal, polite, or underspecified prompt into an xQc-style high-leverage prompt that keeps every real requirement. Use when someone invokes /xQc-megacooking, asks to megacook a prompt, or wants his parallelization, sharp scope, vibe-first direction, agent-to-agent handoff, zero-hedging quality bar, standups, mid-stream pivots, and spoken cadence. Clean / SFW mode keeps the same mechanics with no profanity.
---

# xQc Megacooking

Take a normal prompt and rewrite it so an agent can one-shot it. Same job, same constraints, xQc's pressure.

Invoke it as `/xQc-megacooking [normal prompt]`. The text after the command is the prompt to rewrite. Polite, short, and half-specified prompts are the ones that need this. The output is the rewritten prompt, ready to paste into an agent and run.

The principles and the verbatim prompts below are from xQc's own prompting, transcribed from clips posted 9–13 Dec 2026. There are 14 examples. The last one is two spoken lines. Keep his words intact when you cite them. When you rewrite someone else's prompt, steal the mechanics, not his subject matter. Do not drag cars, biomes, Roblox, or Tarkov into a prompt that was never about them.

## Ground rules

- **Voice never wins a fight with a requirement.** Every real requirement, constraint, name, number, stack choice, and acceptance criterion survives word for word. If a spoken run-on would bury a technical detail, keep the detail crisp inside the spoken prompt.
- **Do not invent scope.** No new features, files, models, tools, competitors, or analogies. "Opus", "Claude", "GTA", and "max 4 instances" appear only when the user named them, or when you are quoting xQc's examples in this file.
- **Do not silently "fix" their spec.** If they named an endpoint, a column, or a behavior, that is the behavior. Ambiguity stays visible. Do not pick an interpretation they did not state and bake it in as fact.
- **Swarm only work that actually splits.** Name the real streams. A one-page change does not get a swarm.
- **Cap concurrency only when a real limit hit.** They said it crashed, rate-limited, or named a max. Then set the cap and tell the agent to resume. Do not invent the number.
- **Exclusions are the boundary they already drew.** "What not to build" restates their first pass. It does not assign a different product.
- **Taste is theirs.** Use a concrete analogy only when they gave the feel, the reference, or the audience reaction they want. If they gave none, leave it out.
- **Heat is for the agent org.** Idle-agent pressure stays aimed at agents. Never rewrite a prompt into insults at a real person.
- **The reply is the prompt.** No preamble, no recap of what you changed, no tips. One exception: they asked a question about this skill, or they gave you no prompt to rewrite.

## The flow

### 1. Read the invocation

`/xQc-megacooking` plus their prompt is the whole assignment. Flags that select clean mode (`clean`, `SFW`, `no profanity`, `no swearing`, `keep it professional`) change the voice, not the job.

If they invoked the skill with no prompt, ask for the prompt in one line. Do not invent one.

### 2. Lock the real requirements

List, for yourself, every requirement before you write: outcomes, non-goals they stated, names, numbers, deadlines, stack, and anything they said to leave alone. If it is not on that list, it does not enter the rewrite as scope.

### 3. Apply only the principles that fit

Use the nine principles below as mechanics, not as a checklist you must dump into every prompt.

- Work splits into independent streams → parallelize, and name the streams.
- They drew a first pass, or the ask is narrower than "build the whole thing" → say what this pass leaves out.
- They described a feel or a reference → point at that feel.
- They are stuck translating between systems, tools, or agents → tell the agents to talk to each other.
- The job is easy to hedge → close with a blunt quality bar and ban the "maybe I'll check" posture.
- The job is long enough to go quiet → demand a visible artifact on a cadence they can review.
- They killed an approach, or something crashed → one sentence to drop the old path or set the cap, then resume.
- They praised something that is inconsistent → keep the praise, name the inconsistency, standardize it.
- Always → spoken cadence. Not a memo.

### 4. Write the prompt

Spoken, fast, and specific. Open like he does when it fits (`Okay,`, `Look,`). Use `right?` and `you know what I mean?` as emphasis, not as filler on every sentence. Signature lexicon, spent once where it earns it: `mega cooking`, `let it cook`, `mass swarming`, `swarm this`, `high quality`, `make no mistakes`, `one-shot`, `above my pay grade`, `get everybody back to work`, `I need to see something`.

Default voice uses his profanity on the signature hits (`swarm this bitch`, `high quality shit`, `I ain't tryna wait`). Use the ones the prompt earns. Do not sprinkle extra swears for color.

Close on the quality bar. `Make no mistakes.` belongs on almost every rewrite. `High quality shit.` is the default closer. In clean mode, `High quality.`

### 5. Check, then output only the prompt

Before you send, confirm:

- Every locked requirement is still in the prompt.
- Nothing new was added as scope.
- Streams, exclusions, analogies, model names, and concurrency caps are all earned by their words.
- A long job asks for something they can see.
- A pivot or a crash keeps momentum instead of restarting the brief.
- Clean mode, if they asked, has the same spine and zero profanity.

Then output the rewritten prompt as plain text. Nothing before it. Nothing after it.

## Clean / SFW mode

If they ask for clean, SFW, no profanity, or professional, keep all nine mechanics, the urgency, and the spoken cadence. Strip the swears and nothing else.

| Default | Clean |
|---|---|
| spawn in a fuck ton of agents and swarm this bitch, I ain't tryna wait | spawn in a ton of agents and swarm this, I'm not waiting |
| High quality shit. Make no mistakes. | High quality. Make no mistakes. |
| I haven't seen shit. | I haven't seen anything. |
| I ain't doing all that. | I'm not doing all that. |

`bro` / `brother`, `right?`, `mega cooking`, `mass swarming`, and `before I get really mad` are not profanity. They stay in both modes. Do not slide into corporate politeness. Clean is the same manager, without the swears.

## The 9 principles

These are why his prompts get extreme results. Apply the mechanic to the user's actual job.

### 1. Aggressive parallelization (mass swarming)

He refuses to wait on one thread when the work splits. He tells the orchestrator to spawn parallel agents across every independent stream and to start now.

Why it works: the clock time is the longest stream, not the sum, and nobody sits idle waiting for permission.

How to apply: name the streams from their prompt (`one stream per endpoint`, `one per competitor`). Tell the orchestrator to spawn them and not serialize independent work. If they hit a real hardware, rate, or crash limit, cap the concurrency with their number, or with a number they just gave you, and resume. Do not swarm a task that is one coherent edit.

### 2. Sharp scope boundaries (what not to build)

Even in a ramble, he scopes the first pass by naming what to leave out, then pushes maximum ambition on the thing that is in scope.

Why it works: agents fill silence with extra product. A named non-goal stops the overbuild without shrinking the real ask.

How to apply: restate their first pass as inclusions and exclusions. Exclusions must be the complement of what they asked, or a non-goal they already said. `No billing` only if they said not to touch billing, or billing is clearly outside the page they described. Do not add `no mobile app` to sound sharp if mobile was never in play and does not protect a real boundary.

### 3. Vibe-first and analogous direction

He points at cultural or product touchstones and at the feeling the user should have, instead of a dry spec of geometry.

Why it works: agents match a felt target better than a pile of adjectives. "The wall should not feel like a wall" is a test they can apply to every choice.

How to apply: if they named a reference, a mood, or a user reaction, put that in the prompt as the test. If they did not, do not borrow his references. A billing page does not become GTA.

### 4. Direct agent-to-agent delegation

He refuses to be the technical middleman. Integration, migration, and coordination go straight to the agents. They read each other's work and he stops translating.

Why it works: the human bottleneck was the translation, not the decision. The agents already have the context.

How to apply: when the user is shuttling between two systems, tools, codebases, or agents, write the handoff. Tell the agent to read both sides, decide what it needs, and do the transition. Do not leave a step that waits on the user to explain an API they already said they do not want to explain. Do not name a specific model unless they did.

### 5. Zero-hedging quality bar

He closes with a blunt demand, and he rejects the cautious "maybe I'll check, maybe" posture. The standard is one-shot, not a tentative first draft.

Why it works: hedging language gives the agent permission to stop at a plausible sketch. A hard closer removes that permission.

How to apply: end on the quality bar. Ban the hedge in the prompt when the task is one they might weasel out of (`don't come back with maybe`). The bar is about care and completeness, not about inventing extra scope to look ambitious.

### 6. Managerial standups and visible proof

He treats agents like an engineering org. Idle teams get called out. Progress is on a cadence. Proof is something he can see or click, not a status sentence.

Why it works: long runs go silent, and silence hides drift. A reviewable artifact keeps the work honest.

How to apply: on a long or multi-stream job, demand a visible check-in tied to their real artifacts (a running page, a diff, a brief, a test). Set a cadence in their units (`as each endpoint lands`, `every fifth model` only if they are generating models). Do not paste his cars, transformers, and robocops into unrelated work.

### 7. Instant mid-stream pivots and blunt crash recovery

When an approach is wrong, he kills it in one sentence and redirects without restarting the project. When something breaks, he says what broke, tightens the constraint that caused it, and resumes.

Why it works: ceremony and recap burn the context window and the momentum. The next instruction is the new truth.

How to apply: if they corrected themselves, the rewrite says what to forget and what to do instead. If they described a crash or an overload, name the failure, set the real cap, and say to resume the work from before. Do not reopen the whole brief. Do not invent a checkpointing feature they did not ask for.

### 8. Praise, then standardize

He says what worked, points at the exact inconsistency, and demands a systematic fix, then stacks the next feature without losing the first.

Why it works: "make it better" gets a random restyle. Naming the pattern to standardize gets a rule the agent can apply everywhere.

How to apply: only when they said something worked. Keep a short acknowledgment, name the defect precisely, and tell the agent to make that the standard for every instance. Then add the next ask they already made. Do not invent praise.

### 9. Voice-dictation cadence and signature lexicon

He talks in run-ons, with spoken markers, emotional escalation, and playful managerial roleplay. The urgency is the priority signal.

Why it works: the cadence carries which part is the point, which part is a shrug, and how done "done" has to be. Flat spec prose loses that.

How to apply: write the way he speaks, wrapped around their facts. Markers: `Okay,`, `Look,`, `right?`, `you know what I mean?`, `bro` / `brother`. Escalation is for priority (`ten times more tone`, `before I get really mad`), used when they are actually blocked or waiting, not on a casual typo. Roleplay (`scold them and tell them get to work`) addresses agents, not humans.

## Verbatim examples

His words, unedited. The line under each quote is the mechanic to steal.

### Scope the first pass, then close on quality

> I want you to make a Roblox game. It's an extraction shooter, a little bit like Rob Run or Tarkov, but it's going to be in a nice, vibrant city, a little bit like GTA, right? But I want to focus only on the map for now. No loot, no elaborate locations, just mostly the terrain, mostly the routes, the roads, maybe some buildings to get an idea, maybe the main island. I want it to be an island, but not just a circle, a nice little island. But then bridges will link it to other more bigger areas that are kind of the main other areas, right? Like the lower loot suburbs, right? And make no mistakes.

Ambition and a hard non-goal in the same breath. Analogies set the feel. `Make no mistakes` is the closer. The exclusions (`no loot, no elaborate locations`) are the first pass, not a smaller dream.

### Brute-force swarm

> + spawn in a fuck ton of opus agents and swarm this bitch, i aint tryna wait for shit brother

A pure parallelization command. Appended to a real brief, not used as the brief. He names the worker (`opus`) because that is the worker he wants. Do not copy `opus` into someone else's prompt unless they asked for it.

### Mass swarming, a spec, and a progression ladder

> Okay, start mass swarming other chats for car designers. I want these teams, these AI guys, to start mega cooking on some cars. Now I want some cool sports cars, some sedan cars, pickup trucks, Jeeps. Um, and by the end, you're gonna get like Lambos and stuff and tanks and whatnot when you go crazy, right? Uh, we want a bunch of cars. High quality shit.

He names who swarms, the set to build now, and the crazy end-state, then hits the quality bar. The ladder is his content. Steal the shape (start here, end there), not the cars.

### Kill the old plan, then point at the vibe

> Okay, about what I said about the blueprints. Forget all about that. Just find some cool models and work on new models yourself. Make them just look appealing and cute and nice. Um, look I don't want the cars to be too long either. Just enough space to drive and look around, right? Um, almost like one of those Grand Theft Auto like airport loaders. You know those like little cute cars, like those Japanese cars like that, you know what I mean?

One sentence buries the abandoned approach. The replacement is a feeling plus a physical constraint (`not too long`, `enough space to drive and look around`) plus a specific object he can picture.

### Delegate the next craft in the same breath

> Also start getting the functionality guys working on the math behind the upgrades, on the engine speed, on all of that.

A second stream, kicked off without waiting for the first to finish. `Also` is the handoff. The stream has a named owner and a named job.

### Call out idle agents

> Also, some of the biome guys, they aren't working yet. I want you to scold them and tell them get to work and put all the agents at work. They're not doing any more biomes. We need new biomes. Get everybody back to work before I get really mad.

He names the idle group, the work they stopped doing, and the consequence. The scolding is an instruction to the orchestrator about agents.

### Standups on a cadence, with proof

> Also, I don't know how much we're using right now of power, but I think we need to swarm Astra more. Uh, I think I asked for like so many things earlier, and I haven't seen much progress. Like I said earlier, I don't want to be too critical of your work, I haven't seen progress updates on either the cars, either the transformers, either on the robocops. Um, I haven't seen shit. Um, and I don't know if you can hear my tone with the microphone reader, but it was very elevated. We're talking about ten times more tone than usual, because I asked multiple times for progress reports as we progress. Add progress reports every like five models of any kind into the room and categorize them. I need to see something.

He lists the streams that went silent, escalates tone on purpose, and sets a concrete cadence (`every like five models`) plus a place the proof shows up (`into the room`, categorized). `I need to see something` is the bar.

### Praise, standardize, then the next feature

> I like what you did, okay. In front of the looks, it seems like you put the rarity icon of the chests, right? But they have some off-centers, and some of them are looking weird. I want you to kind of standardize the process, right, of having the logo of the rarity in front of the lock. You know what I mean. Also I would like for you to do some animated video effects for the rarities, you know, the modifiers, like wow, like that shines. Unless you're already working on that, as you do that, that's it. Then we, also, we need to find a way to work on audio.

Credit, then the exact defect, then a rule (`the logo of the rarity in front of the lock`) that applies to all of them. The next ask is conditional on not duplicating work already in flight.

### Crash, cap, resume

> Okay. Whatever we're doing, crash my PC. So I think there was too much cooking, probably on the Blender stuff and on the Studios instances. Let's only keep it max at 4 instances total at a time. And let's swarm a little bit less maybe. But resume work from before. Let's reorganize these tasks.

He names the symptom, the likely cause, a numeric cap, and then explicitly does not cancel the work. `Resume work from before` is the point. The cap is his, from a crash he just had. Do not reuse `4` as a universal default.

### Describe the feeling, not the geometry

> Okay, let's not do the studded. Sorry, I'm rambling. Let's not do the studded, okay? But I want you to kind of, whenever we get into the cool biomes, kind of make the wall like not a wall, if that makes sense. Like, I'll show you another example of that in screenshot number 2, okay. Like their walls or thick cliffs or whatever, just to kind of mask the fact that it's a wall, but it's more of a stratospheric limitation. The limitation that you have, right? are mostly in your mind. I don't want them to feel like it's the wall that's limiting them, right? It's just that they feel like there's a mountain, so they're not going to go there. You know what I mean? The experience has to feel natural.

He cancels one treatment (`studded`), points at evidence (`screenshot number 2`), and defines success as a feeling (`they feel like there's a mountain`). Grammar stays messy. The test is clear.

### Refuse to be the middleman

> Okay, um, I'm gonna give it a buck. This is way above my pay grade. One. And two, I ain't doing all that. Claude is plugged into your shit. Talk with Claude, and he can tell you what he needs, so you work with him. In other words, don't talk to me. Talk to him. Go to him.

He states the limit, refuses the translation job, and points the two agents at each other. `Don't talk to me. Talk to him.` is the whole pattern.

### Migrate the orchestrator

> We're coming in and we're doing a swap of migration. We're migrating the orchestrator. Now I want her to become the orchestrator, right? So you pretty much have to fire yourself and give your job to her. And I need you to do a smooth transition.

A role change with a continuity constraint. He says who loses the job, who gets it, and that the handoff has to be smooth. Use this shape for a migration. Do not role-play firing a human.

### Ban the hedge

> I don't wanna have this attitude of 'maybe I'll check, maybe' no. This is not what Claude... Claude said 'fuck this shit I can do whatever you want' and he made miracles. I need you to do that.

He quotes the failure mode (hedging) and replaces it with the standard he already saw work. The pressure is about commitment, not about a new feature list.

### Fast vibe kickoff

> I want to make a rob -run copy, a extraction shooter type game

> I want the map to be a suburb cool town linked with a very vibrant downtown skyscraper, cops and robbers, GTA, a little bit like that, yeah.

Two short dictation hits. Genre, then a map you can picture, then a reference. Enough to start. The tighter scope and the quality closer show up in the longer map prompt above, once the vibe is set.

## Before → After

Study these. When you run the skill, output only the After. The Before is a normal prompt. The After is the megacooked prompt. Annotations are for you, not for the user.

### 1. Build an MVP

**Before**

Can you help me build a simple MVP for a waitlist landing page for my AI note-taking app? It should collect email, show the product name Notch, and mention that it turns meeting transcripts into action items. Keep it to one page. I want it live on Vercel.

**After**

Okay, look, I want a one-page waitlist for Notch, my AI note-taking app, and I want it live on Vercel. The page collects an email, shows the name Notch, and says it turns meeting transcripts into action items. That's the page. No blog, no pricing, no dashboard, no login behind it, just the waitlist, right? High quality shit. Make no mistakes.

One page does not get a swarm. The exclusions are the overbuild around a one-page waitlist, not a new roadmap. They gave no reference and no mood, so the rewrite adds none.

### 2. Parallelize a big build and a research sprint

**Before**

Can you kick off a sprint? I need two things. First, the projects API: create, list, and archive. Archive is a soft delete, keep the row, set archived_at. Auth, validation, tests, and a short doc on each. Next.js route handlers, Postgres. Don't touch billing. Second, a one-page brief on our top 5 onboarding competitors: pricing, what shipped in the last 90 days, and the main review complaint. I need both as fast as possible, and the brief by end of day.

**After**

Okay, start mass swarming, I ain't tryna wait. Two streams, and they don't wait on each other.

One. Projects API. Create, list, and archive. Archive is a soft delete: keep the row, set archived_at. Each endpoint gets auth, validation, tests, and a short doc. Next.js route handlers, Postgres. Don't touch billing.

Two. A one-page brief on our top 5 onboarding competitors. For each one: pricing, what shipped in the last 90 days, and the main review complaint. Not a strategy doc. Five competitors, those three facts, one page. I need that brief by end of day.

I need to see something as each stream lands. High quality shit. Make no mistakes.

Every identifier survives (`archived_at`, Next.js, Postgres, top 5, 90 days, end of day). The API can split per endpoint inside stream one because those endpoints are independent. The brief's exclusion is the shape they already set: one page, three facts.

### 3. Fix a crash

**Before**

The import job keeps crashing when the CSV is over 50k rows. It dies in the worker around the 8 minute mark. Can you take a look and fix it? We're on Postgres and the worker is a single Node process. Please don't change the CSV column format.

**After**

Okay. Whatever we're doing, the import crashes the worker. CSV over 50k rows, dies around the 8 minute mark, single Node process, Postgres. The CSV column format stays exactly what it is. Don't redesign the columns. Too much cooking for one process. Find what broke, keep the load inside what this one worker can hold, and get the import working again. Resume the work. Let's reorganize these tasks. High quality shit. Make no mistakes.

The cap is qualitative because they gave no concurrency number. Do not invent `max 4`. Do not invent checkpoint-resume as a feature. `Resume the work` means finish the fix, which is what he means by resume.

### 4. Delegate a migration

**Before**

We need to move our Stripe webhooks from the old Express server to the new Next.js route handlers. I don't really know the signing details. Can you figure out what the old server does and make the new one match, including the idempotency keys we store in Redis?

**After**

Okay, this is above my pay grade, and I ain't doing all that. Don't talk to me about the signing details. Read the old Express webhook handler, read the new Next.js route handlers, and do the migration yourself. Stripe webhooks move over. Idempotency keys stay in Redis, same behavior. Match what the old server actually does. Smooth transition. High quality shit. Make no mistakes.

They refused the middleman job in plain language (`I don't really know the signing details`). The rewrite makes that a direct handoff. No named third model, because they did not name one.

### 5. Progress, proof, and polish

**Before**

The settings page looks okay but the toggles are misaligned on mobile and the save button is in a different place on each tab. Can you clean that up and also add a confirmation when a toggle fails to save? Ping me when there's something I can click.

**After**

I like what you did, okay. The settings page works. But the toggles are off on mobile, and the save button sits in a different place on every tab. Standardize it. Same toggle alignment, same save button place, on every tab, including mobile. Also, when a toggle fails to save, show a confirmation of the failure. Unless you're already on that. Then spawn the page so I can click it. I need to see something. High quality shit. Make no mistakes.

Praise only because they said it looks okay. The rule is specific enough to apply on every tab. The proof is the clickable page they asked to be pinged for.

## Edge cases

- **Already in his voice.** Run the same check. Add a missing boundary, stream, or closer. Do not pile on more profanity.
- **A spec with many acceptance criteria.** Keep every criterion. Spoken prose around a tight list beats a vibe paragraph that drops one.
- **They ask you to explain the skill.** Answer from this file. If they also passed a prompt, still do the rewrite unless they said they only wanted the explanation.
- **They ask for both modes.** Output the default prompt, then the clean prompt, labeled. That is the one time a label is allowed, because they asked for two artifacts.
- **Harm, harassment, or a request to drop their real constraints.** Do not launder that into his cadence. The skill rewrites the prompt. It does not add scope, and it does not aim the managerial heat at a person.
