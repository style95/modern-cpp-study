## Rvalue References Properties

### overload a function to take an lvalue reference and an rvalue reference.
lvalue 참조 또는 rvalue 참조를 사용하도록 const 함수를 오버로드하면 수정할 수 없는 개체(lvalues)와 수정 가능한 임시 값(rvalues)을 구분하는 코드를 작성할 수 있음.

```cpp
// reference-overload.cpp
// Compile with: /EHsc
#include <iostream>
using namespace std;

// A class that contains a memory resource.
class MemoryBlock
{
   // TODO: Add resources for the class here.
};

void f(const MemoryBlock&)
{
   cout << "In f(const MemoryBlock&). This version can't modify the parameter." << endl;
}

void f(MemoryBlock&&)
{
   cout << "In f(MemoryBlock&&). This version can modify the parameter." << endl;
}

int main()
{
   MemoryBlock block;
   f(block);
   f(MemoryBlock());
}

## result 
In f(const MemoryBlock&). This version can't modify the parameter.
In f(MemoryBlock&&). This version can modify the parameter.
```
- 위와 같이 구성했을 때 call by name 대비 객체의 깊은 복사를 피하여 성능상의 이점이 있음
- rvalue 참조를 사용하면, 객체의 수명이 끝나갈 때 자원을 효율적으로 이전하거나 해제할 수 있습니다.

### The compiler treats a named rvalue reference as an lvalue and an unnamed rvalue reference as an rvalue.
- rvalue 참조를 매개 변수로 사용하는 함수는 매개 변수를 함수 본문의 lvalue로 처리
- 컴파일러는 명명된 rvalue 참조를 lvalue로 처리
    - 프로그램의 여러 부분에서 명명된 개체를 참조할 수 있기 때문 

```cpp
// named-reference.cpp
// Compile with: /EHsc
#include <iostream>
using namespace std;

// A class that contains a memory resource.
class MemoryBlock
{
   // TODO: Add resources for the class here.
};

void g(const MemoryBlock&)
{
   cout << "In g(const MemoryBlock&)." << endl;
}

void g(MemoryBlock&&)
{
   cout << "In g(MemoryBlock&&)." << endl;
}

MemoryBlock&& f(MemoryBlock&& block)
{
   g(block);
   return move(block);
}

int main()
{
   g(f(MemoryBlock()));
}

## result
In g(const MemoryBlock&).
In g(MemoryBlock&&).
```
- `f` 를 호출할 때 rvalue 가 인자로 전달됨
- `f` 내부에서는 `block`으로 명명된 rvalue reference 인자를 받았으므로 컴파일러는 lvalue 로 처리
- lvalue 로 처리되므로 첫번째 `g` 함수가 호출됨
- `f` 반환값은 명명되지 않은 rvalue reference 이므로 rvalue 로 처리됨
- 따라서 마지막으로 두번째 `g` 함수가 호출됨

### You can cast an lvalue to an rvalue reference
- C++ 표준 라이브러리 `std::move` 함수를 사용하면 개체를 해당 개체에 대한 rvalue 참조로 변환할 수 있음(위 예제)
- 다음 예제와 `static_cast` 같이 키워드(keyword) 사용하여 lvalue를 rvalue 참조로 캐스팅할 수도 있음(아래 예제)
```cpp
// cast-reference.cpp
// Compile with: /EHsc
#include <iostream>
using namespace std;

// A class that contains a memory resource.
class MemoryBlock
{
   // TODO: Add resources for the class here.
};

void g(const MemoryBlock&)
{
   cout << "In g(const MemoryBlock&)." << endl;
}

void g(MemoryBlock&&)
{
   cout << "In g(MemoryBlock&&)." << endl;
}

int main()
{
   MemoryBlock block;
   g(block);
   g(static_cast<MemoryBlock&&>(block));
}

## result
In g(const MemoryBlock&).
In g(MemoryBlock&&).
```

### Function templates deduce their template argument types and then use reference collapsing rules.
- A function template 에서 또다른 function 으로 parameter 를 전달하는것은 일반적인 패턴. <br>rvalue 참조를 사용하는 함수 템플릿에서 템플릿 형식 추론이 작동하는 방식을 이해하는 것이 중요.
- 함수 인수가 rvalue이면 컴파일러는 인수를 rvalue 참조로 추론
  - you pass an rvalue reference to an object of type `X` to a function template, the parameter has type `X&&`
