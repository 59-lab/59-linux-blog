---
title: "实验二：Linux 文件管理及文件过滤实践"
date: 2026-10-20
draft: false
categories: ["Linux课程"]
tags: ["文件管理", "命令行"]
---
实验二  Linux文件管理及文件过滤实践
一、实验目的
掌握Linux文件的创建、复制、移动、删除以及软链接、硬链接等文件管理操作。
熟悉tree、ls1命令查看目录结构与文件属性，理解文件类型与权限字段的含义。
掌握Vim编辑器的普通模式、插入模式与命令行模式，能够完成编辑、保存、查找与替换。
掌握grep、sed、awk三个文本处理工具的基本用法，理解正则表达式与字段分割的含义。能够把重定向、管道与文本工具组合起来，完成文本检索、过滤、统计等综合任务。
二、实验原理
（一）Linux 文件管理与链接
Linux中一切皆文件，文件名只是用户看到的一个入口，真正的数据与元信息（权限、大小、时间戳、数据块位置）保存在 inode 中。硬链接与源文件共用同一个inode，相当于给同一份数据起了两个名字，删除其中一个名字数据仍然存在，因此硬链接不能跨文件系统，也不能指向目录；软链接（符号链接）是一个独立的小文件，内容只是目标文件的路径字符串，类似Windows的快捷方式，可以跨越分区、可以指向目录，但原文件被删除后链接就会失效。
（二）Vim 的三种模式
Vim分为普通模式、插入模式和命令行模式。启动后默认处于普通模式，所有按键都是操作命令，用于移动光标、删除、复制、粘贴、撤销；按 i、a、o 等键进入插入模式，此时输入的内容才作为正文写入文件；按Esc回到普通模式，再输入冒号进入命令行模式，执行保存、退出、替换、显示行号等指令。三种模式分工明确，使大量文本的编辑不必依赖鼠标，是Linux下最常用的文本编辑方式。
（三）三大文本处理工具
grep、sed、awk是Linux文本处理的核心工具，三者的侧重点不同，不能完全相互替代，具体分工见表1。
表1　grep、sed、awk 的分工
工具	作用层次	主要能力	典型场景
grep	按行	按正则表达式筛选出匹配的行，可统计行数、显示行号、反向选择	在日志、配置文件中查找含某个关键字的行
sed	按行	流式编辑，对匹配的行执行替换、删除、插入、打印指定范围	批量替换配置项、删除注释行、截取第 2 至 4 行
awk	按字段	把每行按分隔符切成字段，支持条件判断、求和、计数、格式化输出	按列提取数据、计算总分平均分、按类别分组统计
（四）重定向与管道
重定向把命令的标准输出写到文件：>为覆盖写入，文件原有内容被清空；>>为追加写入，新内容接在原内容之后；>与2>&1还可把错误输出一并重定向。管道符则把前一条命令的标准输出直接交给后一条命令作为标准输入，不产生中间文件，因此可以把grep、sed、awk、sort、uniq等工具串成一条命令完成复杂处理。
三、实验仪器
表2　实验软硬件环境
类别	名称与规格	说明
操作系统	Ubuntu 20.04 / 22.04	已配置普通用户与 sudo 权限
终端	GNOME Terminal	在图形界面中使用，可用 Ctrl+Alt+T 打开
文本编辑器	Vim	系统自带，无需额外安装
文本工具	grep、sed、awk	系统自带 GNU 版本，默认已安装
辅助工具	tree、sort、uniq、cat	tree 需 sudo apt install tree 安装，其余自带
四、实验内容与步骤
（一）创建实验目录与文件
在家目录下建立本次实验的专用目录，并在其中创建三个子目录和三个测试文件，用 echo 写入初始内容。
cd ~
mkdir -p file_experiment/{dir1,dir2,dir3}
cd file_experiment
ls -R
touch file1.txt file2.txt file3.log
echo "Hello Linux" > file1.txt
echo "This is file2" > file2.txt
echo "Error: test log" > file3.log
cat file1.txt
执行结果如图1所示，cat输出HelloLinux，说明文件已成功创建并写入了内容。
 
图1　创建实验目录与文本文件
（二）复制、移动与查看目录树
练习单文件复制、目录递归复制、文件移动与重命名，最后用 tree 查看整体结构。
cp file1.txt dir1/
cp file2.txt dir2/
cp -r dir1 dir1_backup
mv file3.log dir3/error.log
mv *.txt dir1/
tree .
执行结果如图2所示。tree 显示共 4 个目录、5 个文件：dir1 中已有 file1.txt 与 file2.txt，dir1_backup 是 dir1 的完整副本，dir3 中的 file3.log 已重命名为 error.log。这一步可以验证 -r 递归复制与 mv 的重命名作用。
 
