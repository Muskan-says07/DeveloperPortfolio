# System Profile

| Component | Specification |
| --- | --- |
| CPU Model Name and Cores | <CPU Name>, <NumberOfCores> cores (<NumberOfLogicalProcessors> logical) |
| Total RAM and Available RAM | Total: <TotalRAM_GB> GB, Available: <AvailableRAM_GB> GB |
| Primary Storage Size and Type | <Size_GB> GB, <SSD / HDD> |
| Operating System and Kernel Version | Windows 10/11 (MSYS2/MINGW64_NT-10.0-26300), Kernel 3.6.10-5a1665c8.x86_64 |

## Binary Number Representation

### Decimal 75 to Binary
- 75 ÷ 2 = 37, remainder **1**
- 37 ÷ 2 = 18, remainder **1**
- 18 ÷ 2 = 9, remainder **0**
- 9 ÷ 2 = 4, remainder **1**
- 4 ÷ 2 = 2, remainder **0**
- 2 ÷ 2 = 1, remainder **0**
- 1 ÷ 2 = 0, remainder **1**

Reading the remainders from bottom to top gives **1001011** ($75_{10} = 1001011_2$).

### Binary 110101 to Decimal
Using the positional weight method ($110101_2$):
- $(1 \times 2^5) + (1 \times 2^4) + (0 \times 2^3) + (1 \times 2^2) + (0 \times 2^1) + (1 \times 2^0)$
- $= (1 \times 32) + (1 \times 16) + (0 \times 8) + (1 \times 4) + (0 \times 2) + (1 \times 1)$
- $= 32 + 16 + 0 + 4 + 0 + 1 = \mathbf{53}$ ($110101_2 = 53_{10}$).

### Why Computers Use Binary Internally
Computers use binary internally because electronic circuits can reliably distinguish between two stable states (such as high/low voltage or on/off) corresponding to `1` and `0`[span_3](start_span)[span_3](end_span).
