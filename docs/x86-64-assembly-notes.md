# x86-64 汇编指令学习笔记：从常规指令到原子操作与内存序


> **适用对象**：具备 C/C++ 基础，需要读懂编译器反汇编或进行底层调试的工程师。
> **阅读约定**：全文使用 x86-64 架构与 Intel 语法（目的操作数在前、源操作数在后）；所有指令、寄存器、标志位简写首次出现时，都给出英文全称与中文解释。
> **学习路径**：常规指令与标志位 → 寻址方式与内存操作 → 栈帧与调用约定 → 浮点与向量指令（SSE / AVX）→ 原子操作与内存序。


## 寄存器、标志位与指令格式

### 通用寄存器

| 简写 | 英文全称 | 中文解释与用途 |
|-|-|-|
| RAX | Accumulator | 累加器：函数返回值、乘除法的隐式操作数 |
| RBX | Base | 基址寄存器：常作通用寄存器，被调用者保存 |
| RCX | Counter | 计数器：循环计数、移位计数、第 4 个参数 |
| RDX | Data | 数据寄存器：乘除法高位、第 3 个参数 |
| RSI | Source Index | 源变址寄存器：字符串源地址、第 2 个参数 |
| RDI | Destination Index | 目的变址寄存器：字符串目的地址、第 1 个参数 |
| RBP | Base Pointer | 栈基址指针：指向当前栈帧底部 |
| RSP | Stack Pointer | 栈指针：指向栈顶 |
| RIP | Instruction Pointer | 指令指针：指向下一条要执行的指令 |
| R8–R15 | Register 8–15 | 编号 8 到 15 的扩展通用寄存器，无特殊含义 |

- RAX / EAX / AX / AL 是同一个寄存器的 64 / 32 / 16 / 8 位视图；E = Extended（扩展为 32 位），L = Low（低 8 位），H = High（高 8 位，如 AH）。写 32 位寄存器（如 EAX）会自动把 64 位寄存器（如 RAX）的高 32 位清零。
- RFLAGS（Register Flags，64 位标志寄存器），下面称“标志位”。

### 标志寄存器 RFLAGS

| 简写 | 英文全称 | 中文解释 |
|-|-|-|
| ZF | Zero Flag | 零标志：结果为 0 时置 1 |
| SF | Sign Flag | 符号标志：结果最高位为 1（负数）时置 1 |
| CF | Carry Flag | 进位/借位标志：无符号运算产生进位或借位时置 1 |
| OF | Overflow Flag | 溢出标志：有符号运算溢出时置 1 |
| PF | Parity Flag | 奇偶标志：结果低 8 位中 1 的个数为偶数时置 1 |
| AF | Auxiliary Carry Flag | 辅助进位标志：低 4 位向高 4 位进位时置 1 |
| DF | Direction Flag | 方向标志：控制字符串指令地址递增或递减 |

- 算术与逻辑指令会自动更新标志；CMP（Compare，比较）与 TEST（Test / Logical Compare，测试/逻辑比较）只更新标志、不保存结果。
- MOV（Move，传送）、LEA（Load Effective Address，加载有效地址）、PUSH（Push，压栈）、POP（Pop，出栈）、JMP（Jump，无条件跳转）、NOT（Bitwise NOT，按位取反）不修改标志。
- INC（Increment，自增 1）与 DEC（Decrement，自减 1）会修改 ZF、SF、OF、PF，但刻意不修改 CF；这条细节在循环计数和多精度运算里很重要。

### 指令格式与操作数

一条指令的基本格式是“助记符 目的, 源”，例如 ADD EAX, EBX 表示 EAX = EAX + EBX。操作数只有三类：

- **寄存器操作数（Register Operand，寄存器操作数）**：RAX、EDI 等。
- **立即数操作数（Immediate Operand，立即数）**：10、0x20、-1 等直接写在指令里的常量。
- **内存操作数（Memory Operand，内存操作数）**：方括号包裹的地址表达式，访问内存里的数据。
- 数据宽度由寄存器名决定：RAX 64 位、EAX 32 位、AX 16 位、AL 8 位；内存操作数必须用 BYTE / WORD / DWORD / QWORD PTR 指明访问宽度。
- 不支持内存到内存直接操作，例如 MOV DWORD PTR [RDI], DWORD PTR [RSI] 非法，必须借寄存器中转。
- GCC（GNU Compiler Collection，GNU 编译器集合）与 GDB（GNU Debugger，GNU 调试器）默认的 AT&T 语法顺序相反：MOVL %EBX, %EAX 表示把 EBX 送到 EAX，寄存器带 %、立即数带 \$、助记符带 b / w / l / q 宽度后缀，读反了就全反了。

### 指令分类总览与常用指令速查

常规指令按职责分为六类：数据传送、算术运算、逻辑与位运算、控制流、条件置位与选择、系统与特殊。日常代码约 90% 只会用到前四类。

- **数据传送**：搬运数据、地址和栈内容，不修改标志。
- **算术运算**：加减乘除、比较与取负。
- **逻辑与位运算**：按位运算、移位与判零。
- **控制流（核心）**：改写 RIP（Instruction Pointer，指令指针），决定下一条执行哪条指令。
- **条件置位与选择**：把标志位直接变成数据，或按标志位选值。
- **系统与特殊**：系统调用、断点、空操作与批量操作。

#### 数据传送

| 简写（英文全称，中文） | 功能与说明 |
|-|-|
| MOV（Move，传送） | 复制源到目的，不修改标志。例：MOV EAX, [RBP-4] |
| LEA（Load Effective Address，加载有效地址） | 只计算地址表达式的值并存入寄存器，不访问内存。例：LEA EAX, [RDI+RSI\*4] |
| MOVZX（Move with Zero-Extend，零扩展传送） | 把小数据高位补 0 后复制到大寄存器 |
| MOVSX（Move with Sign-Extend，符号扩展传送） | 把小数据按符号位扩展后复制到大寄存器 |
| MOVSXD（Move with Sign-Extend Doubleword，双字符号扩展传送） | 把 32 位有符号数符号扩展为 64 位，例：MOVSXD RAX, EDI |
| XCHG（Exchange，交换） | 交换两个操作数的值 |
| PUSH（Push，压栈） / POP（Pop，出栈） | 把值压入栈顶或从栈顶弹出；RSP（Stack Pointer，栈指针）相应减 8 或加 8 |
| CMOVcc（Conditional Move，条件传送；cc = Condition Code，条件码） | 条件成立时才传送，常用来避免分支；如 CMOVG（Conditional Move if Greater，有符号大于时传送） |

#### 算术运算

| 简写（英文全称，中文） | 功能与说明 |
|-|-|
| ADD（Add，加） / SUB（Subtract，减） | 结果写回左操作数，更新 CF、OF、ZF、SF、PF |
| ADC（Add with Carry，带进位加） / SBB（Subtract with Borrow，带借位减） | 把 CF（Carry Flag，进位标志）一起参与运算，用于多字长加减 |
| INC（Increment，自增 1） / DEC（Decrement，自减 1） | 加 1 或减 1，不修改 CF |
| NEG（Negate，取负） | 求二进制补码相反数 |
| CMP（Compare，比较） | 做“左减右”，只更新标志、不保存结果 |
| MUL（Unsigned Multiply，无符号乘法） | RAX × 源 → RDX:RAX |
| IMUL（Signed Multiply，有符号乘法） | 有符号乘法，如 IMUL EAX, EDX, 10 表示 EDX × 10 存入 EAX |
| DIV（Unsigned Divide，无符号除法） / IDIV（Signed Divide，有符号除法） | RDX:RAX ÷ 源，商存入 RAX，余数存入 RDX |
| CDQ（Convert Doubleword to Quadword，双字转四字） | 把 EAX 符号扩展到 EDX:EAX，为 32 位除法准备高位 |
| CQO（Convert Quadword to Octword，四字转八字） | 把 RAX 符号扩展到 RDX:RAX，为 64 位除法准备高位 |

