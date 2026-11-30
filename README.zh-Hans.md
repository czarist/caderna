<p align="center">
  <img src="branding/caderna/icon.png" width="128" height="128" alt="Caderna 图标：橄榄色方块上以白色线条绘制的打开的笔记本">
</p>

<h1 align="center">Caderna</h1>

<p align="center"><b>基于 Know Giver 白标版本基础构建</b></p>

<h3 align="center">你的考试。你的计划。一位会和你对话的老师。</h3>

<p align="center">
  <a href="README.md">English</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.ja.md">日本語</a> · <a href="README.zh-Hans.md">简体中文</a> · <a href="README.zh-Hant.md">繁體中文</a>
</p>

<p align="center">
  <b>为考试制定学习计划的桌面应用，完全用 Rust 编写。</b><br>
  放入考试大纲或大纲的 PDF，得到按周安排的计划，并和一位会倾听、讲解、出题的老师一起学习。
</p>

<p align="center">
  <a href="https://www.rust-lang.org"><img alt="Pure Rust, 2024 edition" src="https://img.shields.io/badge/pure%20Rust-2024-52613c?style=flat-square&logo=rust&logoColor=white"></a>
  <a href="https://github.com/emilk/egui"><img alt="UI: egui" src="https://img.shields.io/badge/UI-egui%200.36-52613c?style=flat-square"></a>
  <a href="https://www.sqlite.org"><img alt="Storage: SQLite" src="https://img.shields.io/badge/storage-SQLite-52613c?style=flat-square&logo=sqlite&logoColor=white"></a>
  <a href="https://typst.app"><img alt="Handouts: Typst" src="https://img.shields.io/badge/handouts-Typst-52613c?style=flat-square&logo=typst&logoColor=white"></a>
  <a href="https://huggingface.co/nvidia/nemotron-3.5-asr-streaming-0.6b"><img alt="Speech to text: Nemotron, Parakeet and Whisper" src="https://img.shields.io/badge/speech-Nemotron%20%C2%B7%20Parakeet%20%C2%B7%20Whisper-52613c?style=flat-square&logo=huggingface&logoColor=white"></a>
  <a href="https://github.com/rhasspy/piper"><img alt="Voices: Piper and Kokoro" src="https://img.shields.io/badge/voices-Piper%20%C2%B7%20Kokoro-52613c?style=flat-square"></a>
  <img alt="AI: OpenAI-compatible APIs and GitHub Copilot" src="https://img.shields.io/badge/AI-OpenAI--compatible-52613c?style=flat-square&logo=ollama&logoColor=white">
  <img alt="Sign in: ChatGPT, Claude Code, GitHub Copilot" src="https://img.shields.io/badge/Sign%20in-ChatGPT%20%C2%B7%20Claude%20Code%20%C2%B7%20Copilot-52613c?style=flat-square&logo=openid&logoColor=white">
  <a href="https://github.com/ggml-org/llama.cpp"><img alt="Handwriting OCR: PaddleOCR-VL on llama.cpp" src="https://img.shields.io/badge/OCR-PaddleOCR--VL%20%C2%B7%20llama.cpp-52613c?style=flat-square"></a>
  <img alt="GPU acceleration: CUDA, Vulkan and Metal" src="https://img.shields.io/badge/GPU-CUDA%20%C2%B7%20Vulkan%20%C2%B7%20Metal-52613c?style=flat-square&logo=vulkan&logoColor=white">
  <img alt="Windows" src="https://img.shields.io/badge/-Windows-52613c?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik0wIDBoMTEuNHYxMS40SDB6TTEyLjYgMEgyNHYxMS40SDEyLjZ6TTAgMTIuNmgxMS40VjI0SDB6TTEyLjYgMTIuNkgyNFYyNEgxMi42eiIvPjwvc3ZnPg%3D%3D&logoColor=white&labelColor=111111">
  <img alt="macOS" src="https://img.shields.io/badge/-macOS-52613c?style=flat-square&logo=apple&logoColor=white&labelColor=111111">
  <img alt="Linux" src="https://img.shields.io/badge/-Linux-52613c?style=flat-square&logo=linux&logoColor=white&labelColor=111111">
  <a href="#license"><img alt="License: MIT OR Apache-2.0" src="https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-52613c?style=flat-square&logo=opensourceinitiative&logoColor=white"></a>
  <img alt="Languages: Portuguese, English, Japanese, Simplified and Traditional Chinese" src="https://img.shields.io/badge/languages-pt--BR%20%C2%B7%20en%20%C2%B7%20ja%20%C2%B7%20zh--Hans%20%C2%B7%20zh--Hant-52613c?style=flat-square">
  <img alt="Local-first voice" src="https://img.shields.io/badge/voice-local--first-52613c?style=flat-square">
