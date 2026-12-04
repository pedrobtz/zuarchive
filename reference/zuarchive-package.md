# zuarchive: Read and Write ZIP and Tar Archives, and Read Compound Files

Reads and writes ZIP and tar archives, and reads Compound File Binary
files (Object Linking and Embedding, OLE2), member by member, from a
path or from bytes held in memory. Every input is treated as hostile:
entry counts, member sizes, total output and compression ratios are
bounded by configurable limits, and member paths are sanitised so that
extraction never writes outside its target directory. Writing is
reproducible: the same inputs give the same bytes on every platform. A C
interface lets other packages link the readers and writers directly.

## See also

Useful links:

- <https://github.com/pedrobtz/zuarchive>

- <https://pedrobtz.github.io/zuarchive/>

- Report bugs at <https://github.com/pedrobtz/zuarchive/issues>

## Author

**Maintainer**: Pedro Baltazar <pedrobtz@gmail.com> \[copyright holder\]

Authors:

- Pedro Baltazar <pedrobtz@gmail.com> \[copyright holder\]

Other contributors:

- The Go Authors (ZIP and tar test files in tests/testthat/fixtures/go
  and tests/testthat/fixtures/go-tar) \[copyright holder\]