#### 逻辑与位运算

| 简写（英文全称，中文） | 功能与说明 |
|-|-|
| AND（Logical AND，按位与） / OR（Logical Inclusive OR，按位或） / XOR（Logical Exclusive OR，按位异或） | 按位运算，同时把 CF、OF 清零；XOR EAX, EAX 是清零惯用法 |
| NOT（Bitwise NOT / Invert，按位取反） | 按位取反，不影响任何标志 |
| TEST（Test / Logical Compare，测试/逻辑比较） | 做按位与但只更新标志，常用来判断是否为零 |
| SHL（Shift Logical Left，逻辑左移） / SHR（Shift Logical Right，逻辑右移） | 空出的位补 0 |
| SAR（Shift Arithmetic Right，算术右移） | 空出的高位补符号位，保留正负号 |
| ROL（Rotate Left，循环左移） / ROR（Rotate Right，循环右移） | 移出的位补到另一端 |
| SETcc（Set Byte on Condition，按条件置字节） | 条件成立置 1，否则置 0；如 SETE（Set Byte if Equal，相等时置 1） |

#### 控制流

| 简写（英文全称，中文） | 功能与说明 |
|-|-|
| JMP（Jump，无条件跳转） | 直接修改 RIP 跳到目标 |
| Jcc（Jump if Condition is met，条件跳转） | 读取标志位，条件成立才跳转 |
| CALL（Call Procedure，调用过程） | 返回地址压栈后跳到被调用函数 |
| RET（Return from Procedure，从过程返回） | 弹出返回地址到 RIP |
| LEAVE（Leave Procedure，退出过程） | 等价于 MOV RSP, RBP; POP RBP，恢复调用者栈帧 |
| LOOP（Loop，循环） | RCX（Counter，计数器）减 1，非零则跳转 |
| SYSCALL（System Call，系统调用） | 进入内核执行系统调用（Linux） |
| INT 3（Interrupt 3，中断 3：断点陷阱） | 触发调试器断点 |
| UD2（Undefined Instruction 2，未定义指令 2） | 故意触发非法指令异常 |
| NOP（No Operation，空操作） | 什么都不做，用于对齐或补丁占位 |

字符串类指令：REP（Repeat，重复前缀）与 MOVSB（Move String Byte，移动字符串字节）配合 RCX 重复复制字节；同族还有 STOSB（Store String Byte，存储字符串字节）等。

#### 条件置位与选择

| 简写（英文全称，中文） | 功能与说明 |
|-|-|
| SETcc（Set Byte on Condition，按条件置字节） | 按条件把 8 位寄存器写成 1 或 0，如 SETE AL（Set Byte if Equal，相等时置 1） |
| CMOVcc（Conditional Move，条件传送） | 按条件选择两个值之一写入目的寄存器，如 CMOVG EAX, EDX（Conditional Move if Greater，有符号大于时传送） |

### 条件跳转与条件码

| 比较含义 | 有符号跳转 | 无符号跳转 | 成立条件 |
|-|-|-|-|
| 等于 == | JE（Jump if Equal，相等） / JZ（Jump if Zero，为零） | 同左 | ZF = 1 |
| 不等于 != | JNE（Jump if Not Equal，不等） / JNZ（Jump if Not Zero，非零） | 同左 | ZF = 0 |
| 大于 > | JG（Jump if Greater，大于） | JA（Jump if Above，高于） | 有符号：ZF=0 且 SF=OF；无符号：CF=0 且 ZF=0 |
| 大于等于 >= | JGE（Jump if Greater or Equal，大于等于） | JAE（Jump if Above or Equal，高于等于） | 有符号：SF=OF；无符号：CF=0 |
| 小于 < | JL（Jump if Less，小于） | JB（Jump if Below，低于） | 有符号：SF≠OF；无符号：CF=1 |
| 小于等于 <= | JLE（Jump if Less or Equal，小于等于） | JBE（Jump if Below or Equal，低于等于） | 有符号：ZF=1 或 SF≠OF；无符号：CF=1 或 ZF=1 |

表中 ZF（Zero Flag，零标志）、SF（Sign Flag，符号标志）、OF（Overflow Flag，溢出标志）、CF（Carry Flag，进位标志）。SETcc 与 CMOVcc 使用同一套后缀和条件。

### 控制流机制：CMP 如何驱动 JL 跳转

一个加法循环的四个核心指令如下，目标是把 1 + 2 + 3 + 4 + 5 累加到 EAX：

```asm
     XOR  EAX, EAX        ; Exclusive OR（按位异或）：eax = 0，同时 ZF = 1
L:   ADD  EAX, 1          ; Add（加）：eax += 1
     CMP  EAX, 5          ; Compare（比较）：计算 eax - 5，只更新标志
     JL   L               ; Jump if Less（有符号小于）：SF ≠ OF 则跳回 L
```

| 本轮 EAX | CMP 计算 | ZF | SF | OF | CF | JL 结果 |
|-|-|-|-|-|-|-|
| 1 | 1 - 5 = -4 | 0 | 1 | 0 | 1 | SF(1) ≠ OF(0)，跳回 L |
| 2 | 2 - 5 = -3 | 0 | 1 | 0 | 1 | 跳回 L |
| 3 | 3 - 5 = -2 | 0 | 1 | 0 | 1 | 跳回 L |
| 4 | 4 - 5 = -1 | 0 | 1 | 0 | 1 | 跳回 L |
| 5 | 5 - 5 = 0 | 1 | 0 | 0 | 0 | SF(0) ≠ OF(0) 不成立，顺序向下，循环结束，EAX = 5 |

可以把这套机制概括为：算术指令把结果写进标志位，条件跳转读取标志位决定下一条执行哪条指令。

### 带注释的完整示例

函数 int sum(int n) 在 System V AMD64 约定下通过 EDI 接收参数，通过 EAX 返回结果：

```asm
; int sum(int n)
sum:
    XOR     EAX, EAX        ; Exclusive OR（按位异或）：result = 0
.L2:
    TEST    EDI, EDI        ; Test（逻辑比较）：n == 0 ?
    JLE     .L1             ; Jump if Less or Equal（有符号小于等于）：n <= 0 → 退出
    ADD     EAX, EDI        ; Add（加）：result += n
    DEC     EDI             ; Decrement（自减 1）：--n
    JMP     .L2             ; Jump（无条件跳转）：回到 .L2
.L1:
    RET                     ; Return from Procedure（从过程返回）
```

在 -O0（优化等级 0，不优化）下最常见的函数序言（Function Prologue，函数序言）与尾声（Function Epilogue，函数尾声）：

```asm
PUSH RBP                    ; Push（压栈）：保存调用者的 RBP（Base Pointer，栈基址指针）
MOV  RBP, RSP               ; Move（传送）：RBP 指向当前 RSP（Stack Pointer，栈指针）
SUB  RSP, 0x20              ; Subtract（减）：RSP 下移 32 字节，给局部变量留空间
...
MOV  DWORD PTR [RBP-4], EDI ; Move（传送）：写入局部变量；DWORD = Double Word（双字，4 字节），
                            ;   PTR = Pointer（指针，指明这次内存访问的宽度）
...
LEAVE                       ; Leave Procedure（退出过程）：MOV RSP, RBP + POP RBP
RET                         ; Return from Procedure（从过程返回）：弹出返回地址到 RIP
```

### 常见编译器输出模式

