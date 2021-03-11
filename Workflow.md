<!--- -------------------------------------------------------------------- --->

# Step 1: create user repository

- *Either*

  - the 
    [GitHub CLI](https://github.com/cli/cli), 
    e.g.,
  
    ```sh
    gh repo fork ssh://git@github.com/scarv/sca3s-harness.git --clone='false'
    ```
  
    *or*
  
  - the 
    [GitHub  UI](https://github.com),
    e.g., by
  
    - [forking](https://help.github.com/en/articles/fork-a-repo) it,
      or
    - using it as a [template](https://help.github.com/en/articles/creating-a-repository-from-a-template).
  
<!--- -------------------------------------------------------------------- --->

# Step 2: clone  user repository

- *Either* use

  - the 
    [GitHub CLI](https://github.com/cli/cli), 
    e.g.,

    ```sh
    gh repo clone sca3s-harness ./sca3s-harness
    ```
  
    noting that in the example above, it is possible to clone the 
    repository at the same time as creating the fork,
    *or*
  
  - [git](https://git-scm.com)
    itself, 
    e.g.,
  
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

  to specify parameters for the target implementation,
  noting that

  ```sh
  ${REPO_HOME}/src/sca3s/harness/kernel/${KERNEL}/kernel_imp.h_harness
  ```

  is part of the provided harness and should remain unchanged.

- Edit

  ```sh
  ${REPO_HOME}/src/sca3s/harness/kernel/${KERNEL}/kernel_imp.c
  ```

  to complete the target implementation itself,
  noting that

  ```sh
  ${REPO_HOME}/src/sca3s/harness/kernel/${KERNEL}/kernel_imp.c_harness
  ```

  is part of the provided harness and should remain unchanged.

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

## Remote

- Install

  `Settings\Applications\Installed GitHub Apps`

    manual,    web-based

## Remote: automatic, commit-based

- automatic use is driven by a commit into the user repository

- Because there is no opportunity for manual control, the file

  ```sh
  ${REPO_HOME}/sca3s.json
  ```

  is used to capture configuration, e.g., environment variables, which
  would otherwise be set manually.  For example, the default content

  ```
  { "BOARD" : "giles", "KERNEL" : "block", "CONF" : "" }
  ```

  means that automated use will match a case where the 
  `BOARD`
  and
  `KERNEL`
  environment variables are manually set as above.

### CI

- [Continuous Integration (CI)](https://en.wikipedia.org/wiki/Continuous_integration)

- Edit

  ```sh
  ${REPO_HOME}/sca3s.json
  ```

  to specify the configuration.

- Execute

  ```sh
  git checkout -b sca3s-ci
  ```

  to create a new branch.

- Execute

  ```sh
  git commit --all --message="updated target implementation => CI"
  git push
  ```    

  to commit and push all changes, and thereby trigger use.

### Contest

- check what the contest identifier is `${CONTEST}`

- Edit

  ```sh
  ${REPO_HOME}/sca3s.json
  ```

  to specify the configuration.

- Execute

  ```sh
  git checkout -b sca3s-${CONTEST}
  ```

  to create a new branch.

- Execute

  ```sh
  git commit --all --message="updated target implementation => contest"
  git push
  ```    

  to commit and push all changes, and thereby trigger use.

<!--- -------------------------------------------------------------------- --->
