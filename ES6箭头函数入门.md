
ES6 的新增了一种函数：Arrow Function(箭头函数)。

箭头函数拥有其词法作用域的 this 值，也就是说不会在自己的作用域下产生新的this,arguments,super 和 new.target 等对象。箭头函数总是匿名的。

其基本语法为：

`(param1,param2...) => {
   statesments;
}`

举个例子：

`
function fun(){

   return ("Hello World!")

}
` 

与 `var fun = () => "Hello World!"`等价。

调用上述函数的写法都是：`fun();`

接下来我们来详细了解一下在参数不同和语句不同情况下箭头函数的各种写法

一. 参数个数不同时：

1. 当函数没有参数时，写一对括号即可，如上面代码所示。

2. 当函数只有一个参数时，括号可以省略，如下面例子所示：

  ` function fun(x){

   return x + x;

  }`

等价于：`x => x + x;`

3. 当函数有多个参数时，用一对括号括起来：

 `function fun(a,b){

   return a+b;

 }`

等价于：`(a,b) => a + b`

二. 语句不同情况下的写法：

1. 当只有单行语句时，可以省略大括号，例如上面的所有代码例子。

2.当语句有多行时，要用 {} 将它们括起来，如：

 `(a) =>{

   var sum = 0;

   for(var i  = 0 , l = a.length; i < l; i++){

     sum += a[i]

   }

   return sum;

 }`

  上面的函数实现：返回传入数组的所有元素的总和。

3. 当要返回一个对象时，要用（）将返回的对象包起来，如下图代码所示：

  `() => ({foo:1})`





