# Instruction Formats

Bytes after the 3rd byte are omitted if they exist.

| Format                    | 1st Byte      | 2nd Byte      | 3rd Byte     |
|---------------------------|---------------|---------------|--------------|
| `Register-Register`       | `00 SS CCCC`  | `AAA BBB MM`  | `???? ????`  |
| `Register-Immediate`      | `01 SS CCCC`  | `AAA IIIII`   |              |
| `Relative Immediate Jump` | `10 0 D CCCC` | `DDDD DDDD`   |              |
| `Single Byte NOP`         | `10 1 0 1110` |               |              |
| `Absolute Register Jump`  | `10 1 0 1111` | `AAA 0 CCCC`  |              |
| `Absolute Register Call`  | `10 1 0 1111` | `AAA 1 CCCC`  |              |
| `Relative Immediate Call` | `10 1 1 DDDD` | `DDDD DDDD`   |              |
| `Register-Register`       | `111 0 CCCC`  | `C 0 SS CCCC` | `AAA BBB MM` |
| `Register-Immediate`      | `111 0 CCCC`  | `C 1 SS CCCC` | `AAA IIIII`  |
| `Relative Immediate Jump` | `111 10 0 SS` | `DDDD DDDD`   | `???? ????`  |
| `Absolute Immediate Jump` | `111 10 1 SS` | `IIII IIII`   | `???? ????`  |
| `Relative Immediate Call` | `111 11 0 SS` | `DDDD DDDD`   | `???? ????`  |
| `Absolute Immediate Call` | `111 11 1 SS` | `IIII IIII`   | `???? ????`  |

# Defined Instructions

| Instruction            | 1st Byte      | 2nd Byte     |
|------------------------|---------------|--------------|
| `ADD`                  | `0X SS 0000`  | `XXXX XXXX`  |
| `SUB`                  | `0X SS 0001`  | `XXXX XXXX`  |
| `RSUB`                 | `0X SS 0010`  | `XXXX XXXX`  |
| `CMP`                  | `0X SS 0011`  | `XXXX XXXX`  |
| `OR`                   | `0X SS 0100`  | `XXXX XXXX`  |
| `XOR`                  | `0X SS 0101`  | `XXXX XXXX`  |
| `AND`                  | `0X SS 0110`  | `XXXX XXXX`  |
| `TEST`                 | `0X SS 0111`  | `XXXX XXXX`  |
| `MOVZ`                 | `0X SS 1000`  | `XXXX XXXX`  |
| `MOVS`                 | `0X SS 1001`  | `XXXX XXXX`  |
| `LOAD`                 | `0X SS 1010`  | `XXXX XXXX`  |
| `STORE`                | `0X SS 1011`  | `XXXX XXXX`  |
| `POP`                  | `00 SS 1100`  | `XXX XXX 00` |
| `POP`                  | `00 SS 1100`  | `XXX 1XX 01` |
| `POP`                  | `00 SS 1100`  | `XXX XXX 1X` |
| _unspecified_          | `00 SS 1100`  | `XXX 01X 01` |
| `SLO`                  | `01 SS 1100`  | `XXXX XXXX`  |
| `PUSH`                 | `0X SS 1101`  | `XXXX XXXX`  |
| `LEA`                  | `00 SS 1110`  | `XXX 10X 01` |
| `LEA`                  | `00 SS 1110`  | `XXX 110 01` |
| `LEA`                  | `00 SS 1110`  | `XXX XXX 10` |
| `READCR`               | `00 SS 1110`  | `XXX 0XX 01` |
| `READCR`               | `01 SS 1110`  | `XXXX XXXX`  |
| `ALLOC_ZERO`           | `00 SS 1111`  | `AAA 000 00` |
| `DCACHE_INVALIDATE`    | `00 SS 1111`  | `AAA 001 00` |
| `SYSCALL`              | `00 00 1111`  | `000 100 01` |
| `ERET`                 | `00 01 1111`  | `000 100 01` |
| `WAIT`                 | `00 10 1111`  | `000 100 01` |
| `CACHE_INVALIDATE_ALL` | `00 11 1111`  | `000 100 01` |
| `WRITECR`              | `00 SS 1111`  | `XXX 0XX 01` |
| `WRITECR`              | `01 SS 1111`  | `XXXX XXXX`  |
| `REL_IMM_JMPCC`        | `100 X 0XXX`  | `XXXX XXXX`  |
| `REL_IMM_JMPCC`        | `100 X 10XX`  | `XXXX XXXX`  |
| `REL_IMM_JMPCC`        | `100 X 110X`  | `XXXX XXXX`  |
| `REL_IMM_JMP`          | `100 X 1110`  | `XXXX XXXX`  |
| `NOP`                  | `100 0 1111`  | `0000 0000`  |
| `CACHE_FLUSH_ALL`      | `100 0 1111`  | `0000 0001`  |
| `NONCANONICAL_NOP`     | `100 0 1111`  | `0000 001X`  |
| `NONCANONICAL_NOP`     | `100 0 1111`  | `0000 01XX`  |
| `NONCANONICAL_NOP`     | `100 0 1111`  | `0000 1XXX`  |
| `NONCANONICAL_NOP`     | `100 0 1111`  | `0001 XXXX`  |
| `NONCANONICAL_NOP`     | `100 0 1111`  | `001X XXXX`  |
| `NONCANONICAL_NOP`     | `100 0 1111`  | `01XX XXXX`  |
| `NONCANONICAL_NOP`     | `100 0 1111`  | `1XXX XXXX`  |
| `DATA_PREFETCH`        | `100 1 1111`  | `AAA 000 00` |
| `INSTRUCTION_PREFETCH` | `100 1 1111`  | `AAA 000 01` |
| `DCACHE_FLUSH`         | `100 1 1111`  | `AAA 000 10` |
| `ICACHE_INVALIDATE`    | `100 1 1111`  | `AAA 000 11` |
| `NONCANONICAL_NOP`     | `100 1 1111`  | `XXX 001 XX` |
| `NONCANONICAL_NOP`     | `100 1 1111`  | `XXX 01X XX` |
| `NONCANONICAL_NOP`     | `100 1 1111`  | `XXX 1XX XX` |
| `NOP`                  | `1010 1110`   |              |
| `ABS_REG_JMPCC`        | `1010 1111`   | `XXX 0 XXXX` |
| `ABS_REG_CALLCC`       | `1010 1111`   | `XXX 1 XXXX` |
| `REL_IMM_CALL`         | `1011 XXXX`   | `XXXX XXXX`  |
| `ADC`                  | `111 0 0000`  | `0X SS 0000` |
| `SBB`                  | `111 0 0000`  | `0X SS 0001` |
| `RSBB`                 | `111 0 0000`  | `0X SS 0010` |
| `ASR/ASHR`             | `111 0 0000`  | `0X SS 0011` |
| `ROL`                  | `111 0 0000`  | `0X SS 0100` |
| `ROR`                  | `111 0 0000`  | `0X SS 0101` |
| `SHL`                  | `111 0 0000`  | `0X SS 0110` |
| `SHR`                  | `111 0 0000`  | `0X SS 0111` |
| `RCL`                  | `111 0 0000`  | `0X SS 1000` |
| `RCR`                  | `111 0 0000`  | `0X SS 1001` |
| `POPCNT`               | `111 0 0000`  | `0X SS 1010` |
| `GREV`                 | `111 0 0000`  | `0X SS 1011` |
| `CTZ`                  | `111 0 0000`  | `0X SS 1100` |
| `CLZ`                  | `111 0 0000`  | `0X SS 1101` |
| `NOT`                  | `111 0 0000`  | `0X SS 1110` |
| `ANDN`                 | `111 0 0000`  | `0X SS 1111` |
| `UDIV`                 | `111 0 0000`  | `1X SS 0000` |
| `SDIV`                 | `111 0 0000`  | `1X SS 0001` |
| `UREM`                 | `111 0 0000`  | `1X SS 0010` |
| `SREM`                 | `111 0 0000`  | `1X SS 0011` |
| `UMUL`                 | `111 0 0000`  | `1X SS 0100` |
| `SMUL`                 | `111 0 0000`  | `1X SS 0101` |
| `UHMUL`                | `111 0 0000`  | `1X SS 0110` |
| `SHMUL`                | `111 0 0000`  | `1X SS 0111` |
| `LSB`                  | `111 0 0000`  | `1X SS 1000` |
| `LSBMSK`               | `111 0 0000`  | `1X SS 1001` |
| `RLSB`                 | `111 0 0000`  | `1X SS 1010` |
| `ZHIB`                 | `111 0 0000`  | `1X SS 1011` |
| `REL_IMM_JMP`          | `111 10 0 XX` | `XXXX XXXX`  |
| `ABS_IMM_JMP`          | `111 10 1 XX` | `XXXX XXXX`  |
| `REL_IMM_CALL`         | `111 11 0 XX` | `XXXX XXXX`  |
| `ABS_IMM_CALL`         | `111 11 1 XX` | `XXXX XXXX`  |