</p>

<br>

<p align="center">
  <img src="docs/images/zh-Hans/lesson.png" alt="课堂画面：老师的肖像和字幕、写有要点的板书、学生的麦克风" width="100%">
</p>

<p align="center">
  <a href="#从考试大纲到学习计划">大纲 → 计划</a> ·
  <a href="#课堂">课堂</a> ·
  <a href="#板书">板书</a> ·
  <a href="#阅读并标记讲义">讲义</a> ·
  <a href="#练习复习讲义">练习</a> ·
  <a href="#主观题与作文">主观题与作文</a> ·
  <a href="#首次设置">首次设置</a> ·
  <a href="#隐私">隐私</a> ·
  <a href="#开始使用">开始使用</a>
</p>

<br>

## 从考试大纲到学习计划

考试大纲在你的电脑上读取，只有考试大纲会发送给 AI。

- **为哪种考试准备。** 创建计划时选择目的（高考等全国性考试、大学自主招生考试、公务员考试、职业资格考试、其他），计划、课程、讲义和题目都会随之调整。讲义的每个主题末尾都附有参考文献。
- **选择职位。** 有些考试招考多个职位。Caderna 会找出这些职位，问你报考哪一个，计划只包含公共科目和*你的*职位的专业科目。
- **按你的时间安排。** 根据距离考试的周数和每周学习时长，按周、科目和知识点制定计划。可以同时管理多个考试。
- **扫描版 PDF。** 没有文字的页面可以由你设置的图片模型转写。

<p align="center">
  <img src="docs/images/zh-Hans/edital-roles.png" alt="从包含多个职位的考试大纲中选择职位" width="80%">
</p>

## 课堂

老师按照课程安排一步步讲解知识点：每一步讲到讲义的要点，确认你理解后再继续，并覆盖测验会考的所有内容。最后有总结和测验提示。每节课有三种类型：「直击重点」（考什么、规则和陷阱）、「均衡」和「深入」（原因、例外、过去的考题，最后写一段回答）。在课程按钮旁的 ▾ 中选择，应用会根据你的数据给出建议（新主题或薄弱主题建议深入，已掌握或临近考试建议直击重点）；上课中可用「讲得更深」「讲得更短」或直接说出来，不用重来就能改变剩下的内容，之后的测验也会随之调整。

**中文课堂目前通过文字进行。** 语音（本地语音识别和朗读）目前支持葡萄牙语和英语，中文语音将在之后支持。也可以在设置中使用云端语音服务。

内存 8 GB 或以上的电脑上，葡萄牙语语音识别默认使用 **Nemotron 3.5**（NVIDIA）；低于 8 GB 时仍默认使用 Parakeet。可以在设置 →「语音」中更改。Nemotron 按指定的语言识别，而不是自己猜测语言；在首轮测试中，错误约为 Parakeet 的一半。NVIDIA 显卡用 CUDA，AMD 或 Intel 显卡用 Vulkan，没有独立显卡时用 CPU。

**系统要求：** 内存至少 8 GB。推荐：16 GB 内存和 4 GB 独立显卡。有 2 GB 或以上的独立显卡时，Nemotron 在显卡上运行；内存低于 8 GB 时由 Parakeet 识别语音。语音和语音识别模型约需 2 GB 磁盘空间，首次需要时下载。

AI 可以使用任何兼容 OpenAI 的模型（Z.ai、DeepSeek、Qwen、Kimi、Anthropic、OpenAI、Gemini、Ollama 等），给老师的指令（提示词）会跟随应用语言使用中文。

语音课堂中，暂停（⏸）可以让老师在句子中间停下而不丢失其余内容，仅在暂停时亮起的播放（▶）会从停下的地方继续。

## 板书

除了要点，老师还会写**公式**、**流程图**、**对比表**、**时间线**、**思维导图**、**考试提示**和**例子**，并展示 Wikipedia 的**图片**（只有搜索词会离开你的电脑）。

