# 포인터(C++)

C와 C++에서 포인터는 주로 아래의 세 가지 용도로 사용됨

- heap에 새로운 오브젝트를 생성하기 위해
- 함수를 다른 함수에 전달하기 위해
- 배열이나 다른 자료구조의 엘리먼트를 순회하기 위해

C 스타일의 프로그래밍에서는 원시 포인터(raw pointers)를 사용했음.<br>
다만 원시 포인터는 심각한 프로그래밍 에러의 원인이 되기에, 특정한 경우를 제외하곤 사용이 지양됨<br>
ex) 특별히 성능 이득이 있는 경우, 포인터가 owning pointer여서 객체를 삭제하는 책임을 가지는 경우 등

모던 C++에서는 객체를 할당하고, 자료구조를 순회하는 용도로 스마트 포인터(smart pointer)를 제공하고,<br>
함수에 함수를 전달하기 위해 람다 표현식(lambda expression)을 제공함

## Raw pointers (C++)

- 포인터는 변수의 한 종료임
- 객체의 주소를 메모리에 저장하고, 해당 객체에 접근하는데 사용
- 원시 포인터는 스마트 포인터와는 달리, 캡슐화 객체에 의해 수명이 제어되지 않음
- 원시 포인터에는 포인터가 아닌 다른 변수의 주소가 할당되거나 값이 할당될 수 있음
- `nullptr` 값이 할당될 수 있음
- 값이 할당되지 않은 포인텅네는 임의의 데이터가 포함되어 있음

포인터가 가리키는 개체의 값을 검색하기 위해 포인터를 역참조 할 수도 있음<br>
멤버 접근 연산자(member access operator)는 객체의 멤버에 접근하도록 함

```cpp
int* p = nullptr; // declare pointer and initialize it
                  // so that it doesn't store a random address
int i = 5;
p = &i; // assign pointer to address of object
int j = *p; // dereference p to retrieve the value at its address
```

포인터는 typed object나 `void`를 가리킬 수 있음<br>
프로그램이 객체를 heap 메모리에 할당하면, 그 결과 포인터의 형태로 해당 오브젝트의 주소가 전달됨<br>
이러한 포인터를 `owning pointers`라고 부름

owning pointer의 경우 해당 객체가 더이상 필요 없는 경우, 반드시 명시적으로 해당 객체를 `free` 해줘야함<br>
메모리를 해제하지 않으면 메모리 leak이 발생하고, 그 영역은 다른 프로그램에 의해 사용이 불가능해짐


```cpp
MyClass* mc = new MyClass(); // allocate object on the heap
mc->print(); // access class member
delete mc; // delete object (please don't forget!)
```

포인터는(`const`로 선언된게 아니라면) 다른 메모리 주소로 값을 증가시키거나 감소시킬 수 있음<br>
이러한 연산을 pointer arithmetic 이라고 부름<br>
이러한 방식은 C 스타일 프로그래밍에서 배열이나 자료구조를 순회하는 용도로 사용되었음

```cpp
// declare a C-style string. Compiler adds terminating '\0'.
const char* str = "Hello world";

const int c = 1;
const int* pconst = &c; // declare a non-const pointer to const int
const int c2 = 2;
pconst = &c2;  // OK pconst itself isn't const
const int* const pconst2 = &c;
// pconst2 = &c2; // Error! pconst2 is const.
```

64비트의 운영체제에서 포인터는 64비트의 크기를 가짐<br>
시스템의 포인터 크기는 얼마나 많은 메모리 주소를 포인터가 가질 수 있는지를 정의

포인터의 복사본들은 모두 같은 메모리 주소를 가리킴<br>
포인터는 주로 큰 객체를 함수에 전달하거나, 전달 받을때 사용<br>
오브젝트 전체를 복사하는 것보다, 주소만 복사하는게 효율적이기 때문임

만약 포인터 전달인자를 함수에 사용한다면, 꼭 필요한 경우가 아니라면 `const`로 선언할 것<br>
일반적으로는 객체의 값이 `nullptr`이 될 수 있는 경우를 제외하고는, const references는 객체를 함수에 전달하는 권장되는 방법임

