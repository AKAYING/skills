# y2k-toy-poster ｜ 真人照片转积木人偶海报

上传一张人像，得到一张 3:4 竖版全身海报。真人头部保留原照的脸型、肤色、发丝和表情，搭配光亮的 ABS 积木身体。扶眼镜、托脸或拿东西时，C 形手爪会尽量在原来的位置接触镜框、脸或道具。

## 在 OpenAI Codex 里安装

复制下面整句发给 Codex，需要能联网访问 GitHub 并写入本地技能目录。

> 请用 $skill-installer 从 https://github.com/AKAYING/y2k-toy-poster 安装根目录的 Skill，参数为 --repo AKAYING/y2k-toy-poster --path . --name y2k-toy-poster

装好后新开对话，上传一张清晰单人照，发送以下口令。

> 使用 y2k-toy-poster 生成

如果未识别，重启 Codex 后用 $y2k-toy-poster 生成。也可手动下载仓库 ZIP，解压后将 [SKILL.md](SKILL.md) 放进当前项目的 .agents/skills/y2k-toy-poster/ 目录，再从该项目开启新对话。

## 顶部英文大字

默认根据照片选一个英文单词，用大写粗斜体横跨背景顶部。想自己定标题，可以说「使用 y2k-toy-poster 生成，标题用 DREAM」。想保留纯色背景，可以加「不要文字」。

## 已安装怎么更新

在 Codex 中发送「请从 https://github.com/AKAYING/y2k-toy-poster 的 main 分支更新已安装的 y2k-toy-poster，先备份本地修改，再替换 SKILL.md 和 README.md」。更新后新开对话。手动安装的用户可直接用最新版 SKILL.md 替换原文件。如果项目和个人目录都有副本，请同步更新。

## 选照片和使用条件

- 需要支持加载 Skill、读取图片、用原图作参考编辑并返回图片的 AI 环境，以及可用的生图权限和额度。Skill 本身只包含指令，不提供模型或额度。
- 近景也能用。想保留手势，请让手、接触位置和道具清晰入镜。只上传有权使用的照片，无需把照片传到 GitHub。
- 普通照默认先在内部做棚拍校正，再生成人偶。若无法保证中间图隐藏，会把校正合并进一次生成。正面平视、相貌清楚且造型可沿用的照片直接出人偶。最终只交付一张海报。
- 头部与积木身体的目标高度比约为 57:43。生成结果会有差异，可指出具体偏差要求调整，例如“保持脸和服装，手爪再靠近镜框”。

## 验证范围

在 ChatGPT 工作模式中验证过创作流程。在 Windows 版 OpenAI Codex CLI 的独立项目中手动安装 Skill，附上一张棚拍近景并发送上述中文口令，生成了 1086 × 1448 的全身海报，保留了原照表情和手部互动。未验证普通 ChatGPT 对话能直接从 GitHub 安装，也未测试其他 AI 客户端。
