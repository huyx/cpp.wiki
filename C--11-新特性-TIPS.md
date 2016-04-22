TIPS - 2016-04-22

	std::move
	std::initializer_list
	std::function
	std::async -- C++ 标准库支持异步操作！
	std::future
	std::weak_ptr
	std::make_tuple
	std::array
	std::regex
	std::bind -- 用到 bind 的地方，可以考虑用 lambda，可能会更清楚
	std::is_base_of

	static_assert

	[=, &ref](){} // default by value
	[&,  val](){} // default by ref

	A() = default;
	A() = delete;

	std::function<bool(int)> is_even = [](int x) {
	  return x % 2 == 0;
	};
