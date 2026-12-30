# zuarchive

**zuarchive has moved into [zukomp](https://github.com/pedrobtz/zukomp).**
Since 30 December 2026, zukomp reads, writes and extracts ZIP, tar and
Compound File archives, with the same `archive_*()` functions. Install it
from r-universe:

```r
install.packages("zukomp", repos = "https://pedrobtz.r-universe.dev")
```

C code that linked `libzuarchive.a` now links zukomp's `libzukomp.a`, which
carries the same `zuarchive_static_api()`. The registered route is under
the name `zukomp`.

This repository is archived and keeps the history up to the move. Issues
are in [zukomp](https://github.com/pedrobtz/zukomp/issues?q=label%3Afrom%3Azuarchive).
