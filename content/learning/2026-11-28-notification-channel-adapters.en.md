+++
title = "CorePilot Notify: Channel Adapters and the Strategy Pattern"
date = 2026-11-28
draft = false
summary = "Decouple notification logic from provider SDKs."
tags = ["Design Patterns", "Notification", "Software Architecture"]
categories = ["Learning"]
showComments = true
+++

## Context

On November 28, CorePilot Notify was planned as a standalone notification platform for several projects. This is a design exercise, not a claim of implementation.

## Core concepts

Strategy selects a behavior; Adapter translates provider interfaces into a common contract. Dependency injection keeps business logic independent of SDKs. Unlike the earlier Outbox lessons, this lesson focuses on channel boundaries rather than durable delivery.

## Python example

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

## Common pitfalls

Do not equate provider acceptance with delivery; do not retry every error; keep provider-specific fields out of business logic.

## Senior interview question

How would you add a channel without changing the client API while representing channel-specific capabilities and outcomes? Answer independently first.

## 15-minute exercise

Add a second fake channel and test unknown channels and provider errors without sending real messages.

## Summary

A common contract does not imply identical capabilities. The example verifies routing and rejection of unknown channels only.
