#

### 有点乱 想到哪写哪

1. 在Intellij中，安装 Alibaba Java Coding Guidelines 插件，不许有warning 或 error
1. 函数的返回值不能有null，如果需要表示可选，用Optional代替
1. Optional只能用于函数的返回值
1. 非private函数的参数，需要加上@NotNull注解，也不能为Optional，需要为null用重载代替
1. 尽量用Immutable collection
1. 尽量少用变量，尽量把变量的类型设为final var
    - 如果使用了vim插件，可以在.ideavimrc文件中 添加
```vim
" java val
au BufRead,BufNewFile *.java set filetype=java
autocmd FileType java inoremap val<space> final<space>var<space>
```