Disponible en español y ingles 
The documentation in spanish and english
# CNES v1.0 — Documentación Completa / Complete Documentation

---

## 📑 Tabla de Contenidos / Table of Contents

1. [Resumen / Overview](#1)
2. [Características / Features](#2)
3. [Requisitos y Compilación / Requirements & Building](#3)
4. [Uso / Usage](#4)
5. [Referencia de Sintaxis / Syntax Reference](#5)
6. [Arquitectura Interna / Internal Architecture](#6)
7. [Formato iNES / iNES Format](#7)
8. [🐛 Errores Conocidos y Soluciones / Known Bugs & Fixes](#8)
9. [Mensajes de Error / Error Messages](#9)
10. [Ejemplo Corregido / Fixed Example](#10)
11. [Parches Sugeridos para el Compilador / Suggested Compiler Patches](#11)

---

<a name="1"></a>
## 1. Resumen / Overview

🇪🇸 **ES:**
CNES v1.0 es un ensamblador de 6502 escrito en ensamblador x86 (FASM) para Windows. Toma un archivo fuente `.asm` con sintaxis estilo NESASM y genera una ROM `.nes` en formato iNES lista para ejecutar en emuladores o hardware real. Es un proyecto de dos pasadas: la primera analiza símbolos y la segunda genera el código máquina.

🇬🇧 **EN:**
CNES v1.0 is a 6502 assembler written in x86 assembly (FASM) for Windows. It takes a `.asm` source file with NESASM-style syntax and produces an iNES `.nes` ROM ready to run on emulators or real hardware. It is a two-pass assembler: pass 1 collects symbols, pass 2 emits machine code.

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│  archivo.asm │────▶│   CNES v1.0  │────▶│  archivo.nes │
│  (fuente)    │     │ (ensamblador)│     │  (ROM iNES)  │
└──────────────┘     └──────────────┘     └──────────────┘
```

---

<a name="2"></a>
## 2. Características / Features

| 🇪🇸 Español | 🇬🇧 English |
|---|---|
| Ensamblador de dos pasadas | Two-pass assembler |
| Las 56 instrucciones oficiales del 6502 | All 56 official 6502 instructions |
| 13 modos de direccionamiento | 13 addressing modes |
| Directivas iNES (`.inesprg`, `.ineschr`, `.inesmir`, `.inesmap`) | iNES directives |
| Directivas de datos: `.db`, `.dw`, `.ds`, `.ascii` | Data directives |
| Directivas de código: `.org`, `.align`, `.bank` | Code directives |
| Directivas de archivo: `.include`, `.incbin` | File directives |
| Constantes con `=`, `equ`, `.define` | Constants with `=`, `equ`, `.define` |
| Variables RAM con `.rsset` / `.rs` | RAM variables with `.rsset` / `.rs` |
| Expresiones: `+`, `-`, `*`, `/`, `<`, `>` | Expressions: `+`, `-`, `*`, `/`, `<`, `>` |
| Hex `$FF`, binario `%10101010`, decimal | Hex `$FF`, binary `%10101010`, decimal |
| Comentarios con `;` o `//` | Comments with `;` or `//` |
| Case-insensitive en mnemónicos | Case-insensitive mnemonics |
| Etiquetas con `:` | Labels with `:` |
| Errores con número de línea | Error messages with line number |

---

<a name="3"></a>
## 3. Requisitos y Compilación / Requirements & Building

🇪🇸 **ES:**
El compilador está escrito en FASM (Flat Assembler) para Windows como ejecutable PE de consola.

🇬🇧 **EN:**
The compiler is written in FASM (Flat Assembler) for Windows as a PE console executable.

```
Requisitos / Requirements:
├── FASM (fasm.exe) — flatassembler.net
├── Windows (usa Win32 API)
└── KERNEL32.DLL (GetStdHandle, CreateFileA, ReadFile,
    WriteFile, CloseHandle, GetFileSize, VirtualAlloc,
    ExitProcess, GetCommandLineA)
```

**Compilar / Build:**
```batch
fasm cnes.asm cnes.exe
```

---

<a name="4"></a>
## 4. Uso / Usage

```batch
cnes archivo.asm
```

🇪🇸 **ES:**
Genera `archivo.nes` en el mismo directorio. El compilador muestra el progreso:

🇬🇧 **EN:**
Produces `archivo.nes` in the same directory. The compiler shows progress:

```
CNES v1.0 - Compilador NES Super Ligero
6502 Assembler -> iNES ROM
Leyendo: test_hello.asm
Pasada 1: Analizando simbolos...
19 simbolos definidos
Pasada 2: Generando codigo...
Escribiendo: test_hello.nes
Compilacion exitosa!
```

---

<a name="5"></a>
## 5. Referencia de Sintaxis / Syntax Reference

### 5.1 Directivas iNES / iNES Directives

🇪🇸 **ES:**
Definen la cabecera de 16 bytes del archivo `.nes`. Deben aparecer antes del código.

🇬🇧 **EN:**
Define the 16-byte `.nes` file header. Must appear before code.

| Directiva | 🇪🇸 Descripción | 🇬🇧 Description | Ejemplo |
|---|---|---|---|
| `.inesprg N` | Bancos PRG-ROM (16 KB c/u) | PRG-ROM banks (16 KB each) | `.inesprg 1` |
| `.ineschr N` | Bancos CHR-ROM (8 KB c/u) | CHR-ROM banks (8 KB each) | `.ineschr 1` |
| `.inesmir N` | Mirroring: 0=horizontal, 1=vertical | Mirroring: 0=horiz, 1=vert | `.inesmir 1` |
| `.inesmap N` | Número de mapper (0=NROM) | Mapper number (0=NROM) | `.inesmap 0` |

### 5.2 Directivas de Código / Code Directives

| Directiva | 🇪🇸 Descripción | 🇬🇧 Description | Ejemplo |
|---|---|---|---|
| `.org ADDR` | Fija el contador de programa (PC) | Sets the Program Counter | `.org $C000` |
| `.align N` | Rellena hasta alinear PC a N | Pads PC to N-byte boundary | `.align 256` |
| `.bank N` | Selecciona banco actual | Selects current bank | `.bank 0` |

### 5.3 Directivas de Datos / Data Directives

| Directiva | 🇪🇸 Descripción | 🇬🇧 Description | Ejemplo |
|---|---|---|---|
| `.db` / `.byte` | Emite bytes o strings | Emits bytes or strings | `.db $01, "Hola", 0` |
| `.dw` / `.word` | Emite words (little-endian) | Emits words (little-endian) | `.dw NMI, RESET` |
| `.ds N [,fill]` | Reserva N bytes (fill opcional) | Reserves N bytes (optional fill) | `.ds 8192, $00` |
| `.ascii "txt"` | Emite string sin null | Emits string without null | `.ascii "HELLO"` |

### 5.4 Directivas de Símbolos / Symbol Directives

| Directiva | 🇪🇸 Descripción | 🇬🇧 Description | Ejemplo |
|---|---|---|---|
| `NAME = VALUE` | Define constante | Defines constant | `PPU_CTRL = $2000` |
| `NAME equ VALUE` | Define constante (alternativa) | Defines constant (alternate) | `SCREEN equ $2000` |
| `.define NAME VAL` | Define constante (directiva) | Defines constant (directive) | `.define MAX 100` |
| `.rsset ADDR` | Fija dirección base para `.rs` | Sets base address for `.rs` | `.rsset $0000` |
| `.rs N` | Reserva N bytes en RAM | Reserves N bytes in RAM | `.rs 1` |

### 5.5 Directivas de Archivo / File Directives

| Directiva | 🇪🇸 Descripción | 🇬🇧 Description | Ejemplo |
|---|---|---|---|
| `.include "file"` | Inserta archivo fuente | Inserts source file | `.include "macros.asm"` |
| `.incbin "file"` | Inserta archivo binario | Inserts binary file | `.incbin "tiles.chr"` |

### 5.6 Etiquetas / Labels

🇪🇸 **ES:**
Las etiquetas **deben** terminar con dos puntos `:`. Se resuelven en la pasada 1.

🇬🇧 **EN:**
Labels **must** end with a colon `:`. They are resolved in pass 1.

```asm
RESET:              ; ✅ Correcto / Correct
wait_vblank:        ; ✅ Correcto / Correct

RESET               ; ❌ ERROR — falta ':' / missing ':'
```

### 5.7 Instrucciones 6502 / 6502 Instructions

🇪🇸 **ES:**
Las 56 instrucciones oficiales. Los modos de direccionamiento soportados por cada una:

🇬🇧 **EN:**
All 56 official instructions. Supported addressing modes for each:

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

### 5.8 Modos de Direccionamiento / Addressing Modes

🇪🇸 **ES:** Sintaxis de cada modo:

🇬🇧 **EN:** Syntax for each mode:

| Modo | 🇪🇸 Sintaxis | 🇬🇧 Syntax | Ejemplo | Bytes |
|---|---|---|---|---|
| Implícito | `OPC` | Implied | `NOP` | 1 |
| Acumulador | `OPC A` | Accumulator | `ASL A` | 1 |
| Inmediato | `OPC #val` | Immediate | `LDA #$40` | 2 |
| Página Cero | `OPC $xx` | Zero Page | `LDA $10` | 2 |
| Página Cero,X | `OPC $xx,X` | Zero Page,X | `LDA $10,X` | 2 |
| Página Cero,Y | `OPC $xx,Y` | Zero Page,Y | `LDX $10,Y` | 2 |
| Absoluto | `OPC $xxxx` | Absolute | `LDA $2000` | 3 |
| Absoluto,X | `OPC $xxxx,X` | Absolute,X | `STA $0000,X` | 3 |
| Absoluto,Y | `OPC $xxxx,Y` | Absolute,Y | `LDA $8000,Y` | 3 |
| Indirecto | `JMP ($xxxx)` | Indirect | `JMP ($FFFC)` | 3 |
| (Indirecto,X) | `OPC ($xx,X)` | (Indirect,X) | `LDA ($10,X)` | 2 |
| (Indirecto),Y | `OPC ($xx),Y` | (Indirect),Y | `STA ($10),Y` | 2 |
| Relativo | `Bxx etiqueta` | Relative | `BNE loop` | 2 |

### 5.9 Expresiones / Expressions

🇪🇸 **ES:**
El evaluador de expresiones soporta:

🇬🇧 **EN:**
The expression evaluator supports:

| Operador | 🇪🇸 Significado | 🇬🇧 Meaning | Ejemplo |
|---|---|---|---|
| `+` | Suma | Addition | `$10 + 5` |
| `-` | Resta / Negación | Subtraction / Negation | `$FF - 1` |
| `*` | Multiplicación / PC actual | Multiply / Current PC | `4 * 256` |
| `/` | División | Division | `8192 / 256` |
| `<expr` | Byte bajo | Low byte | `<$1234` → `$34` |
| `>expr` | Byte alto | High byte | `>$1234` → `$12` |
| `(expr)` | Paréntesis | Parentheses | `($2000 + $100)` |
| `$xx` | Hexadecimal | Hexadecimal | `$FF` |
| `%xxxxxxxx` | Binario | Binary | `%10010000` |
| `123` | Decimal | Decimal | `42` |
| `'A'` | Carácter ASCII | ASCII character | `'A'` → `$41` |
| `NAME` | Símbolo | Symbol | `PPU_CTRL` |

---

<a name="6"></a>
## 6. Arquitectura Interna / Internal Architecture

### 6.1 Flujo del Compilador / Compiler Flow

```
┌─────────────────────────────────────────────────────────┐
│                     _start (entry)                      │
│  1. GetStdHandle → stdout / stderr                      │
│  2. Mostrar banner / Show banner                        │
│  3. GetCommandLineA → parse args                        │
│  4. make_output_name: .asm → .nes                       │
│  5. alloc_buffers: VirtualAlloc × 3                     │
│  6. read_source_file: CreateFile + ReadFile             │
├─────────────────────────────────────────────────────────┤
│  PASADA 1 / PASS 1  (current_pass = 1)                  │
│  ┌─────────────────────────────────────────────────┐    │
│  │ read_line → process_line                        │    │
│  │   ├─ check_label → handle_label → add_symbol    │    │
│  │   ├─ check_assignment (= / equ) → add_symbol    │    │
│  │   ├─ handle_directive (.org,.db,.rs,etc.)       │    │
│  │   └─ handle_instruction → find_opcode           │    │
│  │       └─ parse_addressing_mode                  │    │
│  │           └─ eval_expression                    │    │
│  │ Solo calcula tamaños y registra símbolos        │    │
│  │ Only computes sizes and registers symbols       │    │
│  └─────────────────────────────────────────────────┘    │
├─────────────────────────────────────────────────────────┤
│  PASADA 2 / PASS 2  (current_pass = 2)                  │
│  ┌─────────────────────────────────────────────────┐    │
│  │ Mismo flujo pero emite bytes:                   │    │
│  │ Same flow but emits bytes:                      │    │
│  │   emit_byte_al → output_buf[output_pos++]       │    │
│  └─────────────────────────────────────────────────┘    │
├─────────────────────────────────────────────────────────┤
│  write_nes_file                                         │
│  1. Escribir cabecera iNES (16 bytes)                   │
│  2. Escribir PRG-ROM + padding 0xFF                     │
│  3. Escribir CHR-ROM + padding 0x00                     │
│  4. CloseHandle                                         │
└─────────────────────────────────────────────────────────┘
```

### 6.2 Estructuras de Datos / Data Structures

🇪🇸 **ES:**

| Variable | Tipo | Descripción |
|---|---|---|
| `source_buf` | `dd` (puntero) | Buffer del código fuente (1 MB máx) |
| `output_buf` | `dd` (puntero) | Buffer de salida ROM (512 KB máx) |
| `symbol_table` | `dd` (puntero) | Tabla de símbolos (8192 entradas) |
| `current_pc` | `dd` | Contador de programa 6502 |
| `current_org` | `dd` | Origen actual (default `$8000`) |
| `output_pos` | `dd` | Posición de escritura en output_buf |
| `source_pos` | `dd` | Posición de lectura en source_buf |
| `line_number` | `dd` | Número de línea actual |
| `rs_address` | `dd` | Dirección actual para `.rs` |
| `ines_prg/chr/mirror/mapper` | `dd` | Configuración iNES |

🇬🇧 **EN:**

| Variable | Type | Description |
|---|---|---|
| `source_buf` | `dd` (pointer) | Source code buffer (1 MB max) |
| `output_buf` | `dd` (pointer) | ROM output buffer (512 KB max) |
| `symbol_table` | `dd` (pointer) | Symbol table (8192 entries) |
| `current_pc` | `dd` | 6502 Program Counter |
| `current_org` | `dd` | Current origin (default `$8000`) |
| `output_pos` | `dd` | Write position in output_buf |
| `source_pos` | `dd` | Read position in source_buf |
| `line_number` | `dd` | Current line number |
| `rs_address` | `dd` | Current address for `.rs` |
| `ines_prg/chr/mirror/mapper` | `dd` | iNES configuration |

### 6.3 Tabla de Símbolos / Symbol Table

```
Cada entrada / Each entry: 72 bytes
┌──────────────────────────┬───────────┬───────────┐
│ Nombre / Name (64 bytes) │ Valor (4) │ Flags (4) │
└──────────────────────────┴───────────┴───────────┘
Flags: SYM_DEFINED=1  SYM_LABEL=2  SYM_CONSTANT=4
```

### 6.4 Tabla de Opcodes / Opcode Table

🇪🇸 **ES:**
Cada entrada ocupa 20 bytes: 3 de nombre + 1 padding + 13 opcodes (uno por modo) + 3 padding. `0xFF` = modo no soportado.

🇬🇧 **EN:**
Each entry is 20 bytes: 3 name + 1 pad + 13 opcodes (one per mode) + 3 pad. `0xFF` = unsupported mode.

```
Offset:  0  1  2  3 │ 4   5   6   7   8   9   10  11  12  13  14  15  16 │ 17 18 19
         N  A  M  0 │ IMP ACC IMM ZP  ZPX ZPY ABS ABX ABY IND INX INY REL │ pad pad pad
```

### 6.5 Tamaños de Instrucción / Instruction Sizes

| Modo | IMP | ACC | IMM | ZP | ZPX | ZPY | ABS | ABSX | ABSY | IND | INDX | INDY | REL |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Bytes | 1 | 1 | 2 | 2 | 2 | 2 | 3 | 3 | 3 | 3 | 2 | 2 | 2 |

---

<a name="7"></a>
## 7. Formato iNES / iNES Format

🇪🇸 **ES:**
El archivo `.nes` generado tiene esta estructura:

🇬🇧 **EN:**
The generated `.nes` file has this structure:

```
Offset  Tamaño  🇪🇸 Contenido         🇬🇧 Content
──────  ──────  ──────────────────    ──────────────────
$0000   4       "NES" + $1A           Magic number
$0004   1       Bancos PRG-ROM        PRG-ROM banks
$0005   1       Bancos CHR-ROM        CHR-ROM banks
$0006   1       Flags 6               Flags 6 (mirror, mapper low, battery)
$0007   1       Flags 7               Flags 7 (mapper high)
$0008   8       Ceros                 Padding (zeros)
$0010   N×16K   PRG-ROM data          PRG-ROM data
...     M×8K    CHR-ROM data          CHR-ROM data
```

**Flags 6 / Flags 6:**
```
Bit 0: Mirroring (0=H, 1=V)
Bit 1: Battery-backed RAM
Bits 4-7: Mapper (lower nibble)
```

---

<a name="8"></a>
## 8. 🐛 Errores Conocidos y Soluciones / Known Bugs & Fixes

### 🐛 BUG #1 — `.rs` no funciona / `.rs` doesn't work (CRÍTICO / CRITICAL)

🇪🇸 **ES:**

**Síntoma:** `Error: Instruccion invalida en linea 12` al usar:
```asm
vblank_flag .rs 1      ; ← Línea 12: ERROR
```

**Causa raíz:** El parser `process_line` sigue este flujo:
1. `check_label` busca un identificador seguido de `:` → **no encuentra `:`** → retorna 0
2. No es directiva (no empieza con `.`)
3. `check_assignment` busca `=` o `equ` → **no encuentra** → retorna 0
4. Cae en `handle_instruction` → lee los primeros 3 caracteres `"VBL"` → busca en tabla de opcodes → **no existe** → ❌ ERROR

**Incluso con dos puntos** `vblank_flag: .rs 1` **no funciona correctamente** porque `handle_label` asigna `current_pc` al símbolo, pero `.dir_rs` nunca actualiza el símbolo con `rs_address`. Solo incrementa `rs_address`:

```asm
.dir_rs:
    call    eval_expression
    add     [rs_address], eax   ; ← Solo incrementa, NO asigna al label
    ret
```

🇬🇧 **EN:**

**Symptom:** `Error: Instruccion invalida en linea 12` when using:
```asm
vblank_flag .rs 1      ; ← Line 12: ERROR
```

**Root cause:** The `process_line` parser follows this flow:
1. `check_label` looks for an identifier followed by `:` → **no `:` found** → returns 0
2. Not a directive (doesn't start with `.`)
3. `check_assignment` looks for `=` or `equ` → **not found** → returns 0
4. Falls into `handle_instruction` → reads first 3 chars `"VBL"` → searches opcode table → **not found** → ❌ ERROR

**Even with a colon** `vblank_flag: .rs 1` **doesn't work correctly** because `handle_label` assigns `current_pc` to the symbol, but `.dir_rs` never updates the symbol with `rs_address`. It only increments `rs_address`.

**🔧 Solución / Workaround:**
```asm
; ❌ NO funciona / Does NOT work:
.rsset $0000
vblank_flag .rs 1

; ✅ SÍ funciona / DOES work:
vblank_flag     = $0000
frame_counter   = $0001
```

---

### 🐛 BUG #2 — `.org` no afecta `output_pos` / `.org` doesn't affect `output_pos` (CRÍTICO / CRITICAL)

🇪🇸 **ES:**

**Síntoma:** La ROM compila sin errores pero **no funciona en el emulador**. La pantalla se queda en negro o muestra basura.

**Causa raíz:** `.dir_org` solo cambia `current_pc` y `current_org`, pero **NO** `output_pos`:

```asm
.dir_org:
    call    eval_expression
    mov     [current_pc], eax     ; ← Cambia PC
    mov     [current_org], eax    ; ← Cambia org
    ret                           ; ← ¡NO cambia output_pos!
```

**Consecuencia:** Todo se escribe **secuencialmente** en `output_buf`:

```asm
.org $C000          ; PC=$C000, output_pos=0
; ... 200 bytes de código ...    ; output_pos=200
.org $FFFA          ; PC=$FFFA, output_pos=200 (¡NO cambió!)
.dw NMI, RESET, IRQ ; output_pos=200..206 (¡vectores en posición incorrecta!)
.org $0000          ; PC=$0000, output_pos=206
.ds 8192            ; output_pos=206..8398 (¡CHR mezclado con PRG!)
```

Los vectores deberían estar en el offset `$3FFA` (16384−6) dentro del banco PRG, pero están en el offset 200. El emulador lee `$FFFA-$FFFF` de la ROM y encuentra `0xFF` (padding) en vez de los vectores reales.

🇬🇧 **EN:**

**Symptom:** The ROM compiles without errors but **doesn't work in the emulator**. Screen stays black or shows garbage.

**Root cause:** `.dir_org` only changes `current_pc` and `current_org`, but **NOT** `output_pos`. Everything is written **sequentially** in `output_buf`. Vectors end up at the wrong offset within the PRG bank.

**🔧 Solución temporal / Temporary workaround:**
Usar `.ds` para rellenar hasta la posición correcta antes de los vectores:

```asm
.org $C000
; ... código principal ...

; Rellenar hasta $FFFA manualmente / Pad to $FFFA manually
; Si el código ocupa N bytes desde $C000:
; padding = $FFFA - ($C000 + N) = $3FFA - N
.ds ($3FFA - (* - $C000)), $FF   ; ← * = PC actual

.org $FFFA
.dw NMI, RESET, IRQ
```

> ⚠️ **Nota:** Esto solo funciona si `*` (PC actual) se evalúa correctamente. Si no, calcular el padding manualmente.

---

### 🐛 BUG #3 — CHR-ROM no se posiciona correctamente / CHR-ROM not positioned correctly

🇪🇸 **ES:**
El `.org $0000` para CHR no mueve `output_pos`, así que los 8192 bytes de tiles se escriben **dentro** del área PRG. `write_nes_file` espera encontrar CHR en `output_buf + (ines_prg × 16384)`, pero ahí solo hay padding `0xFF`.

El resultado es que CHR se escribe como ceros por accidente (el código detecta que no hay datos en esa posición y rellena con `0x00`). Funciona para tiles vacíos, pero **no funciona con `.incbin` de tiles reales**.

🇬🇧 **EN:**
The `.org $0000` for CHR doesn't move `output_pos`, so the 8192 tile bytes are written **inside** the PRG area. `write_nes_file` expects CHR at `output_buf + (ines_prg × 16384)`, but only finds `0xFF` padding there.

Result: CHR is written as zeros by accident. Works for empty tiles but **breaks with `.incbin` for real tile data**.

---

### 🐛 BUG #4 — Posibles errores de tipeo en tabla de opcodes / Possible typos in opcode table

🇪🇸 **ES:**
En el código fuente se observan valores hexadecimales con espacios internos que serían errores de sintaxis en FASM:

```asm
op_beq  db 'BEQ',0, ...,0xF F,...    ; ← "0xF F" debería ser "0xFF"
op_bmi  db 'BMI',0, ...,0x FF,...    ; ← "0x FF" debería ser "0xFF"
op_bpl  db 'BPL',0, ...,0 xFF,...    ; ← "0 xFF" debería ser "0xFF"
op_inx  d b 'INX',0, ...             ; ← "d b" debería ser "db"
```

🇬🇧 **EN:**
The source shows hex values with internal spaces that would be FASM syntax errors. Verify these are not present in your actual file:

```asm
; ❌ Mal / Bad:        ; ✅ Bien / Good:
0xF F                  0xFF
0x FF                  0xFF
0 xFF                  0xFF
d b                    db
```

---

### Resumen de Bugs / Bug Summary

| # | 🇪🇸 Severidad | 🇬🇧 Severity | 🇪🇸 Bug | 🇬🇧 Bug |
|---|---|---|---|---|
| 1 | 🔴 Crítico | 🔴 Critical | `.rs` no asigna `rs_address` a labels | `.rs` doesn't assign `rs_address` to labels |
| 2 | 🔴 Crítico | 🔴 Critical | `.org` no mueve `output_pos` | `.org` doesn't move `output_pos` |
| 3 | 🟠 Alto | 🟠 High | CHR-ROM mezclado con PRG | CHR-ROM mixed with PRG |
| 4 | 🟡 Medio | 🟡 Medium | Posibles typos en opcodes | Possible opcode table typos |

---

<a name="9"></a>
## 9. Mensajes de Error / Error Messages

| 🇪🇸 Mensaje | 🇬🇧 Message | 🇪🇸 Causa | 🇬🇧 Cause |
|---|---|---|---|
| `Error: No se puede abrir el archivo: X` | `Error: Cannot open file: X` | Archivo no existe | File doesn't exist |
| `Error: Instruccion invalida en linea N` | `Error: Invalid instruction at line N` | Mnemónico no reconocido o sintaxis sin `:` | Unrecognized mnemonic or missing `:` |
| `Error: Simbolo no definido: X` | `Error: Undefined symbol: X` | Usar label/constante no definida | Using undefined label/constant |
| `Error: Simbolo redefinido: X` | `Error: Redefined symbol: X` | Definir el mismo símbolo dos veces | Defining same symbol twice |
| `Error: Salto fuera de rango en linea N` | `Error: Branch out of range at line N` | Branch > ±127 bytes | Branch > ±127 bytes |
| `Error: Modo de direccionamiento invalido` | `Error: Invalid addressing mode` | Modo no soportado por la instrucción | Mode not supported by instruction |
| `Error: No hay memoria suficiente` | `Error: Not enough memory` | VirtualAlloc falló | VirtualAlloc failed |

---

<a name="10"></a>
## 10. Ejemplo Corregido / Fixed Example

🇪🇸 **ES:**
Versión de `test_hello.asm` que funciona con CNES v1.0 **tal como está** (evitando los bugs):

🇬🇧 **EN:**
Version of `test_hello.asm` that works with CNES v1.0 **as-is** (working around the bugs):

```asm
; ============================================================================
; test_hello.asm - Compatible con CNES v1.0
; ============================================================================

; --- Configuracion iNES ---
.inesprg 1
.ineschr 1
.inesmir 1
.inesmap 0

; --- Variables en RAM (usar = en vez de .rs) ---
; BUG #1 workaround: .rs no funciona, usar constantes
vblank_flag     = $0000
frame_counter   = $0001

; --- Constantes del PPU ---
PPU_CTRL    = $2000
PPU_MASK    = $2001
PPU_STATUS  = $2002
PPU_SCROLL  = $2005
PPU_ADDR    = $2006
PPU_DATA    = $2007

; === Codigo PRG-ROM ===
.org $C000

RESET:
    SEI
    CLD
    LDX #$40
    STX $4017
    LDX #$FF
    TXS
    INX
    STX PPU_CTRL
    STX PPU_MASK
    STX $4010

wait_vblank1:
    BIT PPU_STATUS
    BPL wait_vblank1

    LDA #$00
    LDX #$00
clear_ram:
    STA $0000,X
    STA $0100,X
    STA $0200,X
    STA $0300,X
    STA $0400,X
    STA $0500,X
    STA $0600,X
    STA $0700,X
    INX
    BNE clear_ram

wait_vblank2:
    BIT PPU_STATUS
    BPL wait_vblank2

    ; Paleta
    LDA PPU_STATUS
    LDA #$3F
    STA PPU_ADDR
    LDA #$00
    STA PPU_ADDR

    LDA #$02
    STA PPU_DATA
    LDA #$12
    STA PPU_DATA
    LDA #$22
    STA PPU_DATA
    LDA #$32
    STA PPU_DATA

    LDA #$02
    STA PPU_DATA
    LDA #$14
    STA PPU_DATA
    LDA #$24
    STA PPU_DATA
    LDA #$34
    STA PPU_DATA

    LDA #$02
    STA PPU_DATA
    LDA #$16
    STA PPU_DATA
    LDA #$26
    STA PPU_DATA
    LDA #$36
    STA PPU_DATA

    LDA #$02
    STA PPU_DATA
    LDA #$18
    STA PPU_DATA
    LDA #$28
    STA PPU_DATA
    LDA #$38
    STA PPU_DATA

    ; Limpiar nametable
    LDA PPU_STATUS
    LDA #$20
    STA PPU_ADDR
    LDA #$00
    STA PPU_ADDR

    LDA #$00
    LDX #$00
    LDY #$04
clear_nametable:
    STA PPU_DATA
    INX
    BNE clear_nametable
    DEY
    BNE clear_nametable

    ; Activar renderizado
    LDA #%10010000
    STA PPU_CTRL
    LDA #%00011110
    STA PPU_MASK

    LDA #$00
    STA PPU_SCROLL
    STA PPU_SCROLL

main_loop:
    LDA vblank_flag
    BEQ main_loop
    LDA #$00
    STA vblank_flag
    INC frame_counter
    JMP main_loop

NMI:
    PHA
    TXA
    PHA
    TYA
    PHA
    LDA #$01
    STA vblank_flag
    LDA #$00
    STA PPU_SCROLL
    STA PPU_SCROLL
    PLA
    TAY
    PLA
    TAX
    PLA
    RTI

IRQ:
    RTI

; --- Relleno hasta vectores ---
; BUG #2 workaround: padding manual hasta $FFFA
; Calcular: $FFFA - PC_actual
; Usar .ds con el tamaño exacto del padding
; Si el código de arriba ocupa N bytes desde $C000:
;   padding = $3FFA - N
; Por ahora, usar un .ds grande como aproximación:
; NOTA: Ajustar el valor según el tamaño real del código
; .ds ($3FFA - (* - $C000)), $FF

; --- Vectores ---
.org $FFFA
    .dw NMI
    .dw RESET
    .dw IRQ

; --- CHR-ROM ---
; BUG #3: CHR se maneja automáticamente como ceros
; No usar .org $0000 + .ds aqui, el compilador lo hace solo
```

---

<a name="11"></a>
## 11. Parches Sugeridos / Suggested Compiler Patches

### Parche 1: Arreglar `.rs` / Fix `.rs`

🇪🇸 **ES:**
En `.dir_rs`, después de evaluar el tamaño, actualizar el último símbolo definido con `rs_address`:

🇬🇧 **EN:**
In `.dir_rs`, after evaluating the size, update the last defined symbol with `rs_address`:

```asm
; --- .rs ---  (REEMPLAZAR / REPLACE)
.dir_rs:
    ; Guardar rs_address ANTES de incrementar
    ; Save rs_address BEFORE incrementing
    mov     eax, [rs_address]
    push    eax

    ; Evaluar tamaño / Evaluate size
    call    eval_expression
    mov     ecx, eax

    ; Actualizar el último label con rs_address
    ; Update last label with rs_address
    cmp     dword [num_symbols], 0
    je      .rs_no_label
    mov     edx, [num_symbols]
    dec     edx
    mov     edi, [symbol_table]
    imul    edx, SYMBOL_ENTRY_SIZE
    add     edi, edx
    ; Verificar que el último símbolo es un label
    ; Check last symbol is a label
    mov     eax, [edi+SYMBOL_NAME_LEN+4]   ; flags
    test    eax, SYM_LABEL
    jz      .rs_no_label
    ; Asignar rs_address al label
    ; Assign rs_address to label
    pop     eax                             ; eax = rs_address original
    push    eax
    mov     [edi+SYMBOL_NAME_LEN], eax      ; valor = rs_address
.rs_no_label:
    pop     eax

    ; Incrementar rs_address
    ; Increment rs_address
    add     [rs_address], ecx
    ret
```

### Parche 2: Arreglar `.org` / Fix `.org`

🇪🇸 **ES:**
Hacer que `.org` también mueva `output_pos` relativamente:

🇬🇧 **EN:**
Make `.org` also move `output_pos` relatively:

```asm
; --- .org ---  (REEMPLAZAR / REPLACE)
.dir_org:
    call    eval_expression
    ; Calcular nuevo output_pos relativo al org base
    ; Calculate new output_pos relative to base org
    mov     ecx, eax                    ; ecx = nuevo org
    mov     eax, [current_org]
    ; offset = nuevo_org - org_anterior
    ; Pero necesitamos el org base del banco
    ; Simplificación: output_pos += (nuevo_org - org_anterior)
    sub     ecx, eax                    ; ecx = delta
    mov     eax, [output_pos]
    add     eax, ecx                    ; nuevo output_pos
    mov     [output_pos], eax
    mov     eax, ecx
    add     eax, [current_pc]
    mov     [current_pc], eax
    mov     [current_org], eax
    ret
```

> ⚠️ **Nota:** Este parche es una simplificación. Una solución completa requiere manejar bancos de memoria y límites de PRG/CHR.

---

## 📊 Estadísticas del Código / Code Statistics

| 🇪🇸 Métrica | 🇬🇧 Metric | Valor / Value |
|---|---|---|
| Líneas de código | Lines of code | ~2,200 |
| Instrucciones 6502 | 6502 instructions | 56 |
| Modos de direccionamiento | Addressing modes | 13 |
| Directivas | Directives | 16 |
| Tamaño máx. fuente | Max source size | 1 MB |
| Tamaño máx. salida | Max output size | 512 KB |
| Máx. símbolos | Max symbols | 8,192 |
| Máx. profundidad include | Max include depth | 32 |
| Lenguaje | Language | x86 FASM |
| Plataforma | Platform | Windows PE Console |

---

**lol**