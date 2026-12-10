# Lingchu Yang 个人学术主页

纯静态网页,不需要安装或构建任何东西,上传到 GitHub Pages 就能访问。

## 文件说明

| 文件 | 作用 |
| --- | --- |
| `index.html` | 主页的全部内容和样式,改文字只需要改这一个文件 |
| `photography.html` | 摄影页面,右上角目录里的 “Photography” 指向这里 |
| `photos/` | 摄影页面用到的照片 |
| `profile.jpg` | 头像照片 |
| `Lingchu_Yang_CV.pdf` | 页面上 “Curriculum vitae (PDF)” 链接指向的简历 |
| `stix-two-text.woff2`、`stix-two-text-italic.woff2` | 页面字体 STIX Two Text(SIL Open Font License 1.1,可自由使用和分发) |

## 发布到 GitHub Pages

1. 登录 GitHub,新建一个仓库,名字必须是 `你的用户名.github.io`,选择 Public。
2. 进入仓库,点 **Add file → Upload files**,把本文件夹里的所有文件和 `photos` 文件夹一起拖进去(`index.html` 要在仓库根目录,`photos` 要保持是一个文件夹),然后点 **Commit changes**。
3. 打开仓库的 **Settings → Pages**,确认 Source 是 “Deploy from a branch”,Branch 是 `main` 和 `/ (root)`。
4. 等一两分钟,访问 `https://你的用户名.github.io`。

## 日常更新

直接在 GitHub 网页上点开 `index.html`,点铅笔图标编辑,保存后一两分钟生效。

- **新增论文**:在 Publications 部分复制一整段 `<li> ... </li>`,改标题、作者、会议和链接。
- **新增照片**:
  1. 进入仓库的 `photos` 文件夹,点 Add file → Upload files 上传照片。建议先把长边缩到 2000 像素以内,文件名只用英文、数字和短横线,例如 `2027-03-tokyo.jpg`。
  2. 打开 `photography.html`,复制一整段 `<figure> ... </figure>`,把里面出现两次的文件名、`alt="..."` 里的描述和 `<figcaption>` 里的标签改掉。`width`、`height` 和 `--r` 的数字不用改,页面会按照片的实际比例自动调整。
  3. 照片按代码里的先后顺序排列,想调整顺序就移动整段 `<figure>`。
- **换头像**:上传一张同名的 `profile.jpg` 覆盖原文件。
- **换简历**:上传同名的 `Lingchu_Yang_CV.pdf` 覆盖原文件。
- **新增栏目**:除了加一个带 `id` 的 `<h2>` 标题,还要在页面顶部的目录(`<nav class="toc">`)里加一行对应的链接。
- **加链接(如 GitHub)**:在 `index.html` 里搜索 `YOUR-USERNAME`,按注释里的示例添加一行。
- 更新后记得改页面底部的 “Last updated” 日期。
