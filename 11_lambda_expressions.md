# Lambda Expressions

- C++11 이후 부터 Lambda는 익명함수 객체(closure)의 형태로 실행되거나 함수의 전달인자로 전달하는 편리한 방법임

## Parts of a lambda expression


```cpp
#include <algorithm>
#include <cmath>

void abssort(float* x, unsigned n) {
    std::sort(x, x + n,
        // Lambda expression begins
        [](float a, float b) {
            return (std::abs(a) < std::abs(b));
        } // end of lambda expression
    );
}
```

![](11_lambda_expressions/11_lambda_expressions-8c216.png)

1. Capture clause (또는 C++ 스펙에서는 lambda-introducer 라고 부름)
2. 파라미터 리스트(Optional, lambda declarator 라고도 부름)
3. mutable 스펙(Optional)
4. exception 스펙(Optional)
5. trailing return type (Optional)
6. lambda body

## Capture clause

- Lambda 는 본문에 새로운 변수를 선언할 수 있음(C++14 부터)
- Lambda를 감싸고 있는 scope의 변수에 접근하거나, capture 할 수 있음(closure)
- Lambda는 capture clause로 시작
- Capture clause는 어떤 변수를 capture할 지, 값으로 capture할지, 참조로 capture할지 결정
- `&`가 있는 변수는 reference로 접근하고, 나머지는 값으로 접근
- 비어있는 capture caluse(`[ ]`)는 lambda 표현식을 둘러썬 scope의 변수에 접근하지 않음을 의미
- `[&]`는 capture-default 모드로, 모든 변수에 reference로 접근한다는 의미
- `[=]`는 모든 변수에 값으로 접근한다는 의미
- Default 모드를 선언하고, 반대 모드를 변수별로 정의할 수 있음

```cpp
[&total, factor]
[factor, &total]
[&, factor]
[=, &total]
```

- `&` 또는 `=` 표현이 사용되면, 같은 의미의 변수 capture clause는 또 사용될수 없음
- `this` 식별자는 capture clause에 한번 이상 올수 없음

```cpp
struct S { void f(int i); };

void S::f(int i) {
    [&, i]{};      // OK
    [&, &i]{};     // ERROR: i preceded by & when & is the default
    [=, this]{};   // ERROR: this when = is the default
    [=, *this]{ }; // OK: captures this by value. See below.
    [i, i]{};      // ERROR: i repeated
}
```

