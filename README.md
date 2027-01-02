# myaur

维护 AUR（Arch User Repository）包的仓库：一个目录对应一个包。

## 包清单

| 包名 | 版本 | 上游 | 状态 |
|---|---|---|---|
| tarobird | 1.16.4 | https://github.com/cloveric/tarobird | 已推送 AUR（2027-01-02 升级；官方 tgz（sha256 与 release 一致），构建期 sqlite3/node-pty 自检通过）。 历史：2026-12-25 1.14.1；上游仍无 Linux 桌面端（仅 headless Host + 自带 Web 客户端），以官方 tgz 为源，构建期 sqlite3/node-pty 自检通过。原有说明：2026-12-18 升级到 1.11.6；上游无 Linux 桌面端，仅 headless Host + 自带 Web 客户端；以官方 tgz 为源（sha256 与 release 的 SHA256SUMS 一致），构建期按 npm-shrinkwrap 安装依赖：sqlite3 6.0.1 原生编译、node-pty 1.2.0-beta.6 预编译；安装到 `/usr/lib/tarobird`，提供 `tarobot`/`tarobird`；构建时校验 sqlite3 与 node-pty 可加载；1.9.0-3 修复构建 umask 泄漏造成的 0600/0700 权限（`tarobot` 直接 EACCES），并新增 `TaroBird` 桌面图标（256px）：点击由 `tarobird-launch` 确保 host 运行、生成一次性浏览器配对链接并用默认浏览器打开，配对码仍需在终端 `tarobot devices approve` 确认 |
| antumi-bin | 2026.12.2 | https://github.com/flyhero/antumi | 已推送 AUR（2027-01-02 升级；官方 deb 重打包，LICENSE 未变，desktop Exec=/usr/bin/antumi 与 16–1024 图标全套保留）。 历史：2026-12-25 0.23.4；仍为官方 deb 重打包，图标生成与 `/usr/bin/antumi` 路由不变。原有说明：2026-12-20 升级；官方 Linux deb 重打包，x86_64；Electron 44.4.3；上游只带 1024 图标，构建时生成 16–1024 全套；desktop 走 `/usr/bin/antumi` 并加 `--ozone-platform-hint=auto --enable-wayland-ime`；随包安装 v0.23.0 tag 的 Apache-2.0 LICENSE |
| croli-bin | 0.0.26 | https://croli.net/ | 已推送 AUR（2026-12-25 0.0.26；两架构 sha256 与上游一致，x86_64 已构建复核。原有说明：2026-12-10 新增；官方 Linux deb 重打包，x86_64 + aarch64 均校验 sha256，x86_64 已构建复核；Electron 44；桌面入口改走 `/usr/bin/croli` 并加 `--ozone-platform-hint=auto --enable-wayland-ime`；上游无许可证文本，按专有处理；CLI 工具不暴露到 PATH） |
| qoder-agent | 0.6.14 | https://qoder.com/ | 已推送 AUR（2027-01-02 升级；`--require qoder.js` 运行时钩子与 resourcesPath 改写复核通过）。 历史：2026-12-25 0.6.12；启动脚本 `--require qoder.js` 运行时钩子与 `resourcesPath !== appDir` 改写复核通过。原有说明：2026-12-20 升级；Electron 43.8.4、asar package.json 版本与 desktop Exec 断言通过；sharp-libvips 仍为 8.17.3 |
| qoder-cn-agent | 0.6.14 | https://qoder.cn | 已推送 AUR（2027-01-02 升级；`--require qoder-cn.js` 钩子与 resourcesPath 改写复核通过）。 历史：2026-12-25 0.6.12；同国际版，`--require qoder-cn.js` 钩子与 `resourcesPath` 改写复核通过。原有说明：2026-12-20 升级；断言同国际版；上游 CN 图标自带折角标记，不额外加角标 |
| qoder-ide | 1.47.1 | https://qoder.com/ | 已推送 AUR（2027-01-02 升级；Electron 42、featureFlags 单条 version=1.47.1；产物 `--require qoder-ide.js` 钩子与 process.resourcesPath 重写复核通过）。 历史：2026-12-18 升级；Electron 42；featureFlags 仍为单 version 条目且等于 pkgver；RPM 内图标替换为带 INTL 角标的 512px 版本（原文件实为 1024px） |
| qoder-cn-ide | 1.47.1 | https://qoder.cn | 已推送 AUR（2027-01-02 升级；断言同国际版，Electron 42、featureFlags version=1.47.1，`--require` 钩子与 resourcesPath 重写复核通过）。 历史：2026-12-18 升级；断言同国际版；包内 name 仍为 QoderCN、desktopName 为 qoder-cn-ide.desktop；图标为带 CN 角标的 512px 版本 |
| qoderwake-bin | 1.3.8 | https://qoder.com/ | 已推送 AUR（2027-01-02 升级；区域断言仍命中 1 处且为 global）。 历史：2026-12-25 1.3.6；区域断言仍命中 1 处且为 global，wrapper 与资源布局不变。原有说明：2026-12-10 升级；区域断言 x86_64 1 命中，region 为 global；保留 INTL 角标 |
| qoderwake-cn-bin | 1.3.8_cn | https://qoder.cn | 已推送 AUR（2027-01-02 升级；区域断言仍命中 1 处且为 cn）。 历史：2026-12-25 1.3.6_cn；区域断言仍命中 1 处且为 cn。原有说明：2026-12-10 升级；区域断言 x86_64 1 命中，region 为 cn；保留 CN 角标 |
| mimo-desktop-bin | 26.1231.312356 | https://mimo.xiaomimimo.com/desktop/ | 已推送 AUR（2027-01-02 升级；无补丁，哈希取自官方 manifest 的 debSha256hash）。 历史：2026-12-20 升级；探测与文件名改以官方 manifest 的 `linux-x64-deb` 条目为准，文件名必带 `.10001` 构建号；新增 control Version 与载荷路径断言；envguard 降级为兜底 |
| mimo-desktop-intl-bin | 26.1231.312356 | https://mimo-ai.xiaomimimo.com/desktop/ | 已推送 AUR（2027-01-02 升级；无补丁，mimodesktopai 渠道 manifest 校验）。 历史：2026-12-02 升级，x86_64；manifest 的 `mimodesktopai` 渠道 + `.10001` 文件名；INTL 角标，可与国内版并存 |
| zcode-intl-bin | 4.2.4_14551 | https://zcode.z.ai/ | 已推送 AUR（2027-01-02 升级；asar 仍只保留 Z.ai 全球登录源，OAuth 固定 intl 端点）。 历史：2026-12-10 升级：asar 只保留 Z.ai 全球登录源；INTL 角标；语言跟随系统 |
| zcode-cn-bin | 4.2.4_14551 | https://zcode.z.ai/cn | 已推送 AUR（2027-01-02 升级；asar 仍只保留 BigModel 登录源，OAuth 固定 bigmodel 端点）。 历史：2026-12-10 升级：asar 只保留 BigModel 登录源；CN 角标；语言跟随系统 |
| zcode-zai-cn-bin | 4.2.4_14551 | https://zcode.z.ai/cn | 已推送 AUR（2027-01-02 升级；asar 仍只保留 Z.ai (CN) 登录源，独立 /opt 与数据目录）。 历史：2026-12-10 升级：asar 只保留 Z.ai (CN) 登录源；ZCN 角标；独立 /opt 与数据目录 |
| gw2api-bin | 4.37.0 | https://github.com/zexadev/gemini-web2api-go | 已推送 AUR（2026-12-04 升级；打包方式不变） |
| apifox-appimage-bin | 2.8.59 | https://apifox.com/ | 已推送 AUR（2026-12-25 2.8.59；x86_64 已构建解包核验（Exec/Icon 重写、chrome-sandbox 4755）；aarch64 zip 完整（CRC 通过、内含 Apifox-2.8.59-arm64.AppImage、ELF aarch64）。原有说明：2026-12-18；上游 `Apifox-linux-latest.zip` 会原地重发，sha256 每次构建前重新校对；x86_64 已构建解包核验，aarch64 已下载并核对 AppImage 版本 2.8.58 与 sha256，未构建；官方 Linux AppImage 重打包，自带 Electron 37。AUR 的 `apifox-bin` 归他人所有，故用此名） |
| kettu-appimage-bin | 0.2.4 | https://github.com/KettuAI/Kettu | 已推送 AUR（2027-01-02 升级；两架构 AppImage 的 sha256 与 GitHub release digest 逐字节一致；x86_64 已构建，产物无 0700 目录、chrome-sandbox 4755、desktop Exec 重写为 /usr/bin/kettu 且 StartupWMClass=kettu）。 历史：2026-12-25 0.1.106（pkgrel 1）；上游 0.1.106 于 2026-12-24T18:06Z 发布，两架构 AppImage 的 sha256 再次与 GitHub release digest 逐字节一致；x86_64 已构建，`/usr/lib/kettu` 仍 755 且无 0700 残留，`.install` 权限修复保留。原有说明：2026-12-25 0.1.105（pkgrel 回到 1）；两架构 AppImage 的 sha256 与 GitHub release digest 逐字节一致；x86_64 已构建，产物内无 0700 目录残留，`.install` 的权限修复保留。原有说明：2026-12-20 pkgrel=2：加 `.install` 纠正 `/usr/lib/kettu` 权限——0.1.65～0.1.83 把该目录装成 0700 root:root，而 pacman 升级不会改已存在目录的权限，从坏版本升上来的机器普通用户 exec 不了 `/usr/bin/kettu`，菜单点了没反应、任务栏只剩一个没图标的空条目；post_install/post_upgrade 把目录树 chmod 755 并复核 chrome-sandbox 的 setuid；2026-12-20 升级；AppImage 内 X-AppImage-Version 与 app.asar 的 kettu 版本均校验为 0.1.83；自带 Electron 44.9.2；x86_64 已构建解包核验，aarch64 仅校 sha256。原有说明：官方 Linux AppImage 重打包，x86_64 + aarch64 均校验 sha256 并解包核对载荷，x86_64 已构建复核；自带 Electron 44.9.2 及与其 ABI 匹配的 Linux 原生模块（node-pty/agent-device/serve-sim）与 helper（kettu-browser-host、kettu-mcp-bridge、cua-driver）；应用从 PATH 调 `node` 跑包式 agent/MCP，故硬依赖 nodejs；desktop 改走 `/usr/bin/kettu` 并安装 setuid chrome-sandbox（AppImage 原本只能加 `--no-sandbox`）；自更新在无 `$APPIMAGE` 时自动停用，更新走 pacman；AUR 的 `kettu-bin` 归他人所有且依赖系统 electron44，故用此名；0.1.65-2 修复 `/usr/lib/kettu` 被装成 0700 导致普通用户不可执行、GLib 拒绝加载 desktop、GNOME 不显示的问题 |
| kilo-desktop-bin | 1.0.4.20261231 | https://kilo.ai | 已推送 AUR（2027-01-02 升级；上游在 latest 地址重建 deb（control Version 1.0.4、Electron 45.7.0→45.8.1，断言随之更新），chrome-sandbox 4755 与 CHROME_DESKTOP 启动器保留）。 历史：2026-12-20 升级；上游在固定 `latest` 地址上重建了 deb，control Version 1.0.1→1.0.2（Last-Modified 2026-12-11），旧哈希导致 AUR 安装必然失败；Electron 45.6.1→45.7.0，Chromium 156.0.8078.129 未变，原生模块仍同源打包；载荷新增 resources/{bridge,kilo-plugin,notebook,runtimed,terminal}，其余布局不变 |
| claudemom | 0.1.23 | https://github.com/BigPizzaV3/ClaudeMom | 已推送 AUR（2027-01-02 升级；Cargo.lock 断言通过，libappindicator 托盘依赖编译进 release 构建，sherpa-onnx 仍 1.13.8）。 历史：2026-12-25 0.1.21；sherpa-onnx 仍 1.13.8，Cargo.lock 断言通过。原有说明：2026-12-20 升级；sherpa-onnx 仍为 1.13.8，Cargo.lock 断言通过，构建脚本与图标路径未变 |
| catpaw-cn | 2026.1127.1736 | https://s3plus.meituan.net/catpaw-external-resources/ide/win32-x64/stable/ | 已推送 AUR（2026-12-10 升级；innoextract 解包，Electron 42.11.2 / Node 24.18.0 / Python 3.12.13 未变，CLI 更新到 1.2.0-beta.87；overlay 与 skill manifests 补丁均命中） |
| catpaw | 2026.1111.1938 | https://s3-fra01-eu.mykeeta.net/catpaw-overseas/ide/win32-x64/stable/ | 已推送 AUR（2026-11-12，pkgrel 1） |
| trae-ide | 2.3.127175 | https://www.trae.cn/ | 已推送 AUR（2027-01-02 升级（pkgrel 回到 1）；dataFolderName 解析为 `.trae`，产物 `out/main.js` 仍含 `trae.floatingChat.enabled`，防护有效；urlProtocol=trae 未变；x86_64 已构建，aarch64 仅校 b2sum）。 历史：2026-12-25 2.3.119966 的 pkgrel 2：同一 floatingChat 缺陷，国际版 `dataFolderName=".trae"` 而脚本写的是 `Trae`；改为动态解析后实测写入 `~/.config/.trae/User/settings.json`，x86_64 已重建复核。原有说明：2026-12-18 升级；上游 VS Code 基座 1.107.1；改用静态 trae-*.png 图标（不再构建期用 ImageMagick 生成角标），保留国际版 INTL 角标与 x-scheme-handler/trae 深链；x86_64 已构建核验，aarch64 仅校 b2sum |
| trae-cn-ide | 2.3.127174 | https://www.trae.cn/ | 已推送 AUR（2027-01-02 升级（pkgrel 回到 1）；product.json 的 dataFolderName 解析为 `.trae-cn`，产物 `out/main.js` 仍含 `trae.floatingChat.enabled` 配置键，floatingChat 防护与 trae-cn 深链继续有效；x86_64 已构建，aarch64 仅校 b2sum）。 历史：2026-12-25 2.3.124243 的 pkgrel 2：修好 floatingChat 防护——启动脚本原先硬编码 `~/.config/Trae CN/User/settings.json`，但 2.3.124243 的 `product.json` 里 `dataFolderName=".trae-cn"`，写进去的开关没人读，防护一直静默失效；改为从 product.json 动态解析 dataFolderName（读不到就跳过并提示），实测解析为 `.trae-cn`，x86_64 已重建复核。原有说明：2026-12-25 2.3.124243；静态 CN 角标图标、floatingChat 防护与 trae-cn 深链保留，x86_64 已构建。原有说明：2026-12-18 升级；静态 trae-cn-*.png 图标（CN 角标），保留 floatingChat 防护与 trae-cn 深链；x86_64 已构建核验，aarch64 仅校 b2sum |
| workbuddy-agent | 5.13.2.46730741_396a5079 | https://www.workbuddy.cn/app | 已推送 AUR（2027-01-02 pkgrel 3：sandbox 5.14.9→5.15.7（载荷不变），三条补丁与 verify-native 通过）。 历史：2026-12-25 pkgrel 3：载荷仍 5.13.2，sandbox-cli 5.14.5→5.14.9；IM 后端、Wayland 默认 toggle 与截图快捷键三条补丁全部命中，`verify-native` 的 sandbox-cli/koffi/node-pty 自检通过。原有说明：2026-12-20 升级；payload 5.13.2（归档仍为 `versions/<ver>/` 布局），sandbox 5.14.4；IM 后端工厂从 main/daemon-bootstrap.js 移到 main/daemon-wb-net-routing.js，patch.cjs 改为按「哪个 main/*.js 定义该工厂」定位；截图快捷键默认值随上游改为 Ctrl+Alt+Q，仍从渲染进程资产提取；原有说明：Windows payload 5.12.3，归档改为 `versions/<ver>/` 布局，port.sh 按 app.asar 实际位置取前缀；deb 运行时 5.11.8、sandbox 5.13.11；载荷声明 node 22.23.4 而上游 deb 仍为 22.22.2，改为随包内置官方 Node 22.23.4 发行包替换运行时 node；asar 头标记但未随包发布的纯 JS 模块按整包缺失跳过，包在而文件缺失仍报错；2026-12-05 pkgrel 2：快捷键守卫改为代码级补丁，Wayland 下跳过仍为默认值 Shift+Alt+W 的注册，消除 GNOME “Add Keyboard Shortcuts” 弹窗；2026-12-06 pkgrel 3：同一守卫覆盖截图默认快捷键 Alt+Ctrl+A，该值由渲染进程启动时无条件下发 |
| workbuddy-intl-agent | 5.13.4.47406245_82cc282b | https://www.workbuddy.ai | 已推送 AUR（2027-01-02 pkgrel 1：sandbox 5.14.9→5.15.7；三条补丁产物级命中（headless IM 后端、Wayland 默认 toggle 快捷键、Wayland 默认截图快捷键 Ctrl+Alt+Q），verify-native 原生自检全通过）。 历史：2026-12-25 载荷 5.13.4 + sandbox 5.14.9；IM 后端工厂已彻底移出 `main/daemon-bootstrap.js`（该文件在 5.13.4 被删除），`patch.cjs` 与国内版统一为「在 `main/*.js` 中按定义定位、命中数必须为 1」；三条补丁与原生自检全部通过。原有说明：2026-12-20 升级；payload 5.12.5（Windows 资产实为 .zip），sandbox 5.14.4，deb 运行时 5.11.8 与内置 Node 22.23.4 不变；构建期原生自检全部通过；原有说明：payload 5.12.4 + 归档布局适配 + 内置 Node 22.23.4 替换运行时（同国内版）；IM 后端补丁的幂等性断言与 Wayland 快捷键防护、GPU/IME 启动参数、workbuddy-ai 深链均保留；2026-12-05 pkgrel 2：快捷键守卫改为代码级补丁，Wayland 下跳过仍为默认值 Shift+Alt+W 的注册，消除 GNOME “Add Keyboard Shortcuts” 弹窗；2026-12-06 pkgrel 3：同一守卫覆盖截图默认快捷键 Alt+Ctrl+A，该值由渲染进程启动时无条件下发 |
| kimi-work-bin | 3.2.36 | https://www.kimi.com/products/kimi-work | 已推送 AUR（2027-01-02 升级；LEGACY 不锁区域，建议改用 -intl/-cn 变体）。 历史：2026-12-18 升级，x86_64；启动命令 kimi-work；daimon 去 devDependencies 的前置/后置断言仍在）；LEGACY：不锁定区域，建议改用 kimi-work-intl-bin / kimi-work-cn-bin |
| minimax-code-bin | 0.9.4 | https://agent.minimax.cn/download | 已推送 AUR（2027-01-02 升级；npm 形态无补丁，产物 cli 版本 0.9.4、better_sqlite3.node 随包安装）。 历史：2026-12-25 0.9.2；optional 依赖版本与上游一致。原有说明：2026-12-10 升级，x86_64；better-sqlite3 12.11.1、cua-driver 0.47.9 等 optional 依赖与上游一致，未变 |
| kimi-code-intl-bin | 1.9.0 | https://code.kimi.ai/ | 已推送 AUR（2027-01-02 升级；区域固定 global，产物内无 kimi-code-cn 常量）。 历史：2026-12-25 1.8.0；区域固定 global，产物内无 `kimi-code-cn` 常量。原有说明：2026-12-10 升级；x86_64；deb 为自带 Electron 的完整桌面包（约 112 MB），布局仍为 /opt/Kimi Code；区域固定 global；与国内版 deb 字节相同，共用同一 sha256 |
| kimi-code-cn-bin | 1.9.0 | https://code.kimi.com/ | 已推送 AUR（2027-01-02 升级；区域固定 mainland-cn，scheme=kimi-code-cn，加载链 32 模块可达）。 历史：2026-12-25 1.8.0；区域固定 mainland-cn，`main.cjs` 的注册/校验均为 `kimi-code-cn`，加载链自检显示被改文件距 `out/main.cjs` 23 个模块可达。原有说明：已推送 AUR（2026-12-10 升级；x86_64；区域固定 mainland-cn；自定义协议补丁适配 1.7.0 的 `protocol!==` 判定，只在做 protocol 判定的文件生效） |
| kimi-work-intl-bin | 3.2.36 | https://www.kimi.ai/products/kimi-work | 已推送 AUR（2027-01-02 升级；区域固定 overseas，desktopName 断言通过）。 历史：2026-12-18 升级：区域种子改为锚定“const state=X(dec)(); 再连续读两键”的唯一形态（纯 id 匹配在全文有 34 处），resourcesPath 改为从 "resourcesPath": process[dec(id)] 字面量解析解码器+id；3.2.33 删掉运行时 app.setDesktopName 覆盖且不再自带 overseas 字面量，断言改为 package.json 的 desktopName 与 ≥2 处 return；区域固定 overseas |
| kimi-work-cn-bin | 3.2.36 | https://www.kimi.com/products/kimi-work | 已推送 AUR（2027-01-02 升级；区域固定 china（补丁后 3 处返回））。 历史：2026-12-18 升级：补丁脚本与国际版相同（区域种子、resourcesPath 锚点、desktopName 断言均同改）；区域固定 china，补丁后 return "china" 为 3 处 |
| minimax-code-intl-bin | 3.1.31 | https://code.minimax.io/ | 已推送 AUR（2027-01-02 升级；托盘补丁 2 处落在 dist/main/bundle/index.cjs，产物 REGION:"cn"=0/overseas=38）。 历史：2026-12-25 3.1.30；托盘补丁落在实际入口 `dist/main/bundle/index.cjs`（`process.platform === "linux"` 分支），产物内 `REGION:"cn"` 残留 0 处、`REGION:"overseas"` 42 处、`.env.local` 指向 `code.minimax.io`。原有说明：2026-12-18 升级，x86_64；上游仍只发布 windows/macOS 安装包；app-64.7z 为 LZMA2+BCJ2，7-Zip 26.06 多线程解压会在 app.asar 上 CRC 失败并输出截断文件，改为 -mmt=1 并检查退出码；.env.local 不再含 agent 端点，intl 断言改查 code.minimax.io；3.1.27 的 webpack id 58291 已被平台常量模块复用，只有存在 a1 导出时才按旧区域模块处理，并新增全文 REGION:"cn" 残留断言；Electron 42.11.16 未变 |
| minimax-code-cn-bin | 3.1.31 | https://code.minimax.cn/ | 已推送 AUR（2027-01-02 升级；托盘补丁 `setContextMenu(createContextMenu())` 2 处落在 dist/main/bundle/index.cjs，产物 REGION:"cn"=38/overseas=0）。 历史：2026-12-25 3.1.30；`REGION:"cn"` 42 处、locale 仍为 zh，托盘补丁同样落在实际入口。原有说明：2026-12-18 升级，x86_64；与 intl 同改 BCJ2 单线程解压；.env.local 断言改为 NEXT_PUBLIC_DOMAIN_URL=code.minimax.cn（上游不再列 agent 端点）；Electron 42.11.16 与原生依赖版本未变 |
| appclone-bin | 1.1.2 | https://github.com/mensylisir/appclone | 已推送 AUR（2026-11-17） |
| dumate-app-bin | 1.0.105 | https://www.dumate.cn/ | 已推送 AUR（2027-01-02 升级；deb 控制版本 1.0.105，主程序与 dumate/qianfan-desktop-app 两个命令名保留，中文模板目录完整）。 历史：2026-12-25 1.0.104；610 MB deb 完整，重打包方式不变。原有说明：2026-12-10 升级，x86_64；官方 deb 重打包，版本化 URL；与 AUR 已有 dumate-bin 功能相同 |
| monkeyai-bin | 26.1228.1 | https://work.baizhi.cloud/ | 已推送 AUR（2027-01-02 升级；两架构 deb 完整，产物 app.asar 版本 26.1228.1、desktop Exec 指向 /usr/bin/monkeyai、图标全套与中文技能目录均入包）。 历史：2026-12-25 26.1224.2；双架构 sha256 与 control Version 一致，x86_64 已构建（中文路径仅 bsdtar UTF-8 警告）。原有说明：2026-12-20 升级；百智办公 / MonkeyAI 官方 Linux deb 重打包；deb control 版本与 pkgver 一致，中文名文件按 C.UTF-8 解包完整；x86_64 已构建复核，aarch64 仅校验 sha256 |
| loomy-app-bin | 2.0.0 | https://loomy.xunfei.cn/ | 已推送 AUR（2027-01-02 未升级：上游 2.0.2 只有 Windows 安装包，第三方镜像最新 tag 仍是 Loomy2.0.0.0（2026-12-10），无 Linux deb 可打）。 历史：2026-12-20 已核对：上游 Windows 侧到 2.0.2，但镜像仓库 `kota-rina3/hokeshi` 最新仍为 `Loomy2.0.0.0`，`Loomy2.0.2.0`/`Loomy2.0.2` 两种 tag 与官网 linux 入口全部 404，Linux deb 未跟进，暂不升级；2026-12-13 pkgrel=2：修正镜像 release tag——2.0.0 的 tag 是 `Loomy2.0.0.0` 而非 `Loomy2.0.0`，旧 URL 404 导致无法安装；2026-12-11 升级：上游 2.0.0 去掉 app.asar 改用 resources/app 目录、可执行文件改为 Loomy、载荷约 65700 条目，相应调整清单/架构/版本断言与软链；StartupWMClass 保留上游 loomy-desktop-v2；不再强制 --no-sandbox，chrome-sandbox 按上游保持非 setuid；deb 仍夹带 Windows 专用 helper，惰性保留；x86_64 已构建核验，aarch64 仅校验 sha256 与载荷布局 |
| vproxy-bin | 1.17.23 | https://github.com/mateo-ki/vproxy | 已推送 AUR（2027-01-02 升级；deb 控制版本 1.17.23-1，载荷 25 项（单一 /usr/bin/vproxy + desktop + hicolor 图标 + 许可证）全部入包）。 历史：2026-12-25 1.17.21；单二进制自包含布局不变。原有说明：2026-12-17 新增；官方 Linux deb 重打包，x86_64；Rust + egui 代理工作台，单个 28MB 自包含二进制装到 `/usr/bin`，无 `/opt` 载荷、无需补丁；依赖按 deb 的 Depends 映射，libglvnd/wayland/libxcb/libxkbcommon/zlib 由 winit + wgpu 运行时 dlopen，`ldd` 只看得到 glibc/gcc-libs/libm；provides 与 conflicts 均为 `vproxy` + `vpn-parser`；MIT；上游无 aarch64 glibc 构建，aarch64 产物是 OpenWrt ipk |
| facadecode-bin | 0.1.2 | https://github.com/y5ez3g/facadecode | 已推送 AUR（2027-01-02 升级（pkgrel 归 1）；两架构 sha256 与 release 的 SHA256SUMS 逐行一致，check() 的版本号与 static-pie 断言通过）。 历史：2026-12-20 新增，同日 pkgrel=2 补 `checkdepends=('file')`——check() 用 `file` 断言 static-pie；MIT；上游同一仓库有两条独立发布线，只打包 `framework/<ver>` 的 Linux 产物：`facade` 与 `facade-mcp` 两个 static-pie 二进制装到 `/usr/bin`；x86_64 + aarch64 双架构 sha256 与 release 附件 SHA256SUMS 逐行核对一致；x86_64 已 `makepkg` 构建（含 `check()`：`facade --version` 与静态链接断言）并解包复核；扩展线 `.vsix` 不打包，扩展请走 VS Code Marketplace / Open VSX；不采用上游 `install.sh` 的 `~/.local/share/facade` 布局，`facade upgrade` 会往用户目录自更新，升级请走 pacman |
| freecode-desktop-bin | 0.1.0.rc2049 | https://freecode.sh/ | 已推送 AUR（2027-01-02 升级；上游 Arch 包重打包，chrome-sandbox 4755，包内 package.json 版本 0.1.0-rc.2049）。 历史：2026-12-30 新建：上游直接发布 Arch 包 `pkg.tar.zst`（x86_64，无 aarch64），本包用 `noextract` + `bsdtar` 解出 `/opt/freecode`、`/usr/bin/freecode` 与 desktop 项后重打包，并显式保持 `chrome-sandbox` 的 4755；`provides`/`conflicts` 上游包名 `freecode-desktop`；产物内核验 Electron 44.9.3、app.asar、desktop 的 Exec/Icon 均指向包内文件，依赖用 `pacman -T` 全满足，二进制可启动）。 |
| fengmotion-appimage-bin | 0.2.3 | https://github.com/LuFering/FengMotion | 已推送 AUR（2026-12-31 新建，pkgrel 2 修缺陷：`source=` 里 LICENSE 用了单引号，`${pkgver}` 未展开导致用户安装时 404，改为双引号并在空目录端到端验装。上游只发 x86_64 AppImage（无 aarch64），重打包到 `/usr/lib/fengmotion-desktop`；squashfs 的 0700 目录归一化为 a+rX，`Exec` 改指 `/usr/bin/fengmotion-desktop`，`chrome-sandbox` 设 4755；AppImage 自带 `resources/ffmpeg`（ffmpeg+ffprobe，51 MB）故不依赖系统 ffmpeg；构建期断言 `X-AppImage-Version` 与 app.asar 内 `"version": "0.2.3"`；产物核验 14 个 hicolor 图标、desktop 的 `StartupWMClass=FengMotion` 保留，二进制带与不带 `--no-sandbox` 均可正常启动）。 |
| zed-markdown-bin | 0.8.0 | https://github.com/bluishglc/zed-markdown | 已推送 AUR（2027-01-01 新建：上游只发 Linux x86_64 tar.gz（mac/win 是 dmg/exe，无 aarch64），原样装到 `/opt/zed-markdown` 以保持 `bin/`+`lib/`+`libexec/` 相对结构，`readelf` 断言二进制仍带 `RPATH $ORIGIN/../lib`（丢失则启动即缺 lib），`/usr/bin/zed-markdown` 指向真身；desktop 的 TryExec/Exec/Icon/StartupWMClass 逐项断言；上游无 LICENSE（仅包内 licenses.md 主题许可），故 license=unknown。产物核验 ldd 无缺失、自带 libX11/libxkbcommon 从包内解析，空目录端到端构建通过）。 |
| zed-linux-bin | 1.33.0 | https://zed.dev | 已推送 AUR（2027-01-02 新建：官方 Linux 压缩包稳定通道重打包，载荷收进 `/opt/zed`（`bin/`+`libexec/`+`lib/` 相对布局必须保留，CLI 按 `../libexec/zed-editor` 找主体、RPATH 是 `$ORIGIN/../lib`），入口 `/usr/bin/zed` 是设置 `ZED_UPDATE_EXPLANATION` 的包装脚本；与预览包零路径重叠，可同时安装。x86_64 已构建，`zed --version` 输出 `Zed 1.33.0 <hash> – /opt/zed/libexec/zed-editor`；两架构 sha256 与 GitHub release digest 逐字节一致）。 |
| zed-linux-preview-bin | 1.34.0 | https://zed.dev | 已推送 AUR（2027-01-02 新建：官方 Linux 压缩包预览通道（标签 `v1.34.0-pre`）重打包，载荷进 `/opt/zed-preview`，入口 `/usr/bin/zed-preview`；desktop 保留上游 `dev.zed.Zed-Preview`（应用 id 要与文件名对应），图标改名 `zed-preview.png` 避免与稳定版撞路径；不提供 `zed`、只与 AUR 的 `zed-preview-bin` 互斥，因此可与 `zed-linux-bin` 并存。x86_64 已构建，`zed --version` 输出 `Zed preview 1.34.0 <hash> – /opt/zed-preview/libexec/zed-editor`；两架构 sha256 与 release digest 一致）。 |
| zedsecure-appimage-bin | 3.3.0 | https://github.com/CluvexStudio/ZedSecure | 已推送 AUR（2027-01-01 新建，双架构 AppImage 重打包：jpackage 自带 jlink runtime 在 `/opt/zedsecure/usr/lib/runtime`，保持 `usr/bin`+`usr/lib` 结构，`/usr/bin/zedsecure` 指向真身；squashfs 的 0700 归一化为 a+rX；desktop 用 AppImage 版（`StartupWMClass=zedsecure-ZedSecure`，deb 版没有），`Exec` 改写为 `/usr/bin/zedsecure %U`、`Icon=zedsecure` 装 512x512；构建期断言解出的 `usr/bin/ZedSecure` 架构与 `$CARCH` 一致、runtime/app/desktop/图标齐全；产物核验 launcher ldd 无缺失、自带 ComposeDesktop jar（含 ComposeNativeTray）。与 AUR 现有 `zedsecure-bin` 撞同路径，故 `conflicts=('zedsecure-bin')`；aarch64 只校验 sha256 与上游 digest 一致，未在 arm 机器实机构建）。 |

