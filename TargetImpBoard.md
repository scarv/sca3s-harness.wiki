<!--- -------------------------------------------------------------------- --->

- The
  `BOARD`
  environment variable specifies the
  board
  type:

  | `BOARD`                 | Class            | Family                              | Core                                                             | Model                                                                                                                               | ISA                                                 | Host                                                                                       |
  | :---------------------- | :--------------- | :---------------------------------- | :--------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------- | :-------------------------------------------------- | :----------------------------------------------------------------------------------------- |
  | `native`                | Simulation       |                                     |                                                                  |                                                                                                                                     |                                                     |                                                                                            |
  | `giles`                 | Simulation       |    [ARM](https://www.arm.com)       | [Cortex-M0 ](https://en.wikipedia.org/wiki/ARM_Cortex-M)         | [STM32F030R8T6  ](https://www.st.com/resource/en/datasheet/dm00088500.pdf)                                                          | ARMv6-M                                             | [GILES](https://github.com/sca-research/GILES)                                             |
  | `scale/atmega328p`      | ASIC             |  [Atmel](https://www.microchip.com) | [AVR       ](https://en.wikipedia.org/wiki/AVR_microcontrollers) | [ATmega328P     ](https://ww1.microchip.com/downloads/en/DeviceDoc/Atmel-7810-Automotive-Microcontrollers-ATmega328P_Datasheet.pdf) | AVR                                                 | [SCALE](https://github.com/danpage/scale-hw/target/atmega328p)                             |
  | `scale/lpc812m101jdh16` | ASIC             |    [ARM](https://www.arm.com)       | [Cortex-M0+](https://en.wikipedia.org/wiki/ARM_Cortex-M)         | [LPC812M101JDH16](https://www.nxp.com/docs/en/data-sheet/LPC81XM.pdf)                                                               | ARMv6-M                                             | [SCALE](https://github.com/danpage/scale-hw/target/lpc812m101jdh16)                        |
  | `scale/lpc1114fn28`     | ASIC             |    [ARM](https://www.arm.com)       | [Cortex-M0 ](https://en.wikipedia.org/wiki/ARM_Cortex-M)         | [LPC1114FN28    ](https://www.nxp.com/docs/en/data-sheet/LPC111X.pdf)                                                               | ARMv6-M                                             | [SCALE](https://github.com/danpage/scale-hw/target/lpc1114fn28)                            |
  | `scale/lpc1313fbd48`    | ASIC             |    [ARM](https://www.arm.com)       | [Cortex-M3 ](https://en.wikipedia.org/wiki/ARM_Cortex-M)         | [LPC1313FBD48   ](https://www.nxp.com/docs/en/data-sheet/LPC1311_13_42_43.pdf)                                                      | ARMv7-M                                             | [SCALE](https://github.com/danpage/scale-hw/target/lpc1313fbd48)                           |
  | `cw308/stm32f071rbt6`   | ASIC             |    [ARM](https://www.arm.com)       | [Cortex-M0 ](https://en.wikipedia.org/wiki/ARM_Cortex-M)         | [STM32F071RBT6  ](https://www.st.com/resource/en/datasheet/dm00098745.pdf)                                                          | ARMv6-M                                             | [ChipWhisperer CW308 (or UFO)](https://rtfm.newae.com/Targets/UFO%20Targets/CW308T-STM32F) |
  | `cw308/stm32f405rgt6`   | ASIC             |    [ARM](https://www.arm.com)       | [Cortex-M4 ](https://en.wikipedia.org/wiki/ARM_Cortex-M)         | [STM32F405RGT5  ](https://www.st.com/resource/en/datasheet/dm00037051.pdf)                                                          | ARMv7E-M                                            | [ChipWhisperer CW308 (or UFO)](https://rtfm.newae.com/Targets/UFO%20Targets/CW308T-STM32F) |
  | `sasebo/scarv/riscv`    | FPGA             | [RISC-V](https://riscv.org)         | [SCARV     ](https://github.com/scarv/scarv)                     |                                                                                                                                     | RV32IMC                                             | [SASEBO GIII](http://satoh.cs.uec.ac.jp/SAKURA/hardware/SAKURA-X.html) (or SAKURA-X)       |
  | `sasebo/scarv/xcrypto`  | FPGA             | [RISC-V](https://riscv.org)         | [SCARV     ](https://github.com/scarv/scarv)                     |                                                                                                                                     | RV32IMC+[XCrypto](https://github.com/scarv/xcrypto) | [SASEBO GIII](http://satoh.cs.uec.ac.jp/SAKURA/hardware/SAKURA-X.html) (or SAKURA-X)       |

- Each
  board
  requires several configuration files:

  1. `${REPO_HOME}/src/sca3s/harness/board/${BOARD}/Dockerfile.in`,
     which specifies a build script                        for the
     [Docker](https://www.docker.com)
     build context,
  2. `${REPO_HOME}/src/sca3s/harness/board/${BOARD}/conf.mk_docker`,
     which specifies configuration, to the build system, about the
     [Docker](https://www.docker.com)
     build context,
  3. `${REPO_HOME}/src/sca3s/harness/board/${BOARD}/conf.mk_target`
     which specifies configuration, to the build system, about the
     target implementation,
  4. `${REPO_HOME}/src/sca3s/harness/board/${BOARD}/conf.mk_deps`
     which specifies configuration, to the build system, about the
     target implementation dependencies.

<!--- -------------------------------------------------------------------- --->
