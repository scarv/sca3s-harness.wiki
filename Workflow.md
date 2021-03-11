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
  your target implementation will include 
  (the default is `block`);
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

<!--- -------------------------------------------------------------------- --->

# Step 4: build   target implementation

- Decide on the 
  [board](TargetImpBoard)
  your target implementation will be built for
  (the default is `giles`);
  set the associated environment variable, e.g.,

  ```sh
  export BOARD="giles"
  ```

- Decide on the 
  [build context](BuildSystem)
  (the default is `docker`);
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

# Step 5: commit  target implementation

- Execute

  ```sh
  make         update
  ```

  to fetch and merge any changes from the upstream harness repository:
  it is important to do so, because a "stale" user repository might be 
  rejected when later used.

- Execute

  ```sh
  git commit --all --message="updated target implementation"
  git push
  ```    

  to commit and push all changes.

<!--- -------------------------------------------------------------------- --->

# Step 6: use     target implementation

## Local

## Remote, via web-based UI

## Remote, via           CI

[Continuous Integration (CI)](https://en.wikipedia.org/wiki/Continuous_integration)

## Remote, via contest

<!--- -------------------------------------------------------------------- --->
