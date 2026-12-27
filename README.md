# douyin-original-resolver

> 抖音原画（最高画质母版）视频解析与验证工具　·　作者：**Ay**

项目目标只有一个：**给定一条抖音链接，判断并取回真正意义上的「原画」——平台源站母版直链**，而不是把 1080P / 无水印 / 高码率转码档当成原画。

实测案例：一条 8 分钟的作品，`bit_rate` 最高档 1440p 转码只有 4.5 Mbps（约 197 MB），而 `ratio=default` 302 落到源站母版桶后是 `3360×1440 / HEVC Main10 / 60fps / 16.63 Mbps / 970.29 MB`——码率是 1080p 档的 **5.06 倍**。这类差异只有实测才能区分。

---

## 目录

- [这不是什么](#这不是什么)
- [功能说明](#功能说明)
- [技术栈](#技术栈)
- [工作原理概览](#工作原理概览)
- [支持的内容形态](#支持的内容形态)
- [文档](#文档)
- [仓库结构](#仓库结构)
- [搜索关键词](#搜索关键词)
- [致谢与参考](#致谢与参考)
- [作者信息](#作者信息)
- [使用须知](#使用须知)

---

## 这不是什么

- **不是**「无水印下载器」——去水印 ≠ 原画。原画判断依据是码率倍数与源站母版桶证据。
- **不是**签名/鉴权绕过工具——全程不引入 Cookie、不伪造签名、不修改 `x-signature`。
- **不是**付费或登录墙内容的破解工具——遇到登录/付费/受限内容只做诊断，不绕过。
- **不是**签名直链缓存库——源站 302 生成的 CDN 路径和签名会周期性过期，因此只缓存元数据，每次重新探测。

---

## 功能说明

### 1. 输入清洗与短链展开

- 支持直接粘贴分享文案（含 `复制打开抖音…`、`# 话题`、`@ 提及`、尾部标点等）。
- 流程：HTML 实体反转义 → 最多 3 次 URL 解码 → 正则提取首个 `http(s)://` 链接 → 去掉尾部中英文标点；若无链接则从 16–20 位数字中直接识别作品 ID。
- 短链展开**禁止**一把 `curl -L` 跟到底，而是禁用自动跳转逐跳记录 `Location`，从落地路径识别作品类型：
  - `/share/video/{id}/` → 普通视频
  - `/share/note/{id}/` → 实况 / 图文
  - `/share/slides/{id}/` → 图集 / 混合图文

### 2. 作品详情与档位枚举

- 调用公开作品详情接口，`aid=6383` 优先（实测 `aid=6383` 返回 27 档，`392139` 仅 2 档）。
- 候选档位**全部枚举、禁止提前覆盖**：`bit_rate` 各档、`play_addr`、`play_addr_lowbr`、`play_addr_h264`、`download_addr` 等统一收集为候选池。

### 3. 原画母版探测

- 固定 `ratio=default` 走 302 探测，从落点识别是否命中原站**母版桶**（`tos-cn-v-0015c002` / `c003` / `c005`）且无 `br=` 转码参数。
- 实测 `ratio=original`、`ratio=1080p`、`ratio=2160p` 等标签**不可信**：会落进转码桶并带 `br=` 参数。

### 4. 有界真实性校验

- 不迷信 HTTP 200：对每条候选做 `Range: bytes=0-2047` 请求，校验 `206` 状态、容器魔数（`ftypmp42` / `ftypisom`）、`Content-Range` 总长度一致性。
- `ffprobe` 实测真实码率、分辨率、编码、时长；完整下载时追加 sha256 与字节数一致性校验。
- 判真规则：**命中源站母版桶** 或 **码率 ≥ 转码最高档 1.8 倍**，否则正确降级（避免把 720p 小体积作品误标原画）。

### 5. 实况 / 图文（Live Photo）支持

- 识别 `aweme_type=68`、`media_type=2`、`is_live_photo=1` 的作品。
- 关键坑：顶层 `aweme_detail.video` 在该类型下是**配乐元信息**（`play_addr.uri` 为 `.mp3`、`duration=0`），必须改从 `images[0].video` 取动态视频的 `video_id` 与 `duration`。

### 6. 图集 / 混合图集支持

- 逐张实测 `images[].url_list`（排除 `water` 水印模板与 `tplv-dy-shrink`/`resize` 缩放模板），按「无水印未缩放 → 实测像素 → 字节数」选出每张图最高画质。
- 实测结论：平台对图集公开的最高画质档为 `~tplv-dy-aweme-images:q75.jpeg`（无水印、服务端返回原始分辨率）；把 `q75` 改成 `q100` 或 `~noop.jpeg` 会因签名绑定模板路径返回 403，因此**不伪造更高画质**。
- 图集中某张 `images[i]` 含内嵌 `video` 时，额外走 `ratio=default` 探测该动态原画。

### 7. 统一 JSON 输出与容错

- 统一 JSON 契约：`video`（原画直链、分辨率、编码、码率、时长、大小）、`quality`（`best_available`、`is_original`、码率倍数证据）、`images[]`（每张原图 URL / 分辨率 / 格式 / 大小 / 原图证据）。
- 多策略容错（Strategy A–D 适配器），单条策略失败自动回退；受限作品给出完整诊断信息。

### 8. FastAPI 服务

- `GET /health`、`POST /parse`（解析并校验）、`POST /verify`（对给定直链做真实性校验）。

---

## 技术栈

| 类别 | 选型 |
|---|---|
| 语言 | Python 3 |
| HTTP | `urllib` / `requests`（禁用自动重定向，逐跳 `Location` 分析） |
| 媒体探测 | `ffprobe`（移除了 `-nostdin`，避免参数故障被静默吞错） |
| 图片校验 | `Pillow>=10.0.0`（真实像素校验，缺失时优雅降级） |
| 服务 | FastAPI + Uvicorn |
| 测试 | `pytest` 单元测试 + 真实端到端测试 |
| 部署 | `install.sh` + `requirements.txt` |

---

## 工作原理概览

```text
分享文案
  │  清洗 / URL 解码 / 提取链接
  ▼
短链 302 逐跳 Location ──► 作品 ID + 落地类型(video / note / slides)
  │
  ▼
作品详情接口 (aid=6383) ──► 档位候选池（全量枚举，禁止提前覆盖）
  │
  ├─ 普通视频 ──► bit_rate 各档 + play_addr 族
  ├─ 实况/图文 ──► images[0].video（忽略顶层 .mp3 配乐）
  └─ 图集/混合 ──► images[].url_list 逐张实测 + 内嵌 video 探测
  │
  ▼
ratio=default 302 探测 ──► 是否落入源站母版桶(无 br=)
  │
  ▼
有界实测校验（206 / ftyp 魔数 / Content-Range / ffprobe / 完整下载 sha256）
  │
  ▼
判真：母版桶 或 码率 ≥1.8× 转码最高档  ──►  is_original = true / false
  │
  ▼
统一 JSON 输出
```

---

## 支持的内容形态

| 形态 | 短链落地 | 关键数据位置 | 原画证据 |
|---|---|---|---|
| 普通视频 | `/share/video/{id}/` | `video.bit_rate` / `play_addr` | 母版桶 `tos-cn-v-0015c002` |
| 实况 / 图文 | `/share/note/{id}/` | `images[0].video` | 母版桶 `tos-cn-v-0015c003` |
| 图集 / 混合图文 | `/share/slides/{id}/` | `images[].url_list` + 内嵌 `video` | `q75.jpeg` 原图 + 母版桶 `tos-cn-v-0015c005` |

---

## 文档

- [抖音原画解析完整总结.md](./抖音原画解析完整总结.md) — 完整实测记录：从一条链接到原画母版直链的逐步操作、各档位实测对照、踩过的坑、实况与图集的专项实测与验证结果。

该文档为原始记录，按原文完整收录，未做删改。

---

## 仓库结构

```text
douyin-original-resolver/
├── README.md                          # 项目说明（本文件）
└── 抖音原画解析完整总结.md             # 完整实测总结文档
```

> 总结文档中提到的源码目录（`douyin_resolver/`、`quality.py`、`strategies/`、`verifier.py`、`api.py`、`tests/`）为当初实测环境 `/workspace/douyin-original-resolver/` 下的结构，当前仓库仅收录说明文档与原画解析总结。

---

## 搜索关键词

抖音 原画 解析, 抖音 最高画质, 抖音 母版, 抖音 原画直链, 抖音 原画下载, 抖音 无水印, 抖音 图文 原图, 抖音 实况 原画, 抖音 图集 原图, 抖音 分享链接 解析, 抖音 短链 展开, 抖音 aweme_detail, 抖音 bit_rate 档位, ratio=default, ratio=original, tos-cn-v-0015c002, tos-cn-v-0015c003, tos-cn-v-0015c005, tplv-dy-aweme-images, q75 原图, HEVC Main10, 16.63 Mbps, Content-Range 校验, ffprobe 实测, 码率倍数判真, Douyin original quality, Douyin master file resolver, Douyin highest quality video, Douyin live photo original, Douyin gallery original image

---

## 致谢与参考

- 开源研究结论：`jiuhunwl/short_videos` 为非商业禁止交易许可，已排除代码复用；`wujunwei928/parse-video`、`Hydralune/douyin-dl`、`poboll/video-parse` 为 MIT 许可，仅借鉴架构与画质认知，实现全部独立编写。
- 全部结论来自真实网络请求、`Content-Range` 校验、`ffprobe` 实测与完整下载校验，未使用模拟数据、Cookie 或签名绕过。

---

## 作者信息

**Ay** — 项目作者与维护者。

- 仓库：<https://github.com/tuhbjnnb/douyin-original-resolver>
- 问题反馈：欢迎通过 GitHub Issues 提交

---

## 使用须知

- 签名直链有时效，CDN 路径会周期性变化，过期后需重新解析。
- 原画体积大：8 分钟作品约 970 MB，4K 可超过 2 GB。
- 原画证据依赖源站桶命名；平台若调整桶策略，判定阈值需同步复核。
- 不提供 Cookie / 签名绕过，不处理登录、付费、受限内容。
- 请仅用于个人学习与研究，遵守平台条款与所在地区法律法规，尊重创作者权益。

---

<sub>作者：Ay　·　最后更新：2026-12-27</sub>
