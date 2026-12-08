# 备份备注

> 本文件由备份流程添加，仅记录来源、用途与当前审计状态，不代表安全审计结论。

## 基本信息

| 项目 | 内容 |
|---|---|
| 上游仓库 | https://github.com/pion/srtp |
| 备份仓库 | https://github.com/cenjinqing/jscode_beifen_pion_srtp |
| 关系 | fork，默认分支 main |
| 许可证 | MIT |
| 星标 | 141（2026-12-09 查询） |
| 仓库体积 | 约 0.5 MB |

## 审计状态

**尚未进行后门 / 恶意代码审查**，当前仅为原样 fork 备份。使用前建议先做静态审查。

## 用途与要点

- SRTP 媒体加密实现，负责音视频流的加密与鉴权。
- 与 DTLS 导出密钥配合使用

## 与上游同步

本仓库是 fork，可在 GitHub 页面点击 **Sync fork** 拉取上游更新；本地同步：

```bash
git remote add upstream https://github.com/pion/srtp.git
git fetch upstream && git merge upstream/main
```
