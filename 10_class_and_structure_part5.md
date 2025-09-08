## 목차
- 상속 (Inheritance)
- Virtual Functions
- 단일 상속 (Single Inheritance)
- 다중 상속 클래스 (Multiple Base Classes)


## 상속 (Inheritance)

- 새 클래스는 "상속"이라는 메커니즘을 사용하여 기존 클래스에서 파생될 수 있음. 
- 파생에 사용되는 클래스를 특정 파생 클래스의 "기본 클래스"라고 합니다. 파생 클래스는 다음 구문을 사용하여 선언됨


```cpp
class Derived : [virtual] [access-specifier] Base
{
   // member list
};
class Derived : [virtual] [access-specifier] Base1,
   [virtual] [access-specifier] Base2, . . .
{
   // member list
};

```

- 클래스의 태그(이름) 뒤에 콜론이 나타나고 그 뒤에 상속하는 기본 클래스 목록이 표시됨
- 상속하는 기본 클래스(Base class)는 이전에 선언되어 있어야함
- public, protected, private 와 같은  access specifier를 포함할수도 있음

## Virtual Functions
가상 함수는 파생 클래스에서 재정의될것으로 예상되는 멤버 함수


- 파생 클래스의 함수는 기본 클래스에 대한 포인터나 참조를 사용하여 호출되는 경우에도 파생 클래스의 개체에 대해 호출됨
- PrintBalance 의 구현이 overriding 되지 않으면 base class의 기본 구현 함수가 호출 됨

```cpp
// deriv_VirtualFunctions.cpp
// compile with: /EHsc
#include <iostream>
using namespace std;

class Account {
public:
   Account( double d ) { _balance = d; }
   virtual ~Account() {}
   virtual double GetBalance() { return _balance; }
   virtual void PrintBalance() { cerr << "Error. Balance not available for base type." << endl; }
private:
    double _balance;
};

class CheckingAccount : public Account {
public:
   CheckingAccount(double d) : Account(d) {}
   void PrintBalance() { cout << "Checking account balance: " << GetBalance() << endl; }
};

class SavingsAccount : public Account {
public:
   SavingsAccount(double d) : Account(d) {}
   void PrintBalance() { cout << "Savings account balance: " << GetBalance(); }
};

int main() {
   // Create objects of type CheckingAccount and SavingsAccount.
   CheckingAccount checking( 100.00 );
   SavingsAccount  savings( 1000.00 );

   // Call PrintBalance using a pointer to Account.
   Account *pAccount = &checking;
   pAccount->PrintBalance();

   // Call PrintBalance using a pointer to Account.
   pAccount = &savings;
   pAccount->PrintBalance();
}
```

- 파생 클래스의 함수는 해당 유형이 동일한 경우에만 기본 클래스의 가상 함수를 재정의
- 파생 클래스의 함수는 반환 유형만 기본 클래스의 가상 함수와 다를 수 없습니다. 인수 목록도 달라야 함

포인터나 참조를 사용하여 함수를 호출할 때 다음 규칙이 적용
- 가상 함수에 대한 호출은 호출되는 기본 개체 유형에 따름
- 가상이 아닌 함수에 대한 호출은 포인터나 참조의 유형에 따름

```cpp
// deriv_VirtualFunctions2.cpp
// compile with: /EHsc
#include <iostream>
using namespace std;

class Base {
public:
   virtual void NameOf();   // Virtual function.
   void InvokingClass();   // Nonvirtual function.
};

// Implement the two functions.
void Base::NameOf() {
   cout << "Base::NameOf\n";
}

void Base::InvokingClass() {
   cout << "Invoked by Base\n";
}

class Derived : public Base {
public:
   void NameOf();   // Virtual function.
   void InvokingClass();   // Nonvirtual function.
};

// Implement the two functions.
void Derived::NameOf() {
   cout << "Derived::NameOf\n";
}

void Derived::InvokingClass() {
   cout << "Invoked by Derived\n";
}

int main() {
   // Declare an object of type Derived.
   Derived aDerived;

   // Declare two pointers, one of type Derived * and the other
   //  of type Base *, and initialize them to point to aDerived.
   Derived *pDerived = &aDerived;
   Base    *pBase    = &aDerived;

   // Call the functions.
   pBase->NameOf();           // Call virtual function.
   pBase->InvokingClass();    // Call nonvirtual function.
   pDerived->NameOf();        // Call virtual function.
   pDerived->InvokingClass(); // Call nonvirtual function.
}
```

