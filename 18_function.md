# Functions

## Functions

- 작업을 수행하는 코드 블록
- 함수의 기능을 명확히 설명하는 이름을 사용해야함
- 함수 길이의 제한은 없지만 잘 정의된 **단일** 작업을 수행하는 함수를 작성하는 것이 좋은 디자인
- 클래스 scope에서 정의되는 함수를 멤버 함수라고 함
- 함수는 오버로드 될 수 있음


### Parts of a function declaration (함수 선언의 요소)

#### 일반적인 함수 선언 예제
- 리턴 타입
- 함수 이름
- 파라미터 리스트
- 바디

```cpp
int sum(int a, int b)
{
    return a + b;
}
```


#### 함수 선언의 선택적인 부분들

1. `constexpr` - 함수의 반환 값이 컴파일 시간에 계산할 수 있는 상수 값임을 나타냄
```cpp
constexpr float exp(float x, int n)
{
    return n == 0 ? 1 :
        n % 2 == 0 ? exp(x * x, n / 2) :
        exp(x * x, (n - 1) / 2) * x;
};
```

2. `extern` or `static`
```cpp
//Declare printf with C linkage.
extern "C" int printf( const char *fmt, ... );
```

3. `inline`
```cpp
inline double Account::GetBalance()
{
    return balance;
} 
```

4. `noexcept`
```cpp
#include <type_traits>

template <typename T>
T copy_object(T& obj) noexcept(std::is_pod<T>) {...}
```

5. `const volatile`

### const 및 constexpr 함수
- `const`
  - 함수가 클래스 멤버들의 데이터를 변경하지 않도록할 떄 선언
  - 컴파일러에게 `const-correctness`임을 강요할 수 있습니다.
- `constexpr`
  - 생성되는 값이 컴파일 타팀에 결졍될 수 있는 경우에 사용
  - constexpr 함수는 일반적인 함수보다 실행이 빠릅니다.

### Function Templates
```cpp
template<typename Lhs, typename Rhs>
auto Add2(const Lhs& lhs, const Rhs& rhs)
{
    return lhs + rhs;
}

auto a = Add2(3.13, 2.895); // a is a double
auto b = Add2(string{ "Hello" }, string{ " World" }); // b is a std::string

```

### Function parameters and arguments


기본적으로 인수는 값으로 전달되지만 참조로 전달된 인수를 수정하면 원래 개체가 수정됩니다.
```cpp
void DoSomething(std::string& input){...}
```

`const`로 한정하면 인수를 수정하지 못합니다.
```cpp
void DoSomething(const std::string& input){...}
```

C++11: rvalue-reference 또는 lvalue-reference로 전달되는 인수를 명시적으로 처리하려면 매개 변수에 이중 앰퍼샌드를 사용하여 범용 참조를 나타냅니다.
```cpp
void DoSomething(const std::string&& input){...}
```

`void` 키워드로 선언된 함수는 인수를 사용하지 않습니다. 
```cpp
// OK same as GetTickCount()
long GetTickCount( void );
```

#### Default Arguments
마지막 매개 변수에 기본 인수를 할당할 수 있습니다.

```cpp
int DoSomething(int num,
    string str,
    Allocator& alloc = defaultAllocator)
{ ... }

// OK both parameters are at end
int DoSomethingElse(int num,
    string str = string{ "Working" },
    Allocator& alloc = defaultAllocator)
{ ... }

// C2548: 'DoMore': missing default parameter for parameter 2
int DoMore(int num = 5, // Not a trailing parameter!
    string str,
    Allocator& = defaultAllocator)
{...}
```

### Function return types
- 함수는 다른 함수나 built-in 배열을 리턴할 수 없습니다
- Type 또는 Lambda에 대한 포인터는 리턴할 수 있습니다.
- 이외에는 함수 범위에 있는 모든 형식 값을 반환하거나 반환하지 않을 수 있습니다.

#### Trailing return types

Trailing return types은 서명의 오른쪽에 있으면 연산자(`->`)가 앞에 옵니다.  
반환 값의 형식이 템플릿 매개 변수에 따라 달라지는 경우 함수 템플릿에서 유용합니다.

```cpp
template<typename Lhs, typename Rhs>
auto Add(const Lhs& lhs, const Rhs& rhs) -> decltype(lhs + rhs)
{
    return lhs + rhs;
}
```

`auto`가 후행 반환 유형과 함께 사용되면 decltype 표현식이 생성하는 모든 것에 대한 자리 표시자 역할만 할 뿐 **자체적으로 유형 추론을 수행하지는 않습니다.**


```cpp
template<typename Lhs, typename Rhs>
auto Add(const Lhs& lhs, const Rhs& rhs) // c++11에서는 에러!
{
    return lhs + rhs;
}
```

