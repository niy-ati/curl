# curl

[libcurl](https://curl.se/libcurl/), imported directly into D via [ImportC](https://dlang.org/spec/importc.html). No hand-written bindings, the real `curl.h` is parsed and used as-is.

```d
import curl;

void main()
{
    curl_global_init(CURL_GLOBAL_ALL);
    scope(exit) curl_global_cleanup();

    CURL* handle = curl_easy_init();
    scope(exit) curl_easy_cleanup(handle);

    // use libcurl's normal C API, called from D
}
```

## Requirements

Needs libcurl's development headers and library installed on the system (e.g. `libcurl4-openssl-dev` on Debian/Ubuntu, `curl` on Windows via vcpkg or the official binaries). This package does not vendor or build libcurl itself.

## Why this works as a zero-wrapper package

`curl_src/curl.c` is a one-line shim that `#include`s libcurl's real public header. ImportC parses it directly, so this package is always as current and complete as libcurl's own C API. There is nothing to keep in sync by hand: if libcurl adds a function, importing it from D needs no new binding, just the function name.

## Example

See `examples/version_check` for a no-network smoke test: init/cleanup a real curl easy handle, set options, and read them back via `curl_easy_getinfo`.

Part of [SAOC 2026](https://gist.github.com/niy-ati/9d2c587a818711f3fc2f59e962d50ebc), ImportC: Zero-Wrapper Integration for Real-World C Libraries.
