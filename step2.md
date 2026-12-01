# 第 2 课 · 网关怎样同时做服务端和客户端

[第 1 课](step1.md) · [课程目录](README.md) · [下一课 · 等待与取消](step3.md)

上一课 curl 直连 9001。现在只把地址改成 8080，仍要得到同一份 JSON。网关先接住 curl 发来的 HTTP 请求，再发起一次自己的 HTTP 请求。叫谁“上游”取决于视角，这里一直从网关看，把生成回答的 9001 称为上游。

## 先把四个对象摆对位置

| relay 里的名字 | 谁交给谁 | 这次请求怎样用它 |
| --- | --- | --- |
| `r` 入站请求 | Go HTTP 服务端 → 网关 handler | 读 curl 发来的方法、路径、请求头和正文。 |
| `req` 出站请求 | 网关 handler → HTTP 客户端 | 目的主机换成 9001，使用刚才的请求方法、路径和正文字节。 |
| `resp` 上游响应 | 9001 → 网关的 HTTP 客户端 | 取状态码、正文类型，再读正文。 |
| `w` 响应写入器 | 网关 handler → curl | 设置头，提交状态码，写出从 resp 读到的字节。 |

以 curl 发来的 `{"prompt":"hello"}` 为例。入站的 r 表示「curl 要求 8080 处理」。网关要访问另一个服务，所以用 req 表示「8080 要求 9001 处理」。当 9001 回复时，网关自己先读到 resp；只有把它的状态和正文写进 w，curl 才能看到回复。这就是**转发**。在去程和回程各找一次「谁读、谁写」，四个名字就能对上了。

## 先在内存里做一次正文复制

Go 用 `io.Reader` 表示能顺序读出字节的值，用 `io.Writer` 表示能接收写入字节的值。接口按能调用的方法来约定能力。`io.Copy(dst, src)` 因此只需要知道从 src 读、往 dst 写。下面的两个对象全在内存里，不用启动服务。

把完整示例放在 `cmd/scratch/main.go`，在练习目录运行 `go run ./cmd/scratch`。同一个来源复制两次，预测目的地里会有几个 hello。

```go
package main

import (
	"fmt"
	"io"
	"strings"
)

func main() {
	src := strings.NewReader("hello")
	var dst strings.Builder
	n, err := io.Copy(&dst, src)
	fmt.Println(n, err, dst.String())
	n, err = io.Copy(&dst, src)
	fmt.Println(n, err, dst.String())
}
```

<details>
<summary>核对两次复制，再把 src、dst 换回网关里的名字</summary>

第一行是 `5 <nil> hello`，第二行是 `0 <nil> hello`。Copy 同时返回本次复制的字节数和错误。err 为 nil 表示这次成功。第一次读到了来源末尾，第二次从同一位置开始，已经没有字节可读。dst 仍保留之前写入的内容。

回程中 src 对应 `resp.Body`，dst 对应 `w`。去程也有同样的读取位置：如果网关先为打印日志读光 `r.Body`，再把同一个 reader 交给出站请求，9001 就读不到原先的 JSON 了。

</details>

## 写一次转发

新建 `cmd/gateway/main.go`，把下面的完整骨架存进去。Go 调用 relay 时提供 w，程序执行到 `resp, err := client.Do(req)` 才拿到上游响应。`:=` 左边两个名字分别接收响应和错误。Go 函数可以把错误作为一个返回值交给调用者。`if err != nil` 表示这一步出了错，分支中的 return 会提前结束这次 relay。创建 req 成功只说明请求对象准备好了，真正访问 9001 的动作发生在 Do。

出站地址由固定目标和 `RequestURI()` 拼成。比如入站地址末尾是 `/v1/chat/completions?slow=1`，问号前是路径，后面是名为 slow、值为 1 的查询参数。换成 9001 时会保留这两部分。创建 req 时还会传入 `r.Context()`。它随本次入站请求而来，调用方离开时能通知正在进行的出站请求。下一课会亲手触发这个通知。

读骨架时先从 `func relay` 开始。文件顶部的 `const` 给固定不变的目标和路径起名。`&http.Client{…}` 创建一个客户端并取它的地址，花括号里按「字段名: 值」填写配置。你先把 client 理解成「负责发请求的对象」就能跟完这一课，成功转发一次后再回看 CheckRedirect。

```go
package main

import (
	"log"
	"net/http"
)

const target = "http://127.0.0.1:9001"
const path = "/v1/chat/completions"

var client = &http.Client{
	CheckRedirect: func(req *http.Request, via []*http.Request) error {
		return http.ErrUseLastResponse
	},
}

func relay(w http.ResponseWriter, r *http.Request) {
	req, err := http.NewRequestWithContext(r.Context(), r.Method, target+r.URL.RequestURI(), r.Body)
	if err != nil {
		log.Printf("构造上游请求: %v", err)
		http.Error(w, "invalid upstream request", http.StatusInternalServerError)
		return
	}
	req.Header.Set("Content-Type", r.Header.Get("Content-Type"))
	resp, err := client.Do(req)
	if err != nil {
		log.Printf("连接上游: %v", err)
		http.Error(w, "upstream unavailable", http.StatusBadGateway)
		return
	}
	defer resp.Body.Close()
	// 完成回程练习时，用你的三步处理替换下面的 501。
	http.Error(w, "relay response not implemented", http.StatusNotImplemented)
}

func main() {
	http.HandleFunc("POST "+path, relay)
	log.Fatal(http.ListenAndServe("127.0.0.1:8080", nil))
}
```