2026-12-11 的21包192张确认图标源码与元数据检查属于当时固定输入的证据。2026-12-18按当前版本复核并恢复Qoder四包的图标打包回归：两个Agent 0.6.9保留的18PNG重新纳入source/SHA，两个IDE 1.45.0恢复其余16PNG与九档hicolor；保留512 pixmaps、当前载荷／依赖／启动与版本断言，四包仅pkgrel 1→2。四份Bash语法、原36PNG摘要／文件头、原安装块与当前源码精确逆转换通过；当前21包192确认PNG的source／SHA全部匹配。测试机Ubuntu宿主上的既有Arch私有根以makepkg 7.1.0执行四份`makepkg --printsrcinfo`，原输入保持，四份.SRCINFO已回收；独立标准／对抗方案及最终源码审查APPROVED，只覆盖源码／文件和元数据。

完整构建仍待：同一隔离根内原`qoderwake-bin 1.3.4-2`执行`makepkg -f`因缺少python退出8，`namcap PKGBUILD`、`extra-x86_64-build --help`、`makechrootpkg --help`均command not found／127；未使用跳过依赖或检查的参数。Arch私有根不更改Ubuntu26.04.1宿主，原256／224／192MiB、零swap、两PSI与NO_GI保护保持。四个Qoder包的完整makepkg、clean chroot、namcap产物检查、安装／并装与运行尚未通过；本次改动未commit、推送或发布。上表历史发布状态不表示这四包当前pkgrel 2已发布。证据保存在`/var/tmp/yanlan-aur-preflight.20261218.2217j9s2`。

