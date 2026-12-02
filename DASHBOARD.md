# 开源组件开箱优化性能看板

> - **更新时间**：`2026-12-02 11:30:30 UTC+8`
> - **对比架构**：`aarch64 vs x86_64`
> - **数据来源**：`config/categories.yaml` + `performance-results` 分支
> - **状态图例**：`🟢 ≥ 1.0000`（优于或持平 x86_64）｜ `🟠 0.8500~0.9999` ｜ `🔴 < 0.8500` ｜ `⭐` 核心组件

## 各领域进展汇总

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

**指标来源与口径说明**：
- **已注册**：来自 `config/categories.yaml` 与各 `case.yaml`（`enabled: true` 的 `(软件, 版本)` 总数，共 39 条），作为测试范围分母；**核心数**（35 款）来自 `config/dashboard.yaml`。
- **已出 Base 基线**：来自 `performance-results` 分支 Base 目录的 `comparison.json`，衡量已完成双架构开箱性能对比的覆盖率（当前 39 / 39 = 100.0%，另有 0 款单架构/待对比记录）。
- **Base ≥ 1.0**：取 `comparison.json` 中非 `neutral` 指标方向归一比值（`relative_performance`）的算术平均值 ≥ 1.0，衡量开箱状态下 `aarch64` 持平或领先 `x86_64` 的比例（当前 13 / 39 = 33.3%）。
- **Optimized**：来自 `performance-results` 分支 `optimized/` 目录的 `comparison.json`，仅同口径对比 `aarch64 / x86_64`，用于跟踪优化版双架构覆盖率与相对 Base 提升（当前 0 款，其中 ≥ 1.0：0 款）。

## 开源组件开箱性能清单

### `Acceleration` · 加速库

| 软件 | 版本 | 状态 | Base | Optimized | 指标 | 最近测试 | 链接 |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| ⭐&nbsp;**eigen** | `5.0.1` | ✅&nbsp;已出基线 | 🟢&nbsp;**1.0405** | — | 44 | 2026&#8209;11&#8209;08 | [趋势(9)](doc/dashboard/eigen-5.0.1.md)&nbsp;·&nbsp;[报告](https://github.com/opensourceways/boostkit-performance-evaluation/blob/performance-results/Acceleration/eigen/5.0.1/2026-11-08-22-57-29_42492014913-1/combined-report.md)&nbsp;·&nbsp;[CI](https://github.com/mryanzhicong/boostkit-performance-evaluation/actions/runs/42492014913) |
| ⭐&nbsp;**ultrascan** | `5.8.0` | ✅&nbsp;已出基线 | 🟠&nbsp;**0.9387** | — | 9 | 2026&#8209;11&#8209;19 | [趋势(11)](doc/dashboard/ultrascan-5.8.0.md)&nbsp;·&nbsp;[报告](https://github.com/opensourceways/boostkit-performance-evaluation/blob/performance-results/Acceleration/ultrascan/5.8.0/2026-11-19-18-27-16_44493874653-1/combined-report.md)&nbsp;·&nbsp;[CI](https://github.com/mryanzhicong/boostkit-performance-evaluation/actions/runs/44493874653) |

### `AI` · 鲲鹏 AI

