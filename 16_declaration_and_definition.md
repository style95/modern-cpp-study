## 기본 제공 형식

### void
- 함수 반환 형식으로 사용되는 경우 함수가 값을 반환하지 않도록 지정
- 함수의 매개 변수 목록에 void 사용되는 경우 함수가 매개 변수를 사용하지 않음을 지정
- 포인터 선언에 사용되는 경우 포인터 void 가 **범용**임을 지정

```cpp
// void.cpp

void return_nothing()
{
   // A void function can have a return with no argument,
   // or no return statement.
}

void vobject;   // C2182
void *pv;   // okay
int *pint; int i;
int main()
{
   pv = &i;
   // Cast is optional in C, required in C++
   pint = (int *)pv;
}
```

### chat
char, wchar_t, char8_t, char16_t, char32_t 와 같이 다양한 타입이 있음

- char
  - 가장 기본적인 문자 타입
  - 보통 1바이트(8비트) 크기를 가지며, 이는 플랫폼에 따라 다를 수 있음
  - ASCII 문자 세트를 저장하는 데 사용되며, 확장 ASCII나 다른 인코딩을 사용할 경우 한계가 있음
  - signed char와 unsigned char 타입도 있으며, 이는 각각 부호 있는 정수와 부호 없는 정수를 나타내는 데 사용

- wchar_t
  - "wide character"를 나타내는 타입으로, 보통 유니코드 문자를 저장하는 데 사용
  - 크기는 플랫폼에 따라 다르며, 일반적으로 2바이트(Windows) 또는 4바이트(Unix/Linux)
  - 다양한 언어와 문자 세트를 지원하기 위해 설계

- char16_t, char32_t
  - C++11에서 도입된 UTF-16과 UTF-32 유니코드 인코딩을 나타내기 위한 타입
  - char16_t는 2바이트 크기를 가지며, UTF-16 인코딩 문자를 저장하는 데 사용
  - char32_t는 4바이트 크기를 가지며, UTF-32 인코딩 문자를 저장하는 데 사용
  - 이 타입들은 플랫폼 독립적이며, 유니코드 문자의 인코딩에 대해 명확한 크기를 제공

- char8_t
  - C++20에서 도입된 타입으로, UTF-8 인코딩 문자를 나타내기 위해 사용
  - 1바이트 크기를 가지며, UTF-8 문자열을 더 명확하게 다룰 수 있도록 함
  - 이전 버전의 C++에서는 char 타입을 사용해 UTF-8 문자열을 다루곤 했지만, char8_t는 UTF-8 인코딩에 대한 명시적인 지원.

```cpp
char     ch1{ 'a' };  // or { u8'a' }
wchar_t  ch2{ L'a' };
char16_t ch3{ u'a' };
char32_t ch4{ U'a' };
```
- L 접두사는 해당 문자가 `wide character`로 처리되어야 함을 의미
- u 접두사는 해당 문자가 UTF-16 인코딩을 사용함을 의미
- U 접두사는 해당 문자가 UTF-32 인코딩을 사용함을 의미

### int
- __int8, __int16, __int32, __int64 등의 타입으로 크기가 지정된 정수 형식을 지원하여 다양한 컴파일러와 시스템에서 일관된 크기와 동작을 보장


## 선언(Declaration) 및 정의(Definition)

### 선언(Declaration)
- 선언은 이름과 타입의 결합으로, 프로그램 내에서 변수, 함수, 클래스 등의 식별자가 어떤 것을 의미하는지 컴파일러에게 알리지만, 메모리 할당이나 값의 할당을 수반하지는 않음. 
- 선언의 목적은 식별자의 존재를 알리고, 해당 식별자가 사용되는 범위 안에서의 그 의미를 정의하는 것.

  - 변수나 함수의 이름을 컴파일러에게 소개합니다.
  - 변수의 타입이나 함수의 반환 타입, 매개변수를 명시합니다.

```cpp
extern int x; // 변수 x의 선언
int sum(int, int); // 함수 sum의 선언
```
- `extern` 키워드는 변수나 함수가 다른 곳에서 정의됨을 나타내는 선언에 사용. 링킹 시 해당 식별자의 정의를 찾을 수 있게 함.

