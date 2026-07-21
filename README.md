# 晶圆厂工程师画像与智能调度系统

> **行业首创** —— 基于大语言模型的半导体晶圆厂工程师画像构建与智能借机调度系统

## 🌟 项目亮点

### 1. 行业首创：工程师画像构建
- **全面的工程师属性**：覆盖18种工程师角色，包含工艺工程师(PE)、工艺集成工程师(PIE)、设备工程师(EE)、良率工程师(YE)等
- **多维技能矩阵**：10+工艺维度技能评分，涵盖光刻、刻蚀、薄膜、离子注入、CMP等核心半导体工艺
- **丰富的专业标签**：技能标签、认证资质、项目经验、获奖情况、培训经历等全方位刻画
- **实时状态追踪**：负载指数、效率评分、任务进度等动态指标

### 2. 智能借机预测
- **基于画像的精准匹配**：根据工程师技能矩阵、负载状态、历史记录进行智能推荐
- **多因素综合评估**：技能分、机台健康分、生产影响分、紧急度等加权计算
- **实时机台状态感知**：自动获取设备健康度、可用性等信息
- **历史数据学习**：基于历史借用记录优化推荐策略

### 3. 大语言模型与RAG技术
- **LLM驱动的智能分析**：集成DeepSeek大语言模型，实现任务分析、概率预测、方案生成
- **RAG知识库增强**：基于TF-IDF的语义搜索，提供行业知识和历史案例支撑
- **Multi-Agent协作**：调度专家、工程师选择、工具调度、方案评估多Agent协同工作
- **上下文感知**：结合工程师专长、设备信息、政策规则生成精准推荐

## 📋 目录结构

```
engineer profile/
├── app.py                 # Flask主应用
├── models.py              # 数据模型与模拟数据
├── requirements.txt       # 依赖配置
├── .env                   # 环境变量（DeepSeek API Key）
├── services/
│   ├── profile_service.py # 工程师画像服务
│   ├── recommendation_service.py # 推荐服务
│   ├── llm_service.py     # LLM服务
│   ├── rag_service.py     # RAG知识库服务
│   └── agent_service.py   # Multi-Agent服务
├── templates/
│   ├── index.html         # 首页
│   ├── detail.html        # 工程师详情页
│   └── prediction.html    # 预测结果页
├── static/
│   ├── css/style.css      # 样式文件
│   └── js/main.js         # 前端脚本
└── test_all_api.py        # API测试脚本
```

## 🚀 快速开始

### 环境要求

- Python 3.8+
- pip 20.0+

### 安装依赖

```bash
pip install -r requirements.txt
```

### 配置环境变量

创建 `.env` 文件，添加DeepSeek API Key：

```
DEEPSEEK_API_KEY=your_api_key_here
```

### 启动服务

```bash
python app.py
```

服务将在 http://127.0.0.1:5000 启动。

## 📡 API接口

### 工程师相关

| 接口 | 方法 | 描述 |
|------|------|------|
| `/api/engineers` | GET | 获取工程师列表 |
| `/api/engineers/{id}` | GET | 获取工程师完整画像 |
| `/api/engineers/compare?ids=1,2` | GET | 工程师对比 |

### 设备相关

| 接口 | 方法 | 描述 |
|------|------|------|
| `/api/tools` | GET | 获取设备列表 |

### 预测与推荐

| 接口 | 方法 | 描述 |
|------|------|------|
| `/api/predict` | POST | 预测借机概率 |
| `/api/smart-predict` | POST | LLM智能预测 |
| `/api/agent-schedule` | POST | Multi-Agent调度 |

### 智能分析

| 接口 | 方法 | 描述 |
|------|------|------|
| `/api/analyze-task` | POST | 任务分析 |
| `/api/search-knowledge` | GET | 知识搜索 |

### 反馈

| 接口 | 方法 | 描述 |
|------|------|------|
| `/api/feedbacks` | GET | 获取反馈列表 |
| `/api/feedback` | POST | 提交反馈 |

## 🎯 核心功能

### 工程师画像系统
- **技能雷达图**：可视化展示工程师在各工艺维度的技能水平
- **负载指数**：实时计算工程师当前任务负载
- **效率评分**：基于任务完成情况评估工作效率
- **活跃度趋势**：展示近期工作活跃度变化

### 智能调度系统
- **概率预测**：预测借机成功概率及原因分析
- **方案推荐**：生成最优工程师-设备匹配方案
- **多Agent协同**：模拟专家团队协作决策过程
- **知识增强**：结合行业知识库提供专业建议

### 数据可视化
- **技能雷达图**（Chart.js）
- **趋势折线图**（Chart.js）
- **对比柱状图**（Chart.js）

## 🛠 技术栈

| 模块 | 技术 | 版本 |
|------|------|------|
| 后端框架 | Flask | 2.3.3 |
| 大语言模型 | DeepSeek API | - |
| RAG搜索 | scikit-learn (TF-IDF) | 1.3.0 |
| 数据处理 | NumPy | 1.25.2 |
| HTTP请求 | requests | 2.31.0 |
| 前端图表 | Chart.js | - |
| 环境配置 | python-dotenv | 1.0.0 |

## 📊 数据规模

- **工程师**: 30位，覆盖18种角色
- **设备**: 32台，覆盖14种工艺类型
- **借用记录**: 84条
- **任务记录**: 69条
- **知识库**: 30条行业知识

## 🧪 运行测试

```bash
python test_all_api.py
```

测试报告将生成在 `test_report.md`。

## 📝 示例请求

### 预测借机概率

```bash
curl -X POST http://127.0.0.1:5000/api/predict \
  -H "Content-Type: application/json" \
  -d '{
    "engineer_id": 1,
    "required_tool_type": "etch",
    "problem_type": "param_drift",
    "urgency": "high",
    "description": "刻蚀均匀性异常"
  }'
```

### 智能预测

```bash
curl -X POST http://127.0.0.1:5000/api/smart-predict \
  -H "Content-Type: application/json" \
  -d '{
    "engineer_id": 1,
    "required_tool_type": "litho",
    "problem_type": "alignment_shift",
    "urgency": "high",
    "description": "光刻对准偏移"
  }'
```

## 📈 性能指标

| 指标 | 值 |
|------|------|
| API响应时间 | 6ms ~ 16s |
| 预测准确率 | 基于历史数据持续优化 |
| 并发支持 | Flask标准并发 |

## 🔮 未来规划

- [ ] 引入更先进的LLM模型（如GPT-4、Claude）
- [ ] 增加实时数据流接入
- [ ] 实现多工厂协同调度
- [ ] 添加移动端支持
- [ ] 引入强化学习优化推荐策略
- [ ] 支持多语言国际化

## 📄 许可证

MIT License

---

**项目亮点总结**：这是半导体晶圆厂领域**首个**将工程师画像与大语言模型、RAG技术相结合的智能调度系统，实现了从工程师能力刻画到智能借机推荐的完整闭环，为半导体制造行业的智能化升级提供了创新解决方案。