---
title: "Linux文件管理及文件过滤实践"
date: 2026-11-26
draft: false
categories: ["Linux课程"]
tags: ["文件管理", "命令行"]
---

## 实验二：Linux文件管理及文件过滤实践

### 一、实验目的

- 掌握 Linux 系统下的文件管理操作（创建、复制、移动、删除、链接等）；
- 掌握 Vim 编辑器的基本使用方法（进入、编辑、保存、查找、替换等）；
- 掌握 grep、sed、awk 等文本过滤器工具的基本用法；
- 理解并运用正则表达式进行文本匹配以及管道；
- 能够组合使用这些工具对文本文件进行查看、检索、过滤与统计。

### 二、实验原理

#### 1. Vim 编辑器

​	Vim 是 Vi 的增强版，采用「多模式」设计，核心模式包括：

|           模式           |          进入方式          |               主要用途                |
| :----------------------: | :------------------------: | :-----------------------------------: |
|    普通模式（Normal）    |  打开文件后默认 / 按 Esc   | 移动光标、删除、复制、粘贴、保存退出  |
|    插入模式（Insert）    | 普通模式按 `i` / `a` / `o` |               输入文本                |
| 命令模式（Command-line） | 普通模式按 `:` / `/` / `?` | 执行 `:w` 保存、`:q` 退出、`/` 查找等 |
|    可视模式（Visual）    |    普通模式按 `v` / `V`    |        选中文本块进行批量操作         |

#### 2. 正则表达式（grep / sed / awk 的共同基础）

| 符号  |         含义          |    示例    |
| :---: | :-------------------: | :--------: |
|  `^`  |       行首匹配        |  `^root`   |
|  `$`  |       行尾匹配        |  `bash$`   |
|  `.`  |     任意单个字符      |   `a.c`    |
|  `*`  |  前一项重复 0 次以上  |   `ab*`    |
| `[]`  |        字符集         |  `[0-9]`   |
|  `\`  |       转义字符        |    `\.`    |
|  `+`  | 重复 1 次以上（扩展） |    `a+`    |
| `{n}` |       重复 n 次       | `[0-9]{3}` |

#### 3. grep（文本检索）

​	grep 按行扫描文本，输出匹配（或不匹配）的行，适合「在文件中找内容」。

#### 4.sed（流编辑器）

​	sed 按行读取、对每行施加编辑动作（如替换、删除、打印），适合「按规则批量改写文本」，常与管道配合对数据流进行处理。

#### 5. awk（报表生成器 / 字段处理器）

​	awk 以「字段」为处理单位（默认按空白分隔为 $1、$2...$NF），擅长按列提取、条件过滤、数值统计，并以 BEGIN/END 块控制头尾输出，适合「结构化文本的统计分析」。

### 三、实验仪器

图片中的表格内容提取如下：

|    类别    |            名称 / 规格            |          说明          |
| :--------: | :-------------------------------: | :--------------------: |
| Linux 系统 |      实验一已安装好的虚拟机       | 直接复用 node1 / node2 |
|    终端    |   GNOME Terminal 或 SSH 客户端    |      用于输入命令      |
|  示例数据  | 自建文本文件（如 /etc/passwd 等） |      用于练习过滤      |
|   编辑器   |                Vim                |      编辑文本文件      |

### 四、实验内容与操作

#### （一）文件管理操作

##### 步骤1：目录与文件创建

```
# 进入用户主目录
cd ~
# 创建实验目录
mkdir -p file_experiment/{dir1, dir2, dir3}
# 切换到实验目录
cd file_experiment
# 查看目录结构
ls -R
```

![image-20261125130304763](C:\Users\27833\AppData\Roaming\Typora\typora-user-images\image-20261125130304763.png)

```
# 创建测试文件
touch file1.txt file2.txt file3.log
echo "Hello Linux" > file1.txt  # >表示重定向符号，将内容导出到目标文件中
echo "This is file2" > file2.txt
echo "Error: test log" > file3.log
# 查看文件内容
cat file1.txt
```

![image-20261125130402447](C:\Users\27833\AppData\Roaming\Typora\typora-user-images\image-20261125130402447.png)

##### 步骤2：文件复制与移动

```
# 复制文件到子目录
cp file1.txt dir1/
cp file2.txt dir2/
# 复制整个目录
cp -r dir1 dir1_backup
# 移动文件（重命名）
mv file3.log dir3/error.log
# 批量移动文件
mv *.txt dir1/
# 查看操作结果
tree .  # 若无 tree 命令，请执行 sudo apt install tree
```

![image-20261125130551929](C:\Users\27833\AppData\Roaming\Typora\typora-user-images\image-20261125130551929.png)

##### 步骤3：文件链接

```
# 创建硬链接
ln file1.txt hard_link_file1
# 创建符号链接（软链接）
ln -s file1.txt soft_link_file1
# 用 file 命令查看链接信息
file hard_link_file1
file soft_link_file1
```

![image-20261125130805810](C:\Users\27833\AppData\Roaming\Typora\typora-user-images\image-20261125130805810.png)

#### （二）Vim编辑器练习

##### 步骤4：使用Vim创建编辑文件

```
#使用Vim创建编辑文件
vim student_scores.txt
```

**Vim操作流程：**

（1）按`i`进入插入模式；

（2）输出一下内容

```
zhang3 85 male ComputerScience
li4 92 female Geomatics
wang5 78 male Geology
zhao6 65 female Surveying
sun7 88 male ComputerScience
```

![image-20261125131320075](C:\Users\27833\AppData\Roaming\Typora\typora-user-images\image-20261125131320075.png)

![image-20261125131328772](C:\Users\27833\AppData\Roaming\Typora\typora-user-images\image-20261125131328772.png)

（3）按Esc回到普通模式；

（4）输入：wq保存退出

```
# 再次打开文件练习
vim student_scores.txt
:set nu # 显示行号
# 按 i 进入插入模式，追加一行自己信息；按 Esc 回到普通模式。
/geology # 查找"geology"，普通模式输入 /计算机 回车，按 n 跳到下一个匹配；
:s/geology/GEOLOGY/  # :s/旧/新/，替换当前行第一个匹配。
                     #替换当前行，:%s/旧/新/g 替换整行，:%s/男/M/g 全文替换