### 함수 지역 변수
- 함수 본문 내에서 선언된 변수를 로컬 변수 부릅니다.
- 로컬 변수는 함수 본문 내부에서만 표현되고 스택에 선언된 경우 함수가 종료될때 반환됩니다.


### 반환 형식의 형식 추론(C++14)

- C++14 에서는 후행 반환 형식을 사용하지 않아도 함수 본문에서 반환 형식을 유추하도록 할 수 있습니다.
- `auto`는 항상 반환 타입을 추론하게 합니다.
- `auto&&`는 참조를 추론하게 합니다.
- 아래 예제에서 `auto`는 lhs와 rhs의 합의 non-const value로 추론됩니다. 
```cpp
template<typename Lhs, typename Rhs>
auto Add2(const Lhs& lhs, const Rhs& rhs)
{
    return lhs + rhs; //returns a non-const object by value
}
```


### 함수에서 여러 값 반환
함수에서 두 개 이상의 값을 반환하는 다양한 방법

1. 명명된 클래스 또는 구조체 개체의 값을 캡슐화
```cpp
#include <string>
#include <iostream>

using namespace std;

struct S
{
    string name;
    int num;
};

S g()
{
    string t{ "hello" };
    int u{ 42 };
    return { t, u };
}

int main()
{
    S s = g();
    cout << s.name << " " << s.num << endl;
    return 0;
}
```

2. std::tuple 또는 std::p air 개체를 반환

```cpp
#include <tuple>
#include <string>
#include <iostream>

using namespace std;

tuple<int, string, double> f()
{
    int i{ 108 };
    string s{ "Some text" };
    double d{ .01 };
    return { i,s,d };
}

int main()
{
    auto t = f();
    cout << get<0>(t) << " " << get<1>(t) << " " << get<2>(t) << endl;

    // --or--

    int myval;
    string myname;
    double mydecimal;
    tie(myval, myname, mydecimal) = f();
    cout << myval << " " << myname << " " << mydecimal << endl;

    return 0;
}
```

### Function pointers

함수 포인터 타입을 반환하는 함수를 선언할 때에는 `typedef` 키워드를 사용해서 함수 포인터에 대한 별칭을 선언하는 것이 좋습니다.
```cpp
typedef int (*fp)(int);
fp myFunction(char* s); // function returning function pointer
```

```cpp
int (*myFunction(char* s))(int);
```

## Functions with variable Arguments lists

마지막 멤버가 줄임표(...)인 함수 선언에서는 여러가지 인수를 사용할 수 있습니다.

```cpp
// variable_argument_lists.cpp
#include <stdio.h>
#include <stdarg.h>

//  Declaration, but not definition, of ShowVar.
void ShowVar( char *szTypes, ... );
int main() {
   ShowVar( "fcsi", 32.4f, 'a', "Test string", 4 );
}

//  ShowVar takes a format string of the form
//   "ifcs", where each character specifies the
//   type of the argument in that position.
//
//  i = int
//  f = float
//  c = char
//  s = string (char *)
//
//  Following the format specification is a variable
//  list of arguments. Each argument corresponds to
//  a format character in the format string to which
// the szTypes parameter points
void ShowVar( char *szTypes, ... ) {
   va_list vl;
   int i;

   //  szTypes is the last argument specified; you must access
   //  all others using the variable-argument macros.
   va_start( vl, szTypes );

   // Step through the list.
   for( i = 0; szTypes[i] != '\0'; ++i ) {
      union Printable_t {
         int     i;
         float   f;
         char    c;
         char   *s;
      } Printable;

      switch( szTypes[i] ) {   // Type to expect.
         case 'i':
            Printable.i = va_arg( vl, int );
            printf_s( "%i\n", Printable.i );
         break;

         case 'f':
             Printable.f = va_arg( vl, double );
             printf_s( "%f\n", Printable.f );
         break;

         case 'c':
             Printable.c = va_arg( vl, char );
             printf_s( "%c\n", Printable.c );
         break;

         case 's':
             Printable.s = va_arg( vl, char * );
             printf_s( "%s\n", Printable.s );
         break;

         default:
         break;
      }
   }
   va_end( vl );
}
//Output:
// 32.400002
// a
// Test string
```

## Function overloading
동일한 scope에서 동일한 이름의 함수를 둘 이상 지정하는 것을 오버로드된 함수라고 합니다. 오버로드된 함수는 인수의 형식과 수에 따라 함수에 대해 서로 다른 의미의 기능을 제공할 수 있습니다.


