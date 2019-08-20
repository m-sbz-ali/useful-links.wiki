ref 👍 https://stackoverflow.com/questions/491304/pimpl-idiom-with-inheritance


# pimple-base.h:

`#pragma once`
`#include <iostream>`
`#include <string>`

`class p_base`
`{`
`protected:`
	`struct impl_base;`
	`p_base(impl_base* impl) : pimpl(impl) { std::cout << "p_base CTOR" << std::endl; }`
	`impl_base* GetImpl() { return pimpl; }`
	`const impl_base* GetImpl() const { return pimpl; }`
`private:`
	`impl_base* pimpl;`
`public:`
	`virtual void foo();`

`};`

# pimple-B.h
`#pragma once`
`#include <iostream>`
`#include <string>`
`#include "pimple-base.h" `

`class B : public p_base`
`{`
`protected:`
	`struct BImpl;`
`public:`
	`void bar();`
	`void tar();`
	`B();`
	`void foo()override;`
`};`

# pimpl.cpp

`#include "pimple-base.h"`
`#include "pimple-B.h"`

`// ------------------- Implementation details of class A`
`struct p_base::impl_base {`
	`virtual void foo() { std::cout << "\tp_base::AImpl::foo" << std::endl; };`
`};`

`void p_base::foo() { std::cout << "  p_base::foo->" << std::endl; pimpl->foo(); }`

`struct B::BImpl : public impl_base {`
	`void bar() { std::cout << "  B::BImpl::bar" << std::endl; };`
	`void foo()override { std::cout << "  B::BImpl::foo" << std::endl; };`

`};`

`// ------------------- Implementation details of class B`
`B::B() :p_base(new BImpl()) { std::cout << "B CTOR" << std::endl; }`

`void B::bar() { static_cast<BImpl*>(GetImpl())->bar(); }`
`void B::tar() { GetImpl()->foo(); }`
`void B::foo() { std::cout << "B::foo" << std::endl; }; `
