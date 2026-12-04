---
title: "实验三：Linux Shell 编程及 Makefile 实践"
date: 2026-10-20
draft: false
categories: ["Linux课程"]
tags: ["文件管理", "命令行"]
---
实验三  Linux Shell编程及Makefile实践
一、实验目的
掌握 Bash Shell 脚本的编写流程：用 Vim 编辑、chmod 赋予执行权限、以 ./ 方式运行。
学会用 read 读取键盘输入，用 if-elif 与 case 实现多分支判断，并做输入合法性校验。
掌握 for 循环遍历命令行参数、用 date 生成时间戳、用 tee 同时输出到屏幕与日志文件。
学会用 bash -x 跟踪脚本执行过程，定位脚本中的逻辑与语法错误。
理解 Makefile 的规则结构，掌握变量、自动变量与伪目标，实现 C 程序的自动化编译与清理。
二、实验原理
（一）Shell 脚本的运行方式
Shell 脚本是包含一系列命令的文本文件，第一行的 #!/bin/bash 称为 shebang，用来指定解释器。运行脚本有三种方式：bash script.sh 或 sh script.sh 由指定解释器读取执行，不要求文件有执行权限；./script.sh 直接执行文件，必须有可执行权限（chmod +x）；source script.sh 在当前 Shell 中执行，脚本中的变量会保留在当前会话中。实验中使用第二种，便于同时验证权限设置。
（二）条件判断与分支
Shell 中的条件判断使用 test 命令或其简写形式方括号 [ ]，方括号与表达式之间必须留空格，否则会被当作命令名而出错。整数比较用 -eq、-ne、-gt、-ge、-lt、-le，字符串比较用 =、!=、-z、-n，文件判断用 -e、-f、-d。双中括号 [[ ]] 是 bash 的扩展语法，支持 &&、|| 和正则匹配 =~，因此可以用 [[ "$age" =~ ^[0-9]+$ ]] 判断输入是否为纯数字。多分支既可以用 if-elif-else 逐条判断，也可以用 case 配合通配符模式匹配，后者在取值区间规整时更简洁。
（三）循环、位置参数与日志
脚本的参数依次存放在 $1、$2……，$@ 表示全部参数的列表，$# 表示参数个数，$0 为脚本名。for item in "$@" 可逐个处理每个参数，配合 [ -e "$item" ] 判断目标是否存在。日志方面，date +"%Y-%m-%d-%H-%M-%S" 命令替换生成带时间戳的文件名，tee -a 把标准输出同时送到屏幕和文件末尾追加，既能观察执行过程，又留下可追溯的记录。
（四）Makefile 规则
Makefile 的基本单位是规则，形如“目标: 依赖”，下一行是以 Tab 开头的命令。make 会比较目标文件与依赖文件的时间戳，只有依赖比目标新时才执行命令，从而实现增量编译：只重新编译改动过的源文件。若命令行用空格缩进，make 会报 missing separator 错误，这是最常见的书写错误。
三个版本的 Makefile 逐步引入变量与自动变量，其演进关系见表1。
表1　三个版本 Makefile 的功能对比
版本	主要写法	优点	不足
基础版	逐条写出目标、依赖与 gcc 命令	结构直观，便于理解规则与依赖关系	修改编译器或选项时要逐行改动，重复内容多
变量版	用 CC、CFLAGS、TARGET、OBJS 等变量替换，并引入 % 模式规则	集中管理编译参数，一条规则适配所有 .c 文件	缺少运行、帮助等辅助目标
增强版	在变量版基础上用 $(SRCS:.c=.o) 推导目标文件，增加 run、clean、distclean、depends、help 目标	既能编译，也能运行、清理与查看依赖，接近实际工程用法	规则较多，需要理解自动变量与伪目标的作用
其中 $@ 代表规则的目标名，$^ 代表全部依赖，$< 代表第一个依赖，配合 .PHONY 声明伪目标，可避免与同名文件冲突。
三、实验仪器
表2　实验软硬件环境
类别	名称与规格	说明
操作系统	Ubuntu 20.04 / 22.04	使用普通用户 ouyangmi2023900464，具备 sudo 权限
Shell	GNU bash 5.x	系统默认交互 Shell，也是脚本解释器
编辑器	Vim	用于编写 .sh 脚本、C 源文件与 Makefile
编译工具	gcc 9.4.0、make 4.2.1	通过 sudo apt install gcc make 安装
辅助命令	date、tee、chmod、ls	系统自带
四、实验内容与步骤
（一）编写年龄分房脚本 age_room.sh
在实验目录 shell_make_exp 中新建脚本，先用 clear 清屏并输出欢迎信息，再由 read 读取年龄，随后用正则判断输入是否为纯数字，最后用 if-elif 按年龄区间输出对应房间号。
cd ~/shell_make_exp
vim age_room.sh
# 按 i 进入插入模式，写入脚本内容，Esc 后 :wq 保存退出
如图1所示。
 
