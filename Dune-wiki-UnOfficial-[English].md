# Dune Shell Wiki  
Based on Dune v0.1.9  

## Data Types  
- **Primitive**:  
  `int`, `float`, `string`, `boolean`  
- **Special**:  
  `bytes`, `list`, `map`  
- **Functions**:  
  `builtin`, `lambda`, `macro`  
- **Variables**:  
  `symbol`, `None`  

*Macros are functions that take effect in the current scope (current shell process).*  

---  

## Syntax  

### Strings  
*Must use double quotes `""`; single quotes `''` are reserved for preventing variable expansion.*  
```rust  
"hello"  
```  

### Variables  
*Declared with `let`; type inference is automatic. Reference variables without `$`:*  
```rust  
let msg = "hello";  
echo msg  
```  

*Prevent variable expansion with single quotes:*  
```rust  
let cat = 5;  
'cat a.txt  
```  

*Aliasing commands:*  
```rust  
let cat = 'bat  
```  

*Overload operators via `let`:*  
```rust  
let ++ = x -> x + 1;  
++ 3  # Output: 4  
```  

### Operators  
View all operators with `ops`.  

*All operators require spaces on both sides.*  

#### Comments  
Use `#` for line comments (same as Bash).  

#### Arithmetic Operators  
`+`, `-`, `*`, `//` (integer division), `%`  
```rust  
x + y  
```  

#### Logical Operators  
`&&`, `||`, `!`  

#### Comparison Operators  
`==`, `!=`, `>`, `>=`, `<`, `<=`  

#### Repetition Operator `*`  
*Repeat strings, lists, etc. (similar to Python):*  
```rust  
echo "+" * 3  # Output: "+++"  
[3, 5, 7] * 3  # Output: [3,5,7,3,5,7,3,5,7]  
```  

### Pipes  
```rust  
echo "hello world" | wc -c  
"1 + 2" | dunesh  # Evaluate the string as code  
```  

### Redirection  
- `<<`: Read input  
- `>>`: Overwrite output  
- `>>>`: Append output  

```rust  
1 + 2 >> result.txt  
```  

### Subcommands  
*Use parentheses `()` for subcommands (no new process created):*  
```rust  
echo (len [5, 6])  # Output: 2  
```  

### Argument Chaining  
```rust  
echo 1 2 + 3  # Output: 3 (1 + 2)  
```  

---  

## Functions  

### Anonymous Functions  
- **Lambda** (arrow syntax):  
  ```rust  
  x -> x + 1  
  x -> y -> { x + y }  
  ```  

- **Macro** (current scope only):  
  ```rust  
  x ~> x + 1  
  ```  

### Named Functions  
*Define with `let`; functions are first-class:*  
```rust  
let sum = x -> y -> { x + y }  
```  

*In interactive mode, if no arguments are passed, the current path is implicitly passed.*  

---  

## Lists  
```rust  
[1, 2, "test"]  
0 to 5  # Generate a range [0,1,2,3,4,5]  
```  

*Access via `@` index:*  
```rust  
[1, 2, 3]@0  # Output: 1  
```  

## Maps (Dictionaries)  
```rust  
{ x: 0, y: 1 }  
```  

*Access via `@` index:*  
```rust  
{ x: 0, y: 1 }@x  # Output: 0  
```  

---  

## Statements  

### Blocks and Delimiters  
- Code blocks: `{}` (isolate variable scope).  
- Statements: Separated by `;`.  
  - *Trailing expressions in blocks or scripts do not require `;`.*  

#### Multi-line Blocks  
```rust  
let x = {  
  let y = 3;  
  y * 2  
}  # x = 6  
```  

### Conditionals (`if`)  
```rust  
if True 1 else if False 2 else 3  # Output: 1  

if x > y {  
  echo "x is greater than y"  
} else {  
  echo "x is not greater"  
}  
```  

### Loops (`for`)  
```rust  
for item in [1, 2, 4] {  
  echo item  
}  

for x in 0 to 5 {  
  echo x  
}  
```  

### Deferred Expressions  
*Delay evaluation with `'`:*  
```rust  
let sum = '(x + y);  
let x = 5;  
let y = 6;  
echo (eval sum)  # Output: 11  
```  

*Aliasing commands with deferred evaluation:*  
```rust  
let cat = 'bat  
```  

---  

## Built-in Functions  
View with `help builtin`.  

### Console Operations  
- `echo`, `print`, `println`, `input`, `cd`, `prompt`, `incomplete_prompt`  
  ```rust  
  let x = input "Your choice: ";  
  ```  

- `help`, `exit`, `quit`  