### 정의(Definition)
- 정의는 프로그램의 실체를 생성.
- 변수의 정의는 메모리에 공간을 할당하고, 함수의 정의는 함수가 호출될 때 실행될 코드를 제공.
- 클래스의 정의는 클래스의 모든 멤버를 포함.

  - 변수나 함수의 실제 구현을 나타냅니다.
  - 메모리 할당이 일어나며, 변수에 대해서는 초기화를, 함수에 대해서는 구현을 제공할 수 있습니다.
```cpp
int x; // 변수 x의 정의 및 메모리 할당
int sum(int a, int b) { return a + b; } // 함수 sum의 정의 및 구현
```

### 선언과 정의의 차이
- 선언은 식별자에 대해 컴파일러에게 알리는 역할을 하며, 메모리 할당을 수반하지 않음
- 정의는 선언을 포함하며, 식별자에 대한 메모리를 할당하고 필요한 경우 초기값을 제공
- C++ 표준은 한 번만 정의될 수 있지만(One Definition Rule, ODR), 여러 번 선언될 수 있음

### 중요한 규칙과 팁
- 모든 정의는 선언이지만, 모든 선언이 정의는 아님
- 헤더 파일에서는 일반적으로 함수와 변수의 선언이 위치, 정의는 소스(.cpp) 파일에 위치
- 함수 선언에서 매개변수의 이름은 생략할 수 있지만, 타입은 생략할 수 없음

## Storage Class

### Storage Class 의 종류
- Storage Class 는 변수나 함수와 같은 식별자의 저장 기간(Storage Duration), 가시성(Linkage), 그리고 메모리 위치를 결정하는 중요한 요소
- Storage Class 는 프로그램의 다양한 부분에서 객체의 생명주기를 관리하는 데 사용
- Storage Class 는 변수의 가시성과 생명주기를 제어하는 데 필수적인 요소. 이를 통해 프로그램의 메모리 사용 효율성과 성능을 최적화할 수 있으며, 전역 변수의 남용을 방지하고 코드의 모듈성을 향상시킬 수 있음.
- C++에서는 주로 다음과 같은 Storage Class 가 사용됨
  - auto
  - static
  - extern
  - thread_local

1. auto
   - C++11 이전에는 자동 Storage 기간을 가진 지역 변수를 명시하는 데 사용.
   - C++11부터는 타입 추론에 사용되는 키워드로 의미가 변경.
   - 지역 변수에 대한 기본 Storage 클래스. 함수 블록이 실행될 때 생성되고, 블록 실행이 종료되면 소멸
2. static
   - 지역 변수에 사용될 경우, 프로그램의 실행이 시작될 때 생성되고 프로그램이 종료될 때까지 존재
   - 전역 변수나 함수에 사용될 경우, 파일 내에서만 접근 가능한 내부 연결을 가지게 함
   - 초기화되지 않은 static 변수는 기본적으로 0으로 초기화
    ```cpp
    // static1.cpp
    // compile with: /EHsc
    #include <iostream>
    
    using namespace std;
    void showstat( int curr ) {
       static int nStatic;    // Value of nStatic is retained
                              // between each function call
       nStatic += curr;
       cout << "nStatic is " << nStatic << endl;
    }
    
    int main() {
       for ( int i = 0; i < 5; i++ )
          showstat( i );
    }
   
    // output
    nStatic is 0
    nStatic is 1
    nStatic is 3
    nStatic is 6
    nStatic is 10
    ```
   
    ```cpp
    // static2.cpp
    // compile with: /EHsc
    #include <iostream>
    
    using namespace std;
    class CMyClass {
    public:
       static int m_i;
    };
    
    int CMyClass::m_i = 0;
    CMyClass myObject1;
    CMyClass myObject2;
    
    int main() {
       cout << myObject1.m_i << endl;
       cout << myObject2.m_i << endl;
    
       myObject1.m_i = 1;
       cout << myObject1.m_i << endl;
       cout << myObject2.m_i << endl;
    
       myObject2.m_i = 2;
       cout << myObject1.m_i << endl;
       cout << myObject2.m_i << endl;
    
       CMyClass::m_i = 3;
       cout << myObject1.m_i << endl;
       cout << myObject2.m_i << endl;
    }
    
    // output
    0
    0
    1
    1
    2
    2
    3
    3
    ```
