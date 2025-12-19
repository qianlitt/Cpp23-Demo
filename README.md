# clang 中使用std模块

需要 `libc++`，Arch Linux 中安装：

```shell
sudo pacman -S libc++
```

1. 预编译 libc++ 的 std 模块：

```shell
clang++ -std=c++23 -stdlib=libc++ \
        -Wno-reserved-identifier -Wno-reserved-module-identifier \
        --precompile -o std.pcm /usr/share/libc++/v1/std.cppm
```

2. 编译文件：

```shell
clang++ -std=c++23 -stdlib=libc++ \
        -fmodule-file=std=std.pcm std.pcm main.cpp

./a.out
Hello World!
```

## 配置 clangd

创建 `.clangd` 文件：

```yaml
CompileFlags:
  Add: [
    -std=c++23,
    -stdlib=libc++,
    -fmodule-file=std=std.pcm,
  ]
```
