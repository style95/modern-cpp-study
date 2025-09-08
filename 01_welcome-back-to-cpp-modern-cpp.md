# C++ 시작하기 - 최신 C++

Ref: https://learn.microsoft.com/ko-kr/cpp/cpp/welcome-back-to-cpp-modern-cpp?view=msvc-170

- C++의 요구사항 중 하나가 C 언어와의 역 호환성임
- 그래서 C 스타일의 프로그래밍(원시 포인터, 배열, null 종료 문자열 등)이 가능했었음
- 성능은 좋아질 수 있으나 버그 및 복잡성 증가
- 최신 C++에서는 C 스타일의 관용구를 사용할 필요가 줄었음
- C 방식으로 구현 가능하나, C++에서는 더 적은 수의 코드로 구현 가능


## 리소스 및 스마트 포인터

- 주요 버그 중 하나는 메모리 누수
- 메모리 누수의 주요 원인은 `new`로 할당한 메모리를 `delete`로 해제하지 않는 경우 발생
- RAII(Resource acquisition is initialization)에 의해 처리
- 리소스(힙 메모리, 파일 핸들, 소켓 등)은 오브젝트가 소유하고, 오브젝트의 생성자에서 리소스를 생성하거나 받아오고, 파괴자에서 리소스를 삭제한다는 것임
- 이런식으로 해서 특정 object가 out of scope이 되면 자연스럽게 리소스가 OS에게 돌아갈 수 있도록 함
- 이 RAII 원칙을 잘 채택하기 위해 C++ Standard Library는 3개의 스마트 포인터를 제공함
  - `std::unique_ptr`
  - `std::shared_ptr`
  - `std::weak_ptr`
- 스마트 포인터들은 포인터가 소유한 메모리의 생성과 삭제를 담당함

아래 예제에서 `make_unique()` 메소드 호출을 통해 array member를 생성함<br>
`new`와 `delete`는 `unique_ptr` 클래스에 의해 캡슐화 됨

만약 `widget` 클래스가 scope을 벗어나면 unique_ptr의 파괴자가 실행되어 array에 할당된 메모리를 반환함


```cpp
#include <memory>
class widget
{
private:
    std::unique_ptr<int[]> data;
public:
    widget(const int size) { data = std::make_unique<int[]>(size); }
    void do_something() {}
};

void functionUsingWidget() {
    widget w(1000000);  // lifetime automatically tied to enclosing scope
                        // constructs w, including the w.data gadget member
    // ...
    w.do_something();
    // ...
} // automatic destruction and deallocation for w and w.data
```

※ 가능하면 스마트 포인터를 이용하여 힙 메모리를 관리할 것<br>
※ 만약 `new`와 `delete`를 명시적으로 사용해야 한다면 RAII 원칙을 따를 것

## `std::string` 및 `std::string_view`

- C 스타일 문자열에서 버그가 많이 발생
- `std::string` 또는 `std::wstring`을 사용하면 오류를 제거할 수 있음
- 검색, 추가, 앞에 추가 등 멤버 함수 제공
- 속도에 최적화 되어 있음
- 읽기 전용 엑세스만 필요한 경우 C++17부터 `std::string_view` 제공

## `std::vector` 및 기타 표준 라이브러리 컨테이너

- 표준 라이브러리 컨테이너는 모두 RAII 원칙을 따름
- entity의 안전한 탐색을 위한 iterator를 제공함
- 성능에 최적화 되어 있음
- 원시 배열 대신 사용할 것

```cpp
vector<string> apples;
apples.push_back("Granny Smith");
```

