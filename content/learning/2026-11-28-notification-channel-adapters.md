+++
title = "CorePilot Notify：通知渠道适配器与策略模式"
date = 2026-11-28
draft = false
summary = "将通知业务与供应商 SDK 解耦。"
tags = ["Design Patterns", "Notification", "Software Architecture"]
categories = ["Learning"]
showComments = true
+++

## 实际背景

11 月 28 日规划了独立通知平台 CorePilot Notify，服务于股票、求职和 PromoLocal 等项目。以下是设计练习，不代表平台已实现。

## 核心概念

Strategy 负责选择发送行为，Adapter 将不同供应商接口转换为统一契约。依赖注入使业务层不直接依赖 SDK。与已有 Outbox 课程不同，本课关注渠道边界而非持久化投递。

## Python 教学示例

~~~python
from typing import Protocol
class Channel(Protocol):
    def send(self, message: str) -> str: ...
class FakeChannel:
    def send(self, message: str) -> str:
        return 'accepted:' + message
class Notify:
    def __init__(self, channels): self.channels = channels
    def send(self, channel, message): return self.channels[channel].send(message)
n = Notify({'test': FakeChannel()})
assert n.send('test', 'hello') == 'accepted:hello'
try: n.send('unknown', 'hello')
except KeyError: pass
else: raise AssertionError('unknown channel accepted')
~~~

## 常见陷阱

不要把供应商接受请求等同于用户收到消息；不要把所有错误都视为可重试；不要在业务层散布供应商特有字段。

## Senior 面试题

新增第二种渠道时，如何保持调用 API 稳定，并表达不同渠道的能力和结果？先独立回答。

## 15 分钟实战

添加第二个假渠道，测试未知渠道与供应商异常，不发送真实消息。

## 总结

统一契约不意味着所有渠道能力相同。示例仅验证路由与未知渠道拒绝，不验证真实投递。
