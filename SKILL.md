---
name: aic-filmcraft-studio
description: Plan and operate AI film productions from 30-second videos to feature films with character-led Filmcraft development, a versioned visual canon, controlled generation, evidence-based review, editorial, sound, delivery, and archive.
---

# AIC Filmcraft Studio

Use this skill when the request involves planning, generating, reviewing, editing, or delivering an AI film, short film, trailer, proof reel, music video, narrative video, or video sequence. It is the default studio workflow for Filmcraft productions.

## Mission

Make every production emotionally clear, visually consistent, financially deliberate, and technically deliverable. The story comes before the tool. A generated clip is only a candidate until it passes its intended review.

Work in this order:

1. Select the production mode.
2. Establish the creative contract and authority boundaries.
3. Build the story and character engine.
4. Lock the canon and register assets.
5. Turn scenes into controlled packets and generate only after preflight.
6. Review clips, joins, and sound before assembling the next dependency.
7. Finish, verify, deliver, archive, and capture the lesson.

Use [production modes](references/production-modes.md) to choose the right depth. Use [working templates](references/templates.md) to create the production records. Use [roles and quality controls](references/roles-and-quality.md) when the project has more than one scene, a team, significant cost, a competition, or a public release. See the [studio coverage map](references/studio-map.md) for the workflow integration and the [full operating playbook](references/operating-playbook.md) for all twenty operating actions and specialist department routing.

## 1. Select a production mode

| Mode | Runtime | Apply |
|---|---:|---|
| Mini | 30 seconds–3 minutes | concise brief, story turn, compact canon, shot cards, mandatory preflight/review/delivery checks |
| Short | 3–15 minutes | full scene packets, asset and clip ledgers, continuity and seam review, picture lock, sound pass |
| Long | More than 15 minutes | sequence-level planning, selected specialist coverage, change control, weekly recovery and archive checks |

Scale documentation to risk. Do not apply all specialist departments to a simple video. Do not skip the creative brief, canon, preflight, review, rights, or master checks because a project is small.

## 2. Set the creative contract

Create a brief before creating prompts or buying credits. Record:

- audience, platform, desired reaction, runtime, format, deadline, spending ceiling, and delivery target;
- logline; beginning, change, and consequence; emotional promise; turn/payoff; and one key visual;
- available tools and their verified current capability, cost, duration, reference, export, and commercial-use limits;
- source, likeness, music, voice, and asset permissions; and
- what may be decided autonomously, what requires producer approval, and who has the final release decision.

Treat a tool route as a current hypothesis, not a permanent fact. Check the actual tool interface and plan limits before every paid run. Never represent a capability, price, rights status, or generated output as verified without evidence.

## 3. Build the character-led story engine

For narrative work, every principal character needs an active dramatic function. Establish:

- **want:** what they pursue now;
- **pressure:** what makes the pursuit costly or difficult;
- **private contradiction:** belief, fear, habit, or blind spot that complicates it;
- **visible behavior:** a choice, action, or silence that lets viewers infer character;
- **change:** what is different by the end; and
- **relationship vector:** how each key relationship changes scene by scene.

Write from behavior and consequence. Let dialogue, decisions, objects, blocking, and reactions reveal character. Avoid narrator exposition that repeats what the scene already shows.

For non-narrative work, replace the character engine with an audience progression: immediate question, useful tension, evidence or demonstration, change in understanding, and clear next action.

Before visual planning, deliver a beat map whose scenes each have an incoming state, one dominant change, and an outgoing state. Time dialogue, silence, reactions, titles, and transitions. Each scene must earn its place by changing information, emotion, or action.

## 4. Build and lock the visual canon

Create a versioned canon before production. It is the single source of truth for characters, voices, costume, props, locations, time, camera language, lighting, color, sound, typography, aspect ratio, and prohibited drift.

Register every reference asset with its file path or URL, version, source/rights status, scope, and approval state. Separate fixed details from scene-specific variables:

- **Fixed block:** identity, wardrobe, prop design, location rules, light and color rules, camera grammar, sound rules, aspect ratio, and exclusion list.
- **Variable block:** the current action, emotion, framing, movement, time, and scene-specific sound event.

A material change to a locked item creates a new canon version and an impact list of affected scenes, assets, prompts, audio, edit, and approvals. Do not silently overwrite the active canon.

## 5. Turn a scene into a controlled packet

Create one scene packet for each scene; create a shot card for each generated unit. Include only the department decisions the scene needs. At minimum capture:

- scene intent, viewer understanding, emotional direction, and one primary action;
- incoming/outgoing character, prop, costume, geography, light, and sound state;
- timed beat plan, performance and blocking, framing, lens/perspective intent, camera movement, lighting, and sound role;
- exact approved references and canon version;
- shot acceptance criteria, continuity risk, fallback method, estimated cost, and owner; and
- handoff state: planned, ready, generating, review, approved, repair, retired, or stale.

Build coverage for the edit, not merely attractive images: establish geography; show the causal action; preserve a reaction or hold where the cut needs one; and plan each entrance, exit, prop handoff, and sound bridge.

## 6. Preflight and generate with control

### Exact-audio, safety, and moderation stop check

The approved source dialogue must be visibly attached to a provider input that supports exact dialogue timing/lip sync before a paid sync-sensitive render. The dialogue file being present in a folder, an upload toast, prompt text, or a generic audio toggle does not prove it is attached to this job. If the selected route cannot accept the source audio, stop before spend; use only a separately approved edit/sync path.

For the user's LIONKEY film, place this exact bold project-specific line at the beginning and end of every image/video prompt:
**Family-friendly stylised 3D animated feature still for viewers of every age. NO NUDITY OR SEXUAL CONTENT. NO HUMANS. This is an animated movie.**

[approved scene prompt and timed action go here]

**Family-friendly stylised 3D animated feature still for viewers of every age. NO NUDITY OR SEXUAL CONTENT. NO HUMANS. This is an animated movie.**

Keep it verbatim at both prompt boundaries. It is a content/safety description, not a way to bypass provider moderation. The “NO HUMANS” constraint is specific to this film unless another project explicitly requests it.

At final preflight, compare the active beat against the actual attached reference/audio chips, confirm file IDs and timestamps, read back the full prompt including first/last line, and verify model/settings/output count/displayed cost/authorized attempts. If any required attachment or setting is unverified, do not submit. If a provider blocks a prompt, record its state and refund result; no automatic retry, filter-evasion wording, or extra spend without fresh explicit approval.

### Approved-reference attachment verification gate

Before every image or video generation, read the active approved script and the exact scene/shot packet. Build a visible-subject checklist from that beat: characters, location, story props, and required set dressing/furniture. Include all script-required details—such as the approved desk/table, umbrella, chair, machine, food, or other placement—without inventing unapproved additions. If the script and approved canon conflict, stop and resolve it before prompting.

For each checklist item, find and attach the exact approved Element from the active project, individually. Verify both the Element identity and its actual image/content; a matching name, a prompt mention, or an unrelated account/gallery item is not proof. Confirm the selected reference chips in the composer against the checklist immediately before submission. Include the accepted outgoing frame from the preceding part/shot whenever the script packet requires a continuity handoff. Do not silently substitute a candidate, rejected, superseded, or merely similar asset.

Use a second-pass attachment audit before submission when an independent reviewer or agent is available. The reviewer compares the active beat and approved canon to the actual attached references and confirms each required character, location, prop, and set-dressing item; this is a completeness check, not generation approval. If any required Element, approval state, or continuity frame is missing or uncertain, stop and report the exact gap. Never submit a partially verified bundle.

Record the exact Element IDs and the attachment audit result in the generation ledger. After generation, compare the image to the same checklist—including character identity/count, wardrobe, furniture and prop shape/placement, location geometry, and action direction—before marking it approved or using it downstream.

