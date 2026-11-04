# Skill Manifest for Claude Code

The official Claude Code plugin for [Skill Manifest](https://skillmanifest.co): a curated, reviewed catalog of skills, agents, prompts, workflows, MCP servers and plugins.

## Install

Inside Claude Code:

```
/plugin marketplace add alexmofidi/skill-manifest
/plugin install skill-manifest@skill-manifest
```

Then sign in once with `/mcp` (searching is free without signing in).

## What you get

- **The `skill-manifest` MCP server:** search, read, compare and install catalog items; with a sign-in, ranked picks for a whole task and research reports.
- **Six prompts:** `setup-project`, `find-skills`, `build-skill`, `video-from-idea`, `repurpose`, `content-week`.
- **The `use-the-hub` skill**, so Claude checks the hub before writing a skill or searching the web for add-ons.
- **The `/skill-manifest:hub` command**, for example `/skill-manifest:hub code review`.

Details are in [plugins/skill-manifest/README.md](plugins/skill-manifest/README.md). Without the plugin, see https://skillmanifest.co/connect.

## Licence

MIT. Items found through the hub keep their own licences, and each one names its original source.
