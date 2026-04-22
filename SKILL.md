---
name: github-skill-analyzer
description: "分析 GitHub 上的 Skills、插件、工具项目，帮助用户快速理解它是什么、怎么用、产出什么、适不适合自己。当用户提供 GitHub URL 并想了解该项目/技能/Skill 的功能、用法、产出和适用性时使用。也适用于用户想评估某个开源工具或 AI Skill 是否值得安装和使用时触发。"
---

# GitHub Skill / 工具分析器

分析 GitHub 上的 Skills、插件、工具项目，生成可视化 HTML 评估报告，帮助快速判断是否适合自己。

## 工作流程

### Phase 1: 信息采集

当用户提供 GitHub URL 后，按以下顺序采集信息：

1. **获取仓库主页**：使用 `WebFetch` 抓取 GitHub 仓库页面
2. **获取 README**：尝试获取 `https://raw.githubusercontent.com/{owner}/{repo}/{branch}/README.md`
3. **获取关键配置文件**（按需）：
   - `package.json`（Node.js 项目）
   - `pyproject.toml` / `setup.py` / `requirements.txt`（Python 项目）
   - `SKILL.md` / `skill.yaml` / `skill.json`（如果是 Skill 项目）
   - `Makefile` / `Dockerfile` / `docker-compose.yml`
   - `.env.example` / `config.example.*`
4. **获取目录结构**：从仓库页面提取文件树结构

> **注意**：如果 WebFetch 失败，尝试用 `curl` 命令获取 raw 内容。如果某个文件不存在，跳过即可。

### Phase 2: 深度分析

基于采集到的信息，从以下 **6 个维度** 进行分析：

#### 2.1 是什么（What）
- 项目名称、一句话描述
- 项目类型（AI Skill / CLI 工具 / API 服务 / 库 / 框架 / 模板等）
- 核心功能列表（3-5 个关键功能）
- 技术栈（语言、框架、依赖）
- 项目活跃度（Stars、Forks、最近更新时间）

#### 2.2 怎么用（How）
- 安装方式（包管理器 / 克隆 / Docker 等）
- 配置要求（环境变量、API Key、前置条件）
- 基本使用步骤（3-5 步）
- 常用命令 / API 接口
- 配置选项说明

#### 2.3 产出什么（Output）
- 运行后的输出类型（文件 / 服务 / API 响应 / 报告等）
- 输出示例（如果有）
- 输出格式和位置
- 是否支持自定义输出

#### 2.4 适不适合（Fit）
基于以下因素给出综合评分（1-10 分）：

| 评估维度 | 权重 | 说明 |
|---------|------|------|
| 易用性 | 25% | 安装配置是否简单，文档是否清晰 |
| 功能匹配度 | 30% | 是否解决用户的实际需求 |
| 维护活跃度 | 15% | 最近更新频率、Issue 响应速度 |
| 代码质量 | 15% | 是否有测试、CI/CD、代码规范 |
| 社区生态 | 15% | Stars、Contributors、文档完善度 |

#### 2.5 风险提示（Risks）
- 安全风险（是否需要敏感权限、未审计的依赖）
- 兼容性风险（系统要求、版本限制）
- 维护风险（是否已停止维护、作者是否活跃）
- 学习成本（上手难度）

#### 2.6 替代方案（Alternatives）
- 列出 2-3 个同类工具/Skill
- 简要对比优劣势

### Phase 3: 生成报告

#### 3.1 对话中快速概览

在对话中先用简洁的格式输出核心结论（约 300-500 字），包含：
- 📦 **项目一句话总结**
- ⭐ **综合评分**：X/10
- ✅ **推荐理由**（2-3 条）
- ⚠️ **注意事项**（2-3 条）
- 🎯 **适合人群**：一句话描述

#### 3.2 生成 HTML 可视化报告

使用下方 **HTML 报告模板** 生成完整的可视化评估报告，保存为 `.html` 文件到用户 workspace。

**报告文件命名规则**：`skill-report-{项目名}-{日期}.html`

---

## HTML 报告模板

