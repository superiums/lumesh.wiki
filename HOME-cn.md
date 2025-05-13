## [wiki in English, click here](HOME.md)

# Lumesh 中文 wiki

__a lighting shell__

- 写起来像 `python`/`js`
- 用起来像 `bash`
- 跑起来像 **光**
- 放那里像 **空气**
- 动起来像 **流水**

![logo](assets/lumesh.png)

## 快速概览

### 交互
- 自动补全
   * 可执行命令补全
   * 路径补全
   * 历史命令补全

| ![complete](assets/complete-cmd.png) | ![complete](assets/complete-path.png) |
|------------------------|------------------------|


   * *AI 自动补全*

|          AI complete          |         error hint           |
|------------------------|------------------------|
| ![complete](assets/ai.png) | ![complete](assets/errhint.png) |

- 细致的错误提示
如上方右图。


### 语法高亮

| ![highlight](assets/highlight0.png) | ![highlight](assets/highlight1.png) |
|------------------------|------------------------|
### 性能

 * 内存使用

|          lume          |         fish           |
|------------------------|------------------------|
| ![mem_lume](assets/mem_lume.png) | ![mem_fish](assets/mem_fish.png) |
|          bash          |         dash           |
| ![mem_bash](assets/mem_bash.png) | ![mem_dash](assets/mem_dash.png) |


 * 循环测试

|          lume          |         fish           |
|------------------------|------------------------|
| ![time_lume](assets/time_lume.png) | ![time_fish](assets/time_fish.png) |
|          bash          |         dash           |
| ![time_bash](assets/time_bash.png) | ![time_dash](assets/time_dash.png) |

_其中fish无法成功完成百万次循环_

* 测试结果

_由于fish无法完成百万次任务，我们取值它完成一半任务的时间_
| ![highlight](assets/mem_chart.png) | ![highlight](assets/time_chart.png) |
|------------------------|------------------------|

### 语法

语法友好易用。

- 直接数学运算

```bash
 6 / 3
 5 - 1
 1+2^3*2
```

- 变量
```bash
let a = (2+3)*5
print "a=" a

let b,c = 1,2     # 支持多变量赋值
println b c
println(b,c)      # 也可以
```

- 数组/列表
```bash
let arr = [10, "a", True]
let arr_b = 0..10

arr[0]       # → 10
arr_b.1

# 切片操作
arr[1:3]     # → ["a", True]（左闭右开）
arr[::2]     # → [10, True]（步长2）
arr[-1:]      # → True（切片支持负数索引）

# 复杂嵌套
[1,24,5,[5,6,8]][3][1]     # 显示6
```

- 映射/字典
```bash
let dict = {name: "Alice", age: 30}

# 基础访问
dict.name
dict[name]
```

- if条件语句
```bash
if a>0 && b==0 {
   print OK
}else{
   print BAD
}
```

- match匹配语句
```bash
match a {
 10 => print "ten",
 20 => print "twenty"     # 逗号是可选的
 _ => print other
}
```

- 其他语句
同时支持 *For, While, Loop* 等循环语句.
条件赋值语句 *a?b:c*
延迟赋值语句 `let a := b + c`

- lambda表达式
```bash
let addone = x -> x+1
let add = (x,y) -> x+y

addone(2)
add(3,4)
```

- function函数
```bash
fn add(x,y=0,*other){     # 支持默认参数，支持剩余参数收集
 x+y+len(other)
}

add(3)
add(3,4)
add(3,4,5,6,7)
```

- error catch

```bash
let e = x -> print x

3 / 0 ?: e # 你可以使用函数来捕获和处理错误

3 / 0 ?. # 你也可以选择忽略它。
3 / 0 ?? # 你也可以选择在 错误输出 上显示它。
3 / 0 ?+ # 你也可以选择将其合并到 标准输出。
3 / 0 ?! # 你也可以选择将错误作为结果使用，这对错误重定向很有用
3 / 0 ?: 0 # 在失败时给出默认值

```
错误捕获可以在表达式和整个函数声明中使用。

- 智能管道

**智能管道**可以自动适应输入和输出格式，智能支持字节管道和 *结构化数据管道*。

更多详细信息，请参见手册。

## 手册

 - [syntax](syntax.md)
 - [语法手册](syntax-cn.md)

## 测试脚本

 - [syntax-test](https://codeberg.org/santo/lumesh/raw/branch/main/src/tests/op-test.lsh)
 - [benchmark-test](https://codeberg.org/santo/lumesh/raw/branch/main/src/tests/benchmark.lsh)
 - [benchmark-bash-test](https://codeberg.org/santo/lumesh/raw/branch/main/src/tests/benchmark.sh)
