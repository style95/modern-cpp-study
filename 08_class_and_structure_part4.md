## 목차
- 소멸자 (C++)



## 소멸자

- 소멸자가 개체가 범위를 벗어나거나 호출에 의해 명시적으로 제거(delete)될 때 자동으로 호출되는 멤버 함수
- 소멸자의 이름은 클래스와 같고, 그 앞에는 물결표(~)가 있음
    - 예를 들어 클래스 String의 소멸자는 ~String()으로 선언됨
- 소멸자를 정의하지 않으면 컴파일러는 기본값을 제공
- 클래스가 해제해야 하는 시스템 리소스 또는 해당 클래스가 가리키는 메모리를 소유하는 포인터에 대한 핸들을 저장하는 경우에만 사용자 지정 소멸자를 정의해야함


> 앞의 예제에서 소멸자는 String::~String 연산자를 delete 사용하여 텍스트 스토리지에 동적으로 할당된 공간을 할당 취소


```cpp
// spec1_destructors.cpp
#include <string>

class String {
public:
   String( char *ch );  // Declare constructor
   ~String();           //  and destructor.
private:
   char    *_text;
   size_t  sizeOfText;
};

// Define the constructor.
String::String( char *ch ) {
   sizeOfText = strlen( ch ) + 1;

   // Dynamically allocate the correct amount of memory.
   _text = new char[ sizeOfText ];

   // If the allocation succeeds, copy the initialization string.
   if( _text )
      strcpy_s( _text, sizeOfText, ch );
}

// Define the destructor.
String::~String() {
   // Deallocate the memory that was previously reserved
   //  for this string.
   delete[] _text;
}

int main() {
   String str("The piper in the glen...");
}
```

### 소멸자 선언

소멸자는 클래스와 이름이 같지만 물결표(~)가 앞에 붙어 있는 함수


몇 가지 규칙이 소멸자의 선언에 적용됨
- 인수를 받지 않음
- 값(또는 void)을 반환하지 않음
- const, volatile, static 로 선언할 수 없음. 그러나, static, const, volatile 선언된 개체의 소멸을 위해 호출할 수 있음
- virtual 로 선언 할 수 있음 가상 소멸자를 사용하면 해당 형식을 모르고 개체를 삭제할 수 있음
    - 가상 함수 메커니즘을 사용하여 개체에 대한 올바른 소멸자가 호출됨
    - 소멸자는 추상 클래스에 대한 순수 가상 함수로 선언할 수도 있음


### 소멸자 사용

- 블록 범위가 있는 로컬(자동) 개체가 범위를 벗어남
- new 연산자를 사용하여 할당된 개체가 명시적으로 할당이 해제(delete)
- 임시 개체의 수명이 종료
- 프로그램이 종료되고 전역 또는 정적 개체가 존재
- 소멸자는 소멸자 함수의 정규화된 이름을 사용하여 명시적으로 호출

소멸자는 클래스 멤버 함수를 자유롭게 호출하고 클래스 멤버 데이터에 액세스할 수 있음

소멸자 사용에는 두 가지 제한 사항이 있음

- 주소는 알 수 없음
- 파생 클래스는 기본 클래스의 소멸자를 상속하지 않



### Destroy 순서

객체가 범위를 벗어나거나 삭제되면 객체가 완전히 소멸되는 순서는 다음과 같음

1. 클래스의 소멸자가 호출되고 소멸자 함수의 본문이 실행됩니다.
2. 비정적 멤버 개체의 소멸자는 클래스 선언에 나타나는 순서와 반대 순서로 호출됩니다. 이러한 멤버 생성에 사용되는 선택적 멤버 초기화 목록은 생성 또는 소멸 순서에 영향을 주지 않습니다.
3. 가상이 아닌 기본 클래스의 소멸자는 선언의 역순으로 호출됩니다.
4. 가상 기본 클래스의 소멸자는 선언의 역순으로 호출됩니다.


