# 第 7 课 · 一个上游持续失败，另一个还能用

[第 6 课](step6.md) · [课程目录](README.md)

限流器回答“这个调用方还能发吗？”熔断器回答“这个上游现在还值得尝试吗？”今天启动 A、B 两个模型服务，让 A 连续失败，再亲眼看见一次请求在网关就被拒绝。为了辨认故障属于谁，用查询参数明确选择 A 或 B，每次请求最多访问一个上游。

**先想象自己在值班。** 节点 A 连续报错，如果每条新请求仍去等 A，调用方会一遍遍等到同样的失败。网关可以记住「A 刚失败过几次」，暂时停止尝试它，过一会儿只放一条请求去探测。这种根据近期结果暂停并恢复访问的机制叫**熔断**。本课由你手动选择节点；选 A 时即使被拒绝，网关也不会自动改发给 B。这样看日志就能判断某条请求到底有没有访问 A。

## 先准备可区分的两个上游

节点 A 在终端 A 的 9001，节点 B 在终端 D 的 9002，网关仍占用终端 B。

给上游添加 os 导入。用下面这段代码替换 main 里的 ListenAndServe 那行。

```go
address := os.Getenv("UPSTREAM_ADDR")
if address == "" {
	address = "127.0.0.1:9001"
}
log.Fatal(http.ListenAndServe(address, nil))
```

在 chat 的两行请求日志之后、解码之前插入故障开关。正常请求依旧走原来路径。

```go
if r.URL.Query().Get("fail") == "1" {
	http.Error(w, "simulated failure", 503)
	return
}
```

先后在两个终端启动 `go run ./cmd/upstream` 和 `UPSTREAM_ADDR=127.0.0.1:9002 go run ./cmd/upstream`。若原来的 A 还在运行，先按 Ctrl-C。A 对应 9001，新终端 D 对应 9002，统计请求次数时，只数含 `收到 POST` 的日志行。两个终端都从练习目录启动。

## 先手算同一个上游的六次调用

假设两个节点都健康，先只看 A。本课把传输错误和上游 5xx 都算作失败。连续两次失败，就暂停向该节点发请求五秒。冷却结束后让下一条真实请求试探一次。探测成功则恢复，探测失败则重新等五秒。B 有一份独立状态。

| 发给 A 的请求 | 出发前的状态 | 会到 A 吗 | 这次结果如何影响下一条 |
| --- | --- | --- | --- |
| 第一次，要求 A 返回 503 | 闭合，正常通行 | 会 | 记一次失败。 |
| 第二次，同样返回 503 | 闭合 | 会 | 连败达两次，打开熔断器，记下重试时刻。 |
| 第三次，立刻发正常请求 | 打开，冷却中 | 不会 | 网关自己返回 503，冷却时间照旧。 |
| 五秒过后，发正常请求 | 可以探测 | 会 | 成为唯一探测，通常称为半开状态。 |
| 探测还在等响应头时，又来一条 | 半开，已有探测 | 不会 | 网关直接返回 503，先等现有探测结果。 |
| 探测已收到 200 后，再来一条 | 再次闭合 | 会 | 按普通请求处理。 |

这里的“闭合、打开、半开”描述网关是否准许访问该节点。闭合时请求能过去；打开时网关拦住请求；半开时只准一个探测过去。五秒到期只是获得试一次的资格，没有新请求就不会自动向上游发送任何东西。当前规则按**取得响应头的结果**计数。上游给了 400 也意味着它成功应答，会清零连败。流在收到 200 后中断则发生在这次判定之后。

## 先给一个节点记账，再看完整熔断器

最小的问题是「上一次成功之后，连续失败了几次」。先不考虑时间或多个请求同时到达。把下面的完整程序放入 `cmd/scratch/main.go`。在练习目录执行 `go run ./cmd/scratch` 前，先算一遍四次更新后分别会打印几。

```go
package main

import "fmt"

type node struct {
	failures int
}

func (n *node) record(status int) {
	if status >= 500 {
		n.failures++
		return
	}
	n.failures = 0
}

func main() {
	var a node
	for _, status := range []int{503, 200, 503, 503} {
		a.record(status)
		fmt.Println(a.failures)
	}
}
```

