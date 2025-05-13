# Lumesh Shell Syntax Manual

---

## 1. Basic Syntax Structure

### 1. Variable Declaration and Assignment
- **Variable Declaration**: Use `let` keyword, supports multiple variables declaration. Types are automatically assigned based on values.
  ```bash
  let x = 10                 # Single variable
  let a, b = 1, "hello"      # Multiple variables with individual values (right side expressions must match)
  let a, b, c = 1            # Multiple variables with same value
  let a = b = 1              # Chained assignment
  ```

- **Assignment Operators**:
  - `=`: Normal assignment.
  - `:=`: Lazy assignment (stores expression as reference).
  ```bash
  x := 2 + 3  # Lazy evaluation, stores expression instead of result
  echo x      # Output: 2+3
  eval x      # Output: 5
  ```
- **Delete Variable**: Use `del`.
  ```bash
  del x
  ```
- **Using Variables**: No need for $, directly use `echo a x`.

- **Check Variable Type**:
  ```bash
  let a = 10
  type a                   # Integer
  type a == "Integer"      # True
  ```

**Edge Cases**:
<!-- - In strict mode (`-s`), variables must be initialized, otherwise error. -->
- In multiple variables declaration, right side expressions must match left variables count or provide single value, otherwise throws `SyntaxError`.

### 2. Data Types
- **Basic Types**:
  | Type       | Example                     |
  |-----------|--------------------------|
  | Integer     | `42`, `-3`               |
  | Float       | `3.14`, `-0.5`           |
  | String      | `"Hello\n"`, `'raw'`      |
  | Boolean     | `True`, `False`           |
  | List        | `[1, "a", True]`          |
  | Mapping (Dictionary) | `{name: "Alice", age: 30}`|
  | `None`      | `None`                    |

- **Complex Types**:
  | Type       | Example                     |
  |-----------|--------------------------|
  | Variable  | `x`                    |
  | Function  | `fn add(x,y){return x+y}`    |
  | Lambda    | `let add = (x,y) -> x + y`  |
  | Builtin   | `math@floor`  |

- **String Rules**:
  - Double quotes support escape sequences (e.g., `\n`), single quotes are raw strings.

  ```bash
  let str = "Hello\nworld!"   # Outputs two lines, no visible \n
  let str2 = 'Hello\nworld!'  # Outputs one line, literal includes \n
  ```

**Edge Cases**:
- Backslashes in single quotes are treated literally (e.g., `'Line\n'` outputs `Line\n`)
- Undefined escape sequences throw errors:
  ```bash
  echo "Hello\_"

  [PARSE FAILED] syntax error: invalid string escape sequence `\_`
        |
      1 | echo "Hello\_"
        |
  ```

### 3. Scope Rules
- lambda and function create child environment scope
- Child scope inherits parent variables but won't modify parent scope

---

## 2. Operator Rules

### 1. Operator Categories and Precedence
**From highest to lowest precedence** (Smaller number means higher priority)

| Precedence | Operator/Structure              | Example/Description                  |
| --- | ------------------- | ---------------------- |
| 1   | Parentheses `()`             | `(a + b) * c`          |
| 2   | Function call, List `[]`        | `func(arg)`, `[1, 2]`   |
| 3   | Unary operators `!`, `-`, `__..`  | `!flag`, `-5`          |
| 4   | Power operator `^`            | `2 ^ 3`               |
| 5   | Multiplication/division/modulus `*`, `/`, `%`, `_*..` | `a * b % c`            |
| 6   | Addition/subtraction `+`, `-`, `_+..` | `a + b - c`            |
| 7   | Comparison `==`, `!=`, `>` etc | `a > b`                |
| 8   | Logical AND `&&`            | `cond1 && cond2`       |
| 9   | Logical OR `||`             |                        |
| 10  | Ternary operator `? :`      | `cond ? t : f`         |
| 11  | Assignment `=`, `:=`      | `x = 5`, `let y := 10` |
| 12  | Pipeline `|`               | `ls | sort`               |
|     | Redirection `<<` `>>` `>>>` | `date >> /tmp/day.txt`      |

Pipeline and redirection have same precedence, logical operators have higher precedence than pipeline/redirection.

