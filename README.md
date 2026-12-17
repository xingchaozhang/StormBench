# StormBench · Android 中英文资源参数错配评测集

风暴使者 · 数智竞技开发者挑战赛 · 场景驱动的高质量数据集构建 · v1.0.0

**[下载完整项目 ZIP](https://github.com/xingchaozhang/StormBench/raw/refs/heads/main/StormBench-v1.0.0.zip)**　|　[阅读六页设计说明](StormBench-design.pdf)　|　[下载离线演示页](https://github.com/xingchaozhang/StormBench/raw/refs/heads/main/StormBench-demo.html)　|　[核对 SHA-256](SHA256SUMS.txt)

### 在发布前发现“能运行，值却填反了”的译文

原价为 199 元，现价为 158 元。下列两条 Android 文案都能正常格式化。前者合法地改变了语序，后者会把原价当成现价。

|中文资源|显示|判定|
|---|---|---|
|现价%2$d元，原价%1$d元|现价158元，原价199元|合法调序|
|现价%1$d元，原价%2$d元|现价199元，原价158元|角色互换|

### 如何复核

下载并解压完整项目，在 StormBench 目录下打开 index.html，搜索 corder04，查看源文、实参、实际显示和检测结果。演示页可离线使用。GitHub 的 HTML 文件预览显示源代码，请下载后在浏览器中打开。

~~~sh
cd StormBench
python3 -B reproduce.py --demo
python3 -B reproduce.py --out build/replay --compare
~~~

需要 Python 3.9+ 和 JDK 17，无需模型密钥。上面的复跑会实际执行 Java 并重放已校验的 Android Lint 证据。重新运行 Lint 的 SDK 和 Gradle 配置详见 ZIP 内 README.md。

### 数据与实验

- 150 组业务原型生成 1,200 条合成源译对，涵盖出行、订单、消息、进度及日程。合格与缺陷各 600 条。
- 原始参数及逐参数变更共核验 4,200 次。600 条缺陷中 335 条能正常运行，但显示与业务含义不符。
- 每组 100 条的等量对照重复 20 轮。结构范围内，混合组稳定暴露一类顺序检查误报，Android Lint 没有新增误判。
- 加入角色词典后，主测能识别 15 条角色互换中的 8 条。在独立扩展原型中只识别 0 / 30 条。结果不能推断线上故障率或跨应用通用性。
- 280 条隐藏参考答案的模型复判与人工独立抽查分开记录。本版尚无真人复核结果。

### 交付内容与使用范围

ZIP 包含数据集、数据说明、构建程序、质量检查、对照实验、贡献清单、运行说明及设计文档。另有 50 对 AOSP 真实资源供观察，未标注正确性，不计入主测。自建内容用于比赛评审与必要复核，其他用途按权利人授权处理。含故意构造的错误，切勿作为产品语言包直接上线。

Android Open Source Project 资源来自 android-14.0.0_r1，已对齐、筛选并移除简单标记。Copyright 2006, The Android Open Source Project。许可与修改说明见 [Apache-2.0](LICENSE-2.0.txt)、[NOTICE](NOTICE) 及包内 external/。
