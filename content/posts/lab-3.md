---
title: "实验三 Linux Shell 编程及Makefile实践"
date: 2026-11-26
draft: false
categories: ["Linux课程"]
tags: ["文件管理", "命令行"]
---


## 实验三 Linux Shell 编程及Makefile实践

### 一、实验目的

1、掌握在Linux下用vim编写Bash Shell 脚本的基本流程（新建、编辑、保存、赋予权限、运行）；

2、理解并运行Shell的条件半段（if/elif/else）与case语句；

3、掌握read读取键盘输入、date生成时间戳、文件与目录操作等常用语法；

4、学会把程序运行信息输出到屏幕并同时写入带日期的日志文件；

5、掌握for循环遍历命令行参数的方法；

6、培养脚本调试（bash -x）与打包交付的实验习惯。

### 二、实验内容与步骤

#### （一）Shell脚本编程

##### 1、脚本1：age_room.sh（年龄分房）

步骤1：创建并编写脚本

```
vim age_room.sh
```

<img src="C:\Users\27833\AppData\Roaming\Typora\typora-user-images\image-20261124215454035.png" alt="image-20261124215454035" style="zoom:100%;" />

步骤2：编辑脚本内容如下

```
#!/bin/bash
# 功能：从键盘读取年龄，按年龄段分配到对应房间
# 作者：实验三
# 日期：2026 年 9 月
clear
echo "====================================="
echo " 欢迎使用年龄分房系统"
echo "====================================="
read -p "Input your age！ " age
# 判断年龄是否为正整数
if ! [["$age"=~^[0-9]+$]]; then
 	echo "错误：请输入有效的数字！"
 	exit 1
fi
if [ "$age" -ge 20 ] && [ "$age" -le 29 ]; then
	echo "Please go to room 101！"
elif [ "$age" -ge 30 ] && [ "$age" -le 39 ]; then
	echo "Please go to room 201！"
elif [ "$age" -ge 40 ] && [ "$age" -le 49 ]; then
	echo "Please go to room 301！"
elif [ "$age" -ge 50 ] && [ "$age" -le 59 ]; then
	echo "Please go to room 401！"
elif [ "$age" -ge 60 ] && [ "$age" -le 69 ]; then
	echo "Please go to room 501！"
else
 	echo "Please wait at the door！"
fi
```

![image-20261124220017642](C:\Users\27833\AppData\Roaming\Typora\typora-user-images\image-20261124220017642.png)

步骤3：赋予执行权限运行

```
chmod +x age_room.sh
./age_room.sh
```

步骤4：测试不同年龄段

| 输入年龄 |         预期输出         |
| :------: | :----------------------: |
|    25    |  Please go to room 101!  |
|    35    |  Please go to room 201!  |
|    45    |  Please go to room 301!  |
|    55    |  Please go to room 401!  |
|    65    |  Please go to room 501!  |
|    18    | Please wait at the door! |
|    70    | Please wait at the door! |
|   abc    | 错误：请输入有效的数字！ |

![image-20261124220313076](C:\Users\27833\AppData\Roaming\Typora\typora-user-images\image-20261124220313076.png)

![image-20261124220250573](C:\Users\27833\AppData\Roaming\Typora\typora-user-images\image-20261124220250573.png)

![image-20261124220659559](C:\Users\27833\AppData\Roaming\Typora\typora-user-images\image-20261124220659559.png)

##### 2、脚本2：test2_backup.sh

步骤1：创建并编写脚本

```
vim test2_backup.sh
```

步骤2：编辑脚本内容如下：