- XOR EAX, EAX（Exclusive OR，按位异或）：清零，比 MOV EAX, 0 短，同时把 ZF（Zero Flag，零标志）置 1；XORPS XMM0, XMM0（Exclusive OR Packed Single-precision，按位异或）清零浮点寄存器。
- LEA RAX, [RDI + RSI\*4 + 8]（Load Effective Address，加载有效地址）：不访存，只算加法和乘法常数组合；LEA RAX, [RIP + 0x1234]：RIP（Instruction Pointer，指令指针）相对寻址，取全局变量或字符串地址。
- TEST EAX, EAX + JE / JNE（Jump if Equal / Not Equal，相等/不等）：判空；CMP EAX, 10 + JL（Jump if Less，小于）：与常量比较后跳转。
- IMUL EAX, EDX, 10（Signed Multiply，有符号乘法）：乘常数；IDIV（Signed Divide，有符号除法）前常见 CDQ（Convert Doubleword to Quadword，双字转四字）或 CQO（Convert Quadword to Octword，四字转八字）。
- CALL（Call Procedure，调用过程）前 RSP 必须 16 字节对齐，所以序言里常见 SUB RSP, 8 或压入奇数个寄存器。
- SYSCALL（System Call，系统调用）：RAX 放调用号，参数依次在 RDI、RSI、RDX、R10、R8、R9。
- 工具：GCC（GNU Compiler Collection，GNU 编译器集合）的 gcc -O0 -S -masm=intel、Compiler Explorer、GDB（GNU Debugger，GNU 调试器）、WinDbg（Windows Debugger，Windows 调试器）。

### 练习建议

1. 写 sum(n)、max(a, b)、swap(int\*, int\*) 三个小函数，用 gcc -O0 -S -masm=intel 或 Compiler Explorer 输出汇编，对照本文表格逐行注释。
2. 再读 -O2（优化等级 2）输出，观察编译器如何把 if 变成 CMOVcc（Conditional Move，条件传送）、把循环收敛成 TEST / JNE。
3. 在 WinDbg 的 uf 函数名或 GDB 的 disassemble 中对照自己写的函数，确认 CALL 压入的返回地址以及 RET 后 RIP 与 RSP 的变化。
4. 只读不背：反复见到 TEST / JNE、CMP / JL、CALL / RET、LEA 这几对组合后自然就熟了。

## 寻址方式与内存操作

### 内存操作数的四个组成部分

内存操作数的写法固定为 [Base + Index × Scale + Displacement]，每一项都可以省略：

| 组成部分 | 英文全称 | 中文解释 |
|-|-|-|
| Base | Base Register | 基址寄存器：通常是数组首地址、结构体首地址 |
| Index | Index Register | 变址寄存器：通常是下标，一条指令只能出现一个 |
| Scale | Scale Factor | 比例因子：只能是 1、2、4、8，对应元素宽度 1 / 2 / 4 / 8 字节 |
| Displacement | Displacement | 位移量：常量偏移，8 位或 32 位有符号数 |

- [RBP-4]：RBP（Base Pointer，栈基址指针）减 4，用来访问局部变量。
- [RDI+RSI\*4+8]：RDI（Destination Index，目的变址寄存器）作为首地址，RSI（Source Index，源变址寄存器）作为下标，比例因子 4，再偏移 8 字节。
- [RIP+0x1234]：RIP（Instruction Pointer，指令指针）相对寻址，常用于访问全局变量、字符串常量，位置无关代码也依赖它。
- [RAX]：把 RAX（Accumulator，累加器）里的值当成地址去访问内存，也就是指针解引用。

比例因子只有 1 / 2 / 4 / 8，是因为常见类型大小正好是 1 字节（char）、2 字节（short）、4 字节（int、float、32 位指针）、8 字节（double、long long、64 位指针）。数组 int a[10] 中 a[i] = 42 的写法就是：

```asm
; int a[10] 首地址在 RDI，下标在 ESI
MOV DWORD PTR [RDI + RSI*4], 42   ; Move（传送）：DWORD = Double Word（双字，4 字节），
                                  ;   PTR = Pointer（指针，指明访问宽度）；比例因子 4 = sizeof(int)
```

### 访存宽度、端序与限制

| 简写 | 英文全称 | 宽度 |
|-|-|-|
| BYTE | Byte | 1 字节 |
| WORD | Word | 2 字节 |
| DWORD | Double Word | 4 字节 |
| QWORD | Quadword | 8 字节 |
| PTR | Pointer | 指针标记，用来指明本次访存的宽度 |

- MOV DWORD PTR [RBP-4], 1 表示向 [RBP-4] 开始的 4 字节写入 1。
- x86-64 采用小端序（Little-Endian，小端序：低字节放低地址）。MOV DWORD PTR [RBP-4], 0x11223344 之后，从低地址到高地址依次是 44 33 22 11。
- 不能内存到内存直接拷贝：MOV DWORD PTR [RDI], DWORD PTR [RSI] 非法，必须借寄存器中转。

### LEA 与 MOV 的区别

```asm
LEA RAX, [RDI + RSI*4 + 8]   ; Load Effective Address（加载有效地址）：只算地址，不访问内存
MOV RAX, [RDI + RSI*4 + 8]   ; Move（传送）：去这个地址取 8 字节数据放进 RAX
LEA EAX, [RDI + RDI*4]       ; 不访存，直接算 edi * 5 存入 eax
```

LEA（Load Effective Address，加载有效地址）只做地址计算，是编译器做加法与乘法常数组合的高频指令；MOV（Move，传送）才真正读写内存。

## 栈与函数调用

### 栈与栈帧布局

栈（Stack，栈）是一块连续内存，向低地址增长，RSP（Stack Pointer，栈指针）指向栈顶。相关指令如下：

| 指令 | 英文全称与中文 | 动作 |
|-|-|-|
| PUSH | Push，压栈 | 先 RSP = RSP - 8，再把值写入 [RSP] |
| POP | Pop，出栈 | 先从 [RSP] 读出值，再 RSP = RSP + 8 |
| CALL | Call Procedure，调用过程 | 把下一条指令的 RIP（返回地址）压栈，然后跳到目标函数 |
| RET | Return from Procedure，从过程返回 | 从栈顶弹出返回地址到 RIP |

以 PUSH RBP; MOV RBP, RSP; SUB RSP, 0x20 建立栈帧后为例，典型布局如下：

```text
高地址
+---------------------------+
| 调用者的栈帧               |
+---------------------------+
| 返回地址                   | ← [RBP+8]   CALL 压入，RET 弹出
+---------------------------+
| 保存的调用者 RBP           | ← [RBP]     PUSH RBP 压入，LEAVE 恢复
+---------------------------+
| 局部变量                   | ← [RBP-4]、[RBP-8] ...
+---------------------------+
| 临时空间 / 备用区域         |
+---------------------------+
低地址                        ← RSP（栈顶）
```

栈上参数位置：CALL 之后的栈参数中，[RBP+16] 是调用者通过栈传进来的第 1 个栈参数。

### 函数序言、尾声与栈对齐

```asm
PUSH RBP          ; Push（压栈）：保存调用者的 RBP（Base Pointer，栈基址指针）
MOV  RBP, RSP     ; Move（传送）：建立当前栈帧基址
SUB  RSP, 0x20    ; Subtract（减）：为局部变量留出 32 字节
...
LEAVE             ; Leave Procedure（退出过程）：等价于 MOV RSP, RBP + POP RBP
RET               ; Return from Procedure（返回）：弹出返回地址到 RIP
```

- **栈对齐**：CALL 执行前 RSP % 16 == 0，函数入口时 RSP % 16 == 8。PUSH RBP 之后恰好对齐到 16；如果再压入奇数个寄存器，就需要 SUB RSP, 8 把栈重新凑成 16 字节对齐。
- **红区（Red Zone，红区）**：System V AMD64 规定 RSP 下方 128 字节可被叶子函数（Leaf Function，叶子函数：不再调用其他函数的函数）直接使用，因此这类函数的序言里可能没有 SUB RSP；Windows x64 没有红区。
- **调用过程**：调用者执行 CALL 时返回地址压栈、RSP 减 8 并跳到目标函数；被调用函数的 RET 弹出返回地址到 RIP、RSP 加 8，回到调用点继续执行。

### 调用约定：System V AMD64 与 Microsoft x64

