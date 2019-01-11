<h1>Creating a new database</h1>

```js
let database = new db(folder,password)
```

Folder: The folder in which the new database will be stored (If the folder does not already exist the program will automatically make one.

Password: This is not a password that locks users out of the database from deleting/setting new values, all it does is encrypt the data being set. The same password used on the `new db()` line will be used to decrypt it, every method automatically decrypts it for easy use. Leave blank for unencrypted (Uses [CryptoJS](https://npmjs.com/package/cryptojs)'s AES encryption function.

<h1>Methods:</h1>
 
 
  <h2>.create(file, value)</h2>
  <h3>Creates new entry out of json Object </h3>
  
File: string indicating entry name
       
Value: JSON Object (string+bool+int+float) 
 
 
  <h2>.set(File, Place, Value)</h2>
  <h3>Sets certain place as new value</h3>

File: string indicating entry name

Place: the entries key the location value is stored

Value: New value for Place


  <h2>.find(File, Place)</h2>
  <h3>Returns one value from the place in entry File</h3>

File: string indicating entry name

Place: Key of whos value you want to get


  <h2>.findAll(File)</h2>
  <h3>Returns any and all places with values in JSON object format (stringed)</h3>

File: string indicating entry name

  
  <h2>.delete(File,Place)</h2>
  <h3>Delete's specific place key in entry</h3>

File: string indicating entry name

Place: Key of whos value you want to delete
  
  
  <h2>.deleteAll(File)</h2>
  <h3>Remove all places and values and wipe entry completely</h3>

File: string indicating entry name
  

  <h2>.getAll()</h2>
  <h3>Get's every entry, place, and value, stored in the DB and returns in JSON format</h3>

No arguments


  <h2>.remove()</h2>
  <h3>Removed any and all entry's in the current database. WARNING!</h3>

No arguments


  <h2>.setNewDir(NewDirectory)</h2>
  <h3>Set's a new directory for the database variable</h3>

NewDirectory: Just the directory that the file will now be stored in (ex: './database')


  <h2>.backup(NewFile)</h2>
  <h3>Creates a new file and stores any and all entries with places and values into it in JSON format</h3>

NewFile: The file in which the backup will be stored

  <h2>.import(BackupFile,ReWrite)</h2>
  <h3>Imports file from backup into the current database</h3>

BackupFile: Generated from the [.backup()](#backupnewfile) function.

ReWrite: Boolean, whether to delete the database and then import or just write all the values into the db. (default: false)


<h1>Properties</h1>
<h2>.directory</h2>

The folder in which the database is being stored


<h2>.direct</h2>

The input given at the beginning of database call