- [map](https://learn.microsoft.com/ko-kr/cpp/standard-library/map-class?view=msvc-170)(not unordered_map)을 기본 연관 컨테이너로 사용
- 중복 제거 및 다중 케이스에는 [set](https://learn.microsoft.com/ko-kr/cpp/standard-library/set-class?view=msvc-170), [multimap](https://learn.microsoft.com/ko-kr/cpp/standard-library/multimap-class?view=msvc-170), [multiset](https://learn.microsoft.com/ko-kr/cpp/standard-library/multiset-class?view=msvc-170) 사용

```cpp
map<string, string> apple_color;
// ...
apple_color["Granny Smith"] = "Green";
```

성능이 중요한 경우 다음의 사용을 고려할 것

- 클래스의 멤버로 추가하는 등, embedding이 중요한 경우 `array` 사용
- `unordered_map` 처럼 소팅이 되지 않는 클래스를 사용, 낮은 overhead와 상수시간 lookup이 가능, 단, 정확하고 효율적으 로쓰기는 더 어려움
- 소팅된 `vector`를 사용, 참고: [algorithms](https://learn.microsoft.com/en-us/cpp/standard-library/algorithms?view=msvc-170)

※  C 스타일 배열은 사용하지 말 것, 직접 데이터 엑세스가 필요한 경우, `f(vec.data(), vec.size());` 같은 접근자 메서드를 대신 사용
 ([C++ 표준 라이브러리 컨테이너](https://learn.microsoft.com/ko-kr/cpp/standard-library/stl-containers?view=msvc-170) 참고)


## 표준 라이브러리 알고리즘

- [C++ 표준 라이브러리 알고리즘](https://learn.microsoft.com/ko-kr/cpp/standard-library/algorithm?view=msvc-170)에 검색, 정렬 필터링, 무작위화 등 다양한 알고리즘을 제공 (C++ 17이상에서는 많은 알고리즘의 병렬버전도 제공)
- 기본 탐색 알고리즘인 `for_each`(and 범위기반 `for` 루프)
- 컨테이너의 요소의 not-in-place 수정을 위한 `transform`
- 기본 검색 알고리즘인 `find_if`
- `sort`, `lower_bound`, 등 제공

Comparator를 만드는 경우 `<`를 사용하고, 가능하면 네임드 lambda를 사용할 것

```cpp
auto comp = [](const widget& w1, const widget& w2)
     { return w1.weight() < w2.weight(); }

sort( v.begin(), v.end(), comp );

auto i = lower_bound( v.begin(), v.end(), widget{0}, comp );
```

## 명시적 형식 이름 대신 `auto`

- 변수, 함수, 템플릿 선언에 사용할 [auto](https://learn.microsoft.com/ko-kr/cpp/cpp/auto-cpp?view=msvc-170) 키워드가 도입됨
- `auto`는 개체의 타입을 추론하도록 지시 -> 명시적으로 입력할 필요 없음
- `auto`는 추론된 타입이 중첩된 템플릿인 경우 특히 유용함

```cpp
map<int,list<string>>::iterator i = m.begin(); // C-style
auto i = m.begin(); // modern C++
```

## 범위 기반 `for` 루프

- 루프를 돌다 인덱싱 오류가 발생하기 쉬우므로, 범위기반 for 루프를 사용할 것

```cpp
#include <iostream>
#include <vector>

int main()
{
    std::vector<int> v {1,2,3};

    // C-style
    for(int i = 0; i < v.size(); ++i)
    {
        std::cout << v[i];
    }

    // Modern C++:
    for(auto& num : v)
    {
        std::cout << num;
    }
}
```

## 매크로 대신 `constexpr` 사용

- 매크로는 컴파일 전에 전처리기에 의해 처리되는 토큰
- 매크로 토큰은 컴파일되기 전에 정의된 값 또는 식으로 교체됨
- 보통 매크로는 컴파일 시점의 상수 값을 정의하는데 사용되나, 오류가 발생하기 쉽고 디버깅하기 어려움
- [constexpr](https://learn.microsoft.com/en-us/cpp/cpp/constexpr-cpp?view=msvc-170) 변수를 사용하면 됨

```cpp
#define SIZE 10 // C-style
constexpr int size = 10; // modern C++
```


## 균일한 초기화
- 모든 타입에 중괄호 초기화를 사용할 수 있음
- 배열, 벡터, 기타 컨테이너 초기화시 편리함
- 아래 예제에서 `S` 인스턴스 세 개를 사용하여 `v2`를 초기화
- `v3`는 중괄호로 초기화되는 `S` 인스턴스에 의해 초기화 됨
- 컴파일러가 `v3` 의 선언된 타입을 기반으로 각 요소의 타입을 추론함
- 자세한 사항은 [중괄호 초기화](https://learn.microsoft.com/ko-kr/cpp/cpp/initializing-classes-and-structs-without-constructors-cpp?view=msvc-170) 참고

```cpp
#include <vector>

struct S
{
    std::string name;
    float num;
    S(std::string s, float f) : name(s), num(f) {}
};

int main()
{
    // C-style initialization
    std::vector<S> v;
    S s1("Norah", 2.7);
    S s2("Frank", 3.5);
    S s3("Jeri", 85.9);

    v.push_back(s1);
    v.push_back(s2);
    v.push_back(s3);

    // Modern C++:
    std::vector<S> v2 {s1, s2, s3};

    // or...
    std::vector<S> v3{ {"Norah", 2.7}, {"Frank", 3.5}, {"Jeri", 85.9} };

}
```

## Move semantics

- 불필요한 메모리 복사를 제거할 수 있는 `move semantics`를 제공
- 과거에는 특정 상황에서 메모리 복제를 피할 수 없었음
- 이제는 리소스의 `ownership`을 복제를 하지 않고 다른 객체에게 넘길 수 있는 `move` 연산 제공
- 일부 클래스는 리소스(힙 메모리, 파일 핸들, 등)를 소유함
- 이런 클래스를 정의할 때, `move constructor`와 `move assignment operator`를 정의할 수 있음
- 컴파일러는 복제가 필요하지 않은 경우, 이런 특별한 overloaded 메소드들을 선택함
- Standard Library container의 경우 `move constructor`가 정의되어 있으면 이것을 호출함
- 참고: [Move constructors and move assignment operators](https://learn.microsoft.com/en-us/cpp/cpp/move-constructors-and-move-assignment-operators-cpp?view=msvc-170)

## Lambda expression

- C 스타일 프로그래밍에서는 함수 포인터를 사용하여 함수를 다른 함수에 전달 가능
- 함수 포인터는 유지 관리가 어렵고 이해하기 불편
- 함수 포인터가 참조하는 함수는 호출되는 지점과 멀리 떨어진 소스 코드 다른 곳에서 정의될 수 있음
- 타입도 안전하지 않음
- 모던 C++에서는 함수 `function objects` 라고 클래스를 제공
- 이 클래스는 [operator()](https://learn.microsoft.com/en-us/cpp/cpp/function-call-operator-parens?view=msvc-170) 연산을 override하며, 이를 통해 함수처럼 호출될 수 있음
- 가장 쉽게 `function objects`를 만드는 방법은 inline [lambda expression](https://learn.microsoft.com/en-us/cpp/cpp/lambda-expressions-in-cpp?view=msvc-170)을 사용하는 것임

```cpp
std::vector<int> v {1,2,3,4,5};
int x = 2;
int y = 4;
auto result = find_if(begin(v), end(v), [=](int i) { return i > x && i < y; });
```

- `find_if`는 vector에 있는 모든 개체들에 대헤 함수를 호출함
- `[=](int i) { return i > x && i < y; }`는 "`int` 타입의 전달인자 하나를 받고, 전달인자가 x보다 크고, y보다 작은지를 나타내는 boolean 값을 반환하는 함수" 라고 해석할 수 있음
- 코드에서 보듯이, lambda 함수는 context 상의 변수 `x`와 `y`를 사용할 수 있음
- `[=]` 는 이런 변수들이 값에 의해 캡쳐 되었음(captured by value)을 나타냄
- 따라서 lambda 함수는 이 값들에 대한 자신만의 복사본을 가짐

## 예외
- 모던 C++에서는 error codes 보다는 exception을 강조함
- 에러 상황을 보고하고 처리할 수 있는 최선의 방법임
- 참고: [Modern C++ best practices for exceptions and error handling](https://learn.microsoft.com/en-us/cpp/cpp/errors-and-exception-handling-modern-cpp?view=msvc-170)

## `std::atomic`
- 스레드 간 통신 메커니즘
- 참고: [std::atomic](https://learn.microsoft.com/ko-kr/cpp/standard-library/atomic-structure?view=msvc-170)

## `std::variant` (C++17)
- C 스타일 프로그래밍에서는 Union을 사용해서 서로 다른 타입의 멤버가 동일한 메모리 위치를 점유할 수 있도록 함
- type-safe 하지 않고, 프로그래밍 오류가 발생하기 쉬움
- 안전한 대안으로 [std::variant](https://learn.microsoft.com/ko-kr/cpp/standard-library/variant-class?view=msvc-170)가 도입됨
- [std::visit](https://learn.microsoft.com/ko-kr/cpp/standard-library/variant-functions?view=msvc-170#visit)을 사용하면 `variant` 타입의 멤버에, type-safe한 방식으로 접근 가능
- 참고: [C-Union](https://velog.io/@commi1106/C-Union-%EA%B3%B5%EC%9A%A9%EC%B2%B4)