### 2. Spacing Rules
| Operator Type         | Spacing Requirement                | Example                    |
|-------------------|---------------------------|-------------------------|
| Regular operators   | Should have spaces on both sides   | `a + b` `x <= 10`       |
|                   | Non-strict mode allows no space for some symbols  | `a+b` `x<=10` `a=5`      |
|                   | `-` and `/` should have spaces    | `b-3` becomes string, `3-b` subtraction |
| Custom operators    | Must start with `_` and have spaces | `x _*+ y` `a _?= b`     |
|                   | Postfix operators must start with `__` and have spaces | `x __*+`     |
| Prefix operators    | Space before or start of line, no space after | `!x`  `-7`                 |
| Infix operators     | No space before/after | `dict.key`   `1..9`      |
| Postfix operators   | No space before/after | `func(a)`   `array[i]`      |
|                     | May be deprecated in future, not recommended | `a++`   `a--`      |

For increment, use `a += 1` instead of `a++`
`--` is typically used for shell arguments

**Custom Operators**:
- Custom operators start with `_`, can only contain symbols, not numbers or letters
- Custom unary operators start with `__`, e.g., `__+`, same precedence as unary operators, only for postfix
- Custom +-level operators start with `_+%`, e.g., `_+%`, same precedence as `+` `-`
- Custom *-level operators start with `_*`, e.g., `_*-`, same precedence as `*` `/`

```bash
let __++ = x -> x + 1;
3 __++
```

**Edge Case**:
- `x++y` invalid, `x+++y` valid

### 3. Implicit Type Conversion
Numeric operations automatically convert to higher precision type.
When operating different types, always try to convert to first operand's type.

```bash
# Non-strict mode
3 + "5"                        # → 8 (converted to integer)
"10" + 2                       # → "102" (converted to string)
"10" * 2                       # → "1010" (string repetition)
[1,2,3] + 5                    # → [1,2,3,5]
[2,3] - 2                      # → [3]
{name:wang, age:18} - name     # → {age:18}
```

### 4. Special Operation Behaviors
```bash
5 / 2           # → 2 (integer division)
5.0 / 2         # → 2.5
```
_You can use * for string repetition, similar to Python_
`echo "+" * 3`

_You can use * to multiply list elements with second operand_
`[3,5,7] * 3`

**Edge Case**:
- Division by zero throws error

### 5. Pipeline
- `|` Smart pipeline: automatically reads from expression result or stdout, passes to next command's stdin or appends to function arguments
- `|>` Pipeline to last argument of right-side function

`cmd1 | cmd2 | ...`

### 6. Redirection
- `<<` Read
- `>>` Append output
- `>>!` Overwrite output
`1 + 2 >> result.txt`

*Error redirection: Combine with error handling operators*
See Error Handling section for details.

| Redirection Type         | Lume                | Bash                    |
|-------------------|---------------------------|-------------------------|
| Standard output append    | cmd >> out.txt            | cmd  >> out.txt      |
| Standard output overwrite | cmd >>! out.txt            | cmd  > out.txt      |
| Error redirected to stdout |  cmd ?! >> out.log    | command 2>&1 >> out.log       |
| Separate error output     |  cmd ?? >> out.log    | cmd 2>> out.log       |
| Combine stdout and stderr |  cmd ?+ >> out.log    | cmd >> out.log 2>&1        |

---

## 3. Array and Dictionary Indexing

### 1. Array Operations
```bash
let arr = [10, "a", True]
let a = 0..100
# Basic indexing
arr@0
arr.1
arr[1]

arr[0]       # → 10

# Slicing
arr[1:3]     # → ["a", True] (left-closed right-open)
arr[::2]     # → [10, True] (step 2)
arr[-1:]      # → True (negative indices supported)

# Nested access
[1,24,5,[5,6,8]][3][1]     # Outputs 6
```

**Edge Cases**:
- Out-of-bound array index triggers `out of bounds` error
- Negative indices supported for slicing
- Indexing non-indexable object triggers:
`[ERROR] type error: expected indexable type (list/dict/string), found symbol`