<p align="center">
  <img src="docs/images/zh-Hans/whiteboard.png" alt="板书项目：公式、流程图、表格、时间线、思维导图和考试提示" width="80%">
</p>

四位老师：**何静**、**李悦**、**任浩**、**欧阳文**。会呼吸、眨眼、点头的水墨肖像。

<p align="center">
  <img src="docs/images/teachers.png" alt="四位老师的状态：休息、倾听、思考、讲话" width="70%">
</p>

## 阅读并标记讲义

生成的讲义在应用内打开，页面与 PDF 完全相同。拖动文字即可标记，点击标记可写笔记，侧边列表可跳到每处标记。应用会记住读到哪里，也可以保存带标记的 PDF。「一页摘要」只显示规则、一个例子、陷阱和总结，适合直击重点的课；公共库的讲义有错时，可用「报告问题」告诉学校的面板。

<p align="center">
  <img src="docs/images/zh-Hans/reader.png" alt="阅读讲义：标记的段落、笔记和阅读进度" width="100%">
</p>

## 练习、复习、讲义

- **测验**：考试风格的题目和解析；上传历年真题后会有真题。可选选择题或 Cebraspe 式判断题（按其规则计分：每答错一题抵消一题答对）。
- **错题本**：答错的题会一直保留到答对为止，并出现在下一次测验的开头。
- **间隔复习（SM-2）**：知识点会在你快要忘记之前回来。
- **真题与资料**：历年真题（附答案）和资料会按大纲范围筛选，并说明搁置的原因。
- **讲义**：按知识点、科目或整个计划生成，含图片、练习和答案的 PDF。
- **进度**：各科目的进展和实际学习时间。

## 模拟考试

按大纲格式的一整场考试，限时作答。**从大纲读取**会找出每科题量、考试时长、选择题还是判断题、
答错是否倒扣、有没有作文；应用会把这些数字与大纲原文核对，每一项你都可以调整。**生成模拟考试**
会按出题机构的风格为每个科目出新题，分布在计划的各个主题上（你添加的历年真题会作为风格参考），
大纲有主观题考试时还会附上作文题。

可以**在屏幕上**作答（时钟在右上角），也可以**打印**：PDF 包含双栏试题册、带行号的作文纸，以及
四角有定位标记的答题卡。在纸上作答后，拍下填好的答题卡，应用就会读取涂卡结果（不用 AI，答题卡上印有这场模拟考试的编号），
也可以手动填入；核对后再交卷。离开画面或关闭应用时
计时不会停，同一时间只能进行一场考试。评分就是根据保存的答案和大纲分值做的简单计算，按科目显示
答对、答错、未答、用时以及是否超时。答错的题进入错题本，作文送到“主观题与作文”拍照评分，
答案与解析在下方展开。还新增了 10 个挑战。

<table>
  <tr>
    <td><img src="docs/images/zh-Hans/mock.png" alt="模拟考试：从大纲读取的形式、生成按钮和以往成绩"></td>
    <td><img src="docs/images/zh-Hans/mock-sitting.png" alt="考试进行中：右上角的时钟、屏幕上的题目和答题卡"></td>
    <td><img src="docs/images/zh-Hans/mock-result.png" alt="成绩：各科得分，答对、答错、未答，以及用时"></td>
  </tr>
</table>

## 挑战与成就

**成就**页面共有 36 个系列、**164 个挑战**，每个等级都能获得一项原创成就（翡翠色、新月，与应用
标志相同的版画风格）。每个计划中：课堂、测验、答对与满分、反败为胜的错题、已学主题与考试大纲的
覆盖、达标的周、已掌握的主题与科目、复习、历年真题、讲义与标注，以及考试大纲包含时的主观题。
所有计划合计：学习时长与天数、创建的计划，以及成就收藏本身。第一步、反败为胜、计划启动和一周达标
保留各自的名字。

每个系列占一行：下一级、进度（2/3）、"第 3 级，共 11 级"，以及前往课堂、测验或复习的按钮。
"今天"页面低调地显示下一个挑战。展示柜包含所有成就，可按已获得或未解锁筛选，鼠标悬停可查看
详情；等级以边框颜色和一到三个圆点表示。成就只由代码中的规则根据已保存的学习记录发放，绝不由
AI 决定；每个计划的进度各自独立。此功能推出前的学习同样计入；如果历史记录无法确定日期，卡片会
注明。提示只在课堂或测验结束后出现一次。提示附带一声可关闭的轻柔音效。少数成就在获得前是隐藏的。

