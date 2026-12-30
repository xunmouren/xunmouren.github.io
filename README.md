# Yixuan Li Portfolio + Blog

- `index.html`：个人主页
- `style.css`：主页与共享主题样式
- `blog/index.html`：博客列表（支持分类和搜索）
- `blog/posts/`：文章详情页
- `blog/blog.css`：博客专属样式

直接使用静态托管即可。新增文章时，复制 `blog/posts/` 中的 HTML 文章模板，再在 `blog/index.html` 的 `blog-list` 中增加一张文章卡片。主题和语言设置通过 localStorage 在主页与博客页之间共享。