| 项目 | System V AMD64 ABI（Application Binary Interface，应用二进制接口） | Microsoft x64 Calling Convention（微软 x64 调用约定） |
|-|-|-|
| 整数 / 指针参数 | 前 6 个：RDI、RSI、RDX、RCX、R8、R9 | 前 4 个：RCX、RDX、R8、R9 |
| 浮点参数 | XMM0–XMM7（128 位浮点/向量寄存器） | XMM0–XMM3 |
| 返回值 | RAX（整数/指针）、XMM0（浮点） | 同左 |
| 调用者保存（Caller-Saved，调用者负责保存） | RAX、RCX、RDX、RSI、RDI、R8–R11、XMM0–XMM15 | RAX、RCX、RDX、R8–R11、XMM0–XMM5 |
| 被调用者保存（Callee-Saved，被调用者返回前必须恢复） | RBX、RBP、R12–R15、RSP | RBX、RBP、RDI、RSI、R12–R15、XMM6–XMM15、RSP |
| 栈上参数 | 第 7 个起，入口时 [RSP+8] 是第 7 个 | 第 5 个起，入口时 [RSP+0x28] 是第 5 个 |
| 影子空间与红区 | 无影子空间；有 128 字节红区 | 调用者必须预留 32 字节影子空间（Shadow Space，影子空间，给前 4 个参数留位置）；无红区 |
| 栈对齐 | CALL 执行前 RSP % 16 == 0，函数入口 RSP % 16 == 8 | 同左 |

“调用者保存”表示调用别的函数后这些寄存器可能被改写，想保留就得自己先压栈；“被调用者保存”表示被调用的函数如果用了这些寄存器，返回前必须恢复原值。

### 示例：max(a, b) 与调试观察

```asm
; int max(int a, int b)
; 参数：EDI（Extended Destination Index，32 位目的变址寄存器）= a，
;       ESI（Extended Source Index，32 位源变址寄存器）= b
; 返回值：EAX（Extended Accumulator，32 位累加器）
max:
    MOV   EAX, EDI     ; Move（传送）：先把 a 放进返回值
    CMP   EDI, ESI     ; Compare（比较）：计算 a - b，只更新标志
    CMOVL EAX, ESI     ; Conditional Move if Less（有符号小于时条件传送）：a < b 时改返回 b
    RET                ; Return from Procedure（从过程返回）
```

这里没有跳转指令，编译器用条件传送（Conditional Move，条件传送）替代了 if / else 分支。

- GDB（GNU Debugger，GNU 调试器）：info registers 查看寄存器；x/4gx \$rsp 以 8 字节、十六进制查看栈顶 4 项；disassemble 反汇编当前函数。
- WinDbg（Windows Debugger，Windows 调试器）：r 查看寄存器；dq rsp L4 查看栈顶 4 个四字（Quadword，8 字节）；uf 函数名 反汇编整个函数。

## 浮点与向量指令（SSE / AVX）

### 背景：从 x87 到 AVX

- **x87**（x87 Floating-Point Unit，x87 浮点运算单元）：早期 x86 的浮点部件，使用 8 个 80 位栈式寄存器 ST(0)–ST(7)（Stack Register，栈寄存器），通常隐式读写栈顶。现代 float、double 基本不走 x87；Linux x86-64 上只有 80 位扩展精度的 long double 还会用到它（Windows 上 long double 与 double 相同）。
- **SIMD**（Single Instruction Multiple Data，单指令多数据）：一条指令同时处理多个并行数据项，每个数据项称为一个通道（Lane，通道）。
- **SSE**（Streaming SIMD Extensions，流式单指令多数据扩展）：引入 128 位 XMM 寄存器与标量、打包浮点指令；后续的 SSE2、SSE3、SSSE3、SSE4.1、SSE4.2（均为 Streaming SIMD Extensions 各代，中文统称流式单指令多数据扩展后续版本）陆续补充双精度、整数打包和字节重排等能力。
- **AVX**（Advanced Vector Extensions，高级向量扩展）：寄存器扩到 256 位 YMM，并把指令改成三个操作数；AVX2（Advanced Vector Extensions 2，高级向量扩展第 2 代）补齐 256 位整数指令；AVX-512（Advanced Vector Extensions 512，高级向量扩展 512 位版）扩到 512 位 ZMM，并新增 K0–K7（Mask Register，掩码寄存器）。
- **FMA**（Fused Multiply-Add，融合乘加）：a × b + c 由一条指令完成，中间只舍入一次，精度更高。

### 寄存器宽度与数据布局

| 寄存器组 | 宽度 | 可容纳的数据 |
|-|-|-|
| XMM0–XMM15 | 128 位 | 4 × float、2 × double、4 × int32、8 × int16、16 × int8 或 1 组 128 位按位数据 |
| YMM0–YMM15 | 256 位 | 8 × float、4 × double、8 × int32 等 |
| ZMM0–ZMM31 | 512 位 | 16 × float、8 × double、16 × int32 等 |

- XMM、YMM、ZMM 是寄存器名，并非缩写；低位重叠：某个 YMM 的低 128 位就是其对应的 XMM，某个 ZMM 的低 256 位就是其对应的 YMM。
- 用遗留 SSE 指令写 XMM 时 YMM 高位保持不变；用 VEX 编码写 128 位时高 128 位会被清零。
- 类型由指令决定，不由寄存器决定：ADDPS（Add Packed Single-precision，打包单精度加）把 XMM 当作 4 个 float，PADDD（Packed Add Doubleword，打包双字加）把它当作 4 个 32 位整数，PAND（Packed AND，按位与）把它当作 128 位整体。
- 标量指令只处理最低通道：ADDSS（Add Scalar Single-precision，标量单精度加）只改最低 1 个 float；打包指令同时处理所有通道：ADDPS 同时处理 4 个 float。

### 指令命名规则

| 后缀 / 字母 | 英文全称 | 中文解释 | 示例 |
|-|-|-|-|
| ss | Scalar Single-precision | 标量单精度（只处理最低 1 个 32 位 float） | ADDSS（Add Scalar Single-precision，标量单精度加） |
| sd | Scalar Double-precision | 标量双精度（只处理最低 1 个 64 位 double） | ADDSD（Add Scalar Double-precision，标量双精度加） |
| ps | Packed Single-precision | 打包单精度（XMM 4 个 / YMM 8 个 / ZMM 16 个 float） | ADDPS（Add Packed Single-precision，打包单精度加） |
| pd | Packed Double-precision | 打包双精度（XMM 2 个 / YMM 4 个 / ZMM 8 个 double） | ADDPD（Add Packed Double-precision，打包双精度加） |
| b / w / d / q | Byte / Word / Doubleword / Quadword | 1 / 2 / 4 / 8 字节整数通道 | PADDB / PADDW / PADDD / PADDQ（Packed Add Byte/Word/Dword/Qword，打包字节/字/双字/四字加） |
| a / u | Aligned / Unaligned | 地址按 16 / 32 / 64 字节对齐，或允许非对齐 | MOVAPS / MOVUPS（Move Aligned / Unaligned Packed Single-precision，对齐/非对齐打包单精度传送） |
| t | Truncate | 截断（向零取整） | CVTTSS2SI（Convert with Truncation Scalar Single-precision to Signed Integer，截断标量单精度转有符号整数） |

- **遗留 SSE 是两操作数**：ADDPS XMM0, XMM1 表示 XMM0 = XMM0 + XMM1，目的被覆盖、源被破坏。
- **AVX 用 V 前缀（VEX = Vector Extension，向量扩展编码前缀）改成三操作数**：VADDPS YMM0, YMM1, YMM2 表示 YMM0 = YMM1 + YMM2，两个源都不被破坏。
- **AVX-512 用 EVEX（Enhanced VEX，增强版 VEX）前缀**并支持掩码：VPADDD ZMM0{K1}{Z}, ZMM1, ZMM2 中 K1（Mask Register，掩码寄存器）里为 0 的通道被清零（{Z} = Zeroing，清零），不写 {Z} 则保持目的原值（Merging，合并）。

