# luci-app-lucky

OpenWrt LuCI support package for Lucky.

本仓库当前只面向 OpenWrt x86_64 构建 `lucky` 版本，不再维护多架构包。

## 当前版本

- Lucky 本体: `3.10.0_beta`（包修订 `r3`）
- 上游下载源: `https://release.66666.host`
- 上游目录: `v3.10.0beta/3.10.0_lucky`
- 上游文件: `lucky_3.10.0_Linux_x86_64.tar.gz`
- LuCI 界面: `luci-app-lucky`
- 翻译包: `luci-i18n-lucky-zh-cn`

版本以[上游下载站](https://release.66666.host/)为准，本次打包测试版 [Lucky v3.10.0beta](https://release.66666.host/v3.10.0beta/)。

注意: 上游目录中的 `beta8` 和无序号的 `beta` 分别转换为 OpenWrt APK 包版本后缀 `_beta8` 和 `_beta`。

## Release 产物

GitHub Release 中应包含以下三个包:

```text
lucky-*_x86_64.apk
luci-app-lucky-*_x86_64.apk
luci-i18n-lucky-zh-cn-*_x86_64.apk
```

依赖包不会作为 Release 附件发布。

## 安装

上传三个 `.apk` 包到 OpenWrt 后安装:

```sh
apk add --allow-untrusted lucky-*_x86_64.apk
apk add --allow-untrusted luci-app-lucky-*_x86_64.apk
apk add --allow-untrusted luci-i18n-lucky-zh-cn-*_x86_64.apk
```

安装后可在 LuCI 菜单中找到 Lucky。

新版页面分别显示已安装版本和运行中版本，避免将磁盘上的新程序误认为已在运行。Lucky 包升级后会重启已启用的运行服务；如果仍有旧进程，具有管理权限的 LuCI 页面会自动尝试一次重启并核对结果。主动停用的服务不会被自动拉起，失败时可使用页面上的“重启”按钮重试。

服务概览、管理入口、访问保护和配置存储分别展示，支持深色主题及手机布局。状态刷新不会覆盖尚未保存的端口或安全入口输入。

## 卸载

```sh
apk del luci-i18n-lucky-zh-cn
apk del luci-app-lucky
apk del lucky
```

升级大版本前建议先在 Lucky 后台备份配置。

## 自动更新

`.github/workflows/update-lucky-version.yml` 会在每周日北京时间 05:00 运行。

流程:

1. 读取 `https://release.66666.host/` 的目录，每级请求添加唯一查询参数以避免 CDN 返回缓存的 HTML；若仍返回 HTML，则解析页面中的文件链接
2. 查找最新 `lucky` 版本，兼容正式版、`beta8` 和无序号的 `beta`；同版本下正式版优先于 beta
3. 校验 `Linux_x86_64.tar.gz` 是否存在
4. 更新 `lucky/Makefile`
5. 创建版本更新 PR
6. 编译 OpenWrt x86_64 APK
7. 上传 artifact
8. 验证 PR 仅修改三个版本字段、构建提交未变化，并自动批准 PR
9. 自动 squash 合并到默认分支，核对合并后的包源码与构建源码一致
10. 独立发布任务下载同一次运行的 artifact，在合并提交上发布 GitHub Release，并设为 Latest
11. 删除已合并且提交未变化的版本更新分支

自动批准需要仓库 Actions Secret `LUCKY_REVIEW_TOKEN`。使用有本仓库写入权限的审核账号创建 fine-grained PAT，仅授权本仓库的 `Pull requests: Read and write`，然后保存到该 Secret。PR 仍由 `github-actions[bot]` 创建，审核使用 Token 所属账号；合并、发布和删除分支使用工作流自带的 `GITHUB_TOKEN`，无需增加 PAT 权限。Token 到期后需要更新 Secret。

审核只接受本仓库机器人提交到默认分支的 `automation/update-lucky-*` PR，仅允许修改 `lucky/Makefile` 中的 `PKG_VERSION`、`LUCKY_RELEASE_DIR`、`LUCKY_FILE_VERSION`，且必须为版本升级。额外代码、下载源、文件权限或分支的变化会停止自动批准。

自动更新工作流在校验、构建或合并失败时不会发布 Release；默认分支上的包源码在构建后发生变化也会停止合并。发布任务失败后可使用 GitHub Actions 的 `Re-run failed jobs` 单独重跑发布任务，无需重新创建 PR 或构建。如果合并后的包源码因并发修改与已构建源码不一致，发布会停止，需要从 main 重新运行 `Build OpenWrt APK`。

自动更新工作流负责完整的审核、合并及发布流程。审核读取可信脚本，不执行 PR 代码。APK 构建通过不代表路由器运行验证已经完成。

手动运行时可以修改 `openwrt_release`，默认是 `25.12.2`。

修复同步工作流后，需要将修改推送到默认分支，再手动运行 `Update Lucky Version`。重新运行旧的失败任务会继续使用旧脚本。

上游目录解析逻辑直接写在工作流的 `Resolve latest upstream release` 步骤中。

## 手动构建

GitHub Actions 中可以手动运行 `Build OpenWrt APK`。

该 workflow 会:

- 使用 OpenWrt x86/64 SDK
- 编译 `lucky`
- 编译 `luci-app-lucky`
- 收集 `lucky`、`luci-app-lucky`、`luci-i18n-lucky-zh-cn`
- 自动发布 GitHub Release

## 加入 OpenWrt SDK 或源码树

进入 OpenWrt SDK 或源码根目录:

```sh
git clone https://github.com/levi882/luci-app-lucky.git package/lucky
```

更新 feeds:

```sh
./scripts/feeds update -a
./scripts/feeds install -a
make defconfig
```

编译:

```sh
make package/lucky/lucky/compile V=s
make package/lucky/luci-app-lucky/compile V=s
```

## 截图

![](./previews/001.png)
![](./previews/002.png)
