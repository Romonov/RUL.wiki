# 欢迎来到RUL Wiki
English version: Todo
## 目录
* 简介
* 使用方法
* 方法列表及调用方法
## 简介
RUL是为了简化C#项目的一些内部逻辑而产生的，它目前有记录日志、读写INI、解析HTTP请求、判断三角形、计算三角形面积等功能的简化。
## 使用方法
* 下载Release中的DLL，在Visual Studio中添加对其的引用并在发布时附带本DLL；
* 下载本项目的源代码，并在Visual Studio 2017中编译。
## 方法列表及调用方法
### 记录日志：
```C#
Logger.Info(string); // 记录消息日志
Logger.Error(string); // 记录错误日志
Logger.Warn(string); // 记录警告日志
Logger.Debug(string); // 记录调试日志
```
### 读写INI：
```C#
INI.Read(string filePath, string fileName, string section, string key);
INI.Read(string filePath, string section, string key, string value);
INI.Write(string filePath, string fileName, string section, string key, string value);
INI.Write(string filePath, string section, string key, string value);
```