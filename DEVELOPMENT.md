# 开发维护说明

面向维护者。使用者请先看 [README.md](README.md)。

## 常用命令

```bash
python scripts/catvod_check.py zijian.json zijian-full.json  # 校验配置
python scripts/update_lives.py                              # 拉上游、探测死链、重建各分组
python scripts/probe_live_speed.py --workers 12             # 实测线路 TTFB / 分片吞吐
python scripts/update_lives.py --with-speed                 # 用测速结果重建总表/优选表/4K/港台
python scripts/build.py                                     # 重建官网数据与内联兜底
```

直播上游顺序固定：全量拉上游 → 测速 → `--with-speed` 重建。跳过任何一步都会让线路排序回退到未测速状态。

## 自动更新

- `.github/workflows/live-upstream.yml`：每 6 小时同步上游直播源、测速、重建，按内容变化提交。
- `.github/workflows/refresh.yml`：每 6 小时重探站点/配置存活并重建页面，内容指纹不变则不提交。
- 两者共用 `concurrency: live-refresh` 组，避免同时 push；推送前统一 `git pull --rebase origin main`，防止排队时旧 SHA 导致的 non-fast-forward 冲突。

## 数据源约定

- `zijian.json` / `zijian-full.json`：两份订阅。主配置 126 站点、扩展 509 站点，各 10 个直播分组。
- `lib/*.m3u`：直播列表。`live-all.m3u` 为总表、`live-fast.m3u` 为流畅优选，其余为各上游独立分组。
- `EXTRA_UPSTREAMS`（`scripts/update_lives.py`）：候选池，只参与探测与总表合并，不生成独立播放列表、不新增 lives 分组。当前含 Guovin、suxuang、YanG-1989、zwc456baby、CCSH/IPTV。
- `docs/` 由 `build.py` 单向生成，**不要手改**。站点筛选规则见 `scripts/`。

## 已知处理规则

- 央视错标硬规则：`known_mismatch()` 拦截省级台域名（cztv/hebtv）与 HLS 编号不符的流，防止串台。
- 「（备用）」在 `NOISE_RE` 中归一化，备用线路归并到主频道的「线路 1/N」，不单独成节目。
- 老景区摄像头 CDN（`/gc/*.m3u8`）已停服，在探测与合并两处都拦截，防止死源回流。
- AKTV 已停服，不接入。