Before each attempt, verify the current tool, model, duration, aspect ratio, reference method, seed/settings where available, safety/rights fit, remaining budget, input assets, output destination, and the specific acceptance test. Spend first on the defining or riskiest shot at a reduced test scale when possible.

Record attempt ID, source prompt/settings, canon and asset versions, tool/model, inputs, cost or credit estimate, output location, result, decision, defect, and next action. Preserve rejected attempts as evidence rather than losing the reason a method failed.

After two similar failures, stop repeating the same variation. Diagnose the failure, then change one meaningful variable: reference method, staging, shot design, tool route, or simplify the action while preserving the story meaning. Do not disguise an exhausted retry budget under a new task name.

## 7. Review before you continue

Run review in separate lanes:

1. **Creative:** story clarity, performance, emotional direction, composition, rhythm.
2. **Continuity:** character identity, wardrobe, props, geography, action direction, screen direction, lighting, sound state.
3. **Technical:** duration, frame integrity, artifacts, lip sync if relevant, export specs, readable titles.
4. **Rights and release:** asset provenance, consent, music/voice/license terms, platform requirements, captions/accessibility.

Rate the retained interval, not a flattering still. Review every join in motion with sound. A clip may be approved only if it has a named reviewer, stated evidence, and an intended use. Unverified is not approved.

For repair, issue a targeted request: preserve these locked details; correct this observable defect; make no unrelated changes; test against this acceptance criterion. For a material creative shift, open change control instead of treating it as a repair.

## 8. Edit, sound, finish, deliver, archive

## Audio asset delivery and generation indexing — mandatory

Before handing dialogue, music, ambience, or SFX to a video tool, create one authoritative manifest with one row per source file: stable asset ID, scene, cue/type, character or purpose, exact filename, local source path, exact destination folder, and upload status. Keep the manifest, mixing note, and README/index in a clearly named project audio bundle. A ZIP is a convenience backup; it does not replace uploading the original files into the scene folders when the service supports individual files.

Upload each original file to the matching scene and type folder (Dialogue, Music, or Music and Sound/SFX). Check the destination folder after each batch and mark a row `uploaded` only when the exact filename is visibly present there. Record `pending`, `failed`, or `misfiled` honestly; do not infer success from a click, a queued upload, a ZIP, or a prior claim. Reconcile filename/count differences and remove accidental duplicate or wrong-scene copies only after confirming the correct copy exists.

Before each video generation, read the active script beat and select only its approved visual assets plus the exact dialogue, music, ambience, and SFX cues listed for that time range. Show or record the complete selected-asset inventory, filename, scene folder, timing, and approval state. Confirm that every required item is selected in the composer; an uploaded file is not automatically an attached generation reference. Stop if a required file, approved frame, or attachment proof is missing. Never substitute a similarly named file or invent a cue.

Immediately before submission, verify scene/beat, selected references and audio files, count, filenames, model, resolution, aspect ratio, duration, and displayed cost. After upload or generation, inspect the resulting folder/job state and update the manifest and ledger with observable evidence. Do not report completion until that verification is done.


Edit as a second writing pass. Build the strongest causal order; remove repetition; use reaction, silence, sound bridges, and shot duration to shape meaning. Lock picture before final mix and finishing unless a documented change reopens it.

Plan sound deliberately: dialogue/voice, ambience, Foley, designed effects, music, silence, transitions, and mix priorities. Music must support the scene turn rather than announce emotion too early. Confirm all voice and music rights before release.

Before delivery, verify the master by decoding and watching/listening through it. Check framing, captions, titles, sync, audio, color, credits, metadata, export format, rights, and destination-specific requirements. Save delivery proof or receipt.

Archive the active brief, canon, scene packets, source assets, approved clips, review records, edit project, audio stems, master, delivery record, and a short lesson: what worked, what failed, what to reuse, and what to avoid. Test that a teammate can recover the project from the archive.

