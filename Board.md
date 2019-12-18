- The
  `BOARD`
  environment variable specifies the
  board
  type:

  | `BOARD`                                                                     | Description                                                                                                                                         |
  | :-------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------- |
  | `native`                                                                    | A hardware-agnostic, "simulated" board allowing a natively executable target implementation (e.g., for testing and debugging purposes)              |
  | `scale/atmega328p`                                                          | An [SCALE](https://github.com/danpage/scale-hw/target/atmega328p)      Atmel [AVR       ](https://en.wikipedia.org/wiki/AVR_microcontrollers) board |
  | `scale/lpc1114fn28`                                                         | An [SCALE](https://github.com/danpage/scale-hw/target/lpc1114fn28)     ARM   [Cortex-M0 ](https://en.wikipedia.org/wiki/ARM_Cortex-M)         board |
  | `scale/lpc1313fbd48`                                                        | An [SCALE](https://github.com/danpage/scale-hw/target/lpc1313fbd48)    ARM   [Cortex-M3 ](https://en.wikipedia.org/wiki/ARM_Cortex-M)         board |
  | `scale/lpc812m101jdh16`                                                     | An [SCALE](https://github.com/danpage/scale-hw/target/lpc812m101jdh16) ARM   [Cortex-M0+](https://en.wikipedia.org/wiki/ARM_Cortex-M)         board |

- Each
  board
  requires several configuration files:

  1. `${REPO_HOME}/src/sca3s/harness/board/${BOARD}/Dockerfile.in`,
     which specifies a build script                        for the Docker build context,
  2. `${REPO_HOME}/src/sca3s/harness/board/${BOARD}/conf.mk_docker`,
     which specifies configuration, to the build system, about the Docker build context,
  3. `${REPO_HOME}/src/sca3s/harness/board/${BOARD}/conf.mk_target`
     which specifies configuration, to the build system, about the target implementation,
  4. `${REPO_HOME}/src/sca3s/harness/board/${BOARD}/conf.mk_deps`
     which specifies configuration, to the build system, about the target implementation dependencies.
