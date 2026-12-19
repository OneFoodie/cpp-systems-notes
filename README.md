# C++ 系统底层技术笔记

记录 C++ 开发者需要掌握的底层知识，目前包含两篇长文：

| 文档 | 内容 |
| --- | --- |
| [x86-64 汇编指令学习笔记](docs/x86-64-assembly-notes.md) | 常规指令与标志位、寻址方式与内存操作、栈帧与调用约定、浮点与向量指令（SSE / AVX）、原子操作与内存序 |
| [进程、线程与虚拟地址空间](docs/process-thread-virtual-address-space.md) | 进程与线程的资源归属、32 位与 x86-64 虚拟地址空间布局、vdso 与 vvar、.text / .rodata / .data / .bss、虚函数表与调试命令 |

## 源文档

- [飞书：x86-64 汇编指令学习笔记：从常规指令到原子操作与内存序](https://zcn0efx5kirg.feishu.cn/docx/X19EdyIEUoH9I4xTMvbcej3Knxb)
- [飞书：进程、线程与虚拟地址空间：C++ 开发者技术笔记](https://zcn0efx5kirg.feishu.cn/docx/J9hcdi2Qto3wpQxjXSzcf8tSnjb)

## 说明

- 指令、寄存器、标志位等简写首次出现时均给出英文全称与中文解释。
- 汇编示例基于 x86-64 与 Intel 语法；涉及系统默认值的结论以正文标注的适用环境为准。