함수 선언 요소	| 오버로드에 사용하나요?
--- | ---
함수 반환 형식	| 아니요
인수의 수	| 예
인수 형식	| 예
줄임표의 존재 여부	| 예
typedef 이름 사용 |	아니요
지정하지 않은 배열 범위	| 아니요
const 또는 volatile |	예, 전체 함수에 적용된 경우
참조 한정자(& 및 &&) |	예


### 예시
```cpp
// function_overloading.cpp
// compile with: /EHsc
#include <iostream>
#include <math.h>
#include <string>

// Prototype three print functions.
int print(std::string s);             // Print a string.
int print(double dvalue);            // Print a double.
int print(double dvalue, int prec);  // Print a double with a
                                     //  given precision.
using namespace std;
int main(int argc, char *argv[])
{
    const double d = 893094.2987;
    if (argc < 2)
    {
        // These calls to print invoke print( char *s ).
        print("This program requires one argument.");
        print("The argument specifies the number of");
        print("digits precision for the second number");
        print("printed.");
        exit(0);
    }

    // Invoke print( double dvalue ).
    print(d);

    // Invoke print( double dvalue, int prec ).
    print(d, atoi(argv[1]));
}

// Print a string.
int print(string s)
{
    cout << s << endl;
    return cout.good();
}

// Print a double in default precision.
int print(double dvalue)
{
    cout << dvalue << endl;
    return cout.good();
}

//  Print a double in specified precision.
//  Positive numbers for precision indicate how many digits
//  precision after the decimal point to show. Negative
//  numbers for precision indicate where to round the number
//  to the left of the decimal point.
int print(double dvalue, int prec)
{
    // Use table-lookup for rounding/truncation.
    static const double rgPow10[] = {
        10E-7, 10E-6, 10E-5, 10E-4, 10E-3, 10E-2, 10E-1,
        10E0, 10E1,  10E2,  10E3,  10E4, 10E5,  10E6 };
    const int iPowZero = 6;

    // If precision out of range, just print the number.
    if (prec < -6 || prec > 7)
    {
        return print(dvalue);
    }
    // Scale, truncate, then rescale.
    dvalue = floor(dvalue / rgPow10[iPowZero - prec]) *
        rgPow10[iPowZero - prec];
    cout << dvalue << endl;
    return cout.good();
}
```

### Argument matching
컴파일러는 함수 선언과 호출에 제공된 인수 중에서 가장 일치하는 값을 기준으로 호출할 오버로드된 함수를 선택합니다.   

값을 일치하는 기준은 아래와 같습니다.

- 정확히 일치하는 항목을 찾았습니다.
- 간단한 변환을 수행했습니다.
- 정수 계열 확장이 수행되었습니다.
- 원하는 인수 형식에 대한 표준 변환이 존재합니다.
- 원하는 인수 형식으로의 사용자 정의 변환(변환 연산자 또는 생성자)이 있습니다.
- 줄임표로 나타낸 인수를 찾았습니다.

컴파일러가 각 인수의 후보 함수 집합을 만듭니다. 후보 함수는 해당 위치의 실제 인수를 형식 인수의 형식으로 변환할 수 있는 함수입니다.

"가장 일치하는 함수" 집합이 각 인수에 대해 빌드되고 모든 집합에 공통된 함수가 선택됩니다. 공통된 함수가 2개 이상일 경우 오버로드가 모호해지고 오류를 생성합니다. 최종적으로 선택된 함수는 하나 이상의 인수에 대해 그룹의 다른 모든 함수보다 항상 더 나은 일치입니다. 명확한 승자가 없으면 함수 호출에서 컴파일러 오류가 생성됩니다.


#### 예시
```cpp
Fraction &Add( Fraction &f, long l );       // Variant 1
Fraction &Add( long l, Fraction &f );       // Variant 2
Fraction &Add( Fraction &f, Fraction &f );  // Variant 3

Fraction F1, F2;

F1 = Add( F2, 23 );
```

Set 1: 형식의 첫 번째 인수가 있는 후보 함수 `Fraction` | Set 2: 두 번째 인수를 형식으로 변환할 수 있는 후보 함수 `int`
--- | ---
Variant 1	| Variant 1 (int can be converted to long using a standard conversion)
Variant 3   | 

set2의 함수는 실제 매개 변수 형식에서 정식 매개 변수 형식으로 암시적으로 변환되는 함수.

#### 모호한 호출 예시
```cpp
Fraction &Add( Fraction &f, long l );       // Variant 1
Fraction &Add( long l, Fraction &f );       // Variant 2
Fraction &Add( Fraction &f, Fraction &f );  // Variant 3

F1 = Add( 3, 6 );
```

Set 1: 형식의 첫 번째 인수가 있는 후보 함수 int	| Set 2: 형식의 두 번째 인수가 있는 후보 함수 int
--- | ---
Variant 2(int can be converted to long using a standard conversion)	| Variant 1(int can be converted to long using a standard conversion)


