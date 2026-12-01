# 第 4 课 · 让第一个字先到达 Agent

[第 3 课](step3.md) · [课程目录](README.md) · [下一课 · 鉴权](step5.md)

如果上游要三秒才能写完「正在生成回答」，对话窗口能在第一秒先显示「正在」吗？可以。上游保持同一份 HTTP 响应打开，把正文分多次写出，调用方也一段一段地读，这就是本课的**流式响应**。两边还要约定怎样看出一条消息结束；这里采用 SSE（服务器发送事件）的文本格式。

## 先读一份只有两条事件的响应

假设模型在第一秒生成“正在”，第二秒生成“生成”。curl 会看到如下内容（省略普通响应头）。第二秒还需要再发一次 POST 吗？

```text
HTTP/1.1 200 OK
Content-Type: text/event-stream

data: 正在

data: 生成

```

只有最上面一份 HTTP 响应头。后面每个 `data:` 行都在同一份响应的正文里，一个空行结束一条 SSE 事件。第二秒只需继续写正文。这里用 POST 加 curl 观察这种正文格式。

## 上游每秒写一条事件

先按接收方的视角数换行。收到 `data: 正在\n` 时，只知道这一行结束；再收到一个 `\n`，才有分隔事件的空行。即使两次网络读取恰好把这两个换行拆开，事件的边界仍然相同。这节课用 curl 看原始文字，真正的 SSE 读取器还会按这些边界组装事件。

写入端的循环每次只做三件事：等一秒、写一个词和两个换行、刷新。`[]string{"正在", "生成", "回答"}` 是按顺序存放三个字符串的切片。`for _, word := range …` 依次取出下标和词，空白标识符 `_` 表示这里无需保存下标，word 就是本轮要发的词。

给上游增加 fmt 导入。把下面的代码放进 chat 中，紧接 slow 分支，在设置普通 JSON 响应头之前。

```go
if r.URL.Query().Get("stream") == "1" {
	w.Header().Set("Content-Type", "text/event-stream")
	flush := http.NewResponseController(w)
	for _, word := range []string{"正在", "生成", "回答"} {
		select {
		case <-r.Context().Done():
			log.Printf("生成中止: %v", r.Context().Err())
			return
		case <-time.After(time.Second):
		}
		if _, err := fmt.Fprintf(w, "data: %s\n\n", word); err != nil {
			log.Printf("写事件: %v", err)
			return
		}
		if err := flush.Flush(); err != nil {
			log.Printf("刷新事件: %v", err)
			return
		}
	}
	return
}
```

为什么写完还要 Flush？写入器可以把多次小写入暂存在**缓冲区**，积累一些再发送。`Fprintf` 成功意味着它接下了这些字节；调用 `Flush()` 要求它把已有数据往下一跳送。经过网关时还有第二段连接，再往后还有 curl 自己的输出缓冲。第一跳刷新、代理及时转发、curl 及时显示，三处都影响你何时看见第一个词。

## 先用第三课的两秒预算传一次三秒流

在 A 重启刚刚改好的上游。B 继续运行第三课的网关，确认其中保留了第二课复制出错后的 `panic(http.ErrAbortHandler)`。在 C 定义下面的 zsh 函数。它逐条显示事件，最后打印 HTTP 状态和 curl 退出码。`$?` 只保存上一条命令的退出码，因此要在打印前把它存进局部变量，再用 `return` 把同一个值交给调用方。

```sh
stream() {
  curl --http1.1 -sSN -w '\nHTTP %{http_code}，耗时 %{time_total}s\n' \
    -H 'Content-Type: application/json' -d '{"prompt":"hi"}' \
    "http://127.0.0.1:$1/v1/chat/completions?stream=1"
  local curl_rc=$?
  printf 'curl 退出码 %s\n' "$curl_rc"
  return "$curl_rc"
}
stream 9001
stream 8080
```

在 C 紧接着输入 `echo $?`，可以从函数外核对刚才打印的退出码。

| 走哪条路 | 在 C 观察什么 | 发生了什么 |
| --- | --- | --- |
| 直连 9001 | 约第 1、2、3 秒各出现一条 `data:`，最后是 HTTP 200、退出码 0。 | 上游持续写完了三条事件。 |
| 经过第三课的 8080 | 约两秒结束，事件少于三条，退出码非零。B 的日志中出现 `复制上游响应: context deadline exceeded`。 | B 已经拿到了上游的 200，却在复制正文时用尽预算，中止了对 curl 的传输。 |

数一数有几条 `data:`，再看 curl 的退出码。HTTP 状态码来自服务端，curl 退出码由客户端在传输结束时给出。若 B 还在缓冲，连响应头都没送出来，curl 会显示 `HTTP 000`，表示它没有收到状态行。

<details>
<summary>选读 · 为什么 curl 可能已经看到 HTTP 200，传输仍会失败？</summary>

如果响应头已经发出，curl 可以显示 200 并以非零码退出。例如把上游第一条事件增大到约 24 KiB，足以让手写网关先把 200 和部分正文送出。随后两秒预算到期，本机这次对照中 curl 以 18 退出，表示传输中断。

