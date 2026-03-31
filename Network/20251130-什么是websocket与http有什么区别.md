---
aliases:
  - "什么是WebSocket？与HTTP有什么区别？"
group: "网络协议"
subGroup: "应用层协议"
scope: "理论考题"
tags: []
level: "Mid"
status: "未驗證"
date: 2025-11-30
---

# 問題

> 什么是WebSocket？与HTTP有什么区别？

# 出題意圖

(待補充)

# 相似題目

- [[20251130-tcp和udp的区别分别适用于什么场景]]
- [[20251130-http和https的区别https的工作原理是什么]]

# 思路

## 核心困難

(待補充)

## 核心思路

(待補充)

## 整體思路

(待補充)

# 答案

## 什么是WebSocket

WebSocket是一种在单个TCP连接上进行**全双工通信**的协议，允许服务器主动向客户端推送数据。它在2011年成为国际标准（RFC 6455）。

## HTTP vs WebSocket

| 特性 | HTTP | WebSocket |
|------|------|-----------|
| **通信方式** | 请求-响应（单向） | 全双工（双向） |
| **连接** | 短连接（HTTP/1.0）或长连接（HTTP/1.1） | 持久连接 |
| **服务器推送** | 不支持（需要轮询） | 原生支持 |
| **协议标识** | `http://` 或 `https://` | `ws://` 或 `wss://` |
| **头部开销** | 每次请求都有完整HTTP头（较大） | 首次握手后仅2-10字节 |
| **状态** | 无状态 | 有状态 |
| **适用场景** | 普通网页、API请求 | 实时通信、推送 |
| **实时性** | 差（需要轮询） | 优秀（实时双向通信） |

## HTTP的实时通信方案的局限性

### 1. 短轮询（Short Polling）

```
客户端                        服务器
  │──① 请求: 有新消息吗?──────>│
  │<─② 响应: 没有──────────────│
  │                            │
  │ (等待3秒)                  │
  │                            │
  │──③ 请求: 有新消息吗?──────>│
  │<─④ 响应: 没有──────────────│
  │                            │
  │ (等待3秒)                  │
  │                            │
  │──⑤ 请求: 有新消息吗?──────>│
  │<─⑥ 响应: 有! [新消息]──────│
```

**缺点：**
- 大量无效请求
- 延迟高（取决于轮询间隔）
- 服务器压力大

### 2. 长轮询（Long Polling）

```
客户端                        服务器
  │──① 请求: 有新消息吗?──────>│
  │                            │ (等待新消息)
  │                            │ (有新消息了!)
  │<─② 响应: 有! [新消息]──────│
  │                            │
  │──③ 立即发起新请求──────────>│
  │                            │ (继续等待)
```

**缺点：**
- 仍然需要频繁建立HTTP连接
- 服务器需要维持大量挂起的连接
- 消息顺序性问题

### 3. Server-Sent Events (SSE)

```
客户端                        服务器
  │──① 请求: GET /events─────>│
  │<─② 保持连接打开───────────│
  │<─③ data: 消息1─────────────│
  │<─④ data: 消息2─────────────│
  │<─⑤ data: 消息3─────────────│
```

**特点：**
- 服务器→客户端单向推送
- 基于HTTP
- 自动重连

**缺点：**
- 只能服务器向客户端推送（单向）
- 不支持二进制数据

## WebSocket工作原理

### 1. WebSocket握手过程

#### 第一步：客户端发起HTTP Upgrade请求

```http
GET /chat HTTP/1.1
Host: example.com
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==
Sec-WebSocket-Version: 13
Origin: http://example.com
```

**关键字段：**
- `Upgrade: websocket`：请求升级协议
- `Connection: Upgrade`：升级连接
- `Sec-WebSocket-Key`：随机字符串，用于验证
- `Sec-WebSocket-Version`：WebSocket版本号

#### 第二步：服务器响应

```http
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
```

**关键字段：**
- `101 Switching Protocols`：协议切换成功
- `Sec-WebSocket-Accept`：基于客户端的Key生成的验证值

#### 第三步：建立WebSocket连接

```
HTTP协议 ──────> WebSocket协议
(握手成功后，HTTP协议完成使命，后续通信使用WebSocket协议)
```

### 2. 数据帧格式

WebSocket使用帧（Frame）传输数据：

```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-------+-+-------------+-------------------------------+
|F|R|R|R| opcode|M| Payload len |    Extended payload length    |
|I|S|S|S|  (4)  |A|     (7)     |             (16/64)           |
|N|V|V|V|       |S|             |   (if payload len==126/127)   |
| |1|2|3|       |K|             |                               |
+-+-+-+-+-------+-+-------------+ - - - - - - - - - - - - - - - +
|     Extended payload length continued, if payload len == 127  |
+ - - - - - - - - - - - - - - - +-------------------------------+
|                               | Masking-key, if MASK set to 1 |
+-------------------------------+-------------------------------+
| Masking-key (continued)       |          Payload Data         |
+-------------------------------- - - - - - - - - - - - - - - - +
:                     Payload Data continued ...                :
+ - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - +
|                     Payload Data continued ...                |
+---------------------------------------------------------------+
```

**opcode（操作码）：**
- `0x0`：继续帧
- `0x1`：文本帧
- `0x2`：二进制帧
- `0x8`：连接关闭
- `0x9`：Ping
- `0xA`：Pong

### 3. 心跳机制

```
客户端                        服务器
  │                            │
  │ (每30秒)                   │
  │───── Ping ───────────────>│
  │<──── Pong ─────────────────│
  │                            │
```

