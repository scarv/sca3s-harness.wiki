<!--- -------------------------------------------------------------------- --->

- The
  `KERNEL`
  environment variable specifies the
  target implementation
  type:

  | `KERNEL`                | `KERNEL_NAMEOF`         | `KERNEL_MODEOF`         | Description                                                                                                                                         | Supports CI |
  | :---------------------- | :---------------------- | :---------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------- | :---------- |
  | `function`              |                         |                         | A   generic function, i.e., some `f` which, given `x`, computes `r = f( x )`                                                                        | No          |
  | `block`                 | `generic`               | `KERNEL_MODEOF_ENC`     | A   generic                                                           [block cipher](https://en.wikipedia.org/wiki/Block_cipher) in encryption mode | No          |
  | `block`                 | `generic`               | `KERNEL_MODEOF_DEC`     | A   generic                                                           [block cipher](https://en.wikipedia.org/wiki/Block_cipher) in decryption mode | No          |
  | `block`                 | `aes`                   | `KERNEL_MODEOF_ENC`     | The [AES](https://en.wikipedia.org/wiki/Advanced_Encryption_Standard) [block cipher](https://en.wikipedia.org/wiki/Block_cipher) in encryption mode | Yes         |
  | `block`                 | `aes`                   | `KERNEL_MODEOF_DEC`     | The [AES](https://en.wikipedia.org/wiki/Advanced_Encryption_Standard) [block cipher](https://en.wikipedia.org/wiki/Block_cipher) in decryption mode | Yes         |

  noting that the last column specifies whether a given kernel in a
  given mode is supported by the CI process.

<!--- -------------------------------------------------------------------- --->