图1　age_room.sh 脚本内容
（二）赋予执行权限并测试四种输入
用 chmod +x 赋予脚本执行权限后运行，分别测试正常区间、边界区间、超范围与非法输入四类情况。
chmod +x age_room.sh
./age_room.sh
# 依次输入 25、35、18、abc
输入 25 时输出 Please go to room 101!，如图2所示；输入 35 时输出 Please go to room 201!，如图3所示；输入 18 时不属于任何区间，输出 Please wait at the door!，如图4所示；输入 abc 时被正则校验拦截，输出“错误：请输入有效的数字！”，如图5所示。
 
图2　输入 25 的运行结果
 
图3　输入 35 的运行结果
 
图4　输入 18 的运行结果
 
图5　输入非法字符 abc 的报错提示
（三）编写备份脚本 test2_backup.sh
脚本用 ./backup_logs 作为日志目录，以当前时间戳命名日志文件，用 for item in "$@" 遍历所有参数：目标存在则用 cp -r 生成带时间戳的副本并写入成功日志，不存在则记录失败日志，每条记录都用 tee -a 同时输出到屏幕与日志文件。
vim test2_backup.sh
chmod +x test2_backup.sh
脚本内容如图6所示，共 21 行，开头用 mkdir -p "$LOG_DIR" 保证日志目录存在，结尾输出 Backup Process Ends 标记本次任务结束。
 
图6　test2_backup.sh 脚本内容
（四）运行备份脚本并查看备份与日志
先准备一个测试目录和测试文件，再以两个参数运行脚本，观察成功提示与时间戳。
mkdir -p test_dir
touch file2.c
./test2_backup.sh test_dir file2.c
如图7所示，脚本依次输出 Backup Process Begins、两条带时间戳的 SUCCESS 记录与 Backup Process Ends，说明两个参数都被正确识别并完成备份。
 