두 집합의 교집합이 없으므로 컴파일러는 오류 메세지를 생성합니다.

### Argument Type Differences

- 오버로드된 함수는 다르게 초기화된 인수 타입을 구분합니다.
- 주어진 타입의 인수와 타입에 대한 참조는 오버로드 목적에서 동일한 것으로 간주됩니다. 
  - `max( double, double )`는 `max( double &, double & )`는 동일한 것으로 간주됩니다.
- `const`, `volatile`를 구분할 수 있습니다.

```cpp
#include <iostream>

using namespace std;
class Over {
public:
   Over() { cout << "Over default constructor\n"; }
   Over( Over &o ) { cout << "Over&\n"; }
   Over( const Over &co ) { cout << "const Over&\n"; }
   Over( volatile Over &vo ) { cout << "volatile Over&\n"; }
};

int main() {
   Over o1;            
   Over o2( o1 );      
   const Over o3;      
   Over o4( o3 );      
   volatile Over o5;   
   Over o6( o5 );      
}
```


<details>
<summary>출력</summary>

```cpp
Over default constructor
Over&
Over default constructor
const Over&
Over default constructor
volatile Over&
```

</details>

### Argument matching and conversions

컴파일러가 실제 인수를 함수 선언의 인수와 일치시키려고 할 때 정확히 일치하는 항목이 없을 경우 표준 또는 사용자 저으이 변환을 통해서 올바른 형식을 가져오도록 할 수 있습니다.

변환에는 다음 규칙이 적용됩니다.
- 둘 이상의 사용자 정의 변환을 포함하는 변환 시퀀스는 고려되지 않습니다.
- 중간 변환을 제거하여 단축할 수 있는 변환 시퀀스는 고려되지 않습니다.

`int`를 `unsigned long`로 변환하는 방법
  - `int` -> `long` & `long` -> `unsigned long`
  - `int` -> `unsigned long`

#### Trivial conversions

아래 테이블은 Trivial conversions라고 부르며 변환 그룹을 보여줍니다. Trivial conversions은 컴파일러가 최적의 매치를 선택하는 시퀀스에 제한적인 영향을 줍니다.

Argument type	| Converted type
--- | ---
type-name	| type-name&
type-name&	| type-name
type-name[]	| type-name*
type-name(argument-list)	| (*type-name)(argument-list)
type-name	| const type-name
type-name	| volatile type-name
type-name*	| const type-name*
type-name*	| volatile type-name*

변환이 시도되는 시퀀스

1. 정확한 일치
    - 함수가 호출되는 형식과 함수 프로토타입에서 선언된 형식 간 정확한 일치하는 가장 좋은 일치
      - From pointer, to pointer to `const` (`type-name`* to `const type-name`*).
      - From pointer, to pointer to `volatile` (`type-name`* to `volatile type-name`*).
      - From reference, to reference to `const` (`type-name`& to `const type-name`&).
      - From reference, to reference to `volatile` (`type-name`& to `volatile type`&).

2. 승격을 통한 일치
    - 정수 승격, `float`에서 `double`으로의 변환, 사소한 변환만 포함하는 정확한 일치로 분류되지 않은 모든 시퀀스는 승격을 사용하여 일치로 분류됩니다.
    - 정확한 일ㅊ만큼 좋은 일치는 아니지만 표준 변환을 사용한 일치보다 낫습니다.    

3. 표준 변환을 통한 일치
    - 정확한 일치 및 승격을 통한 일치를 제외한 모든 시퀀스는 표준 변환을 사용하는 일치로 분류됩니다.
    - 다음과 같은 규칙 적용
      - 파생 클래스에 대한 포인터에서 직접 또는 간접 기본 클래스에 대한 포인터로 변환하는 것이 `void*` 또는 `const void *`로 변환하는 것보다 낫습니다.
      - 파생 클래스에 대한 포인터에서 기본 클래스에 대한 포인터로의 변환은 기본 클래스가 직접 기본 클래스에 가까울수록 더 나은 일치를 생성합니다. 

#### 표준 변환을 통한 일치 예시

클래스 계층 구조가 다음 그림과 같다고 가정합니다.

![img.png](18_function/function01.png)

- `D*` -> `C*` 변환이 `D*` -> `B*` 변환보다 낫습니다.
- `D*` -> `B*` 변환이 `D*` -> `A*` 변환보다 낫습니다.
- `D&` -> `C&` 변환이 `D&` -> `B&` 변환보다 낫습니다.
- `T D::*` -> `T C::*` 변환이 `T D::*` -> `T B::*` 변환보다 낫습니다.

![img.png](18_function/function02.png)

