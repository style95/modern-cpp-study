# C++ type system

Ref: https://learn.microsoft.com/ko-kr/cpp/cpp/cpp-type-system-modern-cpp?view=msvc-170

- 모든 변수, 함수 전달인자, 함수 반환 값은 타입을 가져야 컴파일이 될 수 있음
- 모든 식(리터럴 값 포함)은 평가되기 전에 컴파일러에 의해 암시적으로 형식이 부여됨
- `int`, `double`, `std::basic_string`(표준 라이브러리 타입) 같은 것들이 있음
- `struct`를 정의하여 고유한 타입 `class`를 만들 수 있음
- 타입을 통해 변수 또는 식 결과에 할당된 메모리 양을 지정할 수 있음
- 타입은 "저장할 수 있는 값의 종류", "컴파일러가 해당 값의 비트 패턴을 해석하는 방법", "해당 값에 대해 수행할 수 있는 작업" 등을 지정

## 용어

- Scalar type
  - 정의된 범위 내에서 하나의 값을 가지는 타입,
  - 숫자 타입(정수, 소수점), enum 타입 멤버, 포인터, pointer-to-member 타입, `std::nullptr_t` 등이 있음
  - 기초 타입은 대부분 scalar 타입임
- Compound type
  - scalar type이 아닌 타입.
  - Array, 함수, class(struct), union, enumeration, references, non-static class 멤버에 대한 포인트 등
- Variable
  - 데이터 수량에 대한 기호화된 이름.
  - 이름은 변수가 지정된 scope 내에서 변수가 가리키는 데이터에 접근할때 사용됨.
  - C++에서는 variable은 보통 scalar data types의 instance를 지칭할 때 사용되는 반면, 다른 타입들의 instances는 `objects`라고 부름
- Object
  - 이 문서에서는 일관되게 사용하기 위해 임의의 클래스나 구조체의 인스턴스를 `object`라고 지칭.
  - 일반적인 용어로 사용될 때는 scalar 변수를 포함한 모든 타입을 나타내기도 함
- POD type(Plain Old Data)
  - 비공식적인 데이터 타입임. scalar 타입을 가리키거나, POD classes를 의미함.
  - POD 클래스는 PODs이면서 static data인 멤버가 없음
  - 사용자가 정의한 생성자나 파괴자, 할당 연산자가 없음
  - POD 클래스는 virtual 함수가 없고, base class도 없으며, private 또는 protected non-static 멤버도 없음
  - 일반적으로 POD 타입은 외부 데이터 교환 시에 사용됨(ex: PODS 타입만 있는 C언어로 구현된 모듈과 통신 등)


## 변수나 함수의 타입 지정
- C++은 `strongly typed` 이고 `statically typed` 언어임
- 모든 오브젝트는 타입이 있고, 타입은 변경되지 않음
- 코드에서 변수를 선언할 때 명시적으로 타입을 지정 or `auto` 키워드로 컴파일러가 추론하도록 지시
- 함수를 선언 시, 반환 값의 타입과 인수의 타입을 지정
- 함수에서 반환 값이 없는 경우 `void` 사용
- 예외는 임의의 타입 인수를 허용하는 함수 템프릿을 만드는 경우
- 타입 변환: 함수의 반환 값이나, 변수의 값을 다른 타입의 변수에 복사하는 것 (때때로 필요하지만 보통 잠재적인 데이터 손실이나 부정확성의 원인이 됨)
- POD 타입의 변수를 만들면 바로 `initialize`하는 것이 강하게 권장 됨
- initialize 되기 전까지는 "garbage" 값이 들어 있음
- Non-POD 클래스의 경우는 생성자가 초기화를 담당함

```cpp
int result = 0;              // Declare and initialize an integer.
double coefficient = 10.8;   // Declare and initialize a floating
                             // point value.
auto name = "Lady G.";       // Declare a variable and let compiler
                             // deduce the type.
auto address;                // error. Compiler cannot deduce a type
                             // without an intializing value.
age = 12;                    // error. Variable declaration must
                             // specify a type or use auto!
result = "Kenny G.";         // error. Can't assign text to an int.
string result = "zero";      // error. Can't redefine a variable with
                             // new type.
int maxValue;                // Not recommended! maxValue contains
                             // garbage bits until it is initialized.
```