3. extern
   - 다른 파일에 정의된 전역 변수나 함수에 대한 참조를 선언하는 데 사용
   - extern 으로 선언된 식별자는 프로그램의 어디에서나 접근할 수 있는 외부 연결을 가짐
4. thread_local (C++11 이후)
   - 각 스레드마다 고유한 인스턴스를 가지는 변수를 선언하는 데 사용
   - 변수의 생명주기는 스레드의 시작과 종료에 연결
   - 멀티스레딩 프로그램에서 스레드마다 고유한 상태를 유지해야 하는 경우(예: 스레드별 로그 카운터, 스레드별 랜덤 넘버 제너레이터 상태 등)에 적합한 솔루션
   - 그러나 thread_local 변수의 사용은 추가 메모리 사용과 초기화 비용을 수반하므로, 필요한 경우에만 사용하는 것이 좋음
    ```cpp
    thread_local float f = 42.0; // Global namespace. Not implicitly static.
    
    struct S // cannot be applied to type definition
    {
        thread_local int i; // Illegal. The member must be static.
        thread_local static char buf[10]; // OK
    };
    
    void DoSomething()
    {
        // Apply thread_local to a local variable.
        // Implicitly "thread_local static S my_struct".
        thread_local S my_struct;
    } 
    ```

### Storage Duration
   - 자동(automatic): 함수 블록 내에서 선언된 변수들이 이에 해당하며, 블록 실행이 종료될 때 소멸.
   - 정적(static): 프로그램 실행 시작 시 생성되고, 프로그램 종료 시 소멸. static과 extern 변수가 여기에 해당.
   - 스레드 지역(thread-local): 각 스레드마다 고유한 저장소 기간을 갖음. C++11부터 지원.
   - 동적(dynamic): new나 malloc을 통해 할당되고, delete나 free를 통해 명시적으로 해제.

## alignas
- alignas는 C++11에서 도입된 키워드로, 변수나 타입의 메모리 정렬(alignment)을 지정할 때 사용.
- 메모리 정렬은 변수가 메모리 상에서 시작되는 주소의 정렬 조건을 명시하는 것으로, 특정 바이트 경계에 맞추어 데이터를 배치하도록 컴파일러에 지시
- 데이터 접근의 효율성을 높이고, 특정 하드웨어 아키텍처에서 요구하는 정렬 제약 조건을 충족시키기 위해 필요
- envoy 에서는 별로 사용되지 않고 있음(깊이있게 다루지 않음)

```cpp
alignas(16) char array[16]; // 16바이트 경계에 정렬된 char 배열
```
- 예제에서 array는 16바이트 경계에 정렬되도록 지정. 이는 배열의 시작 주소가 16의 배수가 되어야 함을 의미.

<br>

## auto

- C++11부터 `auto` 는 타입 추론(type inference)에 사용되며, 변수의 타입을 컴파일러가 초기화 식(expression)을 바탕으로 자동으로 결정하게 하는데 사용
- 이는 코드의 가독성을 향상시키고, 특히 복잡한 타입 이름을 직접 작성하는 번거로움을 줄여 줌

### auto 의 사용
- auto 키워드를 사용하여 변수를 선언할 때, 변수의 타입은 초기화 식을 통해 결정
- 컴파일 시점에 auto로 선언된 변수의 실제 타입이 결정되며, 이 타입은 실행 도중에 변경될 수 없음

```cpp
auto x = 5; // x는 int로 추론됩니다.
auto y = 3.14; // y는 double로 추론됩니다.
auto ptr = &x; // ptr는 int*로 추론됩니다.
```

### 함수 반환 타입과 `auto`
```cpp
auto sum(int x, int y) {
    return x + y;
}
// sum 함수의 반환 타입은 int로 추론됩니다.
```
- C++14부터는 auto를 사용하여 함수의 반환 타입도 추론할 수 있음
- 템플릿 함수나 람다 표현식에서 특히 유용하게 사용

#### 템플릿 함수
```cpp
#include <iostream>

template<typename T, typename U>
auto add(T t, U u) -> decltype(t + u) {
    return t + u;
}

int main() {
    auto result = add(1, 2.5); // int와 double의 합, 결과는 double로 추론됩니다.
    std::cout << result << std::endl; // 출력: 3.5
    return 0;
}
```