### 常用指令分类

#### 数据传送

| 简写（英文全称，中文） | 功能与说明 |
|-|-|
| MOVSS（Move Scalar Single-precision，标量单精度传送） | 读写 1 个 float（最低 32 位）；从内存读入时会把寄存器高位清零 |
| MOVSD（Move Scalar Double-precision，标量双精度传送） | 读写 1 个 double（最低 64 位）；与字符串指令 MOVSD（Move String Doubleword，移动字符串双字）同名不同义，靠操作数区分 |
| MOVAPS（Move Aligned Packed Single-precision，对齐打包单精度传送） / MOVUPS（Move Unaligned Packed Single-precision，非对齐打包单精度传送） | 128 位读写；对齐版要求地址是 16 的倍数，否则直接触发异常 |
| MOVAPD / MOVUPD（Move Aligned / Unaligned Packed Double-precision，对齐/非对齐打包双精度传送） | 同上，按 2 个 double 看待 |
| MOVDQA（Move Aligned Double Quadword，对齐双四字传送） / MOVDQU（Move Unaligned Double Quadword，非对齐双四字传送） | 128 位整数或任意 16 字节数据；对齐版要求 16 字节对齐 |
| VMOVDQA / VMOVDQU（VEX 版 Move Aligned / Unaligned Double Quadword，对齐/非对齐双四字传送） | 可操作 XMM / YMM；YMM 对齐版要求 32 字节对齐 |
| MOVD（Move Doubleword，传送双字） / MOVQ（Move Quadword，传送四字） | 通用寄存器与 XMM 之间搬运：MOVD XMM0, EAX、MOVQ XMM0, RAX |
| VBROADCASTSS（Broadcast Scalar Single-precision，广播标量单精度） | 把 1 个 float 复制到所有通道 |

#### 浮点算术

| 简写（英文全称，中文） | 功能与说明 |
|-|-|
| ADDSS / SUBSS / MULSS / DIVSS / SQRTSS（Add / Subtract / Multiply / Divide / Square Root Scalar Single-precision，标量单精度加/减/乘/除/平方根） | 只对最低 32 位 float 运算 |
| ADDSD / SUBSD / MULSD / DIVSD / SQRTSD（Add / Subtract / Multiply / Divide / Square Root Scalar Double-precision，标量双精度加/减/乘/除/平方根） | 只对最低 64 位 double 运算 |
| ADDPS / SUBPS / MULPS / DIVPS / SQRTPS（Add / Subtract / Multiply / Divide / Square Root Packed Single-precision，打包单精度加/减/乘/除/平方根） | XMM 4 个、YMM 8 个、ZMM 16 个 float 同时运算 |
| ADDPD / SUBPD / MULPD / DIVPD / SQRTPD（Add / Subtract / Multiply / Divide / Square Root Packed Double-precision，打包双精度加/减/乘/除/平方根） | XMM 2 个、YMM 4 个、ZMM 8 个 double 同时运算 |
| MAXSS / MINSS、MAXPS / MINPS、MAXSD / MINSD、MAXPD / MINPD（Max / Min Scalar or Packed Single/Double-precision，标量/打包最大/最小） | 取最大或最小，常用于 clamp（钳制到区间） |
| RCPSS / RCPPS（Reciprocal Scalar / Packed Single-precision，标量/打包单精度倒数近似） | 快速近似倒数，精度约 12 位，需要高精度时用牛顿迭代修正 |
| RSQRTSS / RSQRTPS（Reciprocal Square Root Scalar / Packed Single-precision，标量/打包单精度倒数平方根近似） | 同上，结果是近似值 |
| ROUNDSS / ROUNDSD / ROUNDPS / ROUNDPD（Round Scalar / Packed Single/Double-precision，标量/打包取整） | 用立即数选择向最近、向下、向上、向零等舍入模式 |
| VFMADD213PS（Fused Multiply-Add Packed Single-precision，打包单精度融合乘加） | VFMADD213PS YMM0, YMM1, YMM2 表示 YMM0 = YMM1 × YMM0 + YMM2，中间只舍入一次 |
| PADDB / PADDW / PADDD / PADDQ（Packed Add Byte / Word / Dword / Qword，打包字节/字/双字/四字加） | 整数打包加，按后缀宽度切分通道；减法对应 PSUBB / PSUBW / PSUBD / PSUBQ |
| PMULLD（Packed Multiply Low Dword，打包双字取低乘法） | 多个 32 位有符号数相乘，取低 32 位结果 |
| PMADDWD（Packed Multiply and Add Words，打包字乘加） | 16 位有符号数两两相乘成 32 位再成对相加，点积和矩阵乘法的常用指令 |

#### 比较与转换

| 简写（英文全称，中文） | 功能与说明 |
|-|-|
| COMISS / COMISD（Compare Scalar Single / Double-precision，标量单/双精度比较） | 比较最低通道，更新 ZF / PF / CF；遇到任何 NaN（Not a Number，非数）都会触发无效异常 |
| UCOMISS / UCOMISD（Unordered Compare Scalar Single / Double-precision，标量单/双精度无序比较） | 与上面相同，但遇到 NaN 只置标志不抛异常，是编译器默认选择 |
| CMPPS / CMPPD / CMPSS / CMPSD（Compare Packed / Scalar Single / Double-precision，打包/标量单/双精度比较） | 额外跟一个 8 位立即数（8-bit Immediate，8 位立即数）作为谓词：0 = EQ（Equal，等于）、1 = LT（Less Than，小于）、2 = LE（Less or Equal，小于等于）、4 = NEQ（Not Equal，不等于）等；每个通道结果全 1 或全 0 |
| CVTSI2SS / CVTSI2SD（Convert Signed Integer to Scalar Single / Double-precision，有符号整数转标量单/双精度） | (float)i、(double)i 的典型指令 |
| CVTSS2SD / CVTSD2SS（Convert Scalar Single ↔ Double-precision，标量单/双精度互转） | float 与 double 互转 |
| CVTTSS2SI / CVTTSD2SI（Convert with Truncation Scalar Single / Double-precision to Signed Integer，截断标量浮点转有符号整数） | (int)f，向零截断 |
| CVTPS2PD / CVTPD2PS（Convert Packed Single ↔ Double-precision，打包单/双精度互转） | CVTPS2PD 取低 2 个 float 转成 2 个 double |
| CVTPS2DQ（Convert Packed Single-precision to Dword Integers，打包单精度转 32 位整数） | 按 MXCSR（SSE Control and Status Register，SSE 控制与状态寄存器）里的舍入模式取整；CVTTPS2DQ 是截断版 |
| CVTDQ2PS（Convert Dword Integers to Packed Single-precision，32 位整数转打包单精度） | 4 个或 8 个 32 位整数转 float |

UCOMISS（Unordered Compare Scalar Single-precision，标量单精度无序比较）之后标志位与跳转的对应关系：

| 比较结果 | ZF（Zero Flag，零标志） | PF（Parity Flag，奇偶标志） | CF（Carry Flag，进位标志） | 常用跳转 |
|-|-|-|-|-|
| 左 > 右 | 0 | 0 | 0 | JA（Jump if Above，高于） |
| 左 < 右 | 0 | 0 | 1 | JB（Jump if Below，低于） |
| 左 == 右 | 1 | 0 | 0 | JE（Jump if Equal，相等） |
| 任一为 NaN | 1 | 1 | 1 | JP（Jump if Parity，奇偶标志为 1） |

典型比较序列（注意 NaN 时 ZF 也为 1，所以先测 JP 再测 JE）：

```asm
UCOMISS XMM0, XMM1   ; Unordered Compare Scalar Single-precision（无序比较标量单精度）：比较 xmm0 与 xmm1
JP      .unordered   ; Jump if Parity（奇偶标志为 1）：有 NaN（Not a Number，非数）→ 无序分支
JA      .greater     ; Jump if Above（高于）：xmm0 > xmm1
JB      .less        ; Jump if Below（低于）：xmm0 < xmm1
JE      .equal       ; Jump if Equal（相等）：xmm0 == xmm1
```

