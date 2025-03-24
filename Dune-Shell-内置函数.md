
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

