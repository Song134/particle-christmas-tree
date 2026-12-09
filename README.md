# 粒子圣诞树：微信分享说明

## 在线体验

[打开粒子圣诞树](https://song134.github.io/particle-christmas-tree/)

## 先了解两种文件

- `index.html` 是浏览器版粒子圣诞树，上传到静态网站托管后，好友点链接即可打开。
- `particle_tree.py` 是 Pygame 桌面版，不能直接作为微信网页运行；运行它需要电脑安装 Python 和 Pygame。

下面的分享包只包含网页版 `index.html` 和本说明，不包含其他项目文件。

## 方式一：GitHub Pages 免费发布

### 1. 创建一个专门的网站仓库

1. 登录 [GitHub](https://github.com/)。
2. 点击右上角 **+**，选择 **New repository**。
3. 仓库名称可填写 `particle-christmas-tree`。
4. 选择 **Public**，然后点击 **Create repository**。公开网页需要公开仓库；分享包里只有动画网页和说明。

### 2. 上传网页

1. 在新仓库页面点击 **Add file → Upload files**。
2. 解压分享包，把其中的 `index.html` 上传到仓库最外层（不要放进子文件夹）。
3. 点击 **Commit changes** 保存。

### 3. 开启 GitHub Pages

1. 打开仓库的 **Settings → Pages**。
2. 在 **Build and deployment** 下，将 **Source** 选为 **Deploy from a branch**。
3. 将分支选为 **main**，目录选为 **/(root)**，点击 **Save**。
4. 等待部署完成；在 Pages 页面出现的提示中复制网站地址。地址通常类似：

   `https://你的GitHub用户名.github.io/particle-christmas-tree/`

### 4. 先测试，再发给微信好友

1. 先在电脑和手机浏览器分别打开网站地址，确认动画能显示。
2. 在微信聊天中粘贴完整的 `https://` 地址并发送；好友点击即可打开。
3. 如要发朋友圈，可先用手机浏览器打开网页，再通过系统/浏览器的分享菜单选择微信。不同手机的菜单名称可能不同。
4. 如果微信提示风险或页面打不开，先复制链接到手机系统浏览器测试；不要要求好友下载或运行 `.py` 文件。

## 方式二：Netlify 拖放发布

1. 登录 [Netlify](https://www.netlify.com/)。
2. 将分享包解压到一个文件夹，确认 `index.html` 位于该文件夹最外层。
3. 打开 Netlify 的手动部署页面 [app.netlify.com/drop](https://app.netlify.com/drop)，按页面提示拖入该文件夹。
4. 等待部署完成，复制 Netlify 提供的 `https://...` 网站地址，再按上面的微信分享步骤发送。

## 常见问题

- **打开 404：** 确认文件名严格为小写 `index.html`，并且它位于仓库根目录；再检查 Pages 是否选择了 `main` 和 `/(root)`。
- **部署后仍是旧画面：** 等待部署完成后刷新页面，或清除浏览器缓存再打开。
- **微信内无法访问：** 先在手机系统浏览器测试。GitHub Pages、Netlify 等海外托管服务在中国大陆的访问速度和微信内打开情况可能因网络而异；如需稳定面向大陆用户，需改用可在大陆访问的托管服务，通常还要准备域名并按服务商要求完成备案。
- **Python 文件怎么分享：** `.py` 适合分享源码或在电脑上运行。若好友只想看动画，请分享已部署的网页链接。
