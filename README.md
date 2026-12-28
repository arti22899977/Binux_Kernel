# Binux_Kernel

<p align="center">
  <img src="https://img.shields.io/badge/arch-x86__64-blue" alt="arch">
  <img src="https://img.shields.io/badge/lang-C%20%2B%20ASM-green" alt="lang">
  <img src="https://img.shields.io/badge/status-alpha-orange" alt="status">
  <img src="https://img.shields.io/badge/author-Arti%20(10%20y.o.)-9cf" alt="author">
</p>

---

## Русский

Binux_Kernel — это собственное ядро операционной системы, написанное с нуля на C и Assembly для архитектуры x86_64.

### Почему я это делаю
В 2026 году, в 10 лет, я решил попробовать сделать то же, что сделал Линус Торвальдс в 1991-м — написать своё ядро с нуля. Не потому что это легко, а потому что интересно узнать, как работает компьютер изнутри.

### Цель
Написать 15 000 строк чистого, модульного кода — как когда-то сделал Линус с ядром v0.01.

### Архитектура

binux-kernel/
├── src/
│   ├── boot/          — Multiboot2, переход в Long Mode (64-bit)
│   ├── arch/x86_64/   — io.h (порты ввода-вывода)
│   ├── drivers/       — VGA (текстовый режим), PS/2 клавиатура
│   ├── kernel/        — shell с командами
│   └── kernel.c       — точка входа kernel_main()
├── Makefile
├── linker.ld
└── README.md

### Сборка и запуск

# Зависимости
sudo apt install nasm gcc make xorriso grub-pc-bin qemu-system-x86

# Сборка
make

# Запуск в QEMU (не трогает твоё железо)
make run

### Команды shell
После загрузки появится приглашение binux@dev:~$. Доступные команды:

- help — список команд
- clear — очистить экран
- version — версия ядра
- echo [текст] — вывести текст

### Roadmap
- [x] Multiboot2 + Long Mode (x86_64)
- [x] VGA-вывод (синий фон, как фирменный стиль)
- [x] PS/2 клавиатура + shell
- [ ] GDT / IDT / прерывания
- [ ] Менеджер памяти (paging)
- [ ] Scheduler
- [ ] VFS + FAT32
- [ ] Формат пакетов .gf
- [ ] TUI-инсталлер .insstyle

### Автор
Написано Арти (10 лет) в 2026 году. Пингвин одобряет.

---

## English

Binux_Kernel is a custom operating system kernel written from scratch in C and Assembly for the x86_64 architecture.

### Why I'm doing this
In 2026, at 10 years old, I decided to try what Linus Torvalds did back in 1991 — write my own kernel from scratch. Not because it's easy, but because I want to understand how a computer really works from the inside.

### Goal
Write 15,000 lines of clean, modular code — just like Linus did with kernel v0.01.

### Architecture

binux-kernel/
├── src/
│   ├── boot/          — Multiboot2 header, Long Mode transition (64-bit)
│   ├── arch/x86_64/   — io.h (port I/O)
│   ├── drivers/       — VGA (text mode), PS/2 keyboard
│   ├── kernel/        — shell with commands
│   └── kernel.c       — entry point kernel_main()
├── Makefile
├── linker.ld
└── README.md

### Build & Run

# Dependencies
sudo apt install nasm gcc make xorriso grub-pc-bin qemu-system-x86

# Build
make

# Run in QEMU (safe, doesn't touch your hardware)
make run

### Shell commands
After boot you'll see binux@dev:~$. Available commands:

- help — list of commands
- clear — clear the screen
- version — kernel version
- echo [text] — print text

### Roadmap
- [x] Multiboot2 + Long Mode (x86_64)
- [x] VGA output (blue background — signature style)
- [x] PS/2 keyboard + shell
- [ ] GDT / IDT / interrupts
- [ ] Memory manager (paging)
- [ ] Scheduler
- [ ] VFS + FAT32
- [ ] Custom package format .gf
- [ ] TUI installer .insstyle

### Author
Written by Arti (10 years old) in 2026. The penguin approves.

---

<p align="center">
  <b>Binux_Kernel — built by a kid, inspired by a legend.</b><br>
  <i>Tux is watching. Keep coding.</i>
</p>
