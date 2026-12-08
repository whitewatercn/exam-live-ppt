# 题卷转直播 PPT

`exam-live-ppt` 是一个 AI 技能，用于把带答案和解析的 Word 或 Excel 题卷转换成可编辑的直播讲题课件。它沿用研大押题卷的 16:9 横屏模板，题干（含共用病例）为 **25 磅**，选项为 **26 磅**。

常规题一页展示题干、选项、正确答案和解析。遇到长题干、长选项或长解析，题目页保留题干、选项和正确答案，完整解析放在紧接的下一页。共用题干和共用选项会放入各自对应的题页。

## 通过 AI 对话安装

打开 Codex 或腾讯 WorkBuddy，新建对话，复制对应的安装指令发给 AI。安装完成后，让 AI 确认技能名和安装位置。若客户端需要重新加载技能，开一个新对话再使用。

### Codex

> 请把 https://github.com/whitewatercn/exam-live-ppt 安装为我的 Codex 用户级技能。请读取仓库里的 SKILL.md，使用 Codex 支持的方式安装 exam-live-ppt，让我在所有项目中都能使用。安装后请检查是否成功，并告诉我怎样调用。

安装成功后，可以在 Codex 对话中输入 `$exam-live-ppt`。[Codex 技能文档](https://developers.openai.com/codex/skills)

### 腾讯 WorkBuddy

> 请把 https://github.com/whitewatercn/exam-live-ppt 安装为我的 WorkBuddy 技能。请读取仓库里的 SKILL.md，按当前 WorkBuddy 版本支持的方式导入并启用 exam-live-ppt。如果需要我在客户端确认或上传文件，请先准备好可导入的技能包，再告诉我在哪里操作。

安装成功后，新建对话并说「使用 exam-live-ppt 技能」。如果当前版本要求手动确认，按 AI 提示在技能界面完成导入。[WorkBuddy 上传技能入口示例](https://main.qcloudimg.com/raw/document/product/pdf/862_129183_cn.pdf#page=5)

其他支持 Agent Skills 的 AI 工具，也可以发送仓库链接，请它按自己的方式安装其中的 `SKILL.md`。生成 PPT 需要宿主支持读取附件，并具备创建演示文稿或写出 `.pptx` 的能力。

## 用 Word 或 Excel 生成 PPT

1. **准备题卷。**
   - **Word（.docx）**：建议使用答案解析版。按原题号组织题干、选项、正确答案和解析。使用「第 56–58 题共用题干」等标记注明材料适用的题号。
   - **Excel（.xlsx）**：建议一行一题，至少包含「题干」「选项」「正确答案」「解析」，可另加「题号」「题型」「科目」。选项可以在同一单元格内用 `[A]`、`[B]` 等标记并换行，多选题答案可写成 `AB`。
2. **上传文件并发送指令。** 在 Codex 可用 `$exam-live-ppt` 显式调用。在 WorkBuddy 可写「使用 exam-live-ppt 技能」。
3. **获取课件。** 如果工具直接生成 `.pptx`，下载后即可用 PowerPoint 或 WPS 打开。如果返回在线演示文稿，在演示文稿里导出为 PowerPoint（`.pptx`）。

**可直接复制的指令**

> 使用 exam-live-ppt 技能，把我上传的 Word 或 Excel 题卷做成直播讲解 PPT，按原题号处理全卷。题干 25 磅、选项 26 磅。拥挤的题把完整解析移到紧接的下一页，正确答案留在题目页。
