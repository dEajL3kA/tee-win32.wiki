# Character Encodings

The **`tee`** utility is totally agnostic of character encodings. It simply reads a stream of bytes from its `stdin` stream and passes through those bytes to its `stdout` stream in a "1:1" fashion, while also copying all bytes into the specified output file(s). The processed bytes are neither interpreted nor nor converted by the `tee` utility! Consequently, the text data (strings) processed by `tee` will be encoded in whatever text encoding (Codepage) that the _"source"_ program happens to generate!

## Example

![tee-unicode](https://github.com/dEajL3kA/tee-win32/assets/13333150/f0369f74-3dc2-4263-a725-71751271cb25)
