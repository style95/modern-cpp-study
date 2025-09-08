# 참조(reference)
- 참조는 포인터와 마찬가지로 메모리상 다른 위치에 있는 개체 주소를 저장
- 하지만 포인터와는 달리, 초기화이후 다른 개체를 참조하도록 설정하거나 null로 설정할 수 없음
  - lvalue 참조 : 이름이 있는 변수를 참조. &연산자 사용.
  - rvalue 참조 : 일시적인 객체(값, 리터럴)를 참조. &&연산자 사용.
## lvalue, rvalue?
- C++에서 모든 표현식은 Lvalue 또는 Rvalue
- Lvalue는 단일 표현식 이후에도 없어지지 않고 지속되는 객체. 쉽게 생각해서 이름을 가지는 객체는 Lvalue 
- 그러므로 const 타입을 포함한 모든 변수는 Lvalue
- Rvalue는 표현식이 종료된 이후에는 더이상 존재하지 않는 임시적인 값입니다. (상수 또는 임시 객체)
```cpp
#include <iostream>
#include <string> 
using namespace std;
int main()
{
  int x = 3; // rvalue: 3
  const int y = x;
  int z = x + y; // rvalue: x + y
  int* p = &x; // rvalue: &x
  
  cout << string("one"); // rvalue: string("one") 
  
  ++x;
  x++; // rvalue: x++
}
```
- x, y, z, p 등의 이름을 가지는 변수는 모두 Lvalue 이지만 상수값 3, 임시객체 string("one") 은 표현식이 종료되면 더이상 참조할 수 없는 값이기 때문에 Rvalue.
  - x + y, &x 와 같은 표현식도 마찬가지
- ++x는 lvalue인 반면에 x++은 rvalue.
  - 둘 다 증가된 값을 리턴하지만 ++x는 증가된 x 자신을 리턴하기 때문에 Lvalue, x++은 증가된 복사본을 리턴하기 때문에 Rvalue

## lvalue 참조
lvalue 참조는 비교적 간단하니 아래 예제로 정리
```cpp
int main()
{
    int a = 3, b = 5;
    // 포인터 p
    int *p = &a;    // p는 a의 주소값을 가리킴
    std::cout << *p << std::endl;    // 3

    // 포인터는 다른 개체의 주소로 바꿀 수 있음
    p = &b;
    std::cout << *p << std::endl;    // 5
    
    // lvalue참조 r
    // 포인터는 주소값을 저장하지만, lvalue참조는 변수를 지정해줌
    // 초기화할 때 해당 변수의 주소값을 lvalue참조가 내부적으로 가지고 있음
    int &r = a;    // a에 대한 참조로 초기화.
    std::cout << r << std::endl;    // 3
    std::cout << a << "," << b << std::endl;    // 3,5

    // lvalue참조는 초기화할 때만 그 주소를 저장하기 때문에
    // 이 대입은 r이 b의 변수를 참조하게 하는 것이 아니라
    // r이 참조하고 있는 a의 값 자체를 변화시키는 것
    r = b;         
    std::cout << r << std::endl;    // 5
    std::cout << a << "," << b << std::endl;    // 5,5

    return 0;
}
```

## rvalue 참조
rvalue 참조는 rvalue 로 부터 lvalue 를 구분할 수 있게 해준다.(Rvalue references enable you to distinguish an lvalue from an rvalue)
### 이동 의미론(Move Semantic)
- 이동이란, 메모리에 동적으로 할당된 리소스를 다른 곳으로 이동시키는 행위를 뜻함
- 이동 의미론을 통해 프로그램에서 직접적으로 참조할 수 없는 객체를 전달할 수 있음
- 메모리를 복사하는 방법보다 효율적이므로 프로그램의 퍼포먼스를 향상시키는 데 도움
- 복사와 어떤 차이가 있는지 예제를 통해 확인