| 软件 | 版本 | 状态 | Base | Optimized | 指标 | 最近测试 | 链接 |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| ⭐&nbsp;**faiss** | `1.14.3` | ✅&nbsp;已出基线 | 🟢&nbsp;**1.5809** | — | 15 | 2026&#8209;11&#8209;08 | [趋势(4)](doc/dashboard/faiss-1.14.3.md)&nbsp;·&nbsp;[报告](https://github.com/opensourceways/boostkit-performance-evaluation/blob/performance-results/AI/faiss/1.14.3/2026-11-08-03-13-22_42362468077-1/combined-report.md)&nbsp;·&nbsp;[CI](https://github.com/mryanzhicong/boostkit-performance-evaluation/actions/runs/42362468077) |
| ⭐&nbsp;**hnswlib** | `0.8.0` | ✅&nbsp;已出基线 | 🟢&nbsp;**1.0804** | — | 15 | 2026&#8209;11&#8209;12 | [趋势(3)](doc/dashboard/hnswlib-0.8.0.md)&nbsp;·&nbsp;[报告](https://github.com/opensourceways/boostkit-performance-evaluation/blob/performance-results/AI/hnswlib/0.8.0/2026-11-12-21-22-53_43214275551-1/combined-report.md)&nbsp;·&nbsp;[CI](https://github.com/mryanzhicong/boostkit-performance-evaluation/actions/runs/43214275551) |
| ⭐&nbsp;**lance** | `13.0.0` | ✅&nbsp;已出基线 | 🔴&nbsp;**0.6082** | — | 84 | 2026&#8209;11&#8209;08 | [趋势(4)](doc/dashboard/lance-13.0.0.md)&nbsp;·&nbsp;[报告](https://github.com/opensourceways/boostkit-performance-evaluation/blob/performance-results/AI/lance/13.0.0/2026-11-08-04-43-19_42409336909-1/combined-report.md)&nbsp;·&nbsp;[CI](https://github.com/mryanzhicong/boostkit-performance-evaluation/actions/runs/42409336909) |
| ⭐&nbsp;**numpy** | `2.4.3` | ✅&nbsp;已出基线 | 🟠&nbsp;**0.8991** | — | 1256 | 2026&#8209;11&#8209;08 | [趋势(3)](doc/dashboard/numpy-2.4.3.md)&nbsp;·&nbsp;[报告](https://github.com/opensourceways/boostkit-performance-evaluation/blob/performance-results/AI/numpy/2.4.3/2026-11-08-22-42-12_42485778506-1/combined-report.md)&nbsp;·&nbsp;[CI](https://github.com/mryanzhicong/boostkit-performance-evaluation/actions/runs/42485778506) |
| ⭐&nbsp;**openviking** | `0.5.0` | ✅&nbsp;已出基线 | 🟢&nbsp;**1.2117** | — | 11 | 2026&#8209;11&#8209;10 | [趋势(5)](doc/dashboard/openviking-0.5.0.md)&nbsp;·&nbsp;[报告](https://github.com/opensourceways/boostkit-performance-evaluation/blob/performance-results/AI/openviking/0.5.0/2026-11-10-20-37-31_42813872543-1/combined-report.md)&nbsp;·&nbsp;[CI](https://github.com/mryanzhicong/boostkit-performance-evaluation/actions/runs/42813872543) |
| ⭐&nbsp;**scann** | `1.4.2` | ✅&nbsp;已出基线 | 🔴&nbsp;**0.7612** | — | 15 | 2026&#8209;11&#8209;08 | [趋势(4)](doc/dashboard/scann-1.4.2.md)&nbsp;·&nbsp;[报告](https://github.com/opensourceways/boostkit-performance-evaluation/blob/performance-results/AI/scann/1.4.2/2026-11-08-04-50-25_42412532819-1/combined-report.md)&nbsp;·&nbsp;[CI](https://github.com/mryanzhicong/boostkit-performance-evaluation/actions/runs/42412532819) |

### `Bigdata` · 大数据

