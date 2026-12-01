# 千川投放经验笔记（静态网站）

抖音直播投放 / 巨量千川盯盘经验积累站点。

- 单页静态站，纯 HTML + CSS，无依赖，双击 `index.html` 即可在浏览器打开
- 特色：正文正常表述，晦涩处带 **🌰 点开看大白话** 折叠按钮，点开就地展开通俗版解释
- 内容：专有名词 → 千川工作原理 → 模型分层澄清 → 直播 SOP → 录音精髓四心法 → 一页总结

## 发布到 GitHub Pages

1. 在 GitHub 上新建一个仓库（例如 `qianchuan-notes`，可以设为 Public）
2. 把本文件夹内容推上去：

```bash
cd qianchuan-notes
git init
git add .
git commit -m "init: 千川投放经验笔记"
git branch -M main
git remote add origin https://github.com/<你的用户名>/qianchuan-notes.git
git push -u origin main
```

3. 打开仓库页面 → **Settings → Pages** → Source 选 `Deploy from a branch` → Branch 选 `main` / `(root)` → Save
4. 等约 1 分钟，访问 `https://<你的用户名>.github.io/qianchuan-notes/` 即可看到网站

> 仓库设为 Public 可免费使用 GitHub Pages；Private 仓库需要 GitHub Pro。

## 更新内容

直接编辑 `index.html`（内容都在一个文件里，结构有注释分节），改完 `git add . && git commit -m "update" && git push`，Pages 会自动重新部署。
