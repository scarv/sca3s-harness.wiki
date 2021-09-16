<!--- -------------------------------------------------------------------- --->

## Contact

- raise an
  [issue](https://github.com/scarv/sca3s-harness/issues),
- raise a
  [pull request](https://github.com/scarv/sca3s-harness/pulls),
- drop us an 
  [email](mailto:sca3s@scarv.org).

<!--- -------------------------------------------------------------------- --->

## Conditions

[SCA3S](https://github.com/scarv/sca3s)
is supported by a
[research project](https://www.scarv.org):
it *isn't* a commercial service or product.

- The static  components of 
  [SCA3S](https://github.com/scarv/sca3s),
  e.g., the content of various repositories,
  are typically made available under an open-source
  [MIT License](https://opensource.org/licenses/MIT).

- The dynamic components of 
  [SCA3S](https://github.com/scarv/sca3s),
  i.e., the front- and back-ends accessible via the web-based interface and/or API,
  are provided gratis and so on an as is basis:
  we make no guarantees regarding availability, functionality, nor support, 
  so users should assume some standard disclaimers
  (e.g., "use at your own risk", "we accept no liability")
  apply.

- Funding associated with the
  [research project](https://www.scarv.org)
  lasts until 31/01/23, at which point both of the above will go
  [end-of-life](https://en.wikipedia.org/wiki/End-of-life_product).

<!--- -------------------------------------------------------------------- --->

## Concepts

[SCA3S](https://github.com/scarv/sca3s)
involves various components, which can be visualised as follows

 <p>
 <img align='center' src='image/infrastructure.png'> 
</p>

with the numbered annotation referring to the recommended
[workflow](Workflow)
for making use of it:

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

- The primary use-cases for 
  [SCA3S](https://github.com/scarv/sca3s)
  involve acquiring then analysing one or more trace data sets for a 
  given target implementation; these use a platform-independent
  [format](TraceFormat)
  based on
  [HDF5](https://en.wikipedia.org/wiki/Hierarchical_Data_Format).

- The
  `example/block/aes`
  branch of
  [`scarv/sca3s-example`](https://github.com/scarv/sca3s-example)
  captures 
  an example target implementation which supports
  [AES-128](https://en.wikipedia.org/wiki/Advanced_Encryption_Standard)
  using the `block` kernel in `enc` (i.e., encryption) mode.

<!--- -------------------------------------------------------------------- --->
