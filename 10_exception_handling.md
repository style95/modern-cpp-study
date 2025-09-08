
## Exception Handling

### 예외의 종류
The Microsoft C++ compiler (MSVC) 기준

- C++ exception handling
  - 대부분 C++에서 사용하는 방식
  - type-safe하고 스택에서 해체될 때 소멸자가 호출됨
- Structured exception handling 
  - Microsoft 전용 예외처리 방식
  - MS에서도 권장하지 않음
- MFC exceptions
  - MFC라는 윈도우용 GUI 라이브러리를 위한 예외 처리

### Modern C++ best practices
- 에러 종류
  - Logic errors that are caused by programming mistakes
  - Runtime errors that are beyond the control of programmer
- Modern C++에서 예외를 사용하는 이유
  - 예외는 코드를 호출하여 오류 조건을 인식하고 처리하도록 강제합니다. 처리되지 않은 예외는 프로그램 실행을 중지합니다.
  - 예외는 오류를 처리할 수 있는 호출 스택의 지점으로 이동합니다. 중간 함수는 예외가 전파되도록 할 수 있으며 다른 레이어와 조정할 필요는 없습니다.
  - 예외 스택 해제 메커니즘은 잘 정의된 규칙에 따라 예외가 throw된 후 범위의 모든 객체들을 삭제합니다.
  - 예외를 사용하면 오류를 감지하는 코드와 오류를 처리하는 코드들을 명확하게 구분할 수 있습니다.


```cpp
#include <stdexcept>
#include <limits>
#include <iostream>

using namespace std;

void MyFunc(int c)
{
    if (c > numeric_limits< char> ::max())
        throw invalid_argument("MyFunc argument too large.");
    //...
}

int main()
{
    try
    {
        MyFunc(256); //cause an exception to throw
    }

    catch (invalid_argument& e)
    {
        cerr << e.what() << endl;
        return -1;
    }
    //...
    return 0;
}
```

### Basic guidelines
- 절대로 발생해서는 안 되는 오류를 확인하려면 assertion을 사용하세요. 예외를 사용하여 발생할 수 있는 오류(예: 공용 함수의 매개변수에 대한 입력 유효성 검사 오류)를 확인하세요.
- 오류를 처리하는 코드가 하나 이상의 중간 함수 호출을 통해 오류를 감지하는 코드와 분리되는 경우 예외를 사용합니다. 오류를 처리하는 코드가 오류를 감지하는 코드와 밀접하게 결합되어 있는 경우 성능이 중요한 루프에서 대신 오류 코드를 사용할지 여부를 고려하세요.
- 예외를 발생시키거나 전파할 수 있는 모든 함수에 대해 세 가지 예외 보장 중 하나를 제공하십시오
  - the strong guarantee, the basic guarantee, the nothrow (noexcept) guarantee
  - How to: Design for exception safety 참고
- 값으로 예외를 던지고 참조로 잡아냅니다. Handling 할 수 없는 것을 catch 하지 마세요.
- C++11에서 더 이상 사용되지 않는 예외 사양을 사용하지 마세요.
  - Exception specifications and noexcept 참고