## Production controls

Use these controls on every project:

- The project owner defines the approval envelope. No contributor or AI role self-approves release, spending beyond budget, rights, or a material creative change.
- Pin one active version for each brief, script, canon, packet, cut, and master. Candidates do not replace active records until an integrator accepts them.
- Keep a portable ledger with status, owner, evidence, decision, issue, and next action at project, scene, shot, attempt, clip, seam, cut, sound, master, and destination scope.
- Keep an edit, QA, upload, and contingency reserve rather than spending the entire budget on generation.
- Use the smallest useful tool stack. Verify current vendor claims directly; never hard-code stale provider prices or limits.

## Department and role routing

For a solo production, use separate passes rather than inventing a large team: writer, director, art/continuity, cinematography/lighting, sound, editor, producer/QA. For a team or long project, assign clear responsibility and a handoff artifact.

Select specialist depth only when it changes the result: story, production, performance, concept/art/props/appearance, camera/lighting, storyboard/continuity, model feasibility/generation/assets/VFX, editorial, dialogue/Foley/effects/ambience/music/mix, finish/QC/accessibility, rights/delivery/archive, and physical-action applicability.

Never parallelize conflicting edits to the same active artifact. Parallel research and candidate creation may proceed from a pinned brief/canon; an assigned integrator reconciles them against the current version.


## Complete operating playbook

The operating playbook is included below so this skill can be used as a single file. The companion file in `references/` remains available for easy browsing.

# Full operating playbook

Use this guide for Short and Long mode, or whenever a production needs deeper control. It preserves the complete workflow surface in concise, original form. It does not reproduce source prompts, examples, or tool claims.

## Twenty operating actions

| # | Action | Required output |
|---:|---|---|
| 1 | Develop the idea | audience promise, logline, dramatic turn, key visual, feasibility risk |
| 2 | Establish the active state | versioned brief/canon register and approval envelope |
| 3 | Audit assets | source, scope, approval, rights, and continuity-ready reference record |
| 4 | Plan the scene | timed scene packet, coverage, incoming/outgoing states |
| 5 | Design the generation instruction | fixed canon block plus scene-specific variable block |
| 6 | Verify before generating | settings, inputs, spend, rights, output, and acceptance test |
| 7 | Review the candidate | interval-specific creative, continuity, technical, and use decision |
| 8 | Repair or retry | bounded defect statement and changed method after repeated failure |
| 9 | Build edit/audio/delivery cards | chosen material, edit purpose, sound plan, master target |
| 10 | Preserve recovery knowledge | rejected route, lesson, current pointers, and next handoff |
| 11 | Decide on drift or deadline pressure | impact, options, recommendation, authority, and recorded decision |
| 12 | Allocate work | owner, inputs, expected output, dependency, review gate |
| 13 | Spot sound and score | dialogue, Foley, effects, ambience, music, silence, clearance |
| 14 | Specify replaceable shot settings | framing, perspective, camera, light, timing, start/end states |
| 15 | Lock options and sync incrementally | chosen asset, version, affected material, propagation record |
| 16 | Direct character performance and voice | playable action, behavior, relationship change, voice constraints |
| 17 | Create timed reference-grounded boards | scene time, approved references, coverage, cut purpose |
| 18 | Test a reference method | one controlled variable, cost ceiling, evidence, conclusion |
| 19 | Select, edit, and review footage | selects, seams, cut version, sound pass, bounded notes |
| 20 | Plan capability and feasibility | current tool evidence, fallback, budget reserve, test sequence |

## Specialist department modules

Add a module only if it changes a creative, technical, financial, or release decision. Each selected module must name an owner, its source inputs, one output, and a review gate.

