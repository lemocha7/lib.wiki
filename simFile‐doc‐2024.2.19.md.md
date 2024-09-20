
# simFile Documentation
Documentation for version **2024.2.19**.

simFile is a JavaScript library used to quickly open and download files.


# Library Documentation
Library source code can be found at [github link].

## `simFile.fileName`, `simFile.fileExtension` [string]
Strings containing **file name** / **file extension (excluding the dot)** from file read by `simFile.read()`.

*Example:* if `simFile.read()` were to read a file called `"file.svg"`, `fileName` would contain `"file"`, while `fileExtension` would contain `"svg"`.

## `simFile.read(file, readAs)` [function]
Read file blob with file reader and **returns the file data.**

`file` [blob]
> File blob, commonly gotten from input elements of type file

`readAs` [string]
> How to read the file

|Reading Method|Description|
|--|--|
|`readAsText`|Returns a simple text output|
|`readAsDataURL`|Returns a data URL|
| `readAsArrayBuffer`|Returns an [Array Buffer](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/ArrayBuffer) (way to store binary/hex data)|

*Example:* If an input element called `input` contained a text file in it, `simFile.read(input.files[0], "readAsText")` would return the text file contents.

## `simFile.prompt(ext, readAs)` [function]
Pull up **import file prompt**, then **read the file** with `simFile.read()`.

`ext` [string]
> hat file extension to look for (excluding the dot)

### TO DO: allow lib to accept multiple extension types and MIME types

`readAs` [string]
> How to read the file. See `simFile.read()` documentation for more information.

*Example:* `simFile.prompt('box', 'readAsText').then(f => data.import(f))` [...]

## `simFile.download(file, name, mime)` [function]
Pull up download prompt and **download file**.

`file` [string]
> data that goes in the file

`name` [string]
> name and extension of file

`mime` [string] (*optional*)
> file MIME type


If no MIME type is specified, it will pull from a preset list of MIME types:
`.txt`, `.csv`, `.pdf`, `.json`, `.bmp`, `.jpg`, `.png`, `.webp`, `.gif`, `.svg`, `.mp3`, `.wav`, `.weba`, `.mp4`, `.webm`, `.zip`, `.gz`, `.7z`.

### TO DO: move MIME type list to key table to allow access from outside functions

[Common MIME types](https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP/MIME_types/Common_types)

*Example:* `simFile.download("this is example text", "file.txt", "plain/text")`would prompt the user to download a text file called `"file.txt"` containing the message `"this is example text"`.

## `simFile.getName(name)` [function]
Returns **only** the **file name** out of a full file name, which would contain both name and extension.

`name` [string]
> Full file name and extension

*Example:* `simFile.getName("file.svg")` would return `"file"`.

## `simFile.getExtension(name)` [function]
Returns **only** the **file extension** out of a full file name (excluding the dot), which would contain both name and extension.

`name` [string]
> Full file name and extension

*Example:* `simFile.getExtension("file.svg")` would return `"svg"`.

## `simFile.replaceExtension(name, replace)` [function]
Returns a string containing the **file extension replaced with another**.

`name` [string]
> Full file name and extension

`replace` [string]
> File extension to replace (not containing a dot)

*Example:* `simFile.replaceExtension("file.svg", "png")` would return `"file.png"`.

#
simFile by [lemocha](https://lemocha7.github.io)
2023 - 2024