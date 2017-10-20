This library exists because I couldn't find a Kinesis producer library (KPL) in a non-JVM language. I did find:

## KPLs

### [kinesis-write-stream](https://github.com/voldern/kinesis-write-stream)

* At the time, it did not support periodic flushes. [kinesis-write-stream#5](https://github.com/voldern/kinesis-write-stream/pull/5)
* Couldn't instrument because it didn't event events
* Some small issues, mostly around how it reassigns `this.queue`

### [aws-kinesis-writable](https://github.com/auth0/kinesis-writable)

* It's just for Bunyan
* Some small issues, mostly around retry

### [kinesis](https://github.com/mhart/kinesis) Dead 💀

### [kinesis-writable](https://www.npmjs.com/package/kinesis-writable) Dead 💀