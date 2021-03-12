<!--- -------------------------------------------------------------------- --->

# Step 1: enroll

- Navigate to the 
  [SCA3S web-based interface](https://sca3s.scarv.org);
  your login credentials are tied to your
  [GitHub](https://github.com)
  account.

- The first time you try to log in, you'll be prompted to install and 
  authorise a
  [GitHub App](https://github.com/apps/sca3s):
  this connects
  the SCA3S infrastructure to your
  [GitHub](https://github.com)
  account, e.g., allowing access to your repositories.
  
- You can verify the app has been installed, and, e.g., configure the
  access scope, via your
  [GitHub settings](https://github.com/settings/installations).

<!--- -------------------------------------------------------------------- --->

# Step 2: create user repository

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

# Step 3: clone  user repository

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

# Step 4: develop target implementation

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

# Step 5: build   target implementation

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

  1. for a Docker-based build context,
     execute

     ```sh
     make      clean-harness
     make      build-harness
     ```

     *or*

  2. for a native       build context,
     execute

     ```sh
     make      clean-harness
     make deps-fetch-harness
     make deps-build-harness
     make      build-harness
     ```

  which, *if* the build succeeds, should produce associated artifacts in
  `${REPO_HOME}/build/${BOARD}`.

<!--- -------------------------------------------------------------------- --->

# Step 6: commit  target implementation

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

# Step 7: use     target implementation

## Local

## Remote:    manual,    web-based interface

- Navigate to the 
  [SCA3S web-based interface](https://sca3s.scarv.org).

## Remote: automatic, commit-based interface

- Automatic use is triggered by a commit into a specific branch in the 
  user repository.  There are two use-cases to consider, which involve 
  the same mechanism and workflow, from a user perspective, but yield
  different outcomes:

  1. Submission of the target implementation to a
     [CI](https://en.wikipedia.org/wiki/Continuous_integration)-like
     process.
     This use-case means setting the branch identifier to 

     ```sh
     export BRANCH="sca3s-ci"
     ```

     Note that CI is only possible for some kernels in some modes.

  2. Submission of the target implementation to a
     [CTF](https://en.wikipedia.org/wiki/Capture_the_flag)-like
     contest.
     This use-case means setting the branch identifier to 

     ```sh
     export BRANCH="sca3s-${CONTEST}"
     ```

     where `${CONTEST}` denotes the contest name.

- Because there is no interaction with the user, the file

  ```sh
  ${REPO_HOME}/sca3s.json
  ```

  is used to capture configuration, e.g., environment variables, which
  would otherwise be set manually.  For example, the default content

  ```json
  { "BOARD" : "giles", "KERNEL" : "block", "CONF" : "" }
  ```

  means that automated use will match a case where the 
  `BOARD`
  and
  `KERNEL`
  environment variables are manually set as above.
  Note that a contest-based branch, may cause such configuration to be
  overridden; the contest itself may relate to a specific board and/or 
  kernel, for example, and therefore override those fields.

- For example:

  - Edit
  
    ```sh
    ${REPO_HOME}/sca3s.json
    ```
  
    to specify the configuration.
  
  - Execute
  
    ```sh
    git checkout -b ${BRANCH}
    ```
  
    to create a new branch.
  
  - Execute
  
    ```sh
    git commit --all --message="updated target implementation"
    git push
    ```    
  
    to commit and push all changes, 
    and thereby trigger use.

<!--- -------------------------------------------------------------------- --->
