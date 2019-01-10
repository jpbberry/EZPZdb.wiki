  <h1>Examples</h1>
  
  ```js
  const db = require('ezpzdb')('./database')
  ```
<h2> Creating a new entry</h2>

```js
db.create('entry', {
  place1: value1,
  place2: value2
})
```
<h2> Getting values from the entry </h2>

```js
db.find('entry','place1')
//Expected response: value1
```
<h2> Setting independent values in an entry/Setting a new value</h2>

```js
db.set('entry','place1','value3')
```
<h2> Getting every value in an entry </h2>

```js
db.findAll('entry')
//Expected response: {place1: 'value3', place2: 'value2'}
```
<h2> Deleting an entry or place </h2>

```js
db.delete('entry','place2')
//Deletes single place
db.deleteAll('entry')
//Removes entry and all of it's values
```
<h2>Getting every value in a database</h2>

```js
//Pretend we made another entry called 'entry2'
db.getAll()
//Expected response: {'entry':{'place1':'value3','place2':'value2'},'entry2':{'values':'here'}}
```
<h2> Using multiple databases </h2>

```js
const db = require('ezpzdb')
//No using it as a function
var db1 = db('./database1')
var db2 = db('./database2')
//Both db1 and db2 are set to a databae depending on that directory
//All of the above and below methods/properties apply to all databases
//INFINITE amount of databases can be made, just use the same function
```