#### 람다 표현식
```cpp
#include <iostream>
#include <vector>
#include <algorithm>

int main() {
    std::vector<int> vec = {1, 2, 3, 4, 5};
    
    auto lambda = [](auto input) { return input * input; };
    
    std::for_each(vec.begin(), vec.end(), [&](int x) {
        auto squared = lambda(x);
        std::cout << squared << " ";
    });
    // 출력: 1 4 9 16 25
    
    return 0;
}
```
- 이 예제에서 람다 표현식 `[](auto input) { return input * input; }`는 어떤 타입의 입력에 대해서도 작동할 수 있으며, 입력 값을 제곱한 값을 반환
- auto를 사용함으로써 람다 표현식이 다양한 타입을 유연하게 처리할 수 있게 되며, 반환 타입 또한 컴파일러에 의해 자동으로 추론
  - (C++20부터 람다 표현식에 템플릿 매개변수를 사용할 수 있게 되었음)
    - == `auto lambda = []<typename T>(T input) { return input * input; };` 

### 범위 기반 for 문과 `auto`

```cpp
std::vector<double> vec = {1.0, 2.0, 3.0};
for (auto elem : vec) {
    std::cout << elem << std::endl;
}
// elem는 vec의 각 요소를 순회하면서 double 타입으로 추론됩니다.
```
- auto는 범위 기반 for 문(range-based for loop)에서 컨테이너의 요소 타입을 자동으로 추론하는 데 사용
- 반복자(iterator) 등 복잡한 타입을 직접 명시하지 않고도 요소에 접근할 수 있음


## Const
- C++에서 const 키워드는 상수를 선언하는 데 사용
- 변수의 값을 변경할 수 없게 만들어, 프로그램의 안정성을 높이고, 의도치 않은 변경으로부터 변수를 보호
- const는 변수, 포인터, 함수 매개변수, 반환 타입, 멤버 함수 등 다양한 곳에서 사용될 수 있음

### 기본 사용
```cpp
// constant_values1.cpp
int main() {
   const int i = 5;
   i = 10;   // C3892
   i++;   // C2105
}
```
- 변수를 const로 선언하면, 그 변수는 초기화 이후에는 값을 변경할 수 없음

### 포인터와 const

```cpp
// 포인터가 가리키는 데이터를 const로 만들기: 
// 이 경우, 포인터를 통해 데이터를 변경할 수 없음
const int* ptr = &maxScore;
*ptr = 95; // 컴파일 에러

// 포인터 자체를 const로 만들기: 
// 포인터가 한 번 가리키게 되면, 다른 어떤 것도 가리킬 수 없습니다.
int* const ptr = &maxScore;
ptr = &minScore; // 컴파일 에러

// 포인터와 포인터가 가리키는 데이터 모두를 const로 만들기:
const int* const ptr = &maxScore;
*ptr = 95; // 컴파일 에러
ptr = &minScore; // 컴파일 에러
```

### 멤버 함수의 const
```cpp
// constant_member_function.cpp
class Date
{
public:
   Date( int mn, int dy, int yr );
   int getMonth() const;     // A read-only function
   void setMonth( int mn );   // A write function; can't be const
private:
   int month;
};

int Date::getMonth() const
{
   return month;        // Doesn't modify anything
}
void Date::setMonth( int mn )
{
   month = mn;          // Modifies data member
}
int main()
{
   Date MyDate( 7, 4, 1998 );
   const Date BirthDate( 1, 18, 1953 );
   MyDate.setMonth( 4 );    // Okay
   BirthDate.getMonth();    // Okay
   BirthDate.setMonth( 4 ); // C2662 Error
}
```
- 클래스의 멤버 함수 뒤에 const를 붙이면, 해당 함수는 클래스의 멤버 변수를 변경할 수 없음을 의미
- "이 함수는 객체의 상태를 변경하지 않는다"라는 의미를 가지며, const 객체에 대해서만 호출될 수 있음
- `BirthDate.setMonth(4);`는 컴파일 에러(C2662) 발생 
  - BirthDate는 const 객체이기 때문에, 상태를 변경하는 setMonth 함수를 호출할 수 없음

