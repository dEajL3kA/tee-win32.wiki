Terminal output on Microsoft Windows is notoriously slow. This means that applications which need to write a lot of text to the terminal, e.g. via `puts()` or `printf()` functions, can easily be bottlenecked by terminal output! A typical symptom is that the application makes very slow progress while, at the same time, using very little CPU time. That is because the application is **not** actually limited by the CPU, but instead spends most of its time just *waiting* for terminal output operations to complete. In other words, the application spends an excessive amount of time being *blocked* on functions like `puts()` or `printf()` – as those functions can take a very long time to return, when the destination of the write operation is a terminal window.

It is **not** known why terminal output on Windows is slow, but it probably is related to the way how Microsoft implemented the inter-process communication from the console application to the terminal window. Anyway, it was found that using [**`tee`**](https://github.com/dEajL3kA/tee-win32) as an intermediary buffer between the console application and the terminal window can ***greatly*** improve the performance!

For this purpose, we can invoke the **`tee`** program with a `NUL` destination file from a terminal window. The `NUL` parameter instructs `tee` to just forward the input data from the `stdin` stream to the `stdout` stream, but **not** copy the data into a file.
```
gizmo.exe [...] | tee.exe NUL
```

![terminal-performance](https://github.com/dEajL3kA/tee-win32/assets/13333150/700ed944-eb60-45af-b07c-5f543bec6267)
