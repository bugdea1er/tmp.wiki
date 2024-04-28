`tmp::directory` is a smart handle that owns and manages a temporary directory
and deletes it recursively when this handle goes out of scope.

```cpp
class directory final : public path
```

## Overview

When a `tmp::directory` object is created, it creates a unique temporary directory using the system's default location for temporary files; the path consists of the system's temporary directory path, the given prefix, and random characters to ensure path uniqueness.

The managed directory is deleted of when either of the following happens:
 - the managing `tmp::directory` object is destroyed
 - the managing `tmp::directory` object is assigned another path via `operator=`

The following example uses a `tmp::directory` object to create a temporary directory with the product identifier prefix; when the function returns, the `tmp::directory` object goes out of scope and the temporary directory is deleted along with all of its contents:

```cpp
#include <tmp/directory>

auto func() {
    auto tmpdir = tmp::directory("org.example.product");

    // the temporary directory is deleted recursively when the
    // tmp::directory object goes out of scope and is destroyed
}
```
