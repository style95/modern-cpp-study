# Templates

## Templates
- Ref: https://learn.microsoft.com/en-us/cpp/cpp/templates-cpp?view=msvc-170

- Template은 C++에서 generic programming을 위해 존재
- Template은 우리가 클래스나 함수를 정의할 수 있게 하고, 이것들이 어떤 type에 대해 동작해야 하는지는 사용자가 정할 수 있게 함

### Templates의 정의 및 사용

```cpp
template <typename T>
T minimum(const T& lhs, const T& rhs)
{
    return lhs < rhs ? lhs : rhs;
}
```

- 하나의 타입 파라미터 `T`가 사용됨
- T 타입의 입력 파라미터와 결과 값을 갖는 함수를 정의
- type parameter는 어떤 것이든 될 수 있으나, 보통 하나의 대문자를 사용하는게 convention.
- `typename` 키워드를 통해 타입 파라미터임을 나타냄
- 함수가 호출되면, 컴파일러는 모든 T 인스턴스를 구체적인 타입으로 변환하며, 이는 사용자가 명시하거나, 컴파일러에 의해 유추된 타입임.
- 컴파일러가 이렇게 템플릿으로부터 클래스나 함수를 만드는 과정을 `template instantiation` 이라고 부름
- `minimum<int>`는 `minimum<T>`의 instantiation임

```cpp
int a = get_a();
int b = get_b();
int i = minimum<int>(a, b);
```

- 위처럼 사용자가 직접 타입을 명시할 수도 있고

```cpp
int i = minimum(a, b);
```

- 위와 같이 컴파일러가 추론하도록 둘 수도 있음

컴파일러가 위 구문을 마주하면, 아래와 같이 `T`를 `int`로 바꾼 함수를 생성함

```cpp
int minimum(const int& lhs, const int& rhs)
{
    return lhs < rhs ? lhs : rhs;
}
```

컴파일러가 함수 템플릿의 타입을 추론하는 방법은 일반 함수의 룰과 동일함

참고: https://learn.microsoft.com/en-us/cpp/cpp/overload-resolution-of-function-template-calls?view=msvc-170

### Type parameters


타입 파라미터의 개수에는 제한이 없음, 콤마로 구분됨

```cpp
template <typename T, typename U, typename V> class Foo{};
```

이 구문에서는 `typename` 키워드와 `class` 키워드가 동등함<br>
그래서 아래와 같이 쓸 수도 있음

```cpp
template <class T, class U, class V> class Foo{};
```

`...` 연산자를 사용해서 0개 이상의 임의의 개수의 타입 파라미터를 정의할 수도 있음

```cpp
template<typename... Arguments> class vtclass;

vtclass< > vtinstance1;
vtclass<int> vtinstance2;
vtclass<float, bool> vtinstance3;
```

모든 빌트인, 사용자 정의 타입들은 타입 전달인자로 사용될 수 있음

예를 들어 `std::vector` 라이브러리는 `int`, `double`, `std::string`, `MyClass`, `const MyClass*`, `MyClass&`등을 모두 담을 수 있음

템플릿을 사용할 때의 주요 제약사항은, 타입 전달인자는 반드시 타입 파라미터에 적용된 연산을 지원해야함

```cpp
class MyClass
{
public:
    int num;
    std::wstring description;
};

int main()
{
    MyClass mc1 {1, L"hello"};
    MyClass mc2 {2, L"goodbye"};
    auto result = minimum(mc1, mc2); // Error! C2678
}
```

`MyClass`는 `<` 연산자의 overload를 제공하지 않음

특정 템플릿을 위한 타입 전달인자(arguments)가 반드시 같은 객체 hierarchy에 포함되어야한다는 제약은 없음<br>
해당 제약을 강제하는 템플릿을 만들 수는 있음

예를 들어, `Derived*` 객체를 `vector<Base*>`에 담을 수 있음<br>
전달인자는 반드시 포인터여야 함


