
#### 一、基础知识
![[../../annex/C复习_image_1.png]]
32 位系统中指针占 4 个字节

![[../../annex/C复习_image_2.png]]


![[../../annex/C复习_image_3.png]]

![[../../annex/C复习_image_4.png]]

![[../../annex/C复习_image_5.png]]

![[../../annex/C复习_image_6.png]]

![[../../annex/C复习_image_7.png]]

#### 二、关键字认识
关键字决定了变量的**生命周期（存在时间）** 和**作用域（可见范围）**，对 RAM/ROM 占用至关重要。

##### 1.static 关键字
static 决定生命周期。static 变量的生命周期是【整个程序运行期】。
函数内的 `static` 变量【<font color="#ff0000">只会初始化一次</font>】，再次进入函数时，它保留的是【<font color="#ff0000">保留上次退出时的值</font>】，<font color="#ff0000">绝不会被清零</font>。
![[../../annex/C复习_image_8.png]]

-   **概念**：修改局部变量的存储区域为静态存储区，或<font color="#ff0000">限制全局变量/函数</font>的可见性为本文件。
-   **作用**：
    1.  **修饰局部变量**：改变其存储位置，从栈到静态数据区。<font color="#ff0000">只初始化一次</font>，生命周期延长至整个程序运行期。常用于状态机、计数。
    2.  **修饰全局变量/函数**：将<font color="#ff0000">其链接属性改为内部链接</font>，仅在本 `.c` 文件内可见。这是**模块化编程**的核心，防止命名污染。
-   **优点**：
    -   节省栈空间（尤其对频繁调用的函数）。
    -   提高模块化，隐藏实现细节，增强安全性。
-   **缺点/注意**：
    -   过多使用会增加RAM的固定占用（即使不用也占着）。
    -   在中断和主循环共享 `static` 变量时，需注意原子操作和竞态条件。

<font color="#ff0000">Static 的生命周期：贯穿始终</font>
Static 关键字会将变量的存储区域从栈转移到静态存储区（. Data 或 .bss 段）。
1. 静态存储区的特点
- 在程序启动（main 函数之前）就分配好内存。
- 直到程序结束（或单片机复位）才释放。
- 初始化只发生一次。


```
#include <stdio.h>

void counter(void) {
    static int count = 0; // 注意这行
    count++;
    printf("count = %d\n", count);
}

int main() {
    counter(); // 第一次调用
    counter(); // 第二次调用
    counter(); // 第三次调用
    return 0;
}
```

1.  **程序启动时**：编译器在静态存储区为 `count` 分配了内存，并完成了初始化（赋值为0）。**注意：此时 `counter` 函数还没有被调用。**
2.  **第一次进入 `counter`函数**：
    -   程序看到 `static int count = 0;`这一行。
    -   **关键点**：编译器知道 `count`已经在程序启动时初始化过了，所以它会**跳过这条赋值语句**。 
    -   执行 `count++`，`count`变成 1。
3.  **退出 `counter`函数**：`count`变量**不会被销毁**，它的值（1）安然地留在静态存储区。
4.  **第二次进入 `counter`函数**：
    -   再次看到 `static int count = 0;`
    -   **再次跳过初始化**。 
    -   执行 `count++`，`count`在原来的基础上变成 2。
5.  **后续调用同理**，每次都在上一次的结果上递增。

**回答你的问题：**
> 再次进入该函数时该变量会被清零吗？还是保留上次退出函数时的值？
> 
**答：绝对不会被清零，它保留的是上次退出函数时的值**.​ 所谓的“清零”只发生在**程序刚启动、上电复位**的那一刻（对于未初始化的 `static` 变量，C 标准规定会被初始化为0）。

###### 1. 初始化时机
-   **标准C**：`static`变量的初始化发生在 `main()`函数之前（C Run-Time Initialization阶段）。
-   **嵌入式/单片机**：在 `main()`之前的启动文件（Startup File）中，会有代码负责将 `.data`段从Flash拷贝到RAM，并将 `.bss`段清零。你的 `static`变量就是在这个阶段被初始化的。