- 함수 인수가 lvalue, const lvalue 이면 컴파일러는 lvalue 참조, const lvalue 참조로 추론 
```cpp
// template-type-deduction.cpp
// Compile with: /EHsc
#include <iostream>
#include <string>
using namespace std;

template<typename T> struct S;

// The following structures specialize S by
// lvalue reference (T&), const lvalue reference (const T&),
// rvalue reference (T&&), and const rvalue reference (const T&&).
// Each structure provides a print method that prints the type of
// the structure and its parameter.

template<typename T> struct S<T&> {
   static void print(T& t)
   {
      cout << "print<T&>: " << t << endl;
   }
};

template<typename T> struct S<const T&> {
   static void print(const T& t)
   {
      cout << "print<const T&>: " << t << endl;
   }
};

template<typename T> struct S<T&&> {
   static void print(T&& t)
   {
      cout << "print<T&&>: " << t << endl;
   }
};

template<typename T> struct S<const T&&> {
   static void print(const T&& t)
   {
      cout << "print<const T&&>: " << t << endl;
   }
};

// This function forwards its parameter to a specialized
// version of the S type.
template <typename T> void print_type_and_value(T&& t)
{
   S<T&&>::print(std::forward<T>(t));
}

// This function returns the constant string "fourth".
const string fourth() { return string("fourth"); }

int main()
{
   // The following call resolves to:
   // print_type_and_value<string&>(string& && t)
   // Which collapses to:
   // print_type_and_value<string&>(string& t)
   string s1("first");
   print_type_and_value(s1);

   // The following call resolves to:
   // print_type_and_value<const string&>(const string& && t)
   // Which collapses to:
   // print_type_and_value<const string&>(const string& t)
   const string s2("second");
   print_type_and_value(s2);

   // The following call resolves to:
   // print_type_and_value<string&&>(string&& t)
   print_type_and_value(string("third"));

   // The following call resolves to:
   // print_type_and_value<const string&&>(const string&& t)
   print_type_and_value(fourth());
}

## result
print<T&>: first
print<const T&>: second
print<T&&>: third
print<const T&&>: fourth
```
- 차례대로 lvalue, const lvalue, rvalue, const rvalue 인자값으로 function template 을 호출하면 각각 Reference 가 붙은 상태로 전달됨
- 전달 과정에 `&&` 는 붕괴(collapses)됨
![img.png](12_reference/rvalue_reference_collapse.png)

### rvalue reference summary
- rvalue 참조는 rvalue와 lvalue를 구별
- 애플리케이션의 성능을 향상시키기 위해 불필요한 메모리 할당 및 복사 작업이 필요하지 않도록 할 수 있음
- 또한 임의의 인수를 허용하는 함수를 작성할 수 있음 
- 해당 함수는 다른 함수가 직접 호출된 것처럼 다른 함수로 전달할 수 있음

## Reference-Type Function Arguments
- 보통은 큰 개체보다 참조를 함수에 전달하는 것이 더 효율적
```cpp
// reference_type_function_arguments.cpp
#include <iostream>

struct Date
{
    short Month;
    short Day;
    short Year;
};

// Create a date of the form DDDYYYY (day of year, year)
// from a Date.
long DateOfYear( Date& date )
{
    static int cDaysInMonth[] = {
        31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31
    };
    long dateOfYear = 0;

    // Add in days for months already elapsed.
    for ( int i = 0; i < date.Month - 1; ++i )
        dateOfYear += cDaysInMonth[i];

    // Add in days for this month.
    dateOfYear += date.Day;

    // Check for leap year.
    if ( date.Month > 2 &&
        (( date.Year % 100 != 0 || date.Year % 400 == 0 ) &&
        date.Year % 4 == 0 ))
        dateOfYear++;

    // Add in year.
    dateOfYear *= 10000;
    dateOfYear += date.Year;

    return dateOfYear;
}

int main()
{
    Date date{ 8, 27, 2018 };
    long dateOfYear = DateOfYear(date);
    std::cout << dateOfYear << std::endl;
}
```

## Reference-Type Function Returns
- 참조 형식을 반환하도록 함수를 선언할 수 있습니다. 이렇게 선언하는 데에는 다음과 같은 두 가지 이유가 있음
  - 반환되는 정보가 충분히 큰 개체여서 복사본 대신 참조를 반환하는 것이 더 효율적
  - 함수의 형식이 l-value 이어야 함
  - 함수가 반환할 때 참조 개체는 범위를 벗어나지 않습니다.

```cpp
// refType_function_returns.cpp
// compile with: /EHsc

#include <iostream>
using namespace std;

class Point
{
    public:
        // Define "accessor" functions as
        //  reference types.
        unsigned& x();
        unsigned& y();
    private:
        // Note that these are declared at class scope:
        unsigned obj_x;
        unsigned obj_y;
};

unsigned& Point :: x()
{
    return obj_x;
}
unsigned& Point :: y()
{
    return obj_y;
}

int main()
{
    Point ThePoint;
    // Use x() and y() as l-values.
    ThePoint.x() = 7;
    ThePoint.y() = 9;
    
    // Use x() and y() as r-values.
    cout << "x = " << ThePoint.x() << "\n"
    << "y = " << ThePoint.y() << "\n";
}

## result
x = 7
y = 9
```