- `C*` -> `B*` 변환이 `C*` -> `A*` 변환보다 낫습니다.
- `C*` -> `D*` 변환이 `C*` -> `A*` 변환보다 낫다고 할수 없습니다. 다른 경로를 따르기 떄문에 선호되는 것이 없기 떄문입니다.


기본 제공 승격 또는 변환이 없는 경우 사용자 정의 변환이 적욥됩니다. 이러한 변환은 일치하는 인수 유형에 따라 선택됩니다.

```cpp
// argument_matching1.cpp
class UDC
{
public:
   operator int()
   {
      return 0;
   }
   operator long();
};

void Print( int i )
{
};

UDC udc;

int main()
{
   Print( udc );
}
```
`UDC` 에는 사용 가능한 사용자 정의 변환 `int`,`long`이 존재합니다. 그러므로 컴파일러는 udc와 매칭되는 `int`를 선택합니다.

```cpp
void LogToFile( long l );
...
UDC udc;
LogToFile( udc );
```
위 예에서 컴파일러는 사용자 정의 변환인 `operator long`을 호출하여 `udc`를 `long`으로 변환합니다.   
만약 `operator long`이 없고 `operator int`만 있다면 `int`로 변환 후 `long`으로 표준 변환시킬 수 있습니다.


인수를 일치시키기 위해 사용자 정의 변환이 필요한 경우 가장 일치하는 항목을 평가할 때 표준 변환이 사용되지 않습니다. 둘 이상의 후보 함수에 사용자 정의 변환이 필요한 경우에도 함수는 동일한 것으로 간주됩니다
```cpp
class UDC1
{
public:
   UDC1( int );  // User-defined conversion from int.
};

class UDC2
{
public:
   UDC2( long ); // User-defined conversion from long.
};

void Func( UDC1 );
void Func( UDC2 );

int main()
{
   Func( 1 );
}
```

두 버전 모두 타입을 클래스 타입 인수 `Func`으로 변환 하려면 사용자 정의 변환ㅇ ㅣ필요합니다.
- `int` -> `UDC1` 변환 (사용자 정의 변환)
- `int` -> `long` & `long` -> `UDC2` 변환 (2스텝 변환)

두번째 변환은 표준변환가 사용자 정의 변환을 요구하지만 두 변환 모두 같은걸로 고려됩니다.

### Argument matching and the `this` pointer
- 클래스 멤버 함수는 `static`으로 선언되었는지에 따라서 다르게 처리됩니다.
- `static` 함수는 `this` 포인터 함수를 암시적 인자로 포합하지 않습니다. 그래서 `static` 함수는 인자 하나가 더 적은것으로 고려됩니다.
- `static`이 아닌 멤버 함수는 호출되는 개체 타입과 일치하기 위해 암시적인 `this` 포인터가 필요합니다. 또는 오버로드된 연산자의 경우 연산자가 적용되는 개체와 일치하는 첫번쨰 인수가 필요합니다.
- `->` 오퍼레이터를 사용해서 `class_name` 클래스의 멤버 함수에 접근할때, `this` 포인터는 `class_name * const` 타입입니다. 
- `.` 오퍼레티터도 똑같이 동작하지만, 암시적인 `&` 오퍼레이터가 붙으면 다르게 동작합니다.

```cpp
// Expression encountered in code
obj.name

// How the compiler treats it
(&obj)->name
```
`->*`의 왼쪽 피연산자와 `.*`(pointer to member) 오퍼레이터는 `.`과 `->`(member-selection) 오퍼레이터와 각각 매칭됩니다.

### Reference-qualifiers on member functions
참조 한정자를 사용하면 `this`가 가리키는 개체가 rvalue인지 lvalue인지에 따라 멤버함수를 오버로드할 수 있습니다.  
데이터에 대한 포인터 엑세스를 제공하지 않기로 선택한 시나리오에서 불필요한 복사 작업을 방지하려면 이 기능을 사용하면 됩니다.  

```cpp
#include <iostream>
#include <vector>

using namespace std;

class C
{
public:
    C() {/*expensive initialization*/}
    vector<unsigned> get_data() &
    {
        cout << "lvalue\n";
        return _data;
    }
    vector<unsigned> get_data() &&
    {
        cout << "rvalue\n";
        return std::move(_data);
    }

private:
    vector<unsigned> _data;
};

int main()
{
    C c;
    auto v = c.get_data(); // get a copy. prints "lvalue".
    auto v2 = C().get_data(); // get the original. prints "rvalue"
    return 0;
}
```

### Restrictions on overloading

오버로드 함수 집합에는 몇가지 제한 사항이 적용됩니다.

