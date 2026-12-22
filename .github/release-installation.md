## 更新内容

- 在 **系统 → Argon 主题设置** 中新增五档界面圆角，可从直角调至默认圆角的两倍，并实时预览效果（[#758](https://github.com/jerrykuku/luci-theme-argon/issues/758)）。
- 修复部分手机浏览器在系统暗色、Argon 亮色时自动压暗登录页和后台的问题（[#760](https://github.com/jerrykuku/luci-theme-argon/issues/760)）。
- 修复部分固件的 BusyBox `flock` 不支持等待参数，导致无法检查更新的问题（[#759](https://github.com/jerrykuku/luci-theme-argon/issues/759)）。
- 修复 Safari 中实时连接列表刷新时跳回顶部的问题（[#757](https://github.com/jerrykuku/luci-theme-argon/issues/757)）。
- 侧栏会根据可用宽度调整长主机名的字号。修复主机名中连字符不显示的问题，亮色登录页改用常规字重和主题色显示主机名（[#574](https://github.com/jerrykuku/luci-theme-argon/issues/574)、[#754](https://github.com/jerrykuku/luci-theme-argon/issues/754)、[#756](https://github.com/jerrykuku/luci-theme-argon/issues/756)）。
- 为禁用的表单字段加上虚线边框和独立底色，用斜体区分提示文字和已填入的值（[#755](https://github.com/jerrykuku/luci-theme-argon/issues/755)）。
- 改善暗色模式下网络接口和防火墙自定义区域标签的可读性（[#205](https://github.com/jerrykuku/luci-theme-argon/issues/205)、[#554](https://github.com/jerrykuku/luci-theme-argon/issues/554)）。
- 按钮和选中项保留设定的主题色，文字保持白色。若文字不够清晰，请选择较深的主题色（[#753](https://github.com/jerrykuku/luci-theme-argon/issues/753)）。
- 在提供软件包更新时间的 LuCI 版本中，升级软件包后浏览器会重新加载脚本和翻译，避免沿用旧缓存（[#648](https://github.com/jerrykuku/luci-theme-argon/issues/648)）。

## What changed

- Preview five corner radius settings in **System → Argon Config**, from square corners to twice the default radius ([#758](https://github.com/jerrykuku/luci-theme-argon/issues/758)).
- Prevent mobile browsers from darkening the login page and admin interface when the system uses dark mode and Argon uses light mode ([#760](https://github.com/jerrykuku/luci-theme-argon/issues/760)).
- Restore update checks on firmware that ships BusyBox `flock` without the wait option ([#759](https://github.com/jerrykuku/luci-theme-argon/issues/759)).
- Keep the scroll position in Safari when the real-time connections table refreshes ([#757](https://github.com/jerrykuku/luci-theme-argon/issues/757)).
- Fit long hostnames to the sidebar and restore missing hyphens. The light login page now shows the hostname in regular weight and the theme color ([#574](https://github.com/jerrykuku/luci-theme-argon/issues/574), [#754](https://github.com/jerrykuku/luci-theme-argon/issues/754), [#756](https://github.com/jerrykuku/luci-theme-argon/issues/756)).
- Give disabled fields a dashed border and a distinct background. Italic placeholders make hints easier to distinguish from entered values ([#755](https://github.com/jerrykuku/luci-theme-argon/issues/755)).
- Improve the contrast of custom zone labels on the network interfaces and firewall pages in dark mode ([#205](https://github.com/jerrykuku/luci-theme-argon/issues/205), [#554](https://github.com/jerrykuku/luci-theme-argon/issues/554)).
- Keep the selected accent color behind white text on buttons and selected items. Choose a darker accent if the text is hard to read ([#753](https://github.com/jerrykuku/luci-theme-argon/issues/753)).
- Refresh cached scripts and translations after package upgrades on LuCI versions that expose the package update time ([#648](https://github.com/jerrykuku/luci-theme-argon/issues/648)).

使用 v3.1.0 或更高版本的用户可在 **系统 → Argon 主题设置 → 主题更新** 中检查并安装本版。

From v3.1.0 or later, open **System → Argon Config → Theme updates** to check for and install this release.

[中文安装说明](https://github.com/jerrykuku/luci-theme-argon/blob/v3.2.3/README_ZH.md#安装) · [English installation guide](https://github.com/jerrykuku/luci-theme-argon/blob/v3.2.3/README.md#install)
