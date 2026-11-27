# Intel 8085 Assembly Assignment

- Name: Muhammed Mahmoud Sayed Farid
- Student ID: 2025001397
- Section: 2

## Files
- `q1_add_carry.asm` - 8-bit addition with carry.
- `q2_complement.asm` - 1's and 2's complement.
- `q3_even_odd.asm` - count even and odd numbers in an array.

## Test cases from the assignment

### Q1
- Input: `2500H = 25H`, `2501H = 14H`
- Expected: `2502H = 39H`, `2503H = 00H`
- Carry test: `2500H = 95H`, `2501H = 8BH`
- Expected: `2502H = 20H`, `2503H = 01H`

### Q2
- Input: `2500H = 5AH` -> `2501H = A5H`, `2502H = A6H`
- Input: `2500H = 0FH` -> `2501H = F0H`, `2502H = F1H`

### Q3
- Input: `2500H = 06H`
- Array: `2501H` through `2506H` = `12H, 07H, 24H, 0FH, 00H, 2AH`
- Expected: `2600H = 04H` (even), `2601H = 02H` (odd)
