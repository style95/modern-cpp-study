
# 어설션 및 사용자 제공 메시지 (C++)

C++ 언어는 애플리케이션을 디버그하는 데 도움이 되는 세 가지 오류 처리 메커니즘인 [#error 지시문](https://learn.microsoft.com/ko-kr/cpp/preprocessor/hash-error-directive-c-cpp?view=msvc-170), [static_assert 키워드(keyword)](https://learn.microsoft.com/ko-kr/cpp/cpp/static-assert?view=msvc-170) 및 [어설션 매크로, _assert _wassert 매크로](https://learn.microsoft.com/ko-kr/cpp/c-runtime-library/reference/assert-macro-assert-wassert?view=msvc-170)를 지원


- #error 지시문
    - 전처리 시간에 적용됩니다. 이 지시문은 사용자 지정 메시지를 무조건 내보내고 컴파일이 오류와 함께 실패하도록 합니다. 
    - 메시지에는 전처리기 지시문으로 조작되는 텍스트가 포함될 수 있지만 모든 결과 식은 계산되지 않습니다.
- static_assert 선언
    - 컴파일 시간에 적용됩니다. 
    - 이 선언은 부울로 변환할 수 있는 사용자 지정 정수 계열 식으로 표현된 소프트웨어 어설션을 테스트합니다.
    - 식이 0(false)으로 계산되는 경우 컴파일러는 사용자 지정 메시지를 발행하고 컴파일이 오류와 함께 실패합니다.
- 어설션 매크로, _assert _wassert 매크로
    - 런타임에 적용됩니다. 이 매크로는 사용자 지정 식을 계산하며, 결과가 0인 경우 진단 메시지가 제공되고 애플리케이션이 닫힙니다. 


## #error 지시문

- \#error 지시문은 컴파일 시간에 사용자가 지정한 오류 메시지를 내보낸 다음 컴파일을 종료합니다.
- 이 지시문은 전처리 중에 개발자에게 프로그램 불일치 또는 제약 조건 위반을 알리는 데 가장 유용합니다.

```
#if !defined(__cplusplus)
#error C++ compiler required.
#endif
```



## static_assert

- 컴파일 시 소프트웨어 어설션을 테스트
- 지정된 상수 식이 false 이면 컴파일러가 지정된 메시지를 표시하고 컴파일이 오류 C2338로 실패함
- 어설션 매크로 및 _assert 및 _wassert 함수는 런타임에 소프트웨어 어설션을 테스트하고 공간 또는 시간에 런타임 비용이 발생

```
static_assert( constant-expression, string-literal );
static_assert( constant-expression ); // C++17 (Visual Studio 2017 and later)
```

- constant-expression
    - 부울로 변환할 수 있는 정수 계열 상수 식입니다. 계산된 식이 0(false) 이면 문자열 리터럴 매개 변수가 표시되고 컴파일에 오류가 발생합니다.
- string-literal
    - 상수 식 매개 변수가 0이면 표시되는 메시지입니다. 


## 네임스페이스 범위에 대한 `static_assert`

- 다음 예제에서는 static_assert 선언에 네임스페이스 범위가 있음
- 컴파일러가 void * 형식의 크기를 알고 있기 때문에 식이 즉시 계산됨

```c++
static_assert(sizeof(void *) == 4, "64-bit code generation is not supported.");
```

## 클래스 범위에 대한 `static_assert`

- 다음 예제에서는 static_assert 선언에 class 범위가 있음
- The `static_assert` 는 template parameter 가 plain old data (POD) type 인지 검사함
- 컴파일러는 static_assert이 선언될 때 이를 검사하지만 basic_string 클래스 템플릿이 main()에서 인스턴스화될 때까지 상수 표현식 매개변수를 평가하지 않음


```c++
#include <type_traits>
#include <iosfwd>
namespace std {
template <class CharT, class Traits = std::char_traits<CharT> >
class basic_string {
    static_assert(std::is_pod<CharT>::value,
                  "Template argument CharT must be a POD type in class template basic_string");
    // ...
    };
}

struct NonPOD {
    NonPOD(const NonPOD &) {}
    virtual ~NonPOD() {}
};

int main()
{
    std::basic_string<char> bs;
}
```


## 블록 범위에 대한 `static_assert`

- 다음 예제에서는 static_assert 선언에 block 범위가 있음
- static_assert는 VMPage structure의 크기가 시스템의 가상 메모리 페이지 크기와 동일한지 확인
- 매크로 `NDEBUG`를 정의하여 컴파일 타임에 어설션 검사를 끌 수 있습니다.
- 명령줄 옵션 `/DNDEBUG`을 사용하여 소스 파일을 수정하지 않고 assert 매크로를 끌수 있습니다.
- <assert.h>가 포함되기 전에 #define NDEBUG 지시문을 사용하여 소스 코드에서 Assert 매크로를 끌 수 있습니다.
- 진단 메시지에는 실패한 표현식, 소스 파일 이름, 어설션이 실패한 줄 번호가 포함됩니다.

```c++
#include <sys/param.h> // defines PAGESIZE
class VMMClient {
public:
    struct VMPage { // ...
           };
    int check_pagesize() {
    static_assert(sizeof(VMPage) == PAGESIZE,
        "Struct VMPage must be the same size as a system virtual memory page.");
    // ...
    }
// ...
};
```


### Example

```c++
// crt_assert.c
// compile by using: cl /W4 crt_assert.c
#include <stdio.h>
#include <assert.h>
#include <string.h>

void analyze_string( char *string );   // Prototype

int main( void )
{
   char  test1[] = "abc", *test2 = NULL, test3[] = "";

   printf ( "Analyzing string '%s'\n", test1 ); fflush( stdout );
   analyze_string( test1 );
   printf ( "Analyzing string '%s'\n", test2 ); fflush( stdout );
   analyze_string( test2 );
   printf ( "Analyzing string '%s'\n", test3 ); fflush( stdout );
   analyze_string( test3 );
}

// Tests a string to see if it is NULL,
// empty, or longer than 0 characters.
void analyze_string( char * string )
{
   assert( string != NULL );        // Cannot be NULL
   assert( *string != '\0' );       // Cannot be empty
   assert( strlen( string ) > 2 );  // Length must exceed 2
}
```

```
Analyzing string 'abc'
Analyzing string '(null)'
Assertion failed: string != NULL, file crt_assert.c, line 25
```




## assert macro, _assert, _wassert

식을 계산하고 결과가 false 이면 진단 메시지를 출력하고 프로그램을 중단합니다.
일반적으로 assert 매크로는 프로그램을 개발하는 동안 논리 오류를 식별하는 데 사용됩니다

### 구문

```
assert(
   expression
);
void _assert(
   char const* message,
   char const* filename,
   unsigned line
);
void _wassert(
   wchar_t const* message,
   wchar_t const* filename,
   unsigned line
);
```

- expression
  - 0이 아닌 값(true) 또는 0(false)으로 계산되는 스칼라 식(포인터 식 포함)입니다.
- message
  - 표시할 메시지입니다.
- filename
  - 어설션이 실패한 소스 파일의 이름입니다.
- line
  - 실패한 어설션의 소스 파일에 있는 줄 번호입니다.






