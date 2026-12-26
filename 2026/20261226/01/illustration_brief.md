# 配图任务（illustration brief）

- 文章：/home/runner/work/wang-poster/wang-poster/.temp/daily-insight-runs/20261226-issue-353-034030794864/article.md（已定稿）
- 文体：narrative
- 数量：正文最终配图 2-6 张（建议 3-4 张）；导语（第一个 `##` 之前）不许放图
- 默认配图风格（占位符不写 code 时用）：Q0 — 治愈水彩
- 可选配图风格池（本文章体 narrative，共 33 个）：
  M0 概念场景 / M1 暗系概念 / M2 超现实油画 / M3 明快概念 / M4 波普插画 / S0 自然探索 / S1 街头切片 / S2 都市职场 / S3 水墨山河 / S4 复古旅行海报 / T0 科技机械 / T1 服务器机房 / T2 电路微距 / T3 工厂车间 / T4 火箭发射 / Q0 治愈水彩 / Q1 简约北欧 / Q2 水墨国风 / Q3 暖色水彩人文 / Q4 极简线稿 / P2 美漫记者 / P3 古典肖像 / P4 复古精密仪器 / G1 赛博朋克城市 / G2 蒸汽朋克工坊 / G3 超现实物体 / D0 数据可视化 / D1 复古文物 / D2 微观世界 / D3 城市切片 / D4 光影氛围 / D5 手绘草稿 / D6 时间流

## 可以用的 4 种占位符（HTML 注释，单独一行写在正文里）

1) AI 插画
   `<!--IMG: English scene description-->`
   `<!--IMG[S3]: English scene description-->`   ← 方括号里指定这张的风格 code（必须来自上面池子）
2) 数据图表（程序用 matplotlib 画）
   `<!--CHART: {"type":"bar","title":"…","labels":["A","B"],"values":[1.2,0.8],"unit":"秒","source":"来源名称/日期","caption":"图注"}-->`
   type 支持 bar / line / pie；labels 与 values 等长（≥2）；source 必填（数据来源）；
   数值必须来自正文或线索素材，**不许编**；caption 可选
   多组对比可用 `"series":[{"name":"A","values":[…]},{"name":"B","values":[…]}]` 代替 `values`（bar/line）；
   跨度大（算力、金额、token 数）加 `"log": true`（y 轴对数，数值须 >0）
3) 流程图 / 关系图（程序用 graphviz 画）
   `<!--FLOW: {"direction":"LR","nodes":[{"id":"a","label":"长按说话"},{"id":"b","label":"识别暂存"}],"edges":[["a","b","边说边认"]],"title":"…","caption":"图注"}-->`
   edges 每项是 [from, to] 或 [from, to, 边标注]；direction 可 LR / TB；title、caption 可选
4) 真实照片 / 历史照片 / 地图（程序读取）
   `<!--PHOTO: {"url":"https://…","caption":"…","credit":"Wikimedia Commons / CC BY-SA 4.0","license":"CC-BY-SA-4.0"}-->`
   四个字段全必填；优先 Wikimedia Commons / 公有领域 / 官方发布；
   线索评论里给的本地素材（投递时存的截图 / 照片）用 `path` 代替 `url`：
   `<!--PHOTO: {"path":"topic_assets/351/photo.jpg","caption":"…","credit":"…","license":"…"}-->`
   （caption/credit/license 照旧必填；path 必须是 topic_assets/ 下的仓库相对路径）
   没有可靠授权就别用（改用 IMG 或 FLOW）

## 规则

- **不要改正文文字、不要改 frontmatter**（title / digest / cover_prompt / sources 都别动）——程序会逐字比对
- **用 edit 做最小插入**（在合适位置插占位符、删 HINT 行），**不要用 write 重写整篇 article.md**（重写容易改字）
- 把正文里所有 `<!--HINT: ...-->` 处理掉（采纳 / 改写 / 删除 / 挪位置都行，但不能残留）
- 占位符合计 2-6 个，每张单独一行，放在小节内（导语禁图），不要放进代码块 / 表格
- IMG 的 scene 用英文写具体画面（谁 / 在哪 / 做什么 / 构图），不写画风词；整篇 IMG 风格 1-2 种即可
- 选手段时优先解释性的：讲机制/步骤 → FLOW；有数字对比 → CHART；有真实影像 → PHOTO；概念/氛围 → IMG
- 技术文章：架构/机制/流程用 FLOW（节点 ≤12 个，边标注短），不要用 IMG 画架构图或代码；正文里的代码块/表格不要动
- 线索评论里贴的 GitHub 附件图（`https://github.com/user-attachments/assets/...`）可以直接当 PHOTO 的 `url`；配图 agent 环境里没有 GitHub 凭据，`fill_images` 填这类图会报 token 错误——**保留这个 PHOTO 占位符，别改成别的图**，driver STEP 4 会用 token 补填
- 写完运行填充命令（可反复跑，已生成的会跳过）：
  python3 skills/wang-illustration/scripts/fill_images.py --article /home/runner/work/wang-poster/wang-poster/.temp/daily-insight-runs/20261226-issue-353-034030794864/article.md --date 20261226 --slot 01 --style-code Q0 --writing-style narrative
- 完成后自查：article.md 里没有 `<!--...-->` 占位符残留（GitHub 附件 PHOTO 留给 STEP 4 的除外），同目录有对应 image_20261226_01_NN.jpg
