# dsh-panel-organizer · 面板整理

把 DeepSeek Harness 左侧栏里用不到的面板图标收起来，按「内置 / 插件」分组管理；点侧栏的「更多」可以把所有面板临时铺开，再点一次收起。

A small DeepSeek Harness plugin that hides unused panels from the left rail, grouped by origin, and turns the rail's **More** button into an expand/collapse toggle.

![DeepSeek Harness 网页端截图：收起状态下只有插件入口，点更多后出现自动化任务](docs/media/sidebar-more.webp)

上图为 DeepSeek Harness Web `0.2.3-alpha.2` 的侧栏实拍。示例将「自动化任务」收进「更多」，点击展开后可再次访问。再次点击「更多」，侧栏会恢复收起。

## 功能

- **逐面板显隐**：设置页里有每个面板的开关，关掉即从左侧栏消失。
- **按来源分组**：内置面板（DSH 本体自带）和插件面板（第三方插件注册的）分开展示，支持整组一键收起/展开。
- **「更多」= 展开全部**：点一下把被隐藏的、以及当前没固定的面板全部铺在左侧栏里；按钮同时换成折叠箭头，再点恢复原样。带 170ms 的高度/透明度过渡，并尊重系统的「减少动态效果」。
- **临时访问**：展开后可以打开已收起的面板。「插件」入口始终可见。重名面板保持原样，避免一次收起多个入口。
- **本地保存**：插件将偏好写入当前浏览器的 localStorage。

## 安装

```sh
dsh plugin --profile desktop add Asterlyra/dsh-panel-organizer
```

使用独立 Web 配置时，将命令中的 `desktop` 改为 `web`。也可在 Harness 的「插件」页使用「添加插件」，或从 [v0.4.0 发布页](https://github.com/Asterlyra/dsh-panel-organizer/releases/tag/v0.4.0) 获取预构建包。安装后刷新界面。

## 使用

1. 在支持插件设置扩展页的宿主中，从「设置 → 插件 → 面板整理」打开面板开关。
2. 关闭要收起的入口，也可以一次收起内置或插件面板。
3. 点击侧栏「更多」临时展开所有入口，再点一次恢复收起。
4. 用设置页的「全部显示」清除保存的隐藏偏好。

## 工作原理

- 只通过官方扩展点接入：注册 `settings.plugins.tab` 设置页，向 `shell.overlay` 注入一段 `<style>`，按面板的 `aria-label` 匹配已固定的面板行。重名项跳过该规则。
- 「更多」按钮的点击在 document capture 阶段被拦截（`closest('button[aria-haspopup="menu"]')` 且位于 `[class*="panelList"]` 内），阻止默认菜单，改为切换 `<html data-dsh-panels-expanded>`；同时把不在 rail 里的面板补成同尺寸的按钮，点击走官方的 `ctx.layout.selectPanel(id)`。

## 兼容性

插件依赖 DSH Web 的侧栏和设置扩展点。在 `0.2.3-alpha.2` 上验证了侧栏收起与临时展开。该版本的「插件管理」打开独立插件列表，没有显示面板整理的开关页。

## 开发

```sh
git clone https://github.com/Asterlyra/dsh-panel-organizer
cd dsh-panel-organizer
dsh plugin --profile desktop add link:$PWD   # 本地链接开发
```

改 `client.js` 后刷新页面即可；`node --check client.js` 做语法检查。

## License

MIT