```
Derived::NameOf
Invoked by Base
Derived::NameOf
Invoked by Derived
```


범위 결정 연산자(::)를 사용하여 함수 이름을 명시적으로 한정하면 가상 함수 호출 메커니즘을 억제할 수 있음

```cpp
CheckingAccount *pChecking = new CheckingAccount( 100.00 );

pChecking->Account::PrintBalance();  //  Explicit qualification.

Account *pAccount = pChecking;  // Call Account::PrintBalance

pAccount->Account::PrintBalance();   //  Explicit qualification.
```

## 단일 상속 (Single Inheritance)

일반적인 상속 형태인 "단일 상속"에서는 클래스에 기본 클래스가 하나만 있음

- `PrintedDocument` is considered a "direct base" class to `Book`; 
- 각 클래스가 파생되는 기본 클래스는 파생 클래스를 선언하기 전에 선언됨

<img src="https://media.oss.navercorp.com/user/8415/files/9c39ce2b-8877-4a07-b4e0-3bbd68c45250" width="100" />

```cpp
// deriv_SingleInheritance.cpp
// compile with: /LD
class PrintedDocument {};

// Book is derived from PrintedDocument.
class Book : public PrintedDocument {};

// PaperbackBook is derived from Book.
class PaperbackBook : public Book {};
```

클래스는 여러 특정 클래스의 기본 클래스 역할을 할 수 있음

- "방향성 비순환 그래프"(또는 "DAG")라고 불리는 다이어그램에서 일부 클래스는 둘 이상의 파생 클래스에 대한 기본 클래스입니다
- 반대 방향은 성립하지 않음. 즉, 특정 파생 클래스에 대해 직접 기본 클래스가 하나만 있음