```cpp
// order_of_destruction.cpp
#include <cstdio>

struct A1      { virtual ~A1() { printf("A1 dtor\n"); } };
struct A2 : A1 { virtual ~A2() { printf("A2 dtor\n"); } };
struct A3 : A2 { virtual ~A3() { printf("A3 dtor\n"); } };

struct B1      { ~B1() { printf("B1 dtor\n"); } };
struct B2 : B1 { ~B2() { printf("B2 dtor\n"); } };
struct B3 : B2 { ~B3() { printf("B3 dtor\n"); } };

int main() {
   A1 * a = new A3;
   delete a;
   printf("\n");

   B1 * b = new B3;
   delete b;
   printf("\n");

   B3 * b2 = new B3;
   delete b2;
}

Output: A3 dtor
A2 dtor
A1 dtor

B1 dtor

B3 dtor
B2 dtor
B1 dtor
```


### 가상 기본 클래스

가상 기본 클래스의 소멸자는 방향성 비순환 그래프에서 나타나는 순서의 역순으로 호출됩니다(깊이 우선, 왼쪽에서 오른쪽, 후위 순회). 다음 그림은 상속 그래프를 보여줍니다.

<img width="154" alt="image" src="https://media.oss.navercorp.com/user/8415/files/0f3eb2eb-016a-4e53-87e4-baa776f126ec">

```cpp
class A
class B
class C : virtual public A, virtual public B
class D : virtual public A, virtual public B
class E : public C, public D, virtual public B
```

class E의 소멸 순서는 다음과 같습니다.

1. 가상이 아닌 기본 클래스 E.
2. 가상이 아닌 기본 클래스 D.
3. 가상이 아닌 기본 클래스 C.
4. 가상 기본 클래스 B.
5. 가상 기본 클래스 A.


생성 또는 소멸 순서는 한 클래스의 생성자 또는 소멸자가 먼저 생성되거나 더 오래 지속 되는 다른 구성 요소에 의존할 때 주로 중요합니다 



### 비가상 기본 클래스

 예제에서는 Base2 소멸자가 Base1 소멸자보다 먼저 호출됨

```cpp
class MultInherit : public Base1, public Base2
...
```

### 명시적 소멸자 호출

소멸자를 명시적으로 호출하는 것은 거의 필요하지 않음
그러나 절대 주소에 배치된 개체를 정리하는 것이 유용할 수 있음

`s` 객체에 대해 명시적으로 소멸자를 호출하려면 아래의 방법 중 하나를 이용하면 됨

```cpp
s.String::~String();     // non-virtual call
ps->String::~String();   // non-virtual call

s.~String();       // Virtual call
ps->~String();     // Virtual call
```

### Robust programming


- 클래스는 리소스를 획득하는 경우 소멸자가 필요하며 리소스를 안전하게 관리하려면 복사 생성자와 복사 할당을 구현해야 할 수도 있음
- 특수 함수는 사용자가 정의하지 않은 경우 컴파일러에 의해 암시적으로 정의됨
    - 암시적으로 생성된 생성자와 할당 연산자는 얕은 멤버별 복사(shallow, memberwise copy)를 수행

다음 예제에서 암시적으로 생성됨 복사 생성자는 같은 메모리를 참조하는 포인터 str1.text 와 str2.text 를 만들고
copy_strings()를 반환했을때 메모리는 두번 삭제되고 이건 의도된 동작이 아님

```cpp
void copy_strings()
{
   String str1("I have a sense of impending disaster...");
   String str2 = str1; // str1.text and str2.text now refer to the same object
} // delete[] _text; deallocates the same memory twice
  // undefined behavior
```

소멸자, 복사 생성자 또는 복사 할당 연산자를 명시적으로 정의하면 이동 생성자와 이동 할당 연산자를 암시적으로 정의할 수 없음. 
이 경우 이동 작업(move)을 제공하지 못하는 것은 일반적으로 복사 비용이 많이 들기 때문에 최적화 기회를 놓칠 수 있음.
