
ARM Compiler 6  Clang
ARM Compiler 5  GCC
编译器扩展属性

①gcc-arm-none-eabi：基于 GNU 编译器集合（GCC）的交叉编译器，专门用于编译 ARM 架构的嵌入式系统。Arm 表示目标架构是 ARM；none 表示没有指定供应商或操作系统；eabi 表示嵌入式应用程序二进制接口（Embedded Application Binary Interface），是一种用于嵌入式系统的标准接口；gcc 表示 GNU 编译器集合（GNU Compiler Collection）。
②cmake-3.31.0-rc 1：跨平台构建系统生成器
③cygwin： Windows 系统上运行的类 Unix 模拟环境
④openOCD：开源的片上调试工具

## 算术转换-类型转换

(unsigned char)c >> 4是先转型为 unsigned char，后位操作

### 溢出时：强转为或赋值发生回绕
表达式 (uint8_t)200 + (uint8_t)100 的结果类型与值是？
强转为(uint8_t)或赋值给(uint8_t)时才会回绕

### 1、类型转换优先级
当不同类型的数据参与运算时，C 语言遵循“寻常算术转换”(Usual Arithmetic Conversions)规则，将低等级类型向高等级类型进行转换。C 语言定义明确的类型转换层次，当需要算术转换时，排名较低的类型会转换为排名较高的类型：
```
long double > double > float > unsigned long long > 
long long > unsigned long > long > unsigned int > int
```
注：在进行上述比较前，所有比 int 小的整型（如 char、short）会经历“整型提升”，自动转换为 int 或 unsigned int

### 2 、各数据类型遇到不同数据类型时的转换规则
- 浮点型混合运算: 只要表达式中存在浮点数，就会优先向浮点型转换。即使仅包含 float，也会先统一转换为 double 再进行运算以保证精度。
- 整型与浮点型混合: 整型数据会被自动转换为对应的浮点型。
	- 例如 int 遇到 double, int 会转换为 double 。
- 不同长度的整型混合: 向数据长度更长、范围更大的类型转换。
	- 例如 int 遇到 long, int 会转换为 long 。
- 同长度有符号与无符号整型混合: 当两种类型的字节数 (位宽)相同，且一个是无符号类型，另一个是有符号类型时，有符号类型会被转换为无符号类型。

3、int 遇到 unsigned int 的转换结果
Int 会转化为 unsigned int, 而不是 unsigned int 转化为 int。

在 32 位或 64 位主流系统中，int 与 unsigned int 的位宽相同。根据上述“同长度有符号与无符号整型混合"的规则，unsigned int 的转换等级高于 int。因此，在运算或比较时，int 会被隐式转换为 unsigned int，且最终运算结果的类型也是 unsigned int。

⚠️核心注意与潜在风险：
当负数 (如-1)被转换为 unsigned int 时，计算机会直接将其在内存中的补码形式解释为无符号数。例如在 32 位系统下，-1 的补码会被解释为 4294967295 (即极大的正数)。这常常导致在比较大小 (如-1<1 U)或混合加减法时，得出完全违背数学直觉的结果，是 C 语言编程中极易引发 Bug 的隐患。



## 数据字符格式
%d 整型
%ld 长整型
%u 十进制无符号
%o 八进制
%x 十六进制
%c 单字符
%s 字符串
%f 单精度浮点数
%lf：用于双精度浮点型数据的输出
%m.nd：用于指定整型数据的输出宽度和精度。其中 m 表示输出的最小宽度，n 表示小数点后的位数。
%m.nf：用于指定浮点型数据的输出宽度和精度。其中 m 表示输出的最小宽度，n 表示小数点后的位数。
%m.ns：用于指定字符串型数据的输出宽度和精度。其中 m 表示输出的最小宽度，n 表示输出的最大字符数。

