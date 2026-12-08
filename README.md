# Minecraft Server Pilot

面向 Windows 10/11 的 Minecraft Java 版服务端管理器：自动下载、安装、验证、配置与故障诊断 Vanilla、Paper、Fabric 和 Forge 服务端。

> 只需要单独安装或管理 Java？请使用独立项目 [Java Pilot](https://github.com/RatscOvO/java-pilot)。

## 已实现

- 原版 Vanilla：读取 Mojang 官方版本清单，覆盖清单中带服务端 JAR 的正式版与快照。
- Paper 插件服：只选择 PaperMC 官方稳定构建。
- Fabric 模组服：自动选择稳定 Loader 与 Installer。
- Forge 模组服：解析官方 Maven 元数据，兼容新旧安装器与两种启动结构。
- Java 精确匹配：优先复用本机同主版本 Java；用户可选择自动便携下载（Temurin 失败再切 Azul）或仅使用已安装 Java并暂停获取手动说明。
- 下载网状容错：连接超时、每源重试、断点续传、官方/权威/国内镜像回退、SHA/大小校验、原子落盘。
- 安装验证：自动接受 EULA；可下载一次性 spark 测试组件；启动成功后安全停服、清理测试组件与世界，再纯净启动一次。
- Fabric 测试依赖：自动解析并安装 Fabric API 前置；测试完成后与 spark 一起清理。
- 自动纠错：启动阶段可重写未生效 EULA、切换被抢占端口、降低无法分配的内存、隔离失败测试组件并复测。
- 可恢复会话：失败或取消后保存 `.pilot-session.json`，同一请求会续作原目录并复用完整下载/断点。
- 真正的引导模式：发行版与 Java、EULA 与安全配置、测试组件、最终交付分别确认。
- 故障报告：WPF、后台任务、下载、安装器和服务端进程均保留完整异常链与 UTF-8 日志。
- 便携交付：`server-pilot.json`、`Start-Server.cmd`、`NETWORK-GUIDE.txt` 与独立便携 Java（需要时）。
- 交付后管理：载入已有服务端，修改内存并原子更新 JSON/启动文件，再在独立控制台启动。
- 中文属性面板：按当前 Minecraft 版本和真实 `server.properties` 字段显示正版验证、白名单、玩家数、难度、模式、视距等常用设置；未知字段原样保留，保存前自动备份。
- 联机诊断：显示局域网地址和端口监听状态；经用户确认与 UAC 同意，可只为指定 Java、TCP 端口和专用网络创建防火墙规则。

## 构建

```powershell
dotnet build .\MinecraftServerPilot.sln -c Release
dotnet run --project .\tests\MinecraftServerPilot.SmokeTests\MinecraftServerPilot.SmokeTests.csproj -c Release
dotnet run --project .\tests\MinecraftServerPilot.SmokeTests\MinecraftServerPilot.SmokeTests.csproj -c Release -- --providers --session-resume --guided-cancel
dotnet publish .\src\MinecraftServerPilot\MinecraftServerPilot.csproj -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true -o .\dist\win-x64
```

最终用户只需运行 `dist\win-x64\MinecraftServerPilot.exe`，不需要预装 .NET，也不需要运行 PowerShell 脚本。

## 安全边界


- 不静默关闭正版验证、不自动暴露 RCON、不整体关闭防火墙。
- 不自动下载任意搜索结果中的未知模组；兼容性测试只使用已知的开源 spark 项目。没有匹配构建时安全降级为加载器级验证。
- 已有同名且非空的服务端目录不会被覆盖，会创建带时间戳的新目录。
- 自动清理只允许发生在本次新建的服务端目录内。
- Paper、Fabric、Forge 并非支持 Mojang 的每一个版本；无官方构建时会明确说明，不会伪造下载地址。

## 项目结构

- `src/MinecraftServerPilot`：WPF 桌面应用与核心服务。
- `tests/MinecraftServerPilot.SmokeTests`：无第三方测试框架的核心规则与下载回退测试。
- `tests/FakeJavaShim`：测试用假 Java 程序。
- `docs/ARCHITECTURE.md`：状态机、来源策略和错误恢复说明。
- `docs/REQUIREMENTS-AUDIT.md`：逐条原始需求审计。
- `docs/TEST-MATRIX.md`：真实版本与恢复路径验收记录。

## 相关项目

- [Java Pilot](https://github.com/RatscOvO/java-pilot)：独立的 Java 自动下载、便携安装与环境管理工具。