## constexpr
- constexpr는 C++11에서 도입된 키워드로, 컴파일 시간에 평가될 수 있는 상수 표현식을 정의하는 데 사용
- constexpr는 프로그램의 실행 시간을 최적화하는 데 도움이 되며, 컴파일 시간 상수의 사용을 확장하고 명확히 함
- constexpr를 사용함으로써, 알고리즘의 정확성을 컴파일 시간에 검증할 수 있고, 런타임 오버헤드 없이 상수 값을 계산할 수 있음

```cpp
constexpr float x = 42.0;
constexpr float y{108};
constexpr float z = exp(5, 3);
constexpr int i; // Error! Not initialized
int j = 0;
constexpr int k = j + 1; //Error! j not a constant expression
```

### 함수에 constexpr 사용
```cpp
constexpr int square(int x) {
    return x * x;
}
```
- constexpr 함수는 컴파일 시간에 평가될 수 있는 함수
- 모든 매개변수가 컴파일 시간 상수일 때, 함수의 반환 값도 컴파일 시간 상수로 평가. 이를 통해 배열 크기나 템플릿 매개변수 등 컴파일 시간에 결정되어야 하는 값에 대한 계산을 수행
- 매개변수가 컴파일 시간 상수인것은 함수를 호출하는 컨텍스트에 의해 결정
  - `constexpr int a = square(5);` 
    - 5는 컴파일 시간에 알려진 리터럴 상수이므로, square(5)는 컴파일 시간에 평가. 따라서 a는 컴파일 시간에 25로 초기화
  - `int n = 10; int b = square(n);` 
    - n의 값은 실행 시간에만 알 수 있으므로, square(n)은 실행 시간에 호출되고 평가
    - constexpr 함수가 실행 시간에 결정되는 값으로 호출되더라도 컴파일 에러가 발생하지 않음

### constexpr와 const의 차이점
- const는 실행 시간 또는 컴파일 시간에 상수를 정의할 수 있지만, constexpr는 명시적으로 컴파일 시간 상수를 정의
- constexpr를 사용하여 정의된 변수, 함수, 객체는 컴파일 시간에 평가되어야 하며, 이는 프로그램의 실행 시간을 단축시키는 데 도움이 됨
- constexpr 함수는 더 엄격한 제약을 가지며, 실행 시간에도 사용될 수 있지만, 주로 컴파일 시간에 계산되도록 설계됨

> `constexpr` 의 도입은 C++의 타입 시스템과 성능에 중요한 개선을 제공하며, 모던 C++ 코드 작성에 있어 필수적인 요소

## extern
- extern 키워드는 C++에서 다른 소스 파일에서 정의된 전역 변수나 함수의 선언을 참조할 때 사용
- 프로그램의 다른 부분에서 선언된 식별자의 링크를 가능하게 하며, 여러 소스 파일에 걸쳐 있는 변수나 함수를 공유할 수 있도록 함

```cpp
//fileA.cpp
int i = 42; // declaration and definition

//fileB.cpp
extern int i;  // declaration only. same as i in FileA

//fileC.cpp
extern int i;  // declaration only. same as i in FileA

//fileD.cpp
int i = 43; // LNK2005! 'i' already has a definition.
extern int i = 43; // same error (extern is ignored on definitions)
```

### const, constexpr 과 함께 사용
- const 전역 변수에 extern을 사용하는 경우, 변수는 다른 파일에서 접근할 수 있지만, 해당 변수는 변경할 수 없음

```cpp
// file1.cpp
const int readOnlyVar = 100; // const 전역 변수 정의

// file2.cpp
extern const int readOnlyVar; // file1.cpp에 정의된 const 전역 변수 사용을 위한 선언
```

- C++11 이후, constexpr 변수도 extern과 결합하여 사용할 수 있음
```cpp
 / file1.cpp
constexpr int compileTimeConst = 200; // constexpr 전역 변수 정의

// file2.cpp
extern constexpr int compileTimeConst; // file1.cpp에 정의된 constexpr 전역 변수 사용을 위한 선언
```