## 打赏

如果这些包省了你的时间，可以请我喝杯咖啡。

| 支付宝 | 微信 |
|---|---|
| <img src="docs/assets/donate-alipay.jpg" width="260" alt="支付宝收款码"> | <img src="docs/assets/donate-wechat.jpg" width="260" alt="微信收款码"> |

## 上游更新检测

`scripts/check-upstream-updates.py` 逐一探测上表各产品的官方发布通道，与各包
`PKGBUILD` 的 `pkgver` 比较。只依赖 Python 标准库，无需安装任何包。
`dumate-app-bin` 的上游只公布 `-latest.deb` 指针，需要下载 deb 读 control 才能拿到
版本，暂未纳入自动探测。

```bash
python3 scripts/check-upstream-updates.py            # 表格输出
python3 scripts/check-upstream-updates.py --json out.json
SMTP_PASS=<QQ 邮箱授权码> python3 scripts/check-upstream-updates.py --mail
```

退出码：`0` 全部为最新；`1` 有包待更新；`2` 至少一个探测失败（网络或协议变化）。

探测入口（均为官方渠道，无需登录）：

| 包 | 探测方式 |
|---|---|
| catpaw / catpaw-cn | 官方 `/api/gateway/ide/latest?platform=win32-x64`（旧 `/ide/update` 对任意版本都返回 204，无法探测；国内域名 `catx.nocode.cn`） |
| workbuddy-intl-agent / workbuddy-agent | 主程序是 Windows payload（pkgver 取 `版本_构建哈希`，哈希从下载 URL 的 `-<8hex>.exe` 解析，哈希变化也算更新）；同时对比官方国内 deb（`workbuddy-linux-x64-deb`，版本+构建哈希）与两个 npm 助手（`@tencent-ai/sandbox-cli-linux-x64` latest、`@tencent-ai/agent-harness-linux-x64` beta） |
| minimax-code-bin | npm registry `@minimax-ai/code` 的 latest |
| minimax-code-intl-bin / minimax-code-cn-bin | electron-builder `latest.yml`（Windows NSIS 安装包，两版共用同一官方镜像） |
| kimi-work-bin / kimi-work-intl-bin / kimi-work-cn-bin | electron-builder `latest.yml`（`kimi-img.moonshot.cn/app/upgrade`，Windows 安装包） |
| kimi-code-intl-bin / kimi-code-cn-bin | electron-builder `latest-linux.yml`（优先取 deb，国际 `cdn.kimi.ai` / 国内 `cdn.kimi.com`） |
| appclone-bin | GitHub Releases API |
| qoder-agent / qoder-cn-agent | electron-builder 的 `latest-linux.yml` |
| qoder-ide | `center.qoder.sh` 更新接口（多次取样取最新，CDN 节点滞后时回退到 `release/latest` RPM 的 NEVRA） |
| qoder-cn-ide | RPM lead 的 NEVRA（HTTP Range 只取前 96 字节） |
| qoderwake-bin / qoderwake-cn-bin | 官方 channel `manifest.json` 的 `latest` 与 Linux amd64 归档 sha256 |
| mimo-desktop-bin | 官方 `mimodesktop` 渠道 `manifest.json` 的 `platforms["linux-x64-deb"]`（版本、URL、sha256；`latest` 别名会滞后，不可用） |
| mimo-desktop-intl-bin | 同上，取 `mimodesktopai` 渠道 |
| zcode-intl-bin / zcode-cn-bin / zcode-zai-cn-bin | 官方下载页的 linux-x64 deb 链接，再读 control 归档的 `Version`（含 Debian revision） |
| gw2api-bin | GitHub Releases API |
| apifox-appimage-bin | 官方 `download/latest.yml`（与 Linux AppImage 同一发布版本） |
| kilo-desktop-bin | 官方 `latest` deb（control `Version` 自 1.0.2 起会随版本走，再拼上 Last-Modified 日期；同版本重建也算更新） |
| claudemom | GitHub 版本 tag（上游不发 Linux 产物，也没有 release 版本语义） |
| monkeyai-bin | 官方 electron-builder `latest-linux.yml`（优先取 deb，`release.monkeycode-ai.com`） |
| loomy-app-bin | 官网 `/api/download?platform=win` 重定向文件名（`Loomy-Setup-<ver>.exe`；站点无 Linux 入口，跟踪的是 Windows 版本，可能领先于镜像里的 deb） |
| trae-ide / trae-cn-ide | 官方 icube 版本清单，取 Linux 构建号 |
| freecode-desktop-bin | 官网 `/download/linux-x64` 的 302 Location 取 `v<release>`，再确认同一 release 目录下 `.pkg.tar.zst` 存在（官网只链 deb） |
| fengmotion-appimage-bin | GitHub `releases/latest`，且必须包含 `FengMotion-<ver>-x86_64.AppImage` 资产（缺则报错，避免只有 mac/win 时误报） |
| zed-markdown-bin | GitHub `releases/latest`，必须含 `ZedMarkdown-<ver>-x86_64.tar.gz` 资产 |
| zedsecure-appimage-bin | GitHub `releases/latest`，必须同时含 `ZedSecure-<ver>-x86_64.AppImage` 与 `ZedSecure-<ver>-aarch64.AppImage` |
| zed-linux-bin / zed-linux-preview-bin | 官方 `/api/releases/<channel>/latest/zed-linux-x86_64.tar.gz` 的 307 Location 里取 `v<ver>`（预览通道标签是 `v<ver>-pre`，没有只回版本的接口） |