### 2. Dictionary Operations
```bash
let dict = {name: "Alice", age: 30}

# Basic access
dict@name
dict.name
# dict["name"]     # → "Alice"
# dict.name        # → "Alice" (shorthand)
```

**Edge Cases**:
| Scenario                          | Behavior                           |
|------------------------------|--------------------------------|
| Access non-existent array index | Triggers `[ERROR] key `x` not found in map` error            |
| Index non-dictionary object   | Triggers `[ERROR] not valid index option` error  |
| Index undefined symbol        | Returns string (filename operation is most common) |

---

## 4. Statements

1. **Statement Blocks**
   Use `{}`. Typically for flow control.

2. **Subcommand Groups**
   Parentheses execute as subcommand, doesn't create new process or isolate variable scope.
   `echo (len [5,6])`

3. **Statement Separation**
   Use `;` or `Enter` to separate:
   - **Line Break**: `;` or newline
   - **Line Continuation**: Use `\` + newline for multi-line:
   ```bash
   let long_expr = 3 \
                + 5  # Equivalent to "3 + 5"

   let long_str = "Hello
                   World"  # Equivalent to "Hello\n World"
   ```
Note: No need for line continuation inside quotes.

---

## 5. Control Structures

1. **Conditional Statements**
   - **If Statement**
   Supports nesting:
   `if cond1 { ... } else if cond2 { ... } else { ... }`

   No `then` keyword, code blocks use `{}`:
   ```bash
   if True {1} else {if False {2} else {3}}

   if x > 10 {
       print("Large")
   } else if x == 10 {
       print("Equal")
   } else {
       print("Small")
   }
   ```

   - **Match Statement**
   Replaces bash switch:
   ```bash
   let x = "a"
   match x {
     "b" => echo "is letter",
      _  => echo "is others"
   }
   ```

2. **Loops**
   - **For Loop**:
     ```bash
     for i in 0..5 {    # Outputs 0,1,2,3,4
         print(i)
     }

     for i in [1,5,8] { print i }
     ```
   - **While Loop**:
     ```bash
     let count = 0
     while count < 3 {
         print(count)
         count = count + 1
     }
     ```

3. **Statement Expressions**
   - Control statements can also act as expressions:
   ```bash
   let a = if b>0 {5} else {-5}
   ```

   - Ternary Expression
   ```bash
   a = c>0 ? t : f
   ```
   Supports nesting.

   - Range Expression
   Use `..` with no space around, supports variable expansion:
   ```bash
   0..10
   # Equivalent to
   [0,1,2,3,4,5,6,7,8,9]
   # Equivalent to
   let a=0
   let b=10
   a..b
   ```

---

## 6. Functions

1. **Function Definition**
   - Use `fn` keyword, supports *default parameters* and *rest parameter collection*:
   ```bash
   fn add(a,b,c=10,*d) {
      return  a + b + c + len(c)
   }

   # Equivalent to:
   fn add(a,b,c=10,*d) {
      a + b + c + len(c)
   }

   echo add(2, 3)  # Output: 5
   echo add(2,3,4, 5)  # Output: 10
   ```

2. **Lambda Expressions**
   - Defined with `->`.
   Differences from normal functions:
      + No default parameters or return statement
      + Supports partial application, returns subsequent lambda
   Both inherit current environment variables and run in isolated environment.

   ```bash
   let add = (x,y) -> x + y
   ```

4. **Function Calls**
   Differentiating function calls from command execution:
   ```bash
   # Test case 6: Function-command name conflict
   fn ls() { echo "My ls" }
   ls -l                # Executes system command ls
   ls()                 # Calls function
   ls! -l               # Using ! suffix, function call syntax sugar
   ```

   ### Function Call
   ```bash
   # Custom function call
   add(3,5)
   # Or
   add! 3 5   # Note: ! suffix required to differentiate from command
   ```

   ### Command Call
   ```bash
   ls -l
   ```

   ### Built-in Commands
   All three forms supported:
   ```bash
   fmt.red(msg)
   fmt.red! msg
   fmt.red msg
   ```

**Edge Cases**:
- New function definitions override existing ones with same name
- Parameter count mismatch throws error:
`[ERROR] arguments mismatch for function `add`: expected 3, found 1`

---

## 7. Error Handling

- **Error Handling**: `?:`
Statement followed by `?: expr`, where expr can be a lambda accepting an Error object (Map type with `code`, `msg`, and `expr` properties):
```bash
6 / 0 ?.    # Ignore error
6 / 0 ?+    # Print error to stdout
6 / 0 ??    # Print error to stderr
6 / 0 ?!    # Use error message as result

