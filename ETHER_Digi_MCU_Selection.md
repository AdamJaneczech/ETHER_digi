# ETHER — Digi board: MCU platform selection

**Project:** 1 kW VHF/UHF power amplifier  
**Status:** Preliminary concept / decision pending  
**Date:** 2026-11-30

## 1. Context and requirements

The Digi board is the supervisory controller for the amplifier. The PA, RXTX, PSU and optional converter have their own local control electronics. The main MCU handles commands, telemetry, the local HMI, Ethernet (web interface, SCPI), CAT/USB, fan control and power sequencing. The original project concept (`ProjectConcept_v1.pdf`, pp. 2–5, 9–12) proposes SPI/I²C between modules; the final inter-module protocol remains open.

A **5–7 inch capacitive touchscreen with MIPI DSI** is highly desirable. A readable local interface is essential because the amplifier must remain operable without a reliable Ethernet/computer connection. The preferred starting resolution is 1024 × 600, with 1280 × 720 or 1280 × 800 as higher-resolution alternatives.

Critical subsystem protection is independent of the communication protocol: each subsystem should have a dedicated active-low fault / active-high health signal connected to a native MCU interrupt input and, preferably, directly to a hardware inhibit or enable circuit. LOW disables the relevant hazardous power/output path; the exact shutdown sequence must be defined with each subsystem team. A protocol may carry diagnostics but must not be required for protective shutdown.

## 2. Main findings

- **Display:** ESP32-P4 is particularly attractive because its two-lane MIPI DSI interface, graphics acceleration and in-package PSRAM suit a large, high-resolution HMI. STM32H747 also supports DSI, but the available lanes depend on the package.
- **Development maturity:** STM32 is preferred for familiar setup, extensive documentation, established tooling and validated reference designs. ESP-IDF is less familiar to the Digi team; allow time for its learning curve. ESP-IDF nevertheless offers integrated networking, FreeRTOS and useful LCD/GUI components.
- **Memory:** ESP32-P4 needs external program flash; STM32H747 has 2 MB integrated flash but will normally need external SDRAM for a large video-mode framebuffer. External serial flash may also be desirable on STM32 for fonts, GUI assets and firmware updates.
- **GPIO:** STM32 offers considerably more native GPIOs. ESP32-P4 may need expanders, which adds hardware/software complexity and is undesirable. Critical fault, enable and timing-sensitive signals must remain native or hardwired. Compare remaining pins after peripheral allocation, not only headline pin counts.
- **CAN:** STM32H747 supports CAN FD; ESP32-P4 supports classical CAN. The higher bandwidth and larger payload of CAN FD are useful but unlikely to be decisive for low-rate commands and telemetry.
- **PCB integration:** ESP32-P4's fine-pitch QFN, power requirements and DSI routing make chip-level integration demanding. Conversely, it avoids an external parallel SDRAM bus, potentially reducing routing complexity and digital emissions. STM32 LQFP is easier to inspect/rework, but a two-lane DSI STM32 may require a BGA package (or an LQFP208 part with lifecycle limitations). Neither design has yet been validated for EMC.

## 3. Technical comparison

STM32H7 is a family, not a single device. The reference here is **STM32H747** (2 MB flash variants), because it has a DSI host; H743/H755 have parallel LTDC but not native DSI. The ESP reference is **ESP32-P4NRW32X** (32 MB PSRAM, current silicon family). Specifications are chip-level unless stated otherwise.

