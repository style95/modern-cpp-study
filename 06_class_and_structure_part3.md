## 목차
- 생성자


## 생성자

- 생성자는 클래스와 같은 이름을 사용하며 반환 값이 없음
- 다양한 방법으로 초기화를 사용자 지정하기 위해 필요한 만큼 오버로드된 생성자를 정의할 수 있음
- 일반적으로 생성자는 클래스 정의 또는 상속 계층 구조 외부의 코드가 클래스의 개체를 만들 수 있도록 공용(public) 접근성을 가짐
    - public, private 으로도 변경 가능
- 생성자는 필요에 따라 멤버 이니셜라이저 목록을 사용할 수 있음


```cpp
class Box {
public:
    // Default constructor
    Box() {}

    // Initialize a Box with equal dimensions (i.e. a cube)
    explicit Box(int i) : m_width(i), m_length(i), m_height(i) // member init list
    {}

    // Initialize a Box with custom dimensions
    Box(int width, int length, int height)
        : m_width(width), m_length(length), m_height(height)
    {}

    int Volume() { return m_width * m_length * m_height; }

private:
    // Will have value of 0 when default constructor is called.
    // If we didn't zero-init here, default constructor would
    // leave them uninitialized with garbage values.
    int m_width{ 0 };
    int m_length{ 0 };
    int m_height{ 0 };
};
```

- 클래스의 인스턴스를 선언하면 컴파일러는 오버로드 확인 규칙에 따라 호출할 생성자를 선택

```cpp
int main()
{
    Box b; // Calls Box()

    // Using uniform initialization (preferred):
    Box b2 {5}; // Calls Box(int)
    Box b3 {5, 8, 12}; // Calls Box(int, int, int)

    // Using function-style notation:
    Box b4(2, 4, 6); // Calls Box(int, int, int)
}
```


### 멤버 이니셜라이저 목록

- 생성자는 필요에 따라 생성자 본문을 실행하기 전에 클래스 멤버를 초기화하는 멤버 이니셜라이저 목록을 가질 수 있음
- 생성자 본문에 값을 할당하는 방법보다 멤버 이니셜라이저 목록을 선호
   - 멤버 이니셜라이저 목록은 멤버를 직접 초기화
- 다음 예제에서는 콜론 뒤의 모든 identifier(argument) 식으로 구성된 멤버 이니셜라이저 목록 나타냄

```cpp
    Box(int width, int length, int height)
        : m_width(width), m_length(length), m_height(height)
    {}
```

### 기본 생성자

- _기본 생성자_에 는 일반적으로 매개 변수가 없지만 기본값이 있는 매개 변수가 있을 수 있습니다.


```cpp
class Box {
public:
    Box() { /*perform any required default initialization steps*/}

    // All params have default values
    Box (int w = 1, int l = 1, int h = 1): m_width(w), m_height(h), m_length(l){}
...
}
```

기본 생성자는 특수 멤버 함수 중 하나로 클래스에 선언된 생성자가 없는 경우 컴파일러는 암시적 inline 기본 생성자를 제공

```cpp

복사
#include <iostream>
using namespace std;

class Box {
public:
    int Volume() {return m_width * m_height * m_length;}
private:
    int m_width { 0 };
    int m_height { 0 };
    int m_length { 0 };
};

int main() {
    Box box1; // Invoke compiler-generated constructor
    cout << "box1.Volume: " << box1.Volume() << endl; // Outputs 0
}
```

- 암시적 기본 생성자를 사용하는 경우 이전 예제와 같이 클래스 정의에서 멤버를 초기화해야함
- 이니셜라이저가 없으면 멤버는 초기화되지 않으며 Volume() 호출은 가비지 값을 생성
- 일반적으로 암시적 기본 생성자를 사용하지 않는 경우에도 이러한 방식으로 멤버를 초기화하는 것이 좋음.


삭제(delete) 된것으로 정의하여 암시적 기본 생성자를 생성하지 못하도록 방지할 수 있음.

```cpp
// Default constructor
    Box() = delete;
```


