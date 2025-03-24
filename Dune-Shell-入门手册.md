# 数据类型

- 常规：
int float string boolean
- 特别：
bytes list map
- 函数:
builtin lambda macro
- 变量：
symbol None

*宏是在可当前作用域生效(当前shell进程）的函数*

# 语法结构

## 字符串

*必须用双引号"", 不能用单引号。因为单引号被用作防止变量覆盖的特殊符号*
"hello"

## 变量

*使用let定义，无须申明类型，自动推断类型，引用时不加$:*
`let msg = "hello";
echo msg`

*防止变量覆盖*
`let cat = 5;
'cat a.txt`

*别名*
`let cat = 'bat`

*利用let，不仅可以定义变量为字符串，函数，宏, 命令，还可以重载操作符*
`let ++ = x -> x + 1;
++ 3
`
## 操作符
通过`ops`命令查看

*所有操作符 两侧必须有空格*
### 注释
和bash一样用#注释行

### 运算符

- 数学运算 + - * // %
`x + y`

- 逻辑运算 && || !
- 比较运算 == != > >= < <=
- 重复运算 *
_可用*让字符串,列表，重复多次，类似python用法_
`echo "+" * 3`
`[3,5,7] * 3`

### 管道
`echo "hello world" | wc -c `
`"1 + 2" | dunesh`

### 重定向
- 读取 <<
- 输出 >> 
- 追加输出 >>>

`1 + 2 >> result.txt`

## 子命令

用括号表示子命令,子命令不新建进程
`echo (len [5,6])`

## 参数：并列

`echo 1 2 + 3`

## 函数

### 匿名函数
- lambda，使用箭头
`x -> x + 1`
`x -> y -> {x + y}`

- macro，匿名宏（在当前作用域有效）：
`x ~> x + 1`
### 命名函数

使用let定义变量，作用域为当前进程。值可以接收函数

`let sum = x -> y -> {x + y}`
*在交互环境中，执行函数时如未传递参数，默认会传入当前路径*

## 列表
`[1,2,"test"]`
`0 to 5`

用@索引：
`[1,2,3]@0`

## 字典

`{x:0, y: 1}`

用@索引：
`{x:0, y: 1}@x`

## 语句

- 语句块用 `{}` 表示, 可以隔离变量作用域。
- 语句用 `;` 分割

所有语句需以分号分隔（;）。
代码块内的最后一条表达式无需分号。
脚本末尾的语句也无需分号。

### 多行语句
```bash
let x = {
  let y = 3;
  y * 2
}
```

### 条件语句if
```bash
if True 1 else if False 2 else 3

if x > y {
  echo " x bigger than y"
} else {
  echo " not greater"
}
```
### 循环语句for
```bash
for item in [1, 2, 4] {
  echo item
}

for x in 0 to 5 {
  echo x
}
```

### 延迟表达式
```bash
let sum = '(x + y)
let x = 5
let y = 6
echo (eval sum)
```
• 别名
`let cat = 'bat`

# 内置函数

通过 `help builtin` 命令查看。

> 控制台操作
+ echo
+ print
+ println

- input
- cd
- prompt
- incomplete_promt
`let x = input "your choice:"`

+ help
+ exit
+ quit

> 对表达式的操作
+ `unbind` 取消变量
+ `eval` 执行表达式字面量代表的函数
+ `str` 获取表达式的字面量
+ `report` 同str

> 对列表的操作
- `len` 返回 列表/字典/字符串 的长度
- `chars` 字符串转为 单字符列表
- `lines` 字符串按行分割为列表
- `insert` 列表插入
`insert [1,2,4] 2 3`

•经测试下列内置函数无效
- `neg`
- `add`
- `sub`
- `div`
- `mul`
- `rem`
- `range`
- `remove`
- `index`
- `and`
- `or`
- `not`
- `eq`
- `neq`
- `lt`
- `gt`
- `lte`
- `gte`

> 帮助文件未列出的

- pwd
- clear
- join 列表转字符串



# Lib库

通过 `help lib` 命令查看。
使用时需要通过 lib_name@fn_name 的方式引用。

## math

通过 `math` 命令查看。
- E
- PI
- TAU
- cbrt
- iseven
- isodd
- pow / log / log10 / log2 / ln
- sin / asin 等三角函数

`math@pow 2 3`

## string

通过 `string` 命令查看。
- isalpha
- isalphanumeric
- isnumeric
- isws 是否为空字符串
- split 字符串分割

`string@split "," "hi,you are,welcome here"`

## time
通过 `time` 命令查看。
- now
- sleep

now:
`time@now()`

sleep in miniseconds:
`time@sleep 1000`

## rand
通过 `rand` 命令查看。
- int
- choose
- shuffle

- int：产生随机整数
`rand@int 1 10`

- choose：列表中随机选择一个
`1 to 10 | rand@choose`

- shuffle: 随机打乱列表
`1 to 10 | rand@shuffle`

## os
通过 `os` 命令查看。

`os@family`

## fs
- canon 相对路径转绝对路径
- dirs@home 家目录

- ls
- isdir
- isfile
- exists

- mkdir

- cp
- mv

- rm
- rmdir 删除空目录

- read
- write

通过 `fs` 命令查看。
`fs@canon .`
`fs@exists "a.txt"`
`fs@read "b.txt"`

## fn
通过 `fn` 命令查看。
> curry map filter reduce
TODO: curry ? reduce?

`fn@map(x -> x _ 2) [2,5,8]`
`[3,5,7] | fn@map (x -> x _ 2)`

## fmt

通过 `fmt` 命令查看。
`fmt@red "red text"`

## widget
通过 `widget` 命令查看。
> create joinx joiny

## console
通过 `console` 命令查看。
> width height title write clear 
`console@width()`

`console@title "My-title"`

`console@wirte 5 6 "Text"`

## shell
通过 `shell` 命令查看。

some about info

## parse
通过 `parse` 命令查看。

• expr
TODO: expr?
• json
• toml

## 其他正在路上的库
### 新库：

> - dict
+ flatten
+ items
+ keys
+ values
+ insert
+ remove
+ has?
+ len
+ from-items
+ union
+ intersect
+ difference

> - list
+ head
+ tail
+ chunk
+ cons
+ append
+ len
+ rev
+ range
+ foldl
+ foldr
+ zip
+ unzip
+ take
+ drop
+ split-at
+ nth

> - log
+ level
+ set-level
+ get-level
+ disable
+ enabled?
+ info
+ debug
+ error
+ trace
+ echo

> sys
- parse
- quote
- eval
- exec
- cd
- cdw
- include
- import
- env
- set
- unset
- defined

### 即将完善的库（增加函数）：
> - string
+ to-string
+ caesar
+ len
+ get-width
+ to-lower
+ to-upper
+ to-title
+ is-lower
+ is-upper
+ is-title
+ join
+ lines
+ chars
+ words
+ paragraphs
+ split-at
+ trim
+ trim-start
+ trim-end
+ replace
+ starts-with
+ ends-with
+ contains

> math
- max
- min
- fact
- floor
- ceil
- round
- abs
- trunc
- sinh 等
- sum
- product
- fact
- lsh 等

> fn
- id
- const
- flip
- apply
- ?

> fs
- tree
- head
- tail
- glob

> console
- cursor@move-up 等cursor控制
- keyboard@read-key 等键盘控制

> error
- try
- codes

> shell
- suggestion
- prelude

# 脚本

- 函数，宏，命令的参数必须显式传递，若空用（）替代。 如
`ls ()`