## Initializers
- C++에서 초기화는 변수에 값을 할당하는 과정을 의미
- C++11 이후, 초기화 방법에 다양한 변화가 생겼음
- 초기화 방식에는 대입(`=`), 괄호(`()`), 중괄호(`{}`) 초기화 등이 있으며, C++11부터는 일관된 초기화(Uniform Initialization)라고도 불리는 `중괄호 초기화`가 도입되었습니다.

### 초기화 방식
- 대입 초기화 (Copy Initialization)
  - 대입 초기화는 가장 기본적인 초기화 방식. 변수 타입에 맞는 값을 대입 연산자를 사용하여 할당.
```cpp
int a = 10;
```
- 직접 초기화 (Direct Initialization)
  - 이 방식은 생성자가 있는 객체를 초기화할 때 유용
```cpp
int b(10);
```
- 일관된 초기화 (Uniform Initialization) / 중괄호 초기화 (Brace Initialization)
  - C++11에서 도입된 중괄호를 사용하는 초기화 방식
  - 타입 안전성을 제공하고, 초기화되지 않은 변수를 방지하며, 가장 권장되는 초기화 방식
```cpp
int c{10};
```

### 일관된 초기화 (Uniform Initialization) 의 이점
- 타입 안전성 
  - 중괄호 초기화는 타입이 맞지 않을 경우 컴파일 에러가 발생. 
  - 예를 들어, int 변수에 double 값을 초기화하려고 하면, 정보의 손실이 있을 수 있기 때문에 컴파일러가 경고
- 초기화되지 않은 변수 방지
  - 중괄호 초기화를 사용하면, 모든 멤버가 기본값으로 초기화되므로 초기화되지 않은 변수가 생기는 것을 방지할 수 있음
- std::initializer_list 지원
  - 중괄호 초기화는 std::initializer_list 타입을 사용하여 컨테이너 타입의 객체를 초기화할 수 있도록 지원
  - 이는 여러 값을 가진 객체를 쉽게 초기화할 수 있게 해줍니다.
    ```cpp
    struct Point{
        int x;
        int y;
    };
    class PointConsumer{
    public:
        void set_point(Point p){};
        void set_points(initializer_list<Point> my_list){};
    };
    int main() {
        PointConsumer pc{};
        pc.set_point({});
        pc.set_point({ 3, 4 });
        pc.set_points({ { 3, 4 }, { 5, 6 } });
    }  
    ```
    
## Aliases and typedefs
- C++에서 타입 별칭(type aliases)은 기존 타입에 새로운 이름을 부여하는 방법
- 코드의 가독성을 높이고, 특정 타입에 대한 참조를 더 간결하게 만듬
- C++에서 타입 별칭을 생성하는 주요한 두 가지 방법은 `typedef` 와 `using`
- C++11 이후에는 using 선언의 추가적인 유연성과 가독성 때문에 using 선언이 권장

### typedef
- typedef는 C와 C++에서 오랫동안 사용되어 온 방법으로, 기존 타입에 대한 별칭을 정의하는 데 사용

```cpp
typedef unsigned long ulong;
typedef std::vector<std::pair<std::string, int>> NameScores;
```

### using(C++11 이후)
- C++11에서는 타입 별칭을 위한 새로운 문법인 using 선언이 소개
- using 선언은 typedef와 동일한 기능을 수행하지만, 보다 유연하고 가독성이 좋은 문법을 제공

```cpp
using ulong = unsigned long;
using NameScores = std::vector<std::pair<std::string, int>>;
```

- using 선언은 템플릿 별칭을 정의하는 데에도 사용(`typedef` 은 불가능)
```cpp
template<typename T>
using Ptr = T*;

Ptr<int> intPtr; // int* 타입에 대한 별칭
```

## using
- C++에서 using 선언은 두 가지 주요 용도로 사용
  - 하나는 네임스페이스나 부모 클래스로부터 멤버를 현재 스코프로 가져오는 것
  - 다른 하나는 타입 별칭을 정의하는 것
- 여기서는 네임스페이스나 부모 클래스의 멤버를 현재 스코프로 가져오는 용도에 초점

