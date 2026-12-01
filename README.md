# BoostKit Performance Evaluation

<!-- DASHBOARD:START -->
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

新增或迁移软件时，请参考 [软件测试接入指南](doc/SOFTWARE_INTEGRATION.md)
