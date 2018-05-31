# Difference between the DirectoryObserver and FileObserver in recognizing edited files
**Q:** 

The DirectoryObserver recognized edited files like the FileObserver.
Whats the difference then?

**A:** 

+ The DirectoryObserver is getting triggered only **one time** if a file has changed since the last checkpoint.
+ The FileObserver is getting triggered **every time** a targeted file has changed.
