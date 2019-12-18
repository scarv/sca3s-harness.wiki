- The
  `KERNEL`
  environment variable specifies the
  target implementation
  type:

  | `KERNEL`                | `KERNEL_NAMEOF`         | `KERNEL_MODEOF`         | Description                                                                                                                                         |
  | :---------------------- | :---------------------- | :---------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------- |
  | `generic`               |                         |                         | A   generic                                                           function                                                                      |
  | `block`                 | `generic`               | `KERNEL_MODEOF_ENC`     | A   generic                                                           [block cipher](https://en.wikipedia.org/wiki/Block_cipher) in encryption mode |
  | `block`                 | `generic`               | `KERNEL_MODEOF_DEC`     | A   generic                                                           [block cipher](https://en.wikipedia.org/wiki/Block_cipher) in decryption mode |
  | `block`                 | `aes`                   | `KERNEL_MODEOF_ENC`     | The [AES](https://en.wikipedia.org/wiki/Advanced_Encryption_Standard) [block cipher](https://en.wikipedia.org/wiki/Block_cipher) in encryption mode |
  | `block`                 | `aes`                   | `KERNEL_MODEOF_DEC`     | The [AES](https://en.wikipedia.org/wiki/Advanced_Encryption_Standard) [block cipher](https://en.wikipedia.org/wiki/Block_cipher) in decryption mode |
