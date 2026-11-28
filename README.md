# 边缘镜像缓存节点

断网前在边缘节点预取容器镜像的缓存页。Flask 提供网页与 JSON API，镜像清单、
各层摘要与大小都内置在仓库中；缓存目录与配额由 Docker Compose 挂载与注入。

## 功能对照

| 需求 | 实现 |
| --- | --- |
| 内置多镜像清单，列出各层摘要和大小 | `catalog/catalog.yaml`，由 `scripts/generate_catalog.py` 生成；9 个层、6 个镜像，层被多个镜像共用 |
| 网页发起 / 取消拉取 | `POST /api/pulls`、`POST /api/pulls/<id>/cancel`，页面按钮 |
| 标记哪些齐备镜像要保留 | `POST /api/images/<name>/retain`；只能保留已齐备镜像，保留状态持久化到 `pins.json` |
| 层复制写入部分数据后暂停，再手动放行 | `POST /api/layers/<digest>/pause`（可带 `after_bytes`）、`/resume` |
| 受理前为整份镜像留足空间 | 拉取受理时一次性预留该镜像尚未缓存的层 |
| 完整层与在途预留按摘要只计一次 | 账本以 digest 为单位：`accounted = 完整层 + 在途预留` |
| 合计不得超过磁盘配额 | 允许条件为 `accounted + 新增预留 <= quota` |
| 只回收保留镜像与在途拉取都用不到的层 | 回收候选 = 完整层 − 保留镜像层 − 在途工单层 − 本次拉取层 |
| 空闲 + 可回收仍不够则拒绝，保留原缓存 | 先规划回收；不足则返回 507 且不做任何回收 |
| 多单共用一层只复制一次 | `LayerJob` 以 digest 唯一，引用计数归零才停 |
| 取消一单，其余照常 | 取消只释放本单引用；仍有引用的层继续复制 |
| 复制中的层失去最后一单时停写并清临时文件才释放空间 | 停写 → 删除 `.part` → 释放预留 |
| 清理期间重新拉取同一/共用层 | 新请求等待旧临时文件删除（层显示「清理中」），清理完再重新复制；旧单保持已取消 |
| 不需要清理中层的拉取无需等待 | 等待只覆盖本次拉取用到的层，其余按剩余配额受理 |
| 网页显示磁盘占用与当前齐备镜像 | 顶部配额条、完整层/在途/余量、齐备镜像列表 |
| Docker Compose 启动 | `docker-compose.yml` + `Dockerfile` |

## 运行

### Docker Compose（推荐）

```bash
docker compose up --build
# 打开 http://localhost:8080
```

配额默认 64 MiB，可用环境变量调整：

```bash
CACHE_QUOTA_BYTES=96MiB CACHE_PORT=9000 docker compose up --build
```

缓存数据放在命名卷 `cache-data`，重启后保留完整层与保留标记。

### 本地直接运行

```bash
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
CACHE_QUOTA_BYTES=64MiB CACHE_DATA_DIR=./data .venv/bin/python -m app.main
# 打开 http://localhost:8080
```

## 配置项

| 环境变量 | 默认 | 说明 |
| --- | --- | --- |
| `CACHE_QUOTA_BYTES` | 无（不限） | 完整层 + 在途预留的上限 |
| `CACHE_DATA_DIR` | `data` | 层与状态存放目录 |
| `CACHE_CATALOG` | `catalog/catalog.yaml` | 清单路径 |
| `COPY_CHUNK_BYTES` | `256KiB` | 每块读写大小，也是暂停/取消的响应粒度 |
| `COPY_DELAY_MS` | `50` | 每块之间的延时，便于在网页上观察/暂停 |
| `CACHE_CLEANUP_DELAY_MS` | `0` | 取消/失败后删除临时文件前的模拟清理延时；清理期间旧预留仍占配额，层显示「清理中」 |
| `MAX_ORDERS` | `30` | 接口返回的工单上限 |

## 修复：取消后清理期间重新拉取卡「拉取中」

**问题**：取消最后一笔需要某层的拉取后，后台任务停写并删除临时文件，
删除期间 `rt.job` 仍挂在该层上。此时再拉取原镜像或共用这层的镜像，
新工单会把引用挂到「正在等死」的旧任务上、不再启动新复制；旧任务清理
结束后没有任何任务再复制这层，新单永远卡在「拉取中」，配额账本里还
留着一笔不会释放的引用。

**修复**（`app/cache.py`）：

- 复制任务进入清理（取消或失败）时先在锁内标记 `tearing_down` 并置为
  「清理中」状态，然后才删除临时文件、释放预留。