### using 사용
- 특정 네임스페이스나 부모 클래스의 멤버를 현재 스코프로 가져와서, 짧은 이름으로 직접 접근
  - 네임스페이스 멤버 가져오기
    ```cpp
    namespace MyNamespace {
        void myFunction() {}
    }
    
    // MyNamespace 안의 myFunction을 현재 스코프로 가져오기
    using MyNamespace::myFunction;
    
    int main() {
        myFunction(); // 직접 호출 가능
    }
    ```
  - 부모 클래스 멤버 가져오기
    ```cpp
    // using_declaration2.cpp
    #include <stdio.h>
    
    class B {
    public:
    void f(char) {
    printf_s("In B::f()\n");
    }
    
    void g(char) {
    printf_s("In B::g()\n");
    }
    };
    
    class C {
    public:
    int g();
    };
    
    class D2 : public B {
    public:
    using B::f;   // ok: B is a base of D2
    // using C::g;   // error: C isn't a base of D2
    };
    
    int main() {
    D2 MyD2;
    MyD2.f('a');
    }
    ```
  - 로컬 선언 및 using 선언
    ```cpp
    // functions_in_namespaces1.cpp
    // C2874 expected
    namespace B {
        int i;
        void f(int);
        void f(double);
    }
    
    void g() {
        int i;
        using B::i;   // error: i declared twice
        void f(char);
        using B::f;   // ok: each f is a function
    }
    ```
  - 예: using 선언 및 상속
    ```cpp
    // using_declaration_inheritance1.cpp
    #include <stdio.h>
    struct B {
       virtual void f(int) {
          printf_s("In B::f(int)\n");
       }
    
       virtual void f(char) {
          printf_s("In B::f(char)\n");
       }
    
       void g(int) {
          printf_s("In B::g\n");
       }
    
       void h(int);
    };
    
    struct D : B {
       using B::f;
       void f(int) {   // ok: D::f(int) overrides B::f(int)
          printf_s("In D::f(int)\n");
       }
    
       using B::g;
       void g(char) {   // ok: there is no B::g(char)
          printf_s("In D::g(char)\n");
       }
    
       using B::h;
       void h(int) {}   // Note: D::h(int) hides non-virtual B::h(int)
    };
    
    void f(D* pd) {
       pd->f(1);     // calls D::f(int)
       pd->f('a');   // calls B::f(char)
       pd->g(1);     // calls B::g(int)
       pd->g('a');   // calls D::g(char)
    }
    
    int main() {
       D * myd = new D();
       f(myd);
    }
    ```
    
## volatile
- `volatile` 키워드는 C++에서 특별한 타입 한정자로 사용되는데, 컴파일러에게 변수의 값이 프로그램에 의해 예상치 못한 방식으로 변경될 수 있음을 알려주는 역할
- 주로 하드웨어 레지스터의 접근, 인터럽트 서비스 루틴에서 사용되는 변수, 멀티 스레드 프로그램에서 공유되는 변수등에 사용
- volatile 를 사용하면 컴파일러 최적화가 변수에 대해 수행되지 않으며, 이는 변수 접근이 항상 메모리를 통해 이루어짐을 보장

### 사용 예
```cpp
volatile int counter; 
```
- counter의 값이 프로그램 코드에 의해 직접적으로만 변경되는 것이 아니라, 외부 요인에 의해 변경될 수 있음을 의미

### 사용 사례
- 하드웨어 레지스터 접근
  - 특정 하드웨어 장치의 상태를 반영하는 레지스터를 읽거나 쓸 때 사용. 해당 변수의 값은 외부 이벤트에 의해 언제든지 변경될 수 있음
- 인터럽트 서비스 루틴에서 사용되는 변수
  - 인터럽트에 의해 변수가 변경될 수 있으므로, 인터럽트 서비스 루틴에서 사용되는 변수에 volatile을 사용
- 멀티 스레드 프로그램의 공유 변수
  - 여러 스레드에 의해 공유되는 변수는 언제든지 다른 스레드에 의해 변경될 수 있음. volatile은 이러한 변수에 대한 컴파일러 최적화를 방지.

### 주의 사항
- volatile 키워드는 변수에 대한 동시성 제어나 스레드 간 동기화를 제공하지 않고 단지 컴파일러 최적화를 방지하는 것
- 멀티 스레드 환경에서 데이터 경쟁이나 동시성 문제를 해결하기 위해서는 추가적인 동기화 메커니즘이 필요(mutex, semaphore, ..)
- 최신 C++ 표준에서는 멀티 스레딩과 관련하여 `std::atomic` 과 같은 더 안전하고 강력한 도구를 제공하므로, 가능하다면 이러한 도구의 사용을 고려


