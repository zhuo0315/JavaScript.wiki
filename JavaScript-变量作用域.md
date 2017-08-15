JavaScript 的变量作用域指的是代码中变量的作用范围，也就是当前代码对变量的访问权限。

在 JavaScript 中，变量的作用域分为全局作用域和局部作用域两种。通俗来讲，就是分为：

* 定义在 `<script></script>` 标签内的全局变量

* 定义在 `function(){}`函数内的局部变量这两种。

### 1. 全局作用域

在代码任何地方都能访问到的变量拥有全局作用域。下面我们通过代码来观察：

1. 最外层函数和在最外层函数定义的变量拥有全局作用域。

```
var global = 1;
function globalFunction(){
   var local = 2;
   console.log(global,"在函数内调用全局变量"); 
}
console.log(global);   //输出: 1
//console.log(local);  //调用的话会出现脚本错误
globalFunction();      //输出: "1 在函数内调用全局变量"
```

2. 所有为定义直接赋值的变量拥有全局作用域。

```
var golbal = 1;
function fun(){
   var local = 2;
   test = 3;
   console.log(golbal);  
}
fun();                  //输出：1
//console.log(local);   //调用的话会出现脚本错误
console.log(test);      //输出： 3
```
### 2. 局部作用域 

 局部作用域一般只在固定的代码片段内可访问到，最常见的例如函数内部，也就是我们上面说的函数内的局部变量。

```
function globalFunction(){
   var local = 2;
   console.log(local,"局部变量");
}
//console.log(local);  //调用的话会出现脚本错误
globalFunction();      //输出: "2 局部变量"

```

JavaScript 采用词法作用域(lexical scoping)，也就是静态作用域。变量 (包括函数) 的作用域在定义的时候就决定了。