###### 2. 复位行为
-   **只有发生复位（Reset）时**，`static`变量才会被重新初始化。
-   如果是看门狗复位、上电复位，一切从头开始，`static`变量回到初始值。
-   如果只是函数调用返回再进入，`static`变量值保持不变。

###### 3. 与 `const` 的结合

```
void func(void) {
    static const int table[3] = {1, 2, 3}; // 放在Flash中，且函数内可见
    // ...
}
```

这里 `table`被放在 Flash（只读）中，它的<font color="#ff0000">生命周期是整个程序运行期</font>，但由于加了 `static`，它的<font color="#ff0000">作用域仅限于 `func`函数内部</font>。这在需要大数组查表且不想占用RAM时非常有用。

![[../../annex/C复习_image_9.png]]









##### 2.extern 关键字
![[../../annex/C复习_image_10.png]]

-   **概念**：声明一个变量或函数是在其他文件中定义的。
-   **作用**：用于<font color="#ff0000">跨文件的变量访问</font>，告诉编译器“这个符号在别处有定义，链接时再找”。
-   **优点**：实现模块间通信。
-   **缺点/注意**：
    -   过度使用会破坏封装性。
    -   头文件中应避免定义（非声明）变量，否则易引发重复定义错误。

##### 3. Const 关键字
const 不决定生命周期，它只决定“只读”权限。
![[../../annex/C复习_image_11.png]]

-   **概念**：定义<font color="#ff0000">只读变量</font>。
-   **作用**
    1.  **修饰普通变量**：<font color="#ff0000">防止意外修改，增强健壮性</font>。 
    2.  **修饰指针**：`const int *p`（指向常量）、`int * const p`（常量指针）。
    3.  **修饰硬件寄存器映射**：表示只读寄存器。
    4.  **修饰字符串/查表数据**：配合编译器将其放入ROM/Flash，节省宝贵的RAM。
-   **优点**：提高代码安全性，明确设计意图，节省RAM。
-   **缺点/注意**：
    -   在极少数老旧编译器中，`const`变量可能仍被分配在RAM中。
    -   试图修改`const`变量是未定义行为。

##### 4. Volatile 关键字
![[../../annex/C复习_image_12.png]]

-   **概念**：防止编译器进行“<font color="#ff0000">过度优化</font>”，确保每次都从内存（而非寄存器缓存）读取变量值。
-   **作用**：用于可能被**异步修改**的变量。三大场景：
    1.  **中断服务程序（ISR）与主循环共享的变量**。 
    2.  **多线程/RTOS任务间共享的变量**。 
    3.  **硬件寄存器**（映射到内存地址的外设寄存器）。
-   **优点**：保证程序行为的正确性，避免因优化导致的逻辑错误。
-   **缺点/注意**
    -   禁止编译器优化，可能降低执行效率。
    -   **误用不会报错，但会导致隐蔽的Bug；该用时不用是严重错误。**

#####  register 关键字
-   **概念**：建议编译器将变量存储在CPU寄存器中而非内存中。
-   **作用**：加快访问速度，适用于高频使用的变量（如循环计数器）。
-   **优点**：理论上最快。
-   **缺点/注意**：
    -   现代编译器优化能力很强，<font color="#ff0000">通常忽略此关键字</font>。
    -   不能取地址（`&`）。
    -   可用数量极少，建议由编译器决定。

##### goto 语句
在C语言中，**goto语句**允许程序无条件地跳转到同一函数内的某个标记位置。虽然在现代编程实践中不推荐使用goto语句，因为它会使程序的控制流难以跟踪，增加代码的复杂性和维护难度，但了解其基本用法仍然是有益的。

##### 5. 数组和指针
![[../../annex/C复习_image_13.png]]

![[../../annex/C复习_image_14.png]]

##### 6 .函数
###### 函数三要素
![[../../annex/C复习_image_15.png]]

###### 函数指针
![[../../annex/C复习_image_16.png]]

###### 回调函数
![[../../annex/C复习_image_17.png]]

###### 递归函数
![[../../annex/C复习_image_18.png]]

##### 7 .结构体-联合体

![[../../annex/C复习_image_19.png]]

![[../../annex/C复习_image_20.png]]

