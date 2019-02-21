#

### 有点乱 想到哪写哪

1. 在Intellij中，安装 Alibaba Java Coding Guidelines 插件，不许有warning 或 error。以下warning可以忽略：
    - Unstable API Usage
    - util包中的 public方法：
        - 没人用也可以保留，但是要写清楚注释
        - 访问权限不需要设置最小
1. 函数的返回值不能有null，如果需要表示可选，用Optional代替
1. Optional只能用于函数的返回值
1. 可以为null的参数用javax.annotation.Nullable注解标记
1. 不可以为null的参数用lombok.NonNull注解标记(如果已经有注解表示不为空，可以不用添加，如@RequestBody)
    - 和上一条一起保证了，所有引用类型参数都有一个是否可以为空的注解
    - @Override的方法 根据super来
1. 尽量用Immutable collection
1. 所有的参数中的集合，均视为Immutable collection
1. 所有返回值中的集合，均需要转变为Immutable collection
1. 禁止使用变量，自定义类中的属性也应当尽量为常量，可以使用建造者模式（Builder Pattern）
    - @Override的方法 根据super来
    - 自定义类中，实在不能用常量，可以使用变量
1. 尽量把变量的类型设为final var(可以在Live Templates中自定义）