「个人资料」标签页显示由学习时间和成果（而不是点击）得出的等级、最多 6 枚固定展示的奖章、学习日历和各科目的记录。可以自己设定每周目标（小时、主题数和某日期前的测验正确率），应用会根据考试日期和你的节奏给出建议；「今天」页面显示本周进度，没达到目标的一周只会收到一句温和的提示。连续记录允许每周休息一天，以及标记为休息的日子（旅行、生病）。没有排行榜，也不和其他学生比较。

<table>
  <tr>
    <td><img src="docs/images/zh-Hans/challenges.png" alt="成就：每个系列一行，显示等级、进度和前往下一节课堂或测验的按钮"></td>
    <td><img src="docs/images/zh-Hans/showcase.png" alt="成就展示柜：已获得的为彩色并附日期，未解锁的为灰色并附进度"></td>
  </tr>
</table>

**音效与庆祝。** 柔和、低沉的界面音效，每类按钮各有不同；答对时有一声短促的提示音，完成测验或课程、达成挑战时有品牌配色的小小号角声和彩纸。可以在设置 →「音效与动画」中全部关闭，或按组关闭（鼠标悬停、按钮、侧边栏等），动画也可以在那里关闭。麦克风正在听你说话时不会发声。

## 主观题与作文

考试大纲中有作文或主观题考试时，会出现**主观题与作文**区域。

- **根据计划出题**：议论文、专业主观题或案例分析。动笔前会显示评分标准和分值（来自大纲、你自己设定，或 Caderna 的通用标准）。
- **手写作答并上传照片**：JPEG 或 PNG。太暗、模糊或拍不全的照片会要求重拍。
- **核对读取结果**：照片和转写并排显示。你的书写错误会保留，不确定的字词不会扣分。
- **形成性评分**：按标准估计的分数、经过核对的原文引用、优点、问题和建议、三个优先事项。