# Defined Prefixes

| Prefix           | 1st Byte      |
|------------------|---------------|
| `CC_PREFIX`      | `10 1 0 0XXX` |
| `CC_PREFIX`      | `10 1 0 10XX` |
| `CC_PREFIX`      | `10 1 0 110X` |
| `REG_EXP_PREFIX` | `1100 XXXX`   |

# Illegal Instructions

These instructions are defined but explicitly marked as illegal because they don't make sense

| Instruction      | 1st Byte      | 2nd Byte     |
|------------------|---------------|--------------|
| `POP`            | `00 SS 1100`  | `XXX 00X 01` |
| `LEA`            | `00 SS 1110`  | `XXX XXX 00` |
| `LEA`            | `00 SS 1110`  | `XXX 111 01` |
| `LEA`            | `00 SS 1110`  | `XXX XXX 11` |

# Reserved Instructions

| 1st Byte      | 2nd Byte     |
|---------------|--------------|
| `00 SS 1111`  | `AAA 01X 00` |
| `00 SS 1111`  | `AAA 1XX 00` |
| `00 XX 1111`  | `000 101 01` |
| `00 XX 1111`  | `000 11X 01` |
| `00 XX 1111`  | `001 1XX 01` |
| `00 XX 1111`  | `01X 1XX 01` |
| `00 XX 1111`  | `1XX 1XX 01` |
| `00 1X 1111`  | `XXX XXX 1X` |
| `111 0 0000`  | `0X XX 101X` |
| `111 0 0000`  | `0X XX 11XX` |
| `111 0 0000`  | `1X XX 1XXX` |
| `111 0 0001`  | `XX XX XXXX` |
| `111 0 001X`  | `XX XX XXXX` |
| `111 0 01XX`  | `XX XX XXXX` |
| `111 0 1XXX`  | `XX XX XXXX` |

# Reserved Prefixes

| 1st Byte    |
|-------------|
| `1101 XXXX` |