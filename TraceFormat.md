<!--- -------------------------------------------------------------------- --->

- Although alternatives 
  (e.g., TRS as used by [Riscure](https://riscure.com))
  are supported in selected cases, by default 
  [SCA3S](https://github.com/scarv/sca3s)
  uses 
  [Hierarchical Data Format (HDF)](https://en.wikipedia.org/wiki/Hierarchical_Data_Format),
  specifically HDF5, as an on-disk storage format for trace data sets.
  Since the front- and back-end infrastructure is written in 
  [Python](https://www.python.org),
  they make use of the 
  [`h5py`](https://www.h5py.org)
  package.

- The contents of a given trace data set is sub-divided into various
  classes:

  1. Kernel-agnostic 
     [datasets](https://docs.h5py.org/en/stable/high/dataset.html):

     - `trace/trigger`:
       - type: an array of shape `( n, m )`, each element of which is of a type matching `signal_dtype`.
       - purpose: `fd[ 'trace/trigger' ][ i, j ]` 
                  is the 
                  `j`-th sample      (for `0 <= j < m`)
                  of a waveform associated with the
                  `i`-th acquisition (for `0 <= i < n`)
                  of the trigger.

     - `trace/signal`:
       - type: an array of shape `( n, m )`, each element of which is of a type matching `signal_dtype`.
       - purpose: `fd[ 'trace/signal'  ][ i, j ]` 
                  is the 
                  `j`-th sample      (for `0 <= j < m`)
                  of a waveform associated with the
                  `i`-th acquisition (for `0 <= i < n`)
                  of the  signal, e.g., the trace of power consumption.

     - `crop/trigger`:
       - type: an array of shape `( n, )`, each element of which is a [region reference](https://docs.h5py.org/en/stable/refs.html).
       - purpose: `fd[ 'crop/trigger'  ][ i ]` 
                  is a
                  region reference which "crops" 
                  `fd[ 'trace/trigger' ]`
                  to a period where the kernel is executed, i.e.,
                      the period where
                  `fd[ 'trace/trigger' ][ i ]` 
                  is high (or "armed").

     - `crop/signal`:
       - type: an array of shape `( n, )`, each element of which is a [region reference](https://docs.h5py.org/en/stable/refs.html).
       - purpose: `fd[ 'crop/signal'   ][ i ]` 
                  is a
                  region reference which "crops" 
                  `fd[ 'trace/signal'  ]`
                  to a period where the kernel is executed, i.e., 
                      the period where
                  `fd[ 'trace/trigger' ][ i ]` 
                  is high (or "armed").

     - `tvla/lhs`:
       - type: an array of shape `( n/2, )`, each element of which is of type `i8`.
       - purpose: for a TLVA-based acquisition policy, this is the set of 
                  `i` for which the `i`-th acquisition is part of the  left-hand set,
                  e.g., "fixed"  for a "fixed-vs-random" policy.

     - `tvla/rhs`:
       - type: an array of shape `( n/2, )`, each element of which is of type `i8`.
       - purpose: for a TLVA-based acquisition policy, this is the set of 
                  `i` for which the `i`-th acquisition is part of the right-hand set,
                  e.g., "random" for a "fixed-vs-random" policy.

     - `perf/cycle`:
       - type: an array of shape `( n, )`, each element of which is of type `<u8`.
       - purpose: `fd[ 'perf/cycle' ][ i ]`
                  records the time taken to execute the kernel
                  (or, more specifically, period where `trace/trigger` is high)
                  during the `i`-th acquisition,
                  per the
                  [Time Stamp Counter (TSC)](https://en.wikipedia.org/wiki/Time_Stamp_Counter).

     - `perf/duration`:
       - type: an array of shape `( n, )`, each element of which is of type `<f8`.
       - purpose: `fd[ 'perf/duration' ][ i ]`
                  records the time taken to execute the kernel
                  (or, more specifically, period where `trace/trigger` is high)
                  during the `i`-th acquisition, 
                  per the period where
                  `fd[ 'trace/trigger' ][ i ]` 
                  is high (or "armed").

  2. Kernel-agnostic 
     [attributes](https://docs.h5py.org/en/stable/high/attr.html):

     - `driver_id`:
       - type: `str`.
       - purpose: an identifier     for the driver used during acquisition
                  (as reported by [`?kernel_id`](TargetImpDriver)).

     - `driver_version`:
       - type: `str`.
       - purpose: a  version number for the driver used during acquisition
                  (as reported by [`?kernel_id`](TargetImpDriver)).

     - `kernel_id`: 
       - type: `str`.
       - purpose: an identifier     for the kernel used during acquisition
                  (as reported by [`?kernel_id`](TargetImpDriver)).

     - `kernel_io`:
       - type: `str` (more specifically, a `dict` encoded as a `str`).
       - purpose: a specification   for the kernel interface
                  (as reported by [`?kernel_data <`](TargetImpDriver) and [`?kernel_data >`](TargetImpDriver)).

     - `signal_dtype`:
       - type: `str`.
       - purpose: the data type of samples in each waveform.

     - `signal_samples`:
       - type: `<u8`.
       - purpose: the number of samples acquired per waveform.

     - `signal_resolution`:
       - type: `<u8`.
       - purpose: the acquisition resolution, i.e., number of bits used to represent each sample.

     - `signal_interval`:
       - type: `<f8`.
       - purpose: the acquisition   interval, i.e., time between samples.

     - `signal_duration`:
       - type: `<f8`.
       - purpose: the acquisition   duration, i.e., total time.

  3. Kernel-specific 
     [datasets](https://docs.h5py.org/en/stable/high/dataset.html):

     - `aead`

       - `k`:
         - type: an array of shape `( n, )`, each element of which is of type `B`.
         - purpose: `fd[ 'k' ][ i ]` 
                    is a sequence of bytes representing the 
                    cipher key
                    during the `i`-th acquisition.

       - `a`:
         - type: an array of shape `( n, )`, each element of which is of type `B`.
         - purpose: `fd[ 'a' ][ i ]` 
                    is a sequence of bytes representing the 
                    associated data
                    during the `i`-th acquisition.

       - `m`:
         - type: an array of shape `( n, )`, each element of which is of type `B`.
         - purpose: `fd[ 'r' ][ i ]` 
                    is a sequence of bytes representing the 
                     plaintext
                    during the `i`-th acquisition.

       - `c`:
         - type: an array of shape `( n, )`, each element of which is of type `B`.
         - purpose: `fd[ 'c' ][ i ]` 
                    is a sequence of bytes representing the 
                    ciphertext
                    during the `i`-th acquisition.

     - `block`

       - `k`:
         - type: an array of shape `( n, )`, each element of which is of type `B`.
         - purpose: `fd[ 'k' ][ i ]` 
                    is a sequence of bytes representing the 
                    cipher key
                    during the `i`-th acquisition.

       - `m`:
         - type: an array of shape `( n, )`, each element of which is of type `B`.
         - purpose: `fd[ 'r' ][ i ]` 
                    is a sequence of bytes representing the 
                     plaintext
                    during the `i`-th acquisition.

       - `c`:
         - type: an array of shape `( n, )`, each element of which is of type `B`.
         - purpose: `fd[ 'c' ][ i ]` 
                    is a sequence of bytes representing the 
                    ciphertext
                    during the `i`-th acquisition.

     - `function`

       - `x`:
         - type: an array of shape `( n, )`, each element of which is of type `B`.
         - purpose: `fd[ 'x' ][ i ]` 
                    is a sequence of bytes representing the 
                     input to   `r = f( x )`
                    during the `i`-th acquisition.

       - `r`:
         - type: an array of shape `( n, )`, each element of which is of type `B`.
         - purpose: `fd[ 'r' ][ i ]` 
                    is a sequence of bytes representing the 
                    output from `r = f( x )`
                    during the `i`-th acquisition.

     - `hash`

       - `m`:
         - type: an array of shape `( n, )`, each element of which is of type `B`.
         - purpose: `fd[ 'm' ][ i ]` 
                    is a sequence of bytes representing the 
                    message
                    during the `i`-th acquisition.

       - `d`:
         - type: an array of shape `( n, )`, each element of which is of type `B`.
         - purpose: `fd[ 'd' ][ i ]` 
                    is a sequence of bytes representing the 
                     digest
                    during the `i`-th acquisition.

  4. Kernel-specific
     [attributes](https://docs.h5py.org/en/stable/high/attr.html):

     - `aead`

       - `sizeof_k`
         - type: `<u8`.
         - purpose: the number of bytes in each `fd[ 'k' ][ i ]`.

       - `sizeof_a`
         - type: `<u8`.
         - purpose: the number of bytes in each `fd[ 'a' ][ i ]`.

       - `sizeof_m`
         - type: `<u8`.
         - purpose: the number of bytes in each `fd[ 'm' ][ i ]`.

       - `sizeof_c`
         - type: `<u8`.
         - purpose: the number of bytes in each `fd[ 'c' ][ i ]`.

     - `block`

       - `sizeof_k`
         - type: `<u8`.
         - purpose: the number of bytes in each `fd[ 'k' ][ i ]`.

       - `sizeof_m`
         - type: `<u8`.
         - purpose: the number of bytes in each `fd[ 'm' ][ i ]`.

       - `sizeof_c`
         - type: `<u8`.
         - purpose: the number of bytes in each `fd[ 'c' ][ i ]`.

     - `function`

       - `sizeof_x`
         - type: `<u8`.
         - purpose: the number of bytes in each `fd[ 'x' ][ i ]`.

       - `sizeof_r`
         - type: `<u8`.
         - purpose: the number of bytes in each `fd[ 'r' ][ i ]`.

     - `hash`

       - `sizeof_m`
         - type: `<u8`.
         - purpose: the number of bytes in each `fd[ 'm' ][ i ]`.

       - `sizeof_d`
         - type: `<u8`.
         - purpose: the number of bytes in each `fd[ 'd' ][ i ]`.

- For example, image you download the data set
  `${DATASET}.hdf5.gz`
  where
  `${DATASET}`
  denotes, e.g., the associated job identifier.  Having decompressed it 
  by executing

  ```sh
  gunzip ${DATASET}.hdf5.gz
  ```

  you can then execute an interactive
  [Python](https://www.python.org)
  shell

  ```sh
  python3  
  ```

  and proceed as follows:

  1. Import packages:

     ```python
     import binascii, h5py
     ```

  2. Open       data set:

     ```python
     fd = h5py.File( '${DATASET}.hdf5', 'r' )
     ```

  3. Inspect the driver and kernel identifiers:

     ```python
     fd.attrs[ 'driver_id' ]
     fd.attrs[ 'kernel_id' ]
     ```

  4. Inspect the size

     ```python
     fd.attrs[ 'sizeof_k' ]
     fd.attrs[ 'sizeof_m' ]
     fd.attrs[ 'sizeof_c' ]
     ```

     and (hexadecimal) value of the 

     ```python
     binascii.b2a_hex( fd[ 'k' ][ 0 ] )
     binascii.b2a_hex( fd[ 'm' ][ 0 ] )
     binascii.b2a_hex( fd[ 'c' ][ 0 ] )
     ```

     0-th cipher key, plaintext, and ciphertext.

  5. Extract all

     ```python
     fd[ 'trace/trigger' ][ 0 ]
     fd[ 'trace/signal'  ][ 0 ]
     ```

     of the 0-th trigger and signal waveforms.

  6. Extract part

     ```python
     fd[ 'trace/trigger' ][ fd[ 'crop/trigger' ][ 0 ] ][ 0 ]
     fd[ 'trace/signal'  ][ fd[ 'crop/signal'  ][ 0 ] ][ 0 ]
     ```

     of the 0-th trigger and signal waveforms, 
     using the pre-computed crop of the former to match the latter, i.e.,

     ```
                                                                         t_pos                                      t_neg
                                                                          |                                          |
                                                                          v                                          v
                                                                          :                                          :
                                                                |         +------------------------------------------+
                                                                |         |                                          |
     fd[ 'trace/trigger' ][ 0 ]                              => |         |                                          |
                                                                |---------+                                          +---------
                                                                |         :                                          :
                                                                +-------------------------------------------------------------->
                                                                          :                                          :
                                                                |         :   /\        /\            /\            /\
                                                                |  /\     :  /  \      /  \      /\  /  \          / :\    /\
     fd[ 'trace/signal'  ][ 0 ]                              => | /  \  /\: /    \/\  /    \  /\/  \/    \    /\  /  : \  /  \
                                                                |/    \/  \/        \/      \/            \  /  \/   :  \/    \
                                                                |         :                                \/        :
                                                                +-------------------------------------------------------------->
                                                                          :                                          :
                                                                          :                                          :
                                                                          |------------------------------------------:    
                                                                          |                                          :
     fd[ 'trace/trigger' ][ fd[ 'crop/trigger' ][ 0 ] ][ 0 ] =>           |                                          :
                                                                          |                                          :
                                                                          |                                          :
                                                                          +------------------------------------------->
                                                                          :                                          :
                                                                          |   /\        /\            /\            /:
                                                                          |  /  \      /  \      /\  /  \          / :
     fd[ 'trace/signal'  ][ fd[ 'crop/signal'  ][ 0 ] ][ 0 ] =>           | /    \/\  /    \  /\/  \/    \    /\  /  :
                                                                          |/        \/      \/            \  /  \/   :
                                                                          |                                \/        :
                                                                          +------------------------------------------->
                                                                          ^                                          ^
                                                                          |                                          |
                                                                          0                                     t_neg-t_pos-1
     ``` 

<!--- -------------------------------------------------------------------- --->