![image](https://media.oss.navercorp.com/user/8415/files/65cb8555-8e76-41bc-8548-574b019f81b3)


- 상속에서 파생 클래스에는 기본 클래스의 멤버와 추가한 새 멤버가 포함됩됨
- 결과적으로 파생 클래스는 기본 클래스의 멤버를 참조할 수 있음 (해당 멤버가 파생 클래스에서 재정의되지 않는 한). 
- 범위 결정 연산자( ::)는 파생 클래스에서 해당 멤버가 다시 정의된 경우 직접 또는 간접 기본 클래스의 멤버를 참조하는 데 사용할 수 있음


```cpp
// deriv_SingleInheritance2.cpp
// compile with: /EHsc /c
#include <iostream>
using namespace std;
class Document {
public:
   char *Name;   // Document name.
   void PrintNameOf();   // Print name.
};

// Implementation of PrintNameOf function from class Document.
void Document::PrintNameOf() {
   cout << Name << endl;
}

class Book : public Document {
public:
   Book( char *name, long pagecount );
private:
   long  PageCount;
};

// Constructor from class Book.
Book::Book( char *name, long pagecount ) {
   Name = new char[ strlen( name ) + 1 ];
   strcpy_s( Name, strlen(Name), name );
   PageCount = pagecount;
};
```

- Book의 생성자(Book::Book)는 데이터 멤버 Name에 액세스할 수 있음
- 프로그램에서 Book 유형의 객체를 다음과 같이 생성하고 사용할 수 있음


```cpp

//  Create a new object of type Book. This invokes the
//   constructor Book::Book.
Book LibraryBook( "Programming Windows, 2nd Ed", 944 );

...

//  Use PrintNameOf function inherited from class Document.
LibraryBook.PrintNameOf();
```


앞의 예제에서 볼 수 있듯이 클래스 멤버와 상속된 데이터 및 함수는 동일하게 사용
Book 클래스 구현에서 PrintNameOf 함수의 재구현을 요구하는 경우 Document 클래스에 속하는 함수는 범위 결정(::) 연산자를 통해서만 호출할 수 있음

```cpp
// deriv_SingleInheritance3.cpp
// compile with: /EHsc /LD
#include <iostream>
using namespace std;

class Document {
public:
   char *Name;          // Document name.
   void  PrintNameOf() {}  // Print name.
};

class Book : public Document {
   Book( char *name, long pagecount );
   void PrintNameOf();
   long  PageCount;
};

void Book::PrintNameOf() {
   cout << "Name of book: ";
   Document::PrintNameOf();
}
```

액세스 가능하고 모호하지 않은 기본 클래스가 있는 경우 파생 클래스에 대한 포인터 및 참조는 해당 기본 클래스에 대한 포인터 및 참조로 암시적으로 변환될 수 있음


- 예제에서 다양한 유형이 생성되었으며 이러한 유형은 모두 Document 클래스에서 파생되므로 `Document *`로의 암시적 변환이 있음
- 결과적으로 DocLib은 다양한 종류의 개체를 포함하는 "이종 목록"(모든 개체가 동일한 유형이 아닌 목록)


```cpp
// deriv_SingleInheritance4.cpp
// compile with: /W3
struct Document {
   char *Name;
   void PrintNameOf() {}
};

class PaperbackBook : public Document {};

int main() {
   Document * DocLib[10];   // Library of ten documents.
   for (int i = 0 ; i < 5 ; i++)
      DocLib[i] = new Document;
   for (int i = 5 ; i < 10 ; i++)
      DocLib[i] = new PaperbackBook;
}
```


## Multiple Base Classes

클래스는 둘 이상의 기본 클래스에서 파생될 수 있음

```cpp
// deriv_MultipleBaseClasses.cpp
// compile with: /LD
class Collection {
};
class Book {};
class CollectionOfBook : public Book, public Collection {
    // New members
};
```

- 생성자와 소멸자가 호출되는 특정 경우를 제외하고는 기본 클래스가 지정된 순서는 중요하지 않음. 

기본 클래스가 지정되는 순서는 다음에 영향을 미침
- 클래스 생성자가 호출되는 순서는 기본 목록(base-list) 에 지정된 순서
- 소멸자는 기본 목록(base-list)에 지정된 클래스의 역순으로 호출됨


### Virtual base classes

클래스는 파생 클래스에 대해 두 번 이상 간접적인 기본 클래스가 될 수 있으므로 C++에서는 이러한 기본 클래스의 작동 방식을 최적화하는 방법을 제공


각각의 비가상 객체(nonvirtual object)에는 기본 클래스에 정의된 데이터 멤버의 복사본이 포함되어 있으며,<br />
이러한 중복은 공간을 낭비하며 액세스할 때마다 원하는 기본 클래스 멤버의 복사본을 지정해야 합니다.

기본 클래스가 가상 기본(virtual base)으로 지정되면 해당 데이터 멤버의 중복 없이 두 번 이상 간접 기본(indirect base)으로 작동할 수 있음<br />
해당 데이터 멤버의 단일 복사본은 이를 가상 기반으로 사용하는 모든 기본 클래스에서 공유됩니다.


<img src="https://media.oss.navercorp.com/user/8415/files/72497a71-6df0-4ddb-a455-0fd8762e0cee" width="180" />

<img src="https://media.oss.navercorp.com/user/8415/files/eea0ec42-e41c-4fd1-b790-bca266a2a74b" width="140" />


`LunchCashierQueue` 객체에는 두 개의 Queue 하위 객체가 있습니다. 다음 코드는 Queue를 가상 기본 클래스로 선언


```cpp
// deriv_VirtualBaseClasses.cpp
// compile with: /LD
class Queue {};
class CashierQueue : virtual public Queue {};
class LunchQueue : virtual public Queue {};
class LunchCashierQueue : public LunchQueue, public CashierQueue {};
```

virtual 키워드는 하위 개체 Queue의 복사본 하나만 포함되도록 함 (다음 그림 참조).

<img src="https://media.oss.navercorp.com/user/8415/files/0d034ad7-eaac-447e-8e32-a19e3079af95" width="250" />

클래스에는 특정 유형의 가상 구성 요소와 비가상 구성 요소가 모두 포함될 수 있음.


<img src="https://media.oss.navercorp.com/user/8415/files/66014c3a-3026-4df8-ade8-0619db830e75" width="350" />


그림에서 CashierQueue와 LunchQueue는 Queue를 가상 기본 클래스로 사용하지만 TakeoutQueue는 Queue를 가상 기본 클래스가 아닌 기본 클래스로 지정<br/>
따라서 LunchTakeoutCashierQueue에는 Queue 유형의 두 하위 개체가 존재하게됨

<img src="https://media.oss.navercorp.com/user/8415/files/aecad623-3bbb-4113-bfea-8423660de124" width="450" />

> 가상 상속은 비가상 상속과 비교할 때 상당한 크기 이점을 제공. 그러나 추가 처리 오버헤드가 발생할 수 있음


### Name ambiguities

다중 상속은 이름이 둘 이상의 경로를 따라 상속될 가능성을 제시. 
이러한 경로에 있는 클래스 멤버 이름은 반드시 고유할 필요는 없으나 이러한 이름 충돌을 "모호성"이라고 함


```cpp

Copy
// deriv_NameAmbiguities.cpp
// compile with: /LD
// Declare two base classes, A and B.
class A {
public:
    unsigned a;
    unsigned b();
};

class B {
public:
    unsigned a();  // class A also has a member "a"
    int b();       //  and a member "b".
    char c;
};

// Define class C as derived from A and B.
```

이전 클래스 선언을 고려할 때 다음과 같은 코드는 b가 A 또는 B에서 b를 참조하는지 여부가 불분명하므로 모호함

```cpp

Copy
C *pc = new C;

pc->b();
```

컴파일러는 다음 순서로 테스트를 수행하여 모호성을 감지


1. 이름에 대한 액세스가 모호한 경우 오류 발생. 
2. 오버로드된 함수가 명확하면 해결됨
3. 이름에 대한 액세스가 구성원 액세스 권한을 위반하는 경우 오류 메시지가 생성됨 (자세한 내용은 멤버-액세스 제어를 참조)


표현식이 상속을 통해 모호성을 생성하는 경우 문제의 이름을 해당 클래스 이름으로 한정하여 수동으로 해결할 수 있음

```cpp
C *pc = new C;

pc->B::a();
```

### Dominance

- 상속 그래프를 통해 둘 이상의 이름(함수, 개체 또는 열거자)이 동일할 수 있음
- 이름이 두 클래스 모두에 정의되어 있고 하나의 클래스가 다른 클래스에서 파생된 경우 이름이 다른 클래스의 이름보다 우선됨.


```cpp

Copy
// deriv_Dominance.cpp
// compile with: /LD
class A {
public:
    int a;
};

class B : public virtual A {
public:
    int a();
};

class C : public virtual A {};

class D : public B, public C {
public:
    D() { a(); } // Not ambiguous. B::a() dominates A::a.
};
```

### Ambiguous conversions

클래스 유형에 대한 포인터 또는 참조의 명시적 및 암시적 변환으로 인해 모호성이 발생할 수 있음 

- A* 유형(A에 대한 포인터)으로의 변환은 A 유형의 하위 개체가 올바른 것인지 식별할 수 있는 방법이 없기 때문에 모호함
- 다음과 같이 사용할 하위 개체를 명시적으로 지정하면 모호성을 피할 수 있음

```cpp
(A *)(B *)&d       // Use B subobject.
(A *)(C *)&d       // Use C subobject.
```

<img src="https://media.oss.navercorp.com/user/8415/files/97d8d103-0345-411b-879b-7bf776ea9677" width="200" />


### Ambiguities and virtual base classes


가상 클래스
- 가상 기본 클래스를 사용하는 경우 다중 상속 경로를 통해 함수, 개체, 형식 및 열거자에 접근할 수 있음
- 기본 클래스의 인스턴스가 하나만 있기 때문에 이러한 이름에 액세스할 때 모호함이 없음

비가상 클래스
- 비가상 기본 클래스를 통해 클래스 A의 멤버에 액세스하면 모호성이 발생합
- 컴파일러에는 B와 연결된 하위 개체를 사용할지 C와 연결된 하위 개체를 사용할지 설명하는 정보가 없음 

![image](https://media.oss.navercorp.com/user/8415/files/23aac675-b246-42cf-8ae5-839c017fef37)
