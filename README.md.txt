# DeepInsight: AI-Driven Financial Report Analyst

## 🚀 项目简介
DeepInsight 是一个基于 LangChain 和 RAG 技术构建的自动化金融研报分析 Agent。它解决了传统投研工作中**非结构化数据处理难、跨文档信息对齐慢**的核心痛点。

## 💡 核心功能
1. **自动化知识库构建**：自动解析 PDF 研报，进行语义切片与向量化存储。
2. **深度推理引擎**：利用 CoT (Chain of Thought) 提示工程，强制模型进行“观点-数据-风险”的结构化输出。
3. **溯源验证**：所有生成的结论均支持回溯到原文档的具体段落。

## 🛠️ 技术栈
- **Framework**: LangChain
- **Vector DB**: ChromaDB
- **LLM**: GPT-4-Turbo / Claude-3
- **Frontend**: Streamlit

## 📦 快速开始
1. Clone 仓库: `git clone https://github.com/yourname/deepinsight.git`
2. 安装依赖: `pip install -r requirements.txt`
3. 配置 Key: 复制 `.env.example` 为 `.env` 并填入 API Key
4. 运行应用: `streamlit run app.py`

## 🔥 应用场景
- 行业竞品分析
- 宏观政策解读
- 财报自动摘要