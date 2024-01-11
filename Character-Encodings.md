# Character Encodings

The **`tee`** utility is totally agnostic of character encodings. It simply reads a stream of bytes from its `stdin` stream and passes through those bytes to its `stdout` stream, in a "1:1" fashion, while also copying all bytes into the specified output file(s). Note that the bytes are neither interpreted nor converted by the `tee` utility at all! Consequently, the text data processed by `tee` will be encoded in whatever text encoding (Codepage) that the **_"source"_** application happens to produce.

If you see some "garbled" output in the terminal window, then that is probably because the terminal is **not** interpreting the output bytes with the proper character encoding. But, be aware that `tee` has **no** influence on how the terminal interprets the output bytes! It simply passes the bytes on to the terminal (or the next application) *exactly* as they were received from the "source" application. Nonetheless, you can use [`chcp`](https://ss64.com/nt/chcp.html) to configure your terminal to use the proper character encoding!

Similarly, 

## Example

![tee-unicode](https://github.com/dEajL3kA/tee-win32/assets/13333150/f0369f74-3dc2-4263-a725-71751271cb25)
