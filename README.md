# Sticky What If AI Studio

A shared production workspace for **Sticky What If 3d Animation** (@stickywhatif3d).

## Start here
1. Read [MASTER_INSTRUCTIONS.md](MASTER_INSTRUCTIONS.md).
2. Use the channel guide in `01-channel-strategy/`.
3. Select and research an idea in `02-topic-research/`.
4. Draft the narration and shot map with `03-scripts/`.
5. Follow the consistent character design in `04-character-design/`.
6. Give the approved storyboard to the video tool using `05-video-prompts/`.
7. Review the rendered video with `06-quality-control/`.
8. Record available performance metrics in `07-analytics/`.
9. Track confirmed uploads in `08-published/`.

## Important: this repository does not run Claude by itself
GitHub stores the instructions and project files. For automatic video generation, a separate automation must:
- detect an approved episode or a scheduled trigger,
- send the relevant files to an automation-compatible Claude/model or video-generation API,
- receive and store the rendered video,
- return a review link for creator approval.

A Claude chat connector that can read GitHub files does not automatically create a background workflow or render videos on its own. API access, video-generation access, a trigger/orchestrator and storage are separate requirements and may have costs or usage limits.

## Publishing safeguard
Videos are prepared for review. Do not upload, schedule, edit or delete channel content until the creator explicitly approves the specific action.

## Security
Never commit API keys, OAuth secrets, access tokens or passwords. Store credentials in the automation platform's secure credential manager.
