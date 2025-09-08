## 목차
- 상속
  - 명시적 재정의 (C++) _(Microsoft 전용으로 생략)_
  - 추상 클래스(C++)
  - virtual
  - Inheritance keywords _(Microsoft 전용으로 생략)_
  - \__super _(Microsoft 전용으로 생략)_
  - \__interface _(Microsoft 전용으로 생략)_
- 특수 멤버 함수 (Special member functions)
- 정적 멤버 (Static Members)
- 사용자 정의 형식 변환 (User-Defined Type Conversions)
- 변경할 수 있는 데이터 멤버

## 상속 : 추상 클래스(Abstract class)

추상 클래스는 보다 구체적인 클래스가 파생될 수 있는 일반적인 개념의 표현 역할을 합니다.
추상 클래스 타입으로는 객체(Object)를 만들 수 없습니다. 그러나 추상 클래스 유형에 대해 포인터와 참조를 사용할 수 있습니다.

하나 이상의 순수 가상 멤버 함수(virtual member function)를 선언하여 추상 클래스를 만들 수 있습니다. 
_pure_ specifier(= 0) 구문을 사용하여 선언된 가상 함수입니다. 

추상 클래스(Abstract class)에서 파생된 클래스는 순수 가상 함수를 구현해야 합니다. 이렇게 하지 않으면 파생된 클래스도 추상 클래스가 됩니다.

> PrintBalance가 순수 지정자(= 0)를 사용하여 선언됨


```c++
// deriv_AbstractClasses.cpp
// compile with: /LD
class Account {
public:
   Account( double d );   // Constructor.
   virtual double GetBalance();   // Obtain balance.
   virtual void PrintBalance() = 0;   // Pure virtual function.
private:
    double _balance;
};
```

### 추상 클래스에 대한 제한 사항

추상 클래스는 다음 용도로 사용할 수 없습니다.

- 변수 또는 멤버 데이터
- 인수 형식 (Argument types)
- 함수 반환 형식 (Function return types)
- 명시적 변환 형식 (Types of explicit conversions)


## 특수 멤버 함수 (Special member functions)

특수 멤버 함수는 특정 경우 컴파일러가 자동으로 생성하는 클래스(또는 구조체) 멤버 함수입니다.
(예: 기본 생성자, 소멸자, 복사 생성자 및 복사 할당 연산자, 이동 생성자 및 이동 할당 연산자)

클래스가 하나 이상의 특수 멤버 함수를 정의하지 않는 경우 컴파일러는 사용되는 함수를 암시적으로 선언하고 정의할 수 있습니다.
컴파일러에서 생성된 구현을 기본 특수 멤버 함수(default special member functions)라고 합니다. 컴파일러는 필요하지 않은 경우 함수를 생성하지 않습니다


**= default**

기본 특수 멤버 함수(default special member function)를 명시적으로 선언할 수 있습니다.

컴파일러가 만들어준 함수를 사용하겠다고 명시적으로 정의할 수 있습니다.

```c++
class Foo
{
public:
   ...
   Foo(const Foo& other) = default;
   Foo& operator=(const Foo& rhs) = default;
   ...
};
```


**= delete**

특수 멤버함수의 생성을 명시적으로 방지합니다.

```c++
class Foo
{
public:
   ...
   Foo(const Foo& other) = delete;
   Foo& operator=(const Foo& rhs) = delete;
   ...
};
```

## 상속 : virtual

virtual 키워드는 가상 함수(virtual function) 또는 가상 기본 클래스(virtual base class)를 선언(declares)합니다.

```c++
virtual [type-specifiers] member-function-declarator
virtual [access-specifier] base-class-name
```

## 정적 멤버

클래스에는 정적 멤버 데이터와 멤버 함수가 포함될 수 있습니다. 
데이터 멤버가 static으로 선언되면 클래스의 모든 객체에 대해 하나의 데이터 복사본만 유지됩니다.

데이터 멤버는 클래스 범위에서 선언되지만 정의는 파일 범위에서 수행됩니다. 이러한 정적 멤버에는 외부 연결이 있습니다.

```c++
// static_data_members.cpp
class BufferedOutput
{
public:
   // Return number of bytes written by any object of this class.
   short BytesWritten()
   {
      return bytecount;
   }

   // Reset the counter.
   static void ResetCount()
   {
      bytecount = 0;
   }

   // Static member declaration.
   static long bytecount;
};

// Define bytecount in file scope.
long BufferedOutput::bytecount;

int main()
{
}
```

앞의 코드에서 bytecount 멤버는 BufferedOutput 클래스에서 선언되었지만 클래스 선언 밖에서 정의되어야 합니다.


