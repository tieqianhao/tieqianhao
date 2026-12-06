# 余星乐 · 网络空间安全

四川大学网络空间安全专业 2028 届本科在读。求职方向：**渗透测试 / 安全服务 / 安全研发**，对游戏安全与内容安全方向有持续积累。

四条主线，全部开源、全部可当场复现：

## 二进制漏洞利用

- **[pwn-labs](https://github.com/tieqianhao/pwn-labs)** — 四个可复现的 x86-64 利用实验室：ret2text / ret2libc / UAF / tcache poisoning。全部在 Docker 标定的 Ubuntu 20.04 / glibc 2.31 环境中实测拿到 shell，`docker build` + `run_tests.sh` 一键 4 passed；文档含 glibc 2.23 经典手法在新版失效的实测分析。

## Web 安全

- **[portswigger-notes](https://github.com/tieqianhao/portswigger-notes)** — PortSwigger Web Security Academy 学习笔记，30+ 实验逐篇记录原理与 payload。
- **[cve-labs](https://github.com/tieqianhao/cve-labs)** — 经典 CVE 复现实战实验室：Shiro-550 / Log4Shell / Fastjson / Spring4Shell 四个校招高频漏洞，每个含 Docker 靶标、手写利用脚本（payload 构造逻辑有单元测试）、原理逐层拆解、修复对比与 WAF/日志检测规则。
- **[flask-vuln-lab](https://github.com/tieqianhao/flask-vuln-lab)** — Web 安全课程靶场：Flask 用户管理系统，从 21 个漏洞到完全修复的完整攻防对照。

## AI 与内容风控

- **[llm-vuln-eval](https://github.com/tieqianhao/llm-vuln-eval)** — LLM 漏洞检测可复现评测：用真实 LLM API 在 NIST Juliet 基准上做提示词工程对照，复现三篇论文方法（函数级二分类、反标签泄漏、函数对一致性分析），实测发现裸提示词存在多数类偏置、思维链显著提升区分能力。零依赖、缓存固化、一条命令复现。
- **[aigc-forensics](https://github.com/tieqianhao/aigc-forensics)** — 多信号融合的 AIGC 图像取证检测器：免训练、可解释，15 个测试样本判定完全分离，提供 CLI / JSON / Web 三种用法。
- **[raven](https://github.com/tieqianhao/raven)** — 游戏 / 二次元社区黑产内容风控：对抗性归一化 + 字符级模型 + 分级处置。
- **[FUSED](https://github.com/tieqianhao/FUSED)** — ICME 2026 论文复现：SparseViT 取证分支，用于 AI 图像修复检测。

## 安全工程与情报

- **[vuln-daily](https://github.com/tieqianhao/vuln-daily)** — 全自动漏洞情报日报：每日聚合 CISA KEV / NVD / GitHub Advisory，去重后按游戏引擎与内容安全组件关注列表过滤，GitHub Actions 定时生成并自动提交，无需任何密钥。
- **[pentest-report-generator](https://github.com/tieqianhao/pentest-report-generator)** — 渗透测试报告生成器：一份 Markdown 渲染出企业级 HTML/DOCX/PDF 交付件（封面、目录、风险徽章、证据块），`example/` 附完整真实报告样例。
- **[mini-vulnscan](https://github.com/tieqianhao/mini-vulnscan)** — 零依赖 Web 漏洞扫描器（纯标准库）：同源爬虫 + 指纹 + SQLi 报错/布尔双探针 + 反射 XSS + 目录爆破 + 安全头检查，MD/HTML 报告输出；`example/` 附对真实靶场的实测报告。
- **[sec-interview-bank](https://github.com/tieqianhao/sec-interview-bank)** — 安全岗位面试题库（300 题，持续更新）：按渗透 / 安服应急 / 安全研发 / 游戏安全四大方向分类，每题含答案、追问链与踩坑点，CI 校验格式与题数，附关键词检索工具。

## 一条完整的能力链条

以下五个项目不是零散练习，而是从「发现漏洞 → 验证利用 → 交付报告 → 沉淀面试 → 探索前沿」的一条完整安全工程链条，每一个都可独立运行、当场复现：

```
  cve-labs          复现真实漏洞，搞懂「为什么能打、怎么验证、怎么修、怎么防」
     ↓
  mini-vulnscan     把手工验证变成自动化发现能力
     ↓
  pentest-report-generator  把发现与证据收敛成企业级交付件
     ↓
  sec-interview-bank        把整套方法论沉淀为可复述的面试知识
     ↓
  llm-vuln-eval     向前沿探索：LLM 能否替代人做漏洞检测，实测其边界
```

## 联系

邮箱：2180572500@qq.com ｜ 求职方向：渗透测试 / 安全服务 / 安全研发实习
