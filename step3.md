# 第 3 课 · 同一个五秒任务，谁可以让它提前结束

[第 2 课](step2.md) · [课程目录](README.md) · [下一课 · 流式响应](step4.md)

想象 Agent 页面已关闭，上游还要等五秒才会开始生成。网关要决定自己愿意等多久，也要知道调用方是否还需要结果。改变两边的等待时间，看看哪一端先退出。

## 先看一次取消信号，不连网也不等五秒

假设函数已经开始准备回复，调用方后来关掉了窗口。Go 用 **context** 把「这次工作的调用方还在等吗？最迟等到什么时候？」传给沿途的函数。同一进程里，一次请求可以派生自己的子 context。父对象取消，子对象也会收到通知。

读这个小程序需要认出三个动作。`ctx.Err()` 查看是否已经取消，以及取消的原因。`cancel()` 发出通知。`ctx.Done()` 给出一个 **channel（通道）**，一段代码可以在这里等另一处发来的信号。写成 `<-ctx.Done()` 才会等待。取消会关闭这个通道，等待者就能继续执行。

把下面的完整程序放进 `cmd/scratch/main.go`，运行 `go run ./cmd/scratch`。第一行打印时，谁发过通知？最后一行打印时呢？

```go
package main

import (
	"context"
	"fmt"
)

func main() {
	ctx, cancel := context.WithCancel(context.Background())
	fmt.Println(ctx.Err())
	cancel()
	<-ctx.Done()
	fmt.Println(ctx.Err())
}
```

输出依次是 `<nil>` 和 `context canceled`。`Background()` 提供一个没有截止时间的起点。`WithCancel` 返回两个东西：可以传下去的 ctx，以及调用一次就能发出取消通知的函数 cancel。调用 cancel 后，程序仍然执行了最后一行。试着把接收那行移到 cancel 之前。此时 main 会等自己尚未发出的通知，无法执行到 cancel；独立运行这份程序时可观察到 Go 的死锁报告。观察后恢复顺序。

## 从「睡五秒」变成「等两个事件中的一个」

若写 `time.Sleep(5 * time.Second)`，当前处理函数只能等足五秒。我们希望上游可以提前离开，因而让它同时等两件事。

| 上游等什么 | 为什么会就绪 | 就绪后想做什么 |
| --- | --- | --- |
| `<-time.After(5 * time.Second)` | 定时器到时，通道可以读出时间值。 | 继续生成正常响应。 |
| `<-r.Context().Done()` | 这次入站请求被取消，通道关闭。 | 停止准备这次回复。 |