输出是 1、0、1、2。中间的 200 结束了第一段连败。`n.failures++` 把字段加一。`func (n *node) record` 把 record 定义成 node 指针的**方法**；括号里的 n 叫接收者。调用 `a.record(503)` 时，Go 可对这个变量自动取地址，所以方法改到同一个 a。回想起步页的 `setPrompt(&msg, …)`，现在只是把「要修改哪个对象」写到了方法名前面。再声明一个 `var b node`，只对 a 调用 record，b 的 failures 会一直是初始的 0。正式版本的 A、B 就各持有一份这样的状态。

## 在哪一层能看见这些结果

第 6 课的 `http.Handler` 面向入站请求，收到 w 和 r，可以直接给 curl 写响应。这里要包住代理的出站动作。Go 用 `http.RoundTripper` 接口表示“一次请求换一份上游响应”，它要求类型提供 `RoundTrip(*http.Request) (*http.Response, error)`。能连通且上游回 503 时，结果是 resp 里有 503、err 为 nil。如果连接被拒绝或等响应头超时，才会走传输错误分支。[标准库接口约定](https://pkg.go.dev/net/http#RoundTripper)

把刚才的 failures 放进真正的出站流程后，还要回答「现在能发吗」和「这次回来后该怎么记」。第一次读代码，先沿着下面这条**没有并发**的路径走一遍。

| A 上发生的事 | failures | retryAt（最早何时可再试） | 下一次到达时做什么 |
| --- | --- | --- | --- |
| 刚启动 | 0 | 零值，还没设置 | 调用 base 去 A。 |
| 12:00:00 第一次收到 503 | 1 | 仍是零值 | 仍然去 A。 |
| 12:00:01 再收到 503 | 2 | 12:00:06 | 在此之前直接返回 errOpen。 |
| 12:00:06 以后来了探测，收到 200 | 0 | 清回零值 | 允许下一条普通请求。 |

现在新建完整文件 `cmd/gateway/breaker.go`。方法里的 `b` 指当前被选中节点的熔断器，`base` 是真正访问网络的传输器。读代码时从中间的 `b.base.RoundTrip(r)` 切开：上面决定这一次是否出发，下面根据结果更新状态。被直接拒绝时没有内层传输器接手，这层还负责关闭请求体。并发相关的 mu、probing 和 generation 先保留，跑完主线再细读。

<details>
<summary>展开并保存完整的 breaker.go</summary>

```go
package main

import (
	"context"
	"errors"
	"log"
	"net/http"
	"sync"
	"time"
)

var errOpen = errors.New("upstream circuit open")

type breaker struct {
	base       http.RoundTripper
	mu         sync.Mutex
	failures   int
	retryAt    time.Time
	probing    bool
	generation uint64
}

func (b *breaker) RoundTrip(r *http.Request) (*http.Response, error) {
	b.mu.Lock()
	if b.probing || time.Now().Before(b.retryAt) {
		b.mu.Unlock()
		if r.Body != nil {
			r.Body.Close()
		}
		return nil, errOpen
	}
	probe := !b.retryAt.IsZero()
	if probe {
		b.probing = true
	}
	generation := b.generation
	b.mu.Unlock()

	resp, err := b.base.RoundTrip(r)

	b.mu.Lock()
	defer b.mu.Unlock()
	if generation != b.generation {
		log.Printf("忽略 %s 的旧结果：请求属于第 %d 轮，当前第 %d 轮", r.URL.Host, generation, b.generation)
		return resp, err
	}
	b.probing = false
	if errors.Is(r.Context().Err(), context.Canceled) {
		return resp, err
	}
	if err == nil && resp.StatusCode < 500 {
		b.failures = 0
		b.retryAt = time.Time{}
		return resp, nil
	}
	b.failures++
	if probe || b.failures >= 2 {
		b.retryAt = time.Now().Add(5 * time.Second)
		b.generation++
	}
	return resp, err
}
```

</details>

第一次读完代码，先圈出「不访问网络就返回 errOpen」「真正调用 base」「连续失败后设置 retryAt」三处。这三处就足以解释下面的串行实验。为什么在出发前记下 generation、在结果返回时再核对它，可以留到[并发进阶](step7-concurrency.md)用重叠请求观察。

## 接回网关并观察

在 proxyFor 中把 `Transport: transport,` 替换为 `Transport: &breaker{base: transport},`。同一个 Transport 字段为什么能换一种值？Go 根据方法签名判断一个类型能否满足接口。`*breaker` 提供了 RoundTripper 要求的 RoundTrip 方法，因此代理可以调用它。它自己又把原来的 transport 存在 base 中，决定放行时才调用 base 去访问网络。

在 ErrorHandler 中记录日志后增加以下分支，让本地熔断的 503 有独立的正文。

```go
if errors.Is(err, errOpen) {
	http.Error(w, "circuit open", http.StatusServiceUnavailable)
	return
}
```

在 main 中用下面代码替换单个 proxy 的创建。保留 key 的读取和检查。为了连续观察熔断，这一轮把路由注册改成 `http.Handle("POST "+path, authenticate(key, route))`。实验结束后把 limit(route) 放回原位。

```go
a := proxyFor("127.0.0.1:9001")
b := proxyFor("127.0.0.1:9002")
route := http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
	if r.URL.Query().Get("node") == "b" {
		b.ServeHTTP(w, r)
		return
	}
	a.ServeHTTP(w, r)
})
```

`proxyFor` 每次创建一个新的 breaker，所以 A 和 B 各有一把锁、一组失败次数和一个探测位置。`cmd/gateway/main.go` 和 `breaker.go` 属于同一个包，启动时按目录运行，两个文件会一起编译。在网关终端执行 `GATEWAY_KEY=local-demo go run ./cmd/gateway`（先停掉旧网关）。

在 C 的 zsh 定义一次命令。`chat ''` 表示没有查询参数，`chat 'node=b'` 手动选 9002，默认选 9001。连续执行前四次，保持在五秒冷却窗口内。

```sh
chat() {
  curl -sSN -w ' [HTTP %{http_code}]\n' -H 'Content-Type: application/json' -H 'Authorization: Bearer local-demo' \
    -d '{"prompt":"hello"}' "http://127.0.0.1:8080/v1/chat/completions?$1"
}
chat 'fail=1'
chat 'fail=1'
chat ''
chat 'node=b'
sleep 6
chat ''
chat ''
```

<details>
<summary>区分两个 503，再找出哪个请求让 A 恢复</summary>

| 顺序 | curl 看到的正文和状态 | 哪个终端新增“收到” |
| --- | --- | --- |
| 1、2 | `simulated failure`，503 | A 两次，第二次触发熔断。 |
| 3 | `circuit open`，503 | 两个上游都没有。此次拒绝发生在网关。 |
| 4 | hello，200 | D 一次，B 节点仍然健康。 |
| 5、6 | hello，200 | A 两次，先是冷却后的探测，再是恢复后的正常请求。 |

</details>

**独立练习。** 再发两次 `chat 'fail=1'` 打开 A。等六秒，把下一次探测也设成 `fail=1`，再立刻发普通请求。只看 curl 的 503 怎样区分这两次？记录正文，再看 A 是否只增加了一条“收到”。失败探测会重新开启五秒冷却。

现在已经可以解释前三个 503 各出自哪里。第一次阅读可以直接接回限流器，完成下面的综合练习。想观察旧结果和探测请求实际重叠时，请打开[并发进阶实验](step7-concurrency.md)。

## 结课时把七课接在一起

把 main 中路由恢复为 `http.Handle("POST "+path, authenticate(key, limit(route)))`，重启网关清空旧状态。C 发一次 `chat 'node=b&stream=1'`，再快速发两次 `chat 'node=b'`。本课的 chat 已带 `-N`，可以看到三条事件陆续出现，最后再看到状态码。

<details>
<summary>从一次流式调用解释整条路径</summary>

第一条带正确 key，通过鉴权、占本窗口第一个名额，route 选择 B 节点。B 节点的熔断器放行出站请求，代理发往 9002 时已经去掉调用方的 Authorization。约第一秒取得 200 响应头，熔断器记为成功。代理把正文逐条送回 curl，第三秒流结束。第二条占最后一个名额，仍到 9002，第三条在同一十秒窗口内得到 429，两个上游都没有新记录。

如果客户端在第一条事件后退出，取消沿出站请求传给 9002。已经交给 curl 的 200 和入口处已经占用的名额都保留。若再启动一个网关进程，它会各自从零创建窗口和两个节点的熔断状态。

</details>

若两次请求的表现与预期不同，先核对 main 中的注册顺序，再看每个 proxy 是否创建了自己的 breaker。[结课代码对照](reference.md)

**源码选读。** 最后回到 new-api，分别找 `ShouldDisableChannel` 的判断条件、`DisableChannel` 更新渠道状态的位置，以及 `SelectChannelForRequest` 的入口。五秒冷却和单次探测属于本课的练习规则，阅读真实项目时应沿这三个函数确认实际策略。[渠道停用与启用](../new-api/service/channel.go) · [渠道选择](../new-api/service/channel_select.go)
