### 一、覆盖性测试用例（验证语法完整性）
#### 1. **变量与作用域**
- **测试变量作用域隔离**：
  ```bash
  let x = {
    let y = 3;
    y * 2
  };
  echo x  # 预期输出：6
  echo y  # 预期报错：变量未定义 
  ```
  > 结果：块{ }未曾限制作用域
  
- **延迟表达式与 `eval`**：
  ```bash
  let expr = '(x + y);
  let x = 5;
  let y = 6;
  echo (eval expr)  # 预期输出：11
  ```

#### 2. **函数与宏**
 - **函数**：匿名函数（`x -> x+1`）、柯里化（`fn@curry`）、宏作用域规则等。  
   ```bash
   let sum = x -> y -> x + y; sum 5 3  # 应返回8
   ```
- **宏**：
  ```bash
  let macro = x ~> x + 1;
  macro(3)  # 预期输出：4
  macro 3   # 也可以
  ```
- **柯里化函数**：
> TODO ?
> 不知道如何使用。

#### 3. **流程控制**
- **条件嵌套**：
  ```bash
  if (len [1,2]) > 3 {
    echo "列表过长"
  } else if (len [1,2]) == 2 {
    echo "长度正确"  # 预期输出
  } else {
    echo "其他情况"
  }
  ```
- **循环边界条件**：
  ```bash
  for x in [] {  # 空列表
    echo "i am " x  # 预期不执行
  }
  ```
> 实际未执行，但输出了空白数组[]

#### 4. **数据结构操作**
- **列表索引与操作**：
  ```bash
  let list = [1, 2, 3];
  echo list@1;  # 预期输出：2
  insert list 1 5  # 预期输出：[1,5,2,3] 
  ```
- **字典动态键值**：
  ```bash
  let map = { key: "value" };
  echo map@key;  # 预期输出："value"
  insert map "new_key" 10  # 预期输出：{key: "value", new_key: 10}
  ```
> 提示找不到key

```bash
  let map = { key = "value" };
  echo map@key;  # 预期输出："value"
  insert map "new_key" 10  # 预期输出：{key: "value", new_key: 10}
  ```
> 用等号表示的字典可以被识别

#### 5. **异常与错误处理**
- **类型不匹配错误**：
  ```bash
  let x = "abc";
  echo x + 5  # 预期报错：字符串与数字无法相加 
  ```
- **未定义变量引用**：
  ```bash
  echo undefined_var  # 预期报错：变量未定义
  ```
> 未定义变量当作字符串输出。
---

### 二、实际场景用例（结合常见任务）
#### 1. **文件管理**
- **批量重命名文件**：
  ```bash
  for file in (fs@ls ".") {
    let new_name = + "_new" file;
    fs@mv file new_name;
  }
  ```
  
- **检测目录文件一致性**（参考网页21）：
  ```bash
  let dir1 = "/data/logs";
  let dir2 = "/backup/logs";
  let files1 = fs@ls dir1;
  let files2 = fs@ls dir2;
  if (len files1 != len files2) {
    echo "文件数量不一致！";
  }
  ```

#### 2. **数据处理**
- **日志关键词统计**：
  ```bash
  let logs = fs@read "app.log" | string@split "\n";
  let error_count = logs | fn@filter (line -> string@contains "ERROR" line) | len;
  echo "错误数量：${error_count}";
  ```
  > 部分函数0.1.9没有，最新源码才有。
  
- **JSON 数据解析**：
  ```bash
  let json_data = parse@json (fs@read "data.json");
  echo json_data@user.name;  # 假设 JSON 结构包含 user.name
  ```

#### 3. **自动化任务**
- **定时清理临时文件**：
  ```bash
  # 每小时执行一次
  let tmp_files = fs@ls "/tmp";
  for file in tmp_files {
     #    if (time@now() - fs@mtime file > 3600) {
     #      fs@rm file;
     #    }
    echo file
  }
  ```
  > time@now()的返回是字符串，目前还不能这样使用。
  

