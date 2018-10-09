环境搭建      
win设置环境变量
1.git安装
2.go安装
3.vscode安装  go插件安装 扩展



linux系统+环境


go 安装包安装  go环境变量配置     go是一个编译型编程语言，python是一种解释型语言



vscode安装  go扩展 安装  ，写一个简单的helloworld 程序 安装go的相关程序

go语言特性
天然并发性  内置并发  从语言层面 支持并发

goroute 轻量级线程

利用多核cpu 全量使用硬件性能
基于CSP（） 模型实现  goroute  使用管道传输信息  线程区别，goroute 并发执行。每个goroute 是单独调度的

管道 channel  类似与 linux 的pipe
多个goroute之间通过 channel进行通信  

goroute 之间的通信  channel  管道   单例模式下的全局变量。

支持任何类型


csp模型  就是 goroute+channel 


管道的规则 就是 队列   先进先出规则


go build　　编译后 变成可执行文件   配置 GOPATH   src  项目文件   模块文件   自己写代码的文件夹   GOROOT GO的安装目录

包 之外有权限控制   大小写控制

gofmt  pipe.go  格式化代码
gofmt -w pipe.go 
灵活的使用 go代码


pipe:=make(chan int,3)

等价于  var pipe chan int
pipe=make(chan int,3)


变量和全局变量

包与包之间导入   全局变量 首字母大写   私有变量首字母小写，  变量在函数声明

导入包的时候 只是想初始化  前边加 _    可以起别名来引用 变量和函数

var Name String
var age int   声明

函数中 进行赋值  和java 不同  变量赋值不能在函数之外   所有的执行语句必须在 函数内

=和:= 的区别    

=是在声明变量的时候 赋值 但是不会执行，   age:=10  这是一个执行语句

包别名的应用

例子
import(
a "add"     别名a    使用第三方包的时候 命名不是很规范  我们可以起一个别名 方便自己调用和查看代码
fmt "fmt"
)



go 文件中的 func init(){}  初始化函数   在main函数调用之前执行 ，通常进行数据的初始化

不通的包   变量名一样的问题？  包名.变量名 的使用方式 所以 是不通的变量 

执行顺序

main  导入   add包   add导入 test包   

执行顺序   先执行  test  在执行  add   在执行 main （ 先初始化 全局变量  在执行 init函数   ）  引入的总是先执行




go中函数和常量的学习     函数是函数  变量是变量   初始化执行需要在函数中写
变量首字母大写代表的是 公有变量
变量首字母小写  代表的  私有变量



函数的声明和注释
函数声明   func 函数名字 （参数列表）(返回值列表){}

注释   单行注释    //     多行注释 /* */

常量 只读   在编译时已经确定都不可变 ，

变量可读科协

例子
const 只能修饰boolean  number（int  浮点  complex） string

const b = "hello world"



const(
a=0
b=1
c=2
)

专业写法
const(
a=iota
b
c
d
e
)

获取当前时间的秒数 
second:=time.Now().Unix()

for{
}for循环 死循环


变量
例子
var indentifier type     var关键字声明变量 
var(
a int
b string
c bool
d=8
e="hello world"
)
 


值类型和引用类型

值类型  ：变量直接存储值   内存通常在栈中分配  int float    bool   以及数组和 struct  结构体

引用类型：变量存储的是一个地址  这个地址存储最终的值 内存同行藏在堆上保存  ，GC回收

引用类型： 指针，slice  map  chan

指针的使用

a:=5

&a  取a的地址   传递给    b *int   int类型的指针   赋值的时候   *b=10   *取地址中存取的值 在赋值

堆和栈的区别
引用类型的值 是存储在堆中的
值类型的值 是存储在栈中的  变量区  在go中   几kb   c语言中  1M   （一般是局部变量的使用）

队列  先进先出
栈   先进后出    性能最高

例子 交换两个变量的值

func swap(a *int,b *int){
	c:=*a
	*a=*b
	*b=c
}

func main(){
	a:=4
	b:=5
	swap(&a,&b)

}