图2　复制、移动与 tree 查看目录树
（三）创建硬链接与软链接
对同一文件分别建立硬链接与软链接，再用 ls -l 对比两种链接的差异。
ln dir1/file1.txt hard_link_file1
ln -s dir1/file1.txt soft_link_file1
ls -l
如图3所示，hard_link_file1 的文件类型位为“-”，表示它与普通文件一样是真实文件，且链接计数为 2；soft_link_file1的类型位为“l”，末尾显示“->dir1/soft_link_file1的指向目标”，说明它是符号链接，只是一个存放路径的小文件。
 
图3　硬链接与软链接对比
（四）Vim 编辑学生成绩文件
用Vim新建学生成绩文件student_scores.txt，每行一条记录，共九个字段：姓名、成绩、性别、专业。文件内容为9名学生的成绩数据，作为后续grep、sed、awk 练习的素材。
vim student_scores.txt
# 按 i 进入插入模式，逐行输入 9 条记录，按 Esc 返回普通模式，输入 :wq 保存退出
编辑界面如图4所示，左下角为行号与列号显示，说明处于普通模式、文件共 9 行。
 
图4　用 Vim 录入学生成绩数据
（五）grep 文本检索
分别练习按专业精确匹配、按性别匹配、忽略大小写、显示行号、反向筛选与统计匹配行数。
grep ComputerScience student_scores.txt
grep Male student_scores.txt
grep -i "geo" student_scores.txt
grep -n female student_scores.txt
grep -v male student_scores.txt
grep -c Geology student_scores.txt
执行结果如图5所示。grepi忽略大小写，因此Geomatics、Geolog都被“geo”匹配到并高亮显示；grep -c 统计出 Geology 专业共有 2 行记录。
 
图5　grep 各类检索方式执行结果
（六）sed 流编辑
练习用sed做替换、原地替换加备份、删除指定行、打印指定行范围以及按内容删除。
sed "s/ComputerScience/CS/g" student_scores.txt
sed -i.bak "s/ComputerScience/CS/g" student_scores.txt
cat student_scores.txt
sed "3d" student_scores.txt
sed -n "2,4p" student_scores.txt
sed "/Geology/d" student_scores.txt
执行结果如图6所示。第一条不加i时只把结果输出到屏幕，原文件不变；加 -i.bak 后直接修改原文件并生成 student_scores.txt.bak 备份，因此 cat 时 ComputerScience 已全部变为 CS。sed "3d" 删掉了第 3 行，sed -n "2,4p" 仅打印第 2 至第 4 行，sed "/Geology/d" 删除了所有含 Geology 的行。
 
图6　sed 替换、删除与范围打印
（七）awk 字段处理与统计
练习按字段提取、按条件筛选、求和求平均，以及按专业分组统计人数与平均分。
awk "{print $1, $2}" student_scores.txt
awk "$2>80 {print $1, $2}" student_scores.txt
awk "{sum+=$2} END {printf \"总分: %.2f, 平均分: %.2f\n\", sum, sum/NR}" student_scores.txt
awk "{sum[$4]+=$2;count[$4]++} END {for(i in sum) printf \"%s: 人数=%d, 平均分=%.2f\n\", i, count[i], sum[i]/count[i]}" student_scores.txt
awk -F: "{print $1}" /etc/passwd
执行结果如图7所示。第一条按默认空白分隔提取姓名与成绩两列；第二条筛选出成绩大于80的6 名学生；第三条统计 9 条记录的总分为 741.00、平均分为 82.33；第四条按专业分组，得到 CS 3 人平均分 89.33、Geology 2 人平均分 80.00、Surveying 2 人平均分 67.50、Geomatics 1 人 92.00、Information 1 人 86.00；最后一条用 -F: 指定冒号为分隔符，从 /etc/passwd 中提取第一列用户名。
 
图7　awk 提取字段、条件筛选与求和统计
继续练习用awk结合管道统计各专业人数，并查看/etc/passwd的完整用户名列表，结果如图8所示。uniq -c 在 sort 之后使用，统计出 CS 3 人、Geology 2 人、Surveying 2 人、Geomatics 1 人、Information 1 人，与上一步 awk 分组结果一致。
awk "{print $4}" student_scores.txt | sort | uniq -c
 
