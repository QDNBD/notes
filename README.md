# 碎片

记录、展示、积累 —— 先动起来。

- 线上地址：<https://qdnbd.github.io/notes/>
- 私密草稿区：[notes-drafts](https://github.com/QDNBD/notes-drafts)（私有仓库，本机在 `D:\code\notes-drafts`）

## 怎么写一条

1. 在 `_notes/` 下新建一个文件：`YYYY-MM-DD-英文短名.md`，例如 `2026-12-31-debug-thought.md`。
2. 复制 `_templates/note.md` 的开头，改成这条自己的标题、日期、标签：

   ```markdown
   ---
   title: 这句话就是标题
   date: 2026-12-31
   tags: [踩坑, AI对话]
   ---

   正文。想多想少随你：长的一屏，短的一句也行。
   ```

3. 保存，提交并推送；等一两分钟 GitHub Pages 自动更新：

   ```powershell
   cd D:\code\notes
   git add -A
   git commit -m "note: 标题一句话"
   git push
   ```

也可以直接跟 AI 助手说“把这段记到 notes”，让它帮你写文件、提交、推送。

## 标签

用标签代替分类，想到什么写什么，例如：

`#随手记` `#AI对话` `#踩坑` `#奇怪想法` `#以后想试`

## 私密草稿

不确定要不要公开的，先写在 `D:\code\notes-drafts\drafts\` 里（私有仓库，只有自己能看到）。
决定公开时，把内容搬进 `D:\code\notes\_notes\`，补上开头的 front matter 再推送即可。

## 目录结构

```
notes\
  _config.yml          Jekyll 配置（主题、notes 集合）
  _layouts\note.html   碎片的展示模板
  _templates\note.md   新碎片的模板
  index.md             首页（按日期倒序列出）
  tags.md              按标签浏览
  _notes\              已公开的碎片，一条一个 md 文件（Jekyll 集合目录，开头的下划线是必需的）
```

## 以后想加再加

- 自定义域名、页面样式
- 从若干条碎片里整理成长文
- 把最顺眼的几条发到即刻 / 小红书（原样贴，不用重写）