기본이 아닌 생성자가 선언된 경우 컴파일러는 기본 생성자를 제공하지 않음

```cpp
class Box {
public:
    Box(int width, int length, int height)
        : m_width(width), m_length(length), m_height(height){}
private:
    int m_width;
    int m_length;
    int m_height;

};

int main(){

    Box box1(1, 2, 3);
    Box box2{ 2, 3, 4 };
    Box box3; // C2512: no appropriate default constructor available
}
```


클래스에 기본 생성자가 없는 경우 대괄호 구문만 사용하여 해당 클래스의 개체 배열을 생성할 수 없음. 
예를 들어 이전 코드 블록을 고려할 때 다음과 같이 Box 배열을 선언할 수 없음.

```cpp
Box boxes[3]; // C2512: no appropriate default constructor available
```

이니셜라이저 목록 집합을 사용하여 Box 개체의 배열을 초기화할 수 있음

```cpp
Box boxes[3]{ { 1, 2, 3 }, { 4, 5, 6 }, { 7, 8, 9 } };
```


### 복사 생성자

- 복사 생성자는 동일한 형식의 개체에서 멤버 값을 복사하여 개체를 초기화함
- 클래스 멤버가 스칼라 값과 같은 모든 단순 형식인 경우 컴파일러에서 생성된 복사 생성자로 충분하며 직접 정의할 필요가 없음
- 클래스에 더 복잡한 초기화가 필요한 경우 사용자 지정 복사 생성자를 구현해야 함
    - 예를 들어 클래스 멤버가 포인터인 경우 복사 생성자를 정의하여 새 메모리를 할당하고 다른 클래스의 개체에서 값을 복사해야 함


```cpp
    Box(Box& other); // Avoid if possible--allows modification of other.
    Box(const Box& other);
    Box(volatile Box& other);
    Box(volatile const Box& other);

    // Additional parameters OK if they have default values
    Box(Box& other, int i = 42, string label = "Box");
```




### 이동 생성자

참고. https://chogyujin-study.tistory.com/42

- 원래 데이터를 복사하지 않고 기존 개체 데이터의 소유권을 새 변수로 이동하는 특수 멤버 함수
- rvalue 참조를 첫 번째 매개 변수로 사용하며 이후 매개 변수에는 기본값이 있어야 함
- 이동 생성자는 큰 개체를 전달할 때 프로그램의 효율성을 크게 높일 수 있음

```cpp
Box(Box&& other);
```

다른 개체가 제거되고 더 이상 해당 리소스가 필요하지 않은 경우 컴파일러는 개체가 동일한 형식의 다른 개체에 의해 초기화될 때 이동 생성자를 선택함

```cpp
#include <iostream>
#include <vector>
#include <string>
#include <algorithm>
using namespace std;

class Box {
public:
    Box() { std::cout << "default" << std::endl; }
    Box(int width, int height, int length)
       : m_width(width), m_height(height), m_length(length)
    {
        std::cout << "int,int,int" << std::endl;
    }
    Box(Box& other)
       : m_width(other.m_width), m_height(other.m_height), m_length(other.m_length)
    {
        std::cout << "copy" << std::endl;
    }
    Box(Box&& other) : m_width(other.m_width), m_height(other.m_height), m_length(other.m_length)
    {
        m_contents = std::move(other.m_contents);
        std::cout << "move" << std::endl;
    }
    int Volume() { return m_width * m_height * m_length; }
    void Add_Item(string item) { m_contents.push_back(item); }
    void Print_Contents()
    {
        for (const auto& item : m_contents)
        {
            cout << item << " ";
        }
    }
private:
    int m_width{ 0 };
    int m_height{ 0 };
    int m_length{ 0 };
    vector<string> m_contents;
};

Box get_Box()
{
    Box b(5, 10, 18); // "int,int,int"
    b.Add_Item("Toupee");
    b.Add_Item("Megaphone");
    b.Add_Item("Suit");

    return b;
}

int main()
{
    Box b; // "default"
    Box b1(b); // "copy"
    Box b2(get_Box()); // "move"
    cout << "b2 contents: ";
    b2.Print_Contents(); // Prove that we have all the values

    char ch;
    cin >> ch; // keep window open
    return 0;
}
```