클래스 형식의 개체를 참조하지 않고 정적 데이터 멤버를 참조할 수 있습니다. 
BufferedOutput 개체를 사용하여 쓴 바이트 수는 다음과 같이 확인할 수 있습니다.

```c++
long nBytes = BufferedOutput::bytecount;
```

정적 멤버가 존재하기 위해 클래스 유형의 객체(Object)가 존재할 필요는 없습니다.
멤버 선택( . 및 -> ) 연산자를 사용하여 정적 멤버에 액세스할 수도 있습니다. 
아래 예에서 반환된 bytecount 값은 정적 개체의 값입니다.

```c++
BufferedOutput Console;

long nBytes = Console.bytecount;
```

위의 예제에서 객체(Console)에 대한 참조는 평가되지 않습니다. 반환된 값은 정적 개체 bytecount의 값입니다.

정적 데이터 멤버에는 클래스 멤버 액세스 규칙이 적용되므로 정적 데이터 멤버에 대한 비공개 접근은 클래스 멤버 함수 및 friends에 대해서만 허용됩니다.
정적 데이터 멤버는 액세스 제한에 관계없이 파일 범위(file scope)에서 정의되어야 합니다.


## 사용자 정의 형식 변환 (User-Defined Type Conversions)

변환은 명시적으로(프로그래머가 형식을 다른 형식으로 변환하기 위해 호출하는 경우 캐스트 또는 직접 초기화에서) 수행하거나 암시적으로(언어나 프로그램에서 프로그래머가 지정한 형식 이외의 다른 형식에 대해 호출하는 경우) 수행할 수 있습니다.

다음과 같은 경우에 암시적 변환이 시도됩니다.

- 함수에 제공된 인수의 타입이 일치하는 매개 변수의 형식과 다를때
- 함수에서 반환된 값의 타입이 함수 반환 형식과 다를때
- 이니셜라이저 식(initializer expression)의 형식이 초기화되는 객체의 타입과 다를때
- 조건 문, 루프 구문 또는 스위치를 제어하는 식의 결과 형식이 이러한 제어에 필요한 결과 타입이 아닐때
- 연산자에 제공된 피연산자의 형식이 일치하는 피연산자 매개 변수의 형식과 다를때. 기본 제공 연산자의 경우 양쪽 피연산자는 같은 형식이어야 하며 양쪽 피연산자를 나타낼 수 있는 공용 형식으로 변환됨.

### 변환 생성자

변환 생성자는 사용자 정의(user-defined) 또는 기본 제공 타입(built-in types)에서 사용자 정의 형식으로의 변환을 정의합니다

아래 예제는 기본 제공 타입인 `double` 타입에서 사용자 정의 타입인 `Money` 로 바꾸는 예제입니다.

```c++
#include <iostream>

class Money
{
public:
    Money() : amount{ 0.0 } {};
    Money(double _amount) : amount{ _amount } {};

    double amount;
};

void display_balance(const Money balance)
{
    std::cout << "The balance is: " << balance.amount << std::endl;
}

int main(int argc, char* argv[])
{
    Money payable{ 79.99 };

    display_balance(payable);
    display_balance(49.95);
    display_balance(9.99f);

    return 0;
}
```

- 첫번째 호출 display_balance(payable) 은 올바른 형식으로 변환이 필요 없음
- 두 번째 호출은 49.95 double 형식이 함수에 필요한 것이 아니기 때문에 변환이 필요. 
   - 함수는 이 값을 직접 사용할 수 없지만 인수 double 형식에 일치하는 매개 변수 형식으로 변환되므로 함수 호출 성공
- 컴파일러가 표준 변환을 수행하여 float -> double 을 변환하고 다시 double -> Money 로 사용자 정의 변환을 하여 호출을 성공함

### 변환 생성자 (Conversion constructors) 선언

변환 생성자 선언에는 다음의 규칙이 적용됩니다.

- 변환 대상 형식은 생성 중인 사용자 정의 타입입니다.
- 일반적으로 변환 생성자에는 소스 형식에 대한 단 하나의 인수만 사용됩니다. 하지만 각각의 추가 매개 변수에 기본값이 있는 경우에는 변환 생성자가 추가 매개 변수를 지정할 수 있습니다. 소스 형식에는 첫 번째 매개 변수의 형식이 유지됩니다.
- 모든 생성자와 마찬가지로 변환 생성자는 반환 형식을 지정하지 않습니다. 선언에 반환 형식을 지정하는 것은 오류입니다.
- 변환 생성자는 명시적일 수 있습니다.


### 명시적 변환 생성자 (Explicit conversion constructors)

변환 생성자를 explicit으로 선언하여 개체의 직접 초기화를 수행하거나 명시적 캐스트를 수행하는 데만 사용할 수 있습니다.

