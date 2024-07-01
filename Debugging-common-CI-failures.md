# Error: sccache 'Error removing file from cache'

The GitHub action at `hendrikmuhs/ccache-action` includes a post-step that creates a GitHub cache using our supplied key pattern: `${{ matrix.os }}-${{ matrix.arch }}-<suffix>`.  Sometimes the cache can become corrupted (See https://github.com/mozilla/sccache/issues/2092) which generates an error message like this:

```
sccache: encountered fatal error
sccache: error: thread 'tokio-runtime-worker' panicked at src\lru_disk_cache\mod.rs:204:17: Error removing file from cache: `"C:\\a\\swift-build\\swift-build/.sccache\\preprocessor\\8\\f\\2\\8f2e7d1b9af7ff2cc23c6829fc3cae3044c631d88bf597901be5e04795779aad"`: failed to remove file `C:\a\swift-build\swift-build/.sccache\preprocessor\8\f\2\8f2e7d1b9af7ff2cc23c6829fc3cae3044c631d88bf597901be5e04795779aad`
sccache: caused by: thread 'tokio-runtime-worker' panicked at src\lru_disk_cache\mod.rs:204:17: Error removing file from cache: `"C:\\a\\swift-build\\swift-build/.sccache\\preprocessor\\8\\f\\2\\8f2e7d1b9af7ff2cc23c6829fc3cae3044c631d88bf597901be5e04795779aad"`: failed to remove file `C:\a\swift-build\swift-build/.sccache\preprocessor\8\f\2\8f2e7d1b9af7ff2cc23c6829fc3cae3044c631d88bf597901be5e04795779aad`
```

To fix this, delete the relevant caches from GitHub.  As an example, here's how we can delete all of the caches for the Android ICU build steps in Powershell using the GitHub CLI:

```
gh cache list -k sccache-Android- --limit 5000 --json key --jq '.[] | .key' | Select-String -Pattern "-icu" | %{ gh cache delete $_ }
```