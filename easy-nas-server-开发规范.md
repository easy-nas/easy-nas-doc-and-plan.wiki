#

### 有点乱 想到哪写哪

1. 在Intellij中，安装 Alibaba Java Coding Guidelines 插件，不许有warning 或 error
1. 函数的返回值不能有null，如果需要表示可选，用Optional代替
1. Optional只能用于函数的返回值
1. 不能为null的参数，在方法的第一行用Objects.requireNonNull标记，可以为null的参数用javax.annotation.Nullable注解标记，没标记的视为不能为null
1. 尽量用Immutable collection
1. 尽量少用变量，尽量把变量的类型设为final var(可以在Live Templates中自定义）