![[../../annex/C复习_image_21.png]]

![[../../annex/C复习_image_22.png]]

##### 8 .宏定义-typeof-枚举
![[../../annex/C复习_image_23.png]]

![[../../annex/C复习_image_24.png]]

### 三、 结构体、联合体与位操作
用于高效管理硬件寄存器和处理紧凑数据。

#### struct
-   **概念**：<font color="#ff0000">将多个不同类型的变量组合成一个整体</font>。
-   **作用**：
    -   组织复杂数据（如传感器数据包、通信协议帧）。
    -   **映射硬件寄存器组**（将外设的所有寄存器定义为一个结构体）。
-   **优点**：代码可读性好，数据管理方便，访问效率高。
-   **缺点**：可能存在因对齐（Alignment）造成的填充字节浪费。

##### 一、结构体 (`struct`)：把硬件“对象化”

**核心思想**：将多个不同类型的数据打包成一个整体。在嵌入式中最主要的作用是**映射硬件寄存器**和**定义协议帧**。

###### 例子1：映射单片机的 GPIO 寄存器（最经典用法）
以STM32为例，一个GPIO端口通常有这些寄存器：`MODER`（模式）、`OTYPER`（输出类型）、`IDR`（输入数据）、`ODR`（输出数据）等。它们在内存中是连续排列的。

如果不使用结构体，你需要这样定义：
```
#define GPIOA_MODER (*(volatile unsigned int *)0x40020000)
#define GPIOA_OTYPER (*(volatile unsigned int *)0x40020004)
// ... 需要记住每个地址偏移量，非常痛苦
```

使用结构体优化：
```
// 定义一个结构体，对应GPIO外设的所有寄存器
typedef struct {
    volatile uint32_t MODER;   // 偏移地址 0x00
    volatile uint32_t OTYPER;  // 偏移地址 0x04
    volatile uint32_t OSPEEDR; // 偏移地址 0x08
    volatile uint32_t PUPDR;   // 偏移地址 0x0C
    volatile uint32_t IDR;     // 偏移地址 0x10
    volatile uint32_t ODR;     // 偏移地址 0x14
    // ... 省略其他寄存器
} GPIO_TypeDef;

// 定义GPIOA的基地址
#define GPIOA ((GPIO_TypeDef *)0x40020000)
#define GPIOB ((GPIO_TypeDef *)0x40020400)

// 使用时变得极其直观，像操作对象一样操作硬件
void gpio_init(void) {
    // 设置PA5为输出模式
    GPIOA->MODER |= (1 << 10); // 直接通过指针访问成员
    // 设置PA5输出高电平
    GPIOA->ODR |= (1 << 5);
}
```

**优势**：
1.  **可读性极强**：`GPIOA->ODR`比 `*((volatile uint32_t *)0x40020014)`直观得多。
2.  **安全性**：编译器会帮我们处理地址偏移，不用担心算错地址。
3.  **可移植性**：换一个型号的单片机，只要改基地址即可。




#### union
-   **概念**：<font color="#ff0000">所有成员共享同一段内存空间</font>。
-   **作用**：
    -   **同一数据多种解读**（如：将32位整数拆分为4个字节，或浮点数与整数位模式转换）。
    -   **节省内存**（在RAM极小的MCU中非常有用）。
    -   解析通信协议帧。

-   **优点**：极致的内存利用率，灵活的数据解析方式。
-   **缺点**：同一时刻只能使用一个成员，操作不当易导致数据混乱。

##### 二、联合体 (`union`)：同一块内存的不同视角
**核心思想**：所有成员共享同一段内存首地址。主要用于**数据解析**和**节省内存**。

###### 例子2：解析通信协议（串口接收数据）
假设你的单片机通过串口接收到一个4字节的数据包，这4个字节组合起来是一个`float`类型的温度值，或者是一个`uint32_t`的状态码。

**使用联合体解析：**

