# mote-rv1106g3_dev_base (RV1106G3 Development Baseboard)

Full-featured **4-layer** development and verification carrier board for the [mote-rv1106g3](https://github.com/lanpinguo/rv1106g3_core) (`RV1106G3`) core board. It brings out all core interfaces, adds an on-board **ICE40UP5K** CPLD/FPGA + 25-pin FPC LCD interface, and integrates an **independent AI debug controller** with single-cable Type-C USB hub, core power switching, current/voltage monitoring, and dual-path CPLD online firmware upgrade.

## Key Features

- **Core Board Interface**: Mates with `mote-rv1106g3` via 2x40-pin 0.50 mm male B2B connector (`J1`, `SGD-DC-BM-05-080P`) plus M2 mounting standoff (`H5`)
- **Dual Power Input & Ideal-Diode ORing**:
  - Wide `5–24 V` DC input (`J3`) through `LMR51420` buck (`U1`, EN UVLO ≈ `4.1 V`) and `USB Type-C` VBUS (`J2`) with `LM74700` + `BUK9M7R2-40EX` (`U2`/`Q1`) ideal-diode ORing
- **Single-Cable AI Debug Controller (`ai_debug.kicad_sch`)**:
  - Independent always-on `+3V3_DBG` rail (`U8`, `ME6212C33M5G`) powered from `VBUS_USB` so the debug controller stays alive when the core board is powered off
  - `USB2514B1` 4-port USB 2.0 hub (`U9`, 24 MHz crystal `Y1`) splitting the single Type-C port (`J2`) to both the debug MCU and the `RV1106G3` core USB
  - `STM32L452CEU6` debug controller (`U10`, crystal-less HSI48+CRS USB FS, with `J20` SWD, `J21` BOOT0 jumper, and `SW4` reset button)
  - Core `+5V_CORE` high-side power switch (`Q2`, `AO3401A`, default ON, active-HIGH OFF) with `INA226AIDGSR` (`U13`, I2C `0x40`) + `20 mOhm` shunt (`R50`) for real-time voltage/current monitoring
  - Dual-supply `Ioff`-isolated `UART0` console (`U11`/`U12`, `SN74LVC1T45DBV`) and `2N7002` open-drain controls (`Q5`/`Q6`/`Q9`) for core reset (`X_nPOR`), 1.8 V recovery (`X_SARADC_IN0`), and USB `VBUS_DET` replug
- **On-Board CPLD/FPGA with Dual-Path Online Upgrade (`cpld_ice40.kicad_sch`)**:
  - Lattice `ICE40UP5K-SG48I` (`U4`), `W25Q128JVPIQ` SPI NOR Flash (`U6`), 12 MHz active oscillator (`X1`), 1.2 V LDO (`U5`), programming header (`J17`), and expansion header (`J18`)
  - **Path A (Debug MCU)**: `STM32L452CEU6` SPI1 via tri-state `74LVC245APW` (`U14`) + `SN74LVC1T45DBV` (`U15`/`U16`) + open-drain `CRESET_B` (`Q7`)
  - **Path B (Core RV1106G3)**: `RV1106` SPI1 (`X_EMMC_D4–D7`) via `74LVC245APW` (`U17`, enabled by `X_PMIC_PWR_CTRL_M1`) + `100 ohm` (`R58`) + open-drain `CRESET_B` (`Q8`, driven by `X_PMIC_PWR_CTRL_M0`), with `0 ohm` jumpers (`R59`/`R60`) on LCD-shared `X_EMMC_D4/D5`
- **LCD & Backlight (`lcd_if.kicad_sch`)**:
  - Generic 25-pin 0.50 mm FPC LCD connector (`J19`, 8-bit Serial RGB / 8080 via CPLD) with `MP3302` boost LED backlight driver (`U7`, inductor `L2`, PWM dimmable)
- **Full Core Breakout**:
  - 100M Ethernet, audio, `VO_LCDC`, `CIF/EMMC`, `UART0` (`J6`/`J8`), `JTAG` (`J9`), `GPIO6_VCC` voltage selection (`J4`), and dedicated reset/boot buttons (`SW1`/`SW2`)

## PCB Specifications

| Parameter | Value |
| --- | --- |
| Dimensions | `85.0 x 50.0 mm` (R2 mm corner fillets) |
| Layer Count | 4 Layers (`F.Cu` / `In1.Cu` GND / `In2.Cu` PWR / `B.Cu`) |
| Material | FR-4 (Dk 4.5, Df 0.02) |
| Board Thickness | `1.6 mm` |
| Copper Weight | Outer `1 oz` (`0.035 mm`) / Inner `0.5 oz` (`0.0152 mm`) |
| Surface Finish | ENIG |
| Current Status | Schematic ERC `0 errors`; PCB placed (unrouted), DRC & schematic-parity `0 errors` |

## 4-Layer Stackup

From `mote-rv1106g3_dev_base.kicad_pcb` (top to bottom):

| Layer | Type / Role | Thickness |
| --- | --- | --- |
| `L1 (F.Cu)` | Signal | `0.035 mm` (1 oz) |
| `PP 1` | FR-4 Prepreg (Dk 4.5) | `0.2104 mm` |
| `L2 (In1.Cu)` | GND Plane | `0.0152 mm` (0.5 oz) |
| `Core` | FR-4 Core (Dk 4.5) | `1.065 mm` |
| `L3 (In2.Cu)` | Power Plane | `0.0152 mm` (0.5 oz) |
| `PP 2` | FR-4 Prepreg (Dk 4.5) | `0.2104 mm` |
| `L4 (B.Cu)` | Signal | `0.035 mm` (1 oz) |

## Schematic Hierarchy

- `mote-rv1106g3_dev_base.kicad_sch` — Top-level sheet & core B2B connector (`J1`)
- `power.kicad_sch` — `5–24 V` DC input (`J3`), `LMR51420` buck (`U1`), and Type-C (`J2`)
- `ideal_usb.kicad_sch` — Ideal-diode power ORing (`U2`/`Q1`)
- `power_rails.kicad_sch` — Rail distribution, ESD (`U3`), and `GPIO6_VCC` selection (`J4`)
- `ctrl_debug.kicad_sch` — Reset/Boot buttons, `UART0` headers, and `JTAG`
- `eth_audio_exp.kicad_sch` — Ethernet, audio, `VO_LCDC`, and `CIF/EMMC` expansion headers
- `cpld_ice40.kicad_sch` — `ICE40UP5K` CPLD/FPGA, SPI Flash, oscillator, headers, and RV1106 upgrade Path B
- `lcd_if.kicad_sch` — 25-pin FPC LCD connector (`J19`) and `MP3302` backlight driver (`U7`)
- `ai_debug.kicad_sch` — `+3V3_DBG` LDO, `USB2514B1` hub, `STM32L452CEU6`, core power switch + `INA226`, `UART0` isolation, and CPLD upgrade Path A

## Companion Core Board

- Core board: [lanpinguo/rv1106g3_core](https://github.com/lanpinguo/rv1106g3_core)