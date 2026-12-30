# design-research

Official [`SKILL.md`](https://skills.sh) for **[bestsaas.design](https://bestsaas.design)** — teaches AI coding agents to research real shipped websites, inspect screenshots, extract Tailwind v4 tokens, and blend original design systems before writing UI code.

## Install

```bash
npx skills add aligunesv/design-research
```

## Connect the Remote MCP Server

Verified free accounts on [bestsaas.design](https://bestsaas.design/signup) include **1 personal API key and 20 monthly MCP credits** across all 15 tools.

1. Sign up or continue with Google at [bestsaas.design/signup](https://bestsaas.design/signup).
2. Generate an API key (`bsd_live_...`) at [bestsaas.design/account](https://bestsaas.design/account).
3. Add the MCP server to your editor:

### Cursor (`~/.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "bestsaas-design": {
      "url": "https://bestsaas.design/api/mcp",
      "headers": {
        "Authorization": "Bearer bsd_live_YOUR_API_KEY"
      }
    }
  }
}
```

### Claude Code

```bash
claude mcp add --transport http bestsaas-design https://bestsaas.design/api/mcp \
  --header "Authorization: Bearer bsd_live_YOUR_API_KEY"
```

### Windsurf / Codex / Other HTTP MCP Clients

See full setup guides at [bestsaas.design/mcp](https://bestsaas.design/mcp).

## Included Workflow

1. **Research** — `search_designs`, `search_ui_sections`, `get_design_details` (real screenshots attached)
2. **Synthesize** — `blend_design_system` or `get_design_md` to generate one original `DESIGN.md` with Tailwind v4 `@theme` and WCAG AA contrast audit
3. **Source** — `search_components`, `search_icons`, `search_skills`
4. **Ship cleanly** — strict anti-slop discipline (no centered icon boxes, no unrequested neon gradients, tight headlines, verified contrast)

## Free Web Tools (No Signup)

- [Hex Color Palette Matcher (CIE Lab ΔE)](https://bestsaas.design/tools/hex-color-palette-matcher)
- [`DESIGN.md` / `CLAUDE.md` / `AGENTS.md` / `.cursorrules` Generator](https://bestsaas.design/tools/design-md-generator)
- [Tailwind v4 `@theme` & WCAG Contrast Generator](https://bestsaas.design/tools/tailwind-v4-theme-generator)

## License

MIT © [Ali Gunes](https://bestsaas.design)
