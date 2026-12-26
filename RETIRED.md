# RETIRED — fd-scraw-harness（2026-12-26）

本仓的**源发现管线领域**已收敛进 **OpenDataMCP + Facet work**，不再维护独立实现。

## 现在去哪儿

| 原来在 fd-scraw-harness | 现在 |
|---|---|
| 独立 stdio MCP server（`server.py` / `tools/`，12 工具） | **OpenDataMCP** ops 面 8 个工具（scope `data:admin`）：`source_discovery_record` / `source_discovery_list` / `source_analysis_save` / `source_manifest_validate` / `source_manifest_save` / `source_manifests` / `source_manifest_decide` / `source_coverage_check`；网关 bundle `source-discovery`（`https://mcp.finddatatech.cloud/mcp/bundle/source-discovery`）；技能 `fd-source-discovery` |
| LLM 联网搜索 / ego-browser 页面分析 / LiteLLM 起草 manifest | **Facet work** 的 ACP agent：`source-onboarding` 能力 run-card（`python -m fd_open_data_mcp.source_discovery card "<query>" [--url]` 生成 `run-card/1`，`facet work declare --card …`），按 `skills/fd-source-discovery/SKILL.md` 执行 |
| CLI `approve` / `reject` 改 status（无二次校验） | `source_manifest_decide`（仅 draft 可决策；approve 复验 DatasourceManifest YAML；重放 `invalid_state`） |
| `data/harness.db`（SQLite）状态 | central `fd_open_data` 四表 `discoveries` / `candidates` / `analyses` / `manifests`；有效历史记录已迁入（3 discoveries / 7 candidates / 2 analyses / 3 approved manifests） |
| 覆盖率（旧 sqlite / 硬编码 fd-industry-data 路径） | `source_coverage_check`（对照 crawl_sources + 非 rejected manifests） |

## 本仓变化

- 删除 `fd_scraw_harness/server.py` 与 `fd_scraw_harness/tools/`（独立 MCP server）。
- `fd-scraw-harness approve|reject` 保留命令名但只输出退役提示并退出 2；不再改任何状态。
- `data/harness.db` 及旧备份移到 `archive/`（gitignored），仅作本地归档。
- 保留 `cli.py` 其余命令 / `db.py` / 模型代码作历史参考（未删库结构定义）。

## 相关位置

- 方案与使用：`fd-open-data-mcp` 仓 `docs/source-discovery.md`、`skills/fd-source-discovery/SKILL.md`
- 迁移脚本：`fd-open-data-mcp` 仓 `scripts/migrate_harness_db.py`（harness.db → central，幂等）
- 上线记录：fd-open-data-mcp PR #8（commit `eb1b369`），镜像 `sha-eb1b369`，fd-infra-deploy `11de2ef7`