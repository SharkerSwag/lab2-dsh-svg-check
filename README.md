# SVG Check for DeepSeek Harness

`/svg-check` 是一个 DeepSeek Harness 人类命令。把智能体生成的 SVG 片段粘贴进去，就能检查 XML 和重复 ID，并得到元素数量、类型和最大嵌套深度。命令不发送模型请求，也不读取工作区文件。

[详细设计](docs/design.md)

## 安装

需要 Node.js 24.9 或更新版本，并使用 **DeepSeek Harness 0.2.2-rc.5**。在本仓库运行：

```powershell
npm ci
npm test
npm pack
dsh plugin --profile web add ./dsh-svg-check-0.1.0.tgz
dsh web
```

打开 Web 客户端的命令输入，键入 `/svg-check` 并选中菜单项，再粘贴空格及 SVG 内容后发送：

```text
/svg-check <svg><g><rect id="r"/><text>标题</text></g></svg>
/svg-check <svg><g id="a"/><path id="a"/></svg>
```

第一条返回 3 个根下元素、深度 3 和无重复 ID。第二条报告重复 ID `a`。格式错误、非 SVG 根和过大输入会返回错误。粘贴内容上限为 256 KiB，解析器拒绝 DTD。检查范围是 XML 结构与 ID，样式和渲染由 SVG 工具验证。

在隔离的 Web profile 中安装打包产物，两条命令均返回了预期结果。验证时使用本机模型请求计数端点，两条命令合计触发 0 次模型请求。若初始会话还未显示命令回执，可从侧栏打开当前会话查看。

[命令菜单](docs/web-command-menu.png) · [正常返回](docs/web-valid-svg.png) · [重复 ID 返回](docs/web-duplicate-ids.png)

## 可复现验证

`npm test` 在编译后验证命令注册、成功结果和异常输入。[运行记录](docs/runtime-demo.txt) 来自官方 DSH 命令注册表，覆盖注册、调用、错误返回和卸载。仓库还提供同样的无模型运行脚本：

```powershell
node scripts/runtime-demo.mjs "<安装了 @deepseek-ai/dsh@0.2.2-rc.5 的 npm prefix>"
```

打包的 `dsh.bundle.patch` 声明 Cordis 配置层。入口通过 `commands` 服务注册命令，`SvgCheck` 独立负责解析和统计。官方接口说明见 [命令注册](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/interaction/commands/README.md) 和 [插件打包](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/user/develop/basic/publish.md)。

课程项目的整体架构、VSCode 扩展和 SVG CLI 见 [Lab2 导航](https://github.com/SharkerSwag/lab1-svg-editor)。