| Parameter | ESP32-P4 | STM32H747 |
| --- | --- | --- |
| CPU architecture | 2 × 32-bit RISC-V HP cores + LP core | Arm Cortex-M7 + Cortex-M4 |
| Maximum CPU clocks | 400 MHz HP; 40 MHz LP (revision dependent) | 480 MHz M7; 240 MHz M4 |
| Internal working memory | 768 KiB HP L2 memory; 32 KiB LP SRAM; 8 KiB scratchpad | 1 MB SRAM nominal, split into several domains including TCM |
| Additional RAM | 32 MB in-package PSRAM on selected variant | External SDRAM through FMC; 16–32 MiB proposed |
| Program flash | External serial NOR; 16–32 MB proposed | 2 MB integrated dual-bank flash; optional external QSPI NOR |
| Native GPIO | 55 programmable GPIOs, including restricted/multiplexed pins | Package dependent; LQFP176 approx. 119 I/O (114 high-current I/O per ST); family maximum 168 |
| Chip package | QFN104, 10 × 10 mm | LQFP176, LQFP208, BGA and WLCSP options |
| MIPI DSI | 2 × 1.5 Gbit/s | 1 Gbit/s per lane; 1 or 2 exposed lanes depending on package |
| Parallel LCD | LCD controller | LTDC |
| Graphics acceleration | PPA, 2D-DMA, JPEG codec | DMA2D (Chrom-ART), JPEG codec |
| Ethernet | 10/100 MAC, external RMII PHY required | 10/100 MAC, external MII/RMII PHY required |
| CAN | 3 × TWAI, classical CAN (8-byte payload) | 2 × FDCAN, classical CAN and CAN FD (up to 64-byte FD payload) |
| SPI | 4 HP SPI blocks + LP SPI; some reserved for memory | 6 SPI peripherals |
| I²C | 2 HP I²C + LP I²C | 4 I²C peripherals |
| UART | 5 HP UART + LP UART | 4 USART + 4 UART |
| USB | USB 2.0 HS and FS OTG, integrated PHYs; USB Serial/JTAG | USB FS OTG + USB HS OTG (external ULPI PHY for HS operation) |
| PWM / timers / ADC | Available | Available; extensive timer and ADC options |
| Wireless | None on P4 itself (some dev boards include a radio coprocessor) | None |
| SDK / configuration | ESP-IDF, `idf.py`, CMake, Kconfig | STM32CubeH7, CubeMX, HAL/LL, CMake or generated IDE project |
| IDE | VS Code + ESP-IDF extension; Espressif IDE | STM32CubeIDE; VS Code and other supported toolchains |
| Debug | JTAG / USB Serial-JTAG | SWD / JTAG, ST-LINK |
| RTOS | FreeRTOS integrated into ESP-IDF (SMP on HP cores) | FreeRTOS or other RTOS; typically independent firmware per core if both used |
| GUI | LVGL, Espressif LCD drivers and BSPs | LVGL or TouchGFX, Cube/BSP drivers |
| Network software | lwIP, integrated HTTP server, WebSocket, NVS/OTA facilities | lwIP and application middleware; integration/configuration required |

Peripheral counts are not simultaneously usable GPIO assignments. RAM types have different access latency, bandwidth and DMA accessibility. Do not treat 32 MB PSRAM as equivalent to internal SRAM.

### Important STM32 package restriction

The **STM32H747IIT6 (LQFP176) exposes only DSI data lane 0 and the clock pair**, not data lane 1. This is visible in ST datasheet DS12930, Fig. 8 and the pin table. The LQFP208 and suitable BGA variants expose both data lanes. The STM32H747BIT6 (LQFP208) is listed by ST as not recommended for new designs; do not select it without resolving lifecycle concerns. The STM32H747XI BGA variant used on the Discovery board is an alternative to investigate for a new two-lane design.

This corrects the earlier assumption that the H747IIT6 was a two-lane DSI option. A one-lane panel might still work if the panel accepts one lane and the timing fits; the two-lane prototype modules below should not be assumed compatible with it.

