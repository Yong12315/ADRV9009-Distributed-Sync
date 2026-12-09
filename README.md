# ADRV9009 分布式同步怎么做？从双板对时到同步切频

设想两块接收板都在每秒的 0.2 秒开采。A 板已经切到第二个频点，B 板还停在第一个频点。两段 IQ 数据的时间戳看起来一样，却记录了不同频段，做互相关也得不到想要的结果。

这套方案的关键是让两块板的 FPGA 逻辑在同一个 GPS 秒边界，各自发出同步的 `SYSREF_REQ`。每块板上的 AD9528 收到请求后，输出四个 SYSREF 脉冲给 ADRV9009 和 FPGA，完成多芯片和 JESD204B 同步所需的时序对齐。开始采集后，FPGA 逻辑继续按 PPS 计时，处理器在两次采集之间切换本振频点。

## 从硬件图上看三条信号线

![双板分布式同步架构。每块板的 GPS 将 PPS 送入 Zynq、10 MHz 送入 AD9528。Zynq 向 AD9528 发 SYSREF_REQ，AD9528 向 Zynq 和 ADRV9009 分发设备时钟和 SYSREF。](assets/hardware-architecture.png)

沿着图左侧往右看，两块板各用一台 GPS 接收机，板内接法相同。

- **10 MHz 送到 AD9528 的 REFA。** AD9528 锁定这个参考，经板上的 VCXO 和两级 PLL 为 ADRV9009 和 FPGA 分发各自需要的设备时钟。
- **PPS 送到 Zynq PL。** PL 是 Zynq 的可编程逻辑。同步启动时，两块板的 PL 各自捕获同一个秒边界的 PPS 上升沿，并用它产生 `SYSREF_REQ`。运行时，PL 也用 PPS 把秒内计数器清零。需要给数据标记秒号时，可以用 GPS 时间报文，或者在约定的 PPS 上建立两板共用的秒计数起点。
- **同步的 `SYSREF_REQ` 从两块板的 PL 各自送到本板的 AD9528。** 每个 AD9528 收到请求上升沿后，输出一组四个 SYSREF 脉冲给本板的 ADRV9009 和 FPGA。图里的 `Sysref_Req` 是 PL 发出的触发信号，`Sysref` 是 AD9528 发出的同步脉冲。ADRV9009 与 FPGA 之间的 JESD204B 链路承载采样数据。