| 软件 | 版本 | 状态 | Base | Optimized | 指标 | 最近测试 | 链接 |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| ⭐&nbsp;**daft** | `0.7.2` | ✅&nbsp;已出基线 | 🔴&nbsp;**0.8104** | — | 22 | 2026&#8209;11&#8209;08 | [趋势(5)](doc/dashboard/daft-0.7.2.md)&nbsp;·&nbsp;[报告](https://github.com/opensourceways/boostkit-performance-evaluation/blob/performance-results/Bigdata/daft/0.7.2/2026-11-08-05-08-17_42413038656-1/combined-report.md)&nbsp;·&nbsp;[CI](https://github.com/mryanzhicong/boostkit-performance-evaluation/actions/runs/42413038656) |
| ⭐&nbsp;**flink** | `1.16.3` | ✅&nbsp;已出基线 | 🔴&nbsp;**0.0626** | — | 46 | 2026&#8209;11&#8209;06 | [趋势(3)](doc/dashboard/flink-1.16.3.md)&nbsp;·&nbsp;[报告](https://github.com/opensourceways/boostkit-performance-evaluation/blob/performance-results/Bigdata/flink/1.16.3/2026-11-06-08-45-09_42098418166-1/combined-report.md)&nbsp;·&nbsp;[CI](https://github.com/mryanzhicong/boostkit-performance-evaluation/actions/runs/42098418166) |
| ⭐&nbsp;**kafka** | `2.5.0` | ✅&nbsp;已出基线 | 🟠&nbsp;**0.8541** | — | 2 | 2026&#8209;11&#8209;20 | [趋势(9)](doc/dashboard/kafka-2.5.0.md)&nbsp;·&nbsp;[报告](https://github.com/opensourceways/boostkit-performance-evaluation/blob/performance-results/Bigdata/kafka/2.5.0/2026-11-20-04-06-47_44604535352-1/combined-report.md)&nbsp;·&nbsp;[CI](https://github.com/mryanzhicong/boostkit-performance-evaluation/actions/runs/44604535352) |
| ⭐&nbsp;**ray** | `2.55.1` | ✅&nbsp;已出基线 | 🟠&nbsp;**0.9144** | — | 1 | 2026&#8209;11&#8209;08 | [趋势(5)](doc/dashboard/ray-2.55.1.md)&nbsp;·&nbsp;[报告](https://github.com/opensourceways/boostkit-performance-evaluation/blob/performance-results/Bigdata/ray/2.55.1/2026-11-08-09-16-31_42432702728-1/combined-report.md)&nbsp;·&nbsp;[CI](https://github.com/mryanzhicong/boostkit-performance-evaluation/actions/runs/42432702728) |

### `Database` · 数据库

| 软件 | 版本 | 状态 | Base | Optimized | 指标 | 最近测试 | 链接 |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| ⭐&nbsp;**mysql** | `8.0.43` | ✅&nbsp;已出基线 | 🔴&nbsp;**0.6245** | — | 36 | 2026&#8209;11&#8209;13 | [趋势(6)](doc/dashboard/mysql-8.0.43.md)&nbsp;·&nbsp;[报告](https://github.com/opensourceways/boostkit-performance-evaluation/blob/performance-results/Database/mysql/8.0.43/2026-11-13-16-32-01_43380442396-1/combined-report.md)&nbsp;·&nbsp;[CI](https://github.com/mryanzhicong/boostkit-performance-evaluation/actions/runs/43380442396) |
| ⭐&nbsp;**oceanbase** | `4.2.5.6` | ✅&nbsp;已出基线 | 🔴&nbsp;**0.8380** | — | 48 | 2026&#8209;10&#8209;14 | [趋势(2)](doc/dashboard/oceanbase-4.2.5.6.md)&nbsp;·&nbsp;[报告](https://github.com/opensourceways/boostkit-performance-evaluation/blob/performance-results/Database/oceanbase/4.2.5.6/2026-10-14-15-38-00_38521075145-1/combined-report.md)&nbsp;·&nbsp;[CI](https://github.com/mryanzhicong/boostkit-performance-evaluation/actions/runs/38521075145) |
| ⭐&nbsp;**redis** | `7.0.15` | ✅&nbsp;已出基线 | 🟢&nbsp;**2.2921** | — | 6 | 2026&#8209;11&#8209;12 | [趋势(4)](doc/dashboard/redis-7.0.15.md)&nbsp;·&nbsp;[报告](https://github.com/opensourceways/boostkit-performance-evaluation/blob/performance-results/Database/redis/7.0.15/2026-11-12-19-43-21_43208739438-1/combined-report.md)&nbsp;·&nbsp;[CI](https://github.com/mryanzhicong/boostkit-performance-evaluation/actions/runs/43208739438) |
| ⭐&nbsp;**rocksdb** | `6.26.1` | ✅&nbsp;已出基线 | 🔴&nbsp;**0.8080** | — | 6 | 2026&#8209;11&#8209;19 | [趋势(4)](doc/dashboard/rocksdb-6.26.1.md)&nbsp;·&nbsp;[报告](https://github.com/opensourceways/boostkit-performance-evaluation/blob/performance-results/Database/rocksdb/6.26.1/2026-11-19-21-51-16_44532692100-1/combined-report.md)&nbsp;·&nbsp;[CI](https://github.com/mryanzhicong/boostkit-performance-evaluation/actions/runs/44532692100) |

