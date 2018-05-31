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
# Check and Checkpoint
A checkpoint describes the state of a folder at a certain point in time.
It is used as the basis for all comparisons.

The checkpont is created on construction.
It's saved in the attribut `base`.
You can manually update you base/checkpoin to show that the current folder state is the default.
```javascript
diro.checkpoint()
```

Checks are performed automatically if a suitable interval has been specified in the constructor. You can also perform a Check manually.
```javascript
diro.check()
```
If changes are recogized the event `vary` will be emitted. More about this later.

# Hashtrees
For the algorythm the directory is represented by a hashtree.
It is a dictionary (JSON) with a folder structure. The files get a hash to easily compare content status.
### An example of a hashtree

```json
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
### XXHash
These numbers are hashes by the [xxhash](https://github.com/mscdex/node-xxhash) algorythm, because this alorythm is blazing fast.
For detecting file changes we are not dependent on  cryptographic secure hashing algorythms.

# Catching the event and protocols
Every time something changed the event `vary` will be emitted as I said before.
With it comes the so-called `protocol` in which the differences to the `base` are recorded.
### Catching
```javascript
diro.on('vary', (changes) => {
  console.log(changes)
})
```
### Emty output with no changes:

```json
{
  addFile: [],
  addDir: [],
  delFile: [],
  delDir: [],
  edit: [] 
}
```
The affected files/folders (path) will be in the associated lists as a string.