## 简介
为了编写复杂的规则，rulego实现了一套自己的DSL。

## 定义变量
语法：`变量名 = 值;`

示例：
```go
a = 1; // 整型变量
b = 1.1; // 浮点型变量
c = true; // bool型变量
d = "hello world"; // string型变量
e = ["hello", "world", 100, 101, 102.1]; // slice，各个元素可以是不同类型
f = = {"name":"leo", "age":20}; // map，k、v可以是不同类型
```

## if/else
语法：
```go
if expr {
    state1;
    state2;
} else if expr {
    state1;
    state2;
} else {
    state1;
    state2;
}
```

示例：
```go
a = 9;
if a > 20 {
    println("greater than 20");
} else if a >= 10 {
    println("greater or equal to 10");
} else {
    println("less than 10");
}
```

## switch
示例：
```go
a = 10;
switch a {
case 1:
    println("111");
    a++;
case 10:
    println("hhhh");
    a += 10;
default:
    println("dddd");
    a += 5;
}
println(a);
```

## for
示例：
```go
for i = 0; i <= 10; i++ {
 println(i);
}
```