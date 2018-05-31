# DirectoryObserver
The DirectoryObserver is an object which can observe one defined directory. 
If there are changes in the directory and it's subdirectories it will emit the event `vary`.
#### Recogized changes:
+ edited files
+ added files
+ deleted files
+ added folders
+ deleted folders

# Construction
The construction takes at least one argument. The first argument is the targeted `directory`.
The second argument is the `interval` for automated checkups.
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
var diro = new varyee.DirectoryObserver('./test')
```