```cpp
vector<MyClass*> vec;
   MyDerived d(3, L"back again", time(0));
   vec.push_back(&d);

   // or more realistically:
   vector<shared_ptr<MyClass>> vec2;
   vec2.push_back(make_shared<MyDerived>());
```

`std::vector`나 다른 스탠다드 라이브러리의 제약사항은 `T`는 반드시 복사 생성 또는 복사 할당이 가능해야 한다는 점임

### Non-type parameters

C#이나 Java와 같은 언어의 generic type과는 다르게, C++에서는 non-type parameter(또는 value parameter)를 지정할 수 있음

예를 들어, 배열의 크기를 지정하는 상수 integral 값을 정의할 수 있음


```cpp
template<typename T, size_t L>
class MyArray
{
    T arr[L];
public:
    MyArray() { ... }
};
```

`size_t`는 템플릿 전달인자로 컴파일 타임에 전달되고, 반드시 `const` 거나 `constexpr` expression이어야함

아래와 같이 사용

```cpp
MyArray<MyClass*, 10> arr;
```

포인터나 레퍼런스 같은 다른 종류의 값들도 non-type parameter에 전달될 수 있음<br>
예를 들어, 함수 포인터나 함수 객체 전달하여 템플릿 내부 로직을 커스터마이즈 할 수 있음

### Type deduction for non-type template parameters

`/std:c++17` 이후부터는 컴파일러는 `auto`로 정의된 non-type template argument의 타입을 유추할 수 있음

```cpp
template <auto x> constexpr auto constant = x;

auto v1 = constant<5>;      // v1 == 5, decltype(v1) is int
auto v2 = constant<true>;   // v2 == true, decltype(v2) is bool
auto v3 = constant<'a'>;    // v3 == 'a', decltype(v3) is char
```

### Templates as template parameters

템플릿이 또 다른 템플릿 파라미터가 될 수 있음

MyClass2에는 2개의 템플릿 파라미터가 있음: typename parameter인 `T`와 템플릿 파라미터인 `Arr`

```cpp
template<typename T, template<typename U, int I> class Arr>
class MyClass2
{
    T t; //OK
    Arr<T, 10> a;
    U u; //Error. U not in scope
};
```

`Arr` 파라미터는 body가 없기 때문에, 파라미터 이름이 필요가 없음<br>
사실 `MyClass2`의 body에서 `Arr`의 typename이나 class parameter 이름에 접근하는 것은 에러임<br>
그래서 아래와 같이 생략될 수 있음

```cpp
template<typename T, template<typename, int> class Arr>
class MyClass2
{
    T t; //OK
    Arr<T, 10> a;
};
```

### Default template arguments

클래스나 함수 템플릿은 디폴트 전달인자를 가질 수 있음

아래처럼 vector 템플릿의 경우 allocator 디폴트 전달인자를 가짐

```cpp
template <class T, class Allocator = allocator<T>> class vector;
```

디폴트 전달인자는 생략이 가능함

```cpp
vector<int> myInts;
```

아래처럼 직접 지정할 수도 있음
```cpp
vector<int, MyAllocator> ints;
```

복수 개의 디폴트 템플릿 전달인자의 경우, 첫번째 디폴트 전달인자 이후로는 모두 반드시 디폴트 전달인자를 가져야함

```cpp
template<typename A = int, typename B = double>
class Bar
{
    //...
};
...
int main()
{
    Bar<> bar; // use all default type arguments
}
```

### Template specialization

상황에 따라 모든 타입을 위해 똑같은 코드를 적용할 수 없는 경우가 있음<br>
일부 타입에 대해서만 다른 코드를 실행해야할 경우가 있음

이런 경우 특정 타입을 위해 템플릿의 specialization을 정의할 수 있음

해당 타입으로 템플릿을 인스턴스화 할 때, 컴파일러는 그 specilization을 사용해서 클래스를 생성하고,<br>
그외의 타입들에 대해서는 일반적인 템플릿을 사용함

