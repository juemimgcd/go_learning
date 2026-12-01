# 第 1 课 · 一条 POST 怎么变成一次 Go 函数调用

[起步练习](start.md) · [课程目录](README.md) · [下一课 · 转发](step2.md)

今天只启动模拟模型。把程序运行起来，操作系统里就有了一个**进程**。终端 A 运行这个进程，终端 C 运行 curl。两边都先输入 `cd /Users/jquery/go_files/go_learning`。首次启动前按[起步练习](start.md)准备目录，确认工具链和模块声明的 Go 版本都至少为 1.22。

## 两个进程怎样互相说话

A 中的 Go 程序和 C 中的 curl 各有自己的内存。curl 无法直接调用 A 中的 Go 函数，它会连接一个地址，按 HTTP 的格式把消息发给 A。**客户端**是发起请求的一方，**服务端**是监听地址、接收请求并给出响应的一方。两者可以运行在同一台电脑上。

读一遍我们即将使用的地址 `http://127.0.0.1:9001/v1/chat/completions`。`http` 指定通信协议。`127.0.0.1` 是这台机器自己的回环地址。`9001` 是端口，操作系统用它把连接交给正在监听这个端口的服务。`/v1/chat/completions` 是路径，服务收到请求后才用它匹配处理函数。**监听**就是占用这个入口，等客户端发来连接。

稍后终端里会出现两种方向的文字。下面只列出关键行，先读意思，暂时不用输入。

```text
curl 发出                       Go 程序回送
POST /v1/chat/completions HTTP/1.1   HTTP/1.1 200 OK
Content-Type: application/json       Content-Type: application/json

{"prompt":"早上好"}                   {"reply":"早上好"}
```

左边第一行的 POST 是**方法**，本课用它提交一段输入。右边第一行的 200 是**状态码**，表示服务成功处理了请求。接下来是**头部**，这里的 Content-Type 告诉对端怎样理解正文。空行之后才是**正文**，本例用 JSON 文本表达键和值。先用下面的程序回一个固定词，再让它读正文。

## 先让服务器只回一个词

新建完整文件 `cmd/upstream/main.go`。把「收到哪种请求就调用哪个函数」的匹配规则称为路由，被选中处理本次请求的函数称为 handler。先从 main 找到注册规则的那一行，再看 chat 怎样给 curl 写回复。

```go
package main

import (
	"fmt"
	"log"
	"net/http"
)

func chat(w http.ResponseWriter, r *http.Request) {
	fmt.Fprintln(w, "hello")
}

func main() {
	http.HandleFunc("POST /v1/chat/completions", chat)
	log.Fatal(http.ListenAndServe("127.0.0.1:9001", nil))
}
```

A 运行 `go run ./cmd/upstream`。这版程序启动成功时没有提示文字，A 暂时也没有新的命令提示符。保持它运行，在 C 输入下面的命令。`curl` 从终端发 HTTP 请求，`-i` 让它把响应头也打印出来，`-X POST` 指定请求方法。看到 `HTTP/1.1 200 OK` 和一行 `hello`，就确认了 C 能连上 A、路由能找到 chat、chat 能写回数据。

```sh
curl -i -X POST http://127.0.0.1:9001/v1/chat/completions
```

- **启动时**，`HandleFunc` 把方法、路径和函数配在一起。注意写的是 `chat`，传进去的是函数本身。随后 `ListenAndServe` 监听本机的 9001 端口。第二个参数 `nil` 让它使用刚才注册规则的默认路由表。这行嵌套调用先执行里面的 ListenAndServe。服务正常监听时程序就在里面等。它因错误返回后，外面的 log.Fatal 才打印原因并退出。
- **请求来时**，Go 先解析 HTTP、匹配方法和路径，再调用 `chat(w, r)`。`r` 指向本次请求，可以读它的字段。`w` 提供写回本次响应所需的方法。接口用一组方法描述值能做什么。`fmt.Fprintln(w, "hello")` 把一行文字写给 curl。第一次写正文时会默认提交状态码 200。
- **请求结束后**，`chat` 返回，服务继续监听。再发一次就会再调用一次 `chat`。

## 再让响应取决于请求正文

从请求正文读到的是字节。把这些字节按 JSON 规则读成 Go 变量，叫**解码**。把 Go 值写成 JSON 文本送回去，叫**编码**。用一份输入追踪，数据会经过四个位置。

```text
r.Body 读出 {"prompt":"早上好"}
    → 解码器填入 input.Prompt，它现在是 Go 字符串 "早上好"
    → handler 构造键名为 reply 的映射，值取自 input.Prompt
    → 编码器向 w 写入 {"reply":"早上好"}，curl 才能显示它
```

