# PaperReading 项目维护指南

本项目旨在对 ZhengLab 每周一次的 Paper Reading 活动进行记录。为规范记录内容，方便新人快速上手，特撰写此指南。

## 维护内容

本项目需要维护的内容包括每一期 Paper Reading 活动的报告期次、报告时间、报告负责人、论文简介、幻灯片和微信公众号文章。具体为每次活动结束后，修改 `README.md` 并添加该期 Paper Reading 时间、报告负责人信息、论文简介的表格；将讲解幻灯片的 PDF 版本上传至 `materials` 对应日期文件夹下；发布微信公众号文章，并将文章链接至 `README.md` 对应位置。

## 在 `README.md` 中添加表格信息

```markdown
### 【18-xx】报告时间：2018 年 xx 月 xx 日（星期三）晚上 19:00（北京时间）

| 报告负责人 | 论文简介 | 幻灯片 | 公众号文章 |
| :------: | :-----: | :---: | :------: |
| 某某童鞋 | PAPER_INFO | [PDF](materials/2018xxxx/SLIDE_FILE) | [链接](公众号文章链接) |
| 某某童鞋 | PAPER_INFO | [PDF](materials/2018xxxx/SLIDE_FILE) | [链接](公众号文章链接) |
```

论文简介包括论文名字、出处（会议/期刊）、年份。需要对论文名字添加超链接，最好链接到对应论文的摘要页面，而不是直接链接到 PDF 文件。例如 `PAPER_INFO` 可以写为 `[Densely Connected Convolutional Networks](https://arxiv.org/abs/1608.06993v5). In CVPR, 2017.`，显示为 [Densely Connected Convolutional Networks](https://arxiv.org/abs/1608.06993v5). In CVPR, 2017.

如果对 Markdown 表格排版存在问题，可以搜索一些[教程](http://xianbai.me/learn-md/article/extension/table.html
)或讨论交流。Markdown 的内容可以到 GitHub 网站任找一个 Issue 或者 Wiki 进行预览。

## 上传讲解幻灯片

讲解幻灯片应保存为 PDF 格式，并上传至 `materials` 中对应日期的文件夹下。命名格式为 `论文简称-日期-报告人名字.pdf`。例如，小明同学在 2018 年 5 月 25 日讲解了 AlexNet 论文，他就可以将将讲解幻灯片命名为 `AlexNet-20180525-XiaoMing.pdf`，并上传到 `materials/20180525/` 文件夹下。上传后，在 `README.md` 表格中 `幻灯片` 列添加相对链接 `[PDF](materials/20180525/AlexNet-20180525-XiaoMing.pdf)`。完成后，GitHub 会自动根据相对路径索引到对应的 PDF 文档。

## 添加微信公众号文章链接

在微信公众号文章发布后，也应将微信公众号文章链接添加到 `README.md` 对应列。如微信号文章链接为  `https://mp.weixin.qq.com/s/DmSb6xp7U1s2XjKjaJJmTg`，则应在 `公众号文章` 列添加绝对链接 `[链接](https://mp.weixin.qq.com/s/DmSb6xp7U1s2XjKjaJJmTg)`。