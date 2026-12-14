---
layout: page
title: "OCaptcha 工程专题：授权自动化的基础设施"
description: "从出网资源、算力分层到统一控制平面，解释授权自动化基础设施的架构与选型。"
permalink: /series/ocaptcha-infrastructure/
---

> 这组文章不讨论绕过，而是讨论授权自动化真正需要的三层基础设施：出网、算力与控制平面。

## 为什么这组文章重要

验证码任务只是业务的最后一公里。真正决定系统能否持续运行的，是：

1. 任务从哪个地区、哪种网络出口发出；
2. 浏览器 Worker、推理节点和公网入口如何分工；
3. 任务、资源、计费、日志和审计是否进入同一套控制平面。

OCaptcha 的产品体系把这些能力放在一个账号、钱包、控制台和工单体系下：Cloud、Enterprise、Lab、IP Network、Compute Network 与 Developer Program。

## 三篇工程文章

<div class="article-grid three">
  <a class="article-card" href="{{ '/articles/egress-infrastructure-selection/' | relative_url }}">
    <span class="article-index">出网 01</span>
    <h2>住宅、ISP 与数据中心代理怎么选</h2>
    <p>从身份稳定性、地区覆盖、会话长度、风控上下文和成本模型选择出口。</p>
    <span class="article-link">开始阅读 →</span>
  </a>

  <a class="article-card" href="{{ '/articles/compute-network-architecture/' | relative_url }}">
    <span class="article-index">算力 02</span>
    <h2>浏览器 Worker、VPS、GPU 与高防节点</h2>
    <p>拆解接入层、编排层、执行层和推理层的职责与容量规划。</p>
    <span class="article-link">开始阅读 →</span>
  </a>

  <a class="article-card" href="{{ '/articles/unified-control-plane/' | relative_url }}">
    <span class="article-index">控制面 03</span>
    <h2>验证码、代理 IP 与算力为什么要统一</h2>
    <p>任务、适配器、资源池、计费与可观测性如何形成统一控制平面。</p>
    <span class="article-link">开始阅读 →</span>
  </a>
</div>

## 适合谁阅读

- 正在搭建浏览器 Worker 或代理网关的后端工程师；
- 需要管理 VPS、GPU、高防和回调入口的平台团队；
- 需要评估住宅、ISP、数据中心出口的自动化团队；
- 需要把任务成功率、P95、失败原因和成本统一核算的负责人。

## 内容边界

本专题公开出网类型、算力分层、控制平面和可观测性框架；不披露代理池构建、内部调度算法、私有适配器、核心评分模型或绕过第三方访问控制的实现。

---

*说明：本文讨论授权范围内的自动化基础设施与工程选型；具体产品能力、价格、资源库存和合规要求以 OCaptcha 官方页面和合同为准。*
