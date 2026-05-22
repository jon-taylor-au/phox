# Architecture

## Layers
1. Data layer: AustLII + Federal Register APIs
2. MCP layer: Python servers exposing legal search as tools
3. Plugin layer: claude-for-legal skills adapted for AU jurisdiction
4. Frontend layer: React workbench UI

## Port assignments
- 8100: mcp-austlii
- 8101: mcp-legislation
- 8102: frontend

## Migration
On new machine: git clone, cp .env.example .env, docker compose up -d
