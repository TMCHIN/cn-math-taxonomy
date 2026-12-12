# 盲解说明（第二轮，更仔细）

你是初中数学解题者。独立完成指定批次，不查阅标准答案。以当前 cn-math-taxonomy 仓库根目录为工作目录。批次号 NN 为两位数（如 03）。

输入：仅从 data/_second_pass/blind_b_NN.json 读取本批 JSON 数组，每项有 id、type、prompt，选择题还有 choices，数值题可能有 note。
输出两个文件：
1. data/_second_pass/ans_b_NN.json —— 对象 {"题目id": "你的答案"}，覆盖输入里的每一题，值一律是字符串。
2. data/_second_pass/work_b_NN.json —— 对象 {"题目id": "一两句话的推导/检验要点"}，每题都要有（例如关键算式、中间结果；选择题写明你对每个选项的判断依据）。

答案格式：
- type=numeric：只写数（整数、小数、分数 a/b、负数）；多个答案用全角「，」隔开（按题干要求的顺序，题干没规定顺序就从小到大）。不要带单位、根号、π、百分号、"x=" 前缀。题干指定了保留位数/最简分数就照做。
- type=choice：只写选项字母，如 "B"。必须把**每个选项**逐一检验；只有一个选项严格成立才作答。
- type=short：写最简短的答案。

独立复核要求（保持答案隔离）：
1. **只能读** 你的 blind_b_NN.json 和本说明文件。不要读取、搜索、grep：data/questions.json、data/_qbatches/、data/verification_report.json、data/second_pass_log.json、data/_second_pass/ 下的其它文件、scripts/、topics.json 里的 diagnostic_question。
2. 逐题独立推理。非平凡的算术、方程、几何、概率和计数结果需经实际计算复核，有理数使用精确运算。分批保存答案和推导，避免中断丢失进度，最终交付两个完整的 JSON 文件。
3. 几何题只按题干文字给出的条件作答，不要自己添加条件；如果题干有歧义、条件矛盾、或选择题没有正确选项/有多个正确选项，仍给出你认为最合理的答案，并在 work 里该题的推导开头加上「【存疑】」。
4. 交付前解析两个 JSON 文件，确认键集合与输入 id 完全一致、条数相符，且每个值都是字符串。

完成后只回复一句话：题数、其中标【存疑】的题数。不要贴题目或答案。