- 오버로드된 함수 집합에 있는 두 함수는 **서로 다른 인수 목록**을 가져야 합니다.
- 반환 유형만을 기준으로 **동일한 유형의 인수 목록**이 있는 함수를 오버로드하는 것은 오류입니다.
- **`static` 여부**에 따라 멤버 함수는 오버로드 될 수 없습니다.
- `typedef`는 새로운 타입을 정의할 수 없기 때문에 오버로딩될 수 없습니다.
```cpp
typedef char * PSTR;

void Print( char *szToPrint );
void Print( PSTR szToPrint );  // error! 
```
- **열거형**은 고유한 유형이며 오버로드된 함수를 구별하는 데 사용할 수 있습니다.
- 1차원 배열에서 array와 pointer는 동일한 것으로 간주됩니다.
```cpp
void Print( char *szToPrint );
void Print( char szToPrint[] ); // error!
```
- 더 높은 차원의 배열의 경우 두번째 및 이후 차원은 타입의 일부로 간주됩니다.
```cpp
void Print( char szToPrint[] );
void Print( char szToPrint[][7] );
void Print( char szToPrint[][9][42] );
```

### Overloading, overriding, and hiding

```cpp
// declaration_matching1.cpp
// compile with: /EHsc
#include <iostream>

using namespace std;
void func( int i )
{
    cout << "Called file-scoped func : " << i << endl;
}

void func( char *sz )
{
    cout << "Called locally declared func : " << sz << endl;
}

int main()
{
    // Declare func local to main.
    extern void func( char *sz );

    func( 3 );   // C2664 Error. func( int ) is hidden.
    func( "s" );
}
```

```cpp
// declaration_matching2.cpp
class Account
{
public:
   Account()
   {
   }
   double Deposit( double dAmount, char *szPassword );

private:
   double Deposit( double dAmount )
   {
      return 0.0;
   }
   int Validate( char *szPassword )
   {
      return 0;
   }

};

int main()
{
    // Allocate a new object of type Account.
    Account *pAcct = new Account;

    // Deposit $57.22. Error: calls a private function.
    // pAcct->Deposit( 57.22 );

    // Deposit $57.22 and supply a password. OK: calls a
    //  public function.
    pAcct->Deposit( 52.77, "pswd" );
}

double Account::Deposit( double dAmount, char *szPassword )
{
   if ( Validate( szPassword ) )
      return Deposit( dAmount );
   else
      return 0.0;
}
```

## Explicitly defaulted and deleted functions

### Benefits of explicitly defaulted and deleted functions

- 특수 멤버 함수
  - 자체적으로 선언되지 않은 경우 기본 생성자, 복사 생성자, 복사 할당 연산자 및 소멸자를 자동으로 생성
  - 추가 코딩 작업 없이 해당 함수를 생성, 복사 및 삭제
  - C++11에서는 이동 생성자와 이동 할당 연산자가 추가됨
- 복합적인 상황에서 특수 멤버 함수를 정의하면 다른 특수 멤버가 자동으로 생성되는 것을 방지할 수 있음
  - 생성자가 명시적으로 선언되면 기본 생성자가 자동으로 생성되지 않습니다.
  - 가상 소멸자가 명시적으로 선언되면 기본 소멸자가 자동으로 생성되지 않습니다. 
  - 이동 생성자 또는 이동 할당 연산자가 명시적으로 선언된 경우:
    - 복사 생성자는 자동으로 생성되지 않습니다. 
    - 복사 할당 연산자가 자동으로 생성되지 않습니다. 
  - 복사 생성자, 복사 할당 연산자, 이동 생성자, 이동 할당 연산자 또는 소멸자가 명시적으로 선언된 경우:
    - 이동 생성자는 자동으로 생성되지 않습니다. 
    - 이동 할당 연산자는 자동으로 생성되지 않습니다.
  - C++11
    - 복사 생성자 또는 소멸자가 명시적으로 선언된 경우 복사 할당 연산자의 자동 생성이 더 이상 사용되지 않습니다.
    - 복사 할당 연산자 또는 소멸자가 명시적으로 선언된 경우 복사 생성자의 자동 생성이 더 이상 사용되지 않습니다.

### Explicitly defaulted functions

```cpp
struct widget
{
  widget()=default; // 특수 멤버 함수 중 하나를 기본값으로 설정할 수 있음

  inline widget& operator=(const widget&);
};

// 인라인이 가능한 경우면 클래스 본문 외부에서 특수 멤버 함수를 기본값으로 설정할 수 있음
inline widget& widget::operator=(const widget&) =default;
```

### Deleted functions
특수 멤버 함수, 일반 멤버 함수, 비멤버 함수를 삭제하여 해당 함수가 정의도거나 호출되지 않도록 할 수 있습니다.
```cpp
struct widget
{
  // widget 구조체를 동적으로 할당할 수 없음
  void* operator new(std::size_t) = delete;
};
```