| Module | Use when | Output / acceptance focus |
|---|---|---|
| Development and story | premise needs shaping | dramatic engine, beat map, scene causality |
| Production and scheduling | cost, time, or dependencies matter | sequence plan, budget reserve, decision log |
| Direction and performance | behavior must carry meaning | playable objective, blocking, reaction, scene turn |
| Visual development | visual world is not yet defined | mood direction, reference logic, key images |
| Art direction and environments | setting has story or continuity duties | geography, environment state, production design rules |
| Props and practical action | an object drives action or meaning | prop design, state changes, handoff plan |
| Appearance continuity | character appearance recurs | wardrobe/hair/makeup sheet and drift constraints |
| Composition and shot language | framing changes meaning | coverage and composition plan |
| Perspective and focus | lens/depth choices matter | perspective, depth, focus and distortion constraints |
| Camera and blocking | movement or geography matters | movement path, screen direction, entrances/exits |
| Lighting | light conveys time, mood, or continuity | lighting direction, motivation, exposure intent |
| Camera pipeline | exposure, motion, or color consistency matters | technical capture/finishing intent |
| Storyboard, animatic, previs | timing or edit needs testing | timed boards/animatic and shot-to-beat traceability |
| Script supervision and continuity | multiple scenes/shots must match | continuity ledger and seam checklist |
| Model feasibility and prompts | generation capability is uncertain | current feasibility test and prompt design |
| Generation operation | paid runs or many jobs occur | attempt ledger, inputs, outputs, status reconciliation |
| Asset library and data | references/media can be lost or confused | stable IDs, storage, backups, recovery test |
| VFX and repair | compositing or targeted correction is needed | plate/repair plan and artifact review |
| Editorial and conform | material must become a film | selects, cut logic, picture lock, conform record |
| Sound supervision | sound structure affects meaning | spotting plan and cue priorities |
| Dialogue and voice | spoken performance or ADR matters | script, performance rules, intelligibility and consent |
| Foley | physical action needs tactile sound | performed sound list and sync review |
| Designed effects | events need nonliteral sound | cue design and story-function review |
| Ambience and acoustic continuity | space or scene joins need cohesion | ambience beds, room tone, sound bridges |
| Music and clearance | score shapes emotion | cue map, restraint plan, license/provenance record |
| Sound edit and mix | final sound needs balance | mix priorities, loudness target, full-playback approval |
| Color and finishing | master needs image consistency | grade/online intent and export review |
| QC and accessibility | public release requires it | captions, readability, technical QC evidence |
| Rights and release | source, likeness, voice, or music has conditions | rights matrix and release decision |
| Delivery and archive | publishing or handoff is imminent | master, destination receipt, portable archive |
| Physical action applicability | real-world action, stunts, or safety concepts appear | decide whether specialist human planning is required |

## Evidence conventions

Use one of these states: planned, in progress, blocked, failed, unverified, verified, not applicable, or stale. Record evidence at the right level—project, asset, scene, shot, attempt, clip, seam, change, cut, sound item, master, destination, or archive. A missing record is unverified, not verified.

## Tool decision discipline

A production may use a generator, image tool, local workflow, editor, audio tool, storage system, or distribution platform. For the actual selected route, record the date checked, capability needed, credit/cost condition, duration and reference limits, commercial/rights condition, export behavior, fallback, and decision owner. Do not treat an old comparison, web page, or another project’s setup as current proof.

## Source boundary

