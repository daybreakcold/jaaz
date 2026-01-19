# Jaaz 项目入职培训指南

> 本文档为新成员快速上手 Jaaz 项目的完整指南，包含项目介绍、环境配置、技术栈学习路径和入职任务。

---

## 目录

- [1. 项目概述](#1-项目概述)
- [2. 技术架构](#2-技术架构)
- [3. 环境配置指南](#3-环境配置指南)
- [4. 团队成员分工](#4-团队成员分工)
- [5. 谭文海 - ComfyUI & AI 图像生成](#5-谭文海---comfyui--ai-图像生成)
- [6. 王佳 - React 前端开发](#6-王佳---react-前端开发)
- [7. 禹权 - 软件测试与质量保证](#7-禹权---软件测试与质量保证)
- [8. 核心代码阅读指南](#8-核心代码阅读指南)
- [9. 入职培训计划](#9-入职培训计划)
- [10. 开发规范](#10-开发规范)
- [11. 常见问题解答](#11-常见问题解答)
- [12. 学习资源汇总](#12-学习资源汇总)

---

## 1. 项目概述

### 1.1 项目简介

| 项目 | 信息 |
|------|------|
| **名称** | Jaaz (Open Source Canva AI Alternative) |
| **版本** | 1.0.30 |
| **描述** | 开源多模态 AI 创意设计代理，是 Canva 和 Manus 的隐私优先本地替代品 |
| **上游仓库** | [11cafe/jaaz](https://github.com/11cafe/jaaz) |

### 1.2 核心功能

- **无限画布**: 基于 TLDraw/Excalidraw 的创意设计画布
- **Magic Canvas**: AI 驱动的智能画布生成
- **Magic Video**: AI 视频生成功能
- **多智能体系统**: LangGraph 协调多个 AI Agent
- **ComfyUI 集成**: 本地 Stable Diffusion 图像生成
- **多模型支持**: OpenAI、Claude、Ollama 等
- **跨平台**: Windows、macOS、Linux 桌面应用

### 1.3 项目目录结构

```
jaaz/
├── react/                 # React 前端应用
│   ├── src/
│   │   ├── components/    # React 组件库 (146+ 文件)
│   │   ├── api/           # API 服务层
│   │   ├── stores/        # Zustand 状态管理
│   │   ├── routes/        # TanStack Router 路由
│   │   ├── hooks/         # 自定义 Hooks
│   │   ├── types/         # TypeScript 类型定义
│   │   ├── lib/           # 工具函数库
│   │   └── i18n/          # 国际化 (中/英)
│   └── package.json
│
├── server/                # Python FastAPI 后端
│   ├── main.py            # 应用入口
│   ├── routers/           # API 路由
│   ├── services/          # 业务逻辑
│   │   ├── langgraph_service/    # 多智能体系统
│   │   └── OpenAIAgents_service/ # OpenAI 代理
│   ├── tools/             # AI 工具 (图像/视频生成)
│   ├── models/            # 数据模型
│   └── requirements.txt
│
├── electron/              # Electron 桌面应用
│   ├── main.js            # 主进程入口
│   ├── preload.js         # IPC API
│   ├── comfyUIManager.js  # ComfyUI 管理
│   └── comfyUIInstaller.js
│
├── assets/                # 应用资源
├── scripts/               # 构建脚本
└── package.json           # 主项目配置
```

---

## 2. 技术架构

### 2.1 三层架构

```
┌─────────────────────────────────────────────────────────────────┐
│                        用户界面层                                │
│                    React 19 + TypeScript                        │
│         TanStack Router | Zustand | TailwindCSS 4               │
└─────────────────────────────────────────────────────────────────┘
                              ↕ IPC
┌─────────────────────────────────────────────────────────────────┐
│                        桌面应用层                                │
│                      Electron 35.1.0                            │
│              ComfyUI Manager | Auto Updater                     │
└─────────────────────────────────────────────────────────────────┘
                           ↕ HTTP/WebSocket
┌─────────────────────────────────────────────────────────────────┐
│                        后端服务层                                │
│                    Python FastAPI                               │
│         LangGraph | LangChain | Socket.IO | SQLite              │
└─────────────────────────────────────────────────────────────────┘
                              ↕ API
┌─────────────────────────────────────────────────────────────────┐
│                        外部服务层                                │
│    OpenAI | Claude | Ollama | Stable Diffusion | ComfyUI        │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 技术栈详解

#### 前端 (React)

| 技术 | 版本 | 用途 | 文档 |
|------|------|------|------|
| React | 19.1.0 | UI 框架 | [react.dev](https://react.dev/) |
| TypeScript | 5.7.2 | 类型安全 | [typescriptlang.org](https://www.typescriptlang.org/) |
| Vite | 6.2.0 | 构建工具 | [vitejs.dev](https://vitejs.dev/) |
| TanStack Router | 1.120.15 | 路由管理 | [tanstack.com/router](https://tanstack.com/router/latest) |
| TanStack Query | 5.80.3 | 数据获取 | [tanstack.com/query](https://tanstack.com/query/latest) |
| Zustand | 5.0.5 | 状态管理 | [zustand](https://zustand-demo.pmnd.rs/) |
| TailwindCSS | 4.0.17 | CSS 框架 | [tailwindcss.com](https://tailwindcss.com/) |
| Radix UI | 最新 | 组件库 | [radix-ui.com](https://www.radix-ui.com/) |
| TLDraw | 3.13.1 | 画布库 | [tldraw.dev](https://tldraw.dev/) |
| i18next | 25.2.1 | 国际化 | [i18next.com](https://www.i18next.com/) |

#### 后端 (Python)

| 技术 | 用途 | 文档 |
|------|------|------|
| FastAPI | Web 框架 | [fastapi.tiangolo.com](https://fastapi.tiangolo.com/zh/) |
| LangGraph | 多智能体编排 | [langchain-ai.github.io/langgraph](https://langchain-ai.github.io/langgraph/) |
| LangChain | LLM 框架 | [python.langchain.com](https://python.langchain.com/) |
| Socket.IO | WebSocket | [python-socketio.readthedocs.io](https://python-socketio.readthedocs.io/) |
| SQLite | 数据库 | 内置 |
| Pillow | 图像处理 | [pillow.readthedocs.io](https://pillow.readthedocs.io/) |

#### 桌面应用 (Electron)

| 技术 | 版本 | 用途 |
|------|------|------|
| Electron | 35.1.0 | 桌面框架 |
| Electron Builder | 24.0.0 | 打包工具 |
| Electron Updater | 6.6.2 | 自动更新 |

### 2.3 通信流程

```
用户操作 (React)
      │
      ▼
┌─────────────────┐
│  React 组件     │ ──── API 调用 (axios) ────┐
└─────────────────┘                           │
      │                                       │
      │ IPC (electronAPI)                     │
      ▼                                       ▼
┌─────────────────┐                   ┌─────────────────┐
│  Electron 主进程 │                   │  FastAPI 后端   │
│  (main.js)      │                   │  (main.py)      │
└─────────────────┘                   └─────────────────┘
      │                                       │
      │ 进程管理                               │ LangGraph
      ▼                                       ▼
┌─────────────────┐                   ┌─────────────────┐
│  ComfyUI 进程   │                   │  多智能体系统    │
└─────────────────┘                   └─────────────────┘
                                              │
                              ┌───────────────┼───────────────┐
                              ▼               ▼               ▼
                        ┌─────────┐    ┌─────────┐    ┌─────────┐
                        │ OpenAI  │    │ Claude  │    │ Ollama  │
                        └─────────┘    └─────────┘    └─────────┘
```

---

## 3. 环境配置指南

### 3.1 系统要求

| 环境 | 最低版本 | 推荐版本 |
|------|---------|---------|
| Node.js | 18.x | 20.x LTS |
| Python | 3.10 | 3.12 |
| npm | 9.x | 10.x |
| Git | 2.x | 最新 |
| 操作系统 | Windows 10 / macOS 11 / Ubuntu 20.04 | 最新稳定版 |

### 3.2 安装步骤

#### Step 1: 克隆项目

```bash
git clone https://github.com/11cafe/jaaz.git
cd jaaz
```

#### Step 2: 安装前端依赖

```bash
cd react
npm install --force
cd ..
```

#### Step 3: 安装后端依赖

```bash
cd server
python -m venv venv

# Windows
venv\Scripts\activate

# macOS/Linux
source venv/bin/activate

pip install -r requirements.txt
cd ..
```

#### Step 4: 安装 Electron 依赖

```bash
npm install
```

#### Step 5: 运行项目

```bash
# 开发模式 (同时启动前端、后端、Electron)
npm run dev

# 或分别启动
# 终端1: 前端
cd react && npm run dev

# 终端2: 后端
cd server && python main.py

# 终端3: Electron
npm run electron:dev
```

### 3.3 验证安装

启动后访问以下地址验证：

| 服务 | 地址 | 说明 |
|------|------|------|
| 前端 | http://localhost:5173 | Vite 开发服务器 |
| 后端 | http://localhost:57988 | FastAPI 服务 |
| API 文档 | http://localhost:57988/docs | Swagger UI |

### 3.4 IDE 配置推荐

#### VS Code 扩展

```json
{
  "recommendations": [
    "dbaeumer.vscode-eslint",
    "esbenp.prettier-vscode",
    "bradlc.vscode-tailwindcss",
    "ms-python.python",
    "ms-python.vscode-pylance",
    "formulahendry.auto-rename-tag",
    "lokalise.i18n-ally"
  ]
}
```

#### VS Code 设置

```json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "[python]": {
    "editor.defaultFormatter": "ms-python.black-formatter"
  },
  "python.analysis.typeCheckingMode": "basic"
}
```

---

## 4. 团队成员分工

### 4.1 团队结构

```
┌─────────────────────────────────────────────────────────┐
│                    Jaaz 项目团队                         │
├─────────────┬─────────────────┬─────────────────────────┤
│   谭文海    │     王佳        │        禹权             │
│  ComfyUI &  │   React 前端    │      软件测试           │
│  AI 图像生成 │    开发         │      质量保证           │
├─────────────┼─────────────────┼─────────────────────────┤
│ • ComfyUI   │ • 组件开发      │ • 功能测试              │
│ • SD 集成   │ • 页面路由      │ • API 测试              │
│ • Python AI │ • 状态管理      │ • 用例编写              │
│   服务      │ • API 对接      │ • Bug 跟踪              │
└─────────────┴─────────────────┴─────────────────────────┘
```

### 4.2 职责矩阵

| 模块 | 谭文海 | 王佳 | 禹权 |
|------|:------:|:----:|:----:|
| `/react/src/components/` | - | **主** | 测试 |
| `/react/src/api/` | - | **主** | 测试 |
| `/server/services/langgraph_service/` | **主** | - | 测试 |
| `/server/tools/` | **主** | - | 测试 |
| `/electron/comfyUIManager.js` | **主** | - | 测试 |
| `/electron/comfyUIInstaller.js` | **主** | - | 测试 |
| 测试用例编写 | 协助 | 协助 | **主** |
| Bug 修复 | 后端 | 前端 | 验证 |

---

## 5. 谭文海 - ComfyUI & AI 图像生成

### 5.1 技能评估

#### 已具备

| 技能 | 熟练度 | 说明 |
|------|--------|------|
| Python | 精通 | 面向对象、算法、调试 |
| ComfyUI | 精通 | 工作流搭建、节点开发 |
| Stable Diffusion | 精通 | 扩散模型、ControlNet、LoRA |
| Django/Flask | 熟悉 | RESTful API 开发 |
| PyTorch | 了解 | 基础模型训练与推理 |

#### 需要学习

| 技能 | 优先级 | 学习时间 | 学习资源 |
|------|--------|---------|----------|
| FastAPI | 高 | 2-3 天 | [官方文档](https://fastapi.tiangolo.com/zh/) |
| LangGraph | 高 | 3-5 天 | [官方教程](https://langchain-ai.github.io/langgraph/) |
| LangChain | 高 | 2-3 天 | [官方文档](https://python.langchain.com/) |
| Socket.IO | 中 | 1 天 | [python-socketio](https://python-socketio.readthedocs.io/) |
| Electron IPC | 中 | 1 天 | 项目代码 + Electron 文档 |

### 5.2 学习路径

#### 第一阶段: FastAPI 基础 (2-3 天)

```python
# 学习目标: 理解 FastAPI 的核心概念

# 1. 路由定义
from fastapi import FastAPI, APIRouter

app = FastAPI()
router = APIRouter()

@router.post("/api/image")
async def generate_image(request: ImageRequest):
    # 处理逻辑
    pass

# 2. 依赖注入
from fastapi import Depends

async def get_db():
    # 数据库连接
    pass

@router.get("/api/data")
async def get_data(db = Depends(get_db)):
    pass

# 3. 异步处理
import asyncio

async def long_running_task():
    await asyncio.sleep(1)
    return "done"
```

**练习任务:**
1. 阅读 `/server/main.py` 理解应用启动流程
2. 阅读 `/server/routers/image_router.py` 理解路由定义
3. 尝试添加一个简单的测试接口

#### 第二阶段: LangChain 基础 (2-3 天)

```python
# 学习目标: 理解 LangChain 如何连接 LLM

# 1. 创建 Chat 模型
from langchain_openai import ChatOpenAI
from langchain_ollama import ChatOllama

# OpenAI 兼容 API
llm = ChatOpenAI(
    model="gpt-4",
    api_key="your-key",
    base_url="https://api.openai.com/v1"
)

# 本地 Ollama
llm = ChatOllama(model="llama3")

# 2. 消息格式
from langchain_core.messages import HumanMessage, AIMessage, SystemMessage

messages = [
    SystemMessage(content="You are a helpful assistant."),
    HumanMessage(content="Hello!")
]

response = llm.invoke(messages)

# 3. 工具绑定
from langchain_core.tools import tool

@tool
def generate_image(prompt: str) -> str:
    """Generate an image based on the prompt."""
    # 实现图像生成
    return "image_url"

llm_with_tools = llm.bind_tools([generate_image])
```

**练习任务:**
1. 阅读 `/server/services/langgraph_service/configs/base_config.py`
2. 理解项目中如何创建和配置 LLM 实例
3. 尝试用 LangChain 调用一个简单的 API

#### 第三阶段: LangGraph 多智能体 (3-5 天)

```python
# 学习目标: 理解多智能体编排

# 1. 创建智能体
from langgraph_swarm import create_swarm, Agent

planner_agent = Agent(
    name="Planner",
    model=llm,
    tools=[write_plan],
    system_prompt="You are a planning agent..."
)

image_designer = Agent(
    name="ImageDesigner",
    model=llm,
    tools=[generate_image],
    system_prompt="You are an image designer..."
)

# 2. 创建 Swarm
swarm = create_swarm(
    agents=[planner_agent, image_designer],
    default_agent="Planner"
)

# 3. 运行对话
result = await swarm.ainvoke({
    "messages": [HumanMessage(content="Create a logo")]
})
```

**练习任务:**
1. 阅读 `/server/services/langgraph_service/agent_service.py`
2. 理解 `langgraph_multi_agent` 函数的完整流程
3. 尝试添加一个新的 Agent 角色

### 5.3 负责模块详解

#### ComfyUI 管理器

**文件:** `/electron/comfyUIManager.js`

```javascript
// 核心功能:
// 1. 检测 ComfyUI 安装状态
// 2. 启动/停止 ComfyUI 进程
// 3. 监控进程状态

class ComfyUIManager {
    async checkInstalled() { /* 检测安装 */ }
    async startProcess() { /* 启动进程 */ }
    async stopProcess() { /* 停止进程 */ }
    getStatus() { /* 获取状态 */ }
}
```

**需要理解:**
- Node.js 子进程管理 (child_process)
- IPC 通信机制
- 进程生命周期管理

#### 图像生成工具

**目录:** `/server/tools/`

```
tools/
├── generate_image_by_gpt_image_1_jaaz.py      # GPT-4 图像生成
├── generate_image_by_flux_kontext_pro_jaaz.py # Flux 图像生成
├── generate_image_by_ideogram3_bal_jaaz.py    # Ideogram 图像生成
├── generate_image_by_recraft_v3_replicate.py  # Recraft 图像生成
├── generate_image_by_imagen_4_jaaz.py         # Google Imagen
├── generate_image_by_doubao_seedream_3_volces.py # 豆包图像生成
└── utils/
    └── image_generation_core.py               # 通用图像生成逻辑
```

**工具模板:**

```python
from langchain_core.tools import tool
from tools.utils.image_generation_core import generate_image_core

@tool
def generate_image_by_xxx(
    prompt: str,
    aspect_ratio: str = "1:1",
    style: str = "auto"
) -> str:
    """
    Generate an image using XXX API.

    Args:
        prompt: The image description
        aspect_ratio: Image aspect ratio (1:1, 16:9, etc.)
        style: Image style

    Returns:
        The URL of the generated image
    """
    return generate_image_core(
        provider="xxx",
        prompt=prompt,
        aspect_ratio=aspect_ratio,
        style=style
    )
```

### 5.4 第一周任务清单

| 天数 | 任务 | 验收标准 |
|------|------|----------|
| Day 1 | 环境配置 + 项目运行 | 能正常启动项目 |
| Day 2 | 阅读 FastAPI 文档 | 理解路由、依赖注入 |
| Day 3 | 阅读后端核心代码 | 能说明请求处理流程 |
| Day 4 | 学习 LangChain 基础 | 能用 LangChain 调用 LLM |
| Day 5 | 学习 LangGraph 基础 | 理解多智能体概念 |
| Day 6 | 阅读图像生成工具代码 | 理解工具定义方式 |
| Day 7 | 完成第一个小任务 | 添加一个新的图像生成工具 |

---

## 6. 王佳 - React 前端开发

### 6.1 技能评估

#### 已具备

| 技能 | 熟练度 | 说明 |
|------|--------|------|
| React 18 | 熟练 | Hooks、组件设计 |
| TypeScript | 熟练 | 类型定义、泛型 |
| Vite | 熟练 | 构建配置 |
| Spring Boot | 熟练 | 后端开发经验 |
| AI API 集成 | 有经验 | 阿里云百炼 |

#### 需要学习

| 技能 | 优先级 | 学习时间 | 学习资源 |
|------|--------|---------|----------|
| TanStack Router | 高 | 2 天 | [官方文档](https://tanstack.com/router/latest) |
| Zustand | 高 | 1 天 | [官方文档](https://zustand-demo.pmnd.rs/) |
| TailwindCSS 4 | 高 | 1-2 天 | [官方文档](https://tailwindcss.com/) |
| TanStack Query | 中 | 2 天 | [官方文档](https://tanstack.com/query/latest) |
| Radix UI | 中 | 1 天 | [官方文档](https://www.radix-ui.com/) |
| TLDraw | 低 | 按需 | [官方文档](https://tldraw.dev/) |

### 6.2 学习路径

#### 第一阶段: TanStack Router (2 天)

```tsx
// 学习目标: 理解文件路由系统

// 1. 路由定义 (/react/src/routes/index.tsx)
import { createFileRoute } from '@tanstack/react-router'

export const Route = createFileRoute('/')({
  component: HomePage,
})

function HomePage() {
  return <div>Home Page</div>
}

// 2. 动态路由 (/react/src/routes/canvas/$id.tsx)
export const Route = createFileRoute('/canvas/$id')({
  component: CanvasPage,
})

function CanvasPage() {
  const { id } = Route.useParams()
  return <div>Canvas: {id}</div>
}

// 3. 路由导航
import { Link, useNavigate } from '@tanstack/react-router'

function Navigation() {
  const navigate = useNavigate()

  return (
    <>
      <Link to="/canvas/$id" params={{ id: '123' }}>
        Go to Canvas
      </Link>
      <button onClick={() => navigate({ to: '/' })}>
        Go Home
      </button>
    </>
  )
}
```

**练习任务:**
1. 阅读 `/react/src/routes/` 目录下所有路由文件
2. 理解路由参数传递和获取方式
3. 尝试添加一个新的测试页面路由

#### 第二阶段: Zustand 状态管理 (1 天)

```tsx
// 学习目标: 理解轻量级状态管理

// 1. 创建 Store (/react/src/stores/canvas.ts)
import { create } from 'zustand'

interface CanvasState {
  canvasId: string | null
  elements: Element[]
  setCanvasId: (id: string) => void
  addElement: (element: Element) => void
}

export const useCanvasStore = create<CanvasState>((set) => ({
  canvasId: null,
  elements: [],
  setCanvasId: (id) => set({ canvasId: id }),
  addElement: (element) => set((state) => ({
    elements: [...state.elements, element]
  })),
}))

// 2. 使用 Store
function CanvasComponent() {
  const { canvasId, elements, addElement } = useCanvasStore()

  return (
    <div>
      <p>Canvas ID: {canvasId}</p>
      <p>Elements: {elements.length}</p>
      <button onClick={() => addElement({ id: '1', type: 'rect' })}>
        Add Element
      </button>
    </div>
  )
}

// 3. 持久化 (可选)
import { persist } from 'zustand/middleware'

const useStore = create(
  persist(
    (set) => ({
      // state
    }),
    { name: 'canvas-storage' }
  )
)
```

**练习任务:**
1. 阅读 `/react/src/stores/canvas.ts`
2. 理解状态定义和更新方式
3. 尝试添加一个新的状态字段

#### 第三阶段: TailwindCSS 4 (1-2 天)

```tsx
// 学习目标: 理解原子化 CSS

// 1. 基础类名
<div className="flex items-center justify-between p-4 bg-white rounded-lg shadow">
  <span className="text-lg font-semibold text-gray-800">Title</span>
  <button className="px-4 py-2 bg-blue-500 text-white rounded hover:bg-blue-600">
    Click
  </button>
</div>

// 2. 响应式设计
<div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
  {/* 移动端 1 列，平板 2 列，桌面 3 列 */}
</div>

// 3. 暗色模式
<div className="bg-white dark:bg-gray-800 text-black dark:text-white">
  Dark mode support
</div>

// 4. 自定义样式 (v4 新语法)
<div className="bg-[#1a1a1a] text-[14px] w-[200px]">
  Custom values
</div>
```

**练习任务:**
1. 阅读项目中的组件样式实现
2. 理解 TailwindCSS 配置文件
3. 尝试修改一个组件的样式

#### 第四阶段: TanStack Query (2 天)

```tsx
// 学习目标: 理解数据获取和缓存

// 1. 查询数据
import { useQuery } from '@tanstack/react-query'
import { getCanvas } from '@/api/canvas'

function CanvasPage({ id }: { id: string }) {
  const { data, isLoading, error } = useQuery({
    queryKey: ['canvas', id],
    queryFn: () => getCanvas(id),
  })

  if (isLoading) return <div>Loading...</div>
  if (error) return <div>Error: {error.message}</div>

  return <div>{data.name}</div>
}

// 2. 修改数据
import { useMutation, useQueryClient } from '@tanstack/react-query'

function UpdateButton({ id }: { id: string }) {
  const queryClient = useQueryClient()

  const mutation = useMutation({
    mutationFn: (data) => updateCanvas(id, data),
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['canvas', id] })
    },
  })

  return (
    <button onClick={() => mutation.mutate({ name: 'New Name' })}>
      Update
    </button>
  )
}
```

**练习任务:**
1. 阅读 `/react/src/api/` 目录下的 API 定义
2. 理解 Query 和 Mutation 的使用方式
3. 尝试添加一个新的 API 调用

### 6.3 负责模块详解

#### 组件目录结构

```
/react/src/components/
├── canvas/                    # 画布相关 (核心)
│   ├── CanvasExcali.tsx      # Excalidraw 集成
│   ├── CanvasHeader.tsx      # 画布头部
│   ├── CanvasExport.tsx      # 导出功能
│   ├── VideoElement.tsx      # 视频元素
│   ├── menu/                 # 画布菜单
│   └── pop-bar/              # 浮动工具栏
├── chat/                      # 聊天界面
│   ├── ChatTextarea.tsx      # 聊天输入框
│   └── Message/              # 消息组件
├── home/                      # 首页
│   ├── CanvasList.tsx        # Canvas 列表
│   └── CanvasCard.tsx        # Canvas 卡片
├── settings/                  # 设置界面
├── auth/                      # 认证相关
│   ├── LoginDialog.tsx
│   └── UserMenu.tsx
└── ui/                        # 基础 UI 组件 (Radix UI)
    ├── button.tsx
    ├── dialog.tsx
    ├── input.tsx
    └── ...
```

#### 组件开发规范

```tsx
// 组件模板
import { FC } from 'react'
import { cn } from '@/lib/utils'

interface MyComponentProps {
  title: string
  className?: string
  children?: React.ReactNode
}

export const MyComponent: FC<MyComponentProps> = ({
  title,
  className,
  children,
}) => {
  return (
    <div className={cn('p-4 rounded-lg', className)}>
      <h2 className="text-lg font-semibold">{title}</h2>
      {children}
    </div>
  )
}
```

### 6.4 第一周任务清单

| 天数 | 任务 | 验收标准 |
|------|------|----------|
| Day 1 | 环境配置 + 项目运行 | 能正常启动前端 |
| Day 2 | 学习 TanStack Router | 理解文件路由系统 |
| Day 3 | 学习 Zustand | 理解状态管理方式 |
| Day 4 | 学习 TailwindCSS 4 | 能使用原子化 CSS |
| Day 5 | 阅读组件代码 | 理解组件结构 |
| Day 6 | 学习 TanStack Query | 理解数据获取方式 |
| Day 7 | 完成第一个小任务 | 修改或添加一个简单组件 |

---

## 7. 禹权 - 软件测试与质量保证

### 7.1 技能评估

#### 已具备

| 技能 | 熟练度 | 说明 |
|------|--------|------|
| Java | 熟练 | 后端开发经验 |
| Python | 熟练 | 机器学习项目经验 |
| REST API 测试 | 有经验 | APIsHub 工具使用 |
| MySQL | 熟练 | 数据库操作 |
| 项目理解 | 强 | 多技术栈背景 |

#### 需要学习

| 技能 | 优先级 | 学习时间 | 学习资源 |
|------|--------|---------|----------|
| 项目架构理解 | 高 | 2-3 天 | 本文档 + 代码阅读 |
| Vitest | 高 | 1-2 天 | [官方文档](https://vitest.dev/) |
| Postman/Insomnia | 高 | 1 天 | 官方文档 |
| pytest | 中 | 1 天 | [官方文档](https://docs.pytest.org/) |
| Playwright | 中 | 2 天 | [官方文档](https://playwright.dev/) |

### 7.2 学习路径

#### 第一阶段: 项目架构理解 (2-3 天)

**学习目标:** 理解项目的整体架构和数据流

**阅读顺序:**

1. **入口文件**
   - `/electron/main.js` - Electron 主进程
   - `/react/src/App.tsx` - React 入口
   - `/server/main.py` - FastAPI 入口

2. **核心流程**
   - 用户发送消息 → API 调用 → 后端处理 → WebSocket 响应 → 前端更新

3. **关键模块**
   - 聊天功能: `/server/services/chat_service.py`
   - 图像生成: `/server/routers/image_router.py`
   - ComfyUI 集成: `/electron/comfyUIManager.js`

**输出:** 绘制一张项目架构图

#### 第二阶段: API 测试 (2-3 天)

```bash
# 使用 Postman 或 curl 测试 API

# 1. 健康检查
curl http://localhost:57988/

# 2. 获取配置
curl http://localhost:57988/api/config

# 3. 发送聊天消息 (需要 WebSocket)
# 使用 Postman 的 WebSocket 功能连接 ws://localhost:57988/socket.io
```

**测试用例模板:**

| 用例ID | 模块 | 测试点 | 前置条件 | 测试步骤 | 预期结果 |
|--------|------|--------|----------|----------|----------|
| TC001 | 聊天 | 发送消息 | 服务运行 | POST /api/chat | 返回 200 |
| TC002 | 画布 | 创建画布 | 用户登录 | POST /api/canvas | 返回画布ID |

#### 第三阶段: 前端测试 (2 天)

```typescript
// Vitest 测试示例 (/react/src/__tests__/example.test.ts)

import { describe, it, expect } from 'vitest'
import { render, screen } from '@testing-library/react'
import { MyComponent } from '../components/MyComponent'

describe('MyComponent', () => {
  it('should render title', () => {
    render(<MyComponent title="Test Title" />)
    expect(screen.getByText('Test Title')).toBeInTheDocument()
  })

  it('should handle click event', async () => {
    const { user } = render(<MyComponent title="Test" />)
    await user.click(screen.getByRole('button'))
    expect(screen.getByText('Clicked')).toBeInTheDocument()
  })
})
```

**运行测试:**

```bash
cd react
npm run test        # 运行所有测试
npm run test:watch  # 监听模式
npm run test:coverage # 覆盖率报告
```

#### 第四阶段: 后端测试 (1-2 天)

```python
# pytest 测试示例 (/server/tests/test_api.py)

import pytest
from fastapi.testclient import TestClient
from main import app

client = TestClient(app)

def test_health_check():
    response = client.get("/")
    assert response.status_code == 200

def test_get_config():
    response = client.get("/api/config")
    assert response.status_code == 200
    assert "model" in response.json()

@pytest.mark.asyncio
async def test_create_canvas():
    response = client.post("/api/canvas", json={
        "name": "Test Canvas"
    })
    assert response.status_code == 200
    assert "id" in response.json()
```

**运行测试:**

```bash
cd server
pytest                    # 运行所有测试
pytest -v                 # 详细输出
pytest --cov=.            # 覆盖率
pytest tests/test_api.py  # 指定文件
```

### 7.3 测试策略

#### 测试金字塔

```
                    ┌─────────┐
                    │   E2E   │  少量
                    │  Tests  │  (Playwright)
                    ├─────────┤
                    │ Integration │  适量
                    │   Tests    │  (API 测试)
                    ├───────────────┤
                    │   Unit Tests   │  大量
                    │  (Vitest/pytest) │
                    └───────────────────┘
```

#### 测试覆盖范围

| 类型 | 工具 | 覆盖模块 |
|------|------|----------|
| 单元测试 | Vitest | React 组件、工具函数 |
| 单元测试 | pytest | Python 服务、工具 |
| API 测试 | Postman | REST API 端点 |
| 集成测试 | Playwright | 完整用户流程 |
| 性能测试 | k6/locust | API 性能 |

### 7.4 Bug 跟踪流程

```
发现 Bug → 记录 Issue → 分配开发 → 修复 → 验证 → 关闭
    │           │           │        │       │
    ▼           ▼           ▼        ▼       ▼
  复现步骤   优先级/标签   开发分支  Code Review  回归测试
```

**Bug 报告模板:**

```markdown
## Bug 标题
[简洁描述问题]

## 环境
- 操作系统: Windows 11 / macOS 14 / Ubuntu 22.04
- 浏览器: Chrome 120
- 项目版本: 1.0.30

## 复现步骤
1. 打开应用
2. 点击...
3. 输入...
4. 观察到...

## 预期行为
[描述应该发生什么]

## 实际行为
[描述实际发生了什么]

## 截图/日志
[附加相关截图或错误日志]

## 优先级
- [ ] Critical (阻塞)
- [ ] High (严重)
- [ ] Medium (一般)
- [ ] Low (轻微)
```

### 7.5 第一周任务清单

| 天数 | 任务 | 验收标准 |
|------|------|----------|
| Day 1 | 环境配置 + 项目运行 | 能正常启动完整项目 |
| Day 2 | 阅读项目架构 | 能说明三层架构 |
| Day 3 | 阅读核心流程代码 | 能说明聊天流程 |
| Day 4 | 学习 API 测试 | 能用 Postman 测试 API |
| Day 5 | 学习 Vitest | 能运行前端测试 |
| Day 6 | 学习 pytest | 能运行后端测试 |
| Day 7 | 编写第一个测试用例 | 提交测试代码 |

---

## 8. 核心代码阅读指南

### 8.1 入口文件

#### Electron 主进程

**文件:** `/electron/main.js`

```javascript
// 关键函数和流程

// 1. 寻找可用端口
async function findAvailablePort(startPort) { ... }

// 2. 启动 Python 后端
function startPythonBackend(port) {
  const pythonProcess = spawn(pythonPath, ['main.py', '--port', port])
  // ...
}

// 3. 创建主窗口
function createWindow() {
  mainWindow = new BrowserWindow({
    webPreferences: {
      preload: path.join(__dirname, 'preload.js'),
      // ...
    }
  })
  // ...
}

// 4. 应用启动流程
app.whenReady().then(async () => {
  const port = await findAvailablePort(57988)
  startPythonBackend(port)
  createWindow()
  // ...
})
```

#### React 入口

**文件:** `/react/src/App.tsx`

```tsx
// 关键组件和配置

// 1. Router 配置
const router = createRouter({
  routeTree,
  // ...
})

// 2. Query Client 配置
const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 1000 * 60 * 5, // 5分钟
      // ...
    },
  },
})

// 3. 应用组件
function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <RouterProvider router={router} />
    </QueryClientProvider>
  )
}
```

#### FastAPI 入口

**文件:** `/server/main.py`

```python
# 关键配置和路由

# 1. 创建 FastAPI 应用
app = FastAPI()

# 2. 注册路由
app.include_router(config_router)
app.include_router(chat_router)
app.include_router(image_router)
# ...

# 3. Socket.IO 集成
sio = socketio.AsyncServer(async_mode='asgi', cors_allowed_origins='*')
socket_app = socketio.ASGIApp(sio, app)

# 4. 启动服务
if __name__ == "__main__":
    uvicorn.run("main:socket_app", host="0.0.0.0", port=port)
```

### 8.2 聊天流程

```
用户输入消息
      │
      ▼
┌─────────────────────────────────────────────────────────────┐
│  /react/src/components/chat/ChatTextarea.tsx                │
│  - 获取用户输入                                              │
│  - 调用 sendMessage API                                     │
└─────────────────────────────────────────────────────────────┘
      │
      ▼
┌─────────────────────────────────────────────────────────────┐
│  /react/src/api/chat.ts                                     │
│  - POST /api/chat                                           │
│  - 建立 WebSocket 连接监听响应                               │
└─────────────────────────────────────────────────────────────┘
      │
      ▼
┌─────────────────────────────────────────────────────────────┐
│  /server/routers/chat_router.py                             │
│  - 接收请求                                                  │
│  - 调用 handle_chat                                         │
└─────────────────────────────────────────────────────────────┘
      │
      ▼
┌─────────────────────────────────────────────────────────────┐
│  /server/services/chat_service.py                           │
│  - 保存消息到数据库                                          │
│  - 调用 langgraph_multi_agent                               │
└─────────────────────────────────────────────────────────────┘
      │
      ▼
┌─────────────────────────────────────────────────────────────┐
│  /server/services/langgraph_service/agent_service.py        │
│  - 创建 LLM 实例                                            │
│  - 创建多智能体 Swarm                                        │
│  - 执行对话                                                  │
│  - 通过 WebSocket 发送流式响应                               │
└─────────────────────────────────────────────────────────────┘
      │
      ▼
┌─────────────────────────────────────────────────────────────┐
│  /react/src/components/chat/Message/                        │
│  - 接收 WebSocket 消息                                       │
│  - 渲染 AI 响应                                              │
└─────────────────────────────────────────────────────────────┘
```

### 8.3 图像生成流程

```
用户请求生成图像
      │
      ▼
┌─────────────────────────────────────────────────────────────┐
│  聊天流程 → LangGraph Agent 决定使用图像生成工具             │
└─────────────────────────────────────────────────────────────┘
      │
      ▼
┌─────────────────────────────────────────────────────────────┐
│  /server/tools/generate_image_by_xxx.py                     │
│  - @tool 装饰器定义工具                                      │
│  - 调用对应的图像生成 API                                    │
└─────────────────────────────────────────────────────────────┘
      │
      ▼
┌─────────────────────────────────────────────────────────────┐
│  /server/tools/utils/image_generation_core.py               │
│  - 通用图像生成逻辑                                          │
│  - 处理不同 Provider (OpenAI, Replicate, etc.)              │
└─────────────────────────────────────────────────────────────┘
      │
      ▼
┌─────────────────────────────────────────────────────────────┐
│  返回图像 URL → WebSocket → 前端渲染                         │
└─────────────────────────────────────────────────────────────┘
```

---

## 9. 入职培训计划

### 9.1 整体时间线

```
┌─────────────────────────────────────────────────────────────┐
│                        第一周: 熟悉环境                       │
├─────────────────────────────────────────────────────────────┤
│ Day 1-2: 环境配置 + 项目运行                                 │
│ Day 3-4: 阅读核心代码 + 理解架构                             │
│ Day 5-7: 学习各自需要的技术栈                                │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│                        第二周: 动手实践                       │
├─────────────────────────────────────────────────────────────┤
│ Day 8-10: 完成第一个小任务                                   │
│ Day 11-12: Code Review + 反馈                               │
│ Day 13-14: 修改 + 合并代码                                  │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│                        第三周起: 正式开发                     │
├─────────────────────────────────────────────────────────────┤
│ 参与正式功能开发/测试                                        │
│ 每周团队同步会议                                             │
│ 持续学习和提升                                               │
└─────────────────────────────────────────────────────────────┘
```

### 9.2 每日安排示例

#### 第一天

| 时间 | 任务 | 负责人 |
|------|------|--------|
| 09:00-10:00 | 团队介绍 + 项目背景 | 全员 |
| 10:00-12:00 | 环境配置 | 各自进行 |
| 14:00-16:00 | 项目运行 + 问题解决 | 各自进行 |
| 16:00-17:00 | 问题汇总 + 解答 | 全员 |

#### 第二天

| 时间 | 任务 | 负责人 |
|------|------|--------|
| 09:00-12:00 | 阅读入口文件代码 | 各自进行 |
| 14:00-16:00 | 阅读核心流程代码 | 各自进行 |
| 16:00-17:00 | 架构理解分享 | 全员 |

### 9.3 第一个任务建议

#### 谭文海

**任务:** 添加一个新的图像生成工具

**步骤:**
1. 复制 `/server/tools/generate_image_by_gpt_image_1_jaaz.py`
2. 修改为新的 Provider (例如: Midjourney)
3. 在 `/server/services/tool_service.py` 中注册
4. 测试工具调用

**验收标准:**
- 工具能被 LangGraph Agent 正确调用
- 能返回生成的图像 URL

#### 王佳

**任务:** 修改首页 Canvas 列表的样式

**步骤:**
1. 阅读 `/react/src/components/home/CanvasList.tsx`
2. 修改卡片样式 (例如: 添加阴影、修改圆角)
3. 添加鼠标悬停效果
4. 测试响应式布局

**验收标准:**
- 样式修改生效
- 响应式布局正常
- 无控制台错误

#### 禹权

**任务:** 编写 API 测试用例

**步骤:**
1. 使用 Postman 测试所有 API 端点
2. 记录每个端点的请求/响应格式
3. 编写测试用例文档
4. 使用 pytest 编写自动化测试

**验收标准:**
- 覆盖所有主要 API 端点
- 测试用例文档完整
- 自动化测试可运行

---

## 10. 开发规范

### 10.1 Git 工作流

```bash
# 1. 创建功能分支
git checkout -b feature/your-feature-name

# 2. 开发 + 提交
git add .
git commit -m "feat: add new feature"

# 3. 推送分支
git push origin feature/your-feature-name

# 4. 创建 Pull Request
# 在 GitHub 上创建 PR，等待 Review

# 5. 合并后删除分支
git checkout main
git pull origin main
git branch -d feature/your-feature-name
```

### 10.2 提交规范

```
<type>(<scope>): <subject>

# type 类型:
# feat: 新功能
# fix: 修复 Bug
# docs: 文档更新
# style: 代码格式 (不影响功能)
# refactor: 重构
# test: 测试相关
# chore: 构建/工具相关

# 示例:
feat(canvas): add zoom control
fix(chat): resolve message ordering issue
docs(readme): update installation guide
```

### 10.3 代码规范

#### TypeScript/React

```typescript
// 1. 使用函数组件 + Hooks
const MyComponent: FC<Props> = ({ title }) => {
  const [state, setState] = useState(false)
  return <div>{title}</div>
}

// 2. Props 定义接口
interface MyComponentProps {
  title: string
  onClick?: () => void
}

// 3. 使用解构赋值
const { data, isLoading } = useQuery(...)

// 4. 事件处理函数命名
const handleClick = () => { ... }
const handleInputChange = (e: ChangeEvent<HTMLInputElement>) => { ... }
```

#### Python

```python
# 1. 类型注解
def process_message(message: str, user_id: int) -> dict:
    ...

# 2. 异步函数
async def fetch_data(url: str) -> dict:
    async with httpx.AsyncClient() as client:
        response = await client.get(url)
        return response.json()

# 3. 文档字符串
def generate_image(prompt: str, style: str = "auto") -> str:
    """
    Generate an image based on the prompt.

    Args:
        prompt: The image description
        style: Image style (auto, realistic, artistic)

    Returns:
        The URL of the generated image
    """
    ...
```

### 10.4 Code Review 清单

- [ ] 代码符合规范
- [ ] 有必要的注释
- [ ] 无明显 Bug
- [ ] 性能可接受
- [ ] 有对应的测试
- [ ] 文档已更新 (如需要)

---

## 11. 常见问题解答

### 11.1 环境问题

**Q: npm install 报错**

```bash
# 尝试使用 --force 参数
npm install --force

# 或清除缓存后重试
npm cache clean --force
npm install
```

**Q: Python 依赖安装失败**

```bash
# 使用国内镜像
pip install -r requirements.txt -i https://pypi.tuna.tsinghua.edu.cn/simple

# 或升级 pip
pip install --upgrade pip
```

**Q: 端口被占用**

```bash
# Windows
netstat -ano | findstr :57988
taskkill /PID <PID> /F

# macOS/Linux
lsof -i :57988
kill -9 <PID>
```

### 11.2 开发问题

**Q: 热更新不生效**

```bash
# 前端: 确保 Vite 服务运行
cd react && npm run dev

# 后端: 使用 --reload 参数
cd server && uvicorn main:socket_app --reload --port 57988
```

**Q: TypeScript 类型错误**

```bash
# 重新生成类型
cd react && npm run typecheck

# 检查 tsconfig.json 配置
```

**Q: WebSocket 连接失败**

```python
# 检查后端 Socket.IO 配置
sio = socketio.AsyncServer(
    async_mode='asgi',
    cors_allowed_origins='*'  # 开发环境允许所有来源
)
```

### 11.3 调试技巧

**前端调试:**

```typescript
// 使用 React DevTools
// Chrome 安装 React Developer Tools 扩展

// 使用 console.log
console.log('Debug:', data)

// 使用 debugger
debugger
```

**后端调试:**

```python
# 使用 print
print('Debug:', data)

# 使用 pdb
import pdb; pdb.set_trace()

# 使用 FastAPI 的自动文档
# 访问 http://localhost:57988/docs
```

---

## 12. 学习资源汇总

### 12.1 官方文档

| 技术 | 文档链接 |
|------|----------|
| React | https://react.dev/ |
| TypeScript | https://www.typescriptlang.org/docs/ |
| Vite | https://vitejs.dev/guide/ |
| TanStack Router | https://tanstack.com/router/latest/docs/ |
| TanStack Query | https://tanstack.com/query/latest/docs/ |
| Zustand | https://docs.pmnd.rs/zustand/ |
| TailwindCSS | https://tailwindcss.com/docs/ |
| FastAPI | https://fastapi.tiangolo.com/zh/ |
| LangChain | https://python.langchain.com/docs/ |
| LangGraph | https://langchain-ai.github.io/langgraph/ |
| Electron | https://www.electronjs.org/docs/ |

### 12.2 视频教程

| 主题 | 推荐资源 |
|------|----------|
| React 基础 | [React 官方教程](https://react.dev/learn) |
| TypeScript | [TypeScript 入门](https://www.typescriptlang.org/docs/handbook/) |
| FastAPI | [FastAPI 官方教程](https://fastapi.tiangolo.com/zh/tutorial/) |
| LangChain | [LangChain 官方教程](https://python.langchain.com/docs/tutorials/) |

### 12.3 内部资源

| 资源 | 位置 |
|------|------|
| 项目 README | `/README.md` |
| 本入职指南 | `/ONBOARDING_GUIDE.md` |
| API 文档 | http://localhost:57988/docs |
| 测试用例 | `/react/src/__tests/` 和 `/server/tests/` |

---

## 附录

### A. 快速命令参考

```bash
# 启动项目
npm run dev                    # 完整项目
cd react && npm run dev        # 仅前端
cd server && python main.py    # 仅后端

# 构建项目
npm run build:win              # Windows
npm run build:mac              # macOS
npm run build:linux            # Linux

# 测试
cd react && npm run test       # 前端测试
cd server && pytest            # 后端测试

# 代码检查
cd react && npm run lint       # ESLint
cd server && ruff check .      # Python lint
```

### B. 环境变量配置

```bash
# .env 文件示例
OPENAI_API_KEY=your-api-key
ANTHROPIC_API_KEY=your-api-key
REPLICATE_API_TOKEN=your-token
```

### C. 联系方式

如有问题，请联系:
- 技术问题: 提交 GitHub Issue
- 紧急问题: 团队群组

---

**文档版本:** 1.0.0
**最后更新:** 2026-01-19
**维护者:** Jaaz 团队
