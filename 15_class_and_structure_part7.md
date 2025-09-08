## 목차
- 중첩 클래스 선언
- 익명 클래스 형식
- 멤버에 대한 포인터 _skip_
- this 포인터



## 중첩 클래스 선언

클래스는 다른 클래스의 범위 내에서 선언될 수 있습니다. 이러한 클래스를 "중첩 클래스"라고 합니다.
클래스는 바깥쪽 클래스의 범위 내에 있는 것으로 간주되며 해당 범위 내에서 사용할 수 있습니다. 

```c++
// nested_class_declarations.cpp
class BufferedIO
{
public:
   enum IOError { None, Access, General };

   // Declare nested class BufferedInput.
   class BufferedInput
   {
   public:
      int read();
      int good()
      {
         return _inputerror == None;
      }
   private:
       IOError _inputerror;
   };

   // Declare nested class BufferedOutput.
   class BufferedOutput
   {
      // Member list
   };
};

int main()
{
}
```

- BufferedIO::BufferedInput 및 BufferedIO::BufferedOutput은 BufferedIO 내에 선언됩니다.
- 이러한 클래스 이름은 BufferedIO 클래스의 범위 외부에서 표시되지 않습니다.
- IOError enumeration 은 중첩된 클래스 내에서 직접 접근할 수 있습니다.



중첩 클래스 (nested class declaration)의 범위 표시(scope visibility)에 대한 예외는 형식 이름이 정방향 선언(forward declaration)과 함께 선언된 경우입니다. 

```c++
// nested_class_declarations_2.cpp
class C
{
public:
    typedef class U u_t; // class U visible outside class C scope
    typedef class V {} v_t; // class V not visible outside class C
};

int main()
{
    // okay, forward declaration used above so file scope is used
    U* pu;

    // error, type name only exists in class C scope
    u_t* pu2; // C2065

    // error, class defined above so class C scope
    V* pv; // C2065

    // okay, fully qualified name
    C::V* pv2;
}
```


### 중첩 클래스에 대한 액세스 권한

클래스가 다른 클래스 안에 중첩되면 중첩된 클래스의 멤버 함수에 대해 특별한 액세스 권한이 부여되지 않습니다. 
마찬가지로 바깥쪽 클래스의 멤버 함수는 중첩된 클래스의 멤버에 대해 특별한 액세스 권한이 없습니다.

### 중첩 클래스의 멤버 함수

중첩 클래스에서 선언된 멤버 함수는 파일 범위에서 정의될 수 있습니다.
위의 예제를 다음과 같이 작성할 수 있습니다.

```c++
// member_functions_in_nested_classes.cpp
class BufferedIO
{
public:
    enum IOError { None, Access, General };
    class BufferedInput
    {
    public:
        int read(); // Declare but do not define member
        int good(); //  functions read and good.
    private:
        IOError _inputerror;
    };

    class BufferedOutput
    {
        // Member list.
    };
};
// Define member functions read and good in
//  file scope.
int BufferedIO::BufferedInput::read()
{
   return(1);
}

int BufferedIO::BufferedInput::good()
{
    return _inputerror == None;
}
int main()
{
}
```

다음 선언은 "BufferedIO 클래스 범위에 있는 BufferedInput 클래스의 read 멤버 함수"를 의미합니다. 

```c++
BufferedIO::BufferedInput::read()
```

### 중첩 클래스의 Friend 함수

중첩 클래스에 선언된 friend 함수는 바깥쪽 클래스가 아닌 중첩 클래스 범위에 있다고 간주됩니다. 


```c++
// friend_functions_and_nested_classes.cpp

#include <string.h>

enum
{
    sizeOfMessage = 255
};

char *rgszMessage[sizeOfMessage];

class BufferedIO
{
public:
    class BufferedInput
    {
    public:
        friend int GetExtendedErrorStatus();
        static char *message;
        static int  messageSize;
        int iMsgNo;
   };
};

char *BufferedIO::BufferedInput::message;
int BufferedIO::BufferedInput::messageSize;

int GetExtendedErrorStatus()
{
    int iMsgNo = 1; // assign arbitrary value as message number

    strcpy_s( BufferedIO::BufferedInput::message,
              BufferedIO::BufferedInput::messageSize,
              rgszMessage[iMsgNo] );

    return iMsgNo;
}

int main()
{
}
```

## 익명 클래스 형식

클래스는 익명일 수 있습니다. 즉, 식별자 없이 선언할 수 있습니다. 
이 기능은 다음과 같이 클래스 이름을 `typedef` 로 바꿀 때 유용합니다.

```c++
typedef struct
{
    unsigned x;
    unsigned y;
} POINT;
```

다음과 같이 클래스 멤버를 참조하여 별도의 클래스에 포함되지 않은 것처럼 나타내려는 경우에도 익명 클래스가 유용합니다.

```c++
struct PTValue
{
    POINT ptLoc;
    union
    {
        int  iValue;
        long lValue;
    };
};

PTValue ptv;
```

앞의 코드 iValue 에서는 다음과 같이 개체 멤버 선택 연산자(.)를 사용하여 액세스할 수 있습니다.

```c++
int i = ptv.iValue;
```

익명 클래스에는 특정 제한이 적용됩니다

- 생성자나 소멸자를 가질 수 없습니다.
- 함수에 인수로 전달할 수 없습니다(줄임표를 사용하여 형식 검사 해제하지 않는 한).
- 함수에서 반환 값으로 반환될 수 없습니다.

## this 포인터

### 구문

this 포인터는 class, struct 또는 union 타입의 비정적 멤버 함수 내에서만 액세스할 수 있는 포인터입니다.
멤버 함수가 호출되는 개체를 가리킵니다. 정적 멤버 함수에는 포인터가 this 없습니다.

```c++
this
this->member-identifier
```

### 설명

비정적 멤버 함수가 개체에 대해 호출되면 컴파일러는 개체의 주소를 숨겨진 인수로 함수에 전달합니다. 

예를 들어, 다음 함수 호출은
```c++
myDate.setMonth( 3 );
```
아래와 같이 해석됩니다.
```c++
setMonth( &myDate, 3 );
```

개체의 주소는 멤버 함수 내에서 this 포인터로 사용할 수 있습니다. 
대부분의 this 포인터 사용은 암시적입니다. 

멤버 class를 참조할 때 명시적 this 을 사용하는 것은 불필요하지만 허용됩니다. 

예시:

```c++
void Date::setMonth( int mn )
{
   month = mn;            // These three statements
   this->month = mn;      // are equivalent
   (*this).month = mn;
}
```

멤버 함수에서 현재 개체를 반환하기 위해 *this 식이 주로 사용됩니다.

```c++
return *this;
```

또한 포인터 this 를 사용하여 자체 참조를 방지합니다.

```c++
if (&Object != this) {
// do not execute in cases of self-reference
```
