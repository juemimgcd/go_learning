# 起步 · 让 Go 跑起来，再读第一行网关代码

[课程目录](README.md) · [第 1 课 · 接收请求](step1.md)

这页只做两件事。先写一个会打印回复的 Go 程序，再看看函数怎样修改调用方手里的数据。两次都只开一个终端。

## 准备自己的练习目录

下面的 `sh` 块输入终端，`go` 块保存进指定的文件。在本机运行 `go version`，课程的路由写法需要 Go 1.22 或更高版本。macOS 上若提示找不到 go，可以用 `brew install go` 安装。

```sh
mkdir -p /Users/jquery/go_files/go_learning
cd /Users/jquery/go_files/go_learning
mkdir -p cmd/scratch cmd/upstream cmd/gateway
```

`mkdir -p` 建目录，`cd` 切换当前目录。后面的 `./cmd/scratch` 中，点号指的就是此处的 `go_learning`。

模块是由一份 `go.mod` 管理的一组 Go 包。练习目录里还没有这个文件时，运行一次 `go mod init example.com/agent-gateway`。接着在练习目录执行下面两条命令。新建和已有的模块都可以这样检查。

```sh
go version
go list -m -f '{{.GoVersion}}'
```

第一行显示正在用的 Go 工具链，第二行显示当前模块在 `go.mod` 中声明的 Go 版本。两者都应至少为 1.22。下一课用 `POST /v1/chat/completions` 注册路由。默认配置下，即使工具链很新，声明 `go 1.21` 的旧模块仍按旧路由规则匹配，合法的 POST 也会得到 404。若**这个练习模块**的声明低于 1.22，执行 `go mod edit -go=1.22`，重新运行上面的第二条命令确认。已经打开的服务需要重启才会使用新设置。

## 先让一行文字出现在终端

把下面的完整文件保存为 `cmd/scratch/main.go`。在练习目录运行 `go run ./cmd/scratch`，应该只看到一行 `你好`。

```go
package main

import "fmt"

func main() {
	fmt.Println("你好")
}
```

从执行顺序读一遍。`package` 把同一目录下的 Go 文件组织成包，`package main` 是可执行程序使用的包名。`import "fmt"` 让当前文件能用标准库里的输出函数。运行时从 `func main()` 的花括号内开始，`fmt.Println` 把括号里的字符串打印出来并换行。把「你好」换成自己的名字，保存并重新运行，确认终端里变的是你刚改的文件。

## 给函数一个输入，接住它的输出

完整替换同一个 scratch 文件，再运行同一条命令。先猜最后打印的是哪个字符串。

```go
package main

import "fmt"

func reply(prompt string) string {
	return "收到：" + prompt
}

func main() {
	prompt := "你好"
	answer := reply(prompt)
	fmt.Println(answer)
}
```

`func reply(prompt string) string` 可以读成「定义 reply，接收一个叫 prompt 的字符串，返回一个字符串」。若熟悉 Python，它对应 `def reply(prompt: str) -> str:` 的输入输出关系。`:=` 在函数里声明变量并用右边的值确定类型，后续给同一变量换值用 `=`。这里先调用 reply，把返回值交给 answer，最后才打印 `收到：你好`。分别修改输入和 `return` 中的前缀，看看输出的哪一部分随之改变。

## 先让一个字段变值

上一个函数用 return 交回新值。现在设想你已经有一条消息，想让函数把文字填进它的 Prompt 字段。结构体把有名字的字段组成一个值，`msg.Prompt` 用点号选中字段。完整替换 `cmd/scratch/main.go`，留意这次调用没有用变量接收返回值。

```go
package main

import "fmt"

type Message struct {
	Prompt string
}

func setPrompt(m *Message, text string) {
	m.Prompt = text
}

func main() {
	var msg Message
	fmt.Printf("改之前：%q\n", msg.Prompt)
	setPrompt(&msg, "hello")
	fmt.Printf("改之后：%q\n", msg.Prompt)
}
```

```sh
go run ./cmd/scratch
```

| 从上往下读 | 执行时发生什么 |
| --- | --- |
| `import "fmt"`、`fmt.Printf(...)` | 导入标准库中的格式化包，再调用其中的函数。`%q` 给字符串加引号，`\n` 换行，所以空字符串也看得见。 |
| `type Message struct`、`Prompt string` | 定义名为 Message 的结构体，里面有一个字符串字段。Go 把名字写在类型前面。 |
| `var msg Message` | 创建这个类型的变量。没有显式赋值时，字段先得到对应类型的零值，字符串是 `""`。 |
| `setPrompt(&msg, "hello")` | `&msg` 取 msg 的地址。`m *Message` 表示第一个参数接收指向 Message 的指针。函数拿到这份地址的副本，`m.Prompt = text` 改到了原来的字段。 |

<details>
<summary>核对输出，再试一次只传值</summary>

```text
改之前：""
改之后："hello"
```

把参数从 `m *Message` 改为 `m Message`，调用也从 `setPrompt(&msg, "hello")` 改为 `setPrompt(msg, "hello")`。这次两行都显示空字符串。Go 按值传参，第二版函数改了自己收到的结构体副本。第一课的 JSON 解码器也需要把结果写回调用方的变量，因此会看到 `Decode(&input)`。

</details>

## 运行一个程序和运行一个服务

`go run ./cmd/scratch` 从当前目录找到 scratch 这个包，编译并运行。最后一行执行完，你会重新看到 shell 提示符。下一课的 HTTP 程序会停留在监听调用中，等待一次又一次请求。到时保持服务终端开着，在另一个终端输入 curl。修改了哪个程序，就在它的终端按 Ctrl-C，再运行一次。

如果编译失败，先看第一条错误里的文件名和行号。例如只把调用改成传 `msg`，却保留 `*Message` 参数，编译器会指出此处需要指针。把两处写法配对，再进入[第 1 课](step1.md)。