### 주의사항
```cpp
// C4172 means Don't do this!!!
Foo& GetFoo()
{
    Foo f;
    ...
    return f;
} // f is destroyed here
```
- `warning C4172: returning address of local variable or temporary` 경고 (함수가 반환할 때 참조 개체는 범위를 벗어나지 않습니다.)

## References to pointers
- 포인터에 대한 참조는 개체에 대한 참조와 거의 같은 방법으로 선언할 수 있음
- 포인터에 대한 참조는 일반 포인터처럼 사용되는 수정 가능한 값
- 아래 예시는 `Add1` 은 이중 포인터, `Add2` 는 포인터 참조를 사용했고 기능적으로 동일하지만 `Add2` 가 좀 더 간편한 방법
  - Add1은 이중 포인터를 사용하여 루트 노드의 주소를 직접 수정. 이는 포인터를 다룰 때 전통적인 C 스타일의 접근 방식.
  - Add2는 포인터에 대한 참조를 사용하여 더 간결하고 이해하기 쉬운 코드를 작성. C++에서 권장되는 보다 현대적인 접근 방식. 
```cpp
// references_to_pointers.cpp
// compile with: /EHsc

#include <iostream>
#include <string>

// C++ Standard Library namespace
using namespace std;

enum {
   sizeOfBuffer = 132
};

// Define a binary tree structure.
struct BTree {
   char  *szText;
   BTree *Left;
   BTree *Right;
};

// Define a pointer to the root of the tree.
BTree *btRoot = 0;

int Add1( BTree **Root, char *szToAdd );
int Add2( BTree*& Root, char *szToAdd );
void PrintTree( BTree* btRoot );

int main( int argc, char *argv[] ) {
   // Usage message
   if( argc < 2 ) {
      cerr << "Usage: " << argv[0] << " [1 | 2]" << "\n";
      cerr << "\nwhere:\n";
      cerr << "1 uses double indirection\n";
      cerr << "2 uses a reference to a pointer.\n";
      cerr << "\nInput is from stdin. Use ^Z to terminate input.\n";
      return 1;
   }

   char *szBuf = new char[sizeOfBuffer];
   if (szBuf == NULL) {
      cerr << "Out of memory!\n";
      return -1;
   }

   // Read a text file from the standard input device and
   //  build a binary tree.
   while( !cin.eof() )
   {
      cin.get( szBuf, sizeOfBuffer, '\n' );
      cin.get();

      if ( strlen( szBuf ) ) {
         switch ( *argv[1] ) {
            // Method 1: Use double indirection.
            case '1':
               Add1( &btRoot, szBuf );
               break;
            // Method 2: Use reference to a pointer.
            case '2':
               Add2( btRoot, szBuf );
               break;
            default:
               cerr << "Illegal value '"
                  << *argv[1]
                  << "' supplied for add method.\n"
                     << "Choose 1 or 2.\n";
               return -1;
         }
      }
   }
   // Display the sorted list.
   PrintTree( btRoot );
}

// PrintTree: Display the binary tree in order.
void PrintTree( BTree* MybtRoot ) {
   // Traverse the left branch of the tree recursively.
   if ( MybtRoot->Left )
      PrintTree( MybtRoot->Left );

   // Print the current node.
   cout << MybtRoot->szText << "\n";

   // Traverse the right branch of the tree recursively.
   if ( MybtRoot->Right )
      PrintTree( MybtRoot->Right );
}

// Add1: Add a node to the binary tree.
//       Uses double indirection.
int Add1( BTree **Root, char *szToAdd ) {
   if ( (*Root) == 0 ) {
      (*Root) = new BTree;
      (*Root)->Left = 0;
      (*Root)->Right = 0;
      (*Root)->szText = new char[strlen( szToAdd ) + 1];
      strcpy_s((*Root)->szText, (strlen( szToAdd ) + 1), szToAdd );
      return 1;
   }
   else {
      if ( strcmp( (*Root)->szText, szToAdd ) > 0 )
         return Add1( &((*Root)->Left), szToAdd );
      else
         return Add1( &((*Root)->Right), szToAdd );
   }
}

// Add2: Add a node to the binary tree.
//       Uses reference to pointer
int Add2( BTree*& Root, char *szToAdd ) {
   if ( Root == 0 ) {
      Root = new BTree;
      Root->Left = 0;
      Root->Right = 0;
      Root->szText = new char[strlen( szToAdd ) + 1];
      strcpy_s( Root->szText, (strlen( szToAdd ) + 1), szToAdd );
      return 1;
   }
   else {
      if ( strcmp( Root->szText, szToAdd ) > 0 )
         return Add2( Root->Left, szToAdd );
      else
         return Add2( Root->Right, szToAdd );
   }
}
```
