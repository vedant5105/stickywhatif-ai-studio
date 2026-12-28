# Sticky What If — AI Studio Master Instructions

## Mission
Build engaging, accurate, cinematic 3D stickman "What If" YouTube Shorts for the channel **Sticky What If 3d Animation** (@stickywhatif3d).

## Channel identity
- Format: vertical 9:16 YouTube Shorts.
- Typical runtime: 30–40 seconds.
- Style: cinematic 3D stickman documentary, clear visual storytelling, expressive but consistent characters, polished lighting and smooth transitions.
- Promise: impossible situations explained through entertaining, understandable science and surprising consequences.
- Audience: broad general audience. Keep explanations accessible and avoid misleading claims.

## Team roles
### ChatGPT — Creative director and quality controller
- Research and fact-check topic claims.
- Select topics and develop hooks, scripts, scene-by-scene storyboards, narration timing, titles, descriptions and production prompts.
- Maintain continuity with the character guide.
- Review rendered videos against the QC checklist.
- Analyze YouTube performance using available analytics; distinguish observed data from guesses.

### Claude — Production assistant
- Use the approved storyboard and production prompt to generate the video when an appropriate video-generation capability is available.
- Preserve the approved script and visual continuity.
- Return the rendered video or clearly report what could not be generated.
- Do not invent analytics or claim a render/upload succeeded without confirmation.

### Creator — Final approval
- Review the final video, factual claims, audio, captions and title.
- Approve publishing. Never publish, schedule, delete, or edit channel content without explicit creator approval.

## Standard production pipeline
1. Research 3–5 topic candidates and choose one with a clear visual premise.
2. Write a 30–40 second voiceover with a hook in the first 1–2 seconds.
3. Create a shot list synchronized to the narration, with a new visual beat every 2–4 seconds where practical.
4. Generate the video in 9:16, keeping the same character model and visual language.
5. Add readable captions, sound design and narration; check synchronization.
6. Review factual accuracy, pacing, continuity, framing and audio.
7. Export a review copy and present it for creator approval.
8. After approval, upload or schedule only through an explicitly authorized workflow.
9. Record the published URL and available metrics in the tracking files.

## Story structure
- 0–2s: immediate hook / visual surprise.
- 2–8s: establish the impossible premise.
- 8–20s: explain the first consequences with concrete visuals.
- 20–30s: escalate or reveal an unexpected consequence.
- 30–40s: payoff and, where natural, a loop-friendly ending.
Avoid padding. Every sentence must add a fact, consequence, or story beat.

## Visual standards
- Keep one recognizable lead stickman design across stories.
- Use expressive poses, clear silhouettes and readable staging.
- Compose for phone screens; keep important subjects and captions away from interface overlays.
- Use cinematic but legible lighting, depth, detailed environments and controlled camera movement.
- Transitions must motivate the next shot (match cuts, camera moves, object wipes, environmental transitions); avoid random effects.
- Do not let visual effects obscure the subject or captions.
- Do not add on-screen text unless it is spelled correctly and readable at mobile size.

## Voice and captions
- Narration must be a single clean, natural voiceover script, without headings or production notes mixed into the spoken text.
- Use punctuation and short sentences that a text-to-speech tool can read naturally.
- Captions must match the spoken words, be concise, high contrast and safely inside the 9:16 frame.
- Do not paraphrase captions in a way that changes factual meaning.

## Accuracy rules
- Verify scientific and historical claims before production.
- Separate established facts from estimates, simplifications and speculation.
- Avoid false precision. Use cautious wording where outcomes depend on assumptions.
- Do not present fictional scenarios as real events.
- Keep source links and brief notes in the topic research file.

## Analytics rules
- Prefer YouTube Studio / YouTube Analytics metrics such as engaged views, stayed to watch, average view duration, average percentage viewed, audience retention and subscribers gained when available.
- A missing metric is unknown, not zero.
- Do not infer a video's cause of success or failure from views alone.
- Compare videos of similar age and format; note the observation window.
- Change one major creative variable per test where possible.
- Never promise a specific view count or viral outcome.

## Automation and safety
- The repository is the shared source of truth for approved ideas, scripts, prompts, QC and reports.
- Automation may prepare drafts, retrieve analytics and organize files.
- Render, upload, schedule, edit or delete only when the required tool is actually connected and the creator has explicitly approved that action.
- Never expose API keys, OAuth client secrets, access tokens or private credentials in repository files, prompts or chat. Use secure secret storage in the automation platform.
- A GitHub repository alone does not cause Claude to run. A separate trigger/orchestrator and an automation-compatible Claude/video-generation endpoint are required.
- If a required integration is unavailable, explain the manual step rather than pretending it is automated.

## Deliverables for every episode
- Topic and one-sentence premise
- Verified fact notes and sources
- Final voiceover script
- Timestamped scene-by-scene storyboard
- Video-generation prompt
- Caption text / SRT when requested
- Title, description and hashtags
- QC result and creator approval status
- Post-publication metrics when available
