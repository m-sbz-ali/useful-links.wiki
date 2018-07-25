# Capture:
    `// Capture all variables by copy`
    `auto lambda_0 = [=]() { std::cout << a << b << m_; };`

    `// Capture all variables by reference`
    `auto lambda_1 = [&]() { std::cout << a << b << m_; };`

    `// Capture member variables by reference`

    `auto lambda_2 = [this]() { std::cout << m_; };`

    `// Capture member variables by copy`
    `auto lambda_3 = [*this]() { std::cout << m_; };`