### Expression Operations  
- `unbind`: Remove a variable.  
- `eval`: Evaluate a deferred expression.  
- `str`, `report`: Get the literal string representation of an expression.  

### List Operations  
- `len`: Length of lists, maps, or strings.  
- `chars`: Split a string into a list of characters.  
- `lines`: Split a string into lines.  
- `insert`: Insert into a list.  
  ```rust  
  insert [1, 2, 4] 2 3  # Output: [1,2,3,4]  
  ```  

*The following built-ins are currently non-functional (as tested):*  
`neg`, `add`, `sub`, `div`, `mul`, `rem`, `range`, `remove`, `index`, `and`, `or`, `not`, `eq`, `neq`, `lt`, `gt`, `lte`, `gte`.  

### Unlisted Built-ins  
- `pwd`, `clear`, `join` (list to string).  

---  

## Libraries  
Use `help lib` for details. Call functions via `lib_name@fn_name`.  

### Math  
*View with `math`:*  
- Constants: `E`, `PI`, `TAU`  
- Functions: `cbrt`, `iseven`, `isodd`, `pow`, `log`, `sin`, `asin`, etc.  
  ```rust  
  math@pow 2 3  # Output: 8  
  ```  

### String  
*View with `string`:*  
- Checks: `isalpha`, `isalphanumeric`, `isnumeric`, `isws`  
- Operations: `split`  
  ```rust  
  string@split "," "hi,you are,welcome here"  # Output: ["hi", "you are", "welcome here"]  
  ```  

### Time  
*View with `time`:*  
- `now`, `sleep`  
  ```rust  
  time@now()  # Current timestamp  
  time@sleep 1000  # Sleep for 1 second  
  ```  

### Random  
*View with `rand`:*  
- `int`: Random integer in range.  
- `choose`: Random selection from a list.  
- `shuffle`: Shuffle a list.  
  ```rust  
  rand@int 1 10  # Random integer between 1-10  
  1 to 10 | rand@choose  # Pick a random element  
  1 to 10 | rand@shuffle  # Shuffle the list  
  ```  

### OS  
*View with `os`:*  
- `os@family` (e.g., returns "unix" or "windows").  

### File System (`fs`)  
*View with `fs`:*  
- Paths: `canon` (canonicalize), `dirs@home`  
- Checks: `isdir`, `isfile`, `exists`  
- Operations: `mkdir`, `cp`, `mv`, `rm`, `read`, `write`  
  ```rust  
  fs@canon .  # Absolute path of current directory  
  fs@exists "a.txt"  # Check if file exists  
  fs@read "b.txt"  # Read file content  
  ```  

### Functional Programming (`fn`)  
*View with `fn`:*  
- `map`, `filter`, `reduce`, `curry` (WIP).  
  ```rust  
  fn@map(x -> x * 2) [2, 5, 8]  # Output: [4, 10, 16]  
  [3, 5, 7] | fn@map (x -> x * 2)  

  let sum = acc -> item -> acc + item;  
  [1, 2, 4, 5] | fn@reduce sum 0  # Output: 12  
  ```  

### Formatting (`fmt`)  
*View with `fmt`:*  
- `fmt@red "red text"` (colored output).  

### Widgets & Console  
*View with `widget`/`console`:*  
- `console@width()`, `console@title "My Title"`, `console@write 5 6 "Text"`.  

---  

## Scripts  
*Syntax matches interactive mode, with exceptions:*  
- Functions, macros, or commands **must explicitly pass arguments** (use `()` if none).  
  ```rust  
  ls ()  # Explicitly pass no arguments  
  ```  
- Functions do not implicitly receive the current path in scripts (unlike interactive mode).  

*Anonymous functions can be called immediately:*  
```rust  
(x -> x + 2) 8  # Output: 10  
```  

*Note: Currently lacks a mechanism for passing command-line arguments.*  

---  

## Upcoming Features  
### New Libraries:  
- **dict**: `flatten`, `keys`, `values`, `union`, etc.  
- **list**: `head`, `tail`, `foldl`, `zip`, etc.  
- **log**: Logging utilities.  
- **sys**: `parse`, `exec`, `env`, etc.  

### Enhancements:  
- **string**: `to-lower`, `trim`, `replace`, etc.  
- **math**: `floor`, `ceil`, `sum`, etc.  
- **fs**: `tree`, `glob`, etc.  
- **console**: Cursor and keyboard controls.  
- **error**: `try`-catch mechanisms.  

---  

For updates, refer to the [Dune GitHub Repository](https://github.com/adam-mcdaniel/dune).