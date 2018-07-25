### Capture:
    // Capture all variables by copy
    auto lambda_0 = [=]() { std::cout << a << b << m_; };

    // Capture all variables by reference
    auto lambda_1 = [&]() { std::cout << a << b << m_; };

    // Capture member variables by reference

    auto lambda_2 = [this]() { std::cout << m_; };

    // Capture member variables by copy
    auto lambda_3 = [*this]() { std::cout << m_; };

### Polymorphic lambda

`auto less_by_second = [](const auto& a, const auto& b) {`
	`return a.second < b.second;`
`};`

`template <typename T>`
`auto is_second_equal(const T& bingo) {`
	`return [&bingo](const auto& p) { return p.second == bingo; };`
`}`

`void ff() {`

	`auto farm = std::vector< std::pair<std::string, int> >{`
		`{ "Bear", 5 },`
		`{ "Deer", 0 },`
		`{ "Pig", 4 }`
	`};`
	`std::sort(farm.begin(), farm.end(), less_by_second);`
	`auto missing_animals = std::count_if(farm.begin(), farm.end(), is_second_equal(0));`

`}`