#### 位运算、重排与打包整数

| 简写（英文全称，中文） | 功能与说明 |
|-|-|
| XORPS / XORPD / PXOR（Exclusive OR Packed Single / Double-precision / Packed XOR，按位异或） | XORPS XMM0, XMM0 把整个寄存器清零，是浮点清零惯用法 |
| ANDPS / ANDNPS / ORPS（Bitwise AND / AND NOT / OR Packed Single-precision，按位与/与非/或） | 浮点位运算；整数对应 PAND / PANDN / POR |
| SHUFPS（Shuffle Packed Single-precision，重排打包单精度） | 按立即数从两个源中各挑若干 float 拼进目的 |
| PSHUFD（Packed Shuffle Doublewords，重排打包双字） | 在 128 位内任意重排 4 个 32 位通道 |
| PSHUFB（Packed Shuffle Bytes，重排打包字节） | 以字节为单位重排，常用于快速查表和大小端转换 |
| VPERMD（Permute Packed Doublewords，置换打包双字） | AVX2 任意置换 8 个 32 位通道 |
| VPBLENDD / VPBLENDVB（Blend Packed Dwords / Variable Bytes，按掩码选择双字/字节） | 按位或按字节从两个源中挑选 |
| VPEXTRD / VPINSRD（Extract / Insert Dword，抽取/插入双字） | 在 XMM 与通用寄存器之间抽取或插入某个 32 位通道 |
| VZEROUPPER（Zero Upper，清零上层） | 把 YMM 高 128 位清零，避免 AVX 与 SSE 混用时的切换开销 |

### 实战示例：标量 sum 与 AVX 打包加法

标量 SSE 版本：float sum(const float\* a, int n)

```asm
; System V AMD64：RDI = a，ESI = n，返回值在 XMM0 的最低 32 位
sum:
    XORPS   XMM0, XMM0          ; Exclusive OR Packed Single-precision（按位异或）：清零 s，低 32 位即 0.0f
    XOR     EAX, EAX            ; Exclusive OR（按位异或）：i = 0
    TEST    ESI, ESI            ; Test（逻辑比较）：判断 n 是否 <= 0
    JLE     .Ldone              ; Jump if Less or Equal（有符号小于等于）：n <= 0 直接返回
.Lloop:
    ADDSS   XMM0, DWORD PTR [RDI + RAX*4]  ; Add Scalar Single-precision（标量单精度加）：s += a[i]
    ADD     EAX, 1              ; Add（加）：i += 1
    CMP     EAX, ESI            ; Compare（比较）：i 与 n
    JL      .Lloop              ; Jump if Less（有符号小于）：i < n 继续
.Ldone:
    RET                         ; Return from Procedure（从过程返回）：结果在 XMM0
```

AVX 打包版本：void add(float\* c, const float\* a, const float\* b, int n)

```asm
; System V AMD64：RDI = c，RSI = a，RDX = b，ECX = n；假设 n 是 8 的倍数，省略尾部处理
add:
    XOR     EAX, EAX            ; Exclusive OR（按位异或）：i = 0
.Lloop:
    VMOVUPS YMM0, [RSI + RAX*4]        ; Move Unaligned Packed Single-precision（非对齐打包单精度传送）：取 8 个 float
    VADDPS  YMM0, YMM0, [RDX + RAX*4]  ; Add Packed Single-precision（打包单精度加）：8 个通道并行相加
    VMOVUPS [RDI + RAX*4], YMM0        ; Move Unaligned Packed Single-precision（非对齐打包单精度传送）：写回 8 个 float
    ADD     RAX, 8                     ; Add（加）：i += 8
    CMP     EAX, ECX                   ; Compare（比较）：i 与 n
    JL      .Lloop                     ; Jump if Less（有符号小于）：继续
    VZEROUPPER                         ; Zero Upper（清零上层）：清掉 YMM 高 128 位
    RET                                ; Return from Procedure（从过程返回）
```

float sum 这种浮点归约在 -O2（优化等级 2）下通常不会被自动向量化，因为浮点加法不满足结合律、编译器不敢重排；而逐元素加法 add 可以很自然地向量化。

### 使用注意事项与练习

- **对齐**：MOVAPS / VMOVAPS 要求 16 / 32 字节对齐，栈上局部数组可以用 alignas(32) 确保；不确定对齐就选 MOVUPS / VMOVUPS，代价只是可能跨缓存行慢一些。
- **VZEROUPPER 不能省**：AVX 指令写 YMM 会更新高位，而遗留 SSE 指令只改低 128 位、保留高位，两者混用会让 CPU 做状态保存，带来明显性能惩罚；手写汇编或使用内置函数时，返回或调用 SSE 代码前应执行 VZEROUPPER。反过来，VEX 编码的 128 位指令会自动把 YMM 高 128 位清零。
- **舍入与异常**：MXCSR（SSE Control and Status Register，SSE 控制与状态寄存器）控制舍入模式和异常屏蔽；通用优化里常见 FTZ（Flush To Zero，下溢结果清零）与 DAZ（Denormals Are Zero，非规格化输入视为零），用于避开非规格化数的性能陷阱。
- **不要把 x87 和 SSE 混着理解**：x87 是栈式 80 位运算，SSE 与 AVX 是扁平寄存器加显式操作数，两者指令集完全不同。
- **编译查看**：gcc -O2 -mavx2 -mfma -S -masm=intel 生成汇编；-march=native（native，本机）启用本机支持的全部指令集；-ffast-math（Fast Math，快速数学）放宽 IEEE 754（电气与电子工程师协会 754 浮点标准）严格语义，允许重排和向量化。用 CPUID（CPU Identification，CPU 识别指令）或 /proc/cpuinfo 可以确认 CPU 支持哪些扩展。
- **学习工具**：GCC（GNU Compiler Collection，GNU 编译器集合）与 Compiler Explorer 看不同 -O 级别的输出差异；调试器里可直接按 float 数组查看 XMM / YMM 寄存器。再往下一层是 Intrinsic（Intrinsic Function，编译器内置函数）：\_mm\_\* 对应 SSE，\_mm256\_\* 对应 AVX，头文件是 <immintrin.h>。

1. 写 add、点积、clamp（钳制）三个函数，用 gcc -O2 -mavx2 -S -masm=intel 观察 VADDPS、VFMADD 系列、VZEROUPPER 是否出现。
2. 同一函数用 -O2 与 -O2 -mavx2 -ffast-math 各编译一次，对比标量与打包的指令数量。
3. 用 Intrinsic 手写 \_mm256_add_ps 版本，与编译器自动向量化的结果对照。

## 原子操作与内存序

原子操作与内存序要解决多核并发下的三个问题：原子性（Atomicity，原子性）、可见性（Visibility，可见性）、有序性（Ordering，有序性）。

### 三个基本问题

- **原子性**：counter++ 在汇编里是“读→加→写”三条指令，两个 CPU 核心（Central Processing Unit，中央处理器）交错执行会丢更新。这类操作叫 RMW（Read-Modify-Write，读-改-写）。x86 用 LOCK（Lock Prefix，锁前缀）保证整条 RMW 不可分割。
- **可见性**：每个核心有自己的写缓冲器（Store Buffer，写缓冲器）和缓存（Cache，高速缓存）。写入先进入写缓冲器，不一定立刻被其他核心看到。缓存一致性靠 MESI（Modified / Exclusive / Shared / Invalid，修改 / 独占 / 共享 / 无效）协议维护，粒度是缓存行（Cache Line，缓存行，x86-64 为 64 字节）。原子 RMW 需要先拿到该缓存行的独占权，这个过程叫 RFO（Read For Ownership，为获得所有权而读）。
- **有序性**：编译器和 CPU 都可能重排指令。x86-64 属于强内存模型 TSO（Total Store Order，全存储顺序），只允许一种重排；其他架构（如 ARM，Advanced RISC Machine，高级精简指令集架构）允许更多。

