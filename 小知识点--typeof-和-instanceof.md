typeof 和 instanceof 常用来判断一个变量是什么类型，或者是否为空，但是两者还是有所**区别**的。

**1.typeof 可以用来获取一个变量或者表达式的类型。**

一般只能返回几个结果：number，boolean，string ，function(函数)，object(NULL，数组，对象)，undefined。

如下面代码所示：

```
  console.log( typeof (1) );           //返回“number”       
  console.log( typeof ("1") );         //返回“string”
  
  var temp = '111';
  console.log( typeof (temp == '111') );//返回“boolean”
```
我们可以用 typeof 来判断一个变量是否存在，如：
```
  if(typeof temp!="undefined") {}
```
不要用 if(temp) 去判断，因为当 temp 不存在（未声明）则会出错。

typeof 在判断 NULL，数组，对象时返回的都是 object，这也是它的局限性，这时我们可以用 instanceof  来帮助我们判断。

**2.instanceof 用于判断一个变量是否某个对象的实例。**

如下面例子：
```
  var temp  = new Array();  
  console.log( temp instanceof Array ); //返回 true
  alert(temp instanceof Object); //返回 true;这是因为 Array 是 object 的子类。
  
  function test(){};
  var a = new test();
  console.log(a instanceof test)  //会返回true。
```