**作用：**
- 保持连接活跃
- 检测连接是否断开
- 防止代理服务器超时关闭连接

## WebSocket API使用

### 客户端（JavaScript）

```javascript
// 创建WebSocket连接
const ws = new WebSocket('ws://localhost:8080/chat');

// 监听连接打开
ws.onopen = function(event) {
    console.log('连接已建立');
    ws.send('Hello Server!');
};

// 监听接收消息
ws.onmessage = function(event) {
    console.log('收到消息:', event.data);
};

// 监听错误
ws.onerror = function(error) {
    console.error('WebSocket错误:', error);
};

// 监听连接关闭
ws.onclose = function(event) {
    console.log('连接已关闭', event.code, event.reason);
};

// 发送消息
ws.send('Hello');
ws.send(JSON.stringify({ type: 'chat', message: 'Hi' }));

// 关闭连接
ws.close();
```

### 服务器端（Java - Spring Boot）

```java
@Configuration
@EnableWebSocket
public class WebSocketConfig implements WebSocketConfigurer {
    @Override
    public void registerWebSocketHandlers(WebSocketHandlerRegistry registry) {
        registry.addHandler(new ChatHandler(), "/chat")
                .setAllowedOrigins("*");
    }
}

public class ChatHandler extends TextWebSocketHandler {

    // 连接建立
    @Override
    public void afterConnectionEstablished(WebSocketSession session) {
        System.out.println("连接建立: " + session.getId());
    }

    // 接收消息
    @Override
    protected void handleTextMessage(WebSocketSession session,
                                      TextMessage message) {
        String payload = message.getPayload();
        System.out.println("收到消息: " + payload);

        // 发送消息
        session.sendMessage(new TextMessage("收到: " + payload));
    }

    // 连接关闭
    @Override
    public void afterConnectionClosed(WebSocketSession session,
                                       CloseStatus status) {
        System.out.println("连接关闭: " + session.getId());
    }
}
```

### 服务器端（Node.js - ws库）

```javascript
const WebSocket = require('ws');

const wss = new WebSocket.Server({ port: 8080 });

wss.on('connection', function connection(ws) {
    console.log('客户端已连接');

    // 接收消息
    ws.on('message', function message(data) {
        console.log('收到消息:', data);

        // 发送消息
        ws.send('收到: ' + data);

        // 广播给所有客户端
        wss.clients.forEach(function each(client) {
            if (client.readyState === WebSocket.OPEN) {
                client.send(data);
            }
        });
    });

    // 连接关闭
    ws.on('close', function close() {
        console.log('客户端已断开');
    });
});
```

## WebSocket应用场景

### 1. 实时聊天应用

```
用户A ──> WebSocket ──> 服务器 ──> WebSocket ──> 用户B
     <──   实时推送   <──      <──   实时推送   <──
```

- 微信网页版
- Slack
- Discord

### 2. 实时通知推送

- 订单状态更新
- 系统消息通知
- 社交媒体通知

### 3. 实时协作

- Google Docs多人协作
- 在线白板
- 代码协同编辑（VS Code Live Share）

### 4. 实时数据展示

- 股票行情
- 体育比赛实时比分
- 监控大屏

### 5. 在线游戏

- 多人在线游戏
- 实时对战

### 6. 物联网（IoT）

- 实时设备状态监控
- 传感器数据推送

## WebSocket vs HTTP 选择指南

```
                  需要实时双向通信?
                         │
            ┌────────────┴────────────┐
            │                         │
          是 ↓                       否 ↓
     ┌───────────┐              ┌──────────┐
     │ WebSocket │              │   HTTP   │
     └───────────┘              └──────────┘

     适用场景:                   适用场景:
     - 聊天应用                  - 普通网页
     - 实时推送                  - RESTful API
     - 在线游戏                  - 文件下载
     - 协同编辑                  - 表单提交
```

## WebSocket的优缺点

### 优点

1. **实时性强**：毫秒级延迟
2. **双向通信**：客户端和服务器都可主动发送
3. **开销小**：握手后每帧仅2-10字节头部
4. **性能高**：减少HTTP请求次数
5. **支持二进制**：可传输音视频等

### 缺点

1. **兼容性**：老旧浏览器不支持（IE10+）
2. **复杂性**：需要处理连接管理、心跳、重连等
3. **负载均衡**：需要支持WebSocket的负载均衡器
4. **防火墙**：某些企业防火墙可能阻止WebSocket

## WebSocket安全性

### 1. 使用WSS（WebSocket Secure）

```javascript
const ws = new WebSocket('wss://example.com/chat');
```

- 类似HTTPS，基于TLS加密
- 防止中间人攻击

### 2. 认证和授权

```javascript
// 在握手时传递token
const ws = new WebSocket('ws://localhost:8080/chat?token=xxx');

// 或在连接建立后验证
ws.onopen = function() {
    ws.send(JSON.stringify({ type: 'auth', token: 'xxx' }));
};
```

### 3. 消息验证

- 验证消息来源
- 防止XSS和注入攻击
- 限制消息大小和频率

## 实际应用案例

**微信网页版：**
- 使用WebSocket实现实时聊天
- 收发消息、接收通知

**股票交易平台：**
- 实时推送行情数据
- 毫秒级延迟

**在线客服系统：**
- 客服与用户实时对话
- 消息送达确认

**协同编辑工具：**
- 多人实时编辑同一文档
- 实时同步光标位置和修改内容

# 衍生問題

- (待補充)
