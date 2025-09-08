## alignof
- 변수나 타입의 메모리 정렬 요구사항을 바이트 단위로 반환
- 특정 타입이 메모리에서 어떻게 정렬되어야 하는지, 해당 타입의 인스턴스가 시작되어야 하는 메모리 주소의 배수를 의미
- `sizeof` 와 유사하지만 조금 다름

### `sizeof` 와 차이점
- sizeof: 변수나 타입이 메모리에서 차지하는 전체 크기를 바이트 단위로 반환. 데이터를 저장하는 데 필요한 메모리 공간의 양을 의미
- alignof: 변수나 타입의 메모리 정렬 요구사항을 반환. 즉, 해당 타입의 인스턴스가 메모리에서 시작해야 하는 주소의 배수를 의미. 메모리 정렬은 CPU가 메모리에 효율적으로 접근할 수 있도록 하기 위해 필요

```cpp
#include<iostream>
using namespace std;
struct MyStruct{
   int x;
   double y;
   char z;
};
main() {
   cout << "The sizeof(MyStruct): " << sizeof(MyStruct) << endl;
   cout << "The alignof(MyStruct): " << alignof(MyStruct) << endl;
}

// output
The sizeof(MyStruct): 24
The alignof(MyStruct): 8
```

## Enumerations
- C++의 열거형은 관련된 상수 값을 그룹화하여 코드의 가독성과 유지 보수성을 향상시키는 기능

### 기본 열거형 (Unscoped Enumerations)
- enum 키워드로 정의되며, 열거형의 스코프 밖에서도 멤버 이름을 직접 사용할 수 있음
- 멤버의 기본 타입은 int이며, 첫 번째 멤버의 기본 값은 0이고, 이후 멤버는 이전 멤버 값에서 1씩 증가
- 사용자는 멤버에 명시적으로 값을 할당할 수 있으며, 이 경우 할당된 값부터 자동 증가
- 기본 열거형 멤버는 다른 열거형이나 정수와 암묵적으로 변환될 수 있음, 이는 때때로 타입 안전성 문제를 일으킬 수 있습니다.
### 클래스 열거형 (Scoped Enumerations)
- enum class 키워드로 정의되며, 멤버에 접근하기 위해서는 열거형 이름::멤버 이름 형식을 사용
- 기본 타입을 명시적으로 지정할 수 있으며, 지정하지 않는 경우 기본 타입은 int
- 클래스 열거형은 스코프 내에서만 사용되므로 이름 충돌을 방지할 수 있고, 엄격한 타입 안전성을 제공. 다른 열거형 타입이나 정수 타입으로의 암묵적 변환이 허용안됨
```cpp
namespace CardGame_Scoped
{
    enum class Suit : uint32_t { Diamonds, Hearts, Clubs, Spades };

    void PlayCard(Suit suit)
    {
        if (suit == Suit::Clubs) // Enumerator must be qualified by enum type
        { /*...*/}
    }
}

namespace CardGame_NonScoped
{
    enum Suit { Diamonds, Hearts, Clubs, Spades };

    void PlayCard(Suit suit)
    {
        if (suit == Clubs) // Enumerator is visible without qualification
        { /*...*/
        }
    }
}
```

## union
- union 는 모든 멤버가 동일한 메모리 위치를 공유하는 사용자 정의 형식
- 멤버 수가 아무리 많더라도 항상 최대 멤버를 union 저장하기에 충분한 메모리만 사용
- 여러 멤버 변수 중 한개만 사용하는 경우, 메모리 공간을 절약할 수 있음

![img.png](20_union/union_bytes.png)

```cpp
// declaring_a_union.cpp
union RecordType    // Declare a simple union type
{
    char   ch;
    int    i;
    long   l;
    float  f;
    double d;
    int *int_ptr;
};

int main()
{
    RecordType t;
    t.i = 5; // t holds an int
    t.f = 7.25; // t now holds a float
}
```
- 한번에 한개의 변수만 갖고있음

