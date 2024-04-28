`tmp::path` is a smart handle that owns and manages a temporary path and deletes it recursively when this handle goes out of scope.

```cpp
class path
```

## Overview

The managed path is deleted of when either of the following happens:
- the managing `tmp::path` object is destroyed
- the managing `tmp::path` object is assigned another path via `operator=`

## Interface

***

```cpp
virtual ~path() noexcept
```
Deletes the managed path recursively if it is not empty.

***

```cpp
operator const fs::path&() const noexcept
```
Returns the managed path.

***

```cpp
const fs::path* operator->() const noexcept
```
Dereferences the managed path.

***

```cpp
fs::path release() noexcept
```
Releases the ownership of the managed path; the destructor will not delete the managed path after the call.

***

```cpp
void move(const fs::path& to)
```
Moves the managed path recursively to a given target, releasing ownership of the managed path. The parent of the target path is created when this function is called.

#### Parameters
- `to`: A path to the target file or directory

#### Exceptions
- `fs::filesystem_error`: if cannot move the owned path

***