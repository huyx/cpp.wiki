# C++ 笔记

## 概念

- rvalue reference: &&

## TIPS

- push_back vs emplace_back: emplace_back和push_back都是向容器内添加数据。emplace_back可以避免额外类的复制和移动操作.
- 可以用 enum 定义常量： 如 enum { max_body_length = 512 };
- catch (...) -- 俘获所有异常
- std::exception, std::runtime_error, std::logic_error
- std::function<void(int)>
- __PRETTY_FUNCTION__, __FUNCTION__

## 代码风格

- 一行声明一个变量: 如 char* data = nullptr;

## 代码TIPS

- ​std:​:​list
- std::enable_shared_from_this
- std::shared_from_this
- std::error_code
- std::system_error: std::exception 的子类

## boost 对照 c++ 库

- boost::posix_time::seconds 不完全等于 std::chrono::seconds