### `HPC` · 搜推广

| 软件 | 版本 | 状态 | Base | Optimized | 指标 | 最近测试 | 链接 |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| ⭐&nbsp;**folly** | `2022.11.14.00` | ✅&nbsp;已出基线 | 🔴&nbsp;**0.8048** | — | 560 | 2026&#8209;11&#8209;13 | [趋势(2)](doc/dashboard/folly-2022.11.14.00.md)&nbsp;·&nbsp;[报告](https://github.com/opensourceways/boostkit-performance-evaluation/blob/performance-results/HPC/folly/2022.11.14.00/2026-11-13-08-52-04_43309743549-1/combined-report.md)&nbsp;·&nbsp;[CI](https://github.com/mryanzhicong/boostkit-performance-evaluation/actions/runs/43309743549) |
| ⭐&nbsp;**jemalloc** | `5.4.0` | ✅&nbsp;已出基线 | 🔴&nbsp;**0.6916** | — | 15 | 2026&#8209;11&#8209;08 | [趋势(3)](doc/dashboard/jemalloc-5.4.0.md)&nbsp;·&nbsp;[报告](https://github.com/opensourceways/boostkit-performance-evaluation/blob/performance-results/HPC/jemalloc/5.4.0/2026-11-08-15-13-29_42454821345-1/combined-report.md)&nbsp;·&nbsp;[CI](https://github.com/mryanzhicong/boostkit-performance-evaluation/actions/runs/42454821345) |
| ⭐&nbsp;**protobuf** | `33.0` | ✅&nbsp;已出基线 | 🔴&nbsp;**0.8024** | — | 168 | 2026&#8209;11&#8209;13 | [趋势(2)](doc/dashboard/protobuf-33.0.md)&nbsp;·&nbsp;[报告](https://github.com/opensourceways/boostkit-performance-evaluation/blob/performance-results/HPC/protobuf/33.0/2026-11-13-05-07-45_43302797137-1/combined-report.md)&nbsp;·&nbsp;[CI](https://github.com/mryanzhicong/boostkit-performance-evaluation/actions/runs/43302797137) |
| ⭐&nbsp;**snappy** | `1.2.2` | ✅&nbsp;已出基线 | 🟢&nbsp;**1.0793** | — | 3 | 2026&#8209;11&#8209;13 | [趋势(6)](doc/dashboard/snappy-1.2.2.md)&nbsp;·&nbsp;[报告](https://github.com/opensourceways/boostkit-performance-evaluation/blob/performance-results/HPC/snappy/1.2.2/2026-11-13-05-22-04_43307381728-1/combined-report.md)&nbsp;·&nbsp;[CI](https://github.com/mryanzhicong/boostkit-performance-evaluation/actions/runs/43307381728) |
| ⭐&nbsp;**sonic-cpp** | `69deb02` | ✅&nbsp;已出基线 | 🔴&nbsp;**0.7794** | — | 47 | 2026&#8209;11&#8209;13 | [趋势(3)](doc/dashboard/sonic-cpp-69deb02.md)&nbsp;·&nbsp;[报告](https://github.com/opensourceways/boostkit-performance-evaluation/blob/performance-results/HPC/sonic-cpp/69deb02/2026-11-13-09-26-09_43343305031-1/combined-report.md)&nbsp;·&nbsp;[CI](https://github.com/mryanzhicong/boostkit-performance-evaluation/actions/runs/43343305031) |
| ⭐&nbsp;**sonic-go** | `1.15.2` | ✅&nbsp;已出基线 | 🟢&nbsp;**1.1989** | — | 72 | 2026&#8209;11&#8209;13 | [趋势(3)](doc/dashboard/sonic-go-1.15.2.md)&nbsp;·&nbsp;[报告](https://github.com/opensourceways/boostkit-performance-evaluation/blob/performance-results/HPC/sonic-go/1.15.2/2026-11-13-14-33-27_43378288883-1/combined-report.md)&nbsp;·&nbsp;[CI](https://github.com/mryanzhicong/boostkit-performance-evaluation/actions/runs/43378288883) |
| ⭐&nbsp;**zstd** | `1.5.7` | ✅&nbsp;已出基线 | 🟠&nbsp;**0.8818** | — | 3 | 2026&#8209;11&#8209;13 | [趋势(6)](doc/dashboard/zstd-1.5.7.md)&nbsp;·&nbsp;[报告](https://github.com/opensourceways/boostkit-performance-evaluation/blob/performance-results/HPC/zstd/1.5.7/2026-11-13-04-40-44_43299239650-1/combined-report.md)&nbsp;·&nbsp;[CI](https://github.com/mryanzhicong/boostkit-performance-evaluation/actions/runs/43299239650) |
| lz4 | `1.9.4` | ✅&nbsp;已出基线 | 🔴&nbsp;**0.8324** | — | 3 | 2026&#8209;11&#8209;13 | [趋势(3)](doc/dashboard/lz4-1.9.4.md)&nbsp;·&nbsp;[报告](https://github.com/opensourceways/boostkit-performance-evaluation/blob/performance-results/HPC/lz4/1.9.4/2026-11-13-04-28-52_43298699901-1/combined-report.md)&nbsp;·&nbsp;[CI](https://github.com/mryanzhicong/boostkit-performance-evaluation/actions/runs/43298699901) |

