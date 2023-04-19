# Control Registers

| Name              | ID     | Initial Value           |
|-------------------|--------|-------------------------|
| `CPUID1`          | `0x00` | Implementation Specific |
| `CPUID2`          | `0x01` | Implementation Specific |
| `FEAT`            | `0x02` | Implementation Specific |
| `FLAGS`           | `0x03` | _Unspecified_           |
| `INT_PC`          | `0x04` | `0x8000`                |
| `INT_SP`          | `0x05` | _Unspecified_           |
| `INT_MASK`        | `0x06` | `0`                     |
| `INT_PENDING`     | `0x07` | `0`                     |
| `INT_CAUSE`       | `0x08` | _Unspecified_           |
| `INT_DATA`        | `0x09` | _Unspecified_           |
| `INT_RET_PC`      | `0x0A` | _Unspecified_           |
| `INT_RET_SP`      | `0x0B` | _Unspecified_           |
| `PRIV`            | `0x0C` | `1`                     |
| `INT_RET_PRIV`    | `0x0D` | _Unspecified_           |
| `CACHE_LINE_SIZE` | `0x0E` | Implementation Specific |
| `NO_CACHE_START`  | `0x0F` | `0`                     |
| `NO_CACHE_END`    | `0x10` | `-CR[CACHE_LINE_SIZE]`  |
| `ADDRESS_MODE`    | `0x11` | `0`                     |