```cpp
#include <queue>

using namespace std;

enum class WeatherDataType
{
    Temperature, Wind
};

struct TempData
{
    int StationId;
    time_t time;
    double current;
    double max;
    double min;
};

struct WindData
{
    int StationId;
    time_t time;
    int speed;
    short direction;
};

struct Input
{
    WeatherDataType type;
    union
    {
        TempData temp;
        WindData wind;
    };
};

// Functions that are specific to data types
void Process_Temp(TempData t) {}
void Process_Wind(WindData w) {}

void Initialize(std::queue<Input>& inputs)
{
    Input first;
    first.type = WeatherDataType::Temperature;
    first.temp = { 101, 1418855664, 91.8, 108.5, 67.2 };
    inputs.push(first);

    Input second;
    second.type = WeatherDataType::Wind;
    second.wind = { 204, 1418859354, 14, 27 };
    inputs.push(second);
}

int main(int argc, char* argv[])
{
    // Container for all the data records
    queue<Input> inputs;
    Initialize(inputs);
    while (!inputs.empty())
    {
        Input const i = inputs.front();
        switch (i.type)
        {
        case WeatherDataType::Temperature:
            Process_Temp(i.temp);
            break;
        case WeatherDataType::Wind:
            Process_Wind(i.wind);
            break;
        default:
            break;
        }
        inputs.pop();

    }
    return 0;
}
```
- 익명 union 으로 멤버변수에 접근하듯이 사용할 수 있음
- 한번에 Temp/Wind 둘 중 한개의 Input 받는 예제
- 메모리를 효율적으로 사용

## array
- 배열은 인접한 메모리 영역을 차지하는 동일한 형식의 개체 시퀀스
- 모던 C++ 에서는 본문의 C 스타일 array 대신 `std::vector`, `std::array` 를 사용할것을 강력하게 권장

### Stack 선언
- C++ 배열 선언에서 배열 크기는 변수 이름 뒤에 지정
- 아래 예제는 스택에 할당될 1000개의 double을 선언
- 요소의 수는 정수 리터럴이나 상수 표현식으로 제공되어야 함
- 컴파일러는 할당할 스택 공간의 크기를 알아야 하기 때문에, 런타임에 계산된 값을 사용할 수 없음
- 배열의 각 요소에는 기본값 0이 할당
- 기본값을 할당하지 않으면 각 요소는 초기에 해당 메모리 위치에 있는 임의의 값으로 들어감

```cpp
constexpr size_t size = 1000;

// Declare an array of doubles to be allocated on the stack
double numbers[size] {0};

// Assign a new value to the first element
numbers[0] = 1;

// Assign a value to each subsequent element
// (numbers[1] is the second element in the array.)
for (size_t i = 1; i < size; i++)
{
    numbers[i] = numbers[i-1] * 1.1;
}

// Access each element
for (size_t i = 0; i < size; i++)
{
    std::cout << numbers[i] << " ";
}
```
- 스택 기반 배열은 힙 기반 배열보다 할당 및 접근 속도가 빠름
- 그러나 스택 공간은 제한적
- 배열 요소의 수는 스택 메모리를 너무 많이 사용하지 않도록 충분히 작아야 함

### Heap 선언
- 스택에 할당하기에는 너무 큰 배열이 필요하거나 컴파일 시간에 크기를 알 수 없는 경우 new[] 표현식을 사용하여 힙에 할당
- 이 연산자는 첫 번째 요소에 대한 포인터를 반환. 
- 포인터 산술을 사용하여 배열의 임의의 요소로 포인터를 이동할 수 있음
- 배열이 더 이상 필요하지 않을 때 메모리를 삭제할 수 있도록 원래 포인터 주소의 복사본을 항상 유지
- 포인터 주소를 배열 경계를 넘어 증가시키거나 감소시키면 안됨

```cpp
void do_something(size_t size)
{
    // Declare an array of doubles to be allocated on the heap
    double* numbers = new double[size]{ 0 };

    // Assign a new value to the first element
    numbers[0] = 1;

    // Assign a value to each subsequent element
    // (numbers[1] is the second element in the array.)
    for (size_t i = 1; i < size; i++)
    {
        numbers[i] = numbers[i - 1] * 1.1;
    }

    // Access each element with subscript operator
    for (size_t i = 0; i < size; i++)
    {
        std::cout << numbers[i] << " ";
    }

    // Access each element with pointer arithmetic
    // Use a copy of the pointer for iterating
    double* p = numbers;

    for (size_t i = 0; i < size; i++)
    {
        // Dereference the pointer, then increment it
        std::cout << *p++ << " ";
    }

    // Alternate method:
    // Reset p to numbers[0]:
    p = numbers;

    // Use address of pointer to compute bounds.
    // The compiler computes size as the number
    // of elements * (bytes per element).
    while (p < (numbers + size))
    {
        // Dereference the pointer, then increment it
        std::cout << *p++ << " ";
    }

    delete[] numbers; // don't forget to do this!

}
int main()
{
    do_something(108);
}
```