可以在自己的练习目录临时把第二课的 `panic(http.ErrAbortHandler)` 改为 `return`，重启 B，再执行 `stream 8080`。在本机小响应实验中，curl 只收到了“正在”，却显示 200、退出码 0。B 的日志仍有 deadline exceeded。正常返回让 Go 把手中已有的数据作为完整响应发送了出去。做完这次对照，继续用下方完整文件替换手写版本。

</details>

## 把手写 relay 换成标准库代理

第 3 课的两秒预算覆盖整个出站请求，读正文也计时。这个流要写三秒，即使第一秒已经发来数据，旧预算仍会在中途到期。现在要表达的是“发完请求后，如果两秒还等不到响应头就结束”。因此换掉原来的 relay，给底层 transport 设置 `ResponseHeaderTimeout`。一旦响应头到达，这个设置就完成了它的作用。

**反向代理**在这里继续做第 2 课那份工作：接收 curl 发来的请求，发往网关配置的上游，再把响应转回去。标准库把工作分给几个角色。读下面的代码时，沿着一次请求找这三处即可。

| 位置 | 谁在什么时候调用 | 对本次请求做什么 |
| --- | --- | --- |
| `proxyFor("127.0.0.1:9001")` | main 启动时调用一次 | 组装好代理，设置它今后访问的地址和等待头部的时间。 |
| `Rewrite` | 每次转发前由代理调用 | 把出站 URL 指向 9001。把函数留给库在合适的时刻调用，这样的函数叫回调。 |
| `Transport` | 代理准备好出站请求后使用 | 负责这次底层 HTTP 通信。正常时代理把响应的头和正文交回 curl；拿不到响应头时，本例的 ErrorHandler 回调决定写哪种错误。 |

完整替换 `cmd/gateway/main.go`。上游仍然保留 slow 和刚加的 stream 两个分支。

```go
package main

import (
	"errors"
	"log"
	"net"
	"net/http"
	"net/http/httputil"
	"net/url"
	"time"
)

const path = "/v1/chat/completions"

func proxyFor(address string) *httputil.ReverseProxy {
	upstream := &url.URL{Scheme: "http", Host: address}
	transport := http.DefaultTransport.(*http.Transport).Clone()
	transport.ResponseHeaderTimeout = 2 * time.Second
	return &httputil.ReverseProxy{
		Transport: transport,
		Rewrite: func(p *httputil.ProxyRequest) {
			p.SetURL(upstream)
		},
		ErrorHandler: func(w http.ResponseWriter, r *http.Request, err error) {
			log.Printf("代理请求 %s: %v", address, err)
			if r.Context().Err() != nil {
				return
			}
			var timeout net.Error
			if errors.As(err, &timeout) && timeout.Timeout() {
				http.Error(w, "upstream timed out", 504)
				return
			}
			http.Error(w, "upstream unavailable", 502)
		},
	}
}

func main() {
	proxy := proxyFor("127.0.0.1:9001")
	http.Handle("POST "+path, proxy)
	log.Fatal(http.ListenAndServe("127.0.0.1:8080", nil))
}
```

<details>
<summary>选读 · 为什么要 Clone，以及错误分支如何识别超时</summary>

标准库把默认的传输器保存在一个接口值中。`.(*http.Transport)` 是类型断言，在这里取得默认的具体传输器。`Clone()` 复制配置，因此本例可以只给自己的代理设置两秒超时。

`ErrorHandler` 收到的 err 可能包装了底层错误。`errors.As(err, &timeout)` 沿着错误链寻找满足 `net.Error` 接口的值，找到后填到 timeout 中。`&&` 的左边成立时才继续问 `timeout.Timeout()`。这样才能分别给「等待超时」回 504，给「上游无法连接」回 502。[标准库反向代理](https://pkg.go.dev/net/http/httputil#ReverseProxy)

</details>

## 用同一条命令比较新旧网关

仅重启 B，让新代理生效。C 再执行 `stream 8080`。对照刚才同一端口在第二秒中断的结果，这次约第 1 秒能看到“正在”，第 3 秒能看到“回答”，最后是 HTTP 200、退出码 0。

`-N` 关闭 curl 自身的输出缓冲。本例第一次写事件时提交上游响应头，因此网关等头约一秒。拿到头以后，第三条事件可以继续生成。对端若在发头后一直沉默，等待响应头的设置管不到那段时间。

**自己做两个预测。** 单独对 8080 再发一次流请求，第一条出现时按 Ctrl-C，看 A 是否还生成第三条。然后同时带上两个参数，预测下面的命令最先收到事件还是错误。

```sh
curl -iN -H 'Content-Type: application/json' -d '{"prompt":"hi"}' \
  'http://127.0.0.1:8080/v1/chat/completions?slow=1&stream=1'
```

<details>
<summary>按时间解释两次结果</summary>

第一条之后断开，A 在下一次等待中能观察到取消，或在写入时遇到错误。第二个实验中 slow 分支先等五秒，stream 分支尚未开始，响应头当然也还没有发出。约两秒时 B 的等待到期，curl 得到 504。对比正常三秒流，决定结果的是响应头**何时到达**。

</details>

**源码选读。** 在 new-api 的 `StreamScannerHandler` 查找 `scanner.Scan()` 和 `c.Request.Context().Done()`。我们的代理只复制字节，new-api 还需要读取内容来处理模型输出。读到这两个位置时，分别说出“谁在读上游”和“谁能使这次读取提前结束”。[流处理源码](../new-api/relay/helper/stream_scanner.go)
