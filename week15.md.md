# One-stop download for software development kits and all toolchains & utilities for RISC-V devices.
```
Freedom Studio is the fastest way to get started programming with your SiFive hardware. Freedom Studio is built on top of the popular Eclipse IDE and packaged with a prebuilt toolchain and example projects from the Freedom E SDK. Freedom Studio is compatible with all SiFive RISC-V development boards. Previous released versions are available through our [Freedom Studio GitHub repository](https://github.com/sifive/freedom-studio).

We highly recommend downloading and reviewing the [Freedom Studio User Manual](https://static.dev.sifive.com/dev-tools/FreedomStudio/2021.04/freedom-studio-manual-2021-04.pdf) before downloading and installing Freedom Studio. This manual has important information about preparing your host system to help you get up and running as quickly as possible. Please note that the Freedom Studio IDE no longer runs on CentOS 6 and Ubuntu 16.


Save time by using one of our prebuilt toolchains which contain all the tools necessary to compile and debug programs on SiFive products. No hardware, no problem as the QEMU emulator packages can be used to test software applications without hardware. Our toolchain and emulator distributions have been carefully packaged to support both 32-bit & 64-bit ISAs. All the available packages are built using our [Freedom Tools GitHub repository](https://github.com/sifive/freedom-tools), where previous released versions are available.
```


```
#include <stdint.h>

#define UART        0x10000000
#define UART_THR    (uint8_t*)(UART+0x00) // THR:transmitter holding register
#define UART_LSR    (uint8_t*)(UART+0x05) // LSR:line status register
#define UART_LSR_EMPTY_MASK 0x40          // LSR Bit 6: Transmitter empty; both the THR and LSR are empty

int lib_putc(char ch) {
	while ((*UART_LSR & UART_LSR_EMPTY_MASK) == 0);
	return *UART_THR = ch;
}

void lib_puts(char *s) {
	while (*s) lib_putc(*s++);
}

int os_main(void)
{
	lib_puts("Hello OS!\n");
	while (1) {}
	return 0;
}

```

## RISC-V 處理器
```
RISC-V 開放指令集處理器是加州大學柏克萊分校的 Krste Asanović 教授在 2010年開始的一個專案，後來《計算機結構教科書的著名作者 David Patterson 也加入了此一計畫。

David Patterson 等人對 RISC 管線 (pipeline) 處理器的知識非常深厚，因此設計出來的 RISC-V 指令集除了精簡之外，還能具有良好的效能，加上採用開放原始碼的方式，逐漸在 x86, ARM 等強勢處理器的世界裡，打開了一條道路。

目前 RISC-V 所佔有的市場遠不如 x86, ARM，但逐漸在嵌入式領域擁有了一群公司與使用者投入，但為數並不能算很多。

雖然 RISC-V 佔有市場不高，但是技術資源卻相當豐富，您可以從以下官方網站取得很多 RISC-V 相關技術資訊，包含開發工具鏈與技術手冊等等。
```
## RISC-V 處理器的架構
```
RISC-V 處理器內含 32 個整數暫存器 (x0-x31)，若掛上浮點運算單元，則會再多出 32 個浮點暫存器 (f0-f31)。
```
![error](https://github.com/riscv2os/riscv2os/wiki/img/registers.png)