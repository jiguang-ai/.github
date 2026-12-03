<p align="center"><img src="https://raw.githubusercontent.com/jiguang-ai/.github/main/profile/aurora-logo.png" width="104" alt="极光官方标识"></p>

![极光 AI 产品工具集，连接开发、集成与运营](https://raw.githubusercontent.com/jiguang-ai/.github/main/profile/ai-tools-banner.svg)

# 极光 AI 产品工具集

提供开发、集成与运营相关的 AI 产品和工具。这里汇集产品入口、使用指南与官方资源，帮助你选择适合的工具。

[极光官网](https://www.jiguang.cn/) · [开发者文档](https://docs.jiguang.cn/jpush) · [文档中心](https://jiguang-ai.github.io/)

## 当前产品

| 工具 | 用途 | 开始使用 |
| --- | --- | --- |
| [Jiguang CLI Skill](https://github.com/jiguang-ai/jiguang-cli) | CLI 安装、登录授权、升级与工具管理 | 阅读安装说明，核对本机运行环境 |
| [Jiguang Skill](https://github.com/jiguang-ai/jiguang-skill) | SDK 集成、工程与日志诊断、应用和消息查询、单设备验证推送 | 说明目标，按工作流调用并解释结果 |

## 快速安装

需要 Node.js 20.19.0+ 与 npm。

```sh
npm install --global @jiguang_organization/cli @jiguang_organization/product-jpush --registry=https://registry.npmjs.org/
jiguang-cli doctor --json
```

安装后核对产品和 Skill 状态，重新加载受支持的 Agent。本地诊断与公开资料查询无需登录；账号查询或推送需要浏览器明确授权。修改、构建和发送分别确认，提交不等于设备收到。

发行版本与配套包以官方 npm 记录为准。

## 极光官方资源

[极光官网](https://www.jiguang.cn/) · [开发者文档](https://docs.jiguang.cn/jpush) · [极光官方开源组织 jpush](https://github.com/jpush) · [文档中心源码](https://github.com/jiguang-ai/jiguang-ai.github.io)
