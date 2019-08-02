1. 不要勾选precompile这个选项，这个是提前注入代码，比如一些项目要跑加密代码或者LoadFromefile这种的。<br\>
2. 如果忘记开自动编译，就多编译编译，正常的LuaDLL.cs文件头会有 一个#define xxLua的 宏