일반 멤버 함수 또는 비멤버 함수를 삭제하면 문제가 있는 형식 승격으로 인해 의도하지 않은 함수가 호출되는 것을 방지할 수 있습니다.
```cpp
// float -> double 승격을 막기위해서 float 인수를 가진 함수를 삭제
void call_with_true_double_only(float) =delete;
void call_with_true_double_only(double param) { return; }
```

```cpp
// T -> double로 승격하는 것을 막을 수 있음
template < typename T >
void call_with_true_double_only(T) =delete;

// 필요하다면 const double, double& 등을 새로 정의할 수 있음
void call_with_true_double_only(double param) { return; }
```

## Argument-dependent name (Keonig) lookup on functions

- 컴파일러는 인수 종속 이름 조회를 사용하여 정규화되지 않은 함수 호출의 정의를 찾을 수 있습니다
- Argument-dependent name = Keonig

```cpp
// argument_dependent_name_koenig_lookup_on_functions.cpp
namespace A
{
   struct X
   {
   };
   void f(const X&)
   {
   }
}
int main()
{
// 컴파일러는 x 타입이 정의된 네임스페이스 A에서 A::f()를 찾음
   A::X x;
   f(x);
}
```

##  Default arguments

대부분의 경우 함수에는 기본값으로 충분할 정도로 자주 사용되지 않는 인수가 있습니다. 이 문제를 해결하기 위해 기본 인수 기능을 사용하면 주어진 호출에서 의미 있는 함수에 대한 인수만 지정할 수 있습니다.

### 예시1
```cpp
// Prototype three print functions.
int print( char *s );                  // Print a string.
int print( double dvalue );            // Print a double.
int print( double dvalue, int prec );  // Print a double with a
//  given precision.
```

대부분 앱에서 prec 값을 디폴트값으로 제공할 수 있음으로 아래처럼 2개의 함수로 줄일 수 있습니다.
```cpp
// Prototype two print functions.
int print( char *s );                    // Print a string.
int print( double dvalue, int prec=2 );  // Print a double with a
//  given precision.
```

### 예시2

`double` 타입에 하나만 존재한다는 사실을 반영하기 위해 `print` 함수의 구현이 약간 변경되었습니다

```cpp
// default_arguments.cpp
// compile with: /EHsc /c

// Print a double in specified precision.
//  Positive numbers for precision indicate how many digits
//  precision after the decimal point to show. Negative
//  numbers for precision indicate where to round the number
//  to the left of the decimal point.

#include <iostream>
#include <math.h>
using namespace std;

int print( double dvalue, int prec ) {
   // Use table-lookup for rounding/truncation.
   static const double rgPow10[] = {
      10E-7, 10E-6, 10E-5, 10E-4, 10E-3, 10E-2, 10E-1, 10E0,
         10E1,  10E2,  10E3,  10E4, 10E5,  10E6
   };
   const int iPowZero = 6;
   // If precision out of range, just print the number.
   if( prec >= -6 && prec <= 7 )
      // Scale, truncate, then rescale.
      dvalue = floor( dvalue / rgPow10[iPowZero - prec] ) *
      rgPow10[iPowZero - prec];
   cout << dvalue << endl;
   return cout.good();
}
```

새로운 `print` 함수를 실행하기 위해 다음 코드를 사용해야합니다.
```cpp
print( d );    // Precision of 2 supplied by default argument.
print( d, 0 ); // Override default argument to achieve other
//  results.
```

디폴트 인수의 중요 포인트
1. 디폴트 인수는 후행 인수가 생략된 함수 호출에서만 사용 가능

```cpp
int print( double dvalue = 0.0, int prec );  // Illegal!
```

2. 재정의가 원본과 동일하더라도 기본 인수는 이후 선언에서 재정의될 수 없음. 따라서 다음 코드는 오류

```cpp
// Prototype for print function.
int print( double dvalue, int prec = 2 );

...

// Definition for print function.
int print( double dvalue, int prec = 2 )
{
...
}
```

3. 이후 선언을 통해 추가 기본 인수를 추가할 수 있음

```cpp
int print( double dvalue, int prec = 2 );

int print( double dvalue = 0.0, int prec = 2 );
```

4. 함수 포인터에 대한 기본 인수를 제공할 수 있음

```cpp
int (*pShowIntVal)( int i = 0 );
```

## Inline functions

`inline` 키워드는 컴파일러가 해당 함수에 대한 호출 대신 함수 정의 내의 코드를 대체하도록 제안합니다.  

이론적으로 인라인 함수르 사용하면 함수 호출과 관련된 오버헤드가 제거되므로 프로그램 속도가 빨라집니다. 다만 프로그램 크기가 증가할 수 있는 단점이 있습니다.

