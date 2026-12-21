# agentkit-library

通用的 rule 和 skill，給 Claude Code、Codex、omp 用（透過 `kit`）。

    rules/    一條規則一個 .md
    skills/   一個 skill 一個資料夾（SKILL.md）
    agents/   做好的 agent（`kit run <名字>`）：hello 是測試用的，`kit run hello` 開起來第一行會說「我是 hello agent」
    mcp/      MCP 伺服器的設定（一個 .yaml 一個）
    plugins/  外掛（skill、hook、MCP 一起）

從別人的 repo 收來的 skill 和外掛（`kit collect`），出處、版本和授權記在 third_party.lock。

用法：先照 agentkit 的說明裝好 kit，再 `kit init https://github.com/jayweihung/agentkit-library`；之後 `kit sync` 拿新版。

這裡只放通用內容，不放任何公司或個人的資訊。
