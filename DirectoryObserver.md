# DirectoryObserver
The DirectoryObserver is an object which can observe one defined directory. 
If there are changes in the directory and it's subdirectories it will emit the event `vary`.
#### Recognized changes:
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
The targeted directory is `test`.
The `interval` is undefined.
# Check and Checkpoint
A checkpoint describes the state of a folder at a certain point in time.
It is used as the basis for all comparisons.

The checkpoint is created on construction.
It's saved in the attribute `base`.
You can manually update you base/checkpoint to show that the current folder state is the default.
```javascript
diro.checkpoint()
```
You can also directly declare a tree as base.
```javascript
diro.checkpoint(hashtree)
```
Checks are performed automatically if a suitable interval has been specified in the constructor. You can also perform a Check manually.
If the parameter is true or undefined and changes are recognized the event `vary` will be emitted. More about this later.
```javascript
diro.check(true) 
// true is default
```
If the parameter is false and changes are recognized `true` or `false` will be returned.
```javascript
var changed = diro.check(false) 
console.log(changed) // true or false
```

# Hashtrees
For the algorithm the directory is represented by a hashtree.
It is a dictionary (JSON) with a folder structure. The files get a hash to easily compare content status.
### An example of a hashtree

```javascript
{
  'folderA': {
    'folderB': {
      'fileA.conf': 3289423,
      'fileB.txt': 9348599
    },
    'fileC.md': 2375621
  },
  'fileD.js': 7239847,
  'fileE.json': 3289423
}
```

# Catching the event
Every time something changed the event `vary` will be emitted as I said before.
With it comes the so-called `protocol` in which the differences to the `base` are recorded.
### Catching
```javascript
diro.on('vary', (changes) => {
  console.log(changes)
})
```
### Sample output:

```javascript
{
  addFile: ['fileG.conf', 'folderH/fileX.js'],
  addDir: ['folderH'],
  delFile: ['folderY/folderT/fileP.txt', 'fileS.cpp'],
  delDir: ['folderY/folderK'],
  edit: ['fileJ.html'] 
}
```
The affected files/folders (relative path) will be in the associated lists as a string.

### Attributes
```javascript
diro.dir // directory parameter from construction
diro.base // base hashtree
diro.vary // latest hashtree
diro.changes // latest protocol
```