A 保持第一课的上游运行。B 在练习目录执行 `go run ./cmd/gateway`，C 发一条请求。

```sh
gw=http://127.0.0.1:8080/v1/chat/completions
curl -i -H 'Content-Type: application/json' -d '{"prompt":"hello"}' "$gw"
```

预期 A 打印“收到”，curl 却收到网关写的 501。此时你已经把请求送到了 9001，练习只剩回程。`defer resp.Body.Close()` 的意思是「先登记关闭操作，等这次 relay 即将返回再执行」。如果现在就关闭，下一步复制时就没法读取正文。因此取得 resp 后安排清理，下面仍可继续读它。

**动手补回程。** 在 import 列表加入 `"io"`，把写 501 的那一行换成下面三个动作。顺序会影响 curl 看到的结果。

1. 从 `resp.Header` 取 Content-Type，设到 `w.Header()`。读用 `Get`，写用 `Set`。
2. 调用 `w.WriteHeader`，把 `resp.StatusCode` 交给 curl。第一次写正文时 Go 会默认提交 200，所以这里要先写上游给出的状态码。
3. 用 `io.Copy(目的地, 来源)` 把 `resp.Body` 写到 w。它返回字节数和错误，用 `_` 忽略字节数。若正文中途读取失败，此时响应状态已经选定。只记日志后正常返回，会让网络层把残缺的正文当作一次正常结束的传输。记录原始错误，再用 `panic(http.ErrAbortHandler)` 通知 Go HTTP 服务中止这次传输。服务仍然可以处理下一条请求。

<details>
<summary>完成后展开，核对替换 501 的三步</summary>

```go
w.Header().Set("Content-Type", resp.Header.Get("Content-Type"))
w.WriteHeader(resp.StatusCode)
if _, err := io.Copy(w, resp.Body); err != nil {
	log.Printf("复制上游响应: %v", err)
	panic(http.ErrAbortHandler)
}
```

`Do` 收到响应头后就可以返回，正文由 `io.Copy` 接着读。第四课会让你观察 `Do` 已经成功、`io.Copy` 却因超时而中断时，curl 给出什么退出码。`ErrAbortHandler` 是标准库为 handler 中止响应定义的专用值。[Go HTTP 文档](https://pkg.go.dev/net/http#ErrAbortHandler)

</details>

<details>
<summary>选读 · client 为什么放在函数外，CheckRedirect 什么时候执行？</summary>

一个 curl 请求结束后，下一次仍能用同一个 `http.Client`。它的底层传输器管理连接池，可以复用已有的 TCP 连接。`CheckRedirect: func(…) error { … }` 是把一个没有单独起名的函数放进配置字段。客户端遇到重定向响应时才调用它。这里返回标准库指定的值，让网关收到上游原来的重定向响应。练习里的 200 和 400 都不会触发这个回调。

</details>

## 不看代码，判断 400 和 502 出自哪里

保留上游。在 B 按 Ctrl-C，再运行 `go run ./cmd/gateway` 载入你刚补好的回程。C 依次发送下面两条请求。

```sh
gw=http://127.0.0.1:8080/v1/chat/completions
curl -i -H 'Content-Type: application/json' -d '{"prompt":"hello"}' "$gw"
curl -i -H 'Content-Type: application/json' -d '{' "$gw"
```

第三次在 A 按 Ctrl-C，再从 C 重发第一条。请记录三个状态码，给每一个标出“谁生成响应”和“A 有没有收到”。完成后在 A 重新启动上游。

<details>
<summary>核对三条路径</summary>

1. 合法 JSON 得到 200 和 `{"reply":"hello"}`。A 打印“收到”。响应来自上游，网关复制了正文。
2. 正文只有一个 `{`，解码失败，得到 400。A 仍打印“收到”。上游已经给出了有效的 HTTP 响应，`Do` 的 err 为 nil，网关靠 `w.WriteHeader(resp.StatusCode)` 保留 400。
3. 关闭上游后得到 502 和 `upstream unavailable`。A 没有进程可接连接，B 记录连接错误，网关在 `Do` 的错误分支生成响应。

再发两次正常请求，比较 A 日志中的远端端口。A 看到的是网关那一跳的客户端地址。相同端口与连接复用相符。是否复用还取决于连接当时是否可用。

</details>

**源码选读。** 在 new-api 的 `doRequest` 里寻找 `relayClient.Do(req)`。向上看，它取得客户端、浅拷贝后设置本次重定向策略，共享底层 transport。向下看，它在什么条件下才把错误交回调用者。[实际转发代码](../new-api/relay/channel/api_request.go)
