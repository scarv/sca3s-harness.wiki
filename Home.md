# [`scarv/sca3s-harness`](https://github.com/scarv/sca3s-harness) wiki

<!--- -------------------------------------------------------------------- --->

The SCA3s system can be visualised as follows:

-   `scarv/sca3s-harness`
  is termed the
  harness repository.

-  `${USER}/sca3s-harness,
  which is a fork of
     `scarv/sca3s-harness,
  is termed the
  user    repository: 
  `${USER}` denotes the 
  [GitHub](https://github.com)
  username of the owner.

- Both the 
  harness repository
  and
  user    repository
  are hosted on 
  [GitHub](https://github.com);
  the latter is cloned by the user, in order to then develop their 
  target implementation locally.

- A target implementation is the combination of three components,
  namely

  1. a [kernel](TargetImpKernel),
     i.e., the functionality of interest,
  2. a  [board](TargetImpBoard),
     i.e., infrastructure related to the platform said functionality is executed on,
     and
  3. a [driver](TargetImpDriver),
     which uses the board infrastructure to provide a 
     [UART](https://en.wikipedia.org/wiki/Universal_asynchronous_receiver-transmitter)-based 
     [CLI](https://en.wikipedia.org/wiki/Command-line_interface)
     interface between kernel and user.

  Note that one only need *develop* the first component: the latter 
  two components are *provided* as part of the harness repository.

<!--- -------------------------------------------------------------------- --->

# Step 1: create user repository

- *Either*

  - the GitHub CLI, 
    e.g.,
  
    ```sh
    gh repo fork ssh://git@github.com/scarv/sca3s-harness.git --clone='false'
    ```
  
    *or*
  
  - the GitHub  UI:
  
    - [fork](https://help.github.com/en/articles/fork-a-repo) it,
      or
    - use it as a [template](https://help.github.com/en/articles/creating-a-repository-from-a-template).
  
<!--- -------------------------------------------------------------------- --->

# Step 2: clone  user repository

- *Either* use

  - the GitHub CLI,
  
    ```sh
    gh repo clone sca3s-harness ./sca3s-harness
    ```
  
    noting that in the example above, it is possible to clone the 
    repository at the same time as creating the fork,
    *or*
  
  - git itself:
  
    ```sh
    git clone ssh://git@github.com/${USER}/sca3s-harness.git ./sca3s-harness
    ```

- Execute

  ```
  cd ./sca3s-harness
  source ./bin/conf.sh
  ```
  
  to configure the environment.
  For example, you should find that the
  `REPO_HOME`
  environment variable is set appropriately.

<!--- -------------------------------------------------------------------- --->

# Step 3: develop target implementation

- Decide on the 
  [kernel](TargetImpKernel)
  your target implementation will include;
  set the associated environment variable, e.g.,

  ```sh
  export KERNEL="block"
  ```

- Edit

  ```sh
  ${REPO_HOME}/src/sca3s/harness/kernel/${KERNEL}/kernel_imp.h
  ```

  to specify parameters for the target implementation.

- Edit

  ```sh
  ${REPO_HOME}/src/sca3s/harness/kernel/${KERNEL}/kernel_imp.c
  ```

  to complete the target implementation itself.

- Execute

  ```sh
  git commit --all --message="updated target implementation"
  git push
  ```    

  to commit and push any changes.

<!--- -------------------------------------------------------------------- --->

# Step 4: build   target implementation

- Decide on the 
  [board](TargetImpBoard)
  your target implementation will be built for;
  set the associated environment variable, e.g.,

  ```sh
  export BOARD="native"
  ```

- Decide on the 
  [build context](BuildSystem);
  set the associated environment variable, e.g.,

  ```sh
  export CONTEXT="docker"
  ```

- *Either*

  1. for a native       build context,
     execute

     ```sh
     make      clean-harness
     make deps-fetch-harness
     make deps-build-harness
     make      build-harness
     ```

     *or*

  2. for a Docker-based build context,
     execute

     ```sh
     make      clean-harness
     make      build-harness
     ```

  which, *if* the build succeeds, should produce associated artifacts in
  `${REPO_HOME}/build/${BOARD}`.

<!--- -------------------------------------------------------------------- --->

# Step 5: use     target implementation

## Local

## Remote, via web-based UI

## Remote, via           CI

## Remote, via contest

<!--- -------------------------------------------------------------------- --->