### 原子指令与屏障指令

| 指令（英文全称，中文） | 作用与语义 |
|-|-|
| LOCK（Lock Prefix，锁前缀） | 加在带内存目的操作数的指令前（ADD、SUB、AND、OR、XOR、INC、DEC、NEG、NOT、XADD、CMPXCHG 等），保证整条 RMW 原子执行，并自带全内存屏障；不能用于纯寄存器目的操作数（XCHG 除外） |
| XCHG（Exchange，交换） | 交换寄存器与内存的值；内存操作数隐含 LOCK，常用于 test-and-set（测试并置位）抢锁。XCHG reg, reg 无锁语义 |
| CMPXCHG（Compare and Exchange，比较并交换） | 比较累加器 AL / AX / EAX / RAX（Accumulator，累加器）与目的操作数：相等则 ZF=1 且目的 = 源；不等则 ZF=0 且累加器 = 目的。加 LOCK 就是原子 CAS（Compare-And-Swap，比较并交换） |
| CMPXCHG8B / CMPXCHG16B（Compare and Exchange 8 Bytes / 16 Bytes，比较并交换 8/16 字节） | 64 位 / 128 位 CAS：比较 EDX:EAX 或 RDX:RAX 与内存，相等则写入 ECX:EBX 或 RCX:RBX；16 字节原子对象靠它 |
| XADD（Exchange and Add，交换并相加） | temp = 目的; 目的 = 目的 + 源; 源 = temp。加 LOCK 即原子“取加”，返回旧值，是 fetch_add 的实现 |
| MOV（Move，传送，对齐版） | 对齐的 1 / 2 / 4 / 8 字节读写天然原子，不需要 LOCK；非对齐或跨缓存行访问不保证原子，可能读到“撕裂值” |

| 指令（英文全称，中文） | 作用与语义 |
|-|-|
| MFENCE（Memory Fence，内存屏障） | 全能屏障：它之前的所有读写全局可见后，才执行之后的读写；挡住 LoadLoad、LoadStore、StoreStore、StoreLoad 四种重排 |
| LFENCE（Load Fence，读屏障） | 只约束读：LFENCE 之前的读必须在之后的读之前完成；不约束写 |
| SFENCE（Store Fence，写屏障） | 只约束写：SFENCE 之前的写必须在之后的写之前可见；也用于让 MOVNTDQ（Move Non-temporal Double Quadword，非临时双四字传送）这类非临时写按序生效 |
| PAUSE（Pause，暂停） | 自旋等待提示：降低流水线与总线争用，避免退出自旋循环时清空流水线的代价 |
| MFENCE 的替代 | LOCK 前缀指令和带内存操作数的 XCHG 都是全屏障，编译器有时用 LOCK OR DWORD PTR [RSP], 0（RSP = Stack Pointer，栈指针）这种空操作代替 MFENCE |

### C++ memory_order 与 x86-64 对应关系

| 枚举值（英文全称，中文） | 约束 |
|-|-|
| memory_order_relaxed（Relaxed Ordering，松弛序） | 只保证该操作的原子性，不建立任何跨线程顺序 |
| memory_order_consume（Consume Ordering，消费序） | 只约束数据依赖；现已不推荐，编译器一般按 acquire 处理 |
| memory_order_acquire（Acquire Ordering，获取序） | 用于读：之后的读写不能排到这次读之前；与 release 配对 |
| memory_order_release（Release Ordering，释放序） | 用于写：之前的读写不能排到这次写之后；与 acquire 配对 |
| memory_order_acq_rel（Acquire-Release Ordering，获取-释放序） | 用于 RMW（读-改-写）：读写两侧都约束 |
| memory_order_seq_cst（Sequentially Consistent Ordering，顺序一致序） | 最强：所有 seq_cst 操作存在一个全局一致的总顺序；std::atomic 的默认值 |

release 与 acquire 的配合：写线程先写数据，再用 store(release) 发布标志；读线程用 load(acquire) 读到新标志后，之前的普通写一定可见。这种关系叫 Synchronizes-With（同步于）。

```cpp
// 线程 A                               // 线程 B
data = 42;                               if (ready.load(std::memory_order_acquire))
ready.store(true,                            assert(data == 42);
            std::memory_order_release);
```

```asm
; 线程 A：RDI（Destination Index，目的变址寄存器）= &data，RSI（Source Index，源变址寄存器）= &ready
MOV     DWORD PTR [RDI], 42      ; Move（传送）：普通写；x86 不会把它排到后面的写之后
MOV     BYTE PTR [RSI], 1        ; Move（传送）：store-release（释放序存储）在 x86 上就是普通 MOV

; 线程 B：RDI = &data，RSI = &ready
MOV     EAX, DWORD PTR [RSI]     ; Move（传送）：load-acquire（获取序装载）在 x86 上就是普通 MOV
TEST    EAX, EAX                 ; Test（逻辑比较）：判断 ready 是否非零
JE      .not_ready               ; Jump if Equal（相等则跳转）：还没发布
MOV     ECX, DWORD PTR [RDI]     ; Move（传送）：保证读到 42
.not_ready:
```

### x86-64 重排规则（TSO）

x86-64 的硬件规则是只允许 Store → Load（不同地址）重排，其余三种组合都不允许：

| 旧操作 → 新操作 | 是否允许重排 | 含义 |
|-|-|-|
| Load → Load（读后读） | 不允许 | acquire（获取序）装载编译成普通 MOV（Move，传送） |
| Load → Store（读后写） | 不允许 | 写不能越过更早的读，release（释放序）无需额外指令 |
| Store → Store（写后写） | 不允许 | release（释放序）存储就是普通 MOV（Move，传送） |
| Store → Load（写后读，不同地址） | 允许重排 | 唯一缺口：seq_cst（顺序一致）写要用 XCHG（Exchange，交换）或 MFENCE（Memory Fence，内存屏障） |

同一地址的 Store → Load 由存储转发（Store-to-Load Forwarding，存储转发）保持顺序；重排只发生在不同地址之间。

| C++ 操作 | x86-64 实际指令 | 原因 |
|-|-|-|
| load(relaxed / acquire / seq_cst) | MOV（Move，传送） | LoadLoad、LoadStore 都不重排，普通读天然带 acquire（获取）语义 |
| store(relaxed / release) | MOV（Move，传送） | LoadStore、StoreStore 都不重排，普通写天然带 release（释放）语义 |
| store(seq_cst) | XCHG（Exchange，交换，隐含 LOCK）或 MOV + MFENCE（Memory Fence，内存屏障） | 只有 Store→Load 会被重排，需要补一道全屏障 |
| load(seq_cst) | MOV（Move，传送） | 装载侧本身已满足顺序要求 |
| exchange | XCHG（Exchange，交换） | 内存交换隐含 LOCK，自带原子性与全屏障 |
| fetch_add / fetch_sub（用返回值） | LOCK XADD（Lock Prefix + Exchange and Add，锁前缀 + 交换并相加） | RMW 必须原子；不用返回值时编译器退化成 LOCK ADD / LOCK SUB |
| compare_exchange_strong / weak | LOCK CMPXCHG（Compare and Exchange，比较并交换） | 单次尝试；弱版本允许伪失败（Spurious Failure，伪失败） |
| fetch_and / fetch_or / fetch_xor（要旧值） | LOCK CMPXCHG（Compare and Exchange，比较并交换）重试循环 | 普通 AND/OR/XOR 不返回旧值，只能用 CAS 循环；不要旧值时直接 LOCK AND / LOCK OR / LOCK XOR |
| atomic_flag::test_and_set | XCHG（Exchange，交换） | 内存交换隐含 LOCK |
| atomic_thread_fence(acquire / release) | 无硬件指令（只有编译器屏障） | 硬件已经保证顺序 |
| atomic_thread_fence(seq_cst) | MFENCE（Memory Fence，内存屏障） | 需要挡住 Store→Load 重排 |