### `Media` · 媒体

| 软件 | 版本 | 状态 | Base | Optimized | 指标 | 最近测试 | 链接 |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| ⭐&nbsp;**libavif** | `0.9.3` | ✅&nbsp;已出基线 | 🟠&nbsp;**0.9629** | — | 6 | 2026&#8209;11&#8209;11 | [趋势(2)](doc/dashboard/libavif-0.9.3.md)&nbsp;·&nbsp;[报告](https://github.com/opensourceways/boostkit-performance-evaluation/blob/performance-results/Media/libavif/0.9.3/2026-11-11-09-28-08_42938650263-1/combined-report.md)&nbsp;·&nbsp;[CI](https://github.com/mryanzhicong/boostkit-performance-evaluation/actions/runs/42938650263) |
| ⭐&nbsp;**libwebp** | `1.2.1` | ✅&nbsp;已出基线 | 🟠&nbsp;**0.9763** | — | 2 | 2026&#8209;11&#8209;11 | [趋势(2)](doc/dashboard/libwebp-1.2.1.md)&nbsp;·&nbsp;[报告](https://github.com/opensourceways/boostkit-performance-evaluation/blob/performance-results/Media/libwebp/1.2.1/2026-11-11-09-22-45_42937534929-1/combined-report.md)&nbsp;·&nbsp;[CI](https://github.com/mryanzhicong/boostkit-performance-evaluation/actions/runs/42937534929) |
| ⭐&nbsp;**opencv** | `4.10.0` | ✅&nbsp;已出基线 | 🟢&nbsp;**1.4781** | — | 3 | 2026&#8209;11&#8209;06 | [趋势(2)](doc/dashboard/opencv-4.10.0.md)&nbsp;·&nbsp;[报告](https://github.com/opensourceways/boostkit-performance-evaluation/blob/performance-results/Media/opencv/4.10.0/2026-11-06-20-56-50_42220652856-1/combined-report.md)&nbsp;·&nbsp;[CI](https://github.com/mryanzhicong/boostkit-performance-evaluation/actions/runs/42220652856) |
| ffmpeg | `7.1.1` | ✅&nbsp;已出基线 | 🟢&nbsp;**1.1084** | — | 3 | 2026&#8209;11&#8209;19 | [趋势(2)](doc/dashboard/ffmpeg-7.1.1.md)&nbsp;·&nbsp;[报告](https://github.com/opensourceways/boostkit-performance-evaluation/blob/performance-results/Media/ffmpeg/7.1.1/2026-11-19-20-57-39_44524662736-1/combined-report.md)&nbsp;·&nbsp;[CI](https://github.com/mryanzhicong/boostkit-performance-evaluation/actions/runs/44524662736) |
| x265 | `4.2` | ✅&nbsp;已出基线 | 🔴&nbsp;**0.8480** | — | 24 | 2026&#8209;11&#8209;20 | [趋势(5)](doc/dashboard/x265-4.2.md)&nbsp;·&nbsp;[报告](https://github.com/opensourceways/boostkit-performance-evaluation/blob/performance-results/Media/x265/4.2/2026-11-20-03-50-12_44546527627-1/combined-report.md)&nbsp;·&nbsp;[CI](https://github.com/mryanzhicong/boostkit-performance-evaluation/actions/runs/44546527627) |