```
#!/bin/bash
# 脚本2：备份指定的文件/目录，并记录带日期的日志
# 功能：遍历所有传入参数，对存在的文件/目录进行备份，不存在则记录失败
# 作者：黄明铚 实验三
# 日期： 2026年10月22日

LOG_DIR="./backup_logs"
mkdir -p "$LOG_DIR"

TS=$(date +"%Y-%m-%d-%H-%M-%S")
LOG_FILE="$LOG_DIR/$TS.log"

echo "Backup Process Begins" | tee -a "$LOG_FILE"

for item in "$@"; do
    if [ -e "$item" ]; then
        cp -r "$item" "${item}.bak.$TS"
        echo "$TS SUCCESS in backup file/directory($item)" | tee -a "$LOG_FILE"
    else
        echo "$TS FAILED: $item not found" | tee -a "$LOG_FILE"
    fi
done
echo "Backup Process Ends" | tee -a "$LOG_FILE"
```

![image-20261124221415953](C:\Users\27833\AppData\Roaming\Typora\typora-user-images\image-20261124221415953.png)

步骤3：赋予执行权限

```
chmod +x test2_backup.sh
```

步骤4：准备测试数据并运行

```
# 创建测试文件/目录
mkdir -p test_dir
touch file2.c
```

```
# 运行备份脚本
./test2_backup.sh test_dir file2.c
```

预期输出：

```
Backup Process Begins
........
Backup Process Ends
```

![image-20261124221146662](C:\Users\27833\AppData\Roaming\Typora\typora-user-images\image-20261124221146662.png)

步骤5：查看备份结果

```
# 查看生成的备份文件
ls -la | grep "bak"
# 查看日志文件
cat backup_logs/*.log
```

![image-20261124221349484](C:\Users\27833\AppData\Roaming\Typora\typora-user-images\image-20261124221349484.png)

##### 3、脚本调试联系

1.使用bash -x 进行脚本调试

```
# 调试模式运行脚本1
bash -x age_room.sh
```

```
# 调试模式运行脚本2
bash -x test2_backup.sh test_dir file2.c
```

![image-20261124221900851](C:\Users\27833\AppData\Roaming\Typora\typora-user-images\image-20261124221900851.png)

![image-20261124222003710](C:\Users\27833\AppData\Roaming\Typora\typora-user-images\image-20261124222003710.png)

2.使用case语句改写脚本1

```
#!/bin/bash
# age_room.sh 使用 case 改写
clear

read -p "Input your age: " age
case "$age" in
    2[0-9]) echo "Please go to room 101!" ;;
    3[0-9]) echo "Please go to room 201!" ;;
    4[0-9]) echo "Please go to room 301!" ;;
    5[0-9]) echo "Please go to room 401!" ;;
    6[0-9]) echo "Please go to room 501!" ;;
    *)      echo "Please wait at the door!" ;;
esac
```

![image-20261124222346652](C:\Users\27833\AppData\Roaming\Typora\typora-user-images\image-20261124222346652.png)

#### （二）Makefile 实践

##### 步骤1：准备C语言源文件

创建三个简单的C文件用于演示Makefile编译：

文件一（**main.c**）：

```
#include <stdio.h>
#include "hello.h"

int main() {
    printf("=========================================\n");
    printf("          Makefile 实践演示\n");
    printf("=========================================\n");
    printf("Hello, World!\n");
    print_hello();
    printf("=========================================\n");
    return 0;
}
```

![image-20261124223325967](C:\Users\27833\AppData\Roaming\Typora\typora-user-images\image-20261124223325967.png)

文件二（**hello.c**）：

```
#include <stdio.h>
#include "hello.h"

void print_hello() {
    printf("Welcome to Makefile practice!\n");
    printf("This program is built with Makefile.\n");
}
```

![image-20261124223412085](C:\Users\27833\AppData\Roaming\Typora\typora-user-images\image-20261124223412085.png)

文件三（**hello.h**）：

```
#ifndef HELLO_H
#define HELLO_H

void print_hello();

#endif
```

![image-20261124223452128](C:\Users\27833\AppData\Roaming\Typora\typora-user-images\image-20261124223452128.png)

##### 步骤2：编写Makefile

```
vim Makefile
```