- `request_pull` 受理前先检查本次用到的层：若某层的旧任务正在清理，
  在条件变量上等待（等待时释放锁，不阻塞其他请求），直到临时文件删除、
  预留释放，再按正常流程预留并启动新复制。等待只覆盖本次拉取用到的层，
  不需要这些层的拉取仍按剩余配额立即受理。
- 旧临时文件删除前其预留仍计入 `accounted`（同一摘要只计一份）；清理
  完成后才会重新复制该层。空间不足时依旧返回 507 并保留原缓存。
- 新增可选配置 `CACHE_CLEANUP_DELAY_MS`：删除临时文件前的模拟延时，
  把「清理中」窗口拉长，便于演示与测试。层状态新增「清理中」，网页
  「复制中的层」面板会展示并提示「删除前仍占用预留空间」。

**两个标签页演示**：

```bash
CACHE_CLEANUP_DELAY_MS=8000 COPY_CHUNK_BYTES=64KiB COPY_DELAY_MS=150 \
  docker compose up --build
# 打开两个 http://localhost:8080 标签页
```

1. 标签页 A：拉取 `gateway:1.4`，等 `base-debian` 显示「已齐备」后点
   「取消」。还在复制的层进入「清理中」（约 8 秒），取消请求等清理结束
   才返回；期间在途预留仍计入占用。
2. 标签页 B（清理进行中）：再拉 `gateway:1.4` 或共用层的 `console:3.0`。
   事件流提示「旧临时文件仍在清理，本次拉取等待清理完成后再重新复制」；
   请求等清理结束后一次拉齐，共用层只复制一次。旧单保持「已取消」。
3. 对照：清理期间拉取 `monitor:0.4`（其未齐备层不在清理中）立即受理。

**实测**：

- `pytest`：30 通过（25 项原有 + 5 项新增回归，覆盖清理期间重拉、
  共用层重拉、无关层不等、清理期间预留仍计与拒绝、取消后快速重拉）。
- HTTP 端到端（配额 16 MiB、清理延时 4 s）：取消 `gateway:1.4` 后
  `app-web` 清理中、预留仍计 2 MiB；`worker:0.9` 立即受理（0.00 s）；
  `console:3.0` 与 `gateway:1.4` 重拉等待清理后一次拉齐，`app-web`
  只复制一次（合计 14 MiB 而非 16 MiB）；旧单已取消。保留全部镜像后
  拉 `inference:1.2` 返回 507（缺口 3 MiB），账本与缓存保持不变。
- Compose 形态（同样的环境变量直接跑 `python -m app.main`，清理延时
  8 s）：用 curl 模拟两个标签页，重拉请求阻塞约 6 s 至清理结束后受理，
  最终 `ready`，旧单 `cancelled`。

**余项**：

- 等待清理的拉取在 HTTP 请求内阻塞（waitress 多线程，不影响其他
  请求）；工单在清理结束后才出现在列表。如需更早可见，可再加
  「等待清理」工单状态。
- 复制失败路径从抛异常到标记 `tearing_down` 之间有指令级的极短窗口；
  取消路径（本次修复对象）由 `stop_requested` 在锁内标记，无此窗口。
- 本环境未安装 Docker，Compose 未实际构建；已用相同环境变量直接运行
  容器启动命令验证启动与演示流程，并静态校验了 `docker-compose.yml`
  与 `Dockerfile`。
- 取消接口会等清理完成（每个任务最长 10 s）才返回；清理延时超过 10 s
  时取消先返回、清理在后台继续，重拉仍会等清理结束。

## 接口

- `GET /api/state` — 配额、镜像、层、工单、事件快照
- `GET /api/health`
- `POST /api/pulls` `{"image": "gateway:1.4"}`
- `POST /api/pulls/<order_id>/cancel`
- `POST /api/layers/<digest>/pause` `{"after_bytes": 1048576}`（省略则写完当前块后暂停）
- `POST /api/layers/<digest>/resume`
- `POST /api/images/<name>/retain` `{"retain": true}`

状态码：`404` 未知对象，`409` 状态冲突，`507` 配额不足（响应含
`required_bytes` / `free_bytes` / `reclaimable_bytes` / `shortfall_bytes`）。

## 目录

```
app/            Flask 应用、缓存引擎、前端
catalog/        生成的清单与层源文件（摘要即其真实 sha256）
scripts/        清单生成脚本
tests/          pytest 行为测试
```

重新生成清单（会重写层源文件与摘要）：

```bash
python -m scripts.generate_catalog
```
