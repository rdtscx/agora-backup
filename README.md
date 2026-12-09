# Agora（镜像备份）

BYOK 安卓 LLM 客户端：多供应商直连、智能体工作流与远程设备控制。

本仓库是 [newo-ether/Agora](https://github.com/newo-ether/Agora) 的个人镜像备份站：

- **源码**：每天由 [`.github/workflows/sync-upstream.yml`](.github/workflows/sync-upstream.yml) 从上游同步，只增不删，上游删除的文件在本仓库继续保留。
- **安装包**：上游每个 Release 的全部可下载文件（APK、桌面安装包、iOS / HarmonyOS 包、校验清单等）都镜像到本仓库对应 Release，只增不删；页面只展示可安装包，下载直链全部指向本仓库。
- **下载站**：`index.html` 页尾下载区由 `scripts/build_downloads.py` 从本仓库 Release 生成，所有下载直链指向本仓库，上游仓库被删除后依然有效。

## 访问

- 下载站：<https://rdtscx.github.io/agora-backup/>
- 镜像仓库：<https://github.com/rdtscx/agora-backup>
- 上游仓库：<https://github.com/newo-ether/Agora>

## 手动同步

在 Actions 页面用 `workflow_dispatch` 立即触发一次镜像；定时任务每天 08:00 / 20:00（北京时间）自动执行。

## 说明

上游每个版本只发布一个通用 APK。