代码里的 `json.NewDecoder(r.Body).Decode(&input)` 连写了两步。先创建一个知道从哪里读数据的解码器，再调用它的 Decode 方法，把结果填进 input。起步练习中我们自己把字符串写入结构体，这里由解码器完成赋值。

如果只发一个 `{`，解码器读到正文末尾也凑不出一个完整对象。它怎样告诉 chat？Go 里的函数可以返回一个 `error` 值。读下面的 `if err := …; err != nil` 时，先读分号左边的「运行解码，把返回值存为 err」，再读右边的「err 有没有带回错误」。成功时 err 为 `nil`，继续准备回复。失败时进入花括号，记录原因，回 400，然后 `return` 结束这一次 chat。把原来的上游文件**完整替换**为下方版本。

```go
package main

import (
	"encoding/json"
	"log"
	"net/http"
)

type chatInput struct {
	Prompt string `json:"prompt"`
}

func chat(w http.ResponseWriter, r *http.Request) {
	log.Printf("收到 %s %s，来自 %s", r.Method, r.URL.Path, r.RemoteAddr)
	var input chatInput
	if err := json.NewDecoder(r.Body).Decode(&input); err != nil {
		log.Printf("读取 prompt: %v", err)
		http.Error(w, "expected JSON body", http.StatusBadRequest)
		return
	}
	w.Header().Set("Content-Type", "application/json")
	if err := json.NewEncoder(w).Encode(map[string]string{"reply": input.Prompt}); err != nil {
		log.Printf("写响应: %v", err)
	}
}

func main() {
	http.HandleFunc("POST /v1/chat/completions", chat)
	log.Fatal(http.ListenAndServe("127.0.0.1:9001", nil))
}
```

| 代码里的值 | 发来 `{"prompt":"早上好"}` 时发生什么 |
| --- | --- |
| `r.Body` | 保存可顺序读取的请求正文字节。解码器从这里读取 JSON。 |
| `input` 和 `&input` | `input.Prompt` 起初是空字符串。`Decode` 收到变量地址，把读出的文字写回。字段名首字母大写，标准库才能访问它。反引号中的标签指定 JSON 字段名。 |
| `map[string]string{"reply": input.Prompt}` | 这是键和值都是字符串的映射，类似 Python 的字符串字典。编码器把它写到 `w`，curl 读到响应正文。响应头要在第一次写正文之前设置。 |

## 用三次请求找出路由和 handler 的分界

A 停掉旧服务并重新运行。C 先定义地址，再依次发三次。先预测 A 会打印几条“收到”。

```sh
up=http://127.0.0.1:9001/v1/chat/completions
curl -v -H 'Content-Type: application/json' -d '{"prompt":"早上好"}' "$up"
curl -i -H 'Content-Type: application/json' -d '{' "$up"
curl -i "$up"
```

`-H 'Content-Type: application/json'` 给请求加一个头，说明正文采用 JSON 格式。引号让 shell 把里面的内容作为一个参数交给 curl。`-d` 发送正文，curl 此时默认使用 POST。第三条没有指定方法或正文，会发 GET。`-i` 显示响应头，`-v` 还显示出站请求行（前缀 `>`）和入站响应行（前缀 `<`）。

<details>
<summary>核对状态码和日志，再做一个字段练习</summary>

依次是 200、400、405。第一、二次都出现“收到”，第二次还会打印解码错误。第三次方法不匹配，由 Go 的路由表直接返回 405。读 HTTP 状态码时先看首位。2xx 表示成功，4xx 表示服务认为请求有问题，第 2 课还会遇到表示服务端出错的 5xx。首位相同也可能停在不同层，这里的 400 来自 chat，405 来自路由。

把第一条的正文换成 `{}`，响应会是 `{"reply":""}`。空对象是合法 JSON，缺失的字段保留零值，这份练习协议只做了解码。

再发一次下面的请求。先猜本课的 handler 会返回 400 还是 200。

```sh
curl -i -H 'Content-Type: application/json' -d '{"prompt":"hello"} trailing' "$up"
```

你会收到 200 和 `{"reply":"hello"}`。前面的对象已经完整，一次 `Decode(&input)` 读出了这个值。代码随后直接写响应，因此没有检查后面的 `trailing`。对比刚才只发一个 `{` 的请求，后者连第一个值都没有读完。

再试着只改响应字段名，让 curl 看到 `{"answer":"早上好"}`。改 `Encode` 那行映射的键即可。改 `json:"prompt"` 会影响读取输入时的映射。观察后恢复 `reply`，保留上游供下一课使用。

</details>

**源码选读。** 在 new-api 中分别查找 `srv.ListenAndServe` 和 `httpRouter.POST("/chat/completions"`。前者启动监听，后者所在路由组已经加了 `/v1` 前缀，这就是 curl 的完整路径如何拼出来的。[监听入口](../new-api/main.go) · [路由注册](../new-api/router/relay-router.go)