:%s/male/M/g  # 全文替换
:wq # 保存退出，:w 保存，:wq 或 ZZ 保存退出，:q! 不保存强制退出。
```

![image-20261125200513673](C:\Users\27833\AppData\Roaming\Typora\typora-user-images\image-20261125200513673.png)

![image-20261125200945014](C:\Users\27833\AppData\Roaming\Typora\typora-user-images\image-20261125200945014.png)

![image-20261125201101963](C:\Users\27833\AppData\Roaming\Typora\typora-user-images\image-20261125201101963.png)

![image-20261125201206090](C:\Users\27833\AppData\Roaming\Typora\typora-user-images\image-20261125201206090.png)

![image-20261125203234962](C:\Users\27833\AppData\Roaming\Typora\typora-user-images\image-20261125203234962.png)

![image-20261125203245272](C:\Users\27833\AppData\Roaming\Typora\typora-user-images\image-20261125203245272.png)

#### （三）文件过滤实践

##### 步骤5：使用Vim追加更多数据

```
vim student_scores.txt
# 在插入模式下追加以下内容：
chen8 95 Male ComputerScience
huang9 70 Female Surveying
lin10 82 Male Geology
```

![image-20261125203750470](C:\Users\27833\AppData\Roaming\Typora\typora-user-images\image-20261125203750470.png)

##### 步骤6：grep检索

```
#基础查找
#grep 查找专业
grep ComputerScience student_scores.txt

# grep 查找性别
grep Male student_scores.txt

# 忽略大小写
grep -i "geo" student_scores.txt

# 显示行号
grep -n female student_scores.txt

# 反向匹配（不包含）
grep -v male student_scores.txt

# 正则匹配：90 分以上
grep -E "9[0-9]" student_scores.txt

# 统计匹配行数
grep -c Geology student_scores.txt