## decltype
- decltype은 C++11에서 도입된 키워드로, 주어진 이름이나 표현식의 타입을 추론하는 데 사용
- decltype은 변수, 함수, 표현식 등의 타입을 컴파일 시간에 결정하며, 이 타입 정보를 타입 선언, 템플릿 인자, 자동 변수 초기화 등에서 활용
- decltype은 특히 템플릿 메타프로그래밍이나 타입에 관련된 복잡한 조작을 수행할 때 강력한 도구. 타입의 정확한 성질을 유지하면서 타입 정보를 활용할 수 있어 타입 안전성과 유연성을 향상시킴

### 사용
```cpp
int x = 5;
decltype(x) y = x; // y는 x와 동일한 타입인 int로 선언됩니다.

double func(); // 함수 선언
decltype(func()) z; // z는 func()의 반환 타입인 double로 선언됩니다.

int& funcRef();
decltype(funcRef()) a = x; // a는 int& 타입으로 선언됩니다.
```
- decltype은 주어진 식별자나 표현식의 정확한 타입, 즉, 참조나 const 특성을 포함한 타입을 그대로 결정

### `decltype(auto)`
- C++14에서는 decltype(auto)가 도입되어, 함수의 반환 타입이나 변수의 타입을 추론할 때, 표현식의 정확한 타입(참조, const 등을 포함)을 유지하며 추론할 수 있게 됨

```cpp
int x = 5;
decltype(auto) var1 = x; // var1은 int 타입
decltype(auto) var2 = (x); // var2는 int& 타입, 괄호로 인해 lvalue 표현식으로 취급
```
- `(x)`는 x를 감싼 괄호 표현식이며, 이 표현식은 x를 lvalue로 취급
- decltype에 lvalue가 전달되면, 그 결과는 lvalue 참조 타입으로 평가. 즉, `decltype((x))`는 int&로 추론
- 함수가 lvalue 참조, rvalue 참조 또는 값 타입을 반환할 때, decltype(auto)를 사용하면 함수의 반환 타입을 정확히 그대로 유지하면서 추론할 수 있게 됨

### 주의사항
- decltype은 표현식의 타입을 그대로 추론하기 때문에, 예상과 다르게 참조 타입이나 const 타입이 결정될 수 있음. 코드의 의도를 명확히 하기 위해 주의해서 사용해야 합니다.
- decltype은 타입만 추론할 뿐, 초기화 식에서 계산이나 부작용(side effect)을 수행하지 않음.


## Attributes(속성)
- C++11부터 C++ 언어는 프로그래머가 컴파일러에 추가 정보를 제공할 수 있도록 `속성(attributes)`을 도입
- 속성은 코드에 메타데이터를 추가하는 표준화된 방법을 제공하며, 컴파일러 최적화, 경고 억제, 또는 사용자 정의 속성 등 다양한 용도로 사용
- 속성은 대괄호 `[[ ]]` 안에 선언

### 사용
```cpp
[[noreturn]] void fail() {
    throw std::runtime_error("Failure");
}
```
- `[[noreturn]]` 속성은 해당 함수가 반환하지 않음을 의미. 예를 들어, 항상 예외를 던지거나 프로그램을 종료시키는 함수에 사용

### 표준 속성
- [[noreturn]]: 함수가 반환하지 않을 때 사용
- [[nodiscard]] (C++17부터): 함수의 반환 값이 무시되어서는 안 될 때 사용
- [[deprecated]], [[deprecated("reason")]] (C++14부터): 특정 기능이 더 이상 사용되지 않고 향후에 제거될 수 있음을 나타내는 데 사용
- [[maybe_unused]] (C++17부터): 변수나 함수, 매개변수 등이 의도적으로 사용되지 않을 수 있음을 나타내는 데 사용

### 주의사항
- 속성은 코드의 의미에 직접적인 영향을 주지 않으며, 주로 컴파일러에게 추가적인 정보를 제공하기 위한 용도로 사용