### `Middleware` · 应用中间件

| 软件 | 版本 | 状态 | Base | Optimized | 指标 | 最近测试 | 链接 |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| ⭐&nbsp;**brpc** | `1.17.0` | ✅&nbsp;已出基线 | 🟢&nbsp;**1.2745** | — | 47 | 2026&#8209;11&#8209;13 | [趋势(7)](doc/dashboard/brpc-1.17.0.md)&nbsp;·&nbsp;[报告](https://github.com/opensourceways/boostkit-performance-evaluation/blob/performance-results/Middleware/brpc/1.17.0/2026-11-13-09-08-34_43340642247-1/combined-report.md)&nbsp;·&nbsp;[CI](https://github.com/mryanzhicong/boostkit-performance-evaluation/actions/runs/43340642247) |
| ⭐&nbsp;**envoy** | `1.38.6` | ✅&nbsp;已出基线 | 🔴&nbsp;**0.4323** | — | 8 | 2026&#8209;11&#8209;16 | [趋势(18)](doc/dashboard/envoy-1.38.6.md)&nbsp;·&nbsp;[报告](https://github.com/opensourceways/boostkit-performance-evaluation/blob/performance-results/Middleware/envoy/1.38.6/2026-11-16-17-31-11_43839757736-1/combined-report.md)&nbsp;·&nbsp;[CI](https://github.com/mryanzhicong/boostkit-performance-evaluation/actions/runs/43839757736) |

### `Others` · 其他

| 软件 | 版本 | 状态 | Base | Optimized | 指标 | 最近测试 | 链接 |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| ⭐&nbsp;**unixbench** | `6.0.1` | ✅&nbsp;已出基线 | 🟢&nbsp;**1.2516** | — | 26 | 2026&#8209;11&#8209;12 | [趋势(7)](doc/dashboard/unixbench-6.0.1.md)&nbsp;·&nbsp;[报告](https://github.com/opensourceways/boostkit-performance-evaluation/blob/performance-results/Others/unixbench/6.0.1/2026-11-12-20-53-41_43213001323-1/combined-report.md)&nbsp;·&nbsp;[CI](https://github.com/mryanzhicong/boostkit-performance-evaluation/actions/runs/43213001323) |

### `Toolchain` · 编译器工具链

