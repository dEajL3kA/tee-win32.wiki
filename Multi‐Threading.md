The [**`tee`**](https://github.com/dEajL3kA/tee-win32/#tee-for-windows) utility uses *multi-threading* and *triple buffering*.

Multiple threads are used in order to optimize the throughput. One thread is created for reading incoming data from the `stdin` stream into the internal buffer. Another thread is created for writing outgoing data from the internal buffer to the `stdout` stream. Additionally, one thread is created for each output file, which is used to dump the data from the internal buffer into the respective file.

## Illustration

![Step #1](https://github.com/dEajL3kA/tee-win32/assets/13333150/91a0d2f9-ed2a-4594-81cf-bdcea371ec2c)

![Step #2](https://github.com/dEajL3kA/tee-win32/assets/13333150/b27285ac-3106-4851-a0e8-bbb052b07fc4)

![Step #3](https://github.com/dEajL3kA/tee-win32/assets/13333150/f3c0e6cd-ee8f-4b56-8961-dc12070a1700)

![Step #4](https://github.com/dEajL3kA/tee-win32/assets/13333150/ca4f20b5-af96-40e0-bd84-7923bc73725b)