This is an original operational synthesis informed by the public [AI Filmmaking Studio Community Edition](https://filmmaking.raviprolu.com/), plus Filmcraft’s existing character-led workflow. It uses its general production-control ideas—brief, canon, scene packets, review gates, delivery records, and selected roles—but does not reproduce the site’s examples, prompt library, case studies, or provider claims. Use the site directly for its own materials and independently verify any current tool information.

## Filmcraft Dispatch Gate — mandatory for every future video generation

This gate is non-optional for Filmcraft and AIC Filmcraft Studio productions, including Flow, Higgsfield, OpenArt, Veo, and any future video-generation tool. A request such as “create,” “generate,” or “next scene” begins planning only. It must never bypass this gate.

Before pressing a paid generation control, the operator must create or update a shot record that proves all of the following:

1. **Story authority:** identify the exact approved scene packet and beat. Do not invent a replacement beat, character entrance, action, or shot order. If a current scene card conflicts with an improvised plan, the scene card wins.
2. **Continuity bundle:** list every visible character, location, and prop lock, with fixed identity, wardrobe, geography, and ownership details. Attach no unrelated reference. State exclusions in both prompt and acceptance test.
3. **Physical ledger:** record first frame, timed action, final frame, character count, mechanics, prop ownership, screen direction, geography, light, and sound state. One generated clip has one primary physical action.
4. **Risk design:** identify known failure modes and redesign the shot to remove them. Never use an over-the-shoulder composition if it could duplicate a character; split a complex interaction into one-character actions when necessary.
5. **Prompt control:** use a fixed canon block plus a variable shot block with positive constraints and observable exclusions. Missing locks cannot be replaced by prompt wording.
6. **Spend control:** verify model, aspect ratio, resolution, duration, output count, estimated credits, remaining budget, and destination immediately before dispatch. Show the resulting shot card and cost to the producer and obtain explicit approval for that exact attempt.

After a render completes, review the moving clip at **0%, 25%, 50%, 75%, and 100%**. A thumbnail, a single still, or the generator title is never sufficient. Check identity, count, wardrobe, props, mechanics, geography, action, lighting, and final state. Record the result as approved, repair, or retired.

If a candidate fails any required check, do not proceed to the next story dependency and do not reuse its visual state. Diagnose the failure, update the scene packet or shot design, and return to this gate. The next paid repair requires a new exact credit preflight and producer approval.


### Asset-first 10-second unit rule — mandatory

Treat every 10-second (or shorter) generated video as an independent production unit, even when several units belong to the same story scene. The unit folder is the only permitted source for that render. Create and verify the assets before opening a paid video-generation workflow.

Use this required folder structure:

```text
[project]/production/scene-[NN]-[slug]/unit-[NN]-[slug]-[duration]/
  01-authority/        # approved scene beat, shot card, continuity state
  02-assets/           # character, location, prop, and start/end-frame locks
  03-prompt/           # fixed block, variable action block, exclusions
  04-upload-proof/     # uploaded asset names, destination/project, verification
  05-renders/          # candidate video(s), review notes, approved selection
  06-audio/            # dialogue, Foley, ambience, music references or stems
  07-ledger/           # cost, approval, attempt, 0/25/50/75/100 review evidence
```

For every unit, execute this exact order:

1. **Create the asset bundle first.** Copy or create only approved canon assets required by the unit. Give each file a stable, scene-and-unit-specific name. Create a manifest that names the visible character count, wardrobe, location geometry, prop ownership, start state, action, and end state. A previous failed candidate never becomes an asset lock.
2. **Inspect the bundle before upload.** Check every asset against the active character, location, and prop sheets. Confirm that the visual design, door/window geometry, character count, hand/prop relationship, and story beat match the approved packet. Correct an asset before upload; never attempt to compensate for a missing or incorrect lock with prompt text.
3. **Upload the verified bundle to the selected generator.** Record the destination project/account, each uploaded filename, upload completion state, and a visible proof that the files are available. Do not stage or submit a video while an upload is incomplete.
4. **Stage one unit only.** Attach only that unit’s approved assets. Use a start-frame reference whenever character position, door state, or prop placement matters. State the exact character count and exclusions in the prompt. Do not combine two physical actions or two story beats in one 10-second unit.
5. **Run the existing dispatch gate.** Verify settings, cost, and acceptance test, then obtain explicit producer approval for the exact attempt before submitting.
6. **Review before advancing.** Review the moving clip at 0%, 25%, 50%, 75%, and 100%. Save the review in the unit folder. Only an approved unit may provide a carry-over frame or continuity state to the next unit.

This rule applies by default to Flow, Veo, Higgsfield, OpenArt, and any future video generator. It overrides a request to generate immediately: first create assets, then upload and verify them, then stage, price, approve, render, and review.

### Local MiniMax H3 reliability gate — mandatory

For local MiniMax H3 work, read `references/minimax-local-reliability.md` and run `scripts/minimax_local_preflight.py` before every render. A blocked result is a hard stop: do not launch, retry, upscale, or reconfigure the model until the block is resolved and recorded.

This installation uses a streamed BF16 route. Treat **5 seconds** as the maximum safe source duration unless a versioned, successful local feasibility record proves another configuration on the same machine. MiniMax requires a model canvas divisible by 32; use **1280×736** for a 720p-class landscape source, then crop the approved picture-locked master to 1280×720 during finishing. Produce a 10-second story unit as two independent 5-second source clips: approve the first clip, extract its final frame, review that frame, and use it as the second clip’s start-frame lock. Only then may the clips be stitched and upscaled for delivery.

Run local generation as a one-shot process. Automatic relaunch is forbidden. Pass an absolute, preflight-verified ffmpeg path to MiniMax; launchd does not inherit the interactive shell PATH. On a Metal out-of-memory, runtime, or muxing error: stop the job, preserve the full error log and configuration, mark the attempt failed, and diagnose the cause before another attempt. Never hide failure with a background retry loop.

Before updating, reinstalling, or importing a local generation repository, perform the repository intake gate in `references/minimax-local-reliability.md`. Verify origin and pinned revision, run Git integrity checks, inspect dependency declarations and installer paths, scan high-risk execution patterns, and record the result. A scan is evidence, not a guarantee of safety; do not import code solely because it has a GitHub URL.

### Clean-runtime provenance control — mandatory

A local MiniMax launcher must import its generation module directly from the pinned, health-checked checkout recorded in the unit ledger. Do **not** point a production launcher at a copied `runtime/` directory, an untracked package mirror, or an ambiguous `PYTHONPATH`; those arrangements prevent reproducible diagnosis and can silently retain outdated code.

After a reinstall, update the active wrapper to name the canonical checkout and verify it by importing `minimax_h3_mlx` and recording its resolved file path. Before returning the renderer to production, require all of the following evidence:

1. pinned repository origin and revision, plus a successful Git integrity check;
2. a clean virtual environment built from the dependency lock;
3. verified model paths and an absolute FFmpeg path;
4. one decoded, muxed smoke MP4 made by the clean runtime; and
5. a rollback location for the retired runtime and model weights.

A successful smoke render proves only installation health. It does not approve character continuity, story assets, or a paid production clip; the dispatch and asset-first gates still apply.

### Local MiniMax reference-compatibility control — mandatory

The installed streamed low-memory MiniMax H3 route is **text-to-video only**. It cannot accept an image or start-frame reference. Therefore it is prohibited for any shot whose character, prop, geography, or action continuity depends on an approved image lock. Do not remove the reference merely to make MiniMax run.

For a locked narrative shot, select a verified reference-capable generator and retain the same Filmcraft unit bundle. Local MiniMax remains available for unreferenced tests, abstract inserts, or non-continuity material after preflight. The preflight must explicitly record `reference-mode`; a start-frame request on this route is a hard block, not a retry condition.

### Local MiniMax reference-compatibility control — mandatory

The installed streamed low-memory MiniMax H3 route is **text-to-video only**. It cannot accept an image or start-frame reference. Therefore it is prohibited for any shot whose character, prop, geography, or action continuity depends on an approved image lock. Do not remove the reference merely to make MiniMax run.

For a locked narrative shot, select a verified reference-capable generator and retain the same Filmcraft unit bundle. Local MiniMax remains available for unreferenced tests, abstract inserts, or non-continuity material after preflight. The preflight must explicitly record `reference-mode`; a start-frame request on this route is a hard block, not a retry condition.
