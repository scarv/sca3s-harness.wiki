- Some targets in the top-level `Makefile` relate to management of the
  the working repository:

  - `repo-merge`
    merges changes in the template repository into working repository;
    doing so is important, in so far as a "stale" working repository
    may be rejected when used via
    [`sca3s.scarv.org`](https://sca3s.scarv.org).

  - `repo-hook`
    performs (post-clone) installation of a pre-commit
    [hook](https://git-scm.com/docs/githooks)
    (i.e., `${REPO_HOME}/.git/hooks/pre-commit`) which updates
    `${REPO_HOME}/README.md`
    to ensure any status icons (or [shields](https://shields.io)) are
    displayed for the correct branch in the working repository; doing
    so is important, for example, to accurately reflect the working
    repository status when used via
    [`sca3s.scarv.org`](https://sca3s.scarv.org).

- The
  `CONTEXT`
  environment variable specifies the
  build context
  within which the build process is executed:

  | Context              | Description                                                                     |
  | :------------------- | :------------------------------------------------------------------------------ |
  | `native`             | The default, native build context                                               |
  | `docker`             | A containerised build context, offered by an architecture-specific Docker image |

- Up to a point, it is reasonable to view this mechanism as somewhat
  over-engineered.  In a sense it is, but, equally, there *are* some
  important motivations for supporting it.
  For example, a pre-built, i.e., containerised, tool-chain will be
  uniform across both local and remote use-cases outlined above: if
  you can build a target implementation locally via this mechanism,
  you can be confident it will *also* build remotely.

- Each architecture-specific Docker image is built using
  the content housed in
  [`${REPO_HOME}/src/docker`](./src/docker).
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