### 명시적으로 기본값 및 삭제된 생성자

- 모든 특수 멤버 함수를 명시적으로 삭제 할 수 있음

```cpp
class Box2
{
public:
    Box2() = delete;
    Box2(const Box2& other) = default;
    Box2& operator=(const Box2& other) = default;
    Box2(Box2&& other) = default;
    Box2& operator=(Box2&& other) = default;
    //...
};
```

### 이니셜라이저 목록 생성자

- initializer_list 사용하여 멤버를 초기화할 수 있음

예를 들어 Box 클래스(이전에 표시됨)에 멤버 m_contents가 있다고 가정하면 `std::vector<string>`. 다음과 같이 생성자를 제공할 수 있음.

```cpp
    Box(initializer_list<string> list, int w = 0, int h = 0, int l = 0)
        : m_contents(list), m_width(w), m_height(h), m_length(l)
{}
```

### 명시적 생성자

클래스에 단일 매개 변수를 사용하는 생성자가 있거나 하나를 제외한 모든 매개 변수에서 기본값을 사용하는 경우 이 매개 변수 형식은 클래스 형식으로 암시적으로 변환할 수 있음


예를 들어 Box 클래스에 다음과 같은 생성자가 있는 경우

```cpp
Box(int size): m_width(size), m_length(size), m_height(size){}
```

아래와 같이 초기화할 수 있음

```cpp
Box b = 42;
```

또는 Box를 사용하는 함수에 int를 전달

```cpp
class ShippingOrder
{
public:
    ShippingOrder(Box b, double postage) : m_box(b), m_postage(postage){}

private:
    Box m_box;
    double m_postage;
}
//elsewhere...
    ShippingOrder so(42, 10.8);
```

경우에 따라 이러한 변환은 유용할 수 있지만 코드에서 미세하지만 심각한 오류를 발생시키는 경우가 더 자주 있음
일반적으로 이러한 종류의 암시적 형식 변환을 방지하려면 생성자(및 사용자 정의 연산자)에서 explicit 키워드를 사용해야 함.

```cpp
explicit Box(int size): m_width(size), m_length(size), m_height(size){}
```


### 초기화 순서

1. 생성자는 선언 순서대로 기본 클래스 및 멤버 생성자를 호출
2. 클래스가 가상 기본 클래스(virtual base classes)에서 파생된 경우 해당 클래스는 개체의 가상 기본 포인터(virtual base pointers)를 초기화
3. 클래스가 가상 함수를 포함하거나 상속하는 경우 해당 클래스는 개체의 가상 함수 포인터를 초기화, 가상 함수 포인터는 클래스의 가상 함수 테이블을 가리켜서 가상 함수 호출의 올바른 바인딩이 코딩되도록 합니다.
4. 이러한 포인터는 함수 본문의 모든 코드를 실행


```cpp
#include <iostream>

using namespace std;

class Contained1 {
public:
    Contained1() { cout << "Contained1 ctor\n"; }
};

class Contained2 {
public:
    Contained2() { cout << "Contained2 ctor\n"; }
};

class Contained3 {
public:
    Contained3() { cout << "Contained3 ctor\n"; }
};

class BaseContainer {
public:
    BaseContainer() { cout << "BaseContainer ctor\n"; }
private:
    Contained1 c1;
    Contained2 c2;
};

class DerivedContainer : public BaseContainer {
public:
    DerivedContainer() : BaseContainer() { cout << "DerivedContainer ctor\n"; }
private:
    Contained3 c3;
};

int main() {
    DerivedContainer dc;
}
```

```
Contained1 ctor
Contained2 ctor
BaseContainer ctor
Contained3 ctor
DerivedContainer ctor
```


### 여러 상속이 있는 클래스에 대한 생성자