默认情况下，PaddleOCR-VL 1.5（0.9B）通过随应用提供的 [🦙 llama.cpp](https://github.com/ggml-org/llama.cpp) `llama-server` v0.8.0 在本地读取照片；首次需从 Hugging Face 下载约 1.82 GB 的模型。在设置 → AI 中明确选择外部图片 API 后，照片才会发送给该服务商。Copilot 只接受文本，因此始终使用本地 OCR。可通过**测试图片读取**检查所选方式。最低硬件要求和手写识别准确率尚未测试；评分前请务必核对转写。与语音识别一样，按独立显卡选择版本：NVIDIA 显卡使用 CUDA（llama.cpp 官方 CUDA 版本，约 590 MB，随模型下载，或之后在同一界面下载），AMD 和 Intel Arc 显卡使用 🔺 [Vulkan](https://www.vulkan.org/)（Windows/Linux 已包含），没有独立显卡时使用 CPU。GPU 版本无法启动时依次回退，最后使用 CPU。macOS 使用 CPU。按字数要求的中文作文，字数要求会写在题目说明中。
Windows 安装包包含所需的 C++ 运行库和 Vulkan 加载器；使用 Vulkan 仍需安装兼容的显卡驱动。

<table>
  <tr>
    <td><img src="docs/images/zh-Hans/writing-check.png" alt="核对转写：照片旁边是可编辑的文字，并列出不确定的词"></td>
    <td><img src="docs/images/zh-Hans/writing.png" alt="已评分的作文：大纲中的评分标准、每项的估计分数和引文、问题与建议"></td>
  </tr>
</table>

<table>
  <tr>
    <td><img src="docs/images/zh-Hans/today.png" alt="今天：连续天数、待复习和下一步"></td>
    <td><img src="docs/images/zh-Hans/board.png" alt="历年真题：与计划对应的题目，超纲的题目单独列出"></td>
  </tr>
</table>

## 首次设置

首先有五个简短步骤：语言、名字、老师、AI 服务及 API 密钥或账户登录、国家或地区及同意条款。可以从 22 个 AI 服务商中选择（**Z.ai** 性价比高，**Claude** 准确度高），并附有创建密钥的链接。之后有一段简短的界面导览。

GitHub Copilot 可通过官方 Copilot CLI 使用 GitHub 账户登录，无需 API 密钥。CLI 通常将登录凭据保存在操作系统密钥链中；如果密钥链不可用，可能会改用明文配置文件（`~/.copilot/config.json`）。Caderna 不会将凭据保存在应用数据库中。此集成仅支持文本，不支持图像。

**使用你已有的账号登录。** AI 步骤首先显示“使用账号登录”，适合已订阅聊天套餐但从未创建过 API 密钥的人：**ChatGPT**（OpenAI 官方的“Sign in with ChatGPT”，课堂计入你的 ChatGPT 套餐上限）、**Claude**（通过 Anthropic 官方程序 Claude Code，使用你的 Claude Pro 或 Max 账号；Caderna 可以帮你安装）以及 **GitHub Copilot**。每项都在其所属公司的页面上登录，Caderna 不会看到你的密码。在中国大陆不提供这些账号服务。Caderna 与 OpenAI、Anthropic 和 GitHub 无关联。

<p align="center">
  <img src="docs/images/zh-Hans/setup-ai-account.png" alt="AI 步骤的“使用账号登录”标签页：ChatGPT、Claude 和 GitHub Copilot，各有登录按钮" width="60%">
</p>

**免费或付费。** 除了“使用账号登录”，AI 步骤还有两个标签页。“付费”显示推荐的服务（性价比的 Z.ai、准确度的 Claude）；“免费”列出有免费套餐的服务（Gemini、Mistral、OpenRouter、Groq、NVIDIA、GitHub Models，以及在你电脑上运行的 Ollama 或 LM Studio；在中国大陆为智谱、硅基流动等），每项显示套餐包含的模型、如何使用你发送的内容（有些免费套餐会用于训练）以及限额与规则的链接。

**你所在地区的备考方式。** 课堂、测验、讲义和主观题会按照你所在地区的备考方式进行：中国大陆是行测和申论；新加坡是 PSLE、O/A-Level 的题型；台湾和香港是各自的公务员考试形式；日本是五选一和按字数写的小论文；巴西、美国和英国也各有其题型。考试大纲和历年真题始终优先。

<p align="center">
  <img src="docs/images/zh-Hans/setup-ai-free.png" alt="AI 步骤的“免费”标签页：有免费套餐的服务、包含的模型和数据使用方式" width="60%">
</p>

<table>
  <tr>
    <td><img src="docs/images/zh-Hans/setup-ai.png" alt="首次设置的 AI 步骤"></td>
    <td><img src="docs/images/zh-Hans/setup-terms.png" alt="首次设置的条款步骤"></td>
  </tr>
</table>

<p align="center">
  <img src="docs/images/zh-Hans/tour.png" alt="引导：侧边栏标出“课堂”，旁边有说明该页面的卡片" width="80%">
</p>

**迁移到另一台电脑。** 在设置 →「迁移到另一台电脑」中，把学习计划、学习记录、讲义、主观题作答和偏好设置保存为一个 `.kgbackup` 文件。在新电脑上，可以在首次设置的第一页（「导入备份」）或设置中打开它。AI 服务、密钥、模型和已连接的账号不会写入文件，所以只需再设置 AI。导入会替换那台电脑上的学习内容，替换前会把原有内容的副本保存在应用数据的 `backups` 文件夹中。许可证、面板登录信息和试用期也保留在各自的电脑上；使用面板时，AI 由面板提供，无需设置。备份只能在相同的品牌、渠道和环境中打开；如果学校禁止导出讲义，也无法导出备份。

**上课时。** 耳机按钮可以在不中断课程的情况下切换麦克风和声音（例如换成耳麦），设置 →「麦克风和声音」会保存选择。板书保留整节课写过的内容，可以用箭头往回翻，代码显示在带行号和语法颜色的深色面板中。英文术语由老师自己的声音读出，并按原样显示。聊天支持彩色表情符号，还可以像 Teams 一样回应老师的发言（👍 ❤️ 😂 😮 😕 🙏）：老师会读懂回应和你的情绪，😕 会换一种讲法。

**我的学习偏好。** 老师会记下你喜欢的学习方式（实际例子、较慢的节奏、觉得难的地方），并在每节课开始时阅读。记录是一个文本文件，可以在设置 →「我的学习偏好」或任何编辑器中修改，你写的内容优先。记录保存在你的电脑上，随课程发送给 AI，并包含在备份中。默认开启，可在同一处关闭。

## 隐私

- 语音识别和朗读在你的电脑上运行，录音不会离开电脑。
- 数据（SQLite 数据库、模型、日志）保存在 `%LOCALAPPDATA%\KnowGiver`。
- 默认情况下，手写照片在本地识别，不会离开这台电脑。只有在设置 → AI 中明确选择外部图片 API 时，照片才会发送给相应服务商；Copilot 始终使用本地 OCR。发送前应用会显示目标。照片保存在本地数据文件夹中，删除作答时一并删除。扫描版 PDF 页面仅在你请求 OCR 时发送给已配置的图片模型。首次安装本地 OCR 会从 Hugging Face 下载约 1.82 GB。
- 打开时，应用会向 GitHub 查询最新版本；只发送这个请求，可在 设置 → 关于与更新 中关闭。
- 没有账户、遥测或广告。

Know Giver 在新加坡、巴西、美国、欧盟、英国、日本、台湾和香港向公众提供；新加坡的条款见[使用条款](docs/legal/terms-of-use.zh-Hans.md)和[隐私政策](docs/legal/privacy-policy.zh-Hans.md)（以英文版为准），也会在应用中显示。在其他国家和地区（包括中国大陆），仅限经书面授权的合作伙伴按[合作伙伴访问条款](docs/legal/partner-access.zh-Hans.md)使用；选择中国大陆时，只列出在中国大陆提供服务的 AI 服务商（如智谱、阿里云百炼、DeepSeek、Kimi）。

## 品牌版（白标）

本仓库是 Know Giver 的**白标版本基础**：同一个应用，可以用另一家公司的名称、颜色和图片构建，也可以做成**限时试用版**。这里不发布公开版本，每个构建都为一个客户制作。

1. 将 `branding/example` 复制为 `branding/<客户>`，编辑 `brand.toml`（产品名称、公司名称和网站、颜色、图标和标志、更新来源、试用期限）。
2. 品牌在编译时从 `KG_BRAND_DIR` 读取（默认为 Know Giver 本身的 `branding/default`）：

```powershell
powershell -ExecutionPolicy Bypass -File scripts\package.ps1 -Brand branding\<客户>
```

会生成 `dist\<data_dir>-<版本>-windows-x64.zip`，安装了 [Inno Setup 6](https://jrsoftware.org/isinfo.php) 时还会生成安装程序。程序文件名取自 `[app] executable`（例如 `Caderna.exe`，默认 `know-giver.exe`）。

**试用版**：设置 `[demo] enabled = true` 后，应用从首次启动起可用 `days` 天，或用到 `expires` 当天（以先到者为准）。侧边栏显示剩余天数；到期后只会打开"试用期已结束"页面，并提供联系客户的按钮。学习计划和进度仍保存在电脑上。

**按品牌的许可证与法律文本：** 品牌可以包含 Ed25519 公钥；客户的学生随后可在设置或“演示已结束”页面激活许可证密钥（离线验证，绑定品牌、客户、席位和日期，不会动到学习数据）。品牌也可以自带使用条款和隐私政策、支持链接、老师肖像和贴纸。在品牌的法律和商业审查标记设置之前，销售用打包不会运行。详见 [branding/README.md](branding/README.md)，未完成的部分见 [ROADMAP](ROADMAP.md)。出售前请检查致谢中的许可证。

**Caderna**：`branding/caderna` 是第一个客户品牌：纸张、石墨和橄榄色，独立的图标、封面和标志，以及 Ed25519 公钥。它只在巴西以巴西葡萄牙语提供（`[locale]`），并与管理面板配合使用：试用和许可证都由面板签发。其法律文本仍是草稿（`[legal] reviewed = false`），审查完成前无法打包销售。运行：`$env:KG_BRAND_DIR = "branding/caderna"; cargo run`（开发构建连接 `[server] dev_url` 的面板 `http://localhost:8080`；发布构建需要在 `[server] url` 或 `KG_SERVER_URL` 中设置在线面板）；每个品牌有自己的数据文件夹，不会与已安装的 Know Giver 混在一起。Caderna 按分支构建三个通道：`main`（生产，`https://caderna.ia.br`）、`hom`（预发布，`https://hom.caderna.ia.br`）和 `dev`（开发，`http://localhost:8080`）。每个通道作为独立程序安装（*Caderna*、*Caderna HOM*、*Caderna DEV*），数据互不相同；预发布和开发版本在窗口顶部显示 *HOMOLOGAÇÃO* 或 *DESENVOLVIMENTO*。在分支上手动运行 `.github/workflows/channels.yml` 会替换该通道的下载（发布 `latest-prod`、`latest-hom`、`latest-dev`）。

**签发许可证**：每个品牌只生成一次密钥，私钥绝不进入仓库：

```sh
cargo run -p kg-engine --example license_issue -- keygen private.pk8 public.txt
cargo run -p kg-engine --example license_issue -- sign private.pk8 claims.json license.txt
```

**CADERNA-DASHBOARD**：一个独立的 Laravel 和 Filament 项目是 Caderna 的管理面板：在那里审核客户，设置每个客户的颜色、图片和文本，并以应用离线验证的同一格式签发试用令牌和许可证。学校还有一个客户专区，可以登记学生，并通过 Pix 或信用卡支付面板开出的账单（经 Asaas，最多免息分 3 期）。它还提供兼容 OpenAI 的 AI 网关，服务商密钥只保存在服务器上；可通过 Docker 或本地 PHP 环境运行（[czarist/caderna-dashboard](https://github.com/czarist/caderna-dashboard)）。设置 `[server] url` 后，学生和教师使用学校登记的电子邮箱和通过邮件链接创建的密码登录（连续输错两次后，面板会要求输入它自己绘制的图片中的验证码；输入许可证密钥仅用于开发者模式和开发构建）。随后应用会在面板上激活许可证（每台电脑一个席位，7 天有效的设备令牌保存在操作系统的凭据存储中并自动续期），每小时核对一次，无法连接面板时仍可使用 14 天。它还会下载客户的名称、颜色、链接、图片和文本（下次启动时生效），并通过面板发送 AI 请求，因此学生不需要 AI 密钥。面板收到的是登录邮箱和密码（密码只保存哈希）、许可证密钥、电脑标识的哈希、应用版本、操作系统和 AI 请求，从不发送电脑名称；Caderna 的隐私政策也写明了这一点。详见 [branding/README.md](branding/README.md)。

**云端班级**：学校在客户专区把每个人登记为老师或学生，并建立班级。老师在 Caderna 中创建计划，在“班级”页面把计划连同已做好的讲义和题目发布到班级，并能按学生查看已掌握的主题、正确率、课程、学习时长和最近活动。学生只能使用班级收到的内容（课程、测验、讲义和阅读材料），不能创建科目。学生的进度保存在面板上，换电脑也能恢复；两台电脑都离线学习过时，应用会合并两边的进度且不重复。向 AI 请求计划、讲义或题目之前，应用会先在**共享库**中查找任何学校提出过的相同请求，并共享 AI 生成的内容，以减少 AI 用量；共享库只收 AI 生成的材料，绝不包含学生数据或学校上传的试题。

## 开始使用

```bash
cargo run --release
```

首次启动时会打开首次设置。需要 Rust 1.95 或更新版本。Windows 安装包：

关闭窗口后，应用会继续留在系统托盘中：双击图标可重新打开窗口，单击则显示菜单（打开或退出）。应用运行时再次打开 Caderna，会回到同一个窗口；始终只有一个实例和一个托盘图标。安装时可以选择是否随系统启动，以及是否接收学习提醒（默认每 3 小时一次，可在设置中改为 30 分钟到 8 小时；两项默认均关闭）。提醒是屏幕角落的一个 Caderna 小窗口，列出进度最慢的科目，并提供开始学习的按钮。当你离开应用时（在托盘中、最小化或位于其他窗口之后）才会提醒，课堂、测验或复习进行中不会提醒，并且仅在当前计划还有未完成科目时显示。

```powershell
powershell -ExecutionPolicy Bypass -File scripts\package.ps1
```

开发相关内容请参阅 [English README](README.md#development)（技术文档为英文）。

## 许可证

可选择依 [MIT](LICENSE-MIT) 或 [Apache License 2.0](LICENSE-APACHE) 使用（`MIT OR Apache-2.0`）。第三方字体、肖像、语音和标志各有其许可（见 [English README 的 Credits](README.md#credits)）。报告安全漏洞请参阅 [SECURITY.md](SECURITY.md)。