Go 的 `select` 语句在这里等待任一分支可执行。两边都还没准备好，它就停在这里等。如果多个分支同时就绪，代码的先后顺序不保证优先级。[Go 对 select 的定义](https://go.dev/ref/spec#Select_statements)

## 让上游可以观察取消

在上游 chat 中，解码 JSON 后、设置响应头前插入以下片段，并导入 time。读取请求体后才开始等，便于观察客户端离开对本次请求的影响。

```go
if r.URL.Query().Get("slow") == "1" {
	select {
	case <-time.After(5 * time.Second):
		log.Print("等待结束，准备写响应")
	case <-r.Context().Done():
		log.Printf("上游提前结束: %v", r.Context().Err())
		return
	}
}
```

定时器先到时，程序走出 select，继续执行第一课的 JSON 响应。取消先到时，`return` 直接离开 chat。Context 提供通知，实际工作要在能中断的位置接收它。

## 给网关设定等待预算

**两秒从哪里来？** 上游的定时器表示完成工作需要多久。网关的截止时间表示调用方最多愿意等多久。它们在不同进程中计时。假设 curl 一直在线，下面是一次慢请求应有的顺序。

```text
约 0 秒   B 收到请求，给出站请求两秒预算 → A 开始等五秒
约 2 秒   B 的期限先到，放弃出站请求     → A 观察到对端离开，结束等待
          B 此时还没向 curl 写正文，可以回 504
```

在网关添加 context、errors、time 三个导入。在 relay 第一行创建派生 ctx，并把 NewRequestWithContext 的第一个参数由 r.Context() 改成 ctx。

```go
ctx, cancel := context.WithTimeout(r.Context(), 2*time.Second)
defer cancel()
```

用下面这段代码替换 `client.Do` 后原来的错误分支。

```go
if err != nil {
	log.Printf("上游请求结束: %v", err)
	if r.Context().Err() != nil {
		return
	}
	if errors.Is(err, context.DeadlineExceeded) {
		http.Error(w, "upstream timed out", 504)
		return
	}
	http.Error(w, "upstream unavailable", 502)
	return
}
```

每次进入 relay，`WithTimeout` 都从入站 context 派生一个新的 ctx，并返回一个 cancel 函数。传给 `NewRequestWithContext` 的 ctx 管这一趟出站请求，包括读取响应体。`defer cancel()` 让请求提前正常结束时也能及时释放相关资源。错误可能被 HTTP 客户端包装，因此这里用 `errors.Is` 判断原因。[WithTimeout 文档](https://pkg.go.dev/context#WithTimeout)

## 做三次调用，只改谁先结束等待

重启 A 和 B。C 运行下面三条，观察 curl 用时、B 的错误以及 A 是打印“等待结束”还是“上游提前结束”。`-w` 在请求结束时补印耗时。

```sh
gw='http://127.0.0.1:8080/v1/chat/completions?slow=1'
up='http://127.0.0.1:9001/v1/chat/completions?slow=1'
curl -i -w '\n%{time_total}s\n' -H 'Content-Type: application/json' -d '{"prompt":"wait"}' "$gw"
curl -i --max-time 0.5 -H 'Content-Type: application/json' -d '{"prompt":"wait"}' "$gw"
curl -i -w '\n%{time_total}s\n' -H 'Content-Type: application/json' -d '{"prompt":"wait"}' "$up"
```

<details>
<summary>核对三个时钟，以及取消怎样跨进程</summary>

| 本次最早发生的事 | curl 的结果 | 上游看到的事 |
| --- | --- | --- |
| 网关等了约 2 秒 | 网关仍能写回 504 | 出站请求被取消，A 的入站 context 收到取消通知，提前退出。 |
| curl 自己等了约 0.5 秒 | curl 超时退出，通常显示错误 28 | B 的入站请求取消 → 派生 ctx 取消 → Go 客户端终止出站请求 → A 提前退出。 |
| curl 直连上游并等了约 5 秒 | 200，收到 wait | 定时器先到，A 正常写回 JSON。 |

A 和 B 运行在不同进程，各有自己的 context。A 通过本机 HTTP 连接观察到对端取消。B 内存里的 Go 对象并没有传到 A。第一条能回 504，因为 A 在写响应头**之前**等待。若 B 已经提交了 200，之后在读正文时到期，错误就发生在上一课的 `io.Copy`。它会记录原因并中止本次传输。下一课可以实际看到 curl 如何报告这个结果。

</details>

**动手改一处。** 仅把 `WithTimeout(r.Context(), 2*time.Second)` 的父对象换为 `context.Background()`，重启 B，重复半秒的调用。先预测 A 会等约半秒、两秒还是五秒，再看它的日志时间。完成后还原并重启 B。

<details>
<summary>为什么这次会等约两秒</summary>

新 ctx 仍有两秒期限，但已经和 B 的入站请求脱离。curl 在半秒退出时，B 的出站请求还在等，A 随它一起等到 B 的期限到达。排查取消问题时，可以逐处看是谁创建 ctx、谁把它传给下一步、谁监听 Done。

</details>

**源码选读。** 在 new-api 的 `newRelayHTTPClient` 找到 `client.Timeout` 的配置条件。这里的 client 可被多次调用复用。本课在每次 relay 内创建了各自的 ctx。[HTTP 客户端配置](../new-api/service/http_client.go)
