---
description: Search the Skill Manifest hub for skills, agents, prompts, workflows and MCP servers
argument-hint: "[what you need]"
---

Search the Skill Manifest hub with the skill-manifest MCP server's `search_catalog` tool for: $ARGUMENTS

If nothing was given, call `list_categories` and show what the hub covers instead.

Show the best matches as a short list: name, type, whether it is reviewed, and one line on why it fits. Then offer to read the best one with `get_component`, or show the files to install with `install_component` or to compare the top two with `compare_components`. Don't install anything until I say which one I want, and show me the file list and install facts before you write a file.
