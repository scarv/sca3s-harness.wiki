# [`scarv/sca3s-harness`](https://github.com/scarv/sca3s-harness) wiki

<!--- -------------------------------------------------------------------- --->

SCA3S involves various components, which can be visualised as follows

 <p>
 <img align='center' src='image/infrastructure.png'> 
</p>

with the numbered annotation referring to the recommended
[workflow](Workflow)
for marking use of it:

- [`scarv/sca3s-harness`](https://github.com/scarv/sca3s-harness)
  is termed the
  harness repository,
  whereas
  `${USER}/sca3s-harness`,
  which is a fork of
  [`scarv/sca3s-harness`](https://github.com/scarv/sca3s-harness),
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

- The primary use-cases for SCA3S involve acquiring then analysing one 
  or more trace data sets for a given target implementation; these use
  a specific, platform-independent
  [format](TraceFormat).

- [`scarv/sca3s-example`](https://github.com/scarv/sca3s-example)
  captures 
  an example target implementation which supports
  [AES-128](https://en.wikipedia.org/wiki/Advanced_Encryption_Standard)
  using the `block` kernel in `enc` (i.e., encryption) mode.

<!--- -------------------------------------------------------------------- --->