图7　运行备份脚本的输出
接着用 ls 与 grep 查看生成的备份副本，再用 cat 查看日志文件内容，验证屏幕输出与文件记录一致。
ls -la | grep "bak"
cat backup_logs/*.log
如图8所示，生成了 file2.c.bak.2026-12-02-07-47-08 与 test_dir.bak.2026-12-02-07-47-08 两个副本，日志文件中的三条记录与屏幕输出完全相同，说明 tee -a 同时完成了屏幕输出与文件追加。
 
图8　备份副本与日志文件内容
（五）用 bash -x 调试两个脚本
bash -x 会在执行每条命令前打印展开后的命令，行首的“+”表示命令层级，同一脚本中嵌套的层级越多，加号越多，便于观察变量替换结果与分支走向。
bash -x age_room.sh
bash -x test2_backup.sh test_dir file2.c
如图9所示，age_room.sh 逐行打印了 read 的提示、[[ ]] 与各个 [ ] 判断的实际展开值，最终走了 else 分支；test2_backup.sh 中可以看到 LOG_DIR、TS、LOG_FILE 的展开结果，以及 for 循环两次取到的 item 值，与正常运行结果一致。
 
图9　bash -x 调试输出
（六）准备 C 源文件
用 Vim 分别编写主程序 main.c、函数实现 hello.c 与头文件 hello.h，main.c 调用 print_hello 输出欢迎信息，hello.h 中对函数做声明并用条件编译防止重复包含。
vim main.c
vim hello.c
vim hello.h
cat main.c hello.c hello.h
三个文件的内容如图10所示，其中 main.c 包含 stdio.h 与 hello.h，hello.c 实现 print_hello，hello.h 用 #ifndef HELLO_H 防止头文件被重复包含。
 
图10　main.c、hello.c 与 hello.h 的内容
（七）基础版 Makefile 的编写与验证
基础版逐条写出 hello、main.o、hello.o 三个目标及其依赖，并单独定义 clean 目标删除生成文件，用 .PHONY 声明 clean 为伪目标。注意每条命令前必须是 Tab 缩进。
vim Makefile
# 写入规则，命令前为 Tab；保存后 :wq 退出
Makefile 内容如图11所示，共 10 行，可以清楚看到每个目标对应的依赖文件与 gcc 命令。
 
图11　基础版 Makefile 内容
执行 make 进行编译，再用 ls -la 查看生成的目标文件与可执行文件，最后执行 make clean 清理。
make
ls -la
make clean
如图12所示，make 依次执行 gcc -c main.c、gcc -c hello.c 与 gcc -o hello main.o hello.o 三条命令，ls -la 中可以看到 hello、main.o、hello.o 均已生成，make clean 执行 rm -f 后这些文件被删除。
 
图12　基础版 make 编译、查看结果与清理
（八）变量版 Makefile
删除基础版 Makefile 后重写变量版：用 CC、CFLAGS、LDFLAGS、TARGET、OBJS 集中定义编译参数，用 %.o: %.c hello.h 模式规则配合 $@、$< 自动变量统一处理所有源文件。
rm Makefile
vim Makefile
变量版内容如图13所示，共 14 行，CFLAGS 加入了 -Wall -g -O2，可以在编译时给出警告并保留调试信息。
 
图13　变量版 Makefile 内容
执行 make 编译并运行可执行文件，观察 -Wall 等选项是否生效。
make
./hello
make clean
如图14所示，make 输出的命令中已经带上 -Wall -g -O2 与 -lm，说明变量被正确展开；运行 ./hello依次输出“Makefile 实践演示”、HelloWorld与print_hello的两行内容，说明程序功能正常；make clean 后目标文件被清除。
 
图14　变量版 make 编译、运行与清理
（九）增强版 Makefile
增强版在变量版基础上进一步细化：用SRCS列出源文件、再用$(SRCS:.c=.o) 自动推导目标文件，DEPS 单独记录头文件依赖，加入 VERSION 版本号，并新增 run、depends、help 三个辅助目标，clean 与 distclean 区分普通清理与彻底清理。
rm Makefile
vim Makefile
完整内容如图15所示，共59行，所有回显命令前加@以抑制命令本身输出，help目标把可用目标整理成帮助清单，distclean在clean 基础上再删除 *.bak.* 与 backup_logs。
 
图15　增强版 Makefile 内容
依次执行 help、all、run、depends、clean、distclean 六个目标，验证各目标的功能。
make help
make all
make run
make depends
make clean
make distclean
如图16所示：make help 列出了全部可用目标及说明；make all 依次编译 main.c 与 hello.c，并输出“开始链接 hello（版本 1.0）”，说明 VERSION 被正确引用；make run 编译并直接运行程序；make depends 打印源文件、目标文件、依赖文件与最终目标四项信息；make clean 删除可执行文件与目标文件；makedistclean在清理后进一步删除备份文件与 backup_logs 目录，验证了依赖目标 clean 会先被执行。
 
图16　增强版 Makefile 各目标执行结果
五、思考题
1．脚本 1 除 if-elif 外能否用 case 改写？给出核心写法。
可以。case 用通配符模式匹配，[2][0-9] 正好对应 20 至 29 的全部取值，比逐条写 [ ] 判断更简洁：
read -p "Input your age! " age
case $age in
    [2][0-9]) echo "Please go to room 101!" ;;
    [3][0-9]) echo "Please go to room 201!" ;;
    [4][0-9]) echo "Please go to room 301!" ;;
    [5][0-9]) echo "Please go to room 401!" ;;
    [6][0-9]) echo "Please go to room 501!" ;;
    *) echo "Please wait at the door!" ;;
esac
需要注意case只能匹配单个模式，不能像if那样表达18以下的具体范围，非法字符会被*分支接住而不是给出错误提示，因此若同时保留数字校验，仍需在 case 前加一段 [[ =~ ]] 判断。
2．脚本 2 中 tee -a 的作用是什么？如果只用 > 或 >>，会丢失屏幕输出还是文件写入？
tee从标准输入读取内容，一份写到标准输出（屏幕），一份写入指定文件，a表示以追加方式写入而不是覆盖。因此teea同时保留屏幕输出与文件记录，实验中图8的日志文件内容与屏幕输出完全一致就是证明。
如果只用 >或 >>，重定向会把标准输出整体改道到文件，屏幕上不再显示任何内容，文件写入仍然正常，也就是说丢失的是屏幕输出而不是文件内容。反之若只输出到屏幕不重定向，丢失的才是文件记录。
3．若要让备份同时生成压缩包（.tar.gz）而不是复制副本，应把 cp -r 替换成什么命令？
把 cp -r "$item" "${item}.bak.$TS" 改为：
tar -zcvf "${item}.bak.${TS}.tar.gz" "$item"
其中z表示用gzip压缩、c表示创建归档、v显示过程、f指定输出文件名。注意参数顺序应先写输出文件名再写被打包的路径，否则tar会把文件名当成要打包的内容。
4．如何在脚本中加入参数个数检查，没有传入备份文件时提示用法并退出？
在脚本开头、创建日志目录之前加入：
if [ $# -eq 0 ]; then
    echo "错误：未指定要备份的文件或目录！"
    echo "用法：$0 <文件1> [文件2] [文件3] ..."
    echo "示例：$0 test_dir file2.c"
    exit 1
fi
$#是参数个数，eq0表示没有参数；exit1返回非零状态码，表示脚本异常结束，这样在与其他脚本串联时可以被识别为失败。退出码0才表示成功。
六、实验总结
本次实验完成了两个 Shell 脚本的编写与调试。age_room.sh 掌握了 read 读取输入、正则校验、if-elif 多分支与 exit 提前退出；test2_backup.sh 掌握了 for 遍历 $@、$# 参数计数、date 生成时间戳、mkdir -p 建目录、tee a双路输出与cpr递归备份。四个输入测试覆盖了正常值、边界值、超范围与非法字符，验证了脚本的分支完整性。bashx则让脚本的执行过程变得可见，能直接看到每条判断的实际取值与变量展开结果。
Makefile部分完成了从基础版到增强版的三个层次：基础版理解了“目标:依赖+Tab命令”的结构与增量编译原理；变量版体会到用变量和模式规则消除重复的价值；增强版则通过 $@、$^、$< 自动变量、@ 抑制回显、.PHONY伪目标以及run、depends、help、distclean等辅助目标，使构建脚本具备实际工程中的可用性。
实验中遇到的问题主要有三处：一是在家用目录下直接运行脚本导致提示找不到文件，用cd回到正确目录后解决；二是if条件中的方括号两侧忘记留空格，脚本报 command not found；三是 Makefile 命令前误用空格而非 Tab，make报missingseparator。这三个问题分别对应“工作目录”“语法空格”“缩进字符”，说明Shell与Makefile对格式的敏感程度远高于普通文本，写完后先用 bash -n 或 bash -x 检查、再执行，可以避免大部分低级错误。
-

