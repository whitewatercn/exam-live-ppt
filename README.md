# 题卷转直播 PPT

`exam-live-ppt` 是一个 AI 技能，用于把带答案和解析的 Word 或 Excel 题卷转换成可编辑的直播讲题课件。它沿用研大押题卷的 16:9 横屏模板，题干（含共用病例）为 **25 磅**，选项为 **26 磅**。

常规题一页展示题干、选项、正确答案和解析。遇到长题干、长选项或长解析，题目页保留题干、选项和正确答案，完整解析放在紧接的下一页。共用题干和共用选项会放入各自对应的题页。

## 安装

### Codex

在 macOS 或 Linux 终端执行以下命令，将技能安装到用户目录，供各项目使用：

```bash
mkdir -p ~/.agents/skills
git clone https://github.com/whitewatercn/exam-live-ppt.git ~/.agents/skills/exam-live-ppt
```

只在某个项目使用时，把仓库放在项目根目录的 `.agents/skills/exam-live-ppt/` 下。也可以手动下载仓库，把 [SKILL.md](SKILL.md) 放在同样的位置。安装后打开一个 Codex 聊天，输入 `$exam-live-ppt` 选择技能。如果技能列表里没出现，重启 Codex 后再试。[Codex 技能文档](https://developers.openai.com/codex/skills)

### 腾讯 WorkBuddy

1. 在本仓库点击 **Code → Download ZIP**。也可以将含有 `SKILL.md` 的 `exam-live-ppt` 文件夹压缩成 ZIP。
2. 在 WorkBuddy 打开 **专家·技能·连接器 → 技能 → 添加技能 → 上传技能**，选择 ZIP。部分版本的入口叫「导入技能」。
3. 在已安装技能列表中确认 `exam-live-ppt` 已启用，再新建对话使用。[WorkBuddy 上传技能入口示例](https://main.qcloudimg.com/raw/document/product/pdf/862_129183_cn.pdf#page=5)

其他支持 Agent Skills 的工具，可以按该工具的说明导入含有 `SKILL.md` 的文件夹或 ZIP。生成 PPT 需要宿主支持读取附件，并具备创建演示文稿或写出 `.pptx` 的能力。

## 用 Word 或 Excel 生成 PPT

1. **准备题卷。**
   - **Word（.docx）**：建议使用答案解析版。按原题号组织题干、选项、正确答案和解析。使用「第 56–58 题共用题干」等标记注明材料适用的题号。
   - **Excel（.xlsx）**：建议一行一题，至少包含「题干」「选项」「正确答案」「解析」，可另加「题号」「题型」「科目」。选项可以在同一单元格内用 `[A]`、`[B]` 等标记并换行，多选题答案可写成 `AB`。
2. **上传文件并发送指令。** 在 Codex 可用 `$exam-live-ppt` 显式调用。在 WorkBuddy 可写「使用 exam-live-ppt 技能」。
3. **获取课件。** 如果工具直接生成 `.pptx`，下载后即可用 PowerPoint 或 WPS 打开。如果返回在线演示文稿，在演示文稿里导出为 PowerPoint（`.pptx`）。

**可直接复制的指令**

> 使用 exam-live-ppt 技能，把我上传的 Word 或 Excel 题卷做成直播讲解 PPT，按原题号处理全卷。题干 25 磅、选项 26 磅。拥挤的题把完整解析移到紧接的下一页，正确答案留在题目页。
