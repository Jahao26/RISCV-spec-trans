# RISCV-spec-trans

> RISC-V 规范中文译本：提供方便阅读的 PDF，以及可自由编辑的 Word 源文件。

本仓库以开源方式发布 RISC-V 官方规范的中文译本。当前收录 **《RISC-V 高级中断架构》（The RISC-V Advanced Interrupt Architecture，AIA）**，包含中文译本 PDF、可编辑的 Word 源文件，以及英文原文 PDF，供中文开发者学习、对照与修订。

> [!NOTE]
> 本仓库是个人发起的非官方翻译项目，与 RISC-V International 没有隶属关系。译文内容以英文原文为准。

## 项目目的

- **降低阅读门槛。** RISC-V 规范均为英文，术语密集、篇幅较长。希望中文译本能帮助更多中文开发者、学生和爱好者更快、更准确地理解规范内容。
- **同时提供 PDF 与 Word。** PDF 保留排版、图表和交叉引用，适合直接阅读、打印与分享；Word 源文件保留样式、目录域、表格和插图，方便批注、勘误、再排版，也便于翻译后续版本。
- **忠实原文，方便对照。** 章节编号、图表编号与英文原文一一对应；CSR 名、指令助记符、扩展名、字段名和位名保留英文，方便与原文、代码和手册对照。
- **开放协作，持续完善。** 任何人都可以通过 Issue 或 Pull Request 指出错误、建议术语或直接提交修改，让译本在社区校对中不断完善。
- **知识共享。** 文档免费公开，供学习、教学和研究使用。

## 文档目的：AIA 是什么

本仓库当前翻译的文档是 RISC-V International 发布的 **The RISC-V Advanced Interrupt Architecture（AIA）**，所依据的版本为 **Version 1.0, Revised 20250312**。AIA 1.0 于 2023 年 6 月由 RISC-V International 批准，20250312 修订版主要对原文作出澄清与说明。

按照规范自身的定义，AIA 包含三部分内容：

1. 对标准 RISC-V 特权架构（Privileged Architecture）的扩展；
2. 两个标准中断控制器：**IMSIC**（Incoming MSI Controller，入站 MSI 控制器）和 **APLIC**（Advanced Platform-Level Interrupt Controller，高级平台级中断控制器）；
3. 对其他系统组件（如 IOMMU、PCIe 设备等）在中断方面提出的要求。

### 规范的目标与内容

- 让 RISC-V 系统原生支持 **消息信号中断（MSI）**，从而可以直接接入 PCIe 等使用 MSI 的设备，同时继续支持传统的有线中断。
- 为每个 hart 定义 **IMSIC**，负责接收发往该 hart 的 MSI，并按特权级（M/S/VS）管理中断文件。
- 定义 **APLIC**，统一管理大量有线中断：既可以按优先级把中断直接投递给 hart，也可以把有线中断转换成 MSI，再转发给 IMSIC。
- 扩展 hart 的本地中断框架：新增主要中断号（如用于 RAS 事件的 43、35 号中断），允许软件配置各类中断的相对优先级，并定义 **Smaia**（机器级）和 **Ssaia**（监督级）扩展。
- 为 **虚拟机（VS 级）** 提供中断虚拟化支持：客户机中断文件、`hvictl`、`hviprio1/2`、`vstopi` 等，使客户机操作系统能够更直接地处理中断，减少 Hypervisor 介入。
- 定义通过 MSI 发送 **处理器间中断（IPI）** 的方式。
- 为 **IOMMU** 转译虚拟机 MSI 提供支持：MSI 页表与内存驻留中断文件（MRIF），使虚拟机可以在较小的 Hypervisor 开销下直接控制设备。

规范同时说明，AIA 更关注规模较大、性能较高的 RISC-V 系统；以下实时特性**不在**当前版本范围内，留待后续扩展：为每个中断源提供独立的陷阱入口地址、进入中断陷阱时自动保存寄存器、按优先级自动抢占（嵌套）中断。

### 文档结构