10 MHz 给两块板提供共同的频率基准，PPS 给 PL 提供同步产生请求的时间基准。AD9528 会把 SYSREF 对齐到本板时钟。联调时分别测量两板的 PPS、PL 输出的 `SYSREF_REQ` 和 AD9528 输出的 SYSREF，就能判断偏差出现在哪一段。 [AD9528 数据手册，SYSREF Generator](https://www.analog.com/media/en/technical-documentation/data-sheets/ad9528.pdf#page=35)

## 上电时，用 SYSREF 把两块板的数字时序对齐

### 先让 AD9528 锁定参考

Zynq 的处理器（PS）选中 REFA，按板卡使用的 VCXO、目标时钟和 JESD 配置设置 AD9528 的 PLL 与输出分频。直接访问寄存器时，`0x010A[2:0] = 010b` 选择 REFA，缓冲寄存器按手册执行 `IO_UPDATE`。读回 `0x0508` 时，可以看 bit 2 确认 REFA 有效，再看 bit 0 和 bit 1 确认 PLL1、PLL2 已锁定。随后检查设备时钟和 SYSREF 是否分别接到 FPGA 与 ADRV9009 的对应引脚。 [AD9528 手册，参考源选择](https://www.analog.com/media/en/technical-documentation/data-sheets/ad9528.pdf#page=56) [AD9528 手册，状态读回](https://www.analog.com/media/en/technical-documentation/data-sheets/ad9528.pdf#page=66)

原方案选择 **内部生成 SYSREF、引脚触发、上升沿有效、N-shot 每次四脉冲**。下面是原方案使用的配置字段。移植时按所用驱动的实际枚举填写。 [AD9528 数据手册，SYSREF Operation](https://www.analog.com/media/en/technical-documentation/data-sheets/ad9528.pdf#page=35)

| 配置字段 | 原方案取值 | 效果 |
| --- | --- | --- |
| `sysrefSource` | `INTERNAL` | 使用 AD9528 内部 SYSREF 发生器 |
| `sysrefRequestMethod` | `PIN` | 由外部 `SYSREF_REQ` 引脚触发 |
| `sysrefPinEdgeMode` | `RISING_EDGE` | 请求信号的上升沿启动输出 |
| `sysrefPatternMode` | `NSHOT` | 每次请求输出一组有限数量的脉冲 |
| `sysrefNshotMode` | `FOUR_PULSES` | 原方案每组输出四个脉冲 |

### 两块板的 PL 根据 PPS 同步发出请求

1. **PS 先让两板准备好。** 每块板的 PS 配置 ADRV9009，确认芯片自身的时钟 PLL（CLKPLL）锁定，再调用 `TALISE_enableMultichipSync(&talDev, 1, &mcsStatus)`，让芯片进入 MCS（多芯片同步）流程并等待 SYSREF。 [UG-1295，MCS 初始化](https://www.analog.com/media/en/technical-documentation/user-guides/adrv9008-1-w-9008-2-w-9009-w-hardware-reference-manual-ug-1295.pdf#page=54) [UG-1295，PLL 锁定状态](https://www.analog.com/media/en/technical-documentation/user-guides/adrv9008-1-w-9008-2-w-9009-w-hardware-reference-manual-ug-1295.pdf#page=112)
2. **PL 在同一个 PPS 秒边界同步产生请求。** 两个 PL 都准备好后，各自捕获该秒的 PPS 上升沿、清零本地时间戳计数器，并向本板的 AD9528 输出一次 `SYSREF_REQ` 上升沿。请求的时刻由 PL 根据 PPS 决定。
3. **AD9528 把一次请求变成四个 SYSREF 脉冲。** 两板各自在 AD9528 上使用四脉冲 N-shot 模式，把这组 SYSREF 送给本板的 ADRV9009 与 FPGA。 [AD9528 数据手册，SYSREF Operation](https://www.analog.com/media/en/technical-documentation/data-sheets/ad9528.pdf#page=35)

四个脉冲各有用途。前两个同步器件时钟分频器，并为时钟 PLL 留出稳定时间。第三个同步高速数字分频器。第四个对齐 JESD204B 的本地多帧时钟（LMFC），也为芯片内部的 NCO 和已启用的 RF PLL 相位同步提供时序基准。两块板上对应的接收端都要在相同的设备时钟周期采到对应的 SYSREF 上升沿。调试时要在接收端核对 SYSREF 与设备时钟的建立和保持裕量。 [UG-1295，第 54 页](https://www.analog.com/media/en/technical-documentation/user-guides/adrv9008-1-w-9008-2-w-9009-w-hardware-reference-manual-ug-1295.pdf#page=54) [ADRV9009 数据手册，SYSREF 输入时序](https://www.analog.com/media/en/technical-documentation/data-sheets/ADRV9009.pdf#page=13)

移植四脉冲配置时，要检查前两个脉冲给时钟 PLL 留出的稳定时间，以及第四沿到来时两板的 JESD 接收端是否已准备好。UG-1295 第 55–56 页把四个脉冲分阶段说明，可对照它检查初始化顺序和各阶段状态。 [UG-1295，第 55–56 页](https://www.analog.com/media/en/technical-documentation/user-guides/adrv9008-1-w-9008-2-w-9009-w-hardware-reference-manual-ug-1295.pdf#page=55)

读取状态时，PS 调用 `TALISE_enableMultichipSync(&talDev, 0, &mcsStatus)`。原方案记录的预期值是 `0x0F`。对照手册，bit 3 对应设备时钟分频器，bit 2 对应分数模式下的 CLKPLL Σ-Δ 调制器，bit 1 对应数字时钟分频器，bit 0 对应 JESD SYSREF。调试时按当前配置核对适用的状态位，同时检查 API 返回值和 FPGA 的 JESD 链路状态。若某一阶段超时，保留状态值和波形，检查时钟锁定和 SYSREF 到达情况，再重新启动同步流程。MCS 和 JESD 链路均通过检查后，PS 才向 PL 写 `MCS_Done = 1`，放行后续的定时采集。 [UG-1295，第 54–56 页](https://www.analog.com/media/en/technical-documentation/user-guides/adrv9008-1-w-9008-2-w-9009-w-hardware-reference-manual-ug-1295.pdf#page=54)

下图的上半部分解释四个 SYSREF 上升沿各做什么，下半部分给出了 `TALISE_enableMultichipSync()` 的用法和 `mcsStatus` 各状态位。 [ADI UG-1295，第 54 页](https://www.analog.com/media/en/technical-documentation/user-guides/adrv9008-1-w-9008-2-w-9009-w-hardware-reference-manual-ug-1295.pdf#page=54)

![UG-1295 手册原图，包含 ADRV9009 的四步多芯片同步、Talise API 说明和 MCS 状态位表。](assets/ug-1295-multichip-sync.png)

## 开始采集后，让两块板按同一张频表走

原方案每秒开五个采集窗口。以每秒计数 122,880,000 次的时间戳为例，寄存器中的值就是「距 PPS 的秒数 × 122,880,000」。

| PL 寄存器 | 计数值 | 距 PPS | 目标频点 |
| --- | ---: | ---: | --- |
| `Sample_Time_0` | 0 | 0.0 s | F0 |
| `Sample_Time_1` | 24,576,000 | 0.2 s | F1 |
| `Sample_Time_2` | 49,152,000 | 0.4 s | F2 |
| `Sample_Time_3` | 73,728,000 | 0.6 s | F3 |
| `Sample_Time_4` | 98,304,000 | 0.8 s | F4 |

F0 到 F4 是两块板共同配置的频表项。表中的计数值要求 PL 时间戳以等效 122.88 MHz 的速率递增。时间戳应由连续运行的时钟驱动。若 JESD 接口每拍交付多个样本，要按 PL 的实际计数频率和步长换算时隙，避免接口暂时没有有效数据时计数停住。

用 0.2 秒这个窗口举例。到点时，如果 MCS 已完成、F1 已就绪且 PL 空闲，PL 就把 `Signal_Idle` 置 0，开始采集约 100 ms 的 IQ 数据。采完后，PL 把它置回 1。PS 看到这一窗采集完成，先清 `Freq_Change_Done`，再切到 F2。等本振锁定、接收链路稳定后，PS 把已配置的频点写入 `LoFrequency_MHz`，然后置 `Freq_Change_Done = 1`，给 0.4 秒的窗口放行。0.8 秒的窗口结束后，同样要提前为下一秒的 F0 做准备。

两个时隙相隔 200 ms，扣除约 100 ms 的采集窗，剩下约 100 ms 给 PS 响应、SPI 调谐、本振锁定、接收链路稳定和保护间隔。这是设计预算，具体要测最慢的一次切频能否赶上下一窗。

实际实现时，可以在原方案的握手上加三条约束：

1. **开跑前先调好第一个频点。** 两板先写完时隙配置并确认 F0 稳定，再约定从同一个 PPS 开始。PL 可以直接用捕获到的 PPS 生成 0 秒槽事件，避免清零和比较时序相差一拍。
2. **让“频点已就绪”对应到具体时隙。** PS 提交就绪标志时一并提交目标秒号和槽号。PL 到点核对后开采。频点迟到、采集仍忙或参考失锁时，记录缺失的时隙，并继续按共同频表准备下一个窗口。这样，一块板漏采一窗后，两块板仍能在下一窗用同一个频点。
3. **把采集完成和数据标签一起交代清楚。** PS 可以轮询带槽号的锁存完成标志，或者接收中断。PL 在开始采集时锁存秒号、槽号、触发计数和已配置的频点，接收端就能用这些值配对两块板的 IQ 数据。PPS 进入 PL 时先做跨时钟域同步。跨域提交多位配置和频点时，用握手保证整组值一起生效。

## 上板时，怎样知道两路真的对齐了？

| 要确认的问题 | 可以测什么 |
| --- | --- |
| 两板是否使用了同一个秒边界？ | 比较两路 PPS 在 PL 输入端的时差，并在 ILA 中核对 PPS 捕获、秒内计数归零和 0 秒槽启动。 |
| 两个 PL 发出的请求是否对齐？ | 同时观察两块板的 `SYSREF_REQ`，确认两板都在同一个 PPS 周期发出一个请求，并测量两个上升沿的时差。 |
| 四个 SYSREF 脉冲是否被正确接收？ | 在接收端看设备时钟与 SYSREF 的相对时序，核对脉冲数和间隔，再查两板的 MCS 位和 JESD 链路状态。 |
| 两路 IQ 的实际起点差几个样本？ | 把同一个带已知时序特征的测试信号经分配器送给两板，用互相关找采样点偏移。多次重启后重复测量，检查偏移是否稳定。 |
| 频点切慢了会怎样？ | 人为延迟一块板的调谐，检查该板是否记录缺槽，以及下一窗能否重新和另一板按同一频点采集。 |

如果应用还要比较两路 IQ 的绝对相位，需要再测量实际 RF 通道的相位差。芯片的 RF PLL 相位同步由 Talise 初始化参数中的 `rfPllPhaseSyncMode` 单独配置。启用后也要在各目标频点检查上电和切频后的相位重复性，并标定线缆和接收通道引入的偏差。 [UG-1295，第 114–116 页，RF PLL Phase Synchronization](https://www.analog.com/media/en/technical-documentation/user-guides/adrv9008-1-w-9008-2-w-9009-w-hardware-reference-manual-ug-1295.pdf#page=114)

本文以双板方案为例说明配置和联调方法。文中的约 100 ms 来自采集窗口设计，板间时间偏差、相位偏差和切频稳定时间以实际测量为准。