Sources: [ESP32-P4 datasheet](https://documentation.espressif.com/esp32-p4_datasheet_en.html), [ESP-IDF TWAI documentation](https://docs.espressif.com/projects/esp-idf/en/latest/esp32p4/api-reference/peripherals/twai.html), [STM32H747 datasheet DS12930](https://www.st.com/resource/en/datasheet/dm00602212.pdf), [ST AN4860 DSI application note](https://www.st.com/resource/en/application_note/an4860-introduction-to-dsi-host-on-stm32-mcus-and-mpus-stmicroelectronics.pdf), [STM32H747II product page](https://www.st.com/en/microcontrollers-microprocessors/stm32h747ii.html), [Mouser package-specific I/O listing](https://eu.mouser.com/en/ProductDetail/STMicroelectronics/STM32H747IIT6?qs=vLWxofP3U2xlqCCuxmI1pQ%3D%3D), [STM32H747BI lifecycle](https://www.st.com/en/microcontrollers-microprocessors/stm32h747bi.html), [ESP-IDF guide](https://docs.espressif.com/projects/esp-idf/en/latest/esp32p4/), [STM32CubeIDE](https://www.st.com/en/development-tools/stm32cubeide.html).

### Display memory implications

| Landscape resolution | RGB565 single framebuffer | RGB565 double framebuffer | Active-pixel data rate, RGB565 at 60 Hz |
| --- | ---: | ---: | ---: |
| 800 × 480 | 0.73 MiB | 1.46 MiB | 0.369 Gbit/s |
| 1024 × 600 | 1.17 MiB | 2.34 MiB | 0.590 Gbit/s |
| 1280 × 720 | 1.76 MiB | 3.52 MiB | 0.885 Gbit/s |
| 1280 × 800 | 1.95 MiB | 3.91 MiB | 0.983 Gbit/s |

Values are calculated as width × height × bytes per pixel (and × refresh rate for throughput). Blanking, DSI packet overhead and other memory traffic are excluded. A 24-bit link requires 1.5× the listed bandwidth even if the framebuffer is RGB565; panel-supported formats must be checked. At 1024 × 600, even one full RGB565 framebuffer exceeds the H747's nominal internal RAM. External SDRAM is therefore the normal choice for continuous video-mode output. A 16-bit SDRAM bus typically requires around 35–40 traces, while P4's PSRAM is in-package. A display with onboard GRAM and a compatible command-mode implementation can change the memory requirement.

## 4. Development boards

| Board | Main features | Assessment |
| --- | --- | --- |
| [Waveshare ESP32-P4-Module-DEV-KIT, SKU 30560](https://www.waveshare.com/esp32-p4-module-dev-kit.htm?sku=30560) | P4 module, 32 MB PSRAM, 16 MB NOR flash, RJ45 Ethernet, two-lane DSI, USB HS OTG, GPIO header, microSD, C6 radio coprocessor | **Primary ESP32-P4 prototype candidate.** Base SKU is board-only; order the matching screen and FPC/power cables. Verify exposed GPIOs and actual silicon revision. [Board documentation](https://docs.waveshare.com/ESP32-P4-Module-DEV-KIT) |
| [Espressif ESP32-P4X-Function-EV-Board](https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32p4/esp32-p4x-function-ev-board/user_guide.html) | Current official P4 evaluation board, RJ45 Ethernet, DSI, 7-inch 1024 × 600 capacitive LCD and adapter, USB and GPIO headers | **Strong alternative for an end-to-end HMI prototype.** Manufacturer reference hardware and examples. Prefer the P4X board over the original EOL P4 Function EV Board. Includes a wireless coprocessor; not needed in final ETHER design. |
| [ST NUCLEO-H755ZI-Q](https://www.st.com/en/evaluation-tools/nucleo-h755zi-q.html) | H755 dual-core M7/M4, 2 MB flash, 1 MB RAM, RJ45 Ethernet, ST-LINK, Morpho/Zio headers, parallel LTDC at MCU level | **Closest useful Nucleo for logic/network/GPIO prototyping.** No native DSI and no populated external framebuffer SDRAM; not a direct equivalent for large DSI displays. Parallel LCD needs separate hardware and pin verification. |
| [ST STM32H747I-DISCO](https://www.st.com/en/evaluation-tools/stm32h747i-disco.html) | H747XI BGA, 32 MiB SDRAM (256 Mbit), external QSPI flash, RJ45, USB HS, ST-LINK, 4-inch 800 × 480 capacitive DSI LCD | **Closest STM32 equivalent for DSI and Ethernet prototyping.** Integrated panel is smaller than the final target, but useful for validating the graphics stack. A larger third-party DSI panel requires an adapter and firmware port. Check board revision, solder-bridge configuration and simultaneous peripheral availability. |

No H7 Nucleo with a ready-to-use native DSI connector, Ethernet and populated framebuffer memory was identified. The Discovery kit is the better STM32 match for this particular HMI requirement. CAN transceivers and test harnesses should be added as required; a CAN controller in the MCU does not itself provide the bus electrical interface.

A possible middle ground for the final PCB is the [Waveshare ESP32-P4-Core module](https://docs.waveshare.com/ESP32-P4-Core), which packages the P4, PSRAM and NOR flash and exposes signals through castellated pads. It avoids some bare-chip assembly work, but its pinout, EMC, supply and lifecycle still need evaluation. Unlike the selected development kit, this is a core-module option rather than a full evaluation board.

## 5. Candidate 5-inch and 7-inch MIPI DSI touchscreens

All three Waveshare screens below are commercially marketed prototyping modules with capacitive touch, rather than raw LCD glass or HDMI monitors. Product links are not live stock confirmations.

| Display | Native resolution | Features | Prototype compatibility |
| --- | --- | --- | --- |
| [Waveshare 5-DSI-TOUCH-A](https://www.waveshare.com/5-dsi-touch-a.htm) | 720 × 1280 (portrait; 1280 × 720 landscape) | 5-inch IPS, 5-point capacitive touch, optical bonding, DSI | P4 support documented; HX8394 driver in Waveshare software. Check cable and board profile. [Wiki](https://www.waveshare.com/wiki/5-DSI-TOUCH-A) |
| [Waveshare 7-DSI-TOUCH-C](https://www.waveshare.com/7-dsi-touch-c.htm) | 1024 × 600 (landscape) | 7-inch IPS, 5-point capacitive touch, software backlight adjustment | **Preferred initial screen**; manufacturer shows connection to P4 Module DEV KIT. [Wiki](https://www.waveshare.com/wiki/7-DSI-TOUCH-C) |
| [Waveshare 7-DSI-TOUCH-A](https://www.waveshare.com/7-dsi-touch-a.htm) | 720 × 1280 (portrait; 1280 × 720 landscape) | 7-inch IPS, 10-point capacitive touch, optical bonding | P4 support documented; ILI9881C driver. Also offered in a Waveshare P4 development kit bundle. [Wiki](https://www.waveshare.com/wiki/7-DSI-TOUCH-A) |
| Espressif 7-inch LCD accessory | 1024 × 600 | Capacitive touch, DSI, adapter PCB and ribbon cable | Supplied with the [P4X Function EV Board](https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32p4/esp32-p4x-function-ev-board/user_guide.html); useful reference combination, not verified as separately orderable. |

Software starting points: [Waveshare P4 board support components](https://github.com/waveshareteam/Waveshare-ESP32-components), [DSI display overlays](https://github.com/waveshareteam/waveshare_boards/tree/main/boards/esp32_p4_dsi_overlay).

**STM32 compatibility:** these modules are candidates for a two-lane H747, not verified plug-and-play STM32 accessories. The ST Discovery display connector is not guaranteed to match a Waveshare FPC. Check DSI lane count/order, data rate, video mode, timings, initialization commands, pixel format, touch I²C and reset/interrupt wiring, backlight control, voltages and connector pinout. Portrait panels require software or hardware-assisted rotation of the image and touch coordinates. DSI is a protocol, not a universal connector standard.

For the final mechanical integration, confirm the screen's complete outer dimensions and rear PCB depth. The project front panel is 400 × 175 mm, with about 50 mm reserved for air intake and a preliminary front digital assembly depth of 30 mm (concept pp. 3–5). Prefer a module without a desktop enclosure if mounting directly to the amplifier.

## 6. Preliminary direction and next steps

Both platforms remain viable. ESP32-P4 has the stronger HMI/memory architecture; STM32H747 has the stronger GPIO/tooling/maturity case. Classical CAN is not expected to be a bottleneck for the supervisory controller, but communication architecture is still an open team decision.

Recommended first prototype: **Waveshare ESP32-P4-Module-DEV-KIT (30560) + 7-DSI-TOUCH-C (1024 × 600)**, or the official Espressif P4X kit as a bundled alternative. The STM32H747I-DISCO is the appropriate comparison prototype; NUCLEO-H755ZI-Q is useful if the initial focus is control and communication only.

- [ ] Define all subsystem signals and produce a native GPIO budget, including interrupt-capable inputs, Ethernet, fans and reserve pins.
- [ ] Perform exact package pin-multiplexing checks (including FMC/DSI on STM32 and dedicated/shared pins on P4).
- [ ] Bring up LVGL, touch and Ethernet concurrently; test worst-case UI responsiveness and memory bandwidth with simulated telemetry.
- [ ] Test standalone operation when Ethernet disconnects and verify that critical hardware shutdown works with a hung MCU.
- [ ] Agree on the module bus and fault/enable electrical interfaces with the subsystem teams.
- [ ] Review silicon errata, lifecycle, procurement, PCB assembly and EMC before schematic freeze. Disable unused Wi-Fi/Bluetooth coprocessors during RF tests.

**Decision status:** No final MCU, panel, bus or PCB layout has been selected. Hardware compatibility, actual stock, simultaneous pin assignments and EMC have not been bench-validated. The document records project preferences and preliminary engineering proposals rather than measured performance.