```
// 定义一个联合体，共享4字节内存
typedef union {
    float temp_float;        // 解释为浮点数
    uint32_t status_code;   // 解释为整数
    uint8_t bytes[4];       // 解释为4个独立的字节
} DataPacket_t;

DataPacket_t packet;

// 模拟串口接收数据（假设低位在前）
packet.bytes[0] = 0xCD;
packet.bytes[1] = 0xCC;
packet.bytes[2] = 0x8C;
packet.bytes[3] = 0x3F; 

// 不需要任何复杂的移位操作，直接读取浮点数！
printf("Temperature: %.2f\n", packet.temp_float); 
// 输出: Temperature: 1.10 (0x3F8CCCCF 对应的浮点数正是1.1)
```

**优势**：
-   **无需手动移位**：直接通过不同的成员名访问同一块数据的不同解释方式，代码非常干净。
-   **效率高**：避免了中间变量的拷贝。

###### 例子3：节省 RAM（位拆分）
在 RAM 极小的8位单片机（如51、AVR）中，如果你想用一个字节存储8个布尔状态，可以使用联合体配合结构体：

```
typedef union {
    uint8_t all_flags; // 作为一个整体访问（1字节）
    struct {           // 拆分成8个位
        uint8_t flag_heartbeat : 1; // 位0: 心跳标志
        uint8_t flag_error     : 1; // 位1: 错误标志
        uint8_t flag_tx_ready  : 1; // 位2: 发送就绪
        uint8_t flag_rx_ready  : 1; // 位3: 接收就绪
        uint8_t reserved       : 4; // 位4-7: 预留
    } bit;
} SystemFlags_t;

SystemFlags_t sys_flags;

// 设置错误标志
sys_flags.bit.flag_error = 1; 

// 检查发送是否就绪
if(sys_flags.bit.flag_tx_ready) {
    // ...发送数据
}

// 直接清除所有标志（非常快）
sys_flags.all_flags = 0x00;
```

**优势**：
-   **极致省内存**：只用1个字节干了8个`bool`变量的活。
-   **操作灵活**：既可以按位操作，也可以一键清空或赋值。

---

##### 三、位操作 (`Bitwise Operations`)：硬件控制的手术刀

**核心思想**：直接对二进制位进行操作。在嵌入式中是**配置寄存器**和**判断状态**的唯一手段。

###### 例子4：配置寄存器（置位、清位、取反）
这是嵌入式工程师每天做得最多的事情。

```
#define LED_PIN 5
#define TIMER_ENABLE_BIT 0

// 1. 置位 (Set): 打开LED
// 将 GPIOA->ODR 的第 5 位设为 1
GPIOA->ODR |= (1 << LED_PIN); 
// 原理: 或运算(|)，1 | 任何数 = 1

// 2. 清位 (Clear): 关闭LED
// 将 GPIOA->ODR 的第 5 位设为 0
GPIOA->ODR &= ~(1 << LED_PIN); 
// 原理: 先取反(1<<5 变成 0b111...011111)，再与运算(&)，0 & 任何数 = 0

// 3. 切换 (Toggle): 翻转LED状态
// 如果原来是1变0，原来是0变1
GPIOA->ODR ^= (1 << LED_PIN); 
// 原理: 异或运算(^)，相同为0，不同为1

// 4. 检查 (Check): 检查定时器是否使能
if (TIMER->CTRL & (1 << TIMER_ENABLE_BIT)) {
    // 如果第0位是1，说明定时器正在运行
}
```

###### 例子5：提取特定位段（Bit Field Extraction）
假设一个状态寄存器 `STATUS_REG`的值是 `0b10110101`，其中：
-   高4位 `[7:4]`代表错误代码。
-   低4位 `[3:0]`代表当前模式。

```
uint8_t status = STATUS_REG; // 假设读出来是 0xB5 (10110101)

// 提取低4位（模式）
uint8_t mode = status & 0x0F; // 0xB5 & 0x0F = 0x05

// 提取高4位（错误代码）
uint8_t error_code = (status >> 4) & 0x0F; // (0xB5>>4)=0x0B, 0x0B & 0x0F = 0x0B

printf("Mode: %d, Error: %d\n", mode, error_code); // 输出 Mode: 5, Error: 11
```

##### 四、三者结合的综合案例：配置一个外设

