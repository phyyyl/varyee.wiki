# FileObserver
The DirectoryObserver is an object which can observe one defined directory. 
If there are changes in the directory and it's subdirectories it will emit the event `vary`.
#### Recogized changes:
+ **every** edit of a file

# Construction
The argument is the `interval` for automated checkups.
### Interval values and their effects
+ **0**           _: no automated checkups_
+ **false**       _: no automated checkups_
+ **undefined**   _: checkup every second_
+ **integer > 0** _: distance between checkups in milliseconds_

### Interval interpretation snippet from the constructor
```javascript
if (interval === undefined) { interval = 1000 }
if (interval != 0 && !(interval == false)) {
   setInterval(this.check.bind(this), interval)
}
```
### Implementation
```javascript
const varyee = require('varyee')
var flo = new varyee.FileObserver('./test')
```
# Targeting files
Every FileObserver can watch multiple files.
You can add files by using...
```javascript
flo.addFile('yourFile.conf')
```
... and remove the by ...

```javascript
flo.removeFile('yourFile.conf')
```
# Checks
Checks are performed automatically if a suitable interval has been specified in the constructor. You can also perform a Check manually.
```javascript
flo.check()
```
If edits are detected the event `vary` will be emitted.

# Catching the event
**Every time** a file has changed it's content the event `vary` will be emitted as I said before.
### Catching
```javascript
flo.on('vary', (file) => {
  console.log("The file " + file + " has changed it's content")
})
```
# Attributes
```javascript
flo.hashes // json containing observed files and their hashes
```