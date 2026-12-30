---
name: shotstack
description: |
  Create and render videos, poll render status, and upload local source files via the
  Shotstack API. Use when generating clips, building automated video pipelines,
  uploading footage/audio/images to use in an Edit, or orchestrating cloud video
  renders from a script, agent, or CI workflow.
  NOT for: real-time streaming, or live broadcasting.
license: Apache-2.0
---

# Shotstack CLI

Read this file in full. If any required reading is truncated, retrieve the missing sections before continuing.

## Before composing or changing an Edit

1. **Establish the brief.** For an open-ended first video, read [onboarding](references/onboarding.md), ask the unanswered questions together and wait. Skip discovery when the brief is clear or the user gives you creative freedom.
2. **Read the [authoring guide](shared/agent-core.md) in full** before writing Edit JSON.
3. **For creative briefs, read [motion](references/motion.md) and the [HTML5 effects palette](references/html5-effects.md) before choosing a visual direction or asset type.** Decide what should move and how it should feel. Use built-in motion for simple entrances and camera moves, SVG for shapes, and HTML5 for effects such as animated masks, procedural waves or choreography across elements.
4. **For edits timed to music, read [beat sync](references/beat-sync.md) before setting any timing.** Get the track first. Run `shotstack analyze <url> --output json > map.json` and derive cuts and accents from the measured bars and beats, even for a track with a specified tempo.

For CLI-only tasks such as polling a render, go straight to the version check and [command reference](references/cli.md).

## Check versions once per session

This skill is version **0.17.5** and needs `@shotstack/cli` **0.17.4** or later. Before the first `shotstack` command in a session:

1. Run `shotstack --version`. If it is older than 0.17.4, tell the user: it refuses clips that overlap on one track, which render correctly, until they run `npm install -g @shotstack/cli@latest`.
2. Run `npm view @shotstack/cli version`. If it is newer than this skill's version, tell the user an update is available and ask whether to install it. Only on a yes, run `npx skills update shotstack -y` and `npm install -g @shotstack/cli@latest`. Never update without asking. `npx skills check` is not a read-only check: it installs the update.

If a check fails (no network, no npm, a sandbox), skip it and carry on.

## Prepare assets

- [Upload local files](references/ingest.md) with `shotstack ingest upload <file> --watch`. Use the ready source URL. [Sample media](references/asset-library.md) is available for placeholders.
- Read [generation](references/generation.md) before writing prompts. Check model availability and options with `shotstack models` and `shotstack models <id>`.
- **Generation costs credits even on stage.** Before generating, run the matching `shotstack generate` command with `--quote`, tell the user the model and quoted credits (including any “up to” qualifier) and wait for approval. Retrying a failed generation incurs another charge.

## Compose

Use [timeline](references/timeline.md) for layering and audio, [positioning](references/positioning.md) for sizing, [fonts](references/fonts.md) for type and [captions](references/caption.md) for transcription. For custom artwork see [SVG](references/svg.md). For HTML5 read the [runtime rules](references/html5.md) and use the [animation examples](references/html5-snippets.md).

## Validate, inspect and hand off

Use the terminal CLI. See [commands and examples](references/cli.md) for authentication, environments, templates, uploads, generation, preview, export and exit codes. Use `shotstack <command> --help` for current flags, `--output json` for parsing and `--watch` for polling.

1. Run `shotstack validate <file>` before every render. Fix any errors and validate again.
2. **Check frames before a v1 render.** Run `shotstack inspect <file> --at <times>` at cuts, accents and word hits. Open every sheet and check the layout and timing. If inspect finds no browser, tell the user and hand off with `shotstack studio <file>` instead of rendering unchecked.
3. For music use `shotstack inspect <file> --bars map.json`. Inspect source footage before timing a cue to an event in it.
4. Default to `shotstack studio <file>` for creative review. Share the printed link and explain that the user can edit and click Render in the browser. Use `--no-open` for a link only. Validation, inspection of local edits and Studio previews need no key.
5. For an MP4, use `shotstack render <file> --env stage --watch` for a free watermarked review copy. Production (`--env v1`, the CLI default) costs credits. Share the finished MP4 and Studio link. See [troubleshooting](references/troubleshooting.md) for failures.
