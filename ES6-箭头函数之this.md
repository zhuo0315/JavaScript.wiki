传统函数(这里指不是箭头函数)的 this 的用法 在这一篇笔记可以找到，[this 的 4 种基本用法](https://github.com/zhuo0315/JavaScript/wiki/this-%E7%9A%844%E7%A7%8D%E5%9F%BA%E6%9C%AC%E7%94%A8%E6%B3%95)

先来复习一下作用域链：

当函数在使用一个变量的时候，首先在本函数内部查找该变量，如果找不到则找其父级函数，最后直到 window,全局变量默认挂载在 window 下。


**1. 箭头函数中的 this 是在定义的函数的时候绑定的，而不是在执行函数的时候绑定的。**  

下面我们通过代码例子来了解 this 在箭头函数中的使用。

```
//传统函数
function test (){
   setTimeout(function(){
        console.log(this.id);
    },100);
}
var id = 1;
test.call({id:2}); //1

// 箭头函数
function test(){
        setTimeout(() => {
            console.log(this.id);
        },100);
    }
var id = 1;
foo.call({id:2});//2
``` 
在上面的例子中， 第一段代码 setTimeout() 函数参数是传统函数， setTimeout() 中的 this 指向全局作用域，这时 this 指向的是 window 对象，因此结果输出为：1 ;

第二段代码中，setTimeout 函数的参数是箭头函数，对于箭头函数来说，this 总是在定义的时候被绑定，指向函数定义生效时所在的对象 {id :2} ，所以在这里，输出的结果为 ：2。

**2. 有一点需要特别注意 this 在箭头函数中是固定的，也就是被绑定好不会改变的。**

```
var id = 0;
function fun(){
    var test = () => {
        console.log(this.id);
    }
    return test;
};
var obj1 = {
    id : 1,
    fun : fun
}
var obj2 = {
    id : 2,
    fun : fun    
}
obj1.fun()();//1
obj2.fun()();//2
var temp = fun.call(obj1);
temp.call(obj2);//1
```

this 总是在定义的时候被绑定，对于 obj1.fun()(); 函数 fun 中的 this 绑定到定义它的对象 obj1，相应的，obj2.fun()(); 中的 this 则绑定到对象 obj2 上。

而这条语句 var temp = fun.call(obj1) 把 this 绑定到 obj1 上，且无法修改， 所以最后一条语句 call(obj2) 无效， 返回的是 obj1.id 的值：1。

**因此也就不能使用call,apply,bind来改变this的指向。**


this 指向的固定化，并不是因为箭头函数内部有绑定 this 的机制，实际原因是箭头函数根本没有自己的 this ，导致内部的this就是外层代码块的this。

正是因为它没有 this ，所以就**不能用作构造函数**，也就是不可以使用new命令，否则会报错。

还有一点就是：箭头函数中不存在arguments对象。

我们再通过几个代码例子来加深了解：
1. 多层嵌套的箭头函数
```
function fun() {
  return () => {
    return () => {
      return () => {
        console.log(this.id);
      };
    };
  };
}

var f = fun.call({id: 1});

 f.call({id: 2})()(); //  1
 f().call({id: 3})(); //  1
 f()().call({id: 4}); //  1
```
上面代码之中，只有一个this，就是函数 fun 的this，所以后面三条语句都输出同样的结果。因为所有的内层函数都是箭头函数，都没有自己的this，它们的this其实都是最外层 fun 函数的 this 。

2. 传统函数和箭头函数混杂嵌套
```
var obj = {
    fun: function () {
      var f = function () {
        console.log(this);    // window, f调用时,没有宿主对象,默认是window
        setTimeout(() => {
          console.log(this); // window
        })
      };
      f();
    }
  }
  obj.fun();
```
结果都是 window,因为箭头函数在定义的时候它所处的环境相当于是 window,所以在箭头函数内部的 this 函数 指的是 window。

如果是在严格模式下
```
 var obj = {
    fun: function () {
     'use strict';
      var f = function () {
        console.log(this);    // undefined
        setTimeout(() => {
          console.log(this); // undefined
        })
      };
      f();
    }
  }
  obj.fun();
```
结果都是undefined
 严格模式下,没有宿主调用的函数中的 this 是 undefined ，所以箭头函数中的也是 undefined。