# grep 递归目录查找关键字 ssh，
grep -rn "ssh" /etc/    # -n 表示显示行号
```

![image-20261125204046122](C:\Users\27833\AppData\Roaming\Typora\typora-user-images\image-20261125204046122.png)

##### 步骤7：sed流编辑

```
# sed 替换专业名称，替换并打印（不改原文件）
sed 's/ComputerScience/CS/g' student_scores.txt

# -i 直接修改原文件（建议先备份）
sed -i 's/Male/Female/g' student_scores.txt

# 直接修改并备份 student_scores.txt.bak，直接修改原文件，但在修改前自动备份
sed -i.bak 's/ComputerScience/CS/g' student_scores.txt
```

![image-20261125204238261](C:\Users\27833\AppData\Roaming\Typora\typora-user-images\image-20261125204238261.png)

```
# 查看修改结果
cat student_scores.txt

# 删除第 3 行，'3d' 删除第 3 行（3 = 行号，d = delete）
sed '3d' student_scores.txt

# 打印 2-4 行
sed -n '2,4p' student_scores.txt

# 删除含"Geology"的行
sed '/Geology/d' student_scores.txt
```

![image-20261125204346087](C:\Users\27833\AppData\Roaming\Typora\typora-user-images\image-20261125204346087.png)

##### 步骤8：awk字段处理

```
# 打印指定字段（姓名、分数）
awk '{print $1, $2}' student_scores.txt

# 条件过滤：分数>80
awk '$2>80 {print $1, $2}' student_scores.txt

# 统计总分和平均分
awk '{sum+=$2} END {printf "总分: %2f, 平均分: %.2f\n", sum, sum/NR}' student_scores.txt

# 分组统计（按专业）
awk '{
    sum[$4]+=$2;
    count[$4]++
}
END {
    for(i in sum) printf "%s: 人数=%d, 平均分=%.2f\n", i, count[i], sum[i]/count[i]
}' student_scores.txt

# 首行或分数>85
awk 'NR==1 || $2>85 {print}' demo.txt
```

![image-20261125204719468](C:\Users\27833\AppData\Roaming\Typora\typora-user-images\image-20261125204719468.png)

```
# -F 指定分隔符（处理 passwd）
awk -F: '{print $1}' /etc/passwd

#统计专业出现次数|表示管道，sort 表示排序，uniq 表示去重
awk '{print $4}' student_scores.txt | sort | uniq -c
```

![image-20261125204805087](C:\Users\27833\AppData\Roaming\Typora\typora-user-images\image-20261125204805087.png)

![image-20261125204819648](C:\Users\27833\AppData\Roaming\Typora\typora-user-images\image-20261125204819648.png)

##### 步骤9：管道组合

```
# 分组统计（按专业）
awk '{sum[$4]+=$2; count[$4]++} END {for(i in sum) printf "%s: 人数=%d, 平均分=%.2f\n", i, count[i], sum[i]/count[i]}' student_scores.txt

# 组合 1：先过滤再取列
grep ComputerScience student_scores.txt | awk '{print $1, $2}'

# 组合 2：排序取前 3
cat student_scores.txt | sort -k2 -n | tail -3

# 组合 3：统计各专业人数
awk '{print $4}' student_scores.txt | sort | uniq -c

# 组合 4：awk 过滤后 sed 改写
awk '$2>80' student_scores.txt | sed 's/ComputerScience/CS/g'

# 重定向到文件
grep -E "8[0-9]|9[0-9]" student_scores.txt > high_scores.txt
cat high_scores.txt # 显示内容
```

<img src="C:\Users\27833\AppData\Roaming\Typora\typora-user-images\image-20261125205103330.png" alt="image-20261125205103330" style="zoom:80%;" />

### 五、思考题

**1. grep、sed、awk 三者可以互相替代吗？三者各自的侧重点是什么？请各举一个最适合用它而不是另外两个的场景。**

**答案：不能完全互相替代。**
虽然它们都支持正则表达式，且经常配合管道使用，但它们的设计初衷和核心处理单位完全不同。

- **grep（侧重：按行查找/过滤）**
  - **侧重点**：快速的文本搜索工具。它只关心某一行是否包含目标字符串，不做复杂的字段处理或修改。
  - **最适合的场景**：在成百上千个日志文件中，快速找出所有包含 `"Error"` 的行。
  - *（理由：它找得最快，用 sed 或 awk 过滤纯文本都会显得杀鸡用牛刀且命令更长）*
- **sed（侧重：按行进行流式编辑/替换）**
  - **侧重点**：非交互式的“流编辑器”。它擅长对文本进行定向的修改、删除、插入，特别是批量替换。
  - **最适合的场景**：将代码库中所有的 `http://` 批量替换为 `https://`。
  - *（理由：`sed -i 's/http:/https:/g' \*.txt` 一行命令搞定，用 awk 写替换极其繁琐，grep 则根本没有修改功能）*