클래스가 여러 기본 클래스에서 파생된 경우 기본 클래스 생성자는 파생 클래스의 선언에 나열된 순서대로 호출

```cpp
include <iostream>
using namespace std;

class BaseClass1 {
public:
    BaseClass1() { cout << "BaseClass1 ctor\n"; }
};
class BaseClass2 {
public:
    BaseClass2() { cout << "BaseClass2 ctor\n"; }
};
class BaseClass3 {
public:
    BaseClass3() { cout << "BaseClass3 ctor\n"; }
};
class DerivedClass : public BaseClass1,
                     public BaseClass2,
                     public BaseClass3
                     {
public:
    DerivedClass() { cout << "DerivedClass ctor\n"; }
};

int main() {
    DerivedClass dc;
}
```

```
BaseClass1 ctor
BaseClass2 ctor
BaseClass3 ctor
DerivedClass ctor
```

### 위임 생성자

위임된 생성자는 동일한 클래스에서 다른 생성자를 호출하여 초기화 작업 중 일부를 수행

```cpp
class Box {
public:
    // Default constructor
    Box() {}

    // Initialize a Box with equal dimensions (i.e. a cube)
    Box(int i) :  Box(i, i, i)  // delegating constructor
    {}

    // Initialize a Box with custom dimensions
    Box(int width, int length, int height)
        : m_width(width), m_length(length), m_height(height)
    {}
    //... rest of class as before
};
```

### 생성자 상속(C++11)
파생 클래스는 다음 예제와 같이 `using` 선언을 사용하여 직접 기본 클래스에서 생성자를 상속할 수 있습니다.


```cpp
#include <iostream>
using namespace std;

class Base
{
public:
    Base() { cout << "Base()" << endl; }
    Base(const Base& other) { cout << "Base(Base&)" << endl; }
    explicit Base(int i) : num(i) { cout << "Base(int)" << endl; }
    explicit Base(char c) : letter(c) { cout << "Base(char)" << endl; }

private:
    int num;
    char letter;
};

class Derived : Base
{
public:
    // Inherit all constructors from Base
    using Base::Base;

private:
    // Can't initialize newMember from Base constructors.
    int newMember{ 0 };
};

int main()
{
    cout << "Derived d1(5) calls: ";
    Derived d1(5);
    cout << "Derived d1('c') calls: ";
    Derived d2('c');
    cout << "Derived d3 = d2 calls: " ;
    Derived d3 = d2;
    cout << "Derived d4 calls: ";
    Derived d4;
}

/* Output:
Derived d1(5) calls: Base(int)
Derived d1('c') calls: Base(char)
Derived d3 = d2 calls: Base(Base&)
Derived d4 calls: Base()*/
```

클래스 템플릿은 해당 형식이 기본 클래스를 지정하는 경우 형식 인수에서 모든 생성자를 상속할 수 있음

```cpp
template< typename T >
class Derived : T {
    using T::T;   // declare the constructors from T
    // ...
};
```

### 생성자 및 복합 클래스

- 복합 클래스는 클래스 형식 멤버를 포함하는 클래스
- 복합 클래스의 클래스 형식 멤버를 만들 때 생성자가 클래스의 자체 생성자보다 먼저 호출됨
- 포함된 클래스에 기본 생성자가 없는 경우 복합 클래스의 생성자에서 초기화 목록을 사용해야 함

```cpp
class Label {
public:
    Label(const string& name, const string& address) { m_name = name; m_address = address; }
    string m_name;
    string m_address;
};

class StorageBox : public Box {
public:
    StorageBox(int width, int length, int height, Label label)
        : Box(width, length, height), m_label(label){}
private:
    Label m_label;
};

int main(){
// passing a named Label
    Label label1{ "some_name", "some_address" };
    StorageBox sb1(1, 2, 3, label1);

    // passing a temporary label
    StorageBox sb2(3, 4, 5, Label{ "another name", "another address" });

    // passing a temporary label as an initializer list
    StorageBox sb3(1, 2, 3, {"myname", "myaddress"});
}
```