### Example

```cpp
// account.h
class Account
{
public:
    Account(double initial_balance) // inline function
    {
        balance = initial_balance;
    }

    double GetBalance() const;
    double Deposit(double amount);
    double Withdraw(double amount);

private:
    double balance;
};

// inline keyword is optional
inline double Account::GetBalance() const
{
    return balance;
}

// inline keyword is optional
inline double Account::Deposit(double amount)
{
    balance += amount;
    return balance;
}

// inline keyword is optional
inline double Account::Withdraw(double amount)
{
    balance -= amount;
    return balance;
}
```

### `inline`, `__inline`, and `__forceinline`
- `inline`과 `__inline`는 컴파일러가 함수 본문을 각각 함수가 호출되는 곳에 복사되도록 제안하는 지정자입니다.
- _inline expansion_ or _inlining_ 은 컴파일러가 비용 편익이 크다고 판단할때 사용됩니다.
  - function call 오버헤드 / 코드 사이즈가 커지는 잠재적 비용
- `__forceinline`은 프로그래머에 전적으로 의존합니다.
   - 에외적으로 `/clr` 함수처럼 보안 속성이 적용된 함수는 강제적으로 inlining이 적용되지 않음
- `inline`은 _inline expansion_이 선호됨을 컴파일러에게 알립니다.
  - 예외
    - 재귀 함수
    - translation 단위에서 다른 곳에서 포인터를 통해 참조하는 함수

### Example

```cpp
// inline_keyword1.cpp
// compile with: /c
inline int max(int a, int b)
{
    return a < b ? b : a;
}
```

```cpp
// inline_keyword2.cpp
// compile with: /EHsc /c
#include <iostream>

class MyClass
{
public:
    void print() { std::cout << i; }   // Implicitly inline

private:
    int i;
};
```

### When to use inline functions

인라인 함수는 데이터 멤버에 대한 액세스를 제공하는 함수와 같은 작은 함수에 가장 적합합니다.  
짧은 함수는 함수 호출의 오버헤드에 민감합니다. 함수가 길수록 호출 및 반환 시퀀스에 소요되는 시간이 비례적으로 줄어들고 인라인으로 인한 이점도 줄어듭니다.

```cpp
// when_to_use_inline_functions.cpp
// compile with: /c
class Point
{
public:
    // Define "accessor" functions
    // as reference types.
    unsigned& x();
    unsigned& y();

private:
    unsigned _x;
    unsigned _y;
};

inline unsigned& Point::x()
{
    return _x;
}

inline unsigned& Point::y()
{
    return _y;
}

```

### Inline functions vs. macros



매크로와 인라인 함수의 차이점

- 매크로는 항상 인라인으로 확장됨. 인라인 함수는 컴파일러가 최적의 작업이라고 판단하는 경우에만 인라인됨
- 매크로와 함수의 평가 방식이 다름
```cpp
#include <iostream>

// macro
#define mult1(a, b) a * b
#define mult2(a, b) (a) * (b)
#define mult3(a, b) ((a) * (b))

// inline
inline int multiply(int a, int b)
{
    return a * b;
}

int main()
{
    std::cout << (48 / mult1(2 + 2, 3 + 3)) << std::endl; // 48/2 + 2*3 + 3 = 33
    std::cout << (48 / mult2(2 + 2, 3 + 3)) << std::endl; // 48 / (2+2) * (3+3) = 72 
    std::cout << (48 / mult3(2 + 2, 3 + 3)) << std::endl; // 48 / ( (2+2) * (3+3) ) = 2 
    std::cout << (48 / multiply(2 + 2, 3 + 3)) << std::endl; // 48 / ( (2+2) * (3+3) ) = 2

    std::cout << mult3(2, 2.2) << std::endl; // no warning
    std::cout << multiply(2, 2.2); // Warning C4244	'argument': conversion from 'double' to 'int', possible loss of data
}
```

- output
```
33
72
2
2
4.4
4
```

- 인라인 함수의 인수는 한번만 평가되지만 매크로의 경우는 두번 이상평가 될 수 있습니다.
```cpp
#include <iostream>

// macro
#define sqr(a) ((a) * (a))

int increment(int& number)
{
    return number++;
}

// inline
inline int square(int a)
{
    return a * a;
}

int main()
{
    int c = 5;
    std::cout << sqr(increment(c)) << std::endl; // ((increment(c)) * (increment(c))) = 5 * 6 = 30
    std::cout << c << std::endl; // 7

    c = 5;
    std::cout << square(increment(c)) << std::endl; // 5 * 5 = 25
    std::cout << c; // outputs 6
}
```

- output
```
30
7
25
6
```