- **awk（侧重：按列提取/格式化与数据统计）**
  - **侧重点**：强大的“报表生成器”和编程语言。它默认以空格/制表符为分隔符，擅长处理结构化的表格数据，支持数学运算和条件控制。
  - **最适合的场景**：分析服务器访问日志，提取第 1 列（IP）和第 9 列（状态码），并计算所有状态码为 200 的请求的平均响应时间。

**2. Vim 的「普通模式」和「插入模式」为什么要分开设计？直接像记事本一样输入有什么问题？**

**答案：**
Vim 分离设计是为了实现**“纯键盘操作，手不离主键盘区”**，从而实现极高的编辑效率。

- **像记事本一样输入的问题**：传统记事本中，键盘按键只能用来“打字”，如果想复制、删除多行、跳转文件头尾，必须频繁使用鼠标去点菜单，或者按方向键和组合键（如 Ctrl+C、Ctrl+V），非常低效。
- **Vim 分开设计的优势**：在普通模式下，**每一个字母键都是强大的编辑命令**（如 `dd` 删行、`yy` 复制、`x` 删字、`G` 跳到底部）。这种设计让熟练者的双手完全不需要离开键盘去摸鼠标，实现了“思维有多快，编辑就有多快”。只有在需要打字时，才进入插入模式。

**3. 如何使用一个命令统计 `/etc/passwd` 文件中各 shell 类型的使用次数？**

**答案：**
使用 `awk` 结合 `sort` 和 `uniq` 命令，通过管道组合即可完成。

```
awk -F: '{print $7}' /etc/passwd | sort | uniq -c
```

**原理解析：**

1. `/etc/passwd` 文件的内容是用冒号 `:` 分隔的。
2. `awk -F:` 指定以冒号为分隔符。
3. `{print $7}` 打印第 7 列，也就是用户的 shell 类型（如 `/bin/bash`、`/sbin/nologin`）。
4. `sort` 把相同的 shell 类型排在一起。
5. `uniq -c` 去重并统计出现次数（Count）。

**4. 硬链接和软链接的区别是什么？各有什么优缺点？**

**答案：**

|      特性      |                      硬链接 (Hard Link)                      |                软链接 (Soft Link / 符号链接)                 |
| :------------: | :----------------------------------------------------------: | :----------------------------------------------------------: |
|    **本质**    |   同一个文件在磁盘上的不同名字（指向同一个 inode 节点）。    | 类似于 Windows 的快捷方式，是一个单独的文件，里面存着目标文件的路径。 |
|   **跨分区**   |               **不能**跨文件系统（分区）创建。               |                   **可以**跨文件系统创建。                   |
|    **目录**    |               **不能**对目录创建（防死循环）。               |                  **可以**对目录或文件创建。                  |
| **删除原文件** | 原文件删除，硬链接**依然可用**（数据还在，直到所有硬链接被删）。 |     原文件删除，软链接**失效**（变成死链接/红字闪烁）。      |
|  **文件大小**  |         和原文件一样大（因为本质上就是同一个文件）。         |             很小（仅包含目标文件路径的字符数）。             |
|    **优点**    |        安全（防误删）、读写速度极快（无需解析路径）。        | 灵活（可跨分区、可链接目录），能节省大量磁盘空间（适合做大文件或目录的快捷入口）。 |
|    **缺点**    |              不灵活，不能跨分区，不能链接目录。              |          一旦原文件被移动或删除，链接就会断裂失效。          |