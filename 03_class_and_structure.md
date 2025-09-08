## 목차
- 클래스 및 구조체
    - 클래스 (C++)
    - struct (C++)
- Class member access control
    - 파생 클래스의 액세스 제어
    - Access control and static members
    - Access to virtual functions
    - Access control with multiple inheritance
- Friend

## 클래스 및 구조체

### 클래스 (C++)

**구문**
```
[template-spec]
class [ms-decl-spec] [tag [: base-list ]]
{
   member-list
} [declarators];
[ class ] tag declarators;
```


- _template-spec_ (optional)
    - [템플릿 (C++) 참조](https://learn.microsoft.com/ko-kr/cpp/cpp/templates-cpp?view=msvc-170)

- _class_
    - class keyword

- _ms-decl-spec_ (optional)
    - 스토리지 클래스 지정입니다. 자세한 내용은 __declspec 키워드(keyword) 참조
    - https://learn.microsoft.com/ko-kr/cpp/cpp/declspec?view=msvc-170

- _base-list_ (optional)
    - 이 클래스가 해당 멤버를 파생하는 클래스 또는 구조의 선택적 목록
    - 각 기본 클래스 또는 구조체 이름 앞에 액세스 지정자(퍼블릭, 프라이빗, 보호됨) 및 가상 키워드(keyword) 지정할 수 있음

- _member-list_
    - 클래스 멤버 목록입니다. 자세한 내용은 [클래스 멤버 개요](https://learn.microsoft.com/ko-kr/cpp/cpp/class-member-overview?view=msvc-170)를 참조



### struct (C++)


**구문**

```
[template-spec] struct [ms-decl-spec] [tag [: base-list ]]
{
   member-list
} [declarators];
[struct] tag declarators;
```

- _template-spec_
    - [템플릿 사양 참조](https://learn.microsoft.com/ko-kr/cpp/cpp/templates-cpp?view=msvc-170)

- _struct_
    - struct 키워드


- _ms-decl-spec_ (optional)
    - 스토리지 클래스. 자세한 내용은 [__declspec 키워드(keyword) 참조](https://learn.microsoft.com/ko-kr/cpp/cpp/declspec?view=msvc-170)


- _tag_ (optional)
    - 구조체에 지정된 형식 이름입니다.
    - 태그는 구조체의 범위 내에서 예약어가 됩니다. 
    - 태그는 선택 사항입니다. 생략할 경우 익명 구조체가 정의됩니다. 
        - 자세한 내용은 [익명 클래스 형식을 참조](https://learn.microsoft.com/ko-kr/cpp/cpp/anonymous-class-types?view=msvc-170)

```cpp
// Declare a structure named "car"
struct car {
  string brand;
  string model;
  int year;
};

// Create a car structure and store it in myCar1;
car myCar1;
myCar1.brand = "BMW";
myCar1.model = "X5";
myCar1.year = 1999;
```

- _base-list_ (optional)
    - 이 클래스가 해당 멤버를 파생하는 클래스 또는 구조의 선택적 목록
    - 각 기본 클래스 또는 구조체 이름 앞에 액세스 지정자(퍼블릭, 프라이빗, 보호됨) 및 가상 키워드(keyword) 지정할 수 있음

- _member-list_
    - 구조체 멤버 목록입니다. 자세한 내용은 클래스 멤버 개요를 참
    
    
- _declarators_
    - 구조체의 이름을 지정하는 선언자 목록
    - 선언자 목록은 하나 또는 한개 이상의 구조체 형식의 인스턴스를 선언

```cpp
struct {
  string brand;
  string model;
  int year;
} myCar1, myCar2; // We can add variables by separating them with a comma here

// Put data into the first structure
myCar1.brand = "BMW";
myCar1.model = "X5";
myCar1.year = 1999;

// Put data into the second structure
myCar2.brand = "Ford";
myCar2.model = "Mustang";
myCar2.year = 1969;
```

## Class member access control

```cpp
class Point
{
public:
    Point( int, int ) // Declare public constructor.;
    Point();// Declare public default constructor.
    int &x( int ); // Declare public accessor.
    int &y( int ); // Declare public accessor.

private:                 // Declare private state variables.
    int _x;
    int _y;

protected:      // Declare protected function for derived classes only.
    Point ToWindowCoords();
};
```

Type of Access | Meaning
--- | ---
private	| Class members declared as private can be used only by member functions and friends (classes or functions) of the class.
protected	| Class members declared as protected can be used by member functions and friends (classes or functions) of the class. Additionally, they can be used by classes derived from the class.
public | Class members declared as public can be used by any function.


### 파생 클래스의 액세스 제어

**Member Access in Base Class**
private	| protected | public
---- | ---- | ----
Always inaccessible with any derivation access	| **private** in derived class if you use **private** derivation |	**private** in derived class if you use **private** derivation
|| protected in derived class if you use protected derivation | **protected** in derived class if you use **protected** derivation
|| protected in derived class if you use public derivation |	**public** in derived class if you use **public** derivation


```cpp
// access_specifiers_for_base_classes.cpp
class BaseClass
{
public:
    int PublicFunc(); // Declare a public member.
protected:
    int ProtectedFunc(); // Declare a protected member.
private:
    int PrivateFunc(); // Declare a private member.
};

// Declare two classes derived from BaseClass.
class DerivedClass1 : public BaseClass
{
    void foo()
    {
        PublicFunc();
        ProtectedFunc();
        PrivateFunc(); // function is inaccessible
    }
};

class DerivedClass2 : private BaseClass
{
    void foo()
    {
        PublicFunc();
        ProtectedFunc();
        PrivateFunc(); // function is inaccessible
    }
};

int main()
{
    DerivedClass1 derived_class1;
    DerivedClass2 derived_class2;
    derived_class1.PublicFunc();
    derived_class2.PublicFunc(); // function is inaccessible
}
```

**base-class access specifier 이 없는 경우**

- class 는 기본 private

```cpp
class Derived : Base
...
```
```cpp
class Derived : private Base
...
```

- struct 는 기본 public

```cpp
struct Derived : Base
...
```

```cpp
struct Derived : public Base
...
```


### Access control and static members

- private 으로 상속했더라도 static 은 접근 가능
- 액세스 제어로 인해 Derived2에 대한 포인터를 Base에 대한 포인터로 변환하지 못함
    - this 포인터는 암시적으로 `Derived2 *`
    - To select the `CountOf` function, this must be converted to type Base *. 
    - Such a conversion isn't permitted because Base is a private indirect base class to Derived2.
- pointers of type `Derived1 *` can be converted to type `Base *`.

```cpp
// access_control.cpp
class Base
{
public:
    int Print();             // Nonstatic member.
    static int CountOf();    // Static member.
};

// Derived1 declares Base as a private base class.
class Derived1 : private Base
{
};

// Derived2 declares Derived1 as a public base class.
class Derived2 : public Derived1
{
    int ShowCount();    // Nonstatic member.
};

// Define ShowCount function for Derived2.
int Derived2::ShowCount()
{
    // Call static member function CountOf explicitly.
    int cCount = ::Base::CountOf();     // OK.

    // Call static member function CountOf using pointer.
    cCount = this->CountOf();  // C2247: 'Base::CountOf'
                               // not accessible because
                               // 'Derived1' uses 'private'
                               // to inherit from 'Base'
    return cCount;
}
```


### Access to virtual functions


- The access control applied to virtual functions is determined by the type used to make the function call. 
- 함수 선언을 재정의해도 지정된 형식에 대한 액세스 제어에는 영향을 주지 않음


```cpp
// access_to_virtual_functions.cpp
class VFuncBase
{
public:
    virtual int GetState() { return _state; }
protected:
    int _state;
};

class VFuncDerived : public VFuncBase
{
private:
    int GetState() { return _state; }
};

int main()
{
   VFuncDerived vfd;             // Object of derived type.
   VFuncBase *pvfb = &vfd;       // Pointer to base type.
   VFuncDerived *pvfd = &vfd;    // Pointer to derived type.
   int State;

   State = pvfb->GetState();     // GetState is public.
   State = pvfd->GetState();     // C2248 error expected; GetState is private;
}
```

### Access control with multiple inheritance

- In multiple-inheritance lattices involving virtual base classes, a given name can be reached through more than one path. 
- Because different access control can be applied along these different paths, the compiler chooses the path that gives **the most access**. 



> In the figure, a name declared in class VBase is always reached through class **RightPath**. The right path is **more accessible** because RightPath declares VBase as a public base class, while LeftPath declares VBase as private.



![image](https://media.oss.navercorp.com/user/8415/files/f2b15cdc-cfd0-4a36-a07d-2051bf32cdf1)


## Friend

### Friend 함수

- friend 함수는 클래스의 멤버가 아니지만 클래스의 프라이빗 및 보호된 멤버에 액세스할 수 있는 함수
- Friend 함수는 클래스 멤버로 간주되지 않음
- 특수한 액세스 권한이 부여되는 일반적인 외부 함수

```cpp
// friend_functions.cpp
// compile with: /EHsc
#include <iostream>

using namespace std;
class Point
{
    friend void ChangePrivate( Point & );
public:
    Point( void ) : m_i(0) {}
    void PrintPrivate( void ){cout << m_i << endl; }

private:
    int m_i;
};

void ChangePrivate ( Point &i ) { i.m_i++; }

int main()
{
   Point sPoint;
   sPoint.PrintPrivate();
   ChangePrivate(sPoint);
   sPoint.PrintPrivate();
// Output: 0
           1
}
```

### Friend 클래스 멤버

- 클래스 멤버 함수는 다른 클래스에서 friend로 선언될 수 있음
- 함수 A::Func1( B& ) 에만 클래스B에 대한 액세스 권한이 부여됨

```cpp
// classes_as_friends1.cpp
// compile with: /c
class B;

class A {
public:
   int Func1( B& b );

private:
   int Func2( B& b );
};

class B {
private:
   int _b;

   // A::Func1 is a friend function to class B
   // so A::Func1 has access to all members of B
   friend int A::Func1( B& );
};

int A::Func1( B& b ) { return b._b; }   // OK
int A::Func2( B& b ) { return b._b; }   // C2248
```


- 이 경우 A 클래스의 모든 멤버 함수에 클래스 B에 대한 액세스 권한이 부여

```cpp
friend class A; // 클래스 B 선언
```

```cpp
// classes_as_friends2.cpp
// compile with: /EHsc
#include <iostream>

using namespace std;
class YourClass {
friend class YourOtherClass;  // Declare a friend class
public:
   YourClass() : topSecret(0){}
   void printMember() { cout << topSecret << endl; }
private:
   int topSecret;
};

class YourOtherClass {
public:
   void change( YourClass& yc, int x ){yc.topSecret = x;}
};

int main() {
   YourClass yc1;
   YourOtherClass yoc1;
   yc1.printMember();
   yoc1.change( yc1, 5 );
   yc1.printMember();
}
```

### Friend의 상속
- Friend 는 상속되지 않음
- aFriend 클래스만 Base 전용 멤버(및 Base에서 상속했을 수 있는 모든 멤버)에 직접 액세스할 수 있음

![image](https://media.oss.navercorp.com/user/8415/files/f18c1a1c-a969-4df2-9398-2546d5fc1bbb)

