# 第 5 课 · 在请求抵达上游之前检查调用方

[第 4 课](step4.md) · [课程目录](README.md) · [下一课 · 限流](step6.md)

上一课任何能连接 8080 的调用方都能让网关访问上游。今天约定只有持有本地练习密钥的调用方可以使用它。curl 把密钥放在请求头里，网关拿自己启动时配置的值去比对，这个过程叫**鉴权**。我们把这一步放在代理前面，包成一个能决定「直接回复」或「继续交给下一层」的处理器，这就是本课的**中间件**。

## 用两个时刻读懂中间件

第四课把 proxy 注册给路由。现在仍然把一个 handler 注册给路由，只是这个 handler 会先检查 Authorization，检查通过才调用原来的 proxy。

```text
启动时   authenticate(key, proxy) → 返回一个新 handler → 注册到路由
请求时   新 handler 读取请求头 → 错误：写 401，返回
                              → 正确：调用 proxy.ServeHTTP(w, r)
```

两行图里有一个容易漏掉的时间差：启动时能读到配置的密钥，但那时还没有 curl 的请求。为什么等 curl 到了，函数还能记得启动时的值？

先独立试一下。把下面的完整程序放在 `cmd/scratch/main.go`，运行 `go run ./cmd/scratch`。预测两行的前缀会不会相同。

```go
package main

import "fmt"

func makeLabel(name string) func(string) string {
	return func(message string) string {
		return name + "：" + message
	}
}

func main() {
	gateway := makeLabel("网关")
	upstream := makeLabel("上游")
	fmt.Println(gateway("收到请求"))
	fmt.Println(upstream("收到请求"))
}
```

`func(string) string` 是返回值的**类型**，表示一个接收字符串、返回字符串的函数。`makeLabel("网关")` 执行外层函数，把返回的函数存在 gateway 里。直到 `gateway("收到请求")`，内层函数才执行。输出依次是「网关：收到请求」「上游：收到请求」。每个返回的函数都能访问创建它的那次调用里的 name，这种函数连同它记住的变量称为**闭包**。

把两个时刻换回网关。name 对应启动时就确定的 key 和 next，message 对应后来每次请求才传入的 w、r。next 是下一层处理器，在这一课就是第 4 课创建的 proxy。

## 包住你已经写好的代理

在 `cmd/gateway/main.go` 的 main 前加入这个骨架。启动时，main 调用外层函数，把配置的 key 和已有的 proxy 传进来。匹配的请求抵达时，HTTP 服务才调用内层函数，把本次请求的 w、r 传进来。内层函数可以同时使用这四个值。

```go
func authenticate(key string, next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		// 在这里完成凭据检查，再决定是否调用 next。
		http.Error(w, "authentication not implemented", http.StatusNotImplemented)
	})
}
```

`http.Handler` 要求一个 `ServeHTTP(w, r)` 方法。`http.HandlerFunc` 把内层函数转换成具有这个方法的值，路由就可以调用它。参数 next 也满足这个接口，实际传入的是上一课的 proxy。

在这个文件的 import 列表加入 `"os"`，再用下面的代码替换 main 中原来的 http.Handle 注册语句。启动前发现缺少配置就明确报错，避免空 key 被当成有效凭据。

```go
key := os.Getenv("GATEWAY_KEY")
if key == "" {
	log.Fatal("请设置 GATEWAY_KEY")
}
http.Handle("POST "+path, authenticate(key, proxy))
```

客户端交给网关的 key 只用于这一步验证。为避免代理把它带给上游，在 proxyFor 的 Rewrite 中紧跟 `p.SetURL(upstream)` 删除出站的这个头。

```go
p.Out.Header.Del("Authorization")
```

在 B 停掉旧网关，用 `GATEWAY_KEY=local-demo go run ./cmd/gateway` 启动骨架。`GATEWAY_KEY=local-demo` 为这次网关进程提供配置。C 里的 curl 是另一个进程，要显式加上 Authorization 请求头。头的值由 Bearer、一个空格和练习密钥组成。

```sh
gw=http://127.0.0.1:8080/v1/chat/completions
curl -i -H 'Content-Type: application/json' -H 'Authorization: Bearer local-demo' -d '{"prompt":"hello"}' "$gw"
```

现在 curl 会收到 501，上游 A 没有新增请求。这说明路由已经进入内层函数，运行到了占位行。

**动手补两条分支。** 只替换内层写 501 的那一行。先用 `r.Header.Get("Authorization")` 取出头，与 `"Bearer "+key` 比较。缺少或错误时，设置 `WWW-Authenticate: Bearer` 响应头，写 401 并立即返回。匹配时，把本次请求的 w、r 交给 next。

<details>
<summary>写完后核对凭据错误的请求停在哪里</summary>

```go
if r.Header.Get("Authorization") != "Bearer "+key {
	w.Header().Set("WWW-Authenticate", "Bearer")
	http.Error(w, "invalid API key", http.StatusUnauthorized)
	return
}
next.ServeHTTP(w, r)
```

`http.Error` 写出 401 后，Go 仍会继续执行。这里的 `return` 保证错误凭据走不到 `next.ServeHTTP`。

</details>

## 从两边观察同一个请求

在 B 按 Ctrl-C，再执行 `GATEWAY_KEY=local-demo go run ./cmd/gateway` 载入你写的分支。在上游 chat 的“收到”日志后加入下一行，打印布尔值即可。重启 A 让这条日志生效。

```go
log.Printf("上游收到 Authorization: %t", r.Header.Get("Authorization") != "")
```

```sh
gw=http://127.0.0.1:8080/v1/chat/completions
curl -i -H 'Content-Type: application/json' -d '{"prompt":"hello"}' "$gw"
curl -i -H 'Content-Type: application/json' -H 'Authorization: Bearer local-demo' -d '{"prompt":"hello"}' "$gw"
```

**先自己填写三个结果。** 对每次请求记下 curl 的状态码、A 有没有新增“收到”、A 会不会打印 Authorization 的布尔值。再用错误 key 发一次。

<details>
<summary>按每一跳核对凭据去了哪里</summary>

| curl 发给 B 的凭据 | B 回给 curl | A 的日志 |
| --- | --- | --- |
| 缺少或错误 | 401，附带 `WWW-Authenticate: Bearer` | 没有新请求，所以也不会打印布尔值。 |
| 正确 | 200 和 hello | 有一条新请求，头部存在性为 false。鉴权读的是入站头，Rewrite 删的是出站头。 |

如果以后上游也要求凭据，由网关在构造出站请求时设置属于上游的凭据。调用方交给网关的练习密钥在入口已经完成了它的用途。

</details>

**源码选读。** 在 new-api 的 `/v1` 路由组顺着看 `TokenAuth`、`ModelRequestRateLimit`、`Distribute`。再从 `TokenAuth` 跟到失败处理，找成功时的 `c.Next()`。这能对应到本课“提前结束”和“交给下一层”两个位置。[路由注册](../new-api/router/relay-router.go) · [鉴权源码](../new-api/middleware/auth.go)