图8　/etc/passwd 用户名输出与按专业计数
（八）管道与重定向综合组合
把grep、awk、sed、sort、uniq与重定向组合使用，完成检索、排序取前三、分类计数、替换还原与结果入库等综合任务。
grep CS student_scores.txt | awk "{print $1, $2}"
cat student_scores.txt | sort -k2 -n | tail -3
awk "{print $4}" student_scores.txt | sort | uniq -c
awk "$2>80" student_scores.txt | sed "s/CS/ComputerScience/g"
grep -E "8[0-9]|9[0-9]" student_scores.txt > high_scores.txt
cat high_scores.txt
执行结果如图9所示。第一条先筛选CS专业再提取姓名与成绩；第二条按第2列数值升序排序后取最后三行，得到成绩最高的sun7、li4、chen8；第四条把CS还原为ComputerScience 全称；最后一条用扩展正则匹配 80 至 99 分的记录并写入新文件 high_scores.txt，再用 cat 验证文件内容。
 
图9　管道与重定向综合组合命令
五、思考题
1．grep、sed、awk 三者可以互相替代吗？各自侧重点是什么？
三者不能完全互相替代。grep的工作层次是“行”，只负责判断某一行是否匹配并输出该行，不具备修改文件的能力，适合在海量文本中快速定位；sed 也是按行处理，但能对匹配行执行替换、删除、插入，属于流编辑器，适合批量修改文件内容；awk把每行拆成多个字段，支持变量、条件、循环和格式化输出，本质是一门小型文本处理语言，适合统计与报表类计算。例如统计各专业平均分，用grep和sed都做不到，只能用awk；而仅仅查找包含某个关键词的行，用 awk 写反而繁琐，直接用 grep 最合适。
2．Vim 的普通模式与插入模式为什么要分开设计？直接像记事本一样输入会有什么问题？
分开设计后，普通模式下每个字母键都是编辑命令，一次按键即可完成移动、删除一行、复制粘贴等操作，不必把手从主键盘区移到鼠标或方向键，处理大量文本和远程终端操作时效率明显更高；插入模式下按键才作为正文字符输入，避免命令与内容混淆。如果像记事本那样随时输入，所有按键都被当成字符，删除、复制、跳转都要依赖鼠标菜单，在纯字符终端里甚至无法操作，同时也不利于批量重复修改。
3．如何用一条命令统计 /etc/passwd 文件中各 shell 类型的使用次数？
使用 awk 按冒号取第 7 列（登录 shell 字段），再交给 sort 与 uniq -c 计数：
awk -F: "{print $7}" /etc/passwd | sort | uniq -c | sort -nr
其中 uniq 只能统计相邻的重复行，因此必须先 sort；末尾再加一次 sort -nr 可让结果按次数从多到少排列。
4．硬链接与软链接的区别是什么？各有什么优缺点？
硬链接与源文件共享同一个inode和数据块，只是目录项多了一个名字，因此不占用额外空间，源文件名删除后数据仍可通过硬链接访问；但它不能跨文件系统，也不能为目录建立硬链接，并且部分程序对硬链接的识别不够直观。
软链接是独立的文件，内容是目标的路径，占用一个inode，可以跨分区、可以指向目录，路径修改后还能重新指向；缺点是依赖目标路径，原文件被删除或移动后链接即失效，形成“断链”。实际使用中，需要长期保存同一份数据、节省空间的场景用硬链接，需要指向目录或跨分区引用时用软链接。
六、实验总结
本次实验完成了Linux文件管理的完整流程：用mkdirp一次创建多级目录，用 touch与 echo 生成文件，用 cp -r 递归复制目录，用 mv 完成移动与重命名，用 tree直观查看目录层级，并通过lsl的类型位理解了硬链接与软链接的本质差异。Vim 部分熟悉了模式切换与保存退出的操作，明确了普通模式下按键是命令而不是输入内容。
文本处理部分掌握了 grep 的 -i、-n、-v、-c 等常用选项，理解了 sed 不加 -i 只输出到屏幕、加了i才修改原文件的区别，也体会到i.bak自动备份的价值；awk部分掌握了默认空白分割、-F指定分隔符、按列取值、条件筛选、END 块求和求平均以及用数组做分组统计的写法。管道与重定向的组合则把各类工具串成一条命令，用sort与 uniq -c 完成了分类计数，用 > 把筛选结果写入新文件。
实验中遇到的问题主要是命令拼写与参数的遗漏，例如awk脚本中引号未成对导致shell等待输入而卡住，按Ctrl+C中断后重新输入完整命令才解决；另有在错误目录下执行命令导致提示 No such file or directory，用 cd 回到 file_experiment目录后恢复正常。由此体会到：Linux命令对空格、引号和当前工作目录都很敏感，执行前应先确认pwd，命令中的引号必须成对，遇到长时间无响应应先怀疑引号或重定向是否写完整。
---

