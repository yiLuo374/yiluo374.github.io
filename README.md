# Yi Luo 的英文个人学术主页

使用 Jekyll 3.10 和 Markdown。目标地址为 https://yiluo374.github.io 。本地预览不会发布网站。

## 本地预览

在仓库根目录使用 Ruby 3.1 和 Bundler。本机可先运行以下命令选择已安装的 Ruby。

```sh
export PATH="/opt/homebrew/Library/Homebrew/vendor/portable-ruby/current/bin:$PATH"
```

其他电脑可使用自己的 Ruby 环境。安装依赖并启动预览。

```sh
bundle config set --local path vendor/bundle
bundle install
bundle exec jekyll serve --host 127.0.0.1 --port 4000
```

浏览器打开 http://127.0.0.1:4000/ 。保存 Markdown 后刷新即可。修改 _config.yml 后请按 Ctrl+C 停止并重新启动。仅检查构建可运行 `bundle exec jekyll build`。

## 修改内容

| 文件 | 内容 |
| --- | --- |
| `_config.yml` | 姓名、院系、学校及网站地址 |
| `index.md` | 首页简介、研究兴趣及精选项目入口 |
| `cv.md` | 简历，以二级标题分节 |
| `publications.md` | 论文，可按年份写二级标题，在下方用列表逐条写作者、题名、期刊和 DOI 链接 |
| `projects.md` | 全部项目列表，可在 include 之前添加介绍 |
| `_projects/*.md` | 每个文件生成一个项目详情页 |
| `assets/` | 图片和样式 |

保留文件顶部两行 `---` 之间的配置。正文使用 Markdown，如 `## Education`、`- List item`、`[Link](URL)`。首页和简历中手写的个人信息需同步更新。发布前请核对所有临时文字，替换示意图和待补充内容。

## 联系邮箱

在 `_data/profile.yml` 中修改 `email` 即可更新全站的邮件链接。清空该字段可隐藏邮件图标。

## 更换头像和展示猫咪

- 将新头像放在 `assets/`，编辑 `_data/profile.yml` 中的 `avatar: /assets/me.JPG`。文件名区分大小写。照片会居中裁成圆形。清空该字段即可恢复 YL 头像。
- 将猫咪照片放进 `assets/cat/`，Cat 页面会按文件名排序，支持 JPG、JPEG、PNG、GIF、WebP。点击照片可打开原图。
- 在 `cat.md` 的两行 `---` 下方可用 Markdown 写介绍。可在顶部的 `captions:` 下按示例填写照片说明，去掉示例行的 `# ` 并保留两格缩进。

## 新增项目

复制一个项目文件，例如新建 `_projects/example.md`，使用英文小写文件名。对应地址是 `/projects/example/`。

```markdown
---
title: "Project title"
order: 4
selected: true
thumbnail: /assets/example-thumb.jpg
cover: /assets/example-cover.jpg
cover_alt: "Study area map"
summary: "One sentence describing the research question."
---
## Overview

Write the project description here.
```

order 越小越靠前。selected 设为 false 时仍显示在 Projects 页。列表模板位于 `_includes/projects.html`。文件名决定链接，修改后旧地址会失效。

## 项目图片

把图片放在仓库的 `assets/` 目录，注意文件名大小写。每个项目的 Markdown 文件顶部可分别设置以下字段。

- `thumbnail` 用于首页和 Projects 列表。手机上会裁成方形，建议将主体放在中央。
- `cover` 用于详情页标题下方，完整显示。可与缩略图使用同一文件，也可删除该行来隐藏封面。
- `cover_alt` 是可选的封面替代文字。

正文可在任意段落之间插入多张图，图片前后各留一个空行。例如在 `_projects/water.md` 中写入

```markdown
![PSWI mapping results](../assets/pswi_results.png)
```

项目模板会自动处理 `../assets/`，也可以直接使用 `/assets/pswi_results.png`。请使用标准 Markdown 图片语法，避免使用 Obsidian 专用的 `![[图片.png]]`。正文图片保持原比例，超出正文宽度时自动缩小。

## 构建与发布

网站采用 GitHub Pages 支持的默认 Liquid 模板和集合，无需额外插件。若以后决定发布，可将源码推送到 yiLuo374.github.io 仓库，并在 Settings → Pages 中选择源码分支的根目录。无需提交 _site 或 vendor。
