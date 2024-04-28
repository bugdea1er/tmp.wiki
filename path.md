`tmp::path` is a smart handle that owns and manages a temporary path and deletes it recursively when this handle goes out of scope.

```cpp
class path
```

## Overview

The managed path is deleted of when either of the following happens:
- the managing `tmp::path` object is destroyed
- the managing `tmp::path` object is assigned another path via `operator=`