<!--- -------------------------------------------------------------------- --->

## Overview

- The top-level `Makefile` can be used to drive common tasks, e.g.,

  | Command                   | Description
  | :------------------------ | :--------------------------------------------------------------- |
  | `make deps-fetch-harness` | fetch (i.e., download) the target implementation dependencies    |
  | `make deps-patch-harness` | patch                  the target implementation dependencies    |
  | `make deps-build-harness` | build                  the target implementation dependencies    |
  | `make      build-harness` | build                  the target implementation                 |
  | `make      clean-harness` | clean                  the target implementation                 |
  | `make update`             | fetch and merge any changes from the upstream harness repository |
  | `make doxygen`            | build the [Doxygen](http://www.doxygen.nl)-based documentation   |
  | `make spotless`           | remove *everything* built in `${REPO_HOME}/build`                |
    
- The
  `CONTEXT`
  environment variable specifies the
  build context
  within which the build process is executed:

  | Context  | Description                                                                                               |
  | :------- | :-------------------------------------------------------------------------------------------------------- |
  | `native` | The default, native build context                                                                         |
  | `docker` | A containerised build context, offered by an architecture-specific [Docker](https://www.docker.com) image |

  Up to a point, it is reasonable to view this mechanism as somewhat
  over-engineered.  In a sense it is, but, equally, there *are* some
  important motivations for supporting it.
  For example, a pre-built, i.e., containerised, tool-chain will be
  uniform across both local and remote use-cases outlined above: if
  you can build a target implementation locally via this mechanism,
  you can be confident it will *also* build remotely.

- Each architecture-specific 
  [Docker](https://www.docker.com)
  image is built using the content housed in
  `${REPO_HOME}/src/docker`.
  However,
  *there is no need to do this manually*:
  a pre-built image can (and will) be pulled from
  [Docker Hub](https://cloud.docker.com/u/scarv)
  by the build process as needed.

- Using the
  `native`
  build context implies
  a) the tool-chain,
     and
  b) any software dependencies (e.g., libraries)
  need to be installed manually.
  Building a target implementation is therefore achived by executing

  ```sh
  make CONTEXT="native"      clean-harness
  make CONTEXT="native" deps-fetch-harness
  make CONTEXT="native" deps-patch-harness
  make CONTEXT="native" deps-build-harness
  make CONTEXT="native"      build-harness
  ```

  assuming your `PATH` environment variable captures the tool-chain:
  the second and third steps will fetch (or download) and build the
  software dependencies for you.

- Using the
  `docker`
  build context implies
  a) the tool-chain,
     and
  b) any software dependencies (e.g., libraries)
  are installed within the associated container.
  Building a target implementation is therefore achieved by executing

  ```sh
  make CONTEXT="docker"      clean-harness
  make CONTEXT="docker"      build-harness
  ```

  alone.

- The
  `DEPS`
  environment variable controls where the software dependencies; it
  is set automatically by the build system, so, assuming you proceed
  as above, you can ignore it.

<!--- -------------------------------------------------------------------- --->
