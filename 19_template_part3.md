# Name Resolution for Locally Declared Names

템플릿 이름은 템플릿 전달인자의 유무와 무관하게 참조될 수 있음<br>
클래스 템플릿의 범위 내에서는, 이름 그 자체가 템플릿을 나타냄<br>
템플릿 구체화 또는 부분 구체화의 범위 내에서는, 이름 그 자체는 구체화 또는 부분 구체화를 나타냄<br>
적절한 템플릿 전달인자를 이용해서, 다른 구체화나 부분 구체화 템플릿을 참조할 수 있음

## Example: Specialization versus partial specialization

```cpp
// template_name_resolution3.cpp
// compile with: /c
template <class T> class A {
   A* a1;   // A refers to A<T>
   A<int>* a2;  // A<int> refers to a specialization of A.
   A<T*>* a3;   // A<T*> refers to the partial specialization A<T*>.
};

template <class T> class A<T*> {
   A* a4; // A refers to A<T*>.
};

template<> class A<int> {
   A* a5; // A refers to A<int>.
};
```


## Example: Name conflict between template parameter and object

만약 템플릿 파라미터와 다른 오브젝트 간에 이름 충돌이 발생하면, 템플릿 파라미터는 가려질 수도 있고, 가려지지 못할 수도 있음<br>
다음의 룰을 통해 우선순위를 결정함

템플릿 파라미터는 그것이 처음 나타나고 순간부터, 클래스나 함수 템플릿의 끝까지의 범위를 가짐<br>
만약 그 이름이 템플릿 전달인자나 베이스 클래스 리스트에 다시 나타날 경우, 그것은 같은 타입을 나타냄<br>
표준 C++에서는 템플릿 파라미터와 동일한 다른 이름은 같은 범위에 선언될 수 없음<br>
MS 확장은 템플릿 파라미터가 템플릿의 범위 내에서 재정의되는 것을 허용<br>

아래 예제에서는 클래스 템플릿에서 템플릿 파라미터를 베이스 구체화를 위해 사용한 예제임

```cpp
// template_name_resolution4.cpp
// compile with: /EHsc
template <class T>
class Base1 {};

template <class T>
class Derived1 : Base1<T> {};

int main() {
   // Derived1<int> d;
}
```

## Example: Define member function outside class template

멤버 함수가 클래스 템플릿 외부에 정의된 경우, 다른 템플릿 파라미터 이름이 사용될 수 있음<br>
만약 클래스 템플릿 멤버 함수의 정의에서 선언과 다른 템플릿 파라미터 이름을 사용하고,<br>
다른 멤버 선언과 이름이 충돌한다면, 템플릿 내의 멤버 선언이 우선순위를 가짐

```cpp
// template_name_resolution5.cpp
// compile with: /EHsc
#include <iostream>
using namespace std;

template <class T> class C {
public:
   struct Z {
      Z() { cout << "Z::Z()" << endl; }
   };
   void f();
};

template <class Z>
void C<Z>::f() {
   // Z refers to the struct Z, not to the template arg;
   // Therefore, the constructor for struct Z will be called.
   Z z;
}

int main() {
   C<int> c;
   c.f();
}
```

```bash
Z::Z()
```


## Example: Define template or member function outside namespace

만약 함수템플릿이나 멤버 함수를 템플릿이 정의된 네임스페이스 외부에 정의하는 경우,<br>
 템플릿 전달인자가 네임스페이스 내의 다른 멤버의 이름보다 우선함

```cpp
// template_name_resolution6.cpp
// compile with: /EHsc
#include <iostream>
using namespace std;

namespace NS {
   void g() { cout << "NS::g" << endl; }

   template <class T> struct C {
      void f();
      void g() { cout << "C<T>::g" << endl; }
   };
};

template <class T>
void NS::C<T>::f() {
   g(); // C<T>::g, not NS::g
};

int main() {
   NS::C<int> c;
   c.f();
}
```

```bash
C<T>::g
```

## Example: Base class or member name hides template argument

템플릿 선언 외부에 있는 정의들에서, 만약 템플릿 클래스가, 템플릿 전달인자에 종속적이지 않은 하나의 베이스 클래스를 가지고,<br>
그 베이스 클래스나, 멤버 중 하나가 템플릿 전달인자와 같은 이름을 가진 경우, 베이스 클래스나, 멤버는 템플릿 전달인자를 가린다.

```cpp
// template_name_resolution7.cpp
// compile with: /EHsc
#include <iostream>
using namespace std;

struct B {
   int i;
   void print() { cout << "Base" << endl; }
};

template <class T, int i> struct C : public B {
   void f();
};

template <class B, int i>
void C<B, i>::f() {
   B b;   // Base class b, not template argument.
   b.print();
   i = 1; // Set base class's i to 1.
}

int main() {
   C<int, 1> c;
   c.f();
   cout << c.i << endl;
}
```

