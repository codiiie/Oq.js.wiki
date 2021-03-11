##  GETTING STARTED - OQ.js


### 1. Include _oq.js_ file in your porject.

`<script src="/path/oq.js"></script>`


### 2. In your main code, make an instance of _oq.js_.

`let QUERY = new OQ();`

### 3.  Use the instance of _oq.js_ to run your filter queries on your arrays of objects.

There are two main methods of manipulating data with that instance of `oq.js` we just created above

1. using `QUERY.SELECT_FROM()` for selecting and filtering data.

2. using `QUERY.UPDATE()` for updating data on targeted object keys specified in your `.SET()` and `.SET().WHERE()` clauses.


***


**Using QUERY.SELECT_FROM()** 


`const posts = [`


`{id: 1, title: "post 1", body: "hello"},`


`{id: 2, title: "post 2", body: "HELLO"},`


`{id: 3, title: "post 3", body: "Okay"},`


`{id: 4, title: "post 4", body: "Alright"},`


`{id: 5, title: "post 5", body: "Not really"},`


`{id: 6, title: "post 6", body: "not sure"}`


`];`



## EXAMPLE 1 - Using .WHERE()



###  Getting posts with `id greater than 4`



`let data = QUERY.SELECT_FROM(posts).WHERE("id",">",4).data;`

`console.log(data)`

`[`


`{id: 5, title: "post 5", body: "Not really"},`


`{id: 6, title: "post 6", body: "not sure"}`

`]`





**Query Syntax**




**QUERY.SELECT_FROM(`p1`).WHERE(`p2`,`p3`,`p4`,`p5`).data;**



`p1` - Array of objects to be filtered

`p2` - key of an object where the query shall be executed on

`p3` - condition; `=`, `!=`, `<`, `>`, `<=`, `=>`, `like`, `not like`

`p4` - filtering value

`p5` - true/false for case-sensitive filtering on strings, default is false(if not provided like in the example above).



## EXAMPLE 2 - Case Insensitive


### Getting posts with `body of "hello/HELLO" (not case-sensitive)`


`let data = QUERY.SELECT_FROM(posts).WHERE("body","=","hello").data;`

`console.log(data)`

`[`

`{id: 1, title: "post 1", body: "hello"},`


`{id: 2, title: "post 2", body: "HELLO"}`

`]`

# OR


`let data = QUERY.SELECT_FROM(posts).WHERE("body","like","hello").data;`

`console.log(data)`

`[`

`{id: 1, title: "post 1", body: "hello"},`


`{id: 2, title: "post 2", body: "HELLO"}`

`]`


## EXAMPLE 3 - Case Sensitive


### Getting posts with `body of "hello" (strictly case-sensitive)`


`let data = QUERY.SELECT_FROM(posts).WHERE("body","=","hello",true).data;`

`console.log(data)`

`[`

`{id: 1, title: "post 1", body: "hello"}`

`]`

# OR


`let data = QUERY.SELECT_FROM(posts).WHERE("body","like","hello",true).data;`

`console.log(data)`

`[`

`{id: 1, title: "post 1", body: "hello"}`

`]`


**The only difference between example 2(case-insensitive) and example 3(case-sensitive) is the fourth argument supplied to the WHERE() method.**


## EXAMPLE 4 - Using .WHERE() and .AND() together

### Getting posts with an `id less than or equal to 5 and a body without letter h` in it.

`let data = QUERY.SELECT_FROM(posts).WHERE("id","<=",5).AND("body","not like","h").data;`

`console.log(data)`

`[`

`{id: 3, title: "post 3", body: "Okay"},`

`{id: 5, title: "post 5", body: "Not really"}`

`]`



## EXAMPLE 5 - Using .WHERE(), .AND() and .OR() together

### Getting posts with an `id less than or equal to 5 and a body without letter h or with the word sure` in it.

`let data = QUERY.SELECT_FROM(posts).WHERE("id","<=",5).AND("body","not like","h").OR("body","like","sure").data;`

`console.log(data)`

`[`

`{id: 3, title: "post 3", body: "Okay"},`

`{id: 5, title: "post 5", body: "Not really"},`

`{id: 6, title: "post 6", body: "not sure"}`

`]`



***



## Using QUERY.UPDATE();


`const posts = [`


`{id: 1, title: "post 1", body: "hello"},`


`{id: 2, title: "post 2", body: "HELLO"},`


`{id: 3, title: "post 3", body: "Okay"},`


`{id: 4, title: "post 4", body: "Alright"},`


`{id: 5, title: "post 5", body: "Not really"},`


`{id: 6, title: "post 6", body: "not sure"}`


`];`



##  Using .SET() and .WHERE() together.

### Changing `title of every object to "changed" WHERE id is not equal to 3` 


`let data = QUERY.UPDATE(posts).SET("title","changed").WHERE("id","!=",3).data;`

`console.log(data);`

`[`

`{id: 1, title: "changed", body: "hello"},`



`{id: 2, title: "changed", body: "HELLO"},`



`{id: 3, title: "post 3", body: "Okay"},`



`{id: 4, title: "changed", body: "Alright"},`



`{id: 5, title: "changed", body: "Not really"},`



`{id: 6, title: "changed", body: "not sure"}`

`]`

### That will return the whole array as passed here `QUERY.UPDATE(posts)` but with target object keys changed as specified in the queries.

**Query Syntax** 

**QUERY.UPDATE(`p1`).SET(`p2`,`p3`).WHERE(`p4`,`p5`,`p6`,`p7`).data;**


`p1` - Array of objects to be filtered.

`p2` - key of an object where the update query shall set the new value.


`p3` - new value of the update query.


`p4` - key of an object where the condition of the query shall be executed on. filtering value.


`p5` - condition; `=`, `!=`, `<`, `>`, `<=`, `=>`, `like`, `not like`

`p6` - value of the condition to be met for the update query.


`p7` - true/false for case-sensitive filtering on strings, default is false(if not provided like in the example above).


**This can be effecient to use on your arrays with heavy data without having to repeat using Array methods like `filter`, `map`, `reduce`,`etc..`**


##  Thats it, you are done, integrate and enjoy !!




