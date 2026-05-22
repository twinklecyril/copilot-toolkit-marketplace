# Copilot Toolkit Marketplace

Plugin marketplace for GitHub Copilot CLI — curated skills and tools for the Fabric DW PM team.

## Available Plugins

| Plugin | Description |
| --- | --- |
| `dw-pm-chief-of-staff` | AI chief-of-staff for DW PM — CUJ templates, spec guidance, stakeholder context |

## Usage

```bash
# Add this marketplace
/plugin marketplace add copilot-toolkit-marketplace@twinklecyril

# Install a plugin
/plugin install dw-pm-chief-of-staff@copilot-toolkit-marketplace
```

## Adding New Plugins

Each plugin is a folder at the root with this structure:

```
plugin-name/
├── README.md           # Description and install instructions
├── .mcp.json           # (Optional) MCP server configuration
└── skills/
    └── skill-name/
        └── SKILL.md    # Skill instructions for Copilot CLI
```
