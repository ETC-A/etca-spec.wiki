# Control Registers

| Name              | ID     | Initial Value           | Privileged   | R/W | Added by |
|-------------------|--------|-------------------------|--------------|-----|----------|
| `CPUID1`          | `0x00` | Implementation Specific | No           | R   | [Base](https://github.com/ETC-A/etca-spec/blob/main/base-isa.md) |
| `CPUID2`          | `0x01` | Implementation Specific | No           | R   | [Base](https://github.com/ETC-A/etca-spec/blob/main/base-isa.md) |
| `FEAT`            | `0x02` | Implementation Specific | No           | R   | [Base](https://github.com/ETC-A/etca-spec/blob/main/base-isa.md) |
| `FLAGS`           | `0x03` | _Unspecified_           | No           | R/W | [Interrupts](https://github.com/ETC-A/etca-spec/tree/main/extensions/interrupts) |
| `INT_PC`          | `0x04` | _Unspecified_           | Yes          | R/W | [Interrupts](https://github.com/ETC-A/etca-spec/tree/main/extensions/interrupts) |
| `INT_SP`          | `0x05` | _Unspecified_           | Yes          | R/W | [Interrupts](https://github.com/ETC-A/etca-spec/tree/main/extensions/interrupts) |
| `INT_MASK`        | `0x06` | `0`                     | Yes          | R/W | [Interrupts](https://github.com/ETC-A/etca-spec/tree/main/extensions/interrupts) |
| `INT_PENDING`     | `0x07` | `0`                     | Yes          | R   | [Interrupts](https://github.com/ETC-A/etca-spec/tree/main/extensions/interrupts) |
| `INT_CAUSE`       | `0x08` | _Unspecified_           | Yes          | R   | [Interrupts](https://github.com/ETC-A/etca-spec/tree/main/extensions/interrupts) |
| `INT_DATA`        | `0x09` | _Unspecified_           | Yes          | R   | [Interrupts](https://github.com/ETC-A/etca-spec/tree/main/extensions/interrupts) |
| `INT_RET_PC`      | `0x0A` | _Unspecified_           | Yes          | R/W | [Interrupts](https://github.com/ETC-A/etca-spec/tree/main/extensions/interrupts) |
| `INT_RET_SP`      | `0x0B` | _Unspecified_           | Yes          | R/W | [Interrupts](https://github.com/ETC-A/etca-spec/tree/main/extensions/interrupts) |
| `PRIV`            | `0x0C` | `1`                     | Yes (Writes) | R/W | [Privilege](https://github.com/ETC-A/etca-spec/tree/main/extensions/privileged-mode) |
| `INT_RET_PRIV`    | `0x0D` | _Unspecified_           | Yes          | R/W | [Privilege](https://github.com/ETC-A/etca-spec/tree/main/extensions/privileged-mode) |
| `CACHE_LINE_SIZE` | `0x0E` | Implementation Specific | No           | R   | [Cache Instructions](https://github.com/ETC-A/etca-spec/tree/main/extensions/cache-instructions) |
| `NO_CACHE_START`  | `0x0F` | `0`                     | Yes          | R/W | [Cache Instructions](https://github.com/ETC-A/etca-spec/tree/main/extensions/cache-instructions) |
| `NO_CACHE_END`    | `0x10` | `-CR[CACHE_LINE_SIZE]`  | Yes          | R/W | [Cache Instructions](https://github.com/ETC-A/etca-spec/tree/main/extensions/cache-instructions) |
| `ADDRESS_MODE`    | `0x11` | `0`                     | Yes          | R/W | [32 Bit Addresses](https://github.com/ETC-A/etca-spec/tree/main/extensions/32-bit-address-space) |