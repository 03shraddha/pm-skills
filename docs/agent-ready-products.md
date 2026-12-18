# Agent-ready products

Why the skills cover agent users as well as human users. See the [README](../README.md) for the skills.

**building for 2026:** products now need to serve two kinds of users: humans through a UI, and AI agents through structured interfaces. agents need:

- a REST or GraphQL API with machine-readable responses (no scraping UIs)
- an MCP server so orchestrators like Claude or Cursor can call your product as a tool
- structured JSON outputs they can parse without regex hacks
- atomic endpoints that do one thing, not bundled workflows
- auth that doesn't require a browser session

notion without MCP, figma without a proper API: agents can't use them. these skills are updated to help PMs design for both surfaces.
