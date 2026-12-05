# Digital System Lab — Clean VHDL & Nexys-A7 Sources

Lightweight fork of [Binus-Computer-Engineering-Laboratory/Digital-System](https://github.com/Binus-Computer-Engineering-Laboratory/Digital-System) for the **CPEN6265010 — Digital System** course. All heavy Vivado project and cache folders (`.cache`, `.runs`, `.sim`, `.xpr`) have been removed, keeping only the VHDL design sources (`*.srcs/sources_1/new/`) and Digilent Nexys-A7 pin constraints (`*.srcs/constrs_1/new/`).

---

## Quick Start in Vivado

To synthesize and program any lab module onto the **Digilent Nexys-A7-100T** (`xc7a100tcsg324-1`):

1. Open **Vivado** → **Create Project** → **RTL Project** (check *"Do not specify sources at this time"*).
2. Under **Default Part**, select **`xc7a100tcsg324-1`** (or **Boards** → **Nexys A7-100T**).
3. Click **Add Sources** (`Alt+A`):
   - **Add or create design sources:** Select all `.vhd` files from `Chapter_X/.../sources_1/new/`.
   - **Add or create constraints:** Select `pinDefinition.xdc` from `Chapter_X/.../constrs_1/new/`.
4. Click **Generate Bitstream**, open **Hardware Manager** → **Auto Connect**, and **Program Device**.

> **Multi-file chapters:** In Chapters 5, 8, and 9, verify that the top-level entity (listed in the table below) is bolded as the **Top Module** in the Sources panel before running synthesis.

---

## Lab Modules Index (Chapters 1–9)

| Chapter | Folder | Top-Level Entity | Description |
| :--- | :--- | :--- | :--- |
| **Ch. 1** | `Chapter_1_Intro_to_FPGA` | `Intro_to_Fpga` | Basic `NOT`, `AND`, `OR` gates mapped to slide switches & LEDs |
| **Ch. 2** | `Chapter_2_Simple_Gate` | `Simple_Gate` | Basic combinational logic gates |
| **Ch. 2** | `Chapter_2_Simple_Boolean_Algebra` | `Simple_Boolean_Algebra` | 4-input (`A`–`D`) boolean expressions driving 5 LEDs (`Out1`–`Out5`) |
| **Ch. 3** | `Chapter_3_Decoder` | `Decoder` | 3-to-8 binary decoder (`input[2:0]` → `output[7:0]`) |
| **Ch. 3** | `Chapter_3_Demultiplexer` | `Demultiplexer` | 1-to-8 demultiplexer with 3-bit `selector` |
| **Ch. 3** | `Chapter_3_Multiplexer` | `Multiplexer` | 4-to-1 multiplexer with 2-bit `selector` |
| **Ch. 4** | `Chapter_4_Half_Adder` | `Half_Adder` | 1-bit half adder (`Sum`, `Cout`) |
| **Ch. 4** | `Chapter_4_Full_Adder` | `Full_Adder` | Structural 1-bit full adder (2 half adders + OR gate) |
| **Ch. 4** | `Chapter_4_Full_Subtractor` | `Full_Subtractor` | Structural 1-bit full subtractor (2 half subtractors + OR gate) |
| **Ch. 5** | `Chapter_5_Two_Bit_Multiplier` | `Two_Bit_Multiplier` | 2×2-bit unsigned binary multiplier |
| **Ch. 5** | `Chapter_5_Four_Bit_Multiplier` | `Four_bit_Multiplier` | 4×4-bit array multiplier (8 full adders + 4 half adders) |
| **Ch. 6** | `Chapter_6_Four_bit_Counter` | `Four_bit_Counter` | 4-bit asynchronous-reset up-counter (`0`–`15`) |
| **Ch. 6** | `Chapter_6_Mod_Six_Counter` | `Mod_Six_Counter` | Modulo-6 counter (`0`–`5`) |
| **Ch. 7** | `Chapter_7_Clock_and_Timing` | `Clock_and_Timing` | Divides `100 MHz` system clock (`E3`) down to `1 Hz` (`count = 49,999,999`) |
| **Ch. 8** | `Chapter_8_Seven_Segment_Decoder` | `Seven_Segment_Decoder` | Active-low hex-to-7-segment decoder (`0`–`F`) |
| **Ch. 8** | `Chapter_8_Manual_Counter_Seven_Segment` | `Manual_Counter_Seven_Segment` | Switch-clocked 4-bit counter driving a single 7-segment digit |
| **Ch. 8** | `Chapter_8_Counter_Seven_Segment` | `Counter_Seven_Segment` | Auto-incrementing 1 Hz counter displayed on 7-segment |
| **Ch. 9** | `Chapter_9_Simple_ASIC` | `Simple_ASIC` | 1 kHz multiplexed 8-digit 7-segment scanner (Mod-8 + 8-bit ring counter) |

---

## Nexys-A7 Pinout Cheat Sheet

Common board pins used across the lab `.xdc` files (`IOSTANDARD LVCMOS33`):

| Peripheral | Port / Bit | Nexys-A7 Pin(s) | Notes |
| :--- | :--- | :--- | :--- |
| **System Clock** | `Clk` / `source_Clk` | `E3` | `100 MHz` onboard oscillator |
| **Switches (`SW[7:0]`)** | `[0]` → `[7]` | `J15, L16, M13, R15, R17, T18, U18, R13` | `J15` = rightmost switch (`SW0`) |
| **Switches (`SW[15:8]`)** | `[8]` → `[15]` | `T8, U8, R16, T13, H6, U12, U11, V10` | `V10` = leftmost switch (`SW15`) |
| **LEDs (`LED[7:0]`)** | `[0]` → `[7]` | `H17, K15, J13, N14, R18, V17, U17, U16` | `H17` = rightmost LED (`LD0`) |
| **7-Seg Cathodes** | `Seg[0]` → `Seg[7]` | `T10, R10, K16, K13, P15, T11, L18, H15` | Active-low (`CA`–`CG`, `Seg[7]` = DP) |
| **7-Seg Anodes** | `comA[0]` → `comA[7]` | `U13, K2, T14, P14, J14, T9, J18, J17` | Active-low (`U13` = rightmost digit) |

---

## Implementation Notes

- **Switch-as-Clock Bounce (Ch. 6 & Ch. 8 Manual):** Those exercises wire slide switch `J15` directly to `Clk` using `CLOCK_DEDICATED_ROUTE FALSE`. Physical switches bounce and may skip counts—for synchronous projects, always clock flip-flops with `E3` (`100 MHz`).
- **Active-Low 7-Segment:** Both cathodes (`Seg`) and digit anodes (`comA`) illuminate on `'0'` and turn off on `'1'`.
