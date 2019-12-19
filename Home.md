# [`scarv/sca3s-harness`](https://github.com/scarv/sca3s-harness) [wiki](https://en.wikipedia.org/wiki/Wiki)

## Developing a target implementation 

- Details of the [build system](BuildSystem),
  including the
  `CONTEXT` 
  and 
  `DEPS` 
  environment variables.

- Details of the target implementation, 
  including the 
  `KERNEL` 
  and 
  `BOARD` 
  environment variables.
  A given target implementation the combination of three components,
  namely

  1. a [kernel](Kernel),
     i.e., the functionality of interest,
  2. a [board](Board),
     i.e., the platform said functionality is executed on,
     and
  3. a [driver](Driver),
     which provides a 
     [UART](https://en.wikipedia.org/wiki/Universal_asynchronous_receiver-transmitter)-based 
     [CLI](https://en.wikipedia.org/wiki/Command-line_interface)
     interface to the kernel when executed on the board.

  Note that one only need develop the first component: the latter two
  components are provided by the harness.

## Using      a target implementation 