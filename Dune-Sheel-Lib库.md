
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


