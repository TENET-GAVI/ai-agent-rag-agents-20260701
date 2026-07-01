AI智能体技术及其应用2 - 可使用智能体提交说明

这次交付的是两个可以直接打开和操作的本地 RAG 智能体，不是单纯展示网页。

GitHub 仓库：
https://github.com/TENET-GAVI/ai-agent-rag-agents-20260701

在线主页：
https://tenet-gavi.github.io/ai-agent-rag-agents-20260701/

1. 图文 RAG 知识库智能体
   文件：rag-knowledge-agent.html
   本地链接：file:///C:/Users/ASUS/Desktop/多agent实践项目/deliverables/rag-knowledge-and-data-viz-agents/rag-knowledge-agent.html
   在线链接：https://tenet-gavi.github.io/ai-agent-rag-agents-20260701/rag-knowledge-agent.html
   可用功能：
   - 上传 TXT、MD、CSV、JSON、HTML 等文本资料
   - 上传图片资料，并填写图片 OCR/视觉说明
   - 点击“构建知识库”建立检索片段
   - 输入问题后执行 RAG 检索，显示命中片段、来源引用和回答

2. 数据 RAG 可视化智能体
   文件：data-viz-agent.html
   本地链接：file:///C:/Users/ASUS/Desktop/多agent实践项目/deliverables/rag-knowledge-and-data-viz-agents/data-viz-agent.html
   在线链接：https://tenet-gavi.github.io/ai-agent-rag-agents-20260701/data-viz-agent.html
   可用功能：
   - 上传 CSV，或点击“加载示例 CSV”
   - 自动统计行数、字段数、数字列和缺失值
   - 生成数据表预览和可视化柱状图
   - 把数据摘要写入 RAG 检索库
   - 输入问题后先检索数据摘要，再输出带引用的分析建议

提交建议：
1. 分别打开两个 HTML 文件。
2. 在每个页面中点击示例按钮，或上传自己的资料/CSV。
3. 完成一次提问，确保页面显示“命中片段”和“智能体回答”。
4. 如果学习平台接受本地链接，复制上面的 file:/// 链接提交。
5. 如果平台不接受本地链接，就分别截图上传两个页面的运行结果。

注意：
- 两个智能体都是离线前端应用，不需要 API Key，不需要启动服务器。
- 图文 RAG 页的图片 OCR/视觉理解采用“手动填写图片说明”的本地离线方式；如果要真正自动 OCR，需要接入额外 OCR 服务或平台能力。
