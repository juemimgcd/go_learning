# 结课代码对照

[课程目录](README.md) · [回到第 7 课实验](step7.md)

这里对应第 7 课末尾已经接回限流器的版本。若卡在某一步，按症状展开一个文件即可。练习阶段仍然使用各课给出的启动顺序和注册语句。

| 你在查什么 | 从哪个函数开始 |
| --- | --- |
| 9001 收到请求，输出的正文或等待时间不对 | 上游 main.go 的 chat，顺着 fail、解码、slow、stream、普通 JSON 读。 |
| 上游没有新日志 | 网关 main.go 的 main，从 authenticate 到 limit 再到 route，找提前返回的位置。 |
| 请求选中了节点，却只得到 circuit open | breaker.go 的 RoundTrip，检查网络调用前的拒绝条件。 |

<details>
<summary>cmd/upstream/main.go</summary>

```go
package main

import (
	"encoding/json"
	"fmt"
	"log"
	"net/http"
	"os"
	"time"
)

type chatInput struct {
	Prompt string `json:"prompt"`
}

func chat(w http.ResponseWriter, r *http.Request) {
	log.Printf("收到 %s %s，来自 %s", r.Method, r.URL.Path, r.RemoteAddr)
	log.Printf("上游收到 Authorization: %t", r.Header.Get("Authorization") != "")

	if r.URL.Query().Get("fail") == "1" {
		http.Error(w, "simulated failure", 503)
		return
	}

	var input chatInput
	if err := json.NewDecoder(r.Body).Decode(&input); err != nil {
		log.Printf("读取 prompt: %v", err)
		http.Error(w, "expected JSON body", http.StatusBadRequest)
		return
	}
	if r.URL.Query().Get("slow") == "1" {
		select {
		case <-time.After(5 * time.Second):
			log.Print("等待结束，准备写响应")
		case <-r.Context().Done():
			log.Printf("上游提前结束: %v", r.Context().Err())
			return
		}
	}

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

	w.Header().Set("Content-Type", "application/json")
	if err := json.NewEncoder(w).Encode(map[string]string{"reply": input.Prompt}); err != nil {
		log.Printf("写响应: %v", err)
	}
}

func main() {
	http.HandleFunc("POST /v1/chat/completions", chat)
	address := os.Getenv("UPSTREAM_ADDR")
	if address == "" {
		address = "127.0.0.1:9001"
	}
	log.Fatal(http.ListenAndServe(address, nil))
}
```

</details>

<details>
<summary>cmd/gateway/main.go</summary>

```go
package main

import (
	"errors"
	"log"
	"net"
	"net/http"
	"net/http/httputil"
	"net/url"
	"os"
	"sync"
	"time"
)

const path = "/v1/chat/completions"

func proxyFor(address string) *httputil.ReverseProxy {
	upstream := &url.URL{Scheme: "http", Host: address}
	transport := http.DefaultTransport.(*http.Transport).Clone()
	transport.ResponseHeaderTimeout = 2 * time.Second
	return &httputil.ReverseProxy{
		Transport: &breaker{base: transport},
		Rewrite: func(p *httputil.ProxyRequest) {
			p.SetURL(upstream)
			p.Out.Header.Del("Authorization")
		},
		ErrorHandler: func(w http.ResponseWriter, r *http.Request, err error) {
			log.Printf("代理请求 %s: %v", address, err)
			if errors.Is(err, errOpen) {
				http.Error(w, "circuit open", http.StatusServiceUnavailable)
				return
			}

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

func authenticate(key string, next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		if r.Header.Get("Authorization") != "Bearer "+key {
			w.Header().Set("WWW-Authenticate", "Bearer")
			http.Error(w, "invalid API key", http.StatusUnauthorized)
			return
		}
		next.ServeHTTP(w, r)
	})
}

func limit(next http.Handler) http.Handler {
	var mu sync.Mutex
	var until time.Time
	used := 0
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		mu.Lock()
		now := time.Now()
		if !now.Before(until) {
			until = now.Add(10 * time.Second)
			used = 0
		}
		allowed := used < 2
		if allowed {
			used++
		}
		mu.Unlock()

		if !allowed {
			http.Error(w, "rate limit exceeded", http.StatusTooManyRequests)
			return
		}
		next.ServeHTTP(w, r)
	})
}

func main() {
	a := proxyFor("127.0.0.1:9001")
	b := proxyFor("127.0.0.1:9002")
	route := http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		if r.URL.Query().Get("node") == "b" {
			b.ServeHTTP(w, r)
			return
		}
		a.ServeHTTP(w, r)
	})

	key := os.Getenv("GATEWAY_KEY")
	if key == "" {
		log.Fatal("请设置 GATEWAY_KEY")
	}
	http.Handle("POST "+path, authenticate(key, limit(route)))

	log.Fatal(http.ListenAndServe("127.0.0.1:8080", nil))
}
```

</details>

<details>
<summary>cmd/gateway/breaker.go</summary>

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