```
# ==========================================================
# Makefile - 基础版本
# 功能：编译 hello 程序
# ==========================================================

# 目标: 依赖
# 命令

hello: main.o hello.o
	gcc -o hello main.o hello.o

main.o: main.c hello.h
	gcc -c main.c

hello.o: hello.c hello.h
	gcc -c hello.c

clean:
	rm -f hello main.o hello.o

.PHONY: clean
```

![image-20261124223535397](C:\Users\27833\AppData\Roaming\Typora\typora-user-images\image-20261124223535397.png)

##### 步骤3：编译运行

```
# 执行编译
make
# 查看生成的文件
ls -la
# 运行程序
./hello
# 清理目标文件
make clean
```

![image-2026112422363354](C:\Users\27833\AppData\Roaming\Typora\typora-user-images\image-20261124223633540.png)

![image-20261124223843454](C:\Users\27833\AppData\Roaming\Typora\typora-user-images\image-20261124223843454.png)

![image-20261124223724318](C:\Users\27833\AppData\Roaming\Typora\typora-user-images\image-20261124223724318.png)

![image-20261124223922673](C:\Users\27833\AppData\Roaming\Typora\typora-user-images\image-20261124223922673.png)

##### 步骤4：编写Makefile（使用变量）

```
# ==========================================================
# Makefile - 使用变量
# ==========================================================

CC = gcc
CFLAGS = -Wall -g -O2
LDFLAGS = -lm
TARGET = hello
OBJS = main.o hello.o

all: $(TARGET)

$(TARGET): $(OBJS)
	$(CC) $(CFLAGS) -o $@ $^ $(LDFLAGS)

%.o: %.c hello.h
	$(CC) $(CFLAGS) -c $< -o $@

clean:
	rm -f $(TARGET) $(OBJS)

.PHONY: all clean
```

![image-20261125113443509](C:\Users\27833\AppData\Roaming\Typora\typora-user-images\image-20261125113443509.png)

随后进行编译运行：

![image-20261125113830191](C:\Users\27833\AppData\Roaming\Typora\typora-user-images\image-20261125113830191.png)

![image-20261125113853765](C:\Users\27833\AppData\Roaming\Typora\typora-user-images\image-20261125113853765.png)

![image-20261125113925839](C:\Users\27833\AppData\Roaming\Typora\typora-user-images\image-20261125113925839.png)

![image-20261125114148048](C:\Users\27833\AppData\Roaming\Typora\typora-user-images\image-20261125114148048.png)

##### 步骤5：编写Makefile（版本3）

```
# ==========================================================
# Makefile - 增强版（完整功能）
# ==========================================================
# -------- 变量定义 --------
CC = gcc
CFLAGS = -Wall -g -O2
LDFLAGS = -lm
TARGET = hello
SRCS = main.c hello.c
OBJS = $(SRCS:.c=.o)
DEPS = hello.h
VERSION = 1.0

# -------- 默认目标 --------
all: $(TARGET)

# -------- 链接 --------
$(TARGET): $(OBJS)
	@echo "========================================="
	@echo " 开始链接 $(TARGET) (版本 $(VERSION))"
	@echo "========================================="
	$(CC) $(CFLAGS) -o $@ $^ $(LDFLAGS)
	@echo "编译完成！运行 ./$(TARGET) 查看结果"

# -------- 编译 --------
%.o: %.c $(DEPS)
	@echo "编译 $< ..."
	$(CC) $(CFLAGS) -c $< -o $@

# -------- 运行 --------
run: $(TARGET)
	@echo "========================================="
	@echo " 运行 $(TARGET)"
	@echo "========================================="
	./$(TARGET)
	
# -------- 清理 --------
clean:
	@echo "清理编译文件..."
	rm -f $(TARGET) $(OBJS)
	@echo "清理完成！"

# -------- 彻底清理（包含备份文件和日志） --------
distclean: clean
	@echo "彻底清理..."
	rm -f *.bak.*
	rm -rf backup_logs/
	@echo "彻底清理完成！"

# -------- 查看依赖关系 --------
depends:
	@echo "源文件: $(SRCS)"
	@echo "目标文件: $(OBJS)"
	@echo "依赖文件: $(DEPS)"
	@echo "最终目标: $(TARGET)"

# -------- 帮助信息 --------
help:
	@echo "========================================="
	@echo " $(TARGET) Makefile 使用帮助"
	@echo "========================================="
	@echo "可用目标:"
	@echo "  make all       - 编译程序（默认）"
	@echo "  make run       - 编译并运行"
	@echo "  make clean     - 清理编译文件"
	@echo "  make distclean - 彻底清理（含备份）"
	@echo "  make depends   - 查看依赖关系"
	@echo "  make help      - 显示此帮助"
	@echo "========================================="

# -------- 伪目标声明 --------
.PHONY: all run clean distclean depends help
```

