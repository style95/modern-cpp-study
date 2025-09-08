## 목차
- Brace initialization (중괄호 초기화)
- 개체 수명 및 리소스 관리(RAII)

## Brace initialization (중괄호 초기화)

- class에서 constructor 는 꼭 필요하지 않음
- class 또는 struct 를 다음과 같이 초기화할 수 있음

```cpp
// no_constructor.cpp
// Compile with: cl /EHsc no_constructor.cpp
#include <time.h>

// No constructor
struct TempData
{
    int StationId;
    time_t timeSet;
    double current;
    double maxTemp;
    double minTemp;
};

// Has a constructor
struct TempData2
{
    TempData2(double minimum, double maximum, double cur, int id, time_t t) :
       stationId{id}, timeSet{t}, current{cur}, maxTemp{maximum}, minTemp{minimum} {}
    int stationId;
    time_t timeSet;
    double current;
    double maxTemp;
    double minTemp;
};

int main()
{
    time_t time_to_set;

    // Member initialization (in order of declaration):
    TempData td{ 45978, time(&time_to_set), 28.9, 37.0, 16.7 };

    // When there's no constructor, an empty brace initializer does
    // value initialization = {0,0,0,0,0}
    TempData td_emptyInit{};

    // Uninitialized = if used, emits warning C4700 uninitialized local variable
    TempData td_noInit;

    // Member declaration (in order of ctor parameters)
    TempData2 td2{ 16.7, 37.0, 28.9, 45978, time(&time_to_set) };

    return 0;
}
```


- 생성자가 없으면 멤버가 선언된 순서대로 목록 요소를 제공
- 암시적으로 또는 명시적으로 선언된 기본 생성자가 있는 경우 빈 중괄호와 함께 중괄호 초기화를 사용하여 이를 호출할 수 있음


```cpp
#include <string>
using namespace std;

class class_a {
public:
    class_a() {}
    class_a(string str) : m_string{ str } {}
    class_a(string str, double dbl) : m_string{ str }, m_double{ dbl } {}
double m_double;
string m_string;
};

int main()
{
    class_a c1{};
    class_a c1_1;

    class_a c2{ "ww" };
    class_a c2_1("xx");

    // order of parameters is the same as the constructor
    class_a c3{ "yy", 4.4 };
    class_a c3_1("zz", 5.5);
}
```

- 기본 생성자가 명시적으로 선언되었지만 삭제된 것으로 표시된 경우 빈 중괄호 초기화를 사용할 수 없음


```
class class_f {
public:
    class_f() = delete;
    class_f(string x): m_string { x } {}
    string m_string;
};
int main()
{
    class_f cf{ "hello" };
    class_f cf1{}; // compiler error C2280: attempting to reference a deleted function
}
```



- 일반적으로 초기화를 수행하는 모든 위치에서 중괄호 초기화 `new` 를 사용할 수 있음 (예: 함수 매개변수, 반환 값 또는 키워드 사용)


```cpp
class_d* cf = new class_d{4.5};
kr->add_d({ 4.5 });
return { 4.5 };
```



## 개체 수명 및 리소스 관리(RAII)

- C++에는 프로그램이 실행될 때 힙 메모리 및 기타 리소스를 해제하는 내부 프로세스인 자동 가비지 수집이 없음
- 최신 C++는 스택에 개체를 선언하여 힙 메모리를 최대한 사용하지 않도록 방지
- 리소스를 소유한 스택 개체가 범위를 벗어나면 해당 소멸자가 자동으로 호출



```cpp
class widget {
private:
    gadget g;   // lifetime automatically tied to enclosing object
public:
    void draw();
};

void functionUsingWidget () {
    widget w;   // lifetime automatically tied to enclosing scope
                // constructs w, including the w.g gadget member
    // ...
    w.draw();
    // ...
} // automatic destruction and deallocation for w and w.g
  // automatic exception safety,
  // as if "finally { w.dispose(); w.g.dispose(); }"
```


- 아래 예제에서 w 는 메모리 리소스를 소유하므로 소멸자에서 release 를 해줘야함

```cpp
class widget
{
private:
    int* data;
public:
    widget(const int size) { data = new int[size]; } // acquire
    ~widget() { delete[] data; } // release
    void do_something() {}
};

void functionUsingWidget() {
    widget w(1000000);  // lifetime automatically tied to enclosing scope
                        // constructs w, including the w.data member
    w.do_something();

} // automatic destruction and deallocation for w and w.data

```


- C++11 에서 스마트 포인터를 사용하면 명시적인 소멸자가 필요하지 않음
- 스마트 포인터는 자신이 소유한 메모리의 할당과 삭제를 처리
- 메모리 할당에 스마트 포인터를 사용하면 메모리 누수 가능성을 제거할 수 있음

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
