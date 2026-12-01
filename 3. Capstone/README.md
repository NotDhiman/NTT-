# ETCCNT301 Capstone: Nand to Tetris I

Student: Pranav Dhiman (2501010147), K = 147.

## Contents

- `CPU.hdl`, `Memory.hdl`, `Computer.hdl`: Hack CPU, memory map, and computer wiring.
- `assembler.py`: two-pass Hack assembler. It writes a `.hack` file and a categorized `symbols.txt` beside the project.
- `Box.asm`, `Box.hack`: interactive 64 by 20 pixel box at rows 147–166.
- `tests/`: assembler, simulation, and official output comparison utilities.

## Rebuild and checks

From this directory run `python assembler.py Box.asm`, then `python -m unittest discover -s tests -v`.
The comparison script needs the official Add, Max, Rect, and Pong assembly sources and optionally the official Nand2Tetris assembler (`python tests/compare_outputs.py --asm-dir PATH --official-assembler PATH`). HDL validation needs the Nand2Tetris HardwareSimulator and official `.tst`/`.cmp` files.

## Box geometry

The start address is `SCREEN + 32 × 147 = 16384 + 4704 = 21088`. Each screen row contains 32 16-bit words; 4 words cover 64 pixels. The program polls KBD continuously, filling 20 rows with `-1` while a key is down and `0` after release.