#### 복사 생성자 및 복사 대입연산자를 가진 클래스 A
```cpp
#pragma once
#include <iostream>
#include <algorithm>

class A
{
public:
    // Simple constructor.
    A(int nLength) 
        : m_nLength(nLength)
        , m_arrData(new int[nLength]) 
    {
        std::cout << "In A(nLength). Length = " 
            << m_nLength << "." << std::endl;
    }

    // Destructor.
    virtual ~A()
    {
        std::cout << "In ~A(nLength). Length = " << m_nLength << ".";

        if (m_arrData != nullptr)
        {
            std::cout << " Deleting resources.";
            delete[] m_arrData;
        }
        std::cout << std::endl;
    }

    // Copy constructor.
    A(const A& other)
        : m_nLength(other.m_nLength)
        , m_arrData(new int[other.m_nLength])
    {
        m_nLength = other.m_nLength;
        std::cout << "In A(const A&). length = "
            << other.m_nLength << ". Copying resource." << std::endl;

        std::copy(other.m_arrData, other.m_arrData + m_nLength, m_arrData);
    }

    // Copy assignment operator.
    A& operator=(const A& other)
    {
        std::cout << "In operator=(const A&). length = "
            << other.m_nLength << ". Copying resource." << std::endl;

        if (this != &other)
        {
            // Free the existing resource.
            delete[] m_arrData;

            m_nLength = other.m_nLength;
            m_arrData = new int[m_nLength];
            std::copy(other.m_arrData, other.m_arrData + m_nLength, m_arrData);
        }
        return *this;
    }
    
    int Length() const
    {
        return m_nLength;
    }

private:
    int m_nLength;
    int* m_arrData;
};
```

#### rvalue 참조를 이용해 만든 이동 생성자 및 이동 대입 연산자를 가진 클래스 B
```cpp
class B
{
public:
    // Simple constructor.
    B(int nLength)
        : m_nLength(nLength)
        , m_arrData(new int[nLength])
    {
        std::cout << "In B(nLength). Length = "
            << m_nLength << "." << std::endl;
    }

    // Destructor.
    virtual ~B()
    {
        std::cout << "In ~B(nLength). Length = " << m_nLength << ".";

        if (m_arrData != nullptr)
        {
            std::cout << " Deleting resources.";
            delete[] m_arrData;
        }
        std::cout << std::endl;
    }

    // Move constructor.
    B(B&& other) noexcept
        : m_nLength(0)
        , m_arrData(nullptr)
    {
        std::cout << "In B(B&&). length = "
            << other.m_nLength << ".Moving resource." << std::endl;

        // Copy the data pointer and its length from the
        m_nLength = other.m_nLength;
        m_arrData = other.m_arrData;

        // Release the data pointer from the source object so that
        // the destructor does not free the memory multiple times.
        other.m_nLength = 0;
        other.m_arrData = nullptr;
    }

    // Move assignment operator.
    B& operator=(B&& other) noexcept
    {
        std::cout << "In operator=(B&&). length = "
            << other.m_nLength << ". Moving resource." << std::endl;

        if (this != &other)
        {
            // Free the existing resource.
            delete[] m_arrData;

            // Copy the data pointer and its length from the
            m_nLength = other.m_nLength;
            m_arrData = other.m_arrData;

            // Release the data pointer from the source object so that
            // the destructor does not free the memory multiple times.
            other.m_nLength = 0;
            other.m_arrData = nullptr;
        }
        return *this;
    }

    int Length() const
    {
        return m_nLength;
    }

private:
    int m_nLength;
    int* m_arrData;
};
```

#### 두 클래스를 vector에 넣는 작업을 비교
```cpp
#include <vector>

using namespace std;

int main()
{
    // Create two different vector objects and add a few elements to them.
    vector<A> vecA;
    vector<B> vecB;

    vecA.push_back(A(25));
    vecA.push_back(A(75));

    // Insert a new element into the second position of the vector.
    vecA.insert(vecA.begin() + 1, A(50));

    cout << "=======================================" << endl;

    vecB.push_back(B(25));
    vecB.push_back(B(75));

    // Insert a new element into the second position of the vector.
    vecB.insert(vecB.begin() + 1, B(50));

    cout << "=======================================" << endl;

    return 0;
}
```
- vecA.push_back(A(25)): 임시 객체 A(25)는 복사 생성자를 사용하여 vecA의 새 원소로 복사. 
- vecB.push_back(B(25)): 임시 객체 B(25)는 이동 생성자를 사용하여 vecB의 새 원소로 이동.
- vecA.insert(...): vecA의 특정 위치에 새 원소를 삽입할 때, 이미 존재하는 원소들은 복사 대입 연산자를 사용하여 새 위치로 복사됩니다. 삽입되는 새 원소는 복사 생성자를 사용하여 생성됩니다. <br>이 과정은 추가 메모리 할당과 각 원소의 복사를 수반합니다.
- vecB.insert(...): vecB의 특정 위치에 새 원소를 삽입할 때, 이미 존재하는 원소들은 이동 대입 연산자를 사용하여 새 위치로 이동됩니다. 삽입되는 새 원소는 이동 생성자를 사용하여 생성됩니다. <br>이 과정은 원소의 메모리 내용을 단순히 새 위치로 이동시키기 때문에, 복사 생성자/대입 연산자를 사용하는 경우보다 더 효율적입니다.