![image-20261125114746726](C:\Users\27833\AppData\Roaming\Typora\typora-user-images\image-20261125114746726.png)

##### 步骤6：测试Makefile个目标

```
#显示帮助
make help
#编译程序
make all
#编译并运行
make run
#查看依赖关系
make depends
#清理
make clean
#彻底清理
make distclean
```

![image-20261125115635968](C:\Users\27833\AppData\Roaming\Typora\typora-user-images\image-20261125115635968.png)

### 三、思考题

#### 1.  脚本 1 除 if/elif 外，能否用 case 语句改写？请给出核心写法。

答：可以。使用 `case` 语句改写多分支判断时，代码结构会比 `if/elif` 更加清晰。但需要注意，`case` 语句使用的是 Shell 通配符，而不是正则表达式，因此范围匹配要写成 `2[0-9]` 的形式。

**核心写法如下：**

```
case "$age" in
    2[0-9]) echo "Please go to room 101!" ;;
    3[0-9]) echo "Please go to room 201!" ;;
    4[0-9]) echo "Please go to room 301!" ;;
    5[0-9]) echo "Please go to room 401!" ;;
    6[0-9]) echo "Please go to room 501!" ;;
    *)      echo "Please wait at the door!" ;;
esac
```

#### 2. 脚本 2 中 `tee -a` 的作用是什么？如果只用 `>` 或 `>>` 重定向，会丢失屏幕输出还是丢失文件写入？

答：

- **`tee -a` 的作用**：`tee` 命令相当于一个“T型管道”，它能把标准输入的数据**同时**输出到两个地方：一是**终端屏幕**（方便你实时看到），二是**文件**（写入日志）。`-a` 参数表示 **Append（追加）**，即以追加模式写入文件，不会覆盖原有内容。
- **如果只用 `>` 或 `>>`**：**会丢失屏幕输出**。
  - `>`（覆盖）或 `>>`（追加）是 Linux 的重定向操作符，它们会把命令的输出强行“重定向”并保存到文件中，屏幕上就什么都看不到了。
  - 只有配合 `tee` 命令，才能在写入文件的同时，保留终端屏幕的实时显示。

#### 3. 若要让备份同时生成压缩包（`.tar.gz`）而不是复制副本，应把 `cp -r` 替换成什么命令？

答：应替换为 `tar` 命令。

#### 4. 如何在脚本中加入「参数个数检查」：当没有传入任何待备份文件时，提示用法并退出？

答：可以使用 Shell 内置的特殊变量 **`$#`** 来检查传入参数的个数。如果 `$#` 等于 0，说明用户没有传任何参数。可以使用 `if` 语句进行判断并退出，具体写法如下所示：

```
# 检查参数个数，$# 表示传入参数的个数
if [ "$#" -eq 0 ]; then
    echo "错误：未提供待备份的文件或目录！"
    echo "用法: $0 <文件1> [文件2] ..."
    exit 1
fi
```

