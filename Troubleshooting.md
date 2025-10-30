## Caching

To make your data available offline, increase repeated load latency and data access performance, Share uses Origin Private File System (OPFS) for local caching models in your browser.  Read more [here](https://developer.mozilla.org/en-US/docs/Web/API/File_System_API/Origin_private_file_system).

### Cache Corruption

File downloads may become corrupted, eg. truncated during download.  In this case, we may attempt to fix the file on-the-fly if it's from GitHub and we have a hash for it.  Otherwise, if a file is stuck, try clearing the cache under:

- Profile > Clear Local Cache

If you still have problems, please file a create a new issue.