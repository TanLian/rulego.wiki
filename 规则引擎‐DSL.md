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
    a++;
case 10:
    a += 10;
default:
    a += 5;
}
println(a);
```

## for
示例：
```go
for i = 0; i <= 10; i++ {
    if i == 3 {
        continue;
    }
    println(i);
}
```

## map
示例：
```go
// 定义并初始化
m = {"a":3};

// insert
m["b"] = 2;

// update
m["a"] += 2;
m["b"] += 2;
println(m);

// 查询一个不存在的key的value
d = m["c"];
println("d:", d);

// 判断key是否存在
println("contains: ", m.ContainsKey("e"));
println("contains: ", m.ContainsKey("a"));

// 删除key
m.Remove("b");
println(m);
```

## slice
```go
// 定义及初始化
a = [0;10]; // 长度为10，且每个元素都是0
a[1] = 1; // update
println(a);

b = [1,2,3];
println(b);
```