假设我们要配置一个虚构的ADC（模数转换器）控制寄存器。
**需求**：
1.  寄存器地址：`0x40012400`。
2.  第0位：ADON（1=开启，0=关闭）。
3.  第1位：CONT（1=连续转换，0=单次转换）。
4.  第[3:2]位：采样周期（00=3周期，01=15周期，10=28周期，11=56周期）。
5.  第[7:4]位：通道选择（0~15）。

**代码实现：**
```
// 1. 定义寄存器映射结构体
typedef struct {
    union {
        uint32_t reg; // 整体访问
        struct {
            uint32_t ADON      : 1; // 位 0
            uint32_t CONT      : 1; // 位 1
            uint32_t SAMPLE    : 2; // 位 [3:2]
            uint32_t CHANNEL   : 4; // 位 [7:4]
            uint32_t RESERVED  : 24;// 位 [31:8]
        } bits; // 位段访问
    } CR; // 控制寄存器
    
    uint32_t DR; // 数据寄存器 (偏移 0x04)
} ADC_TypeDef;

// 2. 定义硬件地址
#define ADC1 ((ADC_TypeDef *)0x40012400)

// 3. 配置函数
void adc_config(void) {
    // 方法A：使用位操作（最通用，兼容所有编译器）
    ADC1->CR.reg = 0; // 先清零
    ADC1->CR.reg |= (1 << 0);               // 开启ADON
    ADC1->CR.reg |= (1 << 1);               // 连续转换
    ADC1->CR.reg |= (0x02 << 2);            // 采样周期设为28 (10b)
    ADC1->CR.reg |= (0x07 << 4);            // 选择通道7
    
    // 方法B：使用位段（代码最直观，但注意编译器对齐差异）
    ADC1->CR.bits.ADON = 1;
    ADC1->CR.bits.CONT = 1;
    ADC1->CR.bits.SAMPLE = 2;   // 28周期
    ADC1->CR.bits.CHANNEL = 7;
    
    // 等待转换完成（检查状态）
    while (!(ADC1->SR & (1 << 1))) { 
        // 等待 EOC (End of Conversion) 标志置位
    }
    
    // 读取结果
    uint16_t ad_value = ADC1->DR;
}
```

#### enum
-   **概念**：<font color="#ff0000">定义枚举类型</font>，本质是整型常量的集合。
-   **作用**：替代`#define`定义状态、命令、错误码等。
-   **优点**
    -   增加代码可读性。
    -   便于调试（调试器可显示枚举名）。
    -   有类型检查（比宏更安全）。
-   **缺点**：具体底层类型是 `char` 还是 `int` 由编译器决定，可能不明确。

#### typedef--取别名
-   **概念**：为已有类型<font color="#ff0000">创建别名</font>。
-   **作用**：
    -   简化复杂类型声明（如`uint8_t`, `volatile uint32_t *`）。
    -   提高代码可移植性（通过重定义屏蔽不同平台的基础类型差异）。
    -   使代码意图更清晰（如`typedef struct {...} DeviceHandle_t;`）
-   **优点**：代码简洁、可移植、易维护。
-   **缺点**：滥用可能导致类型系统混乱，增加阅读难度。

![[../../annex/C复习_image_25.png]]

#### 内存对齐陷阱问题

##### 一、什么是内存对齐？
**CPU访问内存时，并不是以字节为单位随意访问的，而是以特定的“块”（如 2字节、4字节、8字节）为单位进行读取。**

如果一个变量的**起始地址**正好是其**数据类型大小**的整数倍，就称为**自然对齐**
-   `char`(1字节): 可以从任意地址开始（1的倍数）。
-   `short`(2字节): 必须从偶数地址开始（2的倍数）。
-   `int`(4字节): 必须从4的倍数的地址开始。
-   `double` (8字节): 必须从8的倍数的地址开始。

-   **32位系统**：通常以 4字节为单位访问。
-   **64位系统**：通常以 8字节 为单位访问。

##### 二、为什么需要对齐？（陷阱的根源）
1.  **性能损失**：如果 `int`变量跨越了两个对齐块，CPU需要读两次内存才能拼凑出完整的数据。
2.  **硬件异常（嵌入式最致命）**：在 ARM Cortex-M 等架构中，如果执行了**非对齐的访问指令**（特别是 `LDM`/`STM`或某些 `STR`/`LDR`变体），**硬件会直接触发 HardFault**，导致系统死机。