let e = x -> echo x.code
6 /0 ?: e   # Handle error with function/lambda
```

**Tips**
Use error handling to provide default values:
```bash
let e = x -> 0
let result = 6 /0 ?: e
echo result              # Output default: 0

# Equivalent
let result = 6 /0 ?: 0
echo result              # Output default: 0
```

---

## 8. Execution Modes

1. **REPL Interactive Mode**
   - Interactive user interface with syntax highlighting
   **Shortcuts & Commands**:
   - `Tab`: Auto-completion:
     + First word: matches executable commands
     + Path-related: triggers path completion
     + More than 2 words: triggers AI completion
     _AI requires configuration first_
   - `Right`: Accept completion suggestions
   - `Ctrl+D`: EOF
   - `Ctrl+C`: Cancel operation
   - Special commands: `cd`, `exit`, `clear`

   **History**: Saved in config directory
   - `UP`, `DOWN`: Navigate history

2. **Script Parsing Mode**
   Run script: ```lume ./my.lsh```

3. **Login Shell Mode**
   Configure environment variables in config file similar to .bashrc

4. **Strict Mode**
   - Variables must be declared with `$` prefix
   - Variables must be declared before use
   - No type conversion allowed
   - Non-strict mode allows direct variable access without `$`

---

## 9. Parameters and Environment Variables

1. **Command-line Arguments**:
   - Accessed through `argv` list:
   ```bash
   # Run lumesh script.lsh Alice tom
   echo argv  # Output: "[Alice, tom]"
   echo argv@0  # Output: "Alice"
   ```

2. **Environment Variables**
   ```bash
   PATH             # System environment variable
   HOME             # System environment variable

   env              # List all environment variables
   IS_LOGIN         # Is login shell?
   IS_INTERACTIVE   # Is interactive mode?
   IS_STRICT        # Is strict mode?
   ```

---

## 10. Configuration File
```bash
# Login mode config
if IS_LOGIN {
    let PATH = "/usr/local/bin:/usr/bin:/bin"
}

# Interactive mode config
if IS_INTERACTIVE {
    let IS_STRICT = true
    # let LUME_WELCOME= "Welcome to Lumesh!"

    # Disable direct printing if needed
    # let LUME_PRINT_DIRECT= False

    # STARSHIP prompt config
    # let STARSHIP_SHELL =

    # Configure local AI endpoint
    let LUME_AI_CONFIG = {
        host: "localhost:11434",
        complete_url: "/completion",
        chat_url: "/v1/chat/completions",
        complete_max_tokens: 10,
        chat_max_tokens: 100,
        model: "",
        system_prompt: "you're a lumesh shell script helper",
    }

    # Alias config
    alias join = string.join()
    alias chars = string.chars
}
# else {
# Script mode config
# }

# Universal config
```

## 11. Built-in Functions

Use `help` command to view.

> Console Operations
+ echo
+ print
+ println
+ debug

- input
- cd

`let x = input "your choice:"`

+ help
+ exit

- pwd
- clear

> Expression Operations
+ `eval` Execute expression literal (isolated environment)
+ `exec` Execute in current environment
+ `report` Show expression value
+ `str` Convert to String
+ `int` Convert to Integer

> List Operations
- `len` Return length of list/dictionary/string
- `insert` Insert into list
`insert [1,2,4] 2 3`

### Built-in Libraries

Example:
> Time
- `time.seconds()` Seconds passed today
- `time.stamp()` Unix timestamp (seconds)
- `time.stamp-ms()` Unix timestamp (milliseconds)

Use `lib_name@fn_name` to reference.

See [Built-in Lib Library](lib.md) for details.

By following this manual, users can master Lumesh's core syntax and edge cases. Practice in REPL is recommended for better understanding.