## 기본(빌트인) 타입
- 다른 몇몇 언어들과 다르게 C++은 모든 다른 타입이 파생되는 universal base 타입이 없음
- 대신에 많은 기본 타입(`fundamental types` or `built-in types`)을 가지고 있음
- `int`, `double`, `long`, `bool`, `char`(ASCII), `wchar_t`(UNICODE)
- 모든 정수형의 타입(`bool`, `double`, `wchar_t` 및 관련된 타입들은 제외 )은 `unsigned` 버전을 가지고 있음
- 컴파일러는 이런 기본 타입들을 인식하고, 각 타입에 어떤 연산을 수행할 수 있고, 어떤 타입으로 변환될 수 있는지 등에 대한 룰을 내장하고 있음
- 참고: [built-in types](https://learn.microsoft.com/en-us/cpp/cpp/fundamental-types-cpp?view=msvc-170)

![](02_cpp_type_system/02_cpp_type_system-59673.png)


![](02_cpp_type_system/02_cpp_type_system-1cc23.png)

## `void` 형식

- `void` 타입은 특별한 타입
- `viod`형 변수를 선언할 수는 없으나, `void *`(포인터)를 선언할 수 있음
- 이는 raw (untyped) 메모리를 할당할 때 사용할 수 있으나, type-safe하지 않아서 모던 C++에서는 사용하지 않는 것이 좋음
- 함수가 아무값도 반환하지 않으면 `void` 타입으로 선언함
- C언어에서는 함수에 전달인자가 없으면 void를 사용하지만(`fn(void)`) C++에서는 비어있는 괄호로 표현 `fn()`
- 참고: [Type conversions and type safety](https://learn.microsoft.com/en-us/cpp/cpp/type-conversions-and-type-safety-modern-cpp?view=msvc-170)

## `const` type qualifier
- `const`로 선언되면 초기화 이후 수정될 수 없음
- `const correctness`는 C++에서 중요한 개념으로, 컴파일 타임에 의도되지 않게 수정되는 것을 방지할 수 있음
- `const` 타입은 `non-const` 타입과 다름.
- `const int`와 `int`는 서로 다른 타입임
- `const_cast` 연산으로 특정 변수에서 `const-ness`를 제거할 수 있음
- 참고: [Type conversions and type safety](https://learn.microsoft.com/en-us/cpp/cpp/type-conversions-and-type-safety-modern-cpp?view=msvc-170)

```cpp
const double PI = 3.1415;
PI = .75; //Error. Cannot modify const variable.
```


## String types
- C++에는 엄밀히 말하면 기본 제공 문자열 타입이 없음
- `chart` 및 `wchar_t` 타입은 하나의 문자만 저장하므로, 이들의 배열로 string과 유사하게 사용해야함
- 이 배열의 맨 끝에는 null 값(ASCII `\0`)이 들어가야함 (이는 C 스타일이기도 함)
- C는 string을 다루는게 더 복잡하지만 C++에는 `std::string`(8-bit, `char`-type string)이나 `std::wstring`(16-bit, `wchar_t`-type string)이 있음
- `#include <string>`으로 이런 표준 스트링 라이브러리를 코드에 포함시킬 수 있음
- MFC나 ATL을 사용하는 경우 `CString` 클래스를 사용할 수도 있으나, 이들은 C++ 표준은 아님
- null로 끝나는 char 배열(C 스타일)은 modern c++에서는 권장되지 않는 방식임


## User-defined types
- `class`, `struct`, `union`, `enum` 등을 사용하여 정의할 때, 이 구문은 마치 기본 타입인 것처럼 사용됨
- 이것들은 알려진 메모리 사이즈가 있고, 이런 것들이 컴파일 타임과 런타임에 체크될 수 있는지 대한 룰이 있음
- 기본 타입과 사용자 정의 타입간의 주요차이는 다음과 같음
  - 컴파일러는 사용자 정의 타입에 대한 지식이 없음
  - 컴파일 시점에 이러한 타입의 정의를 만나면, 그때 배우게 됨
  - 우리는 어떤 연산들이 우리가 만든 타입에 적용될 수 있는지, 어떤 타입으로 변환될 수 있는지 등을 정의함
  - 이러한 과정은 적절한 연산자를 정의(연산자 overloading을 통해)하거나 클래스 멤버나 멤버가 아닌 함수를 정의해서 이루어짐
  - 참고: [Function overloading](https://learn.microsoft.com/en-us/cpp/cpp/function-overloading?view=msvc-170)

## 포인터 타입
- 초창기 C, C++에서부터 포인터를 정의할 때는 특별한 선언자인 `*`를 씀
- 포인터 타입은 실제 데이터가 저장된 메모리상의 위치를 저장하고 있음
- 모던 C++에서 포인터는 흔히 `raw pointers` 라고 불림
- 이들은 코드 내에서 `*`나 `->` 연산자에 의해 접근 됨
- 이러한 메모리 접근 연산을 `dereferencing`이라고 부름
- 사용하는 연산자는 scalar 를 가리키는 포인터인지, 오브젝트의 멤버를 가리키는 포인터 인지에 따라 다름
- C와 C++ 프로그램 개발에서 포인터는 항상 가장 어렵고 혼란스러운 부분이었음
- 여전히 raw pointer를 사용할 수 있으나, 이 대신 모던 c++에서는 스마트 포인터를 사용하는 것이 권장됨
- raw pointer를 사용한다면, 이들이 가리키고 있는 오브젝트의 생성과 삭제에 특별히 주의를 기울여야함


포인터를 사용할 때 알아두어야 할 것들
- 포인터는 주소를 저정할 수 있는 정도의 메모리만 할당함
- 포인터가 가리키는 데이터 값을 저장할 공간(backing store)을 할당하지 않음
- backing store에 대한 주소가 포인터에 저장되기 전에 dereferencing을 하면 오동작을 일으킴

```cpp
int* pNumber;       // Declare a pointer-to-int variable.
*pNumber = 10;      // error. Although this may compile, it is
                    // a serious error. We are dereferencing an
                    // uninitialized pointer variable with no
                    // allocated memory to point to.
```

에러가 수정된 버전

```cpp
int number = 10;          // Declare and initialize a local integer
                          // variable for data backing store.
int* pNumber = &number;   // Declare and initialize a local integer
                          // pointer variable to a valid memory
                          // address to that backing store.
...
*pNumber = 41;            // Dereference and store a new value in
                          // the memory pointed to by
                          // pNumber, the integer variable called
                          // "number". Note "number" was changed, not
                          // "pNumber".
```

- 수정된 버전의 예제에서는 local stack 메모리를 사용하여 `pNumber`가 가리키고 있는 backing store를 만들었음
- 실제로는 사용자 정의 타입에 대한 backing stores가 만들어짐
- 이것들은 `new` 키워드(C에서는 `malloc()`)에 의해서 동적으로 heap에 할당됨
- 이러한 변수들이 만약 클래스에 기반하고 있다면, 한번 할당된 변수들은 ""오브젝트" 라고 불림
- `new`에 의해 할당된 메모리는 반드시 `delete`에 의해 삭제되어야 함(C에서는 `malloc()`과 `free()`)
- 다만 복잡한 코드에서는 삭제하는 것을 잊기가 쉽기 때문에, 메모리 leak 버그를 유발 (모던 C++에서는 지양됨)
- 파괴자가 호출될 때, 메모리를 자동으로 릴리즈하는 스마트 포인터를 사용하는 것이 좋음(스마트 포인터 scope을 벗어날 때 호출됨)
- 따라서 스마트 포인터를 사용하면 포인터 관련 버그를 삭제할 수 있음


```cpp
void someFunction() {
    unique_ptr<MyClass> pMc(new MyClass);
    pMc->DoSomeWork();
}
  // No memory leak. Out-of-scope automatically calls the destructor
  // for the unique_ptr, freeing the resource.
```

- 위 예제에서 `MyClass`는 `DoSomeWork()` 메소드를 가진 사용자 정의 타입임
