<!--- -------------------------------------------------------------------- --->

## Overview

- The file

  ```sh
  ${REPO_HOME}/sca3s.json
  ```

  is used to configure the 
  [build system](BuildSystem)
  in scenarios where there is no interaction with the user: examples
  include use of the commit-based interface to CI and contests.

- The content is formatted as a
  [JSON](https://en.wikipedia.org/wiki/JSON)
  object, fields within which relate to environment variables, which 
  would otherwise be set manually:

  | Field    | Purpose                                                                   |
  | :------- | :------------------------------------------------------------------------ |
  | `BOARD`  | Specify the                 [board](TargetImpBoard)  type                 |
  | `KERNEL` | Specify the [target implementation](TargetImpKernel) type                 |
  | `CONF`   | Specify any [target implementation](TargetImpKernel) compilation options  |

<!--- -------------------------------------------------------------------- --->

## Example

- The default content

  ```json
  { "BOARD" : "giles", "KERNEL" : "block", "CONF" : "" }
  ```

  mirrors the environment variable defaults in `${REPO_HOME}/Makefile`.

<!--- -------------------------------------------------------------------- --->
