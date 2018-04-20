# Overall

JavaScript is Prototype Based Language. 

JS can be used as Objected-Oriented Language like Java and Ruby.

But How? JS doesn't have class! By `Prototype`.

Before understanding Prototype, you must know a few fundamental things about JS Object.

## 1. Every JS Object is made by functions

```
function Post() {} // => function
var postObj = new Post(); // => Create Object by Function

var obj  = {} // => same as var 'obj = new Object();' Object is also a native function
```

## 2. Two things happen when function is defined

#### 1. Grant `constructor qualification` to the function

When granted for constructor qualification, you can make Object by `new` keyword. That's why only functions can use `new` keyword not Object.

#### 2. Generating & Connecting `Prototype Object` of the function

When you define a function, not only the function, but also a `Prototype Object` of the function is generated. 

And `Prototype Object` has two properties, `constructor` and `__proto__`. `constructor` refers to the original function and `__proto__` is `Prototype Link` which refers to the parent function's Prototype Object.

```
function  Post() {}; // => Define a function, then Post's Prototype Object will be generated.

Post.prototype; // you can access to the Prototype Object by .prototype property. 
var post1 = new Post(); // Generating Object.
console.log(post1.title); // => undefined
Post.prototype.title = "This is Prototype."; // set the 'title' property to the Post's Prototype Object.
console.log(post1.title); // => "This is Prototype"
```

But How!? `post1` Object doesn't have a title property. By `__proto__` property.

Every Object in JS has `__proto__` property which refers to the parent function's Prototype Object.

Since `post1.__proto__` refers to Post's Prototype Object, when cannot find 'title' property in post1 object, it search
es for parent's prototype.

This is called `Prototype Chain`.


--------------
[[Javascript ] 프로토타입 이해하기](https://medium.com/@bluesh55/javascript-prototype-%EC%9D%B4%ED%95%B4%ED%95%98%EA%B8%B0-f8e67c286b67)