![img.png](12_reference/rvalue_verctor_result.png)


### 완벽한 전달(Perfect Forwarding)
완벽한 전달은 오버로드된 함수들의 필요를 줄여주고, 전달 문제가 발생하는 것을 피하도록 도와줌. (여기서 전달 문제란, 제네릭 함수를 작성할 때 매개변수로 받은 참조를 또 다른 함수의 매개변수로 전달할 때 발생하는 문제입니다.)

```cpp
struct W
{
    W(int&, int&) {}
};
struct X
{
    X(const int&, int&) {}
};
struct Y
{
    Y(int&, const int&) {}
};
struct Z
{
    Z(const int&, const int&) {}
};
template <typename T, typename A1, typename A2>
T* factory(A1& a1, A2& a2)
{
    return new T(a1, a2);
}
int main()
{
    // W(int&, int&) 함수는 문제 없음.
    int a = 4, b = 5;
    W* pw = factory<W>(a, b);   // OK

    // Z(const int&, const int&) 함수는 에러 발생.
    Z* pz = factory<Z>(2, 2);   // 컴파일 에러
    return 0;
}
```
- `const` 가 아닌 좌측값 참조 타입은 우측값을 받을 수 없기때문에 컴파일 에러
- 이 문제를 해결하기 위해서는 c++11 이전에는 모든 경우의 template 함수 작성
- 인자가 늘어나는 경우에는 더 많은 템플릿 함수 정의 필요...
```cpp
template <typename T, typename A1, typename A2>
T* factory(A1& a1, A2& a2)
{
    return new T(a1, a2);
}
template <typename T, typename A1, typename A2>
T* factory(const A1& a1, A2& a2)
{
    return new T(a1, a2);
}
...
```
- 아래와 같이 우측값 참조를 이용하면 모두 수용할 수 있게된다.
```cpp
template <typename T, typename A1, typename A2>
T* factory(A1&& a1, A2&& a2)
{
    return new T(a1, a2));
}
```
- 위와 같이 구성했을 때 문제가 있는데, a1, a2 는 함수 내부에서 좌측값(lvalue) 이기때문에 인자로 넘어올 때 좌측값인지 우측값인지 판단이 필요하다. 
- 함수 내부에서 다른 함수의 인자로 넘어갈 때도 본래의 성징을 유지해주어야 정확하고 의도된 함수 호출이 가능.
- 이렇게 값의 전달이 성격을 잃지 않고 전달되는것을 `Perfect forwarding`이 필요한데, 아래와 같이 `std::forward` 를 이용하여 가능
  - `std::forward` 함수의 반환값은 T&&으로 매개변수가 lvalue라면 lvalue 또는 rvalue 둘 다 가능하도록 변경해 전달
```cpp
template <typename T, typename A1, typename A2>
T* factory(A1&& a1, A2&& a2)
{
    return new T(std::forward<A1>(a1), std::forward<A2>(a2));
} 
```

#### 활용
```cpp
int main()
{
    int a = 4, b = 5;
    W* pw = factory<W>(a, b);    // W* factory<W, int&, int&>(int &a1, int &a2)
    X* px = factory<X>(2, b);    // X* factory<X, int, int&>(int &&a1, int &a2)
    Y* py = factory<Y>(a, 2);    // Y* factory<Y, int&, int>(int &a1, int &&a2)
    Z* pz = factory<Z>(2, 2);    // Z* factory<Z, int, int>(int &&a1, int &&a2)

    // 번외
    // b는 lvalue이기 때문에 factory 함수에서 lvalue참조로 받지만.
    // factory함수 내 std::forward함수를 통해 lvalue인 b를 rvalue로 Z구조체 생성자에 전달.
    Z* pz2 = factory<Z>(2, b);    // Z* factory<Z, int, int&>(int &&a1, int &a2)

    delete pw;
    delete px;
    delete py;
    delete pz;
    delete pz2;

    return 0;
}
```