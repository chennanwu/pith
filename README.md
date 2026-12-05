# Pith

A compact Obsidian theme for reading and writing bilingual notes.

Pith 为中文和英文笔记提供紧凑的排版，正文最大宽度为 900px，阅读视图和实时预览共用字号、行高与间距。主题包含浅色、深色配色，以及桌面标签栏、文件树、提示框和代码块样式。

![Pith 浅色模式](images/pith-light.png)

[查看深色预览](images/pith-dark.png)

## 手动安装

1. 在库的 `.obsidian/themes/` 下创建 `Pith/`。
2. 将仓库根目录的 `manifest.json` 和 `theme.css` 放进 `Pith/`。
3. 重启 Obsidian，打开「设置 → 外观 → 主题」选择 Pith。如果曾启用旧版 `notion-compact` 或 `obsidian-ui` 片段，切到 Pith 时关闭这两个片段。

主题可独立使用。安装 Editing Toolbar 后，Pith 会为其固定工具栏提供界面样式。用户可以在插件内自行配置命令和图标。

## 开发

`src/notes.css` 负责正文、标题和笔记内容。`src/interface.css` 负责窗口和侧栏。修改源文件后，从仓库根目录运行：

```sh
python3 scripts/build.py
python3 scripts/build.py --check
```

建议建一个独立的测试库，在其中链接本仓库。把命令中的两个路径换成仓库和测试库的实际位置。

```sh
mkdir -p "/path/to/test-vault/.obsidian/themes"
ln -s "/path/to/pith-obsidian-theme" "/path/to/test-vault/.obsidian/themes/Pith"
```

首次添加或修改 `manifest.json` 后重启 Obsidian。重新生成 `theme.css` 后，从命令面板执行「重新加载应用」。在 macOS 的测试库里，软链接可以用于安装主题，仓库中的 CSS 变动需要重新加载应用才能读到。

## 验证范围

- 已在 macOS 上使用 Obsidian 1.15.1 验证浅色和深色、阅读和实时预览，以及无社区插件时的加载。
- Windows、Linux 和移动端尚待实机验证。桌面部分窗口和侧栏布局有 macOS 专用规则。

## 发布

提交前执行 `python3 scripts/build.py --check`，确认公开作者名与截图。GitHub Release 的标签须与 `manifest.json` 的版本一致，并单独上传 `manifest.json` 和 `theme.css`。社区主题目录可使用 `images/cover.png` 作为截图。[Obsidian 主题发布指南](https://docs.obsidian.md/Themes/App%20themes/Submit%20your%20theme)

## 致谢

参考了 Cupertino 的桌面侧栏、Baseline 的搜索框和 Minimal 的状态栏。第三方 MIT 声明保留在发布用的 CSS 中。[Cupertino](https://github.com/svnaxis/obsidian-cupertino) · [Baseline](https://github.com/svnaxis/obsidian-baseline) · [Minimal](https://github.com/kepano/obsidian-minimal)

## 许可证

Pith 采用 [MIT License](LICENSE)。
