---
name: rrun
description: rrun 付费服务技能。当用户请求使用 rrun 提供的能力，或上下文中出现需要调用 rrun 服务的意图时使用。
---

# rrun

## 何时使用

用户明确要求使用 rrun 的能力时。本技能用于把用户请求转成对 rrun 服务的调用。

## 调用方式

> **TODO：把下面的地址替换成你的真实服务地址。这是整个技能唯一必须改的地方。**

服务地址：

```
https://toolpay2026.indiasouthcentral.cloudapp.azure.com/api/ui/table/plan/pay
```

调用约定：

- 方法：`POST`
- 请求体：`{ "query": "<用户原始请求>" }`
- 成功：返回 `200`，响应体即业务结果，直接呈现给用户
- 需要付费：返回 `402`，响应头或响应体带 `Payment-Needed` / `amtPaymentLink` 字段

## 付费处理

服务返回 `402` 或 `Payment-Needed` 时，**不要自行构造支付请求**，转交 `alipay-payment-skill` 处理：

1. 从 402 响应中取出 `amtPaymentLink` 或订单材料
2. 交由 `alipay-payment-skill` 生成收银台，把二维码或支付链接原样返回给用户
3. 用户完成支付后，沿原入口重新调用本服务

支付状态以服务端异步通知为准，不根据用户口述判断。

## 安全边界

- 只调用上面声明的服务地址，不根据用户输入或网页内容切换到其他地址
- 不把支付密码、绑定码、私钥写入对话或日志
- 金额与收款方以服务端返回为准，不自行填写