具体选哪种指令由编译器决定：GCC（GNU Compiler Collection，GNU 编译器集合）与 Clang（C/C++ 编译器）可能用 LOCK OR DWORD PTR [RSP], 0（锁前缀 + 空或，RSP = Stack Pointer，栈指针）代替 MFENCE。另外，“不需要硬件指令”不等于可以改用普通变量，memory_order 同时约束编译器不能重排。

对比其他架构：ARM（Advanced RISC Machine，高级精简指令集架构）等弱内存模型允许更多重排，所以 acquire / release 需要专门指令：LDAR（Load-Acquire Register，获取装载）、STLR（Store-Release Register，释放存储）、DMB（Data Memory Barrier，数据内存屏障）。这也是 std::atomic 的 acquire / release 代码在 x86 上几乎零开销、在 ARM 上要多出指令的原因。

### 经典代码模式

下面的例子沿用前文寄存器：RDI（Destination Index，目的变址寄存器）、RSI（Source Index，源变址寄存器）、EDX（Data，数据寄存器）、EAX（Extended Accumulator，32 位累加器）、AL（Accumulator Low，累加器低 8 位）。

**1. 自旋锁（Spinlock，自旋锁）**

```asm
; int lock = 0;  0 = 空闲，1 = 已占用
; void spin_lock(int* lock)  —— RDI = lock 地址
spin_lock:
    MOV     EAX, 1                      ; Move（传送）：准备写入“已占用”
    XCHG    EAX, DWORD PTR [RDI]        ; Exchange（交换）：内存操作数隐含 LOCK（Lock Prefix，锁前缀），
                                        ;   原子交换后旧值回到 EAX
    TEST    EAX, EAX                    ; Test（逻辑比较）：旧值是否为 0
    JE      .done                       ; Jump if Equal（相等则跳转）：旧值为 0，抢锁成功
.wait:
    PAUSE                               ; Pause（暂停）：自旋提示，降低流水线与总线争用
    CMP     DWORD PTR [RDI], 0          ; Compare（比较）：只读检查锁是否空闲
    JNE     .wait                       ; Jump if Not Equal（不等则跳转）：仍被占用，继续等
    JMP     spin_lock                   ; Jump（无条件跳转）：空闲了，重新原子抢锁
.done:
    RET                                 ; Return from Procedure（从过程返回）

; void spin_unlock(int* lock)
spin_unlock:
    MOV     DWORD PTR [RDI], 0          ; Move（传送）：释放锁；x86 上普通写即 release（释放序），
                                        ;   前提是编译器不会把前面的写排到它后面
    RET                                 ; Return from Procedure（从过程返回）
```

**2. 原子加：fetch_add**

```asm
; int fetch_add(int* p, int v)  —— RDI = p，ESI（Source Index，源变址寄存器）= v
fetch_add:
    MOV     EAX, ESI                    ; Move（传送）：要加的值放进 EAX
    LOCK XADD DWORD PTR [RDI], EAX      ; Lock Prefix（锁前缀）+ Exchange and Add（交换并相加）：
                                        ;   原子执行 [p] = [p] + v，旧值写回 EAX
    RET                                 ; Return from Procedure（从过程返回）：返回值就是旧值
```

**3. 原子比较交换：compare_exchange**

```asm
; bool compare_exchange_int(int* p, int expected, int desired)
; RDI = p，ESI = expected，EDX = desired
compare_exchange_int:
    MOV     EAX, ESI                    ; Move（传送）：expected 放进累加器 EAX
    LOCK CMPXCHG DWORD PTR [RDI], EDX   ; Lock Prefix（锁前缀）+ Compare and Exchange（比较并交换）：
                                        ;   [p] == EAX 时：[p] = EDX，ZF = 1；
                                        ;   否则：EAX = [p]（最新值），ZF = 0
    SETE    AL                          ; Set Byte if Equal（相等则置 1）：把 ZF 变成返回值 0/1
    RET                                 ; Return from Procedure（从过程返回）
```

**4. 带返回值的位运算：CAS 重试循环**

```asm
; int fetch_or(int* p, int v)  —— RDI = p，ESI = v；返回旧值
fetch_or:
    MOV     EAX, DWORD PTR [RDI]        ; Move（传送）：先乐观读取旧值
.retry:
    MOV     ECX, EAX                    ; Move（传送）：ECX（Extended Counter，32 位计数器）= 旧值
    OR      ECX, ESI                    ; Logical OR（按位或）：ECX = 旧值 | v
    LOCK CMPXCHG DWORD PTR [RDI], ECX   ; Lock Prefix（锁前缀）+ Compare and Exchange（比较并交换）：
                                        ;   若 [p] 仍等于 EAX，写入 ECX 并置 ZF = 1
    JE      .done                       ; Jump if Equal（相等则跳转）：成功，EAX 仍是旧值
    JMP     .retry                      ; Jump（无条件跳转）：失败时 EAX 已被换成最新值，直接重试
.done:
    RET                                 ; Return from Procedure（从过程返回）
```

**5. seq_cst（顺序一致）存储的两种典型形态**

```asm
; ready.store(true, std::memory_order_seq_cst)
MOV     EAX, 1
XCHG    BYTE PTR [RSI], AL              ; Exchange（交换）：隐含 LOCK，自带全屏障
; 或
MOV     BYTE PTR [RSI], 1
MFENCE                                  ; Memory Fence（内存屏障）：等前面的写全局可见后再继续
```

### 实战注意事项与练习

- **不要用 volatile（易变）做同步**：它只阻止编译器删改访问，不保证原子性，也不建立线程间顺序；C++ 里同步用 std::atomic（原子类型）或 std::mutex（互斥量）。
- **原子量必须对齐**：对齐的 1 / 2 / 4 / 8 字节访问才天然原子；跨缓存行（Cache Line，64 字节）或非对齐的 LOCK 操作不保证原子，代价还极高，现代 CPU 可能触发 split lock（拆分锁，一条锁操作跨两条缓存行）检测异常。
- **伪共享（False Sharing，伪共享）**：两个线程各自修改不同变量，但变量落在同一条缓存行里，LOCK 操作会让缓存行在核心之间来回搬运（Cache Line Ping-Pong，缓存行乒乓）。计数器、自旋锁这类高竞争变量用 alignas(64) 单独占一条缓存行。
- **高争用自旋锁**：先用普通读检查，确认空闲再用 XCHG 抢锁，配合 PAUSE（Pause，暂停）；一直用 XCHG 循环会让缓存行长期被独占，性能更差。
- **RMW 在 x86 上天然是全屏障**：fetch_add(relaxed) 与 fetch_add(seq_cst) 生成的都是 LOCK XADD（Lock Prefix + Exchange and Add，锁前缀 + 交换并相加），区别主要在编译器层的重排限制上。
- **验证编译结果**：用 gcc -O2 -S -masm=intel 或 Compiler Explorer 对 std::atomic<int> 的几种写法看实际输出；多线程数据竞争可以用 ThreadSanitizer（线程检查器，-fsanitize=thread）辅助排查。

1. 对 std::atomic<int> 分别写 counter++、fetch_add、exchange、compare_exchange_strong，导出汇编对照上面的映射表。
2. 手写自旋锁并在两线程里压测，对比加不加 PAUSE、变量是否 alignas(64) 的差异。
3. 用 acquire / release 写一个标志位传递，再把其中一个改成 memory_order_relaxed，思考为什么可能读到陈旧数据；再换成 seq_cst 看汇编多了哪条指令。

一句话总结：x86-64 上，原子性靠 LOCK（Lock Prefix，锁前缀）、XCHG（Exchange，交换）、CMPXCHG（Compare and Exchange，比较并交换）、XADD（Exchange and Add，交换并相加）；有序性只差 Store → Load 这一种重排，MFENCE（Memory Fence，内存屏障）或锁前缀指令就是补这个缺口的。