生成 HTML 文件时，使用以下模板结构。将分析结果填入对应位置。

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Skill 评估报告 - {{PROJECT_NAME}}</title>
    <style>
        :root {
            --primary: #6366f1;
            --primary-light: #818cf8;
            --primary-bg: #eef2ff;
            --success: #10b981;
            --success-bg: #ecfdf5;
            --warning: #f59e0b;
            --warning-bg: #fffbeb;
            --danger: #ef4444;
            --danger-bg: #fef2f2;
            --gray-50: #f9fafb;
            --gray-100: #f3f4f6;
            --gray-200: #e5e7eb;
            --gray-300: #d1d5db;
            --gray-500: #6b7280;
            --gray-700: #374151;
            --gray-900: #111827;
        }

        * { margin: 0; padding: 0; box-sizing: border-box; }

        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', sans-serif;
            background: var(--gray-50);
            color: var(--gray-900);
            line-height: 1.6;
        }

        .container { max-width: 960px; margin: 0 auto; padding: 24px 20px; }

        /* Header */
        .report-header {
            background: linear-gradient(135deg, var(--primary) 0%, #8b5cf6 100%);
            color: white;
            border-radius: 16px;
            padding: 40px;
            margin-bottom: 24px;
            position: relative;
            overflow: hidden;
        }
        .report-header::before {
            content: '';
            position: absolute;
            top: -50%;
            right: -20%;
            width: 400px;
            height: 400px;
            background: rgba(255,255,255,0.1);
            border-radius: 50%;
        }
        .report-header h1 { font-size: 28px; margin-bottom: 8px; position: relative; }
        .report-header .subtitle { opacity: 0.9; font-size: 16px; position: relative; }
        .report-header .meta { margin-top: 16px; font-size: 13px; opacity: 0.8; position: relative; }
        .report-header .meta a { color: white; text-decoration: underline; }

        /* Score Card */
        .score-section { display: flex; gap: 16px; margin-bottom: 24px; flex-wrap: wrap; }
        .score-card {
            flex: 1;
            min-width: 200px;
            background: white;
            border-radius: 12px;
            padding: 24px;
            box-shadow: 0 1px 3px rgba(0,0,0,0.08);
            text-align: center;
        }
        .score-card .score-number {
            font-size: 48px;
            font-weight: 800;
            background: linear-gradient(135deg, var(--primary), #8b5cf6);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }
        .score-card .score-label { color: var(--gray-500); font-size: 14px; margin-top: 4px; }
        .score-badge {
            display: inline-block;
            padding: 4px 12px;
            border-radius: 20px;
            font-size: 13px;
            font-weight: 600;
            margin-top: 8px;
        }
        .score-badge.high { background: var(--success-bg); color: var(--success); }
        .score-badge.medium { background: var(--warning-bg); color: var(--warning); }
        .score-badge.low { background: var(--danger-bg); color: var(--danger); }

        /* Section Cards */
        .section-card {
            background: white;
            border-radius: 12px;
            padding: 28px;
            margin-bottom: 16px;
            box-shadow: 0 1px 3px rgba(0,0,0,0.08);
        }
        .section-card h2 {
            font-size: 20px;
            margin-bottom: 16px;
            padding-bottom: 12px;
            border-bottom: 2px solid var(--gray-100);
            display: flex;
            align-items: center;
            gap: 8px;
        }
        .section-card h2 .icon { font-size: 22px; }

        /* Tags */
        .tag-list { display: flex; flex-wrap: wrap; gap: 8px; margin-top: 8px; }
        .tag {
            display: inline-block;
            padding: 4px 12px;
            border-radius: 6px;
            font-size: 13px;
            font-weight: 500;
        }
        .tag-tech { background: #ede9fe; color: #7c3aed; }
        .tag-type { background: var(--primary-bg); color: var(--primary); }
        .tag-feature { background: #dbeafe; color: #2563eb; }

        /* Feature List */
        .feature-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(280px, 1fr)); gap: 12px; margin-top: 12px; }
        .feature-item {
            background: var(--gray-50);
            border-radius: 8px;
            padding: 16px;
            border-left: 3px solid var(--primary);
        }
        .feature-item h4 { font-size: 14px; color: var(--gray-700); margin-bottom: 4px; }
        .feature-item p { font-size: 13px; color: var(--gray-500); }

        /* Steps */
        .steps { margin-top: 12px; }
        .step {
            display: flex;
            gap: 16px;
            padding: 12px 0;
            border-bottom: 1px solid var(--gray-100);
        }
        .step:last-child { border-bottom: none; }
        .step-number {
            flex-shrink: 0;
            width: 32px;
            height: 32px;
            background: var(--primary-bg);
            color: var(--primary);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 700;
            font-size: 14px;
        }
        .step-content h4 { font-size: 15px; margin-bottom: 2px; }
        .step-content p { font-size: 13px; color: var(--gray-500); }
        .step-content code {
            background: var(--gray-100);
            padding: 2px 6px;
            border-radius: 4px;
            font-size: 13px;
            font-family: 'SF Mono', 'Fira Code', monospace;
        }

        /* Score Bars */
        .score-bars { margin-top: 12px; }
        .score-bar-item { margin-bottom: 14px; }
        .score-bar-item:last-child { margin-bottom: 0; }
        .score-bar-header { display: flex; justify-content: space-between; margin-bottom: 6px; }
        .score-bar-header span:first-child { font-size: 14px; font-weight: 500; }
        .score-bar-header span:last-child { font-size: 14px; color: var(--gray-500); }
        .score-bar-track {
            height: 8px;
            background: var(--gray-100);
            border-radius: 4px;
            overflow: hidden;
        }
        .score-bar-fill {
            height: 100%;
            border-radius: 4px;
            transition: width 0.6s ease;
        }
        .score-bar-fill.high { background: linear-gradient(90deg, var(--success), #34d399); }
        .score-bar-fill.medium { background: linear-gradient(90deg, var(--warning), #fbbf24); }
        .score-bar-fill.low { background: linear-gradient(90deg, var(--danger), #f87171); }

        /* Alert Boxes */
        .alert {
            padding: 14px 18px;
            border-radius: 8px;
            margin-bottom: 10px;
            font-size: 14px;
            display: flex;
            gap: 10px;
            align-items: flex-start;
        }
        .alert:last-child { margin-bottom: 0; }
        .alert-icon { flex-shrink: 0; font-size: 16px; margin-top: 1px; }
        .alert-warning { background: var(--warning-bg); color: #92400e; }
        .alert-danger { background: var(--danger-bg); color: #991b1b; }
        .alert-info { background: var(--primary-bg); color: #3730a3; }
        .alert-success { background: var(--success-bg); color: #065f46; }

        /* Comparison Table */
        .comparison-table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 12px;
            font-size: 14px;
        }
        .comparison-table th {
            text-align: left;
            padding: 10px 14px;
            background: var(--gray-50);
            font-weight: 600;
            border-bottom: 2px solid var(--gray-200);
        }
        .comparison-table td {
            padding: 10px 14px;
            border-bottom: 1px solid var(--gray-100);
        }
        .comparison-table tr:hover { background: var(--gray-50); }
        .comparison-table .highlight { background: var(--primary-bg); font-weight: 600; }

        /* Output Section */
        .output-example {
            background: #1e293b;
            color: #e2e8f0;
            border-radius: 8px;
            padding: 16px;
            font-family: 'SF Mono', 'Fira Code', monospace;
            font-size: 13px;
            margin-top: 12px;
            overflow-x: auto;
            white-space: pre-wrap;
        }

        /* Footer */
        .report-footer {
            text-align: center;
            color: var(--gray-500);
            font-size: 13px;
            padding: 24px 0;
            margin-top: 16px;
            border-top: 1px solid var(--gray-200);
        }

        /* Verdict */
        .verdict-box {
            border-radius: 12px;
            padding: 24px;
            margin-top: 12px;
        }
        .verdict-box.recommend { background: linear-gradient(135deg, #ecfdf5, #d1fae5); border: 1px solid #a7f3d0; }
        .verdict-box.caution { background: linear-gradient(135deg, #fffbeb, #fef3c7); border: 1px solid #fde68a; }
        .verdict-box.skip { background: linear-gradient(135deg, #fef2f2, #fecaca); border: 1px solid #fca5a5; }
        .verdict-box h3 { font-size: 18px; margin-bottom: 8px; }
        .verdict-box p { font-size: 14px; line-height: 1.7; }

        /* Responsive */
        @media (max-width: 640px) {
            .container { padding: 16px 12px; }
            .report-header { padding: 24px; }
            .report-header h1 { font-size: 22px; }
            .section-card { padding: 20px; }
            .score-section { flex-direction: column; }
            .feature-grid { grid-template-columns: 1fr; }
        }
    </style>
</head>
<body>
    <div class="container">

        <!-- Header -->
        <div class="report-header">
            <h1>{{PROJECT_NAME}}</h1>
            <div class="subtitle">{{ONE_LINE_DESCRIPTION}}</div>
            <div class="meta">
                仓库：<a href="{{GITHUB_URL}}" target="_blank">{{GITHUB_URL}}</a> &nbsp;|&nbsp;
                生成时间：{{GENERATE_DATE}} &nbsp;|&nbsp;
                Stars: {{STARS}} &nbsp;|&nbsp;
                最近更新：{{LAST_UPDATE}}
            </div>
        </div>

        <!-- Score Overview -->
        <div class="score-section">
            <div class="score-card">
                <div class="score-number">{{OVERALL_SCORE}}</div>
                <div class="score-label">综合评分</div>
                <span class="score-badge {{SCORE_LEVEL}}">{{SCORE_LABEL}}</span>
            </div>
            <div class="score-card">
                <div style="font-size: 36px; margin-bottom: 8px;">{{VERDICT_EMOJI}}</div>
                <div style="font-size: 18px; font-weight: 700;">{{VERDICT_TEXT}}</div>
                <div class="score-label">{{VERDICT_SUBTITLE}}</div>
            </div>
        </div>

        <!-- Section 1: 是什么 -->
        <div class="section-card">
            <h2><span class="icon">📦</span> 这是什么？</h2>
            <p>{{DETAILED_DESCRIPTION}}</p>
            <div style="margin-top: 16px;">
                <strong>项目类型：</strong>
                <div class="tag-list">
                    <span class="tag tag-type">{{PROJECT_TYPE}}</span>
                    {{TYPE_TAGS}}
                </div>
            </div>
            <div style="margin-top: 16px;">
                <strong>技术栈：</strong>
                <div class="tag-list">
                    {{TECH_TAGS}}
                </div>
            </div>
            <div style="margin-top: 16px;">
                <strong>核心功能：</strong>
                <div class="feature-grid">
                    {{FEATURE_ITEMS}}
                </div>
            </div>
        </div>

        <!-- Section 2: 怎么用 -->
        <div class="section-card">
            <h2><span class="icon">🛠️</span> 怎么用？</h2>

            <h3 style="font-size: 16px; margin-bottom: 8px; margin-top: 16px;">安装</h3>
            <div class="output-example">{{INSTALL_COMMAND}}</div>

            <h3 style="font-size: 16px; margin-bottom: 8px; margin-top: 20px;">前置条件</h3>
            <div class="tag-list">
                {{PREREQ_TAGS}}
            </div>

            <h3 style="font-size: 16px; margin-bottom: 8px; margin-top: 20px;">使用步骤</h3>
            <div class="steps">
                {{USAGE_STEPS}}
            </div>

            {{CONFIG_SECTION}}
        </div>

        <!-- Section 3: 产出什么 -->
        <div class="section-card">
            <h2><span class="icon">📤</span> 产出什么？</h2>
            <p>{{OUTPUT_DESCRIPTION}}</p>
            {{OUTPUT_EXAMPLE}}
            <div style="margin-top: 12px;">
                <strong>输出类型：</strong>
                <div class="tag-list">
                    {{OUTPUT_TAGS}}
                </div>
            </div>
        </div>

        <!-- Section 4: 适不适合 -->
        <div class="section-card">
            <h2><span class="icon">🎯</span> 适不适合你？</h2>

            <div class="score-bars">
                {{SCORE_BARS}}
            </div>

            <div class="verdict-box {{VERDICT_CLASS}}">
                <h3>{{VERDICT_TITLE}}</h3>
                <p>{{VERDICT_DETAIL}}</p>
            </div>

            <h3 style="font-size: 16px; margin: 20px 0 8px;">适合人群</h3>
            <div class="tag-list">
                {{AUDIENCE_TAGS}}
            </div>
        </div>

        <!-- Section 5: 风险提示 -->
        <div class="section-card">
            <h2><span class="icon">⚠️</span> 风险提示</h2>
            {{RISK_ALERTS}}
        </div>

        <!-- Section 6: 替代方案 -->
        <div class="section-card">
            <h2><span class="icon">🔄</span> 替代方案</h2>
            <table class="comparison-table">
                <thead>
                    <tr>
                        <th>工具</th>
                        <th>优势</th>
                        <th>劣势</th>
                    </tr>
                </thead>
                <tbody>
                    {{ALTERNATIVE_ROWS}}
                </tbody>
            </table>
        </div>

        <!-- Footer -->
        <div class="report-footer">
            本报告由 GitHub Skill Analyzer 自动生成 &nbsp;|&nbsp; 仅供参考，建议结合实际需求判断
        </div>
    </div>
</body>
</html>
```

## 模板变量说明

生成 HTML 时，将分析结果填入以下变量（替换 `{{变量名}}`）：

| 变量名 | 说明 | 示例值 |
|--------|------|--------|
| `PROJECT_NAME` | 项目名称 | `lark-skill-maker` |
| `ONE_LINE_DESCRIPTION` | 一句话描述 | `创建 lark-cli 的自定义 Skill` |
| `GITHUB_URL` | 仓库地址 | `https://github.com/xxx/yyy` |
| `GENERATE_DATE` | 报告生成日期 | `2026-04-22` |
| `STARS` | Star 数量 | `1.2k` |
| `LAST_UPDATE` | 最近更新时间 | `2026-03-15` |
| `OVERALL_SCORE` | 综合评分（1-10） | `8.5` |
| `SCORE_LEVEL` | `high` / `medium` / `low` | `high` |
| `SCORE_LABEL` | 评分标签 | `强烈推荐` / `值得尝试` / `谨慎考虑` |
| `VERDICT_EMOJI` | 结论 emoji | `👍` / `🤔` / `👎` |
| `VERDICT_TEXT` | 结论文字 | `推荐使用` |
| `VERDICT_SUBTITLE` | 结论副标题 | `功能完善，文档清晰` |
| `DETAILED_DESCRIPTION` | 详细描述（2-3 句） | |
| `PROJECT_TYPE` | 项目类型 | `AI Skill` |
| `TYPE_TAGS` | 类型标签 HTML | `<span class="tag tag-type">CLI 工具</span>` |
| `TECH_TAGS` | 技术栈标签 HTML | `<span class="tag tag-tech">Python</span>` |
| `FEATURE_ITEMS` | 功能卡片 HTML | 见下方示例 |
| `INSTALL_COMMAND` | 安装命令 | `npm install xxx` |
| `PREREQ_TAGS` | 前置条件标签 HTML | |
| `USAGE_STEPS` | 使用步骤 HTML | 见下方示例 |
| `CONFIG_SECTION` | 配置说明（可选） | |
| `OUTPUT_DESCRIPTION` | 输出描述 | |
| `OUTPUT_EXAMPLE` | 输出示例（可选） | |
| `OUTPUT_TAGS` | 输出类型标签 HTML | |
| `SCORE_BARS` | 评分条 HTML | 见下方示例 |
| `VERDICT_CLASS` | `recommend` / `caution` / `skip` | |
| `VERDICT_TITLE` | 结论标题 | |
| `VERDICT_DETAIL` | 结论详细说明 | |
| `AUDIENCE_TAGS` | 适合人群标签 HTML | |
| `RISK_ALERTS` | 风险提示 HTML | |
| `ALTERNATIVE_ROWS` | 替代方案表格行 HTML | |

### HTML 片段示例

**功能卡片（FEATURE_ITEMS）**：
```html
<div class="feature-item">
    <h4>功能名称</h4>
    <p>功能简要描述</p>
</div>
<div class="feature-item">
    <h4>功能名称</h4>
    <p>功能简要描述</p>
</div>
```

**使用步骤（USAGE_STEPS）**：
```html
<div class="step">
    <div class="step-number">1</div>
    <div class="step-content">
        <h4>步骤标题</h4>
        <p>步骤说明，可包含 <code>命令</code></p>
    </div>
</div>
```

**评分条（SCORE_BARS）**：
```html
<div class="score-bar-item">
    <div class="score-bar-header">
        <span>易用性</span>
        <span>8.5 / 10</span>
    </div>
    <div class="score-bar-track">
        <div class="score-bar-fill high" style="width: 85%"></div>
    </div>
</div>
```

**风险提示（RISK_ALERTS）**：
```html
<div class="alert alert-warning">
    <span class="alert-icon">⚠️</span>
    <span>风险描述内容</span>
</div>
```

**替代方案行（ALTERNATIVE_ROWS）**：
```html
<tr class="highlight">
    <td>当前项目</td>
    <td>优势1、优势2</td>
    <td>劣势1</td>
</tr>
<tr>
    <td>替代方案A</td>
    <td>优势1、优势2</td>
    <td>劣势1</td>
</tr>
```

## 注意事项

1. **信息不足时的处理**：如果某个仓库信息很少（如无 README），在报告中标注"信息有限"，基于已有信息给出尽可能的分析，并在风险提示中说明
2. **评分客观性**：评分应基于客观事实（Stars 数、更新频率、文档质量），避免主观臆断
3. **HTML 完整性**：生成的 HTML 必须是完整的、可直接在浏览器中打开的文件
4. **中文输出**：所有报告内容使用中文
5. **文件保存**：HTML 文件保存到 `/sessions/69e8dae3710b26659f5d3dcf/workspace/` 目录
