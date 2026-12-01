# 第 7 课进阶 · 两条请求重叠时，谁能改熔断状态？

[课程目录](README.md) · [第 7 课主线](step7.md)

先完成第 7 课的串行实验，能解释 A 连续失败后第三次请求为什么停在网关，再来读这页。串行请求按「发出、收到、再发下一条」的顺序执行。并发时，请求出发的顺序和结果回来的顺序可能不同。

## 开始前把网关切到熔断实验状态

沿用主线的四个终端。终端 A 跑节点 A（9001），终端 D 跑节点 B（9002），终端 B 跑网关，终端 C 发请求。

在练习目录的 `cmd/gateway/main.go` 中确认路由用 `http.Handle("POST "+path, authenticate(key, route))`。若已做过结课综合练习，暂时拿掉包在 route 外的 limit，否则第三次调用可能先被限流器以 429 拒绝。在网关终端按 Ctrl-C，再执行 `GATEWAY_KEY=local-demo go run ./cmd/gateway`，让失败次数从零开始。在终端 C 定义或沿用下面的函数。

```sh
chat() {
  curl -sSN -w ' [HTTP %{http_code}]\n' -H 'Content-Type: application/json' -H 'Authorization: Bearer local-demo' \
    -d '{"prompt":"hello"}' "http://127.0.0.1:8080/v1/chat/completions?$1"
}
```

**为什么既有 probing 又有 generation？** probing 记录此刻是否已有请求在试。冷却结束后请求甲先持锁把它设为 true，请求乙即使紧跟着到达，也只能得到本地 503。generation 记录这份结果属于哪一轮。假设 X 在第 0 轮出发，还在等响应头。另外两个请求先失败，打开熔断器，当前轮号就变成 1。此时 X 就算拿到 200，也只能把 200 交还给 X 的调用方。如果让它顺手清空 retryAt，冷却就会被旧结果提前结束。

## 让两个请求真正重叠

以下两段按顺序在 C 整段执行，都选择节点 A。

**第一轮，旧请求成功后还会冷却吗？** 让 X 请求一段流。它约一秒后才收到响应头，趁这段时间让两个普通请求先返回 503。命令末尾的 `&` 让 zsh 在后台发 X，`$!` 保存它的进程号，`wait` 让下一步等到 X 结束。

```sh
chat 'stream=1' &
old_pid=$!
sleep 0.2
chat 'fail=1'
chat 'fail=1'
wait "$old_pid"
chat ''
```

先看 C 的输出。两条 `simulated failure` 应先于 X 的第一条 `data:` 出现。再看 B 的网关日志，其中的“请求属于第 0 轮，当前第 1 轮”直接确认 X 的响应头到达时，另外两次失败已经触发了熔断。X 随后仍能收完三条事件并得到 200。最后那个普通请求在五秒冷却内得到 `circuit open`，A 总共只新增三条“收到”。打开熔断器时 generation 已加一，所以 X 可以把 200 交给自己的调用方，却不能用旧结果清除新一轮冷却。如果日志中没有这行，说明这次没有捕捉到旧结果跨轮返回的时序，重启 B 再整段执行。

**第二轮，冷却刚过时谁能探测？** 先等六秒，再几乎同时发两条流请求。获准探测的请求要等约一秒才会收到上游响应头，这给另一条请求留下了进入网关的时间。

```sh
sleep 6
chat 'stream=1' &
probe_pid=$!
chat 'stream=1'
wait "$probe_pid"
chat ''
```

两个流请求中，一个很快得到 `circuit open` 和 503，另一个陆续收到三个词和 200。哪一个先抢到探测资格取决于调度。两条流只给 A 增加**一条**“收到”，这正是 probing 起作用的地方。最后的普通请求再给 A 增加一条“收到”并返回 hello，说明探测成功后已恢复通行。

完成后按[结课综合练习](step7.md#结课时把七课接在一起)把 limit 接回 route 并重启网关。
