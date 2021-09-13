<!--- -------------------------------------------------------------------- --->

## Overview

- The model of communication between a user and the target implementation
  is illustrated by the following:

  ```
  +----------------------+               +----------------------+
  |         user         |               |        target        |
  +----------------------+               +----------------------+
  |                      | ---- req  --> |                      |
  |                      |               | driver <----> kernel |
  |                      | <--- ack ---- |                      |
  +----------------------+               +----------------------+
  ```

  That is, interaction proceeds synchronously driven by a command:

  - the user   transmits a  req(uest)         string to the target,
  - the target performs some computation,  
  - the target transmits an ack(nowledgement) string to the   user.

- Although less efficient, the protocol used is intentionally text-based 
  (vs. binary-based) and hence human-readable *and* human-writable: in
  *concept* at least, it is similar to the 
  ChipWhisperer
  [SimpleSerial](https://wiki.newae.com/SimpleSerial)
  protocol.

- Any binary data is communicated using a string composed of

  - the sequence length `n`
  - a colon separator, and
  - the sequence        `x`

  noting that `n` and each element of `x` is represented as a 2-character
  hexadecimal byte; elements in `x` are presented in little-endian order.
  For example,
  `04:01234567`
  denotes an sequence of bytes where
  `n` equals `0x04`
  and
  `x` equals `{ 0x01, 0x23, 0x45, 0x67 }`
  and so
  `x[ 0 ]` equals `0x01`,
  `x[ 1 ]` equals `0x23`,
  `x[ 2 ]` equals `0x45`,
  and
  `x[ 3 ]` equals `0x67`.

- The kernel state is reflected by a set of named registers:

  - There are a set of kernel-agnostic registers:
    for example, all kernels support 

    - `fec`,
      a register that contains the function exit code,
    - `fcc`,
      a register that contains the function cycle count,
    - `esr`
      a register that contains the externally supplied randomness.

  - There are a set of kernel-specific registers: 
    for example, the `block` (i.e., block cipher) kernel supports

    - `k`,
      a register that contains the cipher key,
    - `m`,
      a register that contains the  plaintext data,
    - `c`,
      a register that contains the ciphertext data.

  - The identifier string for a register is a sequence of characters from

    - `>`
      to denote an  input            register (i.e., which is written into),
    - `<`
      to denote an output            register (i.e., which is read    from),
    - `#`
      to denote a  variable-size     register,
    - `$`
      to denote a  security-critical register (e.g., key material),

    noting that

    - the order of characters is irrelevant: `<#` is equivalent to `#<`,
      for example,
    - a given register can have *both* input *and* output roles, i.e., can
      include `>`, `<`, *or* `><`.

- The driver supports the following command set:

  - Query identifier string                   or "`typeof`" for a register.
    - `req` syntax: `?data ${REGISTER}`
    - `ack` syntax: `-` on failure, or `+${STRING}`       on success

  - Query allocated size (measured in bytes), or "`sizeof`" for a register.
    - `req` syntax: `|data ${REGISTER}`
    - `ack` syntax: `-` on failure, or `+${VALUE}`        on success

  - Query used      size (measured in bytes), or "`usedof`" for a register.
    - `req` syntax: `#data ${REGISTER}`
    - `ack` syntax: `-` on failure, or `+${VALUE}`        on success

  - Write content into a register.
    - `req` syntax: `>data ${REGISTER} ${VALUE}`
    - `ack` syntax: `-` on failure, or `+`                on success

  - Read  content from a register.
    - `req` syntax: `<data ${REGISTER}`
    - `ack` syntax: `-` on failure, or `+${VALUE}`        on success

  - Query identifier string for                     the kernel.
    - `req` syntax: `?kernel`
    - `ack` syntax: `-` on failure, or `+${STRING}`       on success

  - Query writable data     for (i.e.,  input into) the kernel.
    - `req` syntax: `>kernel`
    - `ack` syntax: `-` on failure, or `+${REGISTER},...` on success

  - Query readable data     for (i.e., output from) the kernel.
    - `req` syntax: `<kernel`
    - `ack` syntax: `-` on failure, or `+${REGISTER},...` on success

  - Execute the kernel prologue (by default once, but multiple times where specified by optional argument).
    - `req` syntax: `!kernel_prologue [${INT}]`
    - `ack` syntax: `-` on failure, or `+`                on success
  
  - Execute the kernel          (by default once, but multiple times where specified by optional argument).
    - `req` syntax: `!kernel          [${INT}]`
    - `ack` syntax: `-` on failure, or `+`                on success
  
  - Execute the kernel epilogue (by default once, but multiple times where specified by optional argument).
    - `req` syntax: `!kernel_epilogue [${INT}]`
    - `ack` syntax: `-` on failure, or `+`                on success
  
  - Execute a NOP               (by default once, but multiple times where specified by optional argument).
    - `req` syntax: `!kernel_nop      [${INT}]`
    - `ack` syntax: `-` on failure, or `+`                on success

<!--- -------------------------------------------------------------------- --->

## Example

Putting all of the above together, consider use of
[`scarv/sca3s-example`](https://github.com/scarv/sca3s-example)
an example target implementation which supports
[AES-128](https://en.wikipedia.org/wiki/Advanced_Encryption_Standard)
using the `block` kernel in encryption mode:

1. Query the kernel:

   ```
   ?kernel
   +0.1.0:block:aes:enc
   >kernel
   +esr,k,m
   <kernel
   +fec,fcc,c

   ?data k
   +>$
   |data k
   +01:10
   ?data m
   +>
   |data m
   +01:10
   ?data c
   +<
   |data c
   +01:10
   ```

2. Use   the kernel:

   ```
   >data k 10:000102030405060708090A0B0C0D0E0F
   +
   >data m 10:000102030405060708090A0B0C0D0E0F
   +
   !kernel_prologue
   +
   !kernel
   +
   !kernel_epilogue
   +
   <data c
   +10:0A940BB5416EF045F1C39458C653EA5A
   ```

<!--- -------------------------------------------------------------------- --->
