<!--- -------------------------------------------------------------------- --->

- The
  `BOARD`
  environment variable specifies the
  board
  type:

  | `BOARD`                                                                     | Description                                                                                                                                         |
  | :-------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------- |
  | `native`                                                                    | A simulated hardware-agnostic                                                      device, as supported by native execution (e.g., for testing and debugging purposes)                                                |
  | `giles`                                                                     | A simulated ARM   [Cortex-M0 ](https://en.wikipedia.org/wiki/ARM_Cortex-M)         device, as supported by [GILES](https://github.com/sca-research/GILES)                                                             |
  | `scale/atmega328p`                                                          | A concrete  Atmel [AVR       ](https://en.wikipedia.org/wiki/AVR_microcontrollers) device, mounted on a [SCALE](https://github.com/danpage/scale-hw/target/atmega328p)                             based target board |
  | `scale/lpc812m101jdh16`                                                     | A concrete  ARM   [Cortex-M0+](https://en.wikipedia.org/wiki/ARM_Cortex-M)         device, mounted on a [SCALE](https://github.com/danpage/scale-hw/target/lpc812m101jdh16)                        based target board |
  | `scale/lpc1114fn28`                                                         | A concrete  ARM   [Cortex-M0 ](https://en.wikipedia.org/wiki/ARM_Cortex-M)         device, mounted on a [SCALE](https://github.com/danpage/scale-hw/target/lpc1114fn28)                            based target board |
  | `scale/lpc1313fbd48`                                                        | A concrete  ARM   [Cortex-M3 ](https://en.wikipedia.org/wiki/ARM_Cortex-M)         device, mounted on a [SCALE](https://github.com/danpage/scale-hw/target/lpc1313fbd48)                           based target board |
  | `cw308/stm32f071rbt6`                                                       | A concrete  ARM   [Cortex-M0 ](https://en.wikipedia.org/wiki/ARM_Cortex-M)         device, mounted on a [ChipWhisperer CW308 (or UFO)](https://rtfm.newae.com/Targets/UFO%20Targets/CW308T-STM32F) based target board |
  | `cw308/stm32f405rgt6`                                                       | A concrete  ARM   [Cortex-M4 ](https://en.wikipedia.org/wiki/ARM_Cortex-M)         device, mounted on a [ChipWhisperer CW308 (or UFO)](https://rtfm.newae.com/Targets/UFO%20Targets/CW308T-STM32F) based target board |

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