모든 파라미터가 specialized 된 것을 `complete specialization` 이라 부르고<br>
일부 파라미터만 specialized 된 것을 `partial specialization` 이라 부름

```cpp
template <typename K, typename V>
class MyMap{/*...*/};

// partial specialization for string keys
template<typename V>
class MyMap<string, V> {/*...*/};
...
MyMap<int, MyClass> classes; // uses original template
MyMap<string, MyClass> classes2; // uses the partial specialization
```

타입이 유니크 하기만 하면 specializations은 얼마든지 생성할 수 있음<br>
모든 complete/partial specializations은 원본 템플릿과 동일한 네임스페이스에 선언되어야 함

## typename

템플릿의 정의에서, `typename`은 컴파일러에게 unknown 식별자가 타입 임을 알려주는 힌트를 제공

### Syntax

```cpp
typename identifier;
```

### Remarks

만약 템플릿 정의에서 이름이 템플릿 전달인자에 의존적인 이름이면 `typename` 키워드가 필요함<br>
자세한 사항은 [Templates and Name Resolution](https://learn.microsoft.com/en-us/cpp/cpp/templates-and-name-resolution?view=msvc-170) 참고

`typename`은 템플릿 정의나 선언에서 어떤 타입에 대해서도 사용될 수 있음<br>
템플릿 베이스 클래스의 템플릿 전달인자로 사용된것이 아니라면, 베이스 클래스의 리스트에는 허용되지 않음

```cpp
template <class T>
class C1 : typename T::InnerType // Error - typename not allowed.
{};
template <class T>
class C2 : A<typename T::InnerType>  // typename OK.
{};
```

`typename` 키워드는 템플릿 파라미터 리스트의 `class` 위치에도 사용이 가능

```cpp
template<class T1, class T2>...
template<typename T1, typename T2>...
```

### Example

```cpp
// typename.cpp
template<class T> class X
{
   typename T::Y m_y;   // treat Y as a type
};

int main()
{
}
```

## Class Templates

### Member functions of class templates

멤버 함수는 클래스 템플릿의 내부나 외부에 정의될 수 있음<br>
만약 외부에 정의되면, 함수 템플릿처럼 정의됨

```cpp
// member_function_templates1.cpp
template<class T, int i> class MyStack
{
    T*  pStack;
    T StackBuffer[i];
    static const int cItems = i * sizeof(T);
public:
    MyStack( void );
    void push( const T item );
    T& pop( void );
};

template< class T, int i > MyStack< T, i >::MyStack( void )
{
};

template< class T, int i > void MyStack< T, i >::push( const T item )
{
};

template< class T, int i > T& MyStack< T, i >::pop( void )
{
};

int main()
{
}
```

다른 템플릿 클래스 맴버 함수와 동일하게, 생성자의 정의는 템플릿 전달인자를 두번씩 포함함

멤버 함수는 그 자체로 함수 템플릿이며, 추가로 파라미터를 지정할 수 있음

```cpp
// member_templates.cpp
template<typename T>
class X
{
public:
   template<typename U>
   void mf(const U &u);
};

template<typename T> template <typename U>
void X<T>::mf(const U &u)
{
}

int main()
{
}
```

### Nested class templates

템플릿은 클래스나 클래스 템플릿 내부에서 정의될 수도 있음 이 경우, "멤버 템플릿"이 됨<br>
클래스인 멤버 템플릿은 nested class templates이라 불림<br>
함수인 멤버 템플릿은 [Member Function Template](https://learn.microsoft.com/en-us/cpp/cpp/member-function-templates?view=msvc-170)에서 논의됨

Nested class templates은 outer class의 내부 scope의 클래스 템플릿으로 선언됨<br>
감싸고 있는 클래스의 내부나 외부에 선언될 수 있음

아래 예제는 일반 클래스 내부에 nested class template이 선언된 예제임
```cpp
// nested_class_template1.cpp
// compile with: /EHsc
#include <iostream>
using namespace std;

class X
{
   template <class T>
   struct Y
   {
      T m_t;
      Y(T t): m_t(t) { }
   };

   Y<int> yInt;
   Y<char> yChar;

public:
   X(int i, char c) : yInt(i), yChar(c) { }
   void print()
   {
      cout << yInt.m_t << " " << yChar.m_t << endl;
   }
};

int main()
{
   X x(1, 'a');
   x.print();
}
```

```cpp
// nested_class_template2.cpp
// compile with: /EHsc
#include <iostream>
using namespace std;

template <class T>
class X
{
   template <class U> class Y
   {
      U* u;
   public:
      Y();
      U& Value();
      void print();
      ~Y();
   };

   Y<int> y;
public:
   X(T t) { y.Value() = t; }
   void print() { y.print(); }
};

template <class T>
template <class U>
X<T>::Y<U>::Y()
{
   cout << "X<T>::Y<U>::Y()" << endl;
   u = new U();
}

template <class T>
template <class U>
U& X<T>::Y<U>::Value()
{
   return *u;
}

template <class T>
template <class U>
void X<T>::Y<U>::print()
{
   cout << this->Value() << endl;
}

template <class T>
template <class U>
X<T>::Y<U>::~Y()
{
   cout << "X<T>::Y<U>::~Y()" << endl;
   delete u;
}

int main()
{
   X<int>* xi = new X<int>(10);
   X<char>* xc = new X<char>('c');
   xi->print();
   xc->print();
   delete xi;
   delete xc;
}

/* Output:
X<T>::Y<U>::Y()
X<T>::Y<U>::Y()
10
99
X<T>::Y<U>::~Y()
X<T>::Y<U>::~Y()
*/
```


지역 클래스는 멤버 템플릿을 갖는것이 허용되지 않음

### Template friends

클래스 템플릿은 [friend](https://learn.microsoft.com/en-us/cpp/cpp/friend-cpp?view=msvc-170)를 가질 수 있음<br>
클래스, 클래스 템플릿, 함수, 함수 템플릿은 템플릿 클래스의 friend가 될 수 있음<br>
Friends는 클래스 템플릿이나 함수 템플릿의 specializations이 될 수 있음, 그러나 partial specialization은 될수 없음

다음 예제에서 friend 함수는 클래스 템플릿 내부에 함수 템플릿의 형태로 정의 되었음<br>
이 코드는 템플릿의 인스턴스화 때마다 새로운 friend 함수를 생성함<br>
이러한 방식의 생성은 friend 함수가 클래스와 동일하게 같은 템플릿 파라미터에 의존적인 경우 유용함

```cpp
// template_friend1.cpp
// compile with: /EHsc

#include <iostream>
using namespace std;

template <class T> class Array {
   T* array;
   int size;

public:
   Array(int sz): size(sz) {
      array = new T[size];
      memset(array, 0, size * sizeof(T));
   }

   Array(const Array& a) {
      size = a.size;
      array = new T[size];
      memcpy_s(array, a.array, sizeof(T));
   }

   T& operator[](int i) {
      return *(array + i);
   }

   int Length() { return size; }

   void print() {
      for (int i = 0; i < size; i++)
         cout << *(array + i) << " ";

      cout << endl;
   }

   template<class T>
   friend Array<T>* combine(Array<T>& a1, Array<T>& a2);
};

template<class T>
Array<T>* combine(Array<T>& a1, Array<T>& a2) {
   Array<T>* a = new Array<T>(a1.size + a2.size);
   for (int i = 0; i < a1.size; i++)
      (*a)[i] = *(a1.array + i);

   for (int i = 0; i < a2.size; i++)
      (*a)[i + a1.size] = *(a2.array + i);

   return a;
}

int main() {
   Array<char> alpha1(26);
   for (int i = 0 ; i < alpha1.Length() ; i++)
      alpha1[i] = 'A' + i;

   alpha1.print();

   Array<char> alpha2(26);
   for (int i = 0 ; i < alpha2.Length() ; i++)
      alpha2[i] = 'a' + i;

   alpha2.print();
   Array<char>*alpha3 = combine(alpha1, alpha2);
   alpha3->print();
   delete alpha3;
}
/* Output:
A B C D E F G H I J K L M N O P Q R S T U V W X Y Z
a b c d e f g h i j k l m n o p q r s t u v w x y z
A B C D E F G H I J K L M N O P Q R S T U V W X Y Z a b c d e f g h i j k l m n o p q r s t u v w x y z
*/
```

다음 예제는 friend가 template specialization과 연관된 예제임<br>
함수 템플릿 specilization은 원본 함수가 템플릿이 friend이면 자동으로 friend임

```cpp
// template_friend2.cpp
// compile with: /EHsc
#include <iostream>
using namespace std;

template <class T>
class Array;

template <class T>
void f(Array<T>& a);

template <class T> class Array
{
    T* array;
    int size;

public:
    Array(int sz): size(sz)
    {
        array = new T[size];
        memset(array, 0, size * sizeof(T));
    }
    Array(const Array& a)
    {
        size = a.size;
        array = new T[size];
        memcpy_s(array, a.array, sizeof(T));
    }
    T& operator[](int i)
    {
        return *(array + i);
    }
    int Length()
    {
        return size;
    }
    void print()
    {
        for (int i = 0; i < size; i++)
        {
            cout << *(array + i) << " ";
        }
        cout << endl;
    }
    // If you replace the friend declaration with the int-specific
    // version, only the int specialization will be a friend.
    // The code in the generic f will fail
    // with C2248: 'Array<T>::size' :
    // cannot access private member declared in class 'Array<T>'.
    //friend void f<int>(Array<int>& a);

    friend void f<>(Array<T>& a);
};

// f function template, friend of Array<T>
template <class T>
void f(Array<T>& a)
{
    cout << a.size << " generic" << endl;
}

// Specialization of f for int arrays
// will be a friend because the template f is a friend.
template<> void f(Array<int>& a)
{
    cout << a.size << " int" << endl;
}

int main()
{
    Array<char> ac(10);
    f(ac);

    Array<int> a(10);
    f(a);
}
/* Output:
10 generic
10 int
*/
```

Friend 클래스 템플릿이 클래스 템플릿 내부에 선언됨<br>
그 클래스 템플릿은 friend class의 템플릿 전달인자로 사용됨<br>
Friend 클래스 템플릿은 반드시 클래스 템플릿의 외부에 정의되어야 함<br>
Friend 템플릿의 임의의 specialization이나 partial specialization은 또한 원본 클래스 템플릿의 Friend임

```cpp
// template_friend3.cpp
// compile with: /EHsc
#include <iostream>
using namespace std;

template <class T>
class X
{
private:
   T* data;
   void InitData(int seed) { data = new T(seed); }
public:
   void print() { cout << *data << endl; }
   template <class U> friend class Factory;
};

template <class U>
class Factory
{
public:
   U* GetNewObject(int seed)
   {
      U* pu = new U;
      pu->InitData(seed);
      return pu;
   }
};

int main()
{
   Factory< X<int> > XintFactory;
   X<int>* x1 = XintFactory.GetNewObject(65);
   X<int>* x2 = XintFactory.GetNewObject(97);

   Factory< X<char> > XcharFactory;
   X<char>* x3 = XcharFactory.GetNewObject(65);
   X<char>* x4 = XcharFactory.GetNewObject(97);
   x1->print();
   x2->print();
   x3->print();
   x4->print();
}
/* Output:
65
97
A
a
*/
```


### Reuse of Template Parameters

템플릿 파라미터는 템플릿 파라미터 리스트에서 재사용될 수 있음

```cpp
// template_specifications2.cpp

class Y
{
};
template<class T, T* pT> class X1
{
};
template<class T1, class T2 = T1> class X2
{
};

Y aY;

X1<Y, &aY> x1;
X2<int> x2;

int main()
{
}
```