###### 陷阱1：结构体大小“莫名变大”（最常见）
编译器为了保证每个成员都能自然对齐，会在成员之间插入“填充字节”。
**例子**：
```
struct BadStruct {
    uint8_t  a; // 1字节
    uint32_t b; // 4字节
    uint8_t  c; // 1字节
};

// 直觉计算：1 + 4 + 1 = 6 字节
// 实际大小（32位MCU）：sizeof(struct BadStruct) = 12 字节
```

**内存布局分析**：
```
地址  0: [a] (1字节)
地址  1: [Padding] (3字节，为了让 b 对齐到4的倍数地址)
地址  4: [b] (4字节)
地址  8: [c] (1字节)
地址  9: [Padding] (3字节，为了让整个结构体长度是4的倍数，方便数组排列)
```

![[../../annex/C复习_image_26.png]]

**后果**：
-   **RAM 浪费**：明明只需要6字节，却用了12字节。在 RAM 只有几 KB 的8位 MCU（如51、AVR）的单片机上这种浪费是灾难。
-   **数据错乱**：如果你直接用 `memcpy` 拷贝这个结构体到 Flash 或串口，会把无用的填充字节也拷贝过去。


###### 陷阱2：硬件寄存器访问导致 HardFault（最危险）
这是嵌入式特有的致命错误，最常见的死机原因。

**场景**：单片机外设寄存器严格要求地址对齐。

-   ARM Cortex-M 内核要求：32位寄存器必须位于能被4整除的地址。
-   如果你强制让一个 `uint32_t`指针指向一个奇地址（如 `0x20000001`），并尝试写入数据，CPU会直接抛出 **HardFault**（硬件错误异常），程序死机。

```
uint8_t buffer[8] = {0x11, 0x22, 0x33, 0x44, 0x55, 0x66, 0x77, 0x88};

// 将buffer的地址强制转换为指向 uint32_t 的指针
uint32_t *p_data = (uint32_t *)&buffer[1]; 
// buffer[1] 的地址是 0x20000001（奇数地址）

// 尝试读取该地址
uint32_t value = *p_data; 
// 在 Cortex-M3/M4 等内核上，这里直接触发 HardFault！
```
**原因**：你试图从一个非4字节对齐的地址读取一个4字节的整数。

###### 陷阱3：跨平台通信（PC vs MCU）
PC端（X86）和 MCU 端（ARM）的结构体内存对齐策略可能不同，或者你使用了 `#pragma pack`改变了MCU端的对齐方式，但PC端没有同步。

**后果**：双方对同一块数据流的解析结果完全不同。

###### 陷阱 4：网络通信/Flash 存储数据错位（最隐蔽）
你在PC端（X86，通常允许非对齐访问）调试通过的代码，烧录到单片机（ARM，严格对齐）后崩溃。

**场景**：将一个结构体直接通过串口发送，或直接存入Flash。

```
struct Config {
    uint8_t version;
    uint32_t baudrate;
};

struct Config cfg = {1, 115200};
UART_Send((uint8_t *)&cfg, sizeof(cfg)); // 发送的数据包含填充字节！
```
**后果**：
1.  **上位机解析失败**：上位机不知道你的MCU在 `version`后面插了3个垃圾字节。
2.  **数据不一致**：从Flash读出的数据，由于对齐方式不同，解析出来的 `baudrate`可能是乱码。

###### 陷阱 5：联合体 + 位段（Bit-field）的不可移植性
C标准**没有规定**位段在内存中的具体排列方式（是从左到右还是从右到左）。

```
union Status {
    uint8_t byte;
    struct {
        uint8_t flag1 : 1;
        uint8_t flag2 : 1;
        uint8_t val   : 6;
    } bits;
};
```
**陷阱**：在 Keil MDK 和 IAR 编译器中，`bits.flag1` 可能对应 `byte` 的最低位（LSB），也可能对应最高位（MSB）。如果你用这个联合体来做通信协议解析，换一个编译器代码就跑不通了。

