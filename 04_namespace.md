# Namespace

`Namespace`는 내부 식별자(형식, 함수, 변수 등의 이름)에 범위를 제공하는 선언적 영역이며 아래와 같은 특징이 있습니다.
- 충돌 방지: 서로 다른 라이브러리 또는 모듈에서 같은 이름의 함수나 클래스를 사용할 때 충돌을 방지합니다.
- 코드 구조화: 관련 있는 코드를 그룹화하여 구조화하는 데 도움을 줍니다.
- 명시적 사용: namespace 안에 있는 이름을 사용할 때는 namespace 이름을 명시해야 합니다. 예를 들어, std::vector는 표준 라이브러리 std의 vector를 의미합니다.

아래와 같이 ContosoData 라는 Namespace 가 있을 때, 외부 코드가 해당 멤버에 액세스하기위해 세 가지 방법을 사용할 수 있습니다.
```cpp
namespace ContosoData
{
    class ObjectManager
    {
    public:
        void DoSomething() {}
    };
    void Func(ObjectManager) {}
}
```

- 정규화된 이름 사용
```cpp
ContosoData::ObjectManager mgr;
mgr.DoSomething();
ContosoData::Func(mgr);
```
- using declaration 을 사용하여 하나의 식별자를 범위로 가져오기
```cpp
using ContosoData::ObjectManager;
ObjectManager mgr;
mgr.DoSomething();
```
- using directive 를 사용하여 네임스페이스의 모든 식별자를 범위로 가져오기
```cpp
using namespace ContosoData;

ObjectManager mgr;
mgr.DoSomething();
Func(mgr);
```

### using directives
- using directive 를 사용하면 네임스페이스에 있는 모든 이름을 명시적 한정자로 namespace-name 없이 사용할 수 있습니다.
- 네임스페이스에 여러 식별자를 사용하는 경우 구현 파일(예: *.cpp)에 using directive 를 사용.
- 한 개 또는 두 개의 식별자만 사용하는 경우에는 해당 식별자만 범위로 가져오는 선언을 고려.

> using 지시문은 .cpp 파일 맨 위나(파일 범위) 클래스 또는 함수 정의 내에 배치할 수 있습니다. <br/>
> 해당 헤더를 포함하는 모든 파일이 네임스페이스의 모든 식별자를 범위로 가져오기 때문에 일반적으로 헤더 파일(*.h)에는 using 지시문을 넣지 않습니다.
 
## Declaring namespaces and namespace members
- 일반적으로 헤더 파일에서 네임스페이스를 선언.
```cpp
//contosoData.h
#pragma once
namespace ContosoDataServer
{
    void Foo();
    int Bar();
}
```
- contosodata.cpp의 함수 구현은 파일 맨 위에 지시문을 배치 **using 하는 경우에도 정규화된 이름을 사용**.
```cpp
#include "contosodata.h"
using namespace ContosoDataServer;

void ContosoDataServer::Foo() // use fully-qualified name here!
{
   // no qualification needed for Bar()
   Bar();
}

int ContosoDataServer::Bar(){return 0;} // use fully-qualified name here!
```
- 단일 파일의 여러 블록과 여러 파일에서 네임스페이스를 선언할 수 있음. 컴파일러가 전처리 중에 파트를 결합하며 결과로 생성된 네임스페이스에는 모든 파트에서 선언된 멤버가 모두 포함
```cpp
// 파일 1
namespace MyNamespace {
    void FunctionOne() {
        // ...
    }
}

// 파일 2
namespace MyNamespace {
    void FunctionTwo() {
        // ...
    }
} 
```

## 전역 Namespace
- 식별자가 명시적 네임스페이스에서 선언되지 않은 경우 암시적 전역 네임스페이스에 포함.
- 일반적으로 전역 네임스페이스에 있어야 기본 함수를 제외하고 가능하면 전역 범위에서 선언하지 않도록 해야함.
- 전역 식별자를 명시적으로 한정하려면 `::SomeFunction(x);` 와 같이 범위 확인 연산자를 이름 없이 사용

## 중첩 Namespace
- 자식 네임스페이스는 부모 멤버에 대한 정규화되지 않은 액세스 권한을 갖지만,
- 부모 멤버는 중첩된 네임스페이스에 대한 정규화되지 않은 액세스 권한을 갖지 않음
```cpp
namespace ContosoDataServer
{
    void Foo();

    namespace Details
    {
        int CountImpl;
        void Ban() { return Foo(); } // 인라인 선언 없이 부모 네임스페이스의 함수호출  
    }

    int Bar(){...};
    int Baz(int i) { return Details::CountImpl; } // 자식 네임스페이스의 변수 선언을 위해 인라인 선언이 반드시 필요
}
```

## Inline Namespace
- 일반적인 중첩된 네임스페이스와 달리, 인라인 네임스페이스의 멤버는 부모 네임스페이스의 멤버로 처리.
- 또한 인라인 네임스페이스에서 선언된 템플릿의 부모 네임스페이스에서 특수화를 선언할 수 있음
```cpp
//Header.h
#include <string>

namespace Test
{
    namespace old_ns
    {
        std::string Func() { return std::string("Hello from old"); }
    }

    inline namespace new_ns
    {
        std::string Func() { return std::string("Hello from new"); }
    }
}

// main.cpp
#include "header.h"
#include <string>
#include <iostream>

int main()
{
    using namespace Test;
    using namespace std;

    string s = Func(); // new_ns namespace 명시하지 않고 Func 사용
    std::cout << s << std::endl; // "Hello from new"
    return 0;
} 
```
- 다음 예제는 Inline Namespace 에서 선언된 템플릿을 부모에서 특수화 선언을 할 수 있는 방법.
```cpp
namespace Parent
{
    inline namespace new_ns
    {
         template <typename T>
         struct C
         {
             T member;
         };
    }
    // template<>는 이어지는 클래스 정의가 템플릿의 특정 타입에 대한 특수화임을 의미(명시적 특수화)
    // 일반적인 정의가 아닌 특정 타입에 대해 다른 구현을 제공하고 싶을 때 사용
     template<>
     class C<int> {};
} 
```
- 위 코드의 결과로 `Parent::C<int>` 는 빈 클래스를 갖고, `Parent::C<char>` 은 char member 를 갖는 구조체가 됨

## Namespace aliases
- 네임스페이스 이름은 고유해야 하는데 그러다보면 이름이 너무 짧지 않아야 함.
- 이름 길이로 인해 코드를 읽기 어렵거나 using 지시문을 사용할 수 없는 헤더 파일에 효율적인 선언을 위해 Namespace aliases 사용할 수 있음
```cpp
namespace a_very_long_namespace_name { class Foo {}; }
namespace AVLNN = a_very_long_namespace_name; // AVLNN is Namespace aliases
void Bar(AVLNN::Foo foo){ }
```

## anonymous Namespace
익명 namespace는 파일 내에서만 접근 가능한 유일한 이름을 생성. 다른 파일에서는 접근할 수 없어, 파일 내부적으로만 사용될 함수나 변수에 유용합니다.
```cpp
namespace {
    void InternalFunction() {
        // 파일 내부에서만 사용되는 함수
    }
}
```
