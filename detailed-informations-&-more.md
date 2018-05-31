# Difference between the DirectoryObserver and FileObserver in recognizing edited files
+ The DirectoryObserver is getting triggered only **one time** if a file has changed since the last checkpoint.
+ The FileObserver is getting triggered **every time** a targeted file has changed.

# The hashing algorythm
To hash files we are using the [xxhash](https://github.com/mscdex/node-xxhash) algorythm, because this alorythm is blazing fast.
For detecting file changes we are not dependent on  cryptographic secure hashing algorythms.