## 邮件通知（GitHub Actions）

`.github/workflows/upstream-check.yml` 每 2 天 03:00 UTC（也可手动触发）运行探测。
有包待更新或探测失败时，job 以非 0 退出，GitHub 会把「workflow 失败」的邮件发到
触发该定时任务的账号（即最后修改 `cron` 那一行的提交者，当前是仓库维护者），
无需配置任何 SMTP 凭证。全部为最新时 job 成功，不发送任何邮件。
不再创建 Issue，也不在 CI 里构建或发布。

可选：如果还想额外用 SMTP 直接发信（例如发给别的地址），在仓库
`Settings → Secrets and variables → Actions` 配置下表；不配置也不影响上面的失败通知。

| Secret | 说明 |
|---|---|
| `SMTP_HOST` | 可留空，默认 `smtp.qq.com` |
| `SMTP_PORT` | 可留空，默认 `465`（SSL） |
| `SMTP_USER` | 发件邮箱，默认 `710080675@qq.com` |
| `SMTP_PASS` | 该发件邮箱的 SMTP 授权码（QQ 邮箱需在设置里生成，不是登录密码） |
| `MAIL_TO` | 收件地址，默认 `710080675@qq.com` |

未配置 `SMTP_PASS` 时脚本跳过 SMTP 发信，探测本身照常执行。
GitHub 自带通知依赖该账号在 `Settings → Notifications` 里没有关闭 Actions 邮件，
且账号主邮箱是 `710080675@qq.com`。

**为什么不在 CI 里自动更新/发布**：

- 自动发布 AUR 需要把私钥放进仓库 Secret，且属于「发布」动作，按仓库规则必须人工确认。
- runner 上完整构建这些 Electron 包会触及单 job 6 小时上限与磁盘配额。
- 公开仓库的 scheduled workflow 在 60 天无活动后会被自动禁用。

结论：**CI 只负责探测与邮件提醒，构建与 AUR 发布留在本地人工执行**。
workflow 只有 `contents: read` 权限。