| 章节 | 主要内容 |
| --- | --- |
| 第 1 章 引言 | 目标、范围限定、主要部件概览、hart 上的中断标识号、接收中断的 hart 选择、ISA 扩展 Smaia 与 Ssaia |
| 第 2 章 hart 新增的控制状态寄存器（CSR） | 机器级、监督级、Hypervisor 与 VS 级新增的 CSR，virtual instruction 异常，由状态使能 CSR 实施的访问控制 |
| 第 3 章 入站 MSI 控制器（IMSIC） | 中断文件与中断标识号、MSI 编码、中断优先级、复位、中断文件的内存区域、间接访问寄存器（`eidelivery`、`eithreshold`、`eip`、`eie`）、顶级外部中断 CSR、中断投递与处理 |
| 第 4 章 高级平台级中断控制器（APLIC） | 中断源与中断标识号、中断域、hart 索引号、中断域的内存映射控制区、复位、对中断挂起位的精确影响、直接投递（IDC 结构）、通过 MSI 转发中断 |
| 第 5 章 机器级与监督级的中断 | 已定义的主要中断与默认优先级、M 级与 S 级优先级配置、`mtopi` 与 `stopi`、监督级中断过滤与虚拟中断、WFI 指令 |
| 第 6 章 虚拟机（VS 级）的中断 | 带/不带客户机中断文件的 VS 级外部中断、虚拟 hart 的迁移、VS 级中断与虚拟中断、`vstopi`、陷入 VS-mode 的中断 |
| 第 7 章 处理器间中断（IPI） | 软件中断与 IPI、通过向 IMSIC 写入 MSI 发送 IPI、写入前使用 FENCE 的注意事项 |
| 第 8 章 面向虚拟机的 MSI 的 IOMMU 支持 | IOMMU 上的设备上下文、设备 MSI 的地址翻译、内存驻留中断文件（MRIF）、虚拟机中断文件页地址的识别、MSI 页表（基本翻译模式与 MRIF 模式） |

### 适合谁读

- 设计或实现 RISC-V SoC、CPU 的架构师、RTL 设计与验证工程师；
- 开发固件、Bootloader、OpenSBI 与板级支持包（BSP）的工程师；
- 开发或移植操作系统内核、Hypervisor（如 KVM、Xen）的开发者；
- 研究中断控制器、虚拟化与 IOMMU 的教师、学生和爱好者。

## 仓库内容

| 文件 | 语言 | 说明 |
| --- | --- | --- |
| [`riscv-aia-cn(20250312).pdf`](<./riscv-aia-cn(20250312).pdf>) | 中文 | 中文译本 PDF（86 页），适合直接阅读、打印和分享 |
| [`riscv-aia-zh-sourcefile.docx`](<./riscv-aia-zh-sourcefile.docx>) | 中文 | 可编辑的 Word 源文件，含标题样式、目录域、表格与插图，适合修订、批注和再排版 |
| [`riscv-interrupts.pdf`](<./riscv-interrupts.pdf>) | 英文 | 英文原文 PDF（89 页），即官方 Release `20250312` 的附件，供对照阅读 |

当前状态：正文第 1–8 章已完成翻译，译本是初版，仍在持续校对中，术语与行文可能继续调整，欢迎提出改进建议。

## 翻译与排版约定

- 标题保留原文编号，章、节号与原文一一对应，便于对照原文。
- CSR 名、指令助记符、扩展名、字段名与位名一律保留英文，不作翻译。
- 图、表编号沿用原文编号（例如“图 35”“表 12”），不另行重排。
- 原文中的 NOTE、TIP、EXAMPLE 分别以“注”“提示”“示例”标出。
- Word 版目录使用域：修改正文后，在目录上右键 → “更新域” → “更新整个目录”，页码随之刷新。

## 参与贡献

欢迎通过 Issue 和 Pull Request 帮助改进译本：

1. **反馈问题**：请新建 Issue，尽量注明章节号或页码、英文原文、当前译文以及建议改法。
2. **提交修改**：Fork 本仓库后修改 Word 源文件，在 Word 中更新目录并重新导出 PDF，然后提交 Pull Request，简要说明修改内容。
3. **术语讨论**：如对某个术语的译法有不同意见，欢迎先提 Issue 讨论，达成一致后再统一修改。

提交时请尽量保持原文的章节编号、图表编号和英文术语不变，以便与原文对照。

## 版权与许可

- 英文原文 *The RISC-V Advanced Interrupt Architecture*（Version 1.0, Revised 20250312）由 RISC-V International 发布，以 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.zh-hans) 许可协议发布，版权归 RISC-V International 及其贡献者所有。
- 本仓库中的中文译本是对原文的翻译，同样以 **CC BY 4.0** 许可协议发布。转载、引用或基于译本再创作时，请保留署名（注明原文出处与本仓库），并说明是否作了修改。
- 本译本是个人翻译，不是 RISC-V International 发布的官方译本。译文与原文不一致时，以英文原文为准。

## 相关链接

- RISC-V AIA 官方仓库：<https://github.com/riscv/riscv-aia>
- AIA Version 1.0, Revised 20250312 发布页：<https://github.com/riscv/riscv-aia/releases/tag/20250312>
- RISC-V International：<https://riscv.org/>

## English

This repository provides community Chinese translations of RISC-V specifications. Currently included: *The RISC-V Advanced Interrupt Architecture (AIA)*, Version 1.0, Revised 20250312 — as a reading-friendly PDF and an editable Word document, together with the original English PDF for reference.

This is an unofficial translation project and is not affiliated with RISC-V International. The English original is authoritative. Feedback and corrections via Issues and Pull Requests are welcome.