#### 三、如何解决与避免？（实战思路）

##### 思路1：使用编译器指令强制取消对齐（针对通信/存储）
使用 `#pragma pack` 或 `__attribute__((packed))`（最常用）
强制编译器取消填充，按1字节对齐。
**适用场景**：定义**通信协议帧**、**Flash存储数据结构**、**硬件寄存器映射**。

```
// GCC/Clang 方式
typedef struct __attribute__((packed)) {
    uint8_t  head;
    uint32_t length;
    uint8_t  data[1];
} Protocol_Packed_t;

// Keil/IAR 方式
#pragma pack(push, 1) // 保存当前对齐状态，设置为1字节对齐
typedef struct {
    uint8_t  head;
    uint32_t length;
    uint8_t  data[1];
} Protocol_Packed_t;
#pragma pack(pop) // 恢复之前的对齐状态

// 此时 sizeof(Protocol_Packed_t) == 6 字节
```

```
// 方法1: __attribute__
struct __attribute__((packed)) CommProtocol {
    uint8_t header;
    uint32_t length;
    uint8_t payload[10];
}; // 现在大小是 1 + 4 + 10 = 15 字节，无填充

// 方法2: #pragma pack (Windows/Keil/IAR通用)
#pragma pack(push, 1) // 设置为1字节对齐
typedef struct {
    uint8_t cmd;
    uint16_t param;
} CMD_t;
#pragma pack(pop) // 恢复默认对齐
```

⚠️ **警告**：
-   **不要在频繁访问的结构体上使用 `packed`**，这会导致CPU每次读取 `length`都要拆分成两个内存周期，严重影响性能。
-   **不要**将 `packed`结构体用于DMA传输（除非硬件明确支持非对齐传输），DMA通常要求自然对齐。


##### 思路2：手动重排结构体成员（最佳实践）
通过调整成员顺序，让大尺寸、要求严格的成员排在前面，减少填充。

```
// 坏的顺序 (浪费空间)
typedef struct {
    uint8_t  a; // 1 byte + 3 padding
    uint32_t b; // 4 bytes
    uint8_t  c; // 1 byte + 3 padding
} BadOrder_t;   // Size = 12

// 好的顺序 (紧凑)
typedef struct {
    uint32_t b; // 4 bytes (自然对齐)
    uint8_t  a; // 1 byte
    uint8_t  c; // 1 byte (共2字节，无需填充)
} GoodOrder_t;  // Size = 8 (节省了 33% 的 RAM)


struct Good {
    uint32_t b; // 4字节 (放在最前面，自然对齐)
    uint8_t  a; // 1字节
    uint8_t  c; // 1字节
    // 编译器只需补2字节，而不是6字节
}; // sizeof = 8 字节 (节省了33%的内存)
```
**口诀**：**大在下，小在上；长在后，短在前。**

##### 思路3. 使用字节流转换法（最安全、最推荐）
使用 `uintptr_t` 和地址运算代替强制转换
当需要操作原始字节流时，不要用指针强制转换

这是**工业级**的解决方案。永远不要直接发送结构体，而是定义一个**序列化/反序列化函数**。

```
// 定义数据结构（保持自然对齐，利于CPU访问）
typedef struct {
    uint8_t  cmd;
    uint16_t param;
} Cmd_t;

// 发送时：手动拼装成字节流
void SendCmd(Cmd_t *cmd) {
    uint8_t buffer[3];
    buffer[0] = cmd->cmd;
    buffer[1] = cmd->param & 0xFF;        // 低字节
    buffer[2] = (cmd->param >> 8) & 0xFF; // 高字节
    UART_Send(buffer, 3);
}

// 接收时：手动解析
Cmd_t ParseCmd(uint8_t *buf) {
    Cmd_t cmd;
    cmd.cmd = buf[0];
    cmd.param = (buf[2] << 8) | buf[1]; // 组合高低字节
    return cmd;
}
**优点**：完全规避对齐问题，且解决了大小端（Endianness）问题。

#### 4. 使用 `memcpy` 代替强制类型转换
这是解决“陷阱2（HardFault）”的最佳实践。

**错误做法**：
uint8_t buffer[4] = {0x01, 0x02, 0x03, 0x04};

uint32_t data = *(uint32_t *)buffer; // 如果buffer地址不对齐，直接炸


**正确做法**：

uint8_t buffer[4] = {0x01, 0x02, 0x03, 0x04};
uint32_t data;
memcpy(&data, buffer, sizeof(data)); // 无论地址是否对齐，memcpy都能安全处理


**原理**：`memcpy` 是按字节复制的，它不关心对齐。现代编译器还会将小尺寸的 `memcpy` 优化为单条指令。

#### 5. 使用静态断言（Static Assert）进行检查
在编译期就发现对齐错误，而不是等到运行时崩溃。
```


