## go http 工作机制
大家都知道，web服务应用是建立在http协议之上，除去细节，理解HTTP构建主要关注两端-客户端(client)和服务端(server),以及客户端发送的请求(Request)和服务器响应的请求(Responser)。像各类浏览器都属于客户端，主要是发送请求，解析html内容。而服务端的核心工作有两块：
1. 监听并接收客户端的请求；
1. 响应请求;
    
beego是golang应用上的一款http server框架。其核心功能之一是实现http server的路由策略。在了解beego是如何实现之前，我们先来看下golang的怎么做http的接收和转发。（这块的代码不是特别深入）
    
golang有一整套http 的标准库，包括client 和 server的库调用，在net/http包里面。go 可以实现简单的http server监听和处理，例1-1 是用最简单的代码http server逻辑
```
#example1
package main

import (
 "net/http"
)

func SayHello(rw http.ResponseWrter, r *http.Request){
    rw.Write([]byte("Hello"))
}

func main(){
    http.HandleFunc("/hello",SayHello)
    http.ListenAndServe(":8080",nil)
}
```


---
说明：
- 1、http.HandleFunc函数是注册了路由规则的执行函数
- 2、http.ListenAndServe函数实际是先Listen，后Serve，即先监听服务，后接受请求，根据路由规则转发给相应回调函数执行。

---

http.ListenAndServe在go的源码里面，其实是先定义了一个Server对象，接着调用了Server对象的ListenAndServe方法。

```
#func1
func ListenAndServe(addr string, handler Handler) error {
     server := &Server{Addr: addr, Handler: handler}
     return server.ListenAndServe()
}
```

因此，如果你想丰富服务端配置选项，你完全可以在Server“对象”(这里的对象指结构体，在golang世界里没有class类，只有struct结构体)自定义属性，其中Server对象包括以下属性

```
#struct1
type Server struct {
    Addr     string    //定义TCP监听地址和端口
    Handler  Handler   //接受请求后谁(函数)来处理，该函数主要工作是匹配路由关系，并交由相应处理器执行逻辑。
    ReadTimeout // 读取整个请求数据的超时时间
    ReadHeaderTime
    
    WriteTimeout    // 
    MaxHeaderBytes  // http头部最大字节数
    ......
}
```

那么我们根据例1-1的代码改写成例1-2代码，丰富下Serve服务器的特性，比如设置在回环网卡监听，设置http头部大小，设置读网络IO超时时间等。

```
#example2
package main

import (
 "net/http"
 "time"
)

func SayHello(rw http.ResponseWrter, r *http.Request){
    rw.Write([]byte("Hello"))
}

func main(){
    http.HandleFunc("/hello",SayHello) // 注册路由
    server := &http.Server{
        Addr: "127.0.0.1:8080",
        ReadTimeout: 10*time.Second,
        WriteTimeout: 10*time.Second,
        MaxHeaderBytes: 1<<20, 
    }  // 定义Server对象
    
    server.ListenAndServe(":8080",nil) //监听并Accept等待接收请求
}
```


这里重点关注Server对象的==Hanlder==属性，我们管它叫请求处理器，即TCP三次握手建立连接以后，交由Handler来执行。

相信有人问会问，此处的==Handler==是不是一个函数类型，我们先看看go源码里面Handler的定义：

```
#struct 2
type Handler interface {
   ServeHTTP(ResponseWriter, *Request)
}
```

不可思议吧，对Handler的定义是实现ServeHTTP函数的接口类型，即任何实现ServeHTTP函数的类型都可以当作Handler“对象”

比如我定义一个教师结构体“对象”

```
#struct3
type teacher struct {
   Age  int
   Name string
   type string  
}
```

咱给这个教师“对象”添加ServerHTTP方法

```
#func2
func (t *teacher) ServeHTTP(rw http.ResponseWrter, r *http.Request) error {
    ......
}
```

因此teacher结构体就拥有了处理http请求的能力。

回到原题，我们可以看到例1-1，例1-2代码逻辑里面，并没有定义Handler 处理器，如果没有定义，会默认交给一个叫DefaultServeMux的家伙，它实际是一个ServeMux结构体，且==ServerMux==结构体实现了==ServeHTTP==方法。

```
#func3
var DefaultServeMux = &ServeMux

type ServeMux struct {
     mu    sync.RWMutex
     m     map[string]muxEntry
     hosts bool // whether any patterns contain hostnames
}
......

func (mux *ServeMux) ServeHTTP(w ResponseWriter, r *Request) {
     .......
     h, _ := mux.Handler(r) //利用uri路由匹配最佳的处理器
     h.ServeHTTP(w, r)
 }

```