```bash
Base
1
```

## 정리

1. 클래스 템플릿 외부에 멤버 함수를 정의: 템플릿의 멤버가 우선함
2. 템플릿이 정의된 네임스페이스 외부에 멤버함수를 정의: 템플릿 파라미터가 우선함
3. 베이스 클래스(템플릿 파라미터에 무관한)가 있는 템플릿 정의 외부에 멤버함수를 정의: 베이스 클래스나 템플릿의 다른 멤버가 우선함

# Overload resolution of function template calls

함수 템플릿은 같은 이름을 가진 템플릿이 아닌 함수를 오버로드 할 수 있음<br>
컴파일러는 먼저 템플릿 전달인자를 추론해서 함수 템플릿의 유일한 구체화 버전을 찾으려고 시도함<br>
만약 템플릿 전달인자 추론에 실패하면, 템플릿 함수 오버로딩과 비 템플릿 함수 오버로딩 둘다를 고려<br>
이런 다른 오버로드들을 "candidate set"이라고 부름<br>
만약 템플릿 전달인자 추론에 성공하면, 만들어진 함수를 candidate set 에 있는 다른 함수들과 비교하고,<br>
overload resolution 룰에 따라 가장 잘 매치되는 함수를 선택함
자세한 내용은 [함수 오버로딩](https://learn.microsoft.com/en-us/cpp/cpp/function-overloading?view=msvc-170) 참고

## Example: Choose a non-template function

만약 비 템플릿 함수가 함수 템플릿과 동일하게 잘 매치되면, 비 템플릿 함수가 선택됨<br>
(템플릿 전달인자가 명시적으로 지정된 경우가 아니라면)

```cpp
// template_name_resolution9.cpp
// compile with: /EHsc
#include <iostream>
using namespace std;

void f(int, int) { cout << "f(int, int)" << endl; }
void f(char, char) { cout << "f(char, char)" << endl; }

template <class T1, class T2>
void f(T1, T2)
{
   cout << "void f(T1, T2)" << endl;
};

int main()
{
   f(1, 1);   // Equally good match; choose the non-template function.
   f('a', 1); // Chooses the function template.
   f<int, int>(2, 2);  // Template arguments explicitly specified.
}
```

```bash
f(int, int)
void f(T1, T2)
void f(T1, T2)
```

## Example: Exact match function template preferred

다음 예제는 만약 비 템플릿 함수가 변환을 필요로 하면, 함수 템플릿이 선호됨을 나타냄

```cpp
// template_name_resolution10.cpp
// compile with: /EHsc
#include <iostream>
using namespace std;

void f(int, int) { cout << "f(int, int)" << endl; }

template <class T1, class T2>
void f(T1, T2)
{
   cout << "void f(T1, T2)" << endl;
};

int main()
{
   long l = 0;
   int i = 0;
   // Call the function template f(long, int) because f(int, int)
   // would require a conversion from long to int.
   f(l, i);
}
```

```bash
void f(T1, T2)
```

# Source code organization (C++ Templates)

- 클래스 템플릿을 정의할 때 멤버 정의가 필요할 때 컴파일러에 표시되는 방식으로 소스 코드를 구성해야함
- 포함 모델(inclusion model) 또는 명시적 인스턴스화 모델(explicit instantiation model)을 사용할 수 있음
- 포함 모델에서는 템플릿을 사용하는 모든 파일에 멤버 정의를 포함
- 이 접근 방식은 가장 간단하며 템플릿에 사용할 수 있는 구체적인 타입 측면에서 최대의 유연성을 제공
- 단점은 컴파일 시간이 늘어날 수 있음(프로젝트나 포함된 파일 자체가 큰 경우 시간이 많이 소요됨)
- 명시적 인스턴스화 접근 방식을 사용하면 템플릿 자체가 특정 타입에 대한 구체적인 클래스 또는 클래스 멤버를 인스턴스화함
- 이 접근 방식은 컴파일 시간을 단축할 수 있지만 템플릿 구현자가 미리 활성화한 클래스로만 사용이 제한
- 일반적으로 컴파일 시간이 문제가 되지 않는 한 포함 모델을 사용하는 것이 좋음

## Background

- 템플릿은 컴파일러가 템플릿이나 해당 멤버에 대한 오브젝트 코드를 생성하지 않는다는 점에서 일반 클래스와 다름.
- 템플릿이 구체적인 타입으로 인스턴스화될 때까지 생성할 것이 없음
- 컴파일러가 `MyClass<int> mc;` 와 같은 템플릿 인스턴스화를 발견하고 해당 시그니처를 갖는 클래스가 아직 존재하지 않으면 새 클래스를 생성
- 또한 사용되는 모든 멤버 함수에 대한 코드를 생성하려고 시도함
- 해당 정의가 컴파일 중인 .cpp 파일에 직접 또는 간접적으로 #include되지 않은 파일에 있는 경우 컴파일러는 해당 정의를 볼 수 없음
- 이는 컴파일러의 관점에서 볼 때 반드시 오류는 아님
- 함수는 링커가 찾을 수 있는 다른 번역 단위(translation unit)에서 정의될 수 있음
- 링커가 해당 코드를 찾지 못하면 해결되지 않은 외부 오류가 발생

## The inclusion model

템플릿 정의를 번역 단위에 보여지도록 하는 가장 간단하고 일반적인 방법 정의들을 헤더 파일 자체에 추가하는 것임<br>
템플릿을 사용하는 임의의 `.cpp` 파일을 단순히 헤더를 `#include` 하면 됨<br>
이 방식은 표준 라이브러리에 사용되었음


```cpp
#ifndef MYARRAY
#define MYARRAY
#include <iostream>

template<typename T, size_t N>
class MyArray
{
    T arr[N];
public:
    // Full definitions:
    MyArray(){}
    void Print()
    {
        for (const auto v : arr)
        {
            std::cout << v << " , ";
        }
    }

    T& operator[](int i)
   {
       return arr[i];
   }
};
#endif
```

이 방식을 사용하면, 컴파일러는 완전한 템플릿 정의에 접근할 수 있고, 동적으로 임의의 타입을 위해 템플릿을 인스턴스화 할 수 있음<br>
이 방식은 간단하고 상대적으로 유지보수하기 쉬움<br>
그러나 포함 모델은 컴파일 시간의 측면에서 비용이 듬<br>
큰 프로그램에서는 이 비용이 매우 클 수 있으며, 특히 템플릿 헤더에 다른 헤더를 `#include` 하는 경우 더 그러함<br>
헤더를 `#include`하는 모든 `.cpp`파일은 자기 자신만의 함수 템플릿과 모든 정의의 복제본을 갖게 됨<br>
링커는 일반적으로 이런 것들 중에서 선별하기 때문에, 특정 함수를 위해 여러개의 정의를 갖게되지는 않음<br>
그러나 이 작업 자체에 시간이 소요됨<br>
크기가 작은 프로그램에서는 이런 추가 컴파일 시간이 그리 크지 않음

## The explicit instantiation model

만약 포함 모델이 프로젝트에 적합하지 않고, 템플릿을 구체화하기 위한 타입들의 세트를 알고 있다면, <br>
템플릿 코드를 `.h`와 `.cpp` 파일에 나눌 수 있고, `.cpp`파일은 명시적으로 템플릿을 구체화하게 할 수 있음<br>
이 방식은 컴파일러가 사용자의 인스턴스화를 마주쳤을 때 볼 수 있는 오브젝트 코드를 생성함

`template`이라는 키워드와 인스턴스화할 엔티티의 서명(signature)를 사용해서 명시적인 인스턴스를 만들 수 있음<br>
여기서의 엔티티는 타입이나 멤버가 될 수 있음<br>
만약 명시적으로 타입을 인스턴스화 하였다면, 모든 멤버가 인스턴스화 됨

`MyArray.h` 파일은 템플릿 클래스인 `MyArray`를 선언함

```cpp
//MyArray.h
#ifndef MYARRAY
#define MYARRAY

template<typename T, size_t N>
class MyArray
{
    T arr[N];
public:
    MyArray();
    void Print();
    T& operator[](int i);
};
#endif
```

소스 파일인 `MyArray.cpp`는 명시적으로 `template MyArray<double, 5>` 와 `template MyArray<string, 5>`를 인스턴스화 함

```cpp
//MyArray.cpp
#include <iostream>
#include "MyArray.h"

using namespace std;

template<typename T, size_t N>
MyArray<T,N>::MyArray(){}

template<typename T, size_t N>
void MyArray<T,N>::Print()
{
    for (const auto v : arr)
    {
        cout << v << "'";
    }
    cout << endl;
}

template MyArray<double, 5>;
template MyArray<string, 5>;
```

위의 예제에서 명시적인 인스턴스들이 `.cpp` 파일의 아래쪽에 있음<br>
`MyArray`는 `double`이나 `String` 타입용으로만 사용될(may) 수 있음

> **Note** <br>
> C++11 부터 `export` 키워드는 템플릿 정의의 컨텍스트에서는 deprecated 되었음<br>
> 실질적인 측면에서 이는 영향이 적은데, 이는 대부분의 컴파일러가 이 기능을 지원하지 않기 때문임