- 적용할 때 표준 라이브러리 예외 유형을 사용하십시오. [exception 클래스](https://learn.microsoft.com/en-us/cpp/standard-library/exception-class?view=msvc-170) 계층 구조 에서 사용자 정의 예외 유형을 파생시킵니다.
- 소멸자나 메모리 할당 해제 함수에서 예외가 이스케이프되는 것을 허용하지 마세요.

### Exceptions and performance
- 예외가 발생하지 않으면 성능적으로 가장 좋음
- 예외 처리에 필요한 스택 순회 및 해제 비용은 함수 호출 비용과 비슷함
- 대부분의 경우 성능 및 메모리 공간 비용은 중요하지 않음
- 다만 메모리가 제한된 상황에서는 문제가 발생할 여지가 있음
- 잘 설계된 예외 정책은 정확성 증가, 유지 관리 측면에서 성능 이외의 이점이 있음


### Exceptions vs Assertions

- Exceptions와 Assertions은 런타임 오류를 감지하는 별개의 메커니즘.
- 절대로 true가 되어서는 안되는 개발 중에 조건을 테스트하려면 `assert` 문을 사용하십시오.
- 코드가 수정되어야하는 곳에 Assertion을 사용합니다.
- 이는 복구할 수 없음을 뜻하므로 Exception을 사용하여 런타임에 복구하지 않아도 됨을 뜻합니다.

### Exception specifications and `noexcept`
- exception specifications는 문제가 있는 것으로 간주되어 C++11 스탠다드에서 Deprecated 되었습니다.
- `throw()`를 제외한 `throw`를 사용하는 것은 권장되지 않으며 C++11 부터 `throw()` 대신 `noexcept`를 사용합니다.  
- 예외를 방출하지 않는 함수는 `noexcept`를 선언
```cpp
int f(int x) throw();  // f는 예외를 던지지 않음 : C++98 방식
int f(int x) noexcept; // f는 예외를 던지지 않음 : C++11 방식
```

## How to: Design for exception safety

### 1. 리소스 클래스를 단순화하기 위해서 shared_ptr를 사용

```cpp
// old-style new/delete version
class NDResourceClass {
private:
    int*   m_p;
    float* m_q;
public:
    NDResourceClass() : m_p(0), m_q(0) {
        m_p = new int;
        m_q = new float;
    }

    ~NDResourceClass() {
        delete m_p;
        delete m_q;
    }
    // Potential leak!
    // 생성자가 예외 처리시 생략된다면 destructor가 실행되지 않을 수 있음
};

// shared_ptr version
#include <memory>

using namespace std;

class SPResourceClass {
private:
    shared_ptr<int> m_p;
    shared_ptr<float> m_q;
public:
    SPResourceClass() : m_p(new int), m_q(new float) { }
    // destructor가 암시적으로 정의 되었기 때문에 포인터는 leak 위험 없이 해제됨
};

// A more powerful case for shared_ptr

class Shape {
    // ...
};

class Circle : public Shape {
    // ...
};

class Triangle : public Shape {
    // ...
};

class SPShapeResourceClass {
private:
    shared_ptr<Shape> m_p;
    shared_ptr<Shape> m_q;
public:
    SPShapeResourceClass() : m_p(new Circle), m_q(new Triangle) { }
};
```

### 2. 리소스 관리를 위한 RAII(Resource Acquisition Is Initialization)

- GC가 없는 C++에서 많이 사용하는 패턴
- 생성자/소멸자의 기능을 사용해서 자원을 할당/해제하는 기법 

#### 예제

- file을 fopen 시 반드시 fclose 해야함
- fclose 전에 예외가 발생하면 fclose가 실행되지 않으면서 Memory Leak 위험이 있음
```cpp
std::FILE* file = std::fopen("./test.txt", "w+");
void* buffer = std::malloc(4); // if 예외 발생
if (buffer == nullptr)
    return -1;
std::fclose(file);  // then 실행되지 않음
```

- RAII 패턴을 활용해서 리소스 획득/해제를 Class로 구현
```cpp
class File final
{
public:
    File(const std::string& path)
    {
        file_ = std::fopen(path.c_str(), "w+");
    }
    ~File()
    {
        std::fclose(file_);
    }

private:
    std::FILE* file_ = nullptr;
};
```

- 만약 예외가 발생해도 소멸자에서 file의 메모리를 해제하기 때문에 Memory Leak에 안전함
```cpp
File f("./test.txt");  // 2. 소멸자에서 file의 메모리를 해제
void* buffer = std::malloc(4); // 1. if 예외 발생
if (buffer == nullptr)
    return -1;
```

### 3. The three exception guarantees

1. No-fail guarantee
- 함수가 no-fail(no-throw)인 경우 가장 강력한 guarantee을 제공합니다.
- 함수가 예외를 발생시키지 않거나 예외가 전파되는 것을 허용하지 않음

강력한 guarantee를 제공하는 대신 3가지 조건이 필요합니다.  
 
**a. 함수내의 함수가 모두 no-fail 이어야 한다.**

```cpp
int noFailFunction(int a) noexcept;
{
    innerNoFailFunction(); // 실패하지 않는 함수
    return a;
}
```

**b. 던져진 모든 예외는 함수에 끝나기 전에 처리되어야 한다.**
```cpp
int noFailFunction(int a) noexcept;
{
   try {
      throw SomeException();
   }
   catch(SomeException e) {
      // handling  
   }
    return a;
}
```

**c. 발생할 수 있는 모든 예외를 catch하고 처리해야한다.**
```cpp
int noFailFunction(int a) noexcept;
{
   try {
      throw innerFailFunction(); // 예외를 발생시키는 함수
   }
   catch(SomeException e) {
      // handling  
   }
    return a;
}
```


2. Strong guarantee
- 스마트 포인터를 사용해서 leak을 방지
- 내부적으로 t2에 값을 할당해서 처리하므로 t의 상태가 변하지 않음(no side effect) 
```cpp
void doSomething(T &t)
{
   std::unique_ptr<X> x(new X()) ;     
   X *px = x.get() ;               // 2. leak이 발생하지 않음      

   T t2(t) ;                       // 3. t의 상태가 변하지 않음    
   t2.list.push_back(px) ;           
   x.release() ;                       
   t2.integer += 1 ;                   
   t2.doSomethingThatCanThrow() ;  // 1. if 예외 발생
  
   t.swap(t2) ;                    
} 
```

3. Basic guarantee
- 스마트 포인터를 사용해서 leak을 방지
```cpp
void doSomething(T &t)
{
   t.integer += 1 ;                // 3. t의 상태가 변화(side effect)
   std::unique_ptr<X> x(new X()) ; // 2. leak이 발생하지 않음   
   X *px = x.get() ;                 
   t.list.push_back(px) ;          // 3. t의 상태가 변화(side effect)
   x.release() ;                     
   t.doSomethingThatCanThrow() ;  // 1. if 예외 발생
}
```

4. No grantee

- 3,4 line에서 예외가 발생하면 new에 의한 leak이 발생합니다. 
```cpp
void doSomething(T &t)
{
   t.integer += 1 ;                  
   X *x = new X() ;              // 2. then leak 발생!
   t.list.push_back(x) ;              
   t.doSomethingThatCanThrow() ; // 1. if 예외 발생
}
```

### 3. Exception-safe classes
- 클래스 생성/소멸시 부분적인 생성/소멸을 방지해서 예외 안정성을 보장해야합니다.
- 클래스의 생성자가 완료되기 전에 예외가 발생하면 객체는 생성되지 않으며 소멸자는 호출되지 않습니다
- 생성자의 변수들은 스마트 포인터로 관리해서 생성자에서 예외가 발생해도 변수들이 해제될 수 있도록 합니다.
- 표준 라이브러리 클래스들은 Exception-safe classes을 제공합니다.
- Class를 직접 설계할 때 Exception-safe 제공을 위해서 다음 지침들을 따라야합니다
  - 리소스 관리시 스마트 포인터나 RAII 타입의 참조를 사용해야합니다.
  - 부모 클래스의 생성자에서 발생한 예외는 자식 클래스에서 꼭 try block으로 처리되어야합니다.
  - 생성자에서 초기화시 실패가 허용된다면 스마트 포인터를 사용해야합니다.
  - 소멸자에서는 예외가 발생하면 안됩니다.


## How to: Interface between exceptional and non-exceptional code
- 일관적으로 예외 처리를 구성하는 방법, Exception Boundaries의 에러코드를 예외로 변환하는 방법
- Exception Boundaries: 예외를 사용하지 않는 코드(non-exceptional code)를 인터페이스화한 인터페이스 

### 1. Call non-exceptional functions from C++
- non-exceptional 함수를 호출할 때 오류를 감지한 다음 예외를 발생시킬 수 있는 함수로 감싸라
- 예외가 발생하면 모든 리소스들이 올바르게 해제되도록 한다
  - 스마트 포인터, RAII
- 아래 예제의 `CreateFile` 함수는 예외를 발생시키지 않지만(non-exceptional code) `GetLastError`를 통해서 에러 코드를 세팅한다.
```cpp
// compile with: /EHsc
#include <Windows.h>
#include <stdlib.h>
#include <vector>
#include <iostream>
#include <string>
#include <limits>
#include <stdexcept>

using namespace std;

string FormatErrorMessage(DWORD error, const string& msg)
{
    static const int BUFFERLENGTH = 1024;
    vector<char> buf(BUFFERLENGTH);
    FormatMessageA(FORMAT_MESSAGE_FROM_SYSTEM, 0, error, 0, buf.data(),
        BUFFERLENGTH - 1, 0);
    return string(buf.data()) + "   ("  + msg  + ")";
}

class Win32Exception : public runtime_error
{
private:
    DWORD m_error;
public:
    Win32Exception(DWORD error, const string& msg)
        : runtime_error(FormatErrorMessage(error, msg)), m_error(error) { }

    DWORD GetErrorCode() const { return m_error; }
};

// 2. 에러를 탐지하고 예외를 발생 시키는 함수
void ThrowLastErrorIf(bool expression, const string& msg)
{
    if (expression) {
        throw Win32Exception(GetLastError(), msg);
    }
}

// 3. RAII로 설계하여 모든 리소스가 올바르게 해제시키는 클래스
class File
{
private:
    HANDLE m_handle;

    // Declared but not defined, to avoid double closing.
    File& operator=(const File&);
    File(const File&);
public:
    explicit File(const string& filename)
    {
        m_handle = CreateFileA(filename.c_str(), GENERIC_READ, FILE_SHARE_READ,
            nullptr, OPEN_EXISTING, FILE_ATTRIBUTE_READONLY, nullptr);
        ThrowLastErrorIf(m_handle == INVALID_HANDLE_VALUE,
            "CreateFile call failed on file named " + filename); // 2. 에러를 탐지하고 예외를 발생 시키는 함수
    }

    ~File() { CloseHandle(m_handle); } // 3. 소멸자에서 자원을 초기화

    HANDLE GetHandle() { return m_handle; }
};

size_t GetFileSizeSafe(const string& filename)
{
    File fobj(filename);
    LARGE_INTEGER filesize;

    BOOL result = GetFileSizeEx(fobj.GetHandle(), &filesize);
    ThrowLastErrorIf(result == FALSE, "GetFileSizeEx failed: " + filename);

    if (filesize.QuadPart < (numeric_limits<size_t>::max)()) {
        return filesize.QuadPart;
    } else {
        throw;
    }
}

vector<char> ReadFileVector(const string& filename)
{
    File fobj(filename);
    size_t filesize = GetFileSizeSafe(filename);
    DWORD bytesRead = 0;

    vector<char> readbuffer(filesize);

    BOOL result = ReadFile(fobj.GetHandle(), readbuffer.data(), readbuffer.size(),
        &bytesRead, nullptr);
    ThrowLastErrorIf(result == FALSE, "ReadFile failed: " + filename);

    cout << filename << " file size: " << filesize << ", bytesRead: "
        << bytesRead << endl;

    return readbuffer;
}

bool IsFileDiff(const string& filename1, const string& filename2)
{
    return ReadFileVector(filename1) != ReadFileVector(filename2);
}

#include <iomanip>

int main ( int argc, char* argv[] )
{
    string filename1("file1.txt");
    string filename2("file2.txt");

    try
    {
        if(argc > 2) {
            filename1 = argv[1];
            filename2 = argv[2];
        }

        cout << "Using file names " << filename1 << " and " << filename2 << endl;

        if (IsFileDiff(filename1, filename2)) { // 1. non-exceptional 함수를 실행
            cout << "+++ Files are different." << endl;
        } else {
            cout<< "=== Files match." << endl;
        }
    }
    catch(const Win32Exception& e)
    {
        ios state(nullptr);
        state.copyfmt(cout);
        cout << e.what() << endl;
        cout << "Error code: 0x" << hex << uppercase << setw(8) << setfill('0')
            << e.GetErrorCode() << endl;
        cout.copyfmt(state); // restore previous formatting
    }
}
```

### 2. Call exceptional code from non-exceptional code
- `DiffFiles2`는 non-exceptional code이므로 내부에서 호출된 예외 코드가 함수 밖으로 전파되면 안된다.
- 예외(`Win32Exception`, `std::exception`)를 코드로 변경할 때 여러 함수(`DiffFiles2`와 같은 non-exceptional code)가 catch block을 중복해서 사용하는 잠재적인 문제가 있음.
```cpp
BOOL DiffFiles2(const string& file1, const string& file2)
{
    try
    {
        File f1(file1);
        File f2(file2);
        if (IsTextFileDiff(f1, f2))
        {
            SetLastError(MY_APPLICATION_ERROR_FILE_MISMATCH);
            return FALSE;
        }
        return TRUE;
    }
    catch(Win32Exception& e)
    {
        SetLastError(e.GetErrorCode());
    }
    catch(std::exception& e)
    {
        SetLastError(MY_APPLICATION_GENERAL_ERROR);
    }
    return FALSE;
}
```

- 아래 처럼 예외처리를 하는 유틸 함수를 만들어서 사용
```cpp
template<typename Func>
bool Win32ExceptionBoundary(Func&& f)
{
    try
    {
        return f();
    }
    catch(Win32Exception& e)
    {
        SetLastError(e.GetErrorCode());
    }
    catch(const std::exception& e)
    {
        SetLastError(MY_APPLICATION_GENERAL_ERROR);
    }
    return false;
}

bool DiffFiles3(const string& file1, const string& file2)
{
    return Win32ExceptionBoundary([&]() -> bool
    {
        File f1(file1);
        File f2(file2);
        if (IsTextFileDiff(f1, f2))
        {
            SetLastError(MY_APPLICATION_ERROR_FILE_MISMATCH);
            return false;
        }
        return true;
    });
}
```

### 3. Call exceptional code through non-exceptional code from exceptional code
- **Not recommended!**
- 비 예외 코드인 `CreateFileA`에서 예외를 던지면 호출자에서 인식하기 어렵기 때문 
```cpp
class File
{
private:
    HANDLE m_handle;

    // Declared but not defined, to avoid double closing.
    File& operator=(const File&);
    File(const File&);
public:
    explicit File(const string& filename)
    {
        m_handle = CreateFileA(filename.c_str(), GENERIC_READ, FILE_SHARE_READ,
            nullptr, OPEN_EXISTING, FILE_ATTRIBUTE_READONLY, nullptr);  // 비 예외 코드인 CreateFileA에서 예외를 던지면안된다
        ThrowLastErrorIf(m_handle == INVALID_HANDLE_VALUE,
            "CreateFile call failed on file named " + filename);
    }

    ~File() { CloseHandle(m_handle); }

    HANDLE GetHandle() { return m_handle; }
};
```

## try, throw, and catch Statements (C++)

- C++은 모든 타입을 throw 할 수 있지만 `std::exception`의 파생 클래스를 사용하는 것을 추천.

### Example
```cpp
MyData md;
try {
   // Code that could throw an exception
   md = GetNetworkResource();
}
catch (const networkIOException& e) {
   // Code that executes when an exception of type
   // networkIOException is thrown in the try block
   // ...
   // Log error message in the exception object
   cerr << e.what();
}
catch (const myDataFormatException& e) {
   // Code that handles another exception type
   // ...
   cerr << e.what();
}

// The following syntax shows a throw expression
MyData GetNetworkResource()
{
   // ...
   if (IOSuccess == false)
      throw networkIOException("Unable to connect");
   // ...
   if (readError)
      throw myDataFormatException("Format error");
   // ...
}
```

### Remarks
- `catch(...)`은 모든 타입의 예외를 받을 수 있음
- `throw`를 단독으로 사용하면 현재 처리 중인 예외를 다시 던짐
```cpp
try {
   throw CSomeOtherException();
}
catch(...) {
   // Catch all exceptions - dangerous!!!
   // Respond (perhaps only partially) to the exception, then
   // re-throw to pass the exception to some other handler
   // ...
   throw; // CSomeOtherException를 다시 던짐
}
```

## How Catch Blocks are Evaluated (C++)

### 1. Catch handlers에 의해서 잡히는 타입들
- A handler that can accept any type (using the ellipsis syntax).
- A handler that accepts the same type as the exception object; because it is a copy, const and volatile modifiers are ignored.
- A handler that accepts a reference to the same type as the exception object.
- A handler that accepts a reference to a const or volatile form of the same type as the exception object.
- A handler that accepts a base class of the same type as the exception object; since it is a copy, const and volatile modifiers are ignored. The catch handler for a base class must not precede the catch handler for the derived class.
- A handler that accepts a reference to a base class of the same type as the exception object.
- A handler that accepts a reference to a const or volatile form of a base class of the same type as the exception object.
- A handler that accepts a pointer to which a thrown pointer object can be converted via standard pointer conversion rules.


### 2. Catch handler의 순서는 중요!
```cpp
// ...
try
{
    // ...
}
catch( ... )
{
    // catch(...)은 모든 예외를 처리함
}
// Error: 아래 핸들러들은 평가되지 않음
catch( const char * str )
{
    cout << "Caught exception: " << str << endl;
}
catch( CExcptClass E )
{
    // Handle CExcptClass exception here.
}
```

## Exceptions and Stack Unwinding in C++


```cpp
#include <string>
#include <iostream>
using namespace std;

class MyException{};
class Dummy
{
    public:
    Dummy(string s) : MyName(s) { PrintMsg("Created Dummy:"); }
    Dummy(const Dummy& other) : MyName(other.MyName){ PrintMsg("Copy created Dummy:"); }
    ~Dummy(){ PrintMsg("Destroyed Dummy:"); }
    void PrintMsg(string s) { cout << s  << MyName <<  endl; }
    string MyName;
    int level;
};

void C(Dummy d, int i)
{
    cout << "Entering FunctionC" << endl;
    d.MyName = " C";
    throw MyException();

    cout << "Exiting FunctionC" << endl;
}

void B(Dummy d, int i)
{
    cout << "Entering FunctionB" << endl;
    d.MyName = "B";
    C(d, i + 1);
    cout << "Exiting FunctionB" << endl;
}

void A(Dummy d, int i)
{
    cout << "Entering FunctionA" << endl;
    d.MyName = " A" ;
  //  Dummy* pd = new Dummy("new Dummy"); //Not exception safe!!! RAII 설계가 중요한 이유
    B(d, i + 1);
 //   delete pd;
    cout << "Exiting FunctionA" << endl;
}

int main()
{
    cout << "Entering main" << endl;
    try
    {
        Dummy d(" M");
        A(d,1);
    }
    catch (MyException& e)
    {
        cout << "Caught an exception of type: " << typeid(e).name() << endl;
    }

    cout << "Exiting main." << endl;
    char c;
    cin >> c;
}


```
<details>
<summary>정답</summary>

```cpp
/* Output:
    Entering main
    Created Dummy: M
    Copy created Dummy: M
    Entering FunctionA
    Copy created Dummy: A
    Entering FunctionB
    Copy created Dummy: B
    Entering FunctionC
    Destroyed Dummy: C
    Destroyed Dummy: B
    Destroyed Dummy: A
    Destroyed Dummy: M
    Caught an exception of type: class MyException
    Exiting main.
*/
```

</details>

## noexcept
- noexcept
  - https://stormpy.tistory.com/156
  - https://blog.naver.com/zooin823/221394702240
- 예외를 방출하지 않을 함수는 noexcept로 선언하라.
  - https://lakanto.tistory.com/35

## Unhandled C++ exceptions

- catch되지 않는 예외가 존재하면 미리 정의된 terminate 런타임 함수가 호출됨

```cpp
#include <iostream>
using namespace std;
void term_func() {
   cout << "term_func was called by terminate." << endl;
   exit( -1 );
}
int main() {
   try
   {
      set_terminate( term_func ); // Unhandled exception 발생시 호출되는 함수를 정의
      throw "Out of memory!"; // No catch handler for this exception
   }
   catch( int )
   {
      cout << "Integer exception raised." << endl;
   }
   return 0;
}
```

- output
```shell
term_func was called by terminate.
```

## [SKIP] Mixing C (structured) and C++ exceptions
C code와 연계한 예외처리 기법이므로 스킵합니다.

## [SKIP] Structured Exception Handling (C/C++)
Microsoft extension 기능이므로 스킵합니다.

## [SKIP] Transporting exceptions between threads
스레드간 예외 전송을 하는 Microsoft 기능이므로 스킵합니다. 