```
%d：用于整型数据的输出。
	例如：int num = 10; printf (“The number is %d”, num); 
	输出结果为：The number is 10。
%c：用于字符型数据的输出。
	例如：char ch = ‘A’; printf (“The character is %c”, ch); 
	输出结果为：The character is A。
%s：用于字符串型数据的输出。
	例如：char str[] = “Hello World”; printf (“The string is %s”, str); 
	输出结果为：The string is Hello World。
%f：用于单精度浮点型数据的输出。
	例如：float num = 3.14; printf (“The number is %f”, num); 
	输出结果为：The number is 3.140000。
%lf：用于双精度浮点型数据的输出。
	例如：double num = 2.71828; printf (“The number is %lf”, num); 
	输出结果为：The number is 2.718280。
	
除了以上常用的格式化输出符号，C 语言还提供了一些更高级的格式化输出符号，如%m.nd、%m.nf 和%m.ns 等。这些符号用于指定输出的精度和宽度，以便更精确地控制输出格式。

%m.nd：用于指定整型数据的输出宽度和精度。其中 m 表示输出的最小宽度，n 表示小数点后的位数。
	例如：int num = 12345; printf (“The number is %6.3 d”, num); 输出结果为：The number is 12345.000（前面有 5 个空格）。
%m.nf：用于指定浮点型数据的输出宽度和精度。其中 m 表示输出的最小宽度，n 表示小数点后的位数。
	例如：float num = 3.14159; printf (“The number is %. 2 f”, num); 输出结果为：The number is 3.14。
%m.ns：用于指定字符串型数据的输出宽度和精度。其中 m 表示输出的最小宽度，n 表示输出的最大字符数。
	例如：char str[] = “Hello World!” printf (“The string is %. 10 s”, str);
	输出结果为：The string is Hello Worl（截断了多余的字符）。
```


```
%x,%X,% #x ,% #X ;

说明符	含义	     前缀	  字母大小写	    示例 (值 255)
%x	    十六进制小写	 无	      小写 (a-f)	ff
%X	    十六进制大写	 无	      大写 (A-F)	FF
%#x	    十六进制小写	 有(0x)	  小写 (a-f)	0xff
%#X	    十六进制大写	 有(0X)	  大写 (A-F)	0XFF

对于十六进制来说，#标志会在非零值前加0x或0X前缀。若输出0通常是直接输出0，而不是0x0
```


```
`%a` 打印十六进制浮点位模式，排查舍入时唯一可靠
```


## Pragma pack
```
在C语言中，#pragma pack(1)是一个编译器指令，用于控制结构体的内存对齐。默认情况下，编译器会根据结构体中最大成员的大小来对齐整个结构体，这可能会导致内存空间的浪费。使用#pragma pack(1)可以将结构体的对齐方式设置为1字节，从而减少内存占用。
#pragma pack(show)：显示当前内存对齐的字节数。
#pragma pack(n)：设置编译器按照n个字节对齐，n可以是1, 2, 4, 8, 16等。
#pragma pack(push)和#pragma pack(pop)：用于保存和恢复当前的对齐设置。
__attribute__((packed)) 是 GCC 编译器特有的语法，用于告诉编译器取消结构体在编译过程中的优化对齐，按照实际占用字节数进行对齐。这种方式可以减少结构体的内存占用，但可能会影响访问速度

```


## Const 结合指针--左定值右定向
```
Const优先左结合而后右结合
重点： const优先左结合而后右结合。 意味着const若是左边有值（类型或指针）则与左边值结合，若是左边没有值则再与右边值结合。 
	如 int const * 与 const int * 等价，效果都是 指向的值不可改，指针可以指向别处，优先推荐左结合写法即 int const *, 结合后结合的两个不参与后面结合，可强化记忆。 
	作用：表示值是常量类型，其值不能改。

常量指针（左定值） : 当const位于*的左边时，表示指针指向的内容是常量，不能被修改，但指针本身可以指向其他地址。
指针常量（右定向） : 当const位于*的右边时，表示指针本身是常量，不能指向其他地址，但指针指向的内容可以被修改。 
(
左定值：当const位于*左边时，表示指针指向的值是常量，值不可变。
右定向：当const位于*右边时，表示指针本身是常量，指针的地址不可变。
)
```

```
RCC_APB 2 ENR |= (1 u << 2);     /* ★ 1 u：无符号后缀，避免 1<<31 类 UB */
 RCC_APB 2 ENR |= (1 u << 31); 和 RCC_APB 2 ENR |= (1 << 31);
```


## C语言基础：结构体从入门到精通：定义/嵌套/内存对齐/柔性数组，附避坑指南
https://mp.weixin.qq.com/s/zCGl1Q7GrA3j7gKTbWkHtQ


## Git
![[../../annex/C语言查漏补缺_image_1.jpg]]

## 串口 IAP
https://mp.weixin.qq.com/s/iIcUNZFyAqFCULxWNg-wTw
串口 IAP 拆成 5 步讲透：  
① 分区怎么划，bootloader 和 APP 各占多少  
② 协议帧怎么定，帧头、长度、CRC 少一个都会翻车  
③ 状态机怎么走，从收指令到收完固件全程可控  
④ 跳转设三道闸，SCB->VTOR 一行定生死  
⑤ 双 APP 备份，升级失败自动回退旧固件


## 8 大网络协议速查
https://mp.weixin.qq.com/s/jf-Jn4QdEhE_YOgBVUQJ_A

![[../../annex/C语言查漏补缺_image_2.jpg]]





































# END