```c++
#include <iostream>

class Money
{
public:
    Money() : amount{ 0.0 } {};
    explicit Money(double _amount) : amount{ _amount } {};

    double amount;
};

void display_balance(const Money balance)
{
    std::cout << "The balance is: " << balance.amount << std::endl;
}

int main(int argc, char* argv[])
{
    Money payable{ 79.99 };        // Legal: direct initialization is explicit.

    display_balance(payable);      // Legal: no conversion required
    display_balance(49.95);        // Error: no suitable conversion exists to convert from double to Money.
    display_balance((Money)9.99f); // Legal: explicit cast to Money

    return 0;
}
```

- 명시적 변환 생성자를 사용하여 payable에 대한 직접 초기화를 수행할 수도 있습니다
   - 대신, Money payable = 79.99; 을 복사 초기화하려는 경우에는 오류가 됩니다
- display_balance(payable) 은 인수의 형식이 올바르므로 오류가 아님
- display_balance(49.95) 은 암시적 변환을 수행하는 데 변환 생성자를 사용할 수 없으므로 오류
- display_balance((Money)9.99f) 은 명시적 캐스팅으로 Money인해 유효
    - 컴파일러가 암시적 캐스트로 float 에서 double로 캐스트를 완료하는 데 여전히 도움을 주었음


### 변환 함수

변환 함수는 사용자 정의 형식에서 다른 형식으로의 변환을 정의합니다.
변환 생성자와 함께 이러한 함수는 값이 다른 형식으로 캐스트될 때 호출되기 때문에 종종 "캐스트 연산자 (cast operators)"라고 합니다.

> user-defined 타입인 Money 에서 double 로 변환하는 예제


```c++
#include <iostream>

class Money
{
public:
    Money() : amount{ 0.0 } {};
    Money(double _amount) : amount{ _amount } {};

    operator double() const { return amount; }
private:
    double amount;
};

void display_balance(const Money balance)
{
    std::cout << "The balance is: " << balance << std::endl;
}
```

Money에는 스트림 삽입 연산자(stream-insertion operator)가 없으므로 컴파일러는 스트림 삽입 연산자를 만족시키기 위해 변환 함수 Money 를 built-in type double 로 전환하여 이용

### 변환 함수 선언

변환 함수 선언에는 다음의 규칙이 적용됩니다.

- 변환 대상 타입은 변환 함수 선언 전에 선언되어야 합니다. 클래스, 구조체, 열거형 및 typedef는 변환 함수 선언 내에서 선언할 수 없습니다.
```c++
operator struct String { char string_storage; }() // illegal
```

- 변환 함수는 인수를 사용하지 않습니다. 선언에 매개 변수를 지정하는 것은 오류입니다.
- 변환 함수에는 변환 함수의 이름(변환 대상 형식의 이름이기도 함)에 의해 지정되는 반환 유형이 있습니다. 선언에 반환 형식을 지정하는 것은 오류입니다.
- 변환 함수는 가상(virtual) 일 수 있습니다.
- 변환 함수는 명시적일 수 있습니다.

### 명시적 변환 함수

변환 함수가 명시적 변환 함수로 선언되면 명시적 캐스트를 수행하는 데만 사용할 수 있습니다

여기서 변환 함수 연산자 double은 명시적으로 만들어졌으며 변환을 수행하기 위해 함수 display_balance 에 형식 double 에 대한 명시적 캐스트가 도입되었습니다. 이 캐스트가 생략되었다면 컴파일러는 << 형식에 대한 적절한 스트림 삽입 연산자 Money를 찾지 못하고 오류가 발생됩니다.

```c++
#include <iostream>

class Money
{
public:
    Money() : amount{ 0.0 } {};
    Money(double _amount) : amount{ _amount } {};

    explicit operator double() const { return amount; }
private:
    double amount;
};

void display_balance(const Money balance)
{
    std::cout << "The balance is: " << (double)balance << std::endl;
}
```

## 변경할 수 있는 데이터 멤버

이 키워드는 클래스의 비정적(non-static) 데이터 멤버 중에서 const가 아닌 멤버에만 적용할 수 있습니다. 데이터 멤버가 mutable로 선언되면 const 멤버 함수가 데이터 멤버에 값을 할당하는 것이 합법적입니다.

- GetFlag 가 const 멤버함수임에도 mutable 로 정의되어 오류없이 실행할 수 있음

```c++
// mutable.cpp
class X
{
public:
   bool GetFlag() const
   {
      m_accessCount++;
      return m_flag;
   }
private:
   bool m_flag;
   mutable int m_accessCount;
};

int main()
{
}
```