| 软件 | 版本 | 状态 | Base | Optimized | 指标 | 最近测试 | 链接 |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| ⭐&nbsp;**bishengjdk** | `21.0.9` | ✅&nbsp;已出基线 | 🟢&nbsp;**1.1904** | — | 4 | 2026&#8209;11&#8209;13 | [趋势(3)](doc/dashboard/bishengjdk-21.0.9.md)&nbsp;·&nbsp;[报告](https://github.com/opensourceways/boostkit-performance-evaluation/blob/performance-results/Toolchain/bishengjdk/21.0.9/2026-11-13-04-16-04_43261442723-1/combined-report.md)&nbsp;·&nbsp;[CI](https://github.com/mryanzhicong/boostkit-performance-evaluation/actions/runs/43261442723) |
| ⭐&nbsp;**gcc** | `12.5.0` | ✅&nbsp;已出基线 | 🟠&nbsp;**0.9160** | — | 1 | 2026&#8209;11&#8209;13 | [趋势(1)](doc/dashboard/gcc-12.5.0.md)&nbsp;·&nbsp;[报告](https://github.com/opensourceways/boostkit-performance-evaluation/blob/performance-results/Toolchain/gcc/12.5.0/2026-11-13-04-08-25_43259497056-1/combined-report.md)&nbsp;·&nbsp;[CI](https://github.com/mryanzhicong/boostkit-performance-evaluation/actions/runs/43259497056) |
| ⭐&nbsp;**gcc** | `14.4.0` | ✅&nbsp;已出基线 | 🟠&nbsp;**0.9244** | — | 1 | 2026&#8209;11&#8209;13 | [趋势(2)](doc/dashboard/gcc-14.4.0.md)&nbsp;·&nbsp;[报告](https://github.com/opensourceways/boostkit-performance-evaluation/blob/performance-results/Toolchain/gcc/14.4.0/2026-11-13-04-08-25_43259497056-1/combined-report.md)&nbsp;·&nbsp;[CI](https://github.com/mryanzhicong/boostkit-performance-evaluation/actions/runs/43259497056) |
| ⭐&nbsp;**glibc** | `2.44` | ✅&nbsp;已出基线 | 🟠&nbsp;**0.9935** | — | 4 | 2026&#8209;11&#8209;19 | [趋势(12)](doc/dashboard/glibc-2.44.md)&nbsp;·&nbsp;[报告](https://github.com/opensourceways/boostkit-performance-evaluation/blob/performance-results/Toolchain/glibc/2.44/2026-11-19-22-40-14_44541877111-1/combined-report.md)&nbsp;·&nbsp;[CI](https://github.com/mryanzhicong/boostkit-performance-evaluation/actions/runs/44541877111) |
| ⭐&nbsp;**golang** | `1.26.9` | ✅&nbsp;已出基线 | 🟠&nbsp;**0.9454** | — | 20 | 2026&#8209;11&#8209;13 | [趋势(2)](doc/dashboard/golang-1.26.9.md)&nbsp;·&nbsp;[报告](https://github.com/opensourceways/boostkit-performance-evaluation/blob/performance-results/Toolchain/golang/1.26.9/2026-11-13-12-15-38_43360793600-1/combined-report.md)&nbsp;·&nbsp;[CI](https://github.com/mryanzhicong/boostkit-performance-evaluation/actions/runs/43360793600) |
| ⭐&nbsp;**python** | `3.14.3` | ✅&nbsp;已出基线 | 🔴&nbsp;**0.6839** | — | 112 | 2026&#8209;11&#8209;08 | [趋势(4)](doc/dashboard/python-3.14.3.md)&nbsp;·&nbsp;[报告](https://github.com/opensourceways/boostkit-performance-evaluation/blob/performance-results/Toolchain/python/3.14.3/2026-11-08-21-34-43_42476884540-1/combined-report.md)&nbsp;·&nbsp;[CI](https://github.com/mryanzhicong/boostkit-performance-evaluation/actions/runs/42476884540) |
| gocrc | `1.24.6` | ✅&nbsp;已出基线 | 🟢&nbsp;**1.0470** | — | 4 | 2026&#8209;11&#8209;09 | [趋势(3)](doc/dashboard/gocrc-1.24.6.md)&nbsp;·&nbsp;[报告](https://github.com/opensourceways/boostkit-performance-evaluation/blob/performance-results/Toolchain/gocrc/1.24.6/2026-11-09-03-21-16_42514173086-1/combined-report.md)&nbsp;·&nbsp;[CI](https://github.com/mryanzhicong/boostkit-performance-evaluation/actions/runs/42514173086) |

---

由 `python3 framework/generate_dashboard.py` 自动生成。
