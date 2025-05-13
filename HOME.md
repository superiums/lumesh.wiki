# Lumesh wiki
# [中文版wiki 请点这里](HOME-cn.md)

__a lighting shell__

- write like `python`/`js`
- works like `bash`
- runs like **light**
- stays like **air**
- flows like **water**

![logo](assets/lumesh.png)

## Take a glance

### interactive
- auto complete
> + complete with executable cmds
> + complete with path
> + complete with history

| ![complete](assets/complete-cmd.png) | ![complete](assets/complete-path.png) |
|------------------------|------------------------|

 + *with AI*

|          AI complete          |         error hint           |
|------------------------|------------------------|
| ![complete](assets/ai.png) | ![complete](assets/errhint.png) |


- error hint
detailed error error hint. as shown above.

### highlight

| ![highlight](assets/highlight0.png) | ![highlight](assets/highlight1.png) |
|------------------------|------------------------|

### performance

* memery usage

|          lume          |         fish           |
|------------------------|------------------------|
| ![mem_lume](assets/mem_lume.png) | ![mem_fish](assets/mem_fish.png) |
|          bash          |         dash           |
| ![mem_bash](assets/mem_bash.png) | ![mem_dash](assets/mem_dash.png) |


* loop test

|          lume          |         fish           |
|------------------------|------------------------|
| ![time_lume](assets/time_lume.png) | ![time_fish](assets/time_fish.png) |
|          bash          |         dash           |
| ![time_bash](assets/time_bash.png) | ![time_dash](assets/time_dash.png) |

_fish was unable to finish 1,000,000 times circle._

```mermaid
graph TD;
    A[柱状图] --> Lume(418)
    A --> Bash(5237)
    A --> Dash(4906)
    A --> Fish(42399)
```

| ![highlight](assets/mem_chart.png) | ![highlight](assets/time_chart.png) |
|------------------------|------------------------|

### syntax

the snytax is user-friendly.

- direct math
```bash
 6 / 3
 5 - 1
 1+2^3*2
```

- work with vars
```bash
let a = (2+3)*5
print "a=" a

let b,c = 1,2     # multi assign supported
println b c
println(b,c)      # also works
```

- work with array list
```bash
let arr = [10, "a", True]
let arr_b = 0..10

# index
arr[0]       # → 10
arr_b.1

# slice
arr[1:3]     # → ["a", True]（left close right open）
arr[::2]     # → [10, True]（step is 2）
arr[-1:]      # → True（support negative slice）

# nested
[1,24,5,[5,6,8]][3][1]     # 6
```

- work with map
```bash
let dict = {name: "Alice", age: 30}

# index
dict[name]
dict.name
```

- if statement
```bash
if a>0 && b==0 {
   print OK
}else{
   print BAD
}
```

- match statement
```bash
match a {
 10 => print "ten",
 20 => print "twenty"     # comma is optional
 _ => print other
}
```

- other statement
also *For, While, Loop* supported.
conditional assign: *a?b:c*
lazy assign: `let a := b + c`

- lambda expression
```bash
let addone = x -> x+1
let add = (x,y) -> x+y

addone(2)
add(3,4)
```

- function
```bash
fn add(x,y=0,*other){     # support default value, and params collector
 x+y+len(other)
}

add(3)
add(3,4)
add(3,4,5,6,7)
```

- error catch

```bash
let e = x -> print x
3 / 0 ?: e               # you could use a function to catch and deel with errors

3 / 0 ?.                 # aslo, you may like to ignore it.
3 / 0 ??                 # aslo, you may like to display it on stderr.
3 / 0 ?+                 # aslo, you may like to merge it to stdout.
3 / 0 ?!                 # aslo, you may like to use error as result, useful to pipe errors out.

3 / 0 ?: 0               # give a default value while failing
```
error catch could be use in expression and whole function declare.

- smart pipes
**Smart pipelines** that can automatically adapt to input and output formats, intelligently supporting byte pipelines and **structured data pipelines**.

see handbook for more details.

## Handbook

 - [syntax](syntax.md)
 - [语法手册](syntax-cn.md)

## Tests

 - [syntax-test](https://codeberg.org/santo/lumesh/raw/branch/main/src/tests/op-test.lsh)
 - [benchmark-test](https://codeberg.org/santo/lumesh/raw/branch/main/src/tests/benchmark.lsh)
 - [benchmark-bash-test](https://codeberg.org/santo/lumesh/raw/branch/main/src/tests/benchmark.sh)
