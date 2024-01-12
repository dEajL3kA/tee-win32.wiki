The [**`tee`**](https://github.com/dEajL3kA/tee-win32/#tee-for-windows) utility uses *multi-threading* and *triple buffering*.

Multiple threads are used to optimize the throughput: One thread is created for reading incoming data from the `stdin` stream into the internal buffer. Another thread is created for writing outgoing data from the internal buffer to the `stdout` stream. Additionally, for each output file, a separate thread is created for dumping (copying) the buffered data into the respective file. Note that all of those threads are running concurrently, allowing data to be read and written at the same time.

## Illustration

![Step #1](https://github.com/dEajL3kA/tee-win32/assets/13333150/4ccff19f-bba1-41e2-8553-036001777529)

![Step #2](https://github.com/dEajL3kA/tee-win32/assets/13333150/58fabe5d-cff4-48d1-b67a-a5fcbc78941b)

![Step #3](https://github.com/dEajL3kA/tee-win32/assets/13333150/586adb9c-ccdc-4292-b0ef-d860a18b8a96)

![Step #4](https://github.com/dEajL3kA/tee-win32/assets/13333150/410c5377-4dc1-45b9-81a9-77bc9a97ee06)

![Step #5](https://github.com/dEajL3kA/tee-win32/assets/13333150/073d1ef8-73c7-49a5-ba94-dc0c24755926)

***Note:*** Each orange arrow (data flow) represents a separate thread!
