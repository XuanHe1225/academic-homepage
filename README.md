# 个人学术主页

基于 [baichen318.github.io 的 template 分支](https://github.com/baichen318/baichen318.github.io/tree/template) 的 be686ed 版本。沿用原版的两份样式表，页首左侧为方形照片，右侧为姓名、联系方式和院系信息。页面文字直接写在 index.html 里，打开这个文件即可浏览。

## 填写资料

暂未填写的联系方式和栏目保存在 index.html 的 HTML 注释中。补充时，去掉对应段落外层的 `<!--` 和 `-->`，再替换示例文字。

- 页首可修改姓名、邮箱、GitHub 链接、学位和院系信息。要更换头像，可直接替换 index.html 旁的 profile.png，建议使用 600 × 600 像素的照片。
- ABOUT：用三到五句话写目前的身份、研究内容和过往经历。
- 联系方式位于姓名下方的 profile-links 中。编辑链接时同步修改显示文字和 href，例如 `<a href="mailto:you@example.com">you@example.com</a>` 和 `<a href="https://github.com/username">username</a>`。学校名称也可以按同样的方法加链接。
- RESEARCH INTERESTS：每个研究方向一行。
- EDUCATION：学位、专业、学校、起止年月。
- PUBLICATIONS：按从新到旧的顺序列出作者、题目、会议或期刊、年份和链接，用 b 标签加粗自己的名字。
- EXPERIENCE：所在机构、起止年月、职位和研究内容。
- TEACHING：学期、课程编号及名称、担任的角色。
- SELECTED AWARDS AND HONORS：奖项名称、颁发单位和年份。

不需要的栏目可以删除对应的 h2 标题及其下方内容。发布前替换示例信息。发布时只需上传 index.html、jemdoc.css、middle-layout.css 和头像文件。
