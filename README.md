# spr cs3980 assignment 3

### query 1
``` bash
db.movies.find( { year: 1983, runtime: {$gt: 200}}, {runtime:1, title:1, year:1}).sort({runtime:1})
```
![Query 1](./query1.png)

### query 2
``` bash
db.movies.find({ year: { $gt: 2014}, "imdb.rating": { $gt: 9} }, {title:1, year:1, "imdb.rating":1} )
```
![Query 2](./query2.png)