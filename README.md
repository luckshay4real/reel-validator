# reel-validator

A Claude skill that checks an Instagram reel before you post it. Give Claude your script, caption, on-screen text or cover idea, and it scores them on 12 checks, writes the fix for every fail, and checks again until everything passes.

Made by @aiwithlakshay. The checks come from an audit of 119 of my own posts (only 18% crossed 10K views).

## Install

**claude.ai or the Claude desktop app:** download `reel-validator.zip` (green Code button > Download ZIP also works, then zip the `reel-validator` folder on its own). Turn on code execution first: Settings > Capabilities > Code execution and file creation. Then either:
- click **Plugins** in the sidebar (or go to claude.ai/plugins), click **Add**, choose **Upload plugin** and upload the zip, or
- if your sidebar shows **Customize** instead: Customize > Skills > **+** > Create skill > **Upload a skill**.

**Claude Code:** copy the `reel-validator` folder into `~/.claude/skills/` (all projects) or `.claude/skills/` inside one project.

## Use

Paste your reel draft and say: "check this reel". The first time, it asks who the reel is for and which accounts you benchmark against.

## What it checks

The hook in the first 3 seconds, AI-sounding lines, whether someone would send it to a friend, length and loops, one idea, facts, the CTA, completeness, freshness and headline, the silent first frame, what the comment earns, and a reason to follow.

A PASS means the reel is ready to post. It is not a views forecast.

## License

MIT. Use it, change it, share it.