因此，在例1-2的代码里面，"注册路由"函数http.HanderFunc,本质是将uri路由规则(uri例如”/hello","/test.html"等) 和 处理器名称的对应关系写入DefaultServeMux的m数组(即ServeMux结构体的m属性)里面，然后在DeafultServerMux对象的ServeHTTP方法中，利用uri匹配到最佳处理器，并交由该处理器处理请求逻辑。


如果你不希望使用默认的Handler对象——DefaultServeMux, 则可以在Server结构体自定义Handler的请求处理器。那么例1-2可以改写成例1-3

```
#example3
package main

import (
 "net/http"
 "time"
)

type myTeacher struct {
}

func (h *myTeacher) ServeHTTP (rw http.ResponseWriter, r *http.Request) {
        fmt.Fprintf(rw,"Hello enchoxu")
}

func main(){
    server := &http.Server{
        Addr: "127.0.0.1:8080",
        Handler:  &myTeacher{},
        ReadTimeout: 10*time.Second,
        WriteTimeout: 10*time.Second,
        MaxHeaderBytes: 1<<20, 
    }  // 定义Server对象
    
    server.ListenAndServe(":8080",nil) //监听并Accept等待接收请求
}
```

整个http的流程图如下：
![image](https://upload-images.jianshu.io/upload_images/11043-b203aff690e35cfc.png)

> 出自： https://upload-images.jianshu.io/upload_images/11043-b203aff690e35cfc.png

搞明白了go/net里面http.server的调用关系逻辑，再看看beego的路由转发规则逻辑就比较容易看懂了。

## beego核心流程
   beego是什么？官网上指出，它是一款Go应用的HTTP框架。核心是实现了http server的两大主功能：
1. 监听请求
1. 路由规则转发

并集成了sessions,log,context,orm,grace等子功能。

先看main.go函数


```
#example4
package main
import (
  "fmt"
  "net/http"
  "github.com/astaxie/beego"
)
func main(){
  beego.Router("/hello,&c.HelloController{})
  beego.Run()
}
```

这里分两条线深入探索：
1. beego.Router：注册路由信息
2. beego.Run()：启动运行

### 浅读beego.Run()

和例1-1类似，先定义了一个http.Server对象，给Server对象的handler对象绑定handler处理器，简化如下：

```
beego.Run(){
  ## 0.初始化一个app对象
  BeeApp = &struct{
    Handlers *ControllerRegister
    Server *http.Server
  }

  ## 1.初始化一个http.Server对象
  BeeApp.Server :=&http.Server{addr} 
  #Tip: 如果你忘记http.Server的数据结构，可以翻看#struct1，关于Server的数据结构.
  
  ## 2. 定义请求处理器，即Server.Handler = &struct{}
  
  BeeApp.Server.Handler = BeeApp.Handlers
  
  ## 3. 监听请求
  BeeApp.Server.ListenAndServe()
  
}
```

回顾下#struct2的Handler接口，我们知道，只要某类型内部实现了ServeHTTP()方法,就可以继承充当“处理器”，于是我们可以肯定ControllerRegiester一定具有ServeHTTP()方法。

我们翻看源码，可以发现ControllerRegister是这么定义的：

```
#func 截取代码的主要函数节点
#File: router.go

package beego
type ControllerRegister struct {
	routers      map[string]*Tree
	enablePolicy bool
	policies     map[string]*Tree
	enableFilter bool
	filters      [FinishRouter + 1][]*FilterRouter
	pool         sync.Pool
}

func (p *ControllerRegister) ServeHTTP(rw http.ResponseWriter, r *http.Request) {
    ......
    // 根据请求uri匹配控制器
    routerInfo :=FindRouter(ctx)
    
    // 依次调用控制器的方法：
    execController = routerInfo.initialize()
    execController.Init()
    execController.Prepare()
    execController.MethodFunc()
    execController.Render()
    execController.Finish()
    ......
}

func (p *ControllerRegister) Add(pattern string,c ContollerInterface) {
    
}

```

### 浅读beego.Router()

我们知道，当你在浏览器输入http://www.sina.com/mainpage?a=myname&b=myage的时候，http server服务器首先会解析URL里面的域名和uri(即域名和?之间的那一串字符串,/mainpage), 并根据uri转发给对应的控制器controller处理，beego.Router()本质就是注册 uri和controller的对应关系。

因此，在beego，先定义了一个结构体，存放uri和controller的对应表。

```
type ControllerInfo struct {
	pattern        string                      // 存放uri
	controllerType reflect.Type
	methods        map[string]string
	handler        http.Handler
	runFunction    FilterFunc
	routerType     int
	initialize     func() ControllerInterface  // 存放控制器对象
	methodParams   []*param.MethodParam
}
```

然后每种方法维护一份树表，树叶存放ControllerInfo对象。

```
routers := {
"GET": *Tree{ControllerInfo}
"POST": *Tree{ControllerInfo}
"HEAD": *Tree{ControllerInfo}
"PUT": *Tree{ControllerInfo}
...
}

```

比如注册一个GET方法，uri 为 /hello ,有HelloController执行时，Router()，先new 一个新的ControllerInfo对象，并将ControllerInfo对象加入路由表routers的树表


```
## 截取代码的主要函数节点
package beego

beego.Router(pattern,controllerInterface){
   ControllerRegister.Add(pattern,controllerInterface)
}

ControllerRegister.Add(p string,c ControllerInterface) {
    ControllerRegister.addWithMethodParams()
}


ControllerRegister.addWithMethodParams(patten string, ci ControllerInterface) {
    route :=&ControllerInfo{}
    route.pattern = pattern
    route.methods = map[string]string
    route.controllerType = reflect.ValueOf(c)
    route.initalize  = execController
    route.methodParams = methodParams
    self.addToRouter(method,patten,route)
}


ControllerRegister.addToRouter(method,patten,r *ControllerInfo) {
    t :=&Tree{};
    t.AddRouter(pattern,r)
    ControllerRegister.routers[method]= t
}

```

这里小结beego 的核心流程图如下：
![image](https://raw.githubusercontent.com/wiki/enchoxu/beego/beego_http.jpg)



