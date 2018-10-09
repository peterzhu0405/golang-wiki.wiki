函数声明和注释
函数声明：func  函数名名字（参数列表）(返回值列表){}
注释，两种注释  单行注释     多行注释 /**/

文件名与关键字与标识符
标识符：以字母下划线开头，大小写敏感，
保留关键字
go  for  if   break chan  const  func  interface  map  struct  switch   var  return import package   range   else  case
go程序基本结构
package main
import (
 bieming "fmt"
)
func main(){
fmt.Println("hello world")
}

常量和变量
var  变量   
const  常量  永远只读 不能修改

例子：
const b string="hello world"
const b ="hello world"
const Pi=3.1415926
const a=9/3
常用的两种写法
const(
a=iota  //1
b   //2
c   //3
d   //4
)
const(
a=1
b=2
c=3
d=4 
)

变量  语法  var  identifier type
例子
var a int
var b string
var c bool
var d int=8  不是执行赋值  是默认值
var(
a int
b string="hello world"
c bool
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

变量的作用域
在函数内部声明的变量是 局部变量  
函数外部声明的变量 是全局变量   首字母大写 是公共变量  首字母小写 是私有变量
｛｝ 包围的是代码块   声明的变量 在语句块之外是不能访问的
========================================================================
数据类型和操作符
bool类型  只能存 true 和false
相关操作符号 ！ && ｜｜   非   与   或

数字类型   int  int8  int16 int32 int64    1   2   4   8  个字节   uint8  uint16 uint32 uint64   无符号整数 
float32 float64 浮点数
类型转换  type(variable)    var a int=8    var  b int32=int32(a) 只有同一类型的操作
字符类型   var a byte
字符串类型  var str string
字符串表示方式    ""   ''   双引号   单引号

逻辑操作符  ==   ！= <  >  <=   >=  
数学操作符   +  -  *   /   %  取余






























字符串类型