[함수를 가리키는 포인터](https://learn.microsoft.com/en-us/cpp/cpp/raw-pointers?view=msvc-170#pointers_to_functions)의 경우, 함수를 다른 함수에 전달하기 위한 용도로 사용되며, 보통 C스타일 프로그래밍에서 "콜백"으로 사용됨<br>
모던 C++에서는 Lambda expression을 사용할 수 있음

## Initialization and member access

아래의 예제는 원시 포인터를 선언하고, 초기화하고, 사용하는 방법을 보여줌

참고로 아래의 방식은 모던 C++의 방식이 아님

```cpp
#include <iostream>
#include <string>

class MyClass
{
public:
    int num;
    std::string name;
    void print() { std::cout << name << ":" << num << std::endl; }
};

// Accepts a MyClass pointer
void func_A(MyClass* mc)
{
    // Modify the object that mc points to.
    // All copies of the pointer will point to
    // the same modified object.
    mc->num = 3;
}

// Accepts a MyClass object
void func_B(MyClass mc)
{
    // mc here is a regular object, not a pointer.
    // Use the "." operator to access members.
    // This statement modifies only the local copy of mc.
    mc.num = 21;
    std::cout << "Local copy of mc:";
    mc.print(); // "Erika, 21"
}

int main()
{
    // Use the * operator to declare a pointer type
    // Use new to allocate and initialize memory
    MyClass* pmc = new MyClass{ 108, "Nick" };

    // Prints the memory address. Usually not what you want.
    std:: cout << pmc << std::endl;

    // Copy the pointed-to object by dereferencing the pointer
    // to access the contents of the memory location.
    // mc is a separate object, allocated here on the stack
    MyClass mc = *pmc;

    // Declare a pointer that points to mc using the addressof operator
    MyClass* pcopy = &mc;

    // Use the -> operator to access the object's public members
    pmc->print(); // "Nick, 108"

    // Copy the pointer. Now pmc and pmc2 point to same object!
    MyClass* pmc2 = pmc;

    // Use copied pointer to modify the original object
    pmc2->name = "Erika";
    pmc->print(); // "Erika, 108"
    pmc2->print(); // "Erika, 108"

    // Pass the pointer to a function.
    func_A(pmc);
    pmc->print(); // "Erika, 3"
    pmc2->print(); // "Erika, 3"

    // Dereference the pointer and pass a copy
    // of the pointed-to object to a function
    func_B(*pmc);
    pmc->print(); // "Erika, 3" (original not modified by function)

    delete(pmc); // don't forget to give memory back to operating system!
   // delete(pmc2); //crash! memory location was already deleted
}
```


## Pointer arithmetic and arrays

포인터와 배열은 밀접하게 연관되어 있음<br>
만약 배열을 "값에 의한 전달"로 함수에 전달하면, 배열의 첫번째 원소를 가리키는 포인터가 전달됨

아래 예제는 포인터와 배열의 중요한 속성을 나타냄

- `sizeof` 연산자는 배열내의 총 바이트 크기를 반환
- 원소의 개수를 알아내기 위해서는, 총 바이트를 한 원소의 크기로 나눔
- 만약 배열이 함수에 전달되면 이는 포인터 타입으로 `decays` 됨
- 만약 `sizeof` 연산자가 포인터에 대해 호출되면, 포인터의 크기가 반환됨
(ex: x86에서는 4바이트, x64에서는 8바이트)

```cpp
#include <iostream>

void func(int arr[], int length)
{
    // returns pointer size. not useful here.
    size_t test = sizeof(arr);

    for(int i = 0; i < length; ++i)
    {
        std::cout << arr[i] << " ";
    }
}

int main()
{
    int i[5]{ 1,2,3,4,5 };
    // sizeof(i) = total bytes
    int j = sizeof(i) / sizeof(i[0]);
    func(i,j);
}
```

특정 arithmetic 연산자는 non-const 포인터에 적용되어 다른 주소를 가리키도록 만들 수 있음<br>
포인터는 `++`, `+=`, `-+`, `--` 연산자들을 통해 값을 증가시키거나 감소시킬 수 있음<br>
이러한 방식은 배열에서 사용될 수 있으며, 특히 untyped data를 가진 buffers에서 유용함<br>

`viod*`는 `char`(1 바이트) 만큼 증가됨<br>
typed pointer의 경우는 포인터가 가리키는 해당 타입의 크기만큼 증가됨

아래 예제는 윈도우의 비트맵상의 각각의 픽셀에 접근하기 위해 pointer arithmetic이 상요되는 예제임.

```cpp
#include <Windows.h>
#include <fstream>

using namespace std;

int main()
{
    BITMAPINFOHEADER header;
    header.biHeight = 100; // Multiple of 4 for simplicity.
    header.biWidth = 100;
    header.biBitCount = 24;
    header.biPlanes = 1;
    header.biCompression = BI_RGB;
    header.biSize = sizeof(BITMAPINFOHEADER);

    constexpr int bufferSize = 30000;
    unsigned char* buffer = new unsigned char[bufferSize];

    BITMAPFILEHEADER bf;
    bf.bfType = 0x4D42;
    bf.bfSize = header.biSize + 14 + bufferSize;
    bf.bfReserved1 = 0;
    bf.bfReserved2 = 0;
    bf.bfOffBits = sizeof(BITMAPFILEHEADER) + sizeof(BITMAPINFOHEADER); //54

    // Create a gray square with a 2-pixel wide outline.
    unsigned char* begin = &buffer[0];
    unsigned char* end = &buffer[0] + bufferSize;
    unsigned char* p = begin;
    constexpr int pixelWidth = 3;
    constexpr int borderWidth = 2;

    while (p < end)
    {
            // Is top or bottom edge?
        if ((p < begin + header.biWidth * pixelWidth * borderWidth)
            || (p > end - header.biWidth * pixelWidth * borderWidth)
            // Is left or right edge?
            || (p - begin) % (header.biWidth * pixelWidth) < (borderWidth * pixelWidth)
            || (p - begin) % (header.biWidth * pixelWidth) > ((header.biWidth - borderWidth) * pixelWidth))
        {
            *p = 0x0; // Black
        }
        else
        {
            *p = 0xC3; // Gray
        }
        p++; // Increment one byte sizeof(unsigned char).
    }

    ofstream wf(R"(box.bmp)", ios::out | ios::binary);

    wf.write(reinterpret_cast<char*>(&bf), sizeof(bf));
    wf.write(reinterpret_cast<char*>(&header), sizeof(header));
    wf.write(reinterpret_cast<char*>(begin), bufferSize);

    delete[] buffer; // Return memory to the OS.
    wf.close();
}
```


## `void*` pointers

`void`를 가리키는 포인터는 단순히 원시 메모리 영역을 가리킴<br>
때때로 C++코드와 C 함수 간에 데이터를 전달할 때 `void*` 포인터의 사용이 필요

typed pointer가 `void` 포인터로 캐스트 되면, 메모리 영역의 컨텐츠는 바뀌지 않음<br>
그러나 type 정보는 손실되어, 값 증가/감소 연산은 수행할 수 없음<br>
메모리 영역은 캐스팅이 가능한데 예를들어, `MyClass*` -> `void*` -> `MyClass*` 로의 변환이 가능<br>
모던 C++에서는 `void` 포인터의 사용은 거의 모든 경우, 지양됨

```cpp
//func.c
void func(void* data, int length)
{
    char* c = (char*)(data);

    // fill in the buffer with data
    for (int i = 0; i < length; ++i)
    {
        *c = 0x41;
        ++c;
    }
}

// main.cpp
#include <iostream>

extern "C"
{
    void func(void* data, int length);
}

class MyClass
{
public:
    int num;
    std::string name;
    void print() { std::cout << name << ":" << num << std::endl; }
};

int main()
{
    MyClass* mc = new MyClass{10, "Marian"};
    void* p = static_cast<void*>(mc);
    MyClass* mc2 = static_cast<MyClass*>(p);
    std::cout << mc2->name << std::endl; // "Marian"
    delete(mc);

    // use operator new to allocate untyped memory block
    void* pvoid = operator new(1000);
    char* pchar = static_cast<char*>(pvoid);
    for(char* c = pchar; c < pchar + 1000; ++c)
    {
        *c = 0x00;
    }
    func(pvoid, 1000);
    char ch = static_cast<char*>(pvoid)[0];
    std::cout << ch << std::endl; // 'A'
    operator delete(pvoid);
}
```

## Pointers to functions
- C 스타일 프로그래밍에서 함수 포인터는, 함수를 다른 함수에 전달하기 위해 사용
- 이런 테크닉을 통해, 호출자는 함수를 변경하지 않고도, 동작을 변경할 수 있음
- 모던 C++에서는 lambda expression을 사용하여 이런 것을 처리하면서도 타입 안정성과 여러 장점을 가져갈 수 있음

함수 포인터 선언은 포인터가 가리켜야 하는 함수가 가져야하는 signature를 선언함

```cpp
// Declare pointer to any function that...

// ...accepts a string and returns a string
string (*g)(string a);

// has no return value and no parameters
void (*x)();

// ...returns an int and takes three parameters
// of the specified types
int (*i)(int i, string s, double d);
```

```cpp
#include <iostream>
#include <string>

using namespace std;

string base {"hello world"};

string append(string s)
{
    return base.append(" ").append(s);
}

string prepend(string s)
{
    return s.append(" ").append(base);
}

string combine(string s, string(*g)(string a))
{
    return (*g)(s);
}

int main()
{
    cout << combine("from MSVC", append) << "\n";
    cout << combine("Good morning and", prepend) << "\n";
}
```