```
uint8_t buffer[8];
uint32_t value;

// 错误做法
value = *(uint32_t *)&buffer[1]; 

// 正确做法1：使用 memcpy (最安全)
memcpy(&value, &buffer[1], sizeof(uint32_t));

// 正确做法2：手动移位 (最通用，跨平台，无对齐要求)
value = (buffer[1] << 24) | (buffer[2] << 16) | (buffer[3] << 8) | buffer[4];
```

###### 思路4：使用联合体（Union）进行类型双关（Type Punning）
在不违反严格别名规则的情况下，安全地解释同一块内存。
```
typedef union {
    uint32_t u32;
    uint8_t  bytes[4];
} Converter_t;

Converter_t conv;
conv.u32 = 0x12345678;
// 现在 conv.bytes[0] ~ [3] 分别对应各个字节
```

![[../../annex/C复习_image_27.png]]

-   **看见结构体，先想大小**：不要相信直觉，用 `sizeof` 验证。
-   **跨设备传输，必用 Pack**：通信协议必须用 `packed`消除歧义。
-   **字节流转数值，拒绝强转**：用 `memcpy`或移位操作，保命。


### 9 .内存管理
##### 9 .内存管理
###### 五大存储区（栈、堆、全局/静态存储区、常量区、程序代码区）
![[../../annex/C复习_image_28.png]]

###### 野指针
![[../../annex/C复习_image_29.png]]

### 嵌入式特有/编译器扩展关键字
这些不是标准C，但对单片机开发必不可少。

#### `__interrupt`/ ISR()/ irq
-   **概念**：编译器特定的关键字，<font color="#ff0000">用于声明中断服务函数</font>。
-   **作用**：告知编译器该函数由硬件异常/中断触发，需自动保存/恢复所有可能被修改的寄存器，并使用特殊的返回指令（如`RETI`）。
-   **优点**：正确编写中断程序的基础。
-   **缺点/注意**：
    -   **语法因编译器而异**（IAR、Keil、GCC各不相同）。
    -   中断函数应**短小精悍**，避免浮点运算和复杂的`printf`。

####  `__no_init`
-   **概念**：某些编译器（如IAR）的关键字。
-   **作用**：指示变量在启动时**不进行初始化**（不清零）。
-   **用途**：<font color="#ff0000">用于定义在复位后需要保持数据的变量（如掉电标志、运行累计时间）</font>，需配合特定链接脚本和硬件支持（如后备RAM）。

####  `__attribute__((...))`(GCC)
-   **概念**：GCC的编译属性机制。
-   **常用属性**：
    -   `aligned(n)`：指定对齐方式。
    -   `packed`：**取消结构体对齐**，按1字节对齐。用于精确匹配硬件寄存器布局或通信协议格式。
    -   `section(".text_isr")`：将函数或变量强制放到指定的链接段中（如自定义的代码段、数据段）。
    -   `weak`：定义弱符号，<font color="#ff0000">允许被用户重定义</font>。常用于库函数的默认实现。
-   **优点**：提供对代码和数据布局的精细控制。
-   **缺点**：严重依赖编译器，可移植性差。

![[../../annex/C复习_image_30.png]]

1. Volatile 和 const 是嵌入式开发的基石，前者关乎正确，后者关乎效率。
2. Static 是模块化编程的利器，能有效减少全局变量的副作用。
3. Struct+ union+ typedef​ 是操作硬件和协议的黄金组合。









































































































































