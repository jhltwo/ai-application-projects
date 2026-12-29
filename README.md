# AI 应用开发 · 本地实验项目

先在各项目目录下使用 Python 3.12 安装依赖，再双击对应的 start.cmd。首次启动知识库需加载中文词典。关闭控制台可停止服务。

    python -m venv .venv
    .\.venv\Scripts\python -m pip install -r requirements.txt
    .\.venv\Scripts\python app.py

## rag · http://127.0.0.1:5081

试问「差旅报销的期限是多少天？」或「火星气温」。可以选择关键词、向量、混合检索。上传带文字层的 PDF 或 UTF-8 TXT/MD，# 标题标记章节。每页按行切分，长行按 420 字、60 字重叠切分。单文件上限约 8 MB、1000 段，不含 OCR。共享样例只读，每个用户有独立私有库，同名上传替换。切换 guest 验证隔离。

默认 SQLite + 特征哈希向量 + 原文摘录。jieba 分词，BM25 和余弦相似度各取最多 20 条，RRF 常数 60，返回前 3 条。小库全量评分，未建近似向量索引。MIN_SIM 默认 0.32。引用检查仅验证序号范围，不能判断每个结论的真实性。离线摘录可能因关键词重合误答。

可在 rag 下启动 Docker Desktop 后执行以下 PowerShell 命令，密码使用自选的随机字母数字串。数据库就绪后再启动应用。

    $env:PG_PASSWORD='替换为随机密码'
    docker compose up -d
    $env:DATABASE_URL="postgresql://postgres:$($env:PG_PASSWORD)@127.0.0.1:55432/knowledge"
    .\start.cmd

设置 EMBED_MODEL 启用 embeddings，DIM 必须匹配模型输出，默认 512。更换模型或维度请使用空数据库重新导入，禁止混用旧向量。文档与向量可存在 PostgreSQL，问答日志仍在本地 data.db 的 queries 表。默认离线模式无需 Docker。

## agent · http://127.0.0.1:5082

依次发送「电脑蓝屏」「设备 PC-01」「邮箱 test@example.com」，核对后确认。用「查询 1」或我的工单查看状态。每人一个活动草稿，修改会使旧确认键失效。「重新开始」清空草稿。内置 SQLite 工单服务，不对接企业系统。管理员可在项目目录用独立 Python 执行 python status.py 1 处理中 更新状态。

POST /chat 接收 q 字段，只允许 draft 和 query。POST /confirm 需要 JSON {"confirm":true} 和 Idempotency-Key 请求头，服务端按登录人和草稿键读取已确认内容。唯一键与事务防止重复写入。超时后按键回查，未知时保留原按钮重试。每个请求最多 5 次模型或工具调用，预算 15 秒，单次等待最多 8 秒。预算在调用前检查，后台写入可能在等待超时后完成。sessions、tools 表记录会话和执行过程。

## 可选模型与数据保护

在对应目录的 PowerShell 设置兼容 OpenAI 的接口后执行 .\start.cmd。CHAT_MODEL 用于问答或工单参数提取，EMBED_MODEL 仅知识库可选。价格 INPUT_PRICE、OUTPUT_PRICE、EMBED_PRICE 按每百万 token 计，默认 0，需自行配置才能估算费用。

    $env:AI_BASE='https://你的服务地址/v1'
    $env:AI_KEY='你的密钥'
    $env:CHAT_MODEL='你的模型名'

仅限本机演示。默认令牌 demo 和 guest 是公开测试值。用 APP_USERS 环境变量替换为令牌到用户名的 JSON 字典。接口使用 Authorization Bearer 令牌。数据库和日志为明文，开启模型会向配置的服务发送问题、证据或工单信息，开启远程嵌入还会发送文档分块。请使用虚构数据。

## 回归

在各项目目录执行 .\start.cmd test 或独立环境 python -m pytest -q -s。使用临时 SQLite 和离线模式。rag 的 test_app.py 包含 4 个标准章节和 2 个拒答题，以章节命中计算 Recall@3、引用精度，另输出拒答率、平均毫秒和费用。agent 用 5 条模拟提交与查询流程统计完成率、工具选择和重复写入，另覆盖权限、参数、过期草稿、并发与故障。样例指标不能推断真实业务表现。

