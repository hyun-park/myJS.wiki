# Overall

JavaScript is Prototype Based Language. 

JS can be used as Objected-Oriented Language like Java and Ruby.

But How? JS doesn't have class! By `Prototype`.

Before understanding Prototype, you must know a few fundamental things about JS Object.

## 1. Every JS Object is from functions

```
function Post() {} // => function
var postObj = new Post(); // => Create Object by Function

var obj  = {} // => same as var 'obj = new Object();' Object is also a native function
```

## 2. Two things happen when function is defined

#### 1. Grant constructor qualification to the function

When granted for constructor qualification, you can make Object by `new` keyword. That's why only functions can use `new` keyword not Object.

#### 2. Generating & Connecting Prototype Object of the function








--------------
[[Javascript ] 프로토타입 이해하기](https://medium.com/@bluesh55/javascript-prototype-%EC%9D%B4%ED%95%B4%ED%95%98%EA%B8%B0-f8e67c286b67)