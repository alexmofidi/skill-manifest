# skill-manifest: the Skill Manifest hub in Claude Code

A Claude Code plugin that connects the hub's MCP server (ADR 0035). It adds:

- **The `skill-manifest` MCP server** (remote, HTTP, at the hub's `/mcp/signin` address, so Claude Code lists it as needing authentication; sign in once): search, read and compare the hub's curated catalog of skills, agents, prompts, workflows, MCP servers and plugins for free; `install_component` gives the files to install; with a member sign-in, ranked picks (`recommend_for_task`) and research reports (`research_report`, `get_job`), and paid jobs: setup reviews (`review_setup`), custom skills (`build_skill`) and setup designs as change sets (`design_setup`).
- **Six prompts** (`setup-project`, `find-skills`, `build-skill`, and for content creators `video-from-idea`, `repurpose`, `content-week`): type `/` and look for them with (MCP) after the name. They run on your own model and use only the free tools.
- **The `use-the-hub` skill**: Claude checks the hub before it invents a skill or workflow or searches the web for add-ons, searches without a warm-up call, stops after a good hit, and asks before any paid tool. The server serves the same skill over MCP (`skill://use-the-hub/SKILL.md`) for clients that support MCP skills, so users without the plugin get it too. The server also serves catalog skills over MCP: a few picks in its skill list, and any reviewed, openly licensed skill at the `skill_uri` that `get_component` gives (`skill://catalog/<id>/<name>/SKILL.md`), loaded without writing files.
- **The `/hub` command**: `/skill-manifest:hub code review` searches the hub.

## Install

Inside Claude Code:

```
/plugin marketplace add alexmofidi/skill-manifest
/plugin install skill-manifest@skill-manifest
```

On Claude Code 2.1.275 or later the one-step form also works: `/plugin install skill-manifest --marketplace alexmofidi/skill-manifest`.

Claude Code asks for one value, which can stay as it is for the public site:

- **Hub address**: defaults to `https://skillmanifest.co` (no trailing slash). Change it only to point at a private hub; that hub's Connect to Claude Code page shows its address.

Then `claude mcp list` shows `skill-manifest` as **Needs authentication**. Sign in with `/mcp` inside Claude Code (or `claude mcp login skill-manifest` in a terminal) and approve once in the browser. The plugin has no key field: Claude Code turns its OAuth fallback off when an `Authorization` header is configured, so a key header would block the sign-in. For CI and `claude -p` use a member key without the plugin (below).

## Without the plugin

The hub's Connect to Claude Code page gives the one-line install:

```
claude mcp add --transport http --scope user skill-manifest https://skillmanifest.co/mcp --header "Authorization: Bearer acw_..."
```

Leave out `--header …` and use `https://skillmanifest.co/mcp` for free search only, or use `https://skillmanifest.co/mcp/signin` to sign in. More: https://skillmanifest.co/developers.

## Privacy

The server receives your search words and questions. With a key, AI calls are charged to your hub account's daily AI allowance and saved like your other assistant conversations (research reports appear in your Explore assistant history). The hub's privacy page is at `<hub address>/privacy`.
