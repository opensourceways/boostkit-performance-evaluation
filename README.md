# BoostKit Performance Evaluation

<!-- DASHBOARD:START -->
## 性能总览（`aarch64 vs x86_64`）

> 更新时间：`2026-12-02 11:14:39 UTC+8` ｜ 已出 Base 基线：**39 / 39**（100.0%）｜ Base ≥ 1.0：**13 / 39**（33.3%）

| 领域（英文） | 领域（中文） | 已注册 | 核心数 | 已出 Base 基线 | Base ≥ 1.0 | Optimized | Base 均分 |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `Acceleration` | 加速库 | 2 | 2 | 2 | 1 | 0 | 0.9896 |
| `AI` | 鲲鹏 AI | 6 | 6 | 6 | 3 | 0 | 1.0236 |
| `Bigdata` | 大数据 | 4 | 4 | 4 | 0 | 0 | 0.6604 |
| `Database` | 数据库 | 4 | 4 | 4 | 1 | 0 | 1.1406 |
| `HPC` | 搜推广 | 8 | 7 | 8 | 2 | 0 | 0.8838 |
| `Media` | 媒体 | 5 | 3 | 5 | 2 | 0 | 1.0747 |
| `Middleware` | 应用中间件 | 2 | 2 | 2 | 1 | 0 | 0.8534 |
| `Others` | 其他 | 1 | 1 | 1 | 1 | 0 | 1.2516 |
| `Toolchain` | 编译器工具链 | 7 | 6 | 7 | 2 | 0 | 0.9572 |
| **Total** | **总计** | **39** | **35** | **39** | **13** | **0** | **0.9597** |

👉 **[查看完整 39 款组件清单与历史趋势 → DASHBOARD.md](DASHBOARD.md)**（本地刷新：`python3 framework/generate_dashboard.py --history-dir doc/dashboard --readme README.md`）
<!-- DASHBOARD:END -->

本项目通过 GitHub Actions 在专用 Runner 上运行开源软件的 x86_64 与 aarch64 性能测试，生成单架构结果和跨架构报告。软件注册在 `config/categories.yaml`，各软件的版本、测试入口和指标由其 `case.yaml` 声明。

## 工作流

| 工作流 | 用途 | 结果去向 |
| :--- | :--- | :--- |
| [Blue: Manual performance evaluation](.github/workflows/performance-test-blue.yml) | 正式性能测试（双架构构建、运行、汇总） | 完整结果保留在 Runner 本地并上传 Artifact；精简历史写入 `performance-results` 分支 |
| [Update performance dashboard](.github/workflows/update-dashboard.yml) | 自动更新性能看板 | 基于 `config/categories.yaml` 与 `performance-results` 分支自动刷新 `README.md`、`DASHBOARD.md` 和 `doc/dashboard/` 并提交 PR |

## Runner 要求

Runner 标签统一在 [config/defaults.yaml](config/defaults.yaml) 中维护。

## 本地校验与软件接入

```bash
python3 -m pip install 'PyYAML==6.0.2' 'pytest>=8.0,<10.0'
python3 framework/catalog.py validate
python3 -m pytest framework/tests
```

新增或迁移软件时，请参考 [软件测试接入指南](doc/SOFTWARE_INTEGRATION.md)。
