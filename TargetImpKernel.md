<!--- -------------------------------------------------------------------- --->

- The
  `KERNEL`
  environment variable specifies the
  target implementation
  type:

  | `KERNEL`   | `KERNEL_NAMEOF`           | `KERNEL_MODEOF`     | Description                                                                                                                                                    | Supports CI |
  | :--------- | :------------------------ | :------------------ | :------------------------------------------------------------------------------------------------------------------------------------------------------------- | :---------- |
  | `aead`     | `KERNEL_NAMEOF_GENERIC`   | `KERNEL_MODEOF_ENC` | A   generic                                                           [AEAD cipher](https://en.wikipedia.org/wiki/Authenticated_encryption) in encryption mode | No          |
  | `aead`     | `KERNEL_NAMEOF_GENERIC`   | `KERNEL_MODEOF_DEC` | A   generic                                                           [AEAD cipher](https://en.wikipedia.org/wiki/Authenticated_encryption) in decryption mode | No          |
  | `block`    | `KERNEL_NAMEOF_GENERIC`   | `KERNEL_MODEOF_ENC` | A   generic                                                           [block cipher](https://en.wikipedia.org/wiki/Block_cipher)            in encryption mode | No          |
  | `block`    | `KERNEL_NAMEOF_GENERIC`   | `KERNEL_MODEOF_DEC` | A   generic                                                           [block cipher](https://en.wikipedia.org/wiki/Block_cipher)            in decryption mode | No          |
  | `block`    | `KERNEL_NAMEOF_AES`       | `KERNEL_MODEOF_ENC` | The [AES](https://en.wikipedia.org/wiki/Advanced_Encryption_Standard) [block cipher](https://en.wikipedia.org/wiki/Block_cipher)            in encryption mode | Yes         |
  | `block`    | `KERNEL_NAMEOF_AES`       | `KERNEL_MODEOF_DEC` | The [AES](https://en.wikipedia.org/wiki/Advanced_Encryption_Standard) [block cipher](https://en.wikipedia.org/wiki/Block_cipher)            in decryption mode | Yes         |
  | `function` |                           |                     | A   generic                                                           function, i.e., some `f` which, given `x`, computes `r = f( x )`                         | No          |
  | `hash`     | `KERNEL_NAMEOF_GENERIC`   |                     | A   generic                                                           [hash function](https://en.wikipedia.org/wiki/Cryptographic_hash_function)               | No          |
  | `hash`     | `KERNEL_NAMEOF_SHA_1`     |                     | The [SHA-1](https://en.wikipedia.org/wiki/SHA-1)                      [hash function](https://en.wikipedia.org/wiki/Cryptographic_hash_function)               | No          |
  | `hash`     | `KERNEL_NAMEOF_SHA_2_224` |                     | The [SHA-224](https://en.wikipedia.org/wiki/SHA-2)                    [hash function](https://en.wikipedia.org/wiki/Cryptographic_hash_function)               | No          |
  | `hash`     | `KERNEL_NAMEOF_SHA_2_256` |                     | The [SHA-256](https://en.wikipedia.org/wiki/SHA-2)                    [hash function](https://en.wikipedia.org/wiki/Cryptographic_hash_function)               | No          |
  | `hash`     | `KERNEL_NAMEOF_SHA_2_384` |                     | The [SHA-384](https://en.wikipedia.org/wiki/SHA-2)                    [hash function](https://en.wikipedia.org/wiki/Cryptographic_hash_function)               | No          |
  | `hash`     | `KERNEL_NAMEOF_SHA_2_512` |                     | The [SHA-512](https://en.wikipedia.org/wiki/SHA-2)                    [hash function](https://en.wikipedia.org/wiki/Cryptographic_hash_function)               | No          |

  noting that the last column specifies whether a given kernel in a
  given mode is supported by the CI process.

<!--- -------------------------------------------------------------------- --->
