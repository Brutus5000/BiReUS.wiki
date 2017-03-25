## Interact with a repository
To interact with a repository, instance an object of `ClientRepository` class. You can use `run-client.py` as a reference implementation on how to use `ClientRepository`. If you need to handle more than one repository, create a `ClientRepository` for each one.

## Customize downloading
A `ClientRepository` takes an `AbstractDownloadService` as a parameter. By default a `BasicDownloadService` is instantiated, which uses `aiohttp`. You can gain control over the download service by providing your own implementation. Please take care, that you throw proper exceptions in your implementation (usually `DownloadError`).