- `...`은 [가변 템플릿](https://learn.microsoft.com/en-us/cpp/cpp/ellipses-and-variadic-templates?view=msvc-170)에 나온 **pack expansion**임

```cpp
template<class... Args>
void f(Args... args) {
    auto x = [args...] { return g(args...); };
    x();
}
```


- Lambda 함수를 클래스 멤버 함수의 본문에서 사용하려면 `this` 포인터를 capture clause에 전달해야 멤버 함수와 데이터 멤버에 접근 가능
- **Visual Studio 2017 version 15.3 이후([/std:c++17](https://learn.microsoft.com/en-us/cpp/build/reference/std-specify-language-standard-version?view=msvc-170) 이후 부터 사용 가능)** 부터는 capture clause에서 `*this`를 통해 this pointer를 값으로 접근할 수 있음
- 값에 의한 capture는 lambda가 호출될 때마다 매번 전체 closure를 복사함
- Capture by value는 lambda 함수가 parallel하게 실행되거나, asynchronous로 실행될 때 유용함
- [NUMA](https://brunch.co.kr/@dreaminz/4)와 같은 특정 하드웨어 아키텍처에서도 유용함


Lambda에 capture clause를 사용할 때, 명심해야할 내용(특히 multi-threading을 사용하는 경우)
- Reference capture는 외부 변수를 수정할 때 사용, 값 capture는 안됨(`mutable` 키워드는 복제본이 수정될 수 있게 하지만, 원본은 안됨)
- Reference captures는 외부 변수에 대한 변경을 반영하지만, value capture는 아님
- Reference capture는 lifetime dependency를 가짐, value capture는 아님
  - Lambda가 비동기로 동작하는데, 만약 원본 local variable이 lambda 실행 시점에 없어지면, 런타임 오류로 access violation이 발생

### Generalized capture (C++ 14)
- C++14부터, capture clause에 새로운 변수를 선언하고 초기화할 수 있음
- 초기화는 어떤 표현식도 사용될 수 있고, 타입은 해당 표현식의 결과값을 통해 유추됨
- 이 방식을 통해 `std::unique_ptr` 같은 move-only 변수에 접근할 수 있음

```cpp
pNums = make_unique<vector<int>>(nums);
//...
      auto a = [ptr = move(pNums)]()
        {
           // use ptr
        };
```

## Parameter list
- 파라미터 리스트(또는 표준 문법상으로는 lambda declarator)는 optional임

```cpp
auto y = [] (int first, int second)
{
    return first + second;
};
```

- **C++14**에서 만약 파라미터의 타입이 generic이면, `auto`키워드를 사용할 수 있음
- 이 키워드는 컴파일러에게 함수 호출 연산자를 템플릿으로 만들라고 알려줌
- 파라미터 리스트의 `auto`의 인스턴스들은 구체적인 타입 파라미터와 동등함

```cpp
auto y = [] (auto first, auto second)
{
    return first + second;
};
```

- Lambda 함수는 다른 Lambda 함수를 전달인자로 받을 수 있음 ([Examples of Lambda expressions](https://learn.microsoft.com/en-us/cpp/cpp/examples-of-lambda-expressions?view=msvc-170) 참고)
- 파라미터 리스트는 optional이기 때문에, 만약 lambda 함수에 전달인자를 전달하지 않는다면, 빈 괄호를 생략할 수 있음
- 이 경우, lambda-declarator는 `exception-specification`, `trailing-return-type` 또는 `mutable`을 갖지 않음

## Mutable specification
- 일반적으로 lambda의 함수 호출 연산자는 const-by-value임. `mutable` 키워드를 사용해서 이걸 취소할 수 있음
- 값에 의해 capture된 변수들을 lambda 함수의 본문에서 수정할 수 있게함

## Exception sepcification

- `noexcept` 키워드로 lambda함수가 예외를 반환하지 않는다고 표시할 수 있음
- Microsoft C++ compiler는 `noexcept`로 정의된 함수가 exception을 반환하면 [C4297](https://learn.microsoft.com/en-us/cpp/error-messages/compiler-warnings/compiler-warning-level-1-c4297?view=msvc-170) 경고를 표시함

```cpp
// throw_lambda_expression.cpp
// compile with: /W4 /EHsc
int main() // C4297 expected
{
   []() noexcept { throw 5; }();
}
```

## Return type
- Lambda 함수의 반환 타입은 자동으로 추론됨
- 별도로 _trailing-return-type_ 을 지정한게 아니라면 `auto` 키워드를 쓸필요가 없음
- 반환 타입(return type)은 파라미터 리스트 이후, _trailing-return-type_ 키워드인 `->` 다음에 나와야함
- 만약 lambda 함수 본문이 하나의 반환문만 있거나, 반환값이 없으면 반환 타입(return type)을 생략 가능
- 위의 경우 컴파일러가 반환 타입을 추론하지만, 그외의 경우 `void`로 추론함

```cpp
auto x1 = [](int i){ return i; }; // OK: return type is int
auto x2 = []{ return{ 1, 2 }; };  // ERROR: return type is void, deducing
                                  // return type from braced-init-list isn't valid
```

- Lambda 함수는 다른 Lambda 함수를 반환할수도 있음([Examples of Lambda expressions](https://learn.microsoft.com/en-us/cpp/cpp/examples-of-lambda-expressions?view=msvc-170) 참고)

## Lambda body
- Lambda 함수의 본문에는 일반 함수에서 사용가능한 모든 것이 가능함
- Lambda함수와 일반 함수는 다음과 같은 것들에 접근 가능
  - Captured 변수
  - 파라미터
  - 지역변수
  - 클래스 데이터 멤버(클래스 내에 선언되었거나, `this`가 capture된 경우)
  - static storage duration을 갖는 변수 - ex: global variables

```cpp
// captures_lambda_expression.cpp
// compile with: /W4 /EHsc
#include <iostream>
using namespace std;

int main()
{
   int m = 0;
   int n = 0;
   [&, n] (int a) mutable { m = ++n + a; }(4);
   cout << m << endl << n << endl;
}
```

- `mutable` 키워드를 통해 `n`이 변경될 수 있었음

```
5
0
```


- lambda 함수는 automatic storage duration을 갖는 변수만 capture할 수 있지만, lambda 함수의 본문에서는 static storage duration을 가는 변수도 사용 가능

- 아래 예제에서는 static 변수인 `nextValue`에 접근함

```cpp
void fillVector(vector<int>& v)
{
    // A local static variable.
    static int nextValue = 1;

    // The lambda expression that appears in the following call to
    // the generate function modifies and uses the local static
    // variable nextValue.
    generate(v.begin(), v.end(), [] { return nextValue++; });
    //WARNING: this isn't thread-safe and is shown for illustration only
}
```


```cpp
// compile with: /W4 /EHsc
#include <algorithm>
#include <iostream>
#include <vector>
#include <string>

using namespace std;

template <typename C> void print(const string& s, const C& c) {
    cout << s;

    for (const auto& e : c) {
        cout << e << " ";
    }

    cout << endl;
}

void fillVector(vector<int>& v)
{
    // A local static variable.
    static int nextValue = 1;

    // The lambda expression that appears in the following call to
    // the generate function modifies and uses the local static
    // variable nextValue.
    generate(v.begin(), v.end(), [] { return nextValue++; });
    //WARNING: this isn't thread-safe and is shown for illustration only
}

int main()
{
    // The number of elements in the vector.
    const int elementCount = 9;

    // Create a vector object with each element set to 1.
    vector<int> v(elementCount, 1);

    // These variables hold the previous two elements of the vector.
    int x = 1;
    int y = 1;

    // Sets each element in the vector to the sum of the
    // previous two elements.
    generate_n(v.begin() + 2,
        elementCount - 2,
        [=]() mutable throw() -> int { // lambda is the 3rd parameter
        // Generate current value.
        int n = x + y;
        // Update previous two values.
        x = y;
        y = n;
        return n;
    });
    print("vector v after call to generate_n() with lambda: ", v);

    // Print the local variables x and y.
    // The values of x and y hold their initial values because
    // they are captured by value.
    cout << "x: " << x << " y: " << y << endl;

    // Fill the vector with a sequence of numbers
    fillVector(v);
    print("vector v after 1st call to fillVector(): ", v);
    // Fill the vector with the next sequence of numbers
    fillVector(v);
    print("vector v after 2nd call to fillVector(): ", v);
}
```

```cpp
vector v after call to generate_n() with lambda: 1 1 2 3 5 8 13 21 34
x: 1 y: 1
vector v after 1st call to fillVector(): 1 2 3 4 5 6 7 8 9
vector v after 2nd call to fillVector(): 10 11 12 13 14 15 16 17 18
```

### `constexpr` lambda expressions

- **Visual Studio 2017 version 15.3** 이후([/std:c++17](https://learn.microsoft.com/en-us/cpp/build/reference/std-specify-language-standard-version?view=msvc-170) 이후) lambda 함수에 `constexpr`을 정의할 수 있음

```cpp
int y = 32;
auto answer = [y]() constexpr
{
    int x = 10;
    return y + x;
};

constexpr int Increment(int n)
{
    return [n] { return n + 1; }();
}
```

- 만약 lambda의 결과값이 `constexpr` 함수의 요구사항에 맞으면, 암묵적으로 `constexpr`임

```cpp
auto answer = [](int n)
{
    return 32 + n;
};

constexpr int response = answer(10);
```

- 만약 lambda가 명시적으로/암시적으로 `constexpr`이면, 함수 포인터로의 변환도 `constexpr`이 됨

```cpp
auto Increment = [](int n)
{
    return n + 1;
};

constexpr int(*inc)(int) = Increment;
```

참고: https://learn.microsoft.com/en-us/cpp/cpp/raw-pointers?view=msvc-170#pointers_to_functions
