# Spec-Kit 学习指南：从入门到精通

> **适用场景**：使用 Claude Code 进行 AI 编程的新项目和存量项目开发

**创建日期**：2025-12-28
**适用人群**：使用 Claude Code 等 AI 编程工具的开发者

---

## 📚 目录

1. [什么是 Spec-Kit？](#1-什么是-spec-kit)
2. [核心概念理解](#2-核心概念理解)
3. [入门阶段：快速上手](#3-入门阶段快速上手)
4. [进阶阶段：深入理解](#4-进阶阶段深入理解)
5. [精通阶段：最佳实践](#5-精通阶段最佳实践)
6. [实战场景](#6-实战场景)
7. [常见问题与技巧](#7-常见问题与技巧)
8. [学习路线图](#8-学习路线图)

---

## 1. 什么是 Spec-Kit？

### 1.1 一句话概括

**Spec-Kit 是一个让你通过编写"需求说明书"来生成代码的工具包，而不是直接编写代码。**

### 1.2 核心理念：规范驱动开发（SDD）

传统开发流程：
```
需求文档 → 技术设计 → 编写代码 → 测试 → 部署
         ↑                    ↓
         └────── 不同步 ───────┘
```

Spec-Kit 的开发流程：
```
可执行的需求规范 → 生成代码 → 测试 → 部署
      ↑                       ↓
      └────── 始终同步 ────────┘
```

### 1.3 为什么要用 Spec-Kit？

#### 传统 AI 编程的问题
- ❌ 直接让 AI 写代码，缺乏结构化
- ❌ 需求变更时，代码和文档不同步
- ❌ 难以管理复杂项目
- ❌ 容易过度工程化

#### Spec-Kit 的优势
- ✅ 结构化的开发流程
- ✅ 规范和代码自动同步
- ✅ 适合团队协作
- ✅ 内置质量把控机制（Constitution 宪法）
- ✅ 支持并行探索不同技术方案

---

## 2. 核心概念理解

### 2.1 五大核心命令

| 命令 | 作用 | 阶段 | 类比 |
|------|------|------|------|
| `/speckit.constitution` | 制定项目"宪法"（开发原则） | 准备 | 定宪法 |
| `/speckit.specify` | 定义**要做什么**（功能需求） | 规范 | 写需求文档 |
| `/speckit.plan` | 定义**怎么做**（技术方案） | 设计 | 写技术方案 |
| `/speckit.tasks` | 拆解任务清单 | 计划 | 写开发任务 |
| `/speckit.implement` | 执行实现 | 实现 | 自动写代码 |

### 2.2 可选辅助命令

| 命令 | 作用 | 使用时机 |
|------|------|----------|
| `/speckit.clarify` | 澄清模糊需求 | 在 `/speckit.plan` 之前使用 |
| `/speckit.analyze` | 分析一致性和完整性 | 在 `/speckit.implement` 之前使用 |
| `/speckit.checklist` | 生成质量检查清单 | 验证需求质量时使用 |

### 2.3 核心概念

#### Constitution（宪法）
项目的**不可变原则**，定义开发的基本规则。

示例：
```markdown
- 所有功能必须先实现为独立库
- 必须采用测试驱动开发（TDD）
- 最多使用 3 个项目结构
- 优先使用框架原生功能，避免过度抽象
```

#### Specification（规范）
描述**要做什么和为什么**，不涉及技术实现。

示例：
```markdown
用户故事：作为一个用户，我希望能够创建相册，以便组织我的照片
验收标准：
- 用户可以创建新相册
- 相册可以按日期分组
- 相册可以通过拖拽重新排序
```

#### Plan（计划）
基于规范，定义**如何实现**的技术方案。

示例：
```markdown
技术栈：
- 前端：Vite + Vanilla JavaScript
- 数据库：SQLite
- 特性：不上传图片，仅存储元数据
```

#### Tasks（任务）
从计划中拆解出的**具体执行步骤**。

---

## 3. 入门阶段：快速上手

### 3.1 环境准备（10分钟）

#### 前置要求
- ✅ 安装 [uv](https://docs.astral.sh/uv/)（Python 包管理器）
- ✅ 安装 [Python 3.11+](https://www.python.org/downloads/)
- ✅ 安装 [Git](https://git-scm.com/downloads)
- ✅ 安装 [Claude Code](https://www.anthropic.com/claude-code) 或其他支持的 AI 编程工具

#### 安装 Spec-Kit

**方案一：持久化安装（推荐）**
```bash
uv tool install specify-cli --from git+https://github.com/github/spec-kit.git
```

**方案二：临时使用**
```bash
uvx --from git+https://github.com/github/spec-kit.git specify init <项目名>
```

### 3.2 第一个项目：待办事项应用（30分钟）

#### 步骤 1：初始化项目

在终端中运行：
```bash
# 创建新项目
specify init todo-app --ai claude

# 或在当前目录初始化
specify init . --ai claude
```

#### 步骤 2：启动 Claude Code

```bash
cd todo-app
claude  # 或你使用的 AI 工具命令
```

确认你能看到 `/speckit.*` 系列命令。

#### 步骤 3：定义项目宪法

在 Claude Code 中输入：
```markdown
/speckit.constitution 这个项目遵循简单原则：使用最少的依赖，优先使用原生技术，采用测试驱动开发。代码必须简洁易读。
```

#### 步骤 4：创建功能规范

```markdown
/speckit.specify 创建一个简单的待办事项应用。用户可以添加任务、标记完成、删除任务。任务按创建时间排序。界面要简洁清晰。
```

这一步会：
- 自动创建功能分支（如 `001-todo-app`）
- 生成 `specs/001-todo-app/spec.md` 文件
- 包含用户故事和验收标准

#### 步骤 5：澄清需求（可选）

```markdown
/speckit.clarify 任务数据存储在哪里？是否需要持久化？
```

#### 步骤 6：制定技术方案

```markdown
/speckit.plan 使用 HTML + CSS + JavaScript 实现。数据存储在 localStorage。不使用任何框架，保持最简单。
```

#### 步骤 7：生成任务清单

```markdown
/speckit.tasks
```

#### 步骤 8：执行实现

```markdown
/speckit.implement
```

Claude Code 会自动：
- 创建必要的文件
- 编写代码
- 运行测试
- 处理错误

#### 步骤 9：测试应用

根据项目类型，运行相应的启动命令（Claude Code 会告诉你）。

---

## 4. 进阶阶段：深入理解

### 4.1 理解工作流的分离关注点

#### 关注点分离原则

```
阶段 1：WHAT & WHY (规范)
  ↓ 只关心业务需求，不谈技术
阶段 2：HOW (计划)
  ↓ 现在才选技术栈
阶段 3：EXECUTE (实现)
  ↓ AI 自动生成代码
```

**反面例子（错误）**：
```markdown
❌ /speckit.specify 用 React 和 TypeScript 创建一个待办应用
```
→ 在规范阶段不应该涉及技术栈

**正面例子（正确）**：
```markdown
✅ /speckit.specify 创建一个待办应用，用户可以管理任务
✅ /speckit.plan 使用 React 和 TypeScript 实现
```

### 4.2 理解 Constitution（宪法）的威力

#### 宪法的九大原则

基于 `memory/constitution.md` 模板，理解这些核心原则：

1. **Library-First（库优先）**：所有功能先实现为独立库
2. **CLI Interface（命令行接口）**：每个库必须提供 CLI 接口
3. **Test-First（测试优先）**：必须先写测试，后写实现
4. **Integration Testing（集成测试）**：优先使用真实环境而非 mock
5. **Observability（可观测性）**：所有功能通过文本接口可调试
6. **Versioning（版本管理）**：遵循语义化版本
7. **Simplicity（简单性）**：最多 3 个项目结构，避免过度设计
8. **Anti-Abstraction（反抽象）**：直接使用框架，不过度封装
9. **Integration-First（集成优先）**：优先真实数据库而非 mock

#### 定制你的宪法

根据项目特点定制：

**前端项目宪法示例**：
```markdown
/speckit.constitution
- 采用组件化开发，每个组件独立可测
- 优先使用 CSS 变量而非 CSS-in-JS
- 不使用状态管理库除非必要
- 所有 API 调用必须有错误处理
- 页面加载时间不超过 2 秒
```

**后端项目宪法示例**：
```markdown
/speckit.constitution
- 所有 API 必须有文档和版本控制
- 数据库操作必须有事务管理
- 日志记录采用结构化格式（JSON）
- 必须实现健康检查端点
- 错误响应必须包含错误码和说明
```

### 4.3 高级命令使用

#### `/speckit.clarify` 的最佳使用时机

**使用场景**：
- 需求模糊不清时
- 发现多个技术方案可选时
- 边界条件不明确时

**示例**：
```markdown
/speckit.clarify
- 用户权限如何管理？
- 数据同步策略是什么？
- 离线场景如何处理？
```

#### `/speckit.analyze` 的价值

在 `/speckit.implement` 之前运行，检查：
- 规范和计划的一致性
- 是否有遗漏的需求
- 技术方案是否覆盖所有用户故事

```markdown
/speckit.analyze
```

### 4.4 理解分支策略

Spec-Kit 使用基于 Git 分支的功能管理：

```
main (主分支)
  ├── 001-user-auth (用户认证功能)
  ├── 002-photo-albums (相册功能)
  └── 003-sharing (分享功能)
```

每个功能在独立分支开发，规范文件在 `specs/` 目录：
```
specs/
  ├── 001-user-auth/
  │   ├── spec.md
  │   ├── plan.md
  │   └── tasks.md
  ├── 002-photo-albums/
  │   ├── spec.md
  │   ├── plan.md
  │   └── tasks.md
```

**切换功能开发**：
```bash
git checkout 002-photo-albums
```
Spec-Kit 命令会自动识别当前分支对应的功能。

---

## 5. 精通阶段：最佳实践

### 5.1 需求规范编写技巧

#### 使用 Given-When-Then 格式

```markdown
验收场景：
1. **Given** 用户已登录且在相册页面
   **When** 用户点击"创建相册"按钮
   **Then** 显示相册创建表单，包含名称和描述字段

2. **Given** 相册创建表单已填写
   **When** 用户点击"保存"
   **Then** 相册被创建并显示在相册列表顶部
```

#### 标记需要澄清的部分

```markdown
- 用户可以 [NEEDS CLARIFICATION: 单次上传多少张照片？有无限制？]
- 照片 [NEEDS CLARIFICATION: 是否支持视频？]
```

#### 独立可测试的用户故事

每个用户故事应该：
- 独立于其他故事
- 可以单独实现和测试
- 提供独立的业务价值

```markdown
### 用户故事 1 - 创建相册 (Priority: P1)

用户可以创建新相册并设置名称。

**独立测试**：可以完全通过创建一个相册并验证它出现在列表中来测试。

**验收场景**：
1. Given 用户在首页，When 点击创建相册，Then 显示创建表单
2. Given 填写相册名称，When 点击保存，Then 相册出现在列表中
```

### 5.2 技术方案规划技巧

#### 分阶段实施

```markdown
### Phase -1: 预实施检查
- [ ] 复杂度合理？（≤3个项目结构）
- [ ] 没有过度抽象？
- [ ] 测试策略明确？

### Phase 0: 基础设施
- 项目结构搭建
- 依赖安装
- 开发环境配置

### Phase 1: 核心功能（MVP）
- 用户故事 1 实现
- 基础测试覆盖

### Phase 2: 扩展功能
- 用户故事 2-3 实现
- 完整测试覆盖
```

#### 记录技术决策

```markdown
### 技术选型理由

**选择 SQLite 而非 PostgreSQL**：
- 理由：本项目是单用户应用，不需要并发支持
- 宪法依据：简单性原则（Article VII）

**选择 Vanilla JS 而非 React**：
- 理由：功能简单，不需要复杂状态管理
- 宪法依据：反抽象原则（Article VIII）
```

### 5.3 并行探索技术方案

Spec-Kit 支持从同一规范生成多个技术实现：

```bash
# 方案 1：前端渲染
git checkout -b 001-todo-app-spa
/speckit.plan 使用 React SPA，客户端渲染

# 方案 2：服务端渲染
git checkout -b 001-todo-app-ssr
/speckit.plan 使用 Next.js，服务端渲染

# 方案 3：无框架
git checkout -b 001-todo-app-vanilla
/speckit.plan 纯 HTML/CSS/JS，无框架
```

然后对比：
- 性能
- 开发速度
- 维护成本
- 用户体验

### 5.4 质量把控流程

#### 规范阶段检查清单
```markdown
/speckit.checklist
```

验证：
- [ ] 所有 [NEEDS CLARIFICATION] 已解决
- [ ] 用户故事独立可测
- [ ] 验收标准明确可测量
- [ ] 边界情况已考虑

#### 计划阶段检查清单

运行分析：
```markdown
/speckit.analyze
```

验证：
- [ ] 技术方案覆盖所有用户故事
- [ ] 没有违反宪法原则
- [ ] 测试策略完整
- [ ] 依赖关系清晰

#### 实现阶段最佳实践

在 `/speckit.implement` 期间：
- 定期检查 Claude Code 的输出
- 验证测试先于实现（TDD）
- 运行自动化测试
- 检查浏览器控制台错误（前端项目）

---

## 6. 实战场景

### 6.1 新项目（Greenfield）

#### 场景：从零开始创建一个博客系统

**第 1 步：初始化**
```bash
specify init my-blog --ai claude
cd my-blog
claude
```

**第 2 步：定义宪法**
```markdown
/speckit.constitution
本博客系统遵循以下原则：
- 内容优先，界面简洁
- 支持 Markdown 写作
- 静态生成，SEO 友好
- 快速加载（< 2秒）
- 无需数据库，使用文件系统
```

**第 3 步：定义第一个功能**
```markdown
/speckit.specify
创建博客文章管理功能。用户可以：
- 创建新文章（Markdown 格式）
- 编辑现有文章
- 删除文章
- 预览文章（实时 Markdown 渲染）
- 发布和取消发布文章
```

**第 4 步：澄清需求**
```markdown
/speckit.clarify
- 文章存储在哪里？本地文件系统
- 是否需要分类和标签？需要
- 是否支持草稿？需要
- 图片如何处理？存储在 /images 目录
```

**第 5 步：技术方案**
```markdown
/speckit.plan
- 使用 Vite + Vue 3 构建
- Markdown 解析使用 marked.js
- 文章存储为 .md 文件在 /posts 目录
- 元数据（标题、日期、标签）放在文件的 YAML front matter
- 使用 Vite 的文件系统 API 读取文章
```

**第 6 步：执行**
```markdown
/speckit.tasks
/speckit.analyze
/speckit.implement
```

### 6.2 存量项目（Brownfield）

#### 场景：给现有项目添加新功能

**背景**：你有一个现有的电商网站，想添加"用户评论"功能。

**第 1 步：在现有项目中初始化 Spec-Kit**
```bash
cd existing-ecommerce-project
specify init . --ai claude --force
```

`--force` 会将 Spec-Kit 的配置合并到现有项目。

**第 2 步：理解现有架构**

在 Claude Code 中：
```markdown
请分析当前项目的架构和技术栈：
- 使用的框架和库
- 数据库类型
- API 设计模式
- 认证机制
```

**第 3 步：根据现有架构定制宪法**
```markdown
/speckit.constitution
本项目已有架构：
- 后端：Django + PostgreSQL
- 前端：React + Redux
- API：REST 风格

新功能必须：
- 遵循现有的 Django app 结构
- 使用现有的用户认证系统
- API 端点遵循 /api/v1/ 前缀
- 前端组件放在 src/components/ 目录
- 使用 Redux Toolkit 管理状态
```

**第 4 步：定义新功能规范**
```markdown
/speckit.specify
添加商品评论功能。用户可以：
- 对购买过的商品发表评论
- 评分（1-5星）
- 上传图片（最多3张）
- 编辑和删除自己的评论
- 查看其他用户的评论
- 评论需要审核后才能显示
```

**第 5 步：技术方案（整合现有系统）**
```markdown
/speckit.plan
**后端实现**：
- 创建 Django app: reviews
- 模型：Review (关联 User 和 Product)
- API 端点：
  - POST /api/v1/reviews/ （创建评论）
  - GET /api/v1/products/{id}/reviews/ （获取商品评论）
  - PUT /api/v1/reviews/{id}/ （更新评论）
  - DELETE /api/v1/reviews/{id}/ （删除评论）
- 使用现有的 JWT 认证

**前端实现**：
- 组件位置：src/components/Reviews/
  - ReviewList.jsx
  - ReviewForm.jsx
  - StarRating.jsx
- Redux：创建 reviewsSlice
- 集成到现有商品详情页
```

**第 6 步：执行**
```markdown
/speckit.tasks
/speckit.implement
```

Claude Code 会：
- 在现有项目结构中创建新文件
- 不破坏现有代码
- 遵循现有的代码风格

**第 7 步：集成测试**

测试新功能与现有系统的集成：
- 用户认证是否正常
- 数据库迁移是否成功
- API 是否与现有端点兼容
- 前端路由是否正常

### 6.3 复杂项目：多功能协作

#### 场景：团队开发一个项目管理系统

**团队分工**：
- Alice 负责用户认证（功能 001）
- Bob 负责项目管理（功能 002）
- Charlie 负责任务看板（功能 003）

**工作流程**：

**Alice 的工作流**：
```bash
git checkout -b 001-user-authentication
claude
```
```markdown
/speckit.specify 实现用户注册、登录、权限管理
/speckit.plan 使用 JWT + OAuth2.0
/speckit.tasks
/speckit.implement
```
完成后提交 PR：
```bash
git add .
git commit -m "feat: implement user authentication"
git push origin 001-user-authentication
# 创建 PR 到 main
```

**Bob 的工作流**（依赖 Alice 的认证）：
```bash
# 等待 Alice 的 PR 合并后
git checkout main
git pull
git checkout -b 002-project-management
```
```markdown
/speckit.specify 用户可以创建项目、邀请成员、设置权限
/speckit.plan 基于现有的认证系统，创建 Project 模型
/speckit.tasks
/speckit.implement
```

**Charlie 的工作流**（依赖 Bob 的项目）：
```bash
git checkout main
git pull
git checkout -b 003-task-board
```
```markdown
/speckit.specify 看板式任务管理，支持拖拽
/speckit.plan 使用 React Beautiful DnD，任务关联项目
/speckit.tasks
/speckit.implement
```

**宪法统一**：

所有功能遵循同一个 `memory/constitution.md`：
```markdown
# 项目管理系统宪法

## 核心原则
1. 所有功能必须先实现为独立模块
2. API 设计遵循 RESTful 规范
3. 必须有单元测试和集成测试
4. 日志记录必须结构化
5. 错误处理必须统一

## 技术约束
- 后端：FastAPI + PostgreSQL
- 前端：React + TypeScript
- 状态管理：Zustand
- UI 库：shadcn/ui
```

---

## 7. 常见问题与技巧

### 7.1 常见问题

#### Q1: 如何处理 Claude Code 生成的代码不符合预期？

**A**:
1. 检查 `/speckit.specify` 的需求是否清晰
2. 使用 `/speckit.clarify` 补充细节
3. 在 `/speckit.plan` 中明确技术约束
4. 更新 `memory/constitution.md` 添加质量标准

#### Q2: 如何在存量项目中使用 Spec-Kit 而不影响现有代码？

**A**:
1. 使用 `--force` 初始化：`specify init . --force`
2. 在宪法中明确现有架构约束
3. 新功能使用独立的分支和 specs 目录
4. 让 Claude Code 先分析现有项目结构

#### Q3: 如何处理跨功能依赖？

**A**:
```markdown
### 功能 002 依赖功能 001

在 /speckit.specify 中：
- 前置条件：用户认证功能（001）已完成
- 集成点：使用现有的 JWT 认证中间件

在 /speckit.plan 中：
- 导入 001 的 User 模型
- 使用 001 的 authMiddleware
```

#### Q4: Spec-Kit 生成的文件太多，如何管理？

**A**:
- 核心文件：`spec.md`, `plan.md`, `tasks.md`
- 辅助文件：`research.md`, `data-model.md`, `contracts/`
- 只有核心文件需要人工审查，其余由 AI 管理

#### Q5: 如何升级 Spec-Kit 到最新版本？

**A**:
```bash
uv tool install specify-cli --force --from git+https://github.com/github/spec-kit.git
```

### 7.2 高级技巧

#### 技巧 1: 使用研究命令深化技术方案

```markdown
在 /speckit.plan 后，让 Claude Code 深入研究：

我希望你针对实现计划中可能存在的技术不确定性进行研究。
特别关注：
- .NET Aspire 的最新最佳实践
- SignalR 的实时通信配置
- PostgreSQL 的性能优化

为每个不确定点创建并行研究任务，更新 research.md。
```

#### 技巧 2: 自定义模板

复制并修改 `templates/` 中的模板：
```bash
cp templates/spec-template.md templates/my-spec-template.md
# 根据团队需求自定义
```

#### 技巧 3: 使用环境变量控制功能分支

如果不使用 Git 分支：
```bash
export SPECIFY_FEATURE=001-user-auth
```

#### 技巧 4: 集成到 CI/CD

```yaml
# .github/workflows/spec-validation.yml
name: Validate Specifications

on:
  pull_request:
    paths:
      - 'specs/**'

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Install Spec-Kit
        run: uv tool install specify-cli --from git+https://github.com/github/spec-kit.git
      - name: Run validation
        run: |
          # 自定义验证脚本
          python scripts/validate-specs.py
```

#### 技巧 5: 规范审查检查清单

在团队中建立规范审查流程：

**规范审查 PR 检查清单**：
- [ ] 所有用户故事有明确的验收标准
- [ ] 没有未解决的 [NEEDS CLARIFICATION]
- [ ] 符合项目宪法
- [ ] 用户故事独立可测
- [ ] 边界情况已考虑

**计划审查 PR 检查清单**：
- [ ] 技术选型有合理理由
- [ ] 没有违反简单性原则（≤3个项目）
- [ ] 测试策略完整
- [ ] API 设计符合规范
- [ ] 数据模型合理

---

## 8. 学习路线图

### 初级（1-2周）

**目标**：掌握基础命令，能独立完成简单项目

**学习任务**：
- [ ] 完成环境安装
- [ ] 完成第一个待办事项项目（本文档示例）
- [ ] 理解五大核心命令的作用
- [ ] 阅读 [快速入门文档](./quickstart.md)
- [ ] 创建一个个人小项目（如笔记应用）

**检验标准**：
- 能独立使用 Spec-Kit 创建新项目
- 理解规范和计划的区别
- 能编写清晰的用户故事

### 中级（2-4周）

**目标**：深入理解工作流，能在存量项目中应用

**学习任务**：
- [ ] 深入阅读 [Spec-Driven Development 方法论](../spec-driven.md)
- [ ] 学习编写项目宪法
- [ ] 掌握 `/speckit.clarify` 和 `/speckit.analyze`
- [ ] 在一个现有项目中添加新功能
- [ ] 尝试并行探索不同技术方案

**检验标准**：
- 能根据项目特点定制宪法
- 能在复杂需求中使用 clarify 澄清问题
- 能将 Spec-Kit 整合到现有项目

### 高级（1-2个月）

**目标**：精通最佳实践，能指导团队使用

**学习任务**：
- [ ] 研究宪法九大原则的深层含义
- [ ] 在团队项目中推广 Spec-Kit
- [ ] 建立团队的规范和计划审查流程
- [ ] 定制适合团队的模板和工作流
- [ ] 探索 Spec-Kit 与 CI/CD 的集成

**检验标准**：
- 能设计复杂系统的多功能规范
- 能指导他人使用 Spec-Kit
- 能优化团队的开发流程
- 能处理跨功能依赖和并行开发

---

## 9. 推荐资源

### 官方文档
- [Spec-Kit GitHub 仓库](https://github.com/github/spec-kit)
- [完整方法论文档](../spec-driven.md)
- [快速入门指南](./quickstart.md)
- [升级指南](./upgrade.md)

### 视频资源
- [Spec-Kit 视频演示](https://www.youtube.com/watch?v=a9eR1xsfvHg&pp=0gcJCckJAYcqIYzv)

### 社区支持
- [GitHub Issues](https://github.com/github/spec-kit/issues) - 报告问题和请求功能
- [GitHub Discussions](https://github.com/github/spec-kit/discussions) - 社区讨论

---

## 10. 总结

### Spec-Kit 的核心价值

1. **结构化开发**：从混乱的"对话式编程"到清晰的"规范驱动开发"
2. **质量保证**：通过宪法和检查清单确保代码质量
3. **团队协作**：统一的规范语言，易于协作和审查
4. **灵活性**：支持新项目和存量项目，支持并行技术探索
5. **可维护性**：规范和代码同步，文档永不过时

### 下一步行动

1. **今天**：完成环境安装，运行第一个示例项目
2. **本周**：用 Spec-Kit 创建一个真实的小项目
3. **本月**：在工作项目中尝试添加一个新功能
4. **长期**：建立团队的 Spec-Kit 最佳实践

### 记住

> **Spec-Kit 不是用来替代思考的工具，而是用来组织思考的框架。**

你仍然需要：
- 深入理解业务需求
- 做出合理的技术决策
- 审查 AI 生成的代码
- 进行测试和优化

Spec-Kit 只是让这些工作更加**系统化、可追溯、可协作**。

---

**祝你学习愉快！🚀**

有问题？欢迎在 [GitHub Issues](https://github.com/github/spec-kit/issues) 提问。
