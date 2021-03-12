<!--- -------------------------------------------------------------------- --->

- Although alternatives 
  (e.g., TRS as used by [Riscure](https://riscure.com))
  are supported in selected cases, by default SCA3S uses 
  [Hierarchical Data Format (HDF)](https://en.wikipedia.org/wiki/Hierarchical_Data_Format),
  specifically HDF5, as an on-disk storage format for trace data sets.

- Since the front- and back-end infrastructure is written in 
  [Python](https://www.python.org),
  it makes use of the 
  [`h5py`](https://www.h5py.org)
  package.

- The contents of a given trace data set is sub-divided into various
  classes:

  1. Kernel-agnostic 
     [datasets](https://docs.h5py.org/en/stable/high/dataset.html):

     - `trace/trigger`
     - `trace/signal`
     - `crop/trigger`
     - `crop/signal`
     - `perf/duration`
     - `perf/cycle`

  2. Kernel-agnostic 
     [attributes](https://docs.h5py.org/en/stable/high/attr.html):

     - `driver_id`, 
     - `driver_version`
     - `kernel_id`
     - `kernel_io`
     - `signal_dtype`
     - `signal_duration`
     - `signal_interval`
     - `signal_resolution`
     - `signal_samples`

  3. Kernel-specific 
     [datasets](https://docs.h5py.org/en/stable/high/dataset.html):

     - `block`

       - `r`
       - `k`
       - `m`
       - `c`

  4. Kernel-specific
     [attributes](https://docs.h5py.org/en/stable/high/attr.html):

     - `block`

       - `kernel_sizeof_r`
       - `kernel_sizeof_k`
       - `kernel_sizeof_m`
       - `kernel_sizeof_c`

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
     fd.attrs[ 'kernel_sizeof_k' ]
     fd.attrs[ 'kernel_sizeof_m' ]
     fd.attrs[ 'kernel_sizeof_c' ]
     ```

     and (hexadecimal) value of the 

     ```python
     binascii.b2a_hex( fd[ 'k' ][ 0 ] )
     binascii.b2a_hex( fd[ 'm' ][ 0 ] )
     binascii.b2a_hex( fd[ 'c' ][ 0 ] )
     ```

     0-th cipher key, plaintext, and ciphertext.

  5. Inspect the whole

     ```python
     fd[ 'trace/trigger' ][ 0 ]
     fd[ 'trace/signal'  ][ 0 ]
     ```

    of the 0-th trace and signal waveforms.

<!--- -------------------------------------------------------------------- --->
