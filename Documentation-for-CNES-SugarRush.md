# 📖 SugarRush Assembler v2.0 — Documentation

## Part 1 of 2 — English 🇬🇧

---

# 🍬 SugarRush Assembler v2.0 — Official Documentation

*A Heavy-Duty 6502 NES Compiler for Windows*

---

## 📑 Table of Contents

1. [Overview](#1-overview)
2. [Features](#2-features)
3. [Requirements & Building](#3-requirements--building)
4. [Usage](#4-usage)
5. [Project Files (.candy)](#5-project-files-candy)
6. [Syntax Reference](#6-syntax-reference)
7. [6502 Instruction Set](#7-6502-instruction-set)
8. [Addressing Modes](#8-addressing-modes)
9. [Expression Evaluator](#9-expression-evaluator)
10. [Conditional Assembly & Macros](#10-conditional-assembly--macros)
11. [Internal Architecture](#11-internal-architecture)
12. [iNES ROM Format](#12-ines-rom-format)
13. [Error Messages](#13-error-messages)
14. [Example Project](#14-example-project)

---

## 1. Overview

SugarRush v2.0 is a heavy-duty two-pass 6502 assembler written entirely in x86 assembly (FASM) for Windows. It consumes up to **120 MB of RAM** and can assemble up to **600 source files** into a single iNES ROM via a project file (`.candy`).

It takes `.asm` source files with NESASM-style syntax and produces an `.nes` ROM ready to run on emulators (FCEUX, Mesen, Nestopia) or on real NES hardware via flash carts.

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────┐
│  project.candy  │────▶│  SugarRush v2.0  │────▶│  game.nes   │
│  + 600 .asm     │     │  (120MB RAM)     │     │  (iNES ROM) │
└─────────────────┘     └──────────────────┘     └─────────────┘
```

**Pass 1:** Reads all source files, resolves labels, populates the hash table (up to 1,000,000 symbols), and computes instruction sizes.
**Pass 2:** Emits the final machine code into the output buffer.

---

## 2. Features

| Category | Feature |
|---|---|
| **Engine** | Two-pass assembler, 120 MB RAM allocation, DJB2 hash table (O(1) lookups) |
| **Projects** | `.candy` project files supporting up to 600 source files |
| **Instructions** | All 56 official 6502 instructions |
| **Addressing** | All 13 addressing modes |
| **iNES** | Directives: `.inesprg`, `.ineschr`, `.inesmir`, `.inesmap` |
| **Data** | `.db`/`.byte`, `.dw`/`.word`, `.ds`, `.ascii` |
| **Code** | `.org`, `.align`, `.bank` |
| **Files** | `.include`, `.incbin` |
| **Constants** | `=`, `equ`, `.define` |
| **RAM** | `.rsset` / `.rs` |
| **Expressions** | `+`, `-`, `*`, `/`, `%`, `<`, `>`, `&`, `\|`, `^`, `~`, `<<`, `>>` |
| **Literals** | Hex `$FF`, binary `%10101010`, decimal, ASCII `'A'` |
| **Comments** | `;` or `//` |
| **Case** | Case-insensitive mnemonics and labels |
| **Control** | `.if` / `.else` / `.endif`, `.rept` / `.endr` (up to 32 levels deep) |
| **Errors** | Descriptive messages with file name and line number |

---

## 3. Requirements & Building

The compiler is a 32-bit Windows PE console executable written in FASM.

**Requirements:**
- FASM (`fasm.exe`) — [flatassembler.net](https://flatassembler.net/)
- Windows (any 32/64-bit version via WOW64)
- `KERNEL32.DLL` (uses `VirtualAlloc`, `CreateFileA`, `ReadFile`, `WriteFile`, `CloseHandle`, `GetFileSize`, `GetFullPathNameA`, `ExitProcess`, `GetCommandLineA`, `GetStdHandle`)

**Building from source:**

```bash
fasm SugarRush.asm SugarRush.exe
```

---

## 4. Usage

### Single file mode

```bash
SugarRush myfile.asm
```

Produces `myfile.nes` in the same directory.

### Project mode

```bash
SugarRush project.candy
```

Reads the project file and assembles all `.asm` files referenced within it into a single ROM.

**Typical console output:**

```
SugarRush Assembler v2.0 - Heavy Duty NES Compiler
120MB RAM | 600 Files | A-Z Candy Architecture
Reading project: mygame.candy
Pass 1: Analyzing symbols...
4832 symbols defined
Pass 2: Generating code...
32768 bytes of PRG-ROM generated
Writing ROM: mygame.nes
Compilation successful!
```

---

## 5. Project Files (.candy)

Project files allow you to organize large games into many source modules (up to 600).

### Syntax

```candy
; mygame.candy
; Project configuration for SugarRush v2.0

; --- iNES header settings ---
inesprg = 2
ineschr = 1
inesmir = 1
inesmap = 0

; --- Source files (order matters!) ---
file = main.asm
file = constants.asm
file = ppu.asm
file = input.asm
file = player.asm
file = enemies.asm
file = levels/level1.asm
file = levels/level2.asm
file = audio/music.asm
file = audio/sfx.asm
```

### Rules

- Lines beginning with `;` or `//` are comments.
- Each line has the form `key = value`.
- Keys for source files: `file` or `archivo`
- Keys for iNES settings: `inesprg`, `ineschr`, `inesmir`, `inesmap`
- File paths are **relative to the location of the `.candy` file**.
- Files are assembled **in the order they appear** in the project file.
- Maximum: 600 files per project.

---

## 6. Syntax Reference

### 6.1 iNES Directives

Must appear before any code. They define the 16-byte iNES header.

| Directive | Description | Example |
|---|---|---|
| `.inesprg N` | PRG-ROM banks (16 KB each) | `.inesprg 2` |
| `.ineschr N` | CHR-ROM banks (8 KB each) | `.ineschr 1` |
| `.inesmir N` | Mirroring: `0`=horizontal, `1`=vertical | `.inesmir 1` |
| `.inesmap N` | Mapper number (`0`=NROM, `1`=MMC1, etc.) | `.inesmap 0` |

### 6.2 Code Directives

| Directive | Description | Example |
|---|---|---|
| `.org ADDR` | Sets the Program Counter | `.org $C000` |
| `.align N` | Pads with zeros to N-byte boundary | `.align 256` |
| `.bank N` | Selects the current PRG bank | `.bank 1` |

### 6.3 Data Directives

| Directive | Description | Example |
|---|---|---|
| `.db` / `.byte` | Emits bytes or ASCII strings | `.db $01, "HELLO", 0` |
| `.dw` / `.word` | Emits 16-bit words (little-endian) | `.dw NMI, RESET` |
| `.ds N [,fill]` | Reserves N bytes (optional fill value) | `.ds 8192, $00` |
| `.ascii "txt"` | Emits string without null terminator | `.ascii "GAME OVER"` |

### 6.4 Symbol Directives

| Directive | Description | Example |
|---|---|---|
| `NAME = VALUE` | Defines a constant | `PPU_CTRL = $2000` |
| `NAME equ VALUE` | Alternate constant definition | `SCREEN equ $2000` |
| `.define NAME VAL` | Constant (directive form) | `.define MAX_SPRITES 64` |
| `.rsset ADDR` | Sets base address for `.rs` | `.rsset $0300` |
| `.rs N` | Reserves N bytes in RAM | `.rs 1` |

### 6.5 File Directives

| Directive | Description | Example |
|---|---|---|
| `.include "file"` | Inserts another source file | `.include "macros.asm"` |
| `.incbin "file"` | Inserts a binary file | `.incbin "tiles.chr"` |

### 6.6 Labels

Labels **must** end with a colon `:`. They are resolved in pass 1.

```asm
RESET:              ; ✅ Correct
wait_vblank:        ; ✅ Correct
RESET               ; ❌ ERROR — missing ':'
```

Labels are case-insensitive and may contain letters, digits, `_`, and `@`.

---

## 7. 6502 Instruction Set

All 56 official instructions are supported. Supported addressing modes per instruction:

| Mnemonic | IMP | ACC | IMM | ZP | ZP,X | ZP,Y | ABS | ABS,X | ABS,Y | IND | (ZP,X) | (ZP),Y | REL |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ADC | | | ✅ | ✅ | ✅ | | ✅ | ✅ | ✅ | | ✅ | ✅ | |
| AND | | | ✅ | ✅ | ✅ | | ✅ | ✅ | ✅ | | ✅ | ✅ | |
| ASL | | ✅ | | ✅ | ✅ | | ✅ | ✅ | | | | | |
| BCC | | | | | | | | | | | | | ✅ |
| BCS | | | | | | | | | | | | | ✅ |
| BEQ | | | | | | | | | | | | | ✅ |
| BIT | | | | ✅ | | | ✅ | | | | | | |
| BMI | | | | | | | | | | | | | ✅ |
| BNE | | | | | | | | | | | | | ✅ |
| BPL | | | | | | | | | | | | | ✅ |
| BRK | ✅ | | | | | | | | | | | | |
| BVC | | | | | | | | | | | | | ✅ |
| BVS | | | | | | | | | | | | | ✅ |
| CLC | ✅ | | | | | | | | | | | | |
| CLD | ✅ | | | | | | | | | | | | |
| CLI | ✅ | | | | | | | | | | | | |
| CLV | ✅ | | | | | | | | | | | | |
| CMP | | | ✅ | ✅ | ✅ | | ✅ | ✅ | ✅ | | ✅ | ✅ | |
| CPX | | | ✅ | ✅ | | | ✅ | | | | | | |
| CPY | | | ✅ | ✅ | | | ✅ | | | | | | |
| DEC | | | | ✅ | ✅ | | ✅ | ✅ | | | | | |
| DEX | ✅ | | | | | | | | | | | | |
| DEY | ✅ | | | | | | | | | | | | |
| EOR | | | ✅ | ✅ | ✅ | | ✅ | ✅ | ✅ | | ✅ | ✅ | |
| INC | | | | ✅ | ✅ | | ✅ | ✅ | | | | | |
| INX | ✅ | | | | | | | | | | | | |
| INY | ✅ | | | | | | | | | | | | |
| JMP | | | | | | | ✅ | | | ✅ | | | |
| JSR | | | | | | | ✅ | | | | | | |
| LDA | | | ✅ | ✅ | ✅ | | ✅ | ✅ | ✅ | | ✅ | ✅ | |
| LDX | | | ✅ | ✅ | | ✅ | ✅ | | ✅ | | | | |
| LDY | | | ✅ | ✅ | ✅ | | ✅ | ✅ | | | | | |
| LSR | | ✅ | | ✅ | ✅ | | ✅ | ✅ | | | | | |
| NOP | ✅ | | | | | | | | | | | | |
| ORA | | | ✅ | ✅ | ✅ | | ✅ | ✅ | ✅ | | ✅ | ✅ | |
| PHA | ✅ | | | | | | | | | | | | |
| PHP | ✅ | | | | | | | | | | | | |
| PLA | ✅ | | | | | | | | | | | | |
| PLP | ✅ | | | | | | | | | | | | |
| ROL | | ✅ | | ✅ | ✅ | | ✅ | ✅ | | | | | |
| ROR | | ✅ | | ✅ | ✅ | | ✅ | ✅ | | | | | |
| RTI | ✅ | | | | | | | | | | | | |
| RTS | ✅ | | | | | | | | | | | | |
| SBC | | | ✅ | ✅ | ✅ | | ✅ | ✅ | ✅ | | ✅ | ✅ | |
| SEC | ✅ | | | | | | | | | | | | |
| SED | ✅ | | | | | | | | | | | | |
| SEI | ✅ | | | | | | | | | | | | |
| STA | | | | ✅ | ✅ | | ✅ | ✅ | ✅ | | ✅ | ✅ | |
| STX | | | | ✅ | | ✅ | ✅ | | | | | | |
| STY | | | | ✅ | ✅ | | ✅ | | | | | | |
| TAX | ✅ | | | | | | | | | | | | |
| TAY | ✅ | | | | | | | | | | | | |
| TSX | ✅ | | | | | | | | | | | | |
| TXA | ✅ | | | | | | | | | | | | |
| TXS | ✅ | | | | | | | | | | | | |
| TYA | ✅ | | | | | | | | | | | | |

---

## 8. Addressing Modes

| Mode | Syntax | Example | Size |
|---|---|---|---|
| Implied | `OPC` | `NOP` | 1 byte |
| Accumulator | `OPC A` | `ASL A` | 1 byte |
| Immediate | `OPC #val` | `LDA #$40` | 2 bytes |
| Zero Page | `OPC $xx` | `LDA $10` | 2 bytes |
| Zero Page,X | `OPC $xx,X` | `LDA $10,X` | 2 bytes |
| Zero Page,Y | `OPC $xx,Y` | `LDX $10,Y` | 2 bytes |
| Absolute | `OPC $xxxx` | `LDA $2000` | 3 bytes |
| Absolute,X | `OPC $xxxx,X` | `STA $0200,X` | 3 bytes |
| Absolute,Y | `OPC $xxxx,Y` | `LDA $8000,Y` | 3 bytes |
| Indirect | `JMP ($xxxx)` | `JMP ($FFFC)` | 3 bytes |
| (Indirect,X) | `OPC ($xx,X)` | `LDA ($10,X)` | 2 bytes |
| (Indirect),Y | `OPC ($xx),Y` | `STA ($10),Y` | 2 bytes |
| Relative | `Bxx label` | `BNE loop` | 2 bytes |

The assembler **automatically** selects the shortest valid addressing mode. For example, `LDA $10` uses Zero Page (2 bytes), while `LDA $2000` uses Absolute (3 bytes).

---

## 9. Expression Evaluator

SugarRush v2.0 features a full recursive-descent expression evaluator with operator precedence.

### Operators

| Operator | Meaning | Example |
|---|---|---|
| `+` | Addition | `$10 + 5` |
| `-` | Subtraction / Unary negation | `$FF - 1`, `-1` |
| `*` | Multiplication / Current PC | `4 * 256`, `* - $C000` |
| `/` | Division | `8192 / 256` |
| `%` | Modulo (remainder) | `10 % 3` → `1` |
| `<` | Low byte of expression | `<$1234` → `$34` |
| `>` | High byte of expression | `>$1234` → `$12` |
| `&` | Bitwise AND | `$FF & $0F` → `$0F` |
| `\|` | Bitwise OR | `$F0 \| $0F` → `$FF` |
| `^` | Bitwise XOR | `$FF ^ $AA` → `$55` |
| `~` | Bitwise NOT | `~$00` → `$FFFFFFFF` |
| `<<` | Bit shift left | `1 << 4` → `16` |
| `>>` | Bit shift right | `256 >> 4` → `16` |
| `( )` | Parentheses | `($2000 + $100)` |

### Literals

| Format | Example |
|---|---|
| Hexadecimal | `$FF`, `$C000` |
| Binary | `%10101010`, `%10010000` |
| Decimal | `42`, `8192` |
| ASCII character | `'A'` → `$41` |
| Symbol | `PPU_CTRL`, `RESET` |

### Precedence (highest to lowest)

1. `~`, unary `-`, `<`, `>`
2. `*`, `/`, `%`
3. `+`, `-`
4. `<<`, `>>`
5. `&`
6. `^`
7. `\|`

---

## 10. Conditional Assembly & Macros

### `.if` / `.else` / `.endif`

Allows conditional compilation. Nesting is supported.

```asm
.define DEBUG 1

.if DEBUG
    JSR Debug_PrintScore
    JSR Debug_PrintLives
.else
    ; Production build - no debug output
.endif
```

The expression after `.if` is evaluated. If non-zero, the block is assembled; if zero, it is skipped.

### `.rept` / `.endr`

Repeats a block of code N times. Up to 32 levels of nesting.

```asm
.rept 8
    STA $2007           ; writes 8 zeros (A=0 assumed)
.endr
```

```asm
.rept 4
    .rept 8
        .db $00
    .endr
.endr
```

---

## 11. Internal Architecture

SugarRush v2.0 allocates a **single 120 MB block** of RAM at startup using `VirtualAlloc` and partitions it into specialized pools. This design avoids heap fragmentation and allows extremely fast symbol lookups.

| Candy Pool | Size | Purpose |
|---|---|---|
| **Apple_Pool** | 20 MB | Concatenated source code from all 600 files |
| **Bonbon_Pool** | 16 MB | Output ROM buffer |
| **Caramel_Pool** | 64 MB | Symbol table (up to 1,000,000 entries) |
| **Donut_Pool** | 8 MB | Hash table (DJB2, 2M buckets, O(1) lookups) |
| **Eclair_Pool** | 10 MB | String pool for macros and literals |
| **Fudge_Pool** | 5 MB | AST, stacks, temporary buffers |
| **Gummy_Table** | 160 KB | File table (600 entries × 268 bytes) |
| **IceCream_Stack** | 64 B | `.if` nesting stack |
| **Jawbreaker_Stack** | 384 B | `.rept` nesting stack (32 levels × 12 bytes) |
| **KitKat_Buf** | 2 KB | Token buffer |
| **Lollipop_Buf** | 2 KB | Current line buffer |
| **Marshmallow_Buf** | 2 KB | Operand buffer |
| **Nougat_Buf** | 260 B | Path buffer |

The hash function is **DJB2** — a fast, well-distributed non-cryptographic hash used by many compilers.

---

## 12. iNES ROM Format

The output `.nes` file consists of a 16-byte header followed by PRG-ROM and (optionally) CHR-ROM banks.

```
Offset  Size  Description
------  ----  -----------
0000    16    iNES header ("NES" + $1A)
0010    PRG   PRG-ROM (inesprg × 16384 bytes)
...     CHR   CHR-ROM (ineschr × 8192 bytes)
```

**Header structure:**

| Byte | Field |
|---|---|
| 0-3 | Magic: `N E S $1A` |
| 4 | PRG-ROM banks (× 16 KB) |
| 5 | CHR-ROM banks (× 8 KB) |
| 6 | Flags 6 (mirroring, mapper low nibble, battery) |
| 7 | Flags 7 (mapper high nibble) |
| 8-15 | Reserved (zeros) |

---

## 13. Error Messages

Errors include the **file name** and **line number** of the offending source.

| Error | Cause |
|---|---|
| `Error: Invalid instruction on line N` | Unknown mnemonic or typo |
| `Error: Invalid addressing mode on line N` | Mode not supported for this instruction |
| `Error: Branch out of range on line N` | Relative jump exceeds ±127 bytes |
| `Error: Value out of range on line N` | Operand doesn't fit in mode (e.g., >255 for ZP) |
| `Error: Undefined symbol: NAME` | Symbol used but never defined |
| `Error: Symbol redefined: NAME` | Same label/constant defined twice |
| `Error: Cannot open file` | Source file not found |
| `Error: Out of memory` | VirtualAlloc failed (insufficient RAM) |

---

## 14. Example Project

### `mygame.candy`

```candy
; My NES Game - SugarRush Project
inesprg = 1
ineschr = 1
inesmir = 1
inesmap = 0

file = constants.asm
file = main.asm
```

### `constants.asm`

```asm
; Hardware registers
PPU_CTRL    = $2000
PPU_MASK    = $2001
PPU_STATUS  = $2002
PPU_DATA    = $2007

; RAM variables
score       = $0300
lives       = $0301
```

### `main.asm`

```asm
.define DEBUG 0

.org $C000

RESET:
    SEI
    CLD
    LDX #$FF
    TXS

    ; Wait for first vblank
    BIT PPU_STATUS
    BPL *-3

    ; Clear RAM
    LDA #$00
    LDX #$00
.clear:
    STA $0000,X
    STA $0100,X
    STA $0200,X
    STA $0300,X
    INX
    BNE .clear

    .if DEBUG
        JSR debug_init
    .endif

    ; Enable NMI, background on
    LDA #%10001000
    STA PPU_CTRL
    LDA #%00001010
    STA PPU_MASK

.forever:
    JMP .forever

NMI:
    RTI

IRQ:
    RTI

; Vectors at end of PRG
.org $FFFA
    .dw NMI
    .dw RESET
    .dw IRQ
```

Build with:

```bash
SugarRush mygame.candy
```

---

**🍬 SugarRush Assembler v2.0 — End of English Documentation**

---

---

# 📖 SugarRush Assembler v2.0 — Documentación

## Parte 2 de 2 — Español 🇪🇸

---

# 🍬 SugarRush Assembler v2.0 — Documentación Oficial

*Un Compilador NES 6502 de Alto Rendimiento para Windows*

---

## 📑 Tabla de Contenidos

1. [Resumen](#1-resumen)
2. [Características](#2-características)
3. [Requisitos y Compilación](#3-requisitos-y-compilación)
4. [Uso](#4-uso)
5. [Archivos de Proyecto (.candy)](#5-archivos-de-proyecto-candy)
6. [Referencia de Sintaxis](#6-referencia-de-sintaxis)
7. [Juego de Instrucciones 6502](#7-juego-de-instrucciones-6502)
8. [Modos de Direccionamiento](#8-modos-de-direccionamiento)
9. [Evaluador de Expresiones](#9-evaluador-de-expresiones)
10. [Ensamblado Condicional y Macros](#10-ensamblado-condicional-y-macros)
11. [Arquitectura Interna](#11-arquitectura-interna)
12. [Formato de ROM iNES](#12-formato-de-rom-ines)
13. [Mensajes de Error](#13-mensajes-de-error)
14. [Proyecto de Ejemplo](#14-proyecto-de-ejemplo)

---

## 1. Resumen

SugarRush v2.0 es un ensamblador 6502 de dos pasadas y alto rendimiento, escrito completamente en ensamblador x86 (FASM) para Windows. Consume hasta **120 MB de RAM** y puede ensamblar hasta **600 archivos fuente** en una sola ROM iNES mediante un archivo de proyecto (`.candy`).

Toma archivos fuente `.asm` con sintaxis estilo NESASM y produce una ROM `.nes` lista para ejecutarse en emuladores (FCEUX, Mesen, Nestopia) o en hardware real de NES mediante carts flash.

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────┐
│  proyecto.candy │────▶│  SugarRush v2.0  │────▶│  juego.nes  │
│  + 600 .asm     │     │  (120MB RAM)     │     │  (ROM iNES) │
└─────────────────┘     └──────────────────┘     └─────────────┘
```

**Pasada 1:** Lee todos los archivos fuente, resuelve etiquetas, llena la tabla hash (hasta 1,000,000 símbolos) y calcula los tamaños de las instrucciones.
**Pasada 2:** Emite el código máquina final al buffer de salida.

---

## 2. Características

| Categoría | Característica |
|---|---|
| **Motor** | Ensamblador de dos pasadas, 120 MB de RAM, tabla hash DJB2 (búsquedas O(1)) |
| **Proyectos** | Archivos `.candy` soportando hasta 600 archivos fuente |
| **Instrucciones** | Las 56 instrucciones oficiales del 6502 |
| **Direccionamiento** | Los 13 modos de direccionamiento |
| **iNES** | Directivas: `.inesprg`, `.ineschr`, `.inesmir`, `.inesmap` |
| **Datos** | `.db`/`.byte`, `.dw`/`.word`, `.ds`, `.ascii` |
| **Código** | `.org`, `.align`, `.bank` |
| **Archivos** | `.include`, `.incbin` |
| **Constantes** | `=`, `equ`, `.define` |
| **RAM** | `.rsset` / `.rs` |
| **Expresiones** | `+`, `-`, `*`, `/`, `%`, `<`, `>`, `&`, `\|`, `^`, `~`, `<<`, `>>` |
| **Literales** | Hex `$FF`, binario `%10101010`, decimal, ASCII `'A'` |
| **Comentarios** | `;` o `//` |
| **Mayúsculas** | Mnemónicos y etiquetas sin distinción |
| **Control** | `.if` / `.else` / `.endif`, `.rept` / `.endr` (hasta 32 niveles) |
| **Errores** | Mensajes descriptivos con archivo y número de línea |

---

## 3. Requisitos y Compilación

El compilador es un ejecutable PE de consola de 32 bits para Windows, escrito en FASM.

**Requisitos:**
- FASM (`fasm.exe`) — [flatassembler.net](https://flatassembler.net/)
- Windows (cualquier versión de 32/64 bits vía WOW64)
- `KERNEL32.DLL` (usa `VirtualAlloc`, `CreateFileA`, `ReadFile`, `WriteFile`, `CloseHandle`, `GetFileSize`, `GetFullPathNameA`, `ExitProcess`, `GetCommandLineA`, `GetStdHandle`)

**Compilación desde el código fuente:**

```bash
fasm SugarRush.asm SugarRush.exe
```

---

## 4. Uso

### Modo de archivo único

```bash
SugarRush miarchivo.asm
```

Produce `miarchivo.nes` en el mismo directorio.

### Modo de proyecto

```bash
SugarRush proyecto.candy
```

Lee el archivo de proyecto y ensabla todos los archivos `.asm` referenciados en una sola ROM.

**Salida típica de consola:**

```
SugarRush Assembler v2.0 - Heavy Duty NES Compiler
120MB RAM | 600 Files | A-Z Candy Architecture
Reading project: mijuengo.candy
Pass 1: Analyzing symbols...
4832 symbols defined
Pass 2: Generating code...
32768 bytes of PRG-ROM generated
Writing ROM: mijuengo.nes
Compilation successful!
```

---

## 5. Archivos de Proyecto (.candy)

Los archivos de proyecto te permiten organizar juegos grandes en muchos módulos fuente (hasta 600).

### Sintaxis

```candy
; mijuengo.candy
; Configuración del proyecto para SugarRush v2.0

; --- Configuración de cabecera iNES ---
inesprg = 2
ineschr = 1
inesmir = 1
inesmap = 0

; --- Archivos fuente (¡el orden importa!) ---
archivo = principal.asm
archivo = constantes.asm
archivo = ppu.asm
archivo = entrada.asm
archivo = jugador.asm
archivo = enemigos.asm
archivo = niveles/nivel1.asm
archivo = niveles/nivel2.asm
archivo = audio/musica.asm
archivo = audio/efectos.asm
```

### Reglas

- Las líneas que comienzan con `;` o `//` son comentarios.
- Cada línea tiene la forma `clave = valor`.
- Claves para archivos fuente: `archivo` o `file`
- Claves para configuración iNES: `inesprg`, `ineschr`, `inesmir`, `inesmap`
- Las rutas son **relativas a la ubicación del archivo `.candy`**.
- Los archivos se ensamblan **en el orden en que aparecen** en el proyecto.
- Máximo: 600 archivos por proyecto.

---

## 6. Referencia de Sintaxis

### 6.1 Directivas iNES

Deben aparecer antes de cualquier código. Definen la cabecera iNES de 16 bytes.

| Directiva | Descripción | Ejemplo |
|---|---|---|
| `.inesprg N` | Bancos PRG-ROM (16 KB c/u) | `.inesprg 2` |
| `.ineschr N` | Bancos CHR-ROM (8 KB c/u) | `.ineschr 1` |
| `.inesmir N` | Mirroring: `0`=horizontal, `1`=vertical | `.inesmir 1` |
| `.inesmap N` | Número de mapper (`0`=NROM, `1`=MMC1, etc.) | `.inesmap 0` |

### 6.2 Directivas de Código

| Directiva | Descripción | Ejemplo |
|---|---|---|
| `.org ADDR` | Fija el contador de programa (PC) | `.org $C000` |
| `.align N` | Rellena con ceros hasta alineación de N bytes | `.align 256` |
| `.bank N` | Selecciona el banco PRG actual | `.bank 1` |

### 6.3 Directivas de Datos

| Directiva | Descripción | Ejemplo |
|---|---|---|
| `.db` / `.byte` | Emite bytes o strings ASCII | `.db $01, "HOLA", 0` |
| `.dw` / `.word` | Emite words de 16 bits (little-endian) | `.dw NMI, RESET` |
| `.ds N [,fill]` | Reserva N bytes (valor de relleno opcional) | `.ds 8192, $00` |
| `.ascii "txt"` | Emite string sin terminador nulo | `.ascii "FIN DEL JUEGO"` |

### 6.4 Directivas de Símbolos

| Directiva | Descripción | Ejemplo |
|---|---|---|
| `NOMBRE = VALOR` | Define una constante | `PPU_CTRL = $2000` |
| `NOMBRE equ VALOR` | Definición alternativa de constante | `PANTALLA equ $2000` |
| `.define NOMBRE VAL` | Constante (forma de directiva) | `.define MAX_SPRITES 64` |
| `.rsset ADDR` | Fija dirección base para `.rs` | `.rsset $0300` |
| `.rs N` | Reserva N bytes en RAM | `.rs 1` |

### 6.5 Directivas de Archivo

| Directiva | Descripción | Ejemplo |
|---|---|---|
| `.include "archivo"` | Inserta otro archivo fuente | `.include "macros.asm"` |
| `.incbin "archivo"` | Inserta un archivo binario | `.incbin "tiles.chr"` |

### 6.6 Etiquetas

Las etiquetas **deben** terminar con dos puntos `:`. Se resuelven en la pasada 1.

```asm
RESET:              ; ✅ Correcto
esperar_vblank:     ; ✅ Correcto
RESET               ; ❌ ERROR — falta ':'
```

Las etiquetas no distinguen mayúsculas/minúsculas y pueden contener letras, dígitos, `_` y `@`.

---

## 7. Juego de Instrucciones 6502

Se soportan las 56 instrucciones oficiales. Modos de direccionamiento soportados por instrucción:

| Mnemónico | IMP | ACC | IMM | ZP | ZP,X | ZP,Y | ABS | ABS,X | ABS,Y | IND | (ZP,X) | (ZP),Y | REL |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ADC | | | ✅ | ✅ | ✅ | | ✅ | ✅ | ✅ | | ✅ | ✅ | |
| AND | | | ✅ | ✅ | ✅ | | ✅ | ✅ | ✅ | | ✅ | ✅ | |
| ASL | | ✅ | | ✅ | ✅ | | ✅ | ✅ | | | | | |
| BCC | | | | | | | | | | | | | ✅ |
| BCS | | | | | | | | | | | | | ✅ |
| BEQ | | | | | | | | | | | | | ✅ |
| BIT | | | | ✅ | | | ✅ | | | | | | |
| BMI | | | | | | | | | | | | | ✅ |
| BNE | | | | | | | | | | | | | ✅ |
| BPL | | | | | | | | | | | | | ✅ |
| BRK | ✅ | | | | | | | | | | | | |
| BVC | | | | | | | | | | | | | ✅ |
| BVS | | | | | | | | | | | | | ✅ |
| CLC | ✅ | | | | | | | | | | | | |
| CLD | ✅ | | | | | | | | | | | | |
| CLI | ✅ | | | | | | | | | | | | |
| CLV | ✅ | | | | | | | | | | | | |
| CMP | | | ✅ | ✅ | ✅ | | ✅ | ✅ | ✅ | | ✅ | ✅ | |
| CPX | | | ✅ | ✅ | | | ✅ | | | | | | |
| CPY | | | ✅ | ✅ | | | ✅ | | | | | | |
| DEC | | | | ✅ | ✅ | | ✅ | ✅ | | | | | |
| DEX | ✅ | | | | | | | | | | | | |
| DEY | ✅ | | | | | | | | | | | | |
| EOR | | | ✅ | ✅ | ✅ | | ✅ | ✅ | ✅ | | ✅ | ✅ | |
| INC | | | | ✅ | ✅ | | ✅ | ✅ | | | | | |
| INX | ✅ | | | | | | | | | | | | |
| INY | ✅ | | | | | | | | | | | | |
| JMP | | | | | | | ✅ | | | ✅ | | | |
| JSR | | | | | | | ✅ | | | | | | |
| LDA | | | ✅ | ✅ | ✅ | | ✅ | ✅ | ✅ | | ✅ | ✅ | |
| LDX | | | ✅ | ✅ | | ✅ | ✅ | | ✅ | | | | |
| LDY | | | ✅ | ✅ | ✅ | | ✅ | ✅ | | | | | |
| LSR | | ✅ | | ✅ | ✅ | | ✅ | ✅ | | | | | |
| NOP | ✅ | | | | | | | | | | | | |
| ORA | | | ✅ | ✅ | ✅ | | ✅ | ✅ | ✅ | | ✅ | ✅ | |
| PHA | ✅ | | | | | | | | | | | | |
| PHP | ✅ | | | | | | | | | | | | |
| PLA | ✅ | | | | | | | | | | | | |
| PLP | ✅ | | | | | | | | | | | | |
| ROL | | ✅ | | ✅ | ✅ | | ✅ | ✅ | | | | | |
| ROR | | ✅ | | ✅ | ✅ | | ✅ | ✅ | | | | | |
| RTI | ✅ | | | | | | | | | | | | |
| RTS | ✅ | | | | | | | | | | | | |
| SBC | | | ✅ | ✅ | ✅ | | ✅ | ✅ | ✅ | | ✅ | ✅ | |
| SEC | ✅ | | | | | | | | | | | | |
| SED | ✅ | | | | | | | | | | | | |
| SEI | ✅ | | | | | | | | | | | | |
| STA | | | | ✅ | ✅ | | ✅ | ✅ | ✅ | | ✅ | ✅ | |
| STX | | | | ✅ | | ✅ | ✅ | | | | | | |
| STY | | | | ✅ | ✅ | | ✅ | | | | | | |
| TAX | ✅ | | | | | | | | | | | | |
| TAY | ✅ | | | | | | | | | | | | |
| TSX | ✅ | | | | | | | | | | | | |
| TXA | ✅ | | | | | | | | | | | | |
| TXS | ✅ | | | | | | | | | | | | |
| TYA | ✅ | | | | | | | | | | | | |

---

## 8. Modos de Direccionamiento

| Modo | Sintaxis | Ejemplo | Tamaño |
|---|---|---|---|
| Implícito | `OPC` | `NOP` | 1 byte |
| Acumulador | `OPC A` | `ASL A` | 1 byte |
| Inmediato | `OPC #val` | `LDA #$40` | 2 bytes |
| Página Cero | `OPC $xx` | `LDA $10` | 2 bytes |
| Página Cero,X | `OPC $xx,X` | `LDA $10,X` | 2 bytes |
| Página Cero,Y | `OPC $xx,Y` | `LDX $10,Y` | 2 bytes |
| Absoluto | `OPC $xxxx` | `LDA $2000` | 3 bytes |
| Absoluto,X | `OPC $xxxx,X` | `STA $0200,X` | 3 bytes |
| Absoluto,Y | `OPC $xxxx,Y` | `LDA $8000,Y` | 3 bytes |
| Indirecto | `JMP ($xxxx)` | `JMP ($FFFC)` | 3 bytes |
| (Indirecto,X) | `OPC ($xx,X)` | `LDA ($10,X)` | 2 bytes |
| (Indirecto),Y | `OPC ($xx),Y` | `STA ($10),Y` | 2 bytes |
| Relativo | `Bxx etiqueta` | `BNE bucle` | 2 bytes |

El ensamblador **selecciona automáticamente** el modo de direccionamiento válido más corto. Por ejemplo, `LDA $10` usa Página Cero (2 bytes), mientras que `LDA $2000` usa Absoluto (3 bytes).

---

## 9. Evaluador de Expresiones

SugarRush v2.0 incluye un evaluador de expresiones recursivo descendente completo con precedencia de operadores.

### Operadores

| Operador | Significado | Ejemplo |
|---|---|---|
| `+` | Suma | `$10 + 5` |
| `-` | Resta / Negación unaria | `$FF - 1`, `-1` |
| `*` | Multiplicación / PC actual | `4 * 256`, `* - $C000` |
| `/` | División | `8192 / 256` |
| `%` | Módulo (resto) | `10 % 3` → `1` |
| `<` | Byte bajo de la expresión | `<$1234` → `$34` |
| `>` | Byte alto de la expresión | `>$1234` → `$12` |
| `&` | AND bit a bit | `$FF & $0F` → `$0F` |
| `\|` | OR bit a bit | `$F0 \| $0F` → `$FF` |
| `^` | XOR bit a bit | `$FF ^ $AA` → `$55` |
| `~` | NOT bit a bit | `~$00` → `$FFFFFFFF` |
| `<<` | Desplazamiento a la izquierda | `1 << 4` → `16` |
| `>>` | Desplazamiento a la derecha | `256 >> 4` → `16` |
| `( )` | Paréntesis | `($2000 + $100)` |

### Literales

| Formato | Ejemplo |
|---|---|
| Hexadecimal | `$FF`, `$C000` |
| Binario | `%10101010`, `%10010000` |
| Decimal | `42`, `8192` |
| Carácter ASCII | `'A'` → `$41` |
| Símbolo | `PPU_CTRL`, `RESET` |

### Precedencia (de mayor a menor)

1. `~`, `-` unario, `<`, `>`
2. `*`, `/`, `%`
3. `+`, `-`
4. `<<`, `>>`
5. `&`
6. `^`
7. `\|`

---

## 10. Ensamblado Condicional y Macros

### `.if` / `.else` / `.endif`

Permite el ensamblado condicional. Se soporta el anidamiento.

```asm
.define DEBUG 1

.if DEBUG
    JSR Debug_ImprimirPuntaje
    JSR Debug_ImprimirVidas
.else
    ; Versión de producción - sin salida de depuración
.endif
```

La expresión después de `.if` se evalúa. Si es distinta de cero, el bloque se ensambla; si es cero, se omite.

### `.rept` / `.endr`

Repite un bloque de código N veces. Hasta 32 niveles de anidamiento.

```asm
.rept 8
    STA $2007           ; escribe 8 ceros (asumiendo A=0)
.endr
```

```asm
.rept 4
    .rept 8
        .db $00
    .endr
.endr
```

---

## 11. Arquitectura Interna

SugarRush v2.0 asigna un **único bloque de 120 MB** de RAM al inicio usando `VirtualAlloc` y lo particiona en pools especializados. Este diseño evita la fragmentación del heap y permite búsquedas de símbolos extremadamente rápidas.

| Pool Candy | Tamaño | Propósito |
|---|---|---|
| **Apple_Pool** | 20 MB | Código fuente concatenado de los 600 archivos |
| **Bonbon_Pool** | 16 MB | Buffer de ROM de salida |
| **Caramel_Pool** | 64 MB | Tabla de símbolos (hasta 1,000,000 entradas) |
| **Donut_Pool** | 8 MB | Tabla hash (DJB2, 2M cubetas, búsquedas O(1)) |
| **Eclair_Pool** | 10 MB | Pool de strings para macros y literales |
| **Fudge_Pool** | 5 MB | AST, pilas, buffers temporales |
| **Gummy_Table** | 160 KB | Tabla de archivos (600 entradas × 268 bytes) |
| **IceCream_Stack** | 64 B | Pila de anidamiento de `.if` |
| **Jawbreaker_Stack** | 384 B | Pila de anidamiento de `.rept` (32 niveles × 12 bytes) |
| **KitKat_Buf** | 2 KB | Buffer de tokens |
| **Lollipop_Buf** | 2 KB | Buffer de línea actual |
| **Marshmallow_Buf** | 2 KB | Buffer de operandos |
| **Nougat_Buf** | 260 B | Buffer de rutas |

La función hash es **DJB2** — un hash no criptográfico rápido y bien distribuido usado por muchos compiladores.

---

## 12. Formato de ROM iNES

El archivo `.nes` de salida consta de una cabecera de 16 bytes seguida de bancos PRG-ROM y (opcionalmente) CHR-ROM.

```
Offset  Tamaño  Descripción
------  ------  -----------
0000    16      Cabecera iNES ("NES" + $1A)
0010    PRG     PRG-ROM (inesprg × 16384 bytes)
...     CHR     CHR-ROM (ineschr × 8192 bytes)
```

**Estructura de la cabecera:**

| Byte | Campo |
|---|---|
| 0-3 | Magia: `N E S $1A` |
| 4 | Bancos PRG-ROM (× 16 KB) |
| 5 | Bancos CHR-ROM (× 8 KB) |
| 6 | Flags 6 (mirroring, nibble bajo del mapper, batería) |
| 7 | Flags 7 (nibble alto del mapper) |
| 8-15 | Reservado (ceros) |

---

## 13. Mensajes de Error

Los errores incluyen el **nombre del archivo** y el **número de línea** del código problemático.

| Error | Causa |
|---|---|
| `Error: Instrucción inválida en línea N` | Mnemónico desconocido o error de tipeo |
| `Error: Modo de direccionamiento inválido en línea N` | Modo no soportado para esta instrucción |
| `Error: Salto fuera de rango en línea N` | Salto relativo excede ±127 bytes |
| `Error: Valor fuera de rango en línea N` | El operando no cabe en el modo (ej: >255 para ZP) |
| `Error: Símbolo no definido: NOMBRE` | Símbolo usado pero nunca definido |
| `Error: Símbolo redefinido: NOMBRE` | Misma etiqueta/constante definida dos veces |
| `Error: No se puede abrir el archivo` | Archivo fuente no encontrado |
| `Error: Memoria insuficiente` | Falló VirtualAlloc (RAM insuficiente) |

---

## 14. Proyecto de Ejemplo

### `mijuego.candy`

```candy
; Mi Juego NES - Proyecto SugarRush
inesprg = 1
ineschr = 1
inesmir = 1
inesmap = 0

archivo = constantes.asm
archivo = principal.asm
```

### `constantes.asm`

```asm
; Registros de hardware
PPU_CTRL    = $2000
PPU_MASK    = $2001
PPU_STATUS  = $2002
PPU_DATA    = $2007

; Variables en RAM
puntaje     = $0300
vidas       = $0301
```

### `principal.asm`

```asm
.define DEBUG 0

.org $C000

RESET:
    SEI
    CLD
    LDX #$FF
    TXS

    ; Esperar primer vblank
    BIT PPU_STATUS
    BPL *-3

    ; Limpiar RAM
    LDA #$00
    LDX #$00
.limpiar:
    STA $0000,X
    STA $0100,X
    STA $0200,X
    STA $0300,X
    INX
    BNE .limpiar

    .if DEBUG
        JSR debug_inicializar
    .endif

    ; Habilitar NMI, fondo activado
    LDA #%10001000
    STA PPU_CTRL
    LDA #%00001010
    STA PPU_MASK

.siempre:
    JMP .siempre

NMI:
    RTI

IRQ:
    RTI

; Vectores al final del PRG
.org $FFFA
    .dw NMI
    .dw RESET
    .dw IRQ
```

Compilar con:

```bash
SugarRush mijuego.candy
```

---

**🍬 SugarRush Assembler v2.0 — Fin de la Documentación en Español**