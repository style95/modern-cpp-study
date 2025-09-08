# Templates

## Function Templates

서로 다른 타입에 대해 동작하는 함수 패밀리를 정의할 수 있음

```cpp
// function_templates1.cpp
template< class T > void MySwap( T& a, T& b ) {
   T c(a);
   a = b;
   b = c;
}
int main() {
}
```

위 예제에서 a와 b의 타입은 컴파일 타임에 알 수 있기 때문에,<br>
타입이 다른 종류를 swap하는 것을 막을 수 있음

이에 따라 함수 템플릿이 실제로는 void 포인터를 이용한 구체화된 함수를 사용함에도,<br>
템플릿은 typesafe함

```cpp
int j = 10;
int k = 18;
CString Hello = "Hello, Windows!";
MySwap( j, k );          //OK
MySwap( j, Hello );      //error
```

함수 템플릿의 전달인자를 명시적으로 특정할 수도 있음

```cpp
// function_templates2.cpp
template<class T> void f(T) {}
int main(int j) {
   f<char>(j);   // Generate the specialization f(char).
   // If not explicitly specified, f(int) would be deduced.
}
```

## Function Template Instantiation

함수 템플릿이 각각의 타입을 위해 처음으로 호출되면, 컴파일러는 instantiation을 만듬<br>
instantiation 각 타입을 위한 구체화된 버전의 함수 템플릿임<br>
해당 타입을 위한 함수가 호출될 때마다, 이 instantiaion이 호출됨<br>
심지어 서로다른 모듈에 동일한 instations이 여러개 존재한다 하더라도, 실행파일에는 한 copy의 instantiation만 존재함

아래와 같이, 함수 템플릿은 특정 타입을 위해 명시적으로 instantiated 될 수 있음

```cpp
// function_template_instantiation.cpp
template<class T> void f(T) { }

// Instantiate f with the explicitly specified template.
// argument 'int'
//
template void f<int> (int);

// Instantiate f with the deduced template argument 'char'.
template void f(char);
int main()
{
}
```

## Explicit instantiation

특정 템플릿 클래스나 함수를, 실제로 코드 내에서 사용하지 않더라도 명시적으로 instantition 할 수 있음
이런 방식은 템플릿을 사용하는 라이브러리 파일(`.lib`)을 만들 때 유용한데, uninstantiated 템플릿의 정의는 오브젝트 파일(`.obj`)에 포함되지 않기 때문임

### Examples

아래의 코드는 `MyStack`을 int 변수 6개를 위해 인스턴스화 함<br>
이 구문은 별도의 오브젝트를 위한 공간을 할당하지 않고도 `MyStack`의 인스턴스를 만듦

```cpp
template class MyStack<int, 6>;
```

아래 예제는 오직 생성자 멤버 함수만을 인스턴스화 함
```cpp
template MyStack<int, 6>::MyStack( void );
```


`extern` 키워드를 사용하여 멤버들이 자동으로 인스턴스화 되는 것을 방지할 수 있음

```cpp
extern template class MyStack<int, 6>;
```

또는 특정 멤버가 인스턴스화 되는 것을 막을 수 있음

```cpp
extern template MyStack<int, 6>::MyStack( void );
```

`extern` 키워드를 통해 우리는 컴파일러가 하나 이상의 오브젝트 모듈에 동일한 인스턴스를 만드는 것을 막을 수 있음<br>
만약 함수가 호출된다면, 적어도 링크된 모듈에는 명시적 템플릿 파라미터로 구체화된 함수 인스턴스가 있어야함<br>
그렇지 않으면 프로그램이 빌드될 때, linker 에러가 발생

> Note
> `extern` 키워드는 오직 클래스 바디의 외부에 정의된 멤버함수에만 적용됨
> 만약 함수가 클래스 정의 내부에 정이되어 있다면, 이건 인라인 함수로 인식되어 항상 인스턴스화 됨

## Explicit Specialization of Function Templates

함수 템플릿으로, 특정 타입을 위한 명시적인 구체화 버전을 정의할 수 있음

```cpp
template<> void MySwap(double a, double b);
```

이렇게 함으로써 `double` 변수를 위한 다른 함수를 선언을 할 수 있음<br>
다른 비 템플릿 함수와 동일하게 일반적인 타입 변환이 적용됨 (ex: float을 double로 promoting하는 등)

```cpp
// explicit_specialization.cpp
template<class T> void f(T t)
{
};

// Explicit specialization of f with 'char' with the
// template argument explicitly specified:
//
template<> void f<char>(char c)
{
}

// Explicit specialization of f with 'double' with the
// template argument deduced:
//
template<> void f(double d)
{
}
int main()
{
}
```

## Partial ordering of function templates (C++)

함수호출의 전달인자 리스트에 맞는 여러개의 함수 템플릿이 존재할 수 있음<br>
C++은 이런 경우를 위해 어떤 함수가 호출되어야하는 지를 나타내는 부분 순서(partial ordering)를 정의할 수 있음<br>
컴파일러는 이용 가능한 함수 템플릿 중, 가장 구체화된 함수를 선택함<br>
예를 들어, 타입인자 `T`를 받는 함수이고, 다른 함수는 `T*`를 받는 함수가 존재한다면, `T*` 버전이 더 구체화된 버전임<br>
전달인자가 포인터 타입이면 두 경우에 모두 적합하더라도 `T*` 버전이 `T` 버전보다 선호됨

다음의 프로세스를 통해 어떤 함수가 더 구체화되었는지 정할 수 있음

1. 2개의 함수 템플릿 `T1`과 `T2`가 있음
2. 파라미터 `T1`을 가상의 유니크 타입인 `X`로 대체
3. `T1`의 파라미터 리스가 `T2`의 파라미터 리스트에도 유효한지 확인, 암시적 변환은 무시
4. 동일한 과정을 `T1` 과 `T2` 에 대해 반대로도 수행
5. 만약 한 템플릿의 전달인자 리스트가 다른 템플릿을 위해 유효하나, 변환은 불가능 하다면, 그 템플릿은 덜 구체화된 것으로 결정,
만약 두 템플릿이 모두 서로를 위해 유효한 전달인자를 형성한다면, 둘은 동일하게 구체화되어 있고, 호출시에 모호한 호출이 됨
6. 다음의 룰을 사용
   - 특정한 타입에 대해 구체화된 템플릿은 일반 템플릿보다 더 구체화 됨
   - `T*`을 갖는 템플릿은 `T`를 갖는 템플릿보다 더 구체화 됨. 이는 가상의 타입 `X*`는 `T` 전달인자에 대해서는 유효하나 `X`는 `T*`에 대해서 유효하지 않음
   - `const T`는 `T` 보다 더 구체화 됨. `const X`는 `T` 전달인자에 대해 유효하나, `X`는 `const T`에 대해 유효하지 않음
   - `const T*`는 `T*` 보다 더 구체화 됨. `const X*`는 `T*` 전달인자에 대해 유효하나, `X*`는 `const T*`에 대해 유효하지 않음

### Example

```cpp
// partial_ordering_of_function_templates.cpp
// compile with: /EHsc
#include <iostream>

template <class T> void f(T) {
   printf_s("Less specialized function called\n");
}

template <class T> void f(T*) {
   printf_s("More specialized function called\n");
}

template <class T> void f(const T*) {
   printf_s("Even more specialized function for const T*\n");
}

int main() {
   int i =0;
   const int j = 0;
   int *pi = &i;
   const int *cpi = &j;

   f(i);   // Calls less specialized function.
   f(pi);  // Calls more specialized function.
   f(cpi); // Calls even more specialized function.
   // Without partial ordering, these calls would be ambiguous.
}
```

### Output

```bash
Less specialized function called
More specialized function called
Even more specialized function for const T*
```

## Member function templates

멤버 템플릿은 멤버 함수 템플릿과 nested 클래스 템플릿 둘다를 일컫는 말임<br>
멤버 함수 템플릿은 클래스나 클래스 템플릿의 멤버인 함수 템플릿을 말함

멤버 함수는 여러 컨텍스트상 함수 템플릿일 수 있음<br>
클래스 템플릿의 모든 함수는 generic임 그러나 멤버 템플릿이나 멤버 함수 템플릿이라고 일컫어지지 않음<br>
만약 이런 멤버 함수들이 자신만의 템플릿 전달인자를 취한다면 멤버 함수 템플릿으로 여겨짐

### Example: Declare member function templates

비템플릿 클래스 또는 클래스 템플릿의 멤버 함수 템플릿은 해당 템플릿 매개변수를 사용하여 함수 템플릿으로 선언됨

```cpp
// member_function_templates.cpp
struct X
{
   template <class T> void mf(T* t) {}
};

int main()
{
   int i;
   X* x = new X();
   x->mf(&i);
}
```

### Example: Member function template of a class template

클래스 템플릿의 멤버함수 템플릿 예제

```cpp
// member_function_templates2.cpp
template<typename T>
class X
{
public:
   template<typename U>
   void mf(const U &u)
   {
   }
};

int main()
{
}
```

### Example: Define member templates outside class

```cpp
// defining_member_templates_outside_class.cpp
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

### Example: Templated user-defined conversion

지역 클래스는 멤버 템플릿을 가질수 없음

멤버함수 템플릿은 virtual일 수 없음<br>
또한 베이스 클래스의 virtual 함수와 동일한 이름으로 선언 되었을 때, 베이스 클래스의 virtual 함수를 override 할수 없음

다음 예제는 사용자 정의 변환을 나타냄
```cpp
// templated_user_defined_conversions.cpp
template <class T>
struct S
{
   template <class U> operator S<U>()
   {
      return S<U>();
   }
};

int main()
{
   S<int> s1;
   S<long> s2 = s1;  // Convert s1 using UDC and copy constructs S<long>.
}
```

## Template Specialization (C++)

클래스 템플릿은 부분적으로 구체화될 수 있고, 그럼에도 여전히 결과 클래스는 템플릿임<br>
부분 구체화는 템플릿 코드가 특정 타입을 위해 부분적으로 다르게 정의될 수 있도록 함

예를 들면 다음과 같은 경우임

- 템플릿은 여러 개의 타입을 가지나 그중 일부만 구체화되어야하는 경우, 구체화되지 않은 나머지 타입들에 대해 여전히 템플릿임
- 템플릿의 타입은 하나이나 포인터, 참조, 멤버에 대한 포인터, 함수에 대한 포인터 등에 대해 구체화가 되어야하는 경우, 구체화 자체는 여전히 포인터나 참조 타입에 대해 템플릿임

### Example: Partial specialization of class templates

```cpp
// partial_specialization_of_class_templates.cpp
#include <stdio.h>

template <class T> struct PTS {
   enum {
      IsPointer = 0,
      IsPointerToDataMember = 0
   };
};

template <class T> struct PTS<T*> {
   enum {
      IsPointer = 1,
      IsPointerToDataMember = 0
   };
};

template <class T, class U> struct PTS<T U::*> {
   enum {
      IsPointer = 0,
      IsPointerToDataMember = 1
   };
};

struct S{};

int main() {
   printf_s("PTS<S>::IsPointer == %d \nPTS<S>::IsPointerToDataMember == %d\n",
           PTS<S>::IsPointer, PTS<S>:: IsPointerToDataMember);
   printf_s("PTS<S*>::IsPointer == %d \nPTS<S*>::IsPointerToDataMember == %d\n"
           , PTS<S*>::IsPointer, PTS<S*>:: IsPointerToDataMember);
   printf_s("PTS<int S::*>::IsPointer == %d \nPTS"
           "<int S::*>::IsPointerToDataMember == %d\n",
           PTS<int S::*>::IsPointer, PTS<int S::*>::
           IsPointerToDataMember);
}
```

> Note: `S::*` S의 멤버함수에 대한 포인터 타입


#### Output
```bash
PTS<S>::IsPointer == 0
PTS<S>::IsPointerToDataMember == 0
PTS<S*>::IsPointer == 1
PTS<S*>::IsPointerToDataMember == 0
PTS<int S::*>::IsPointer == 0
PTS<int S::*>::IsPointerToDataMember == 1
```

### Example: Partial specialization for pointer types

만약 타입 `T`를 받는 템플릿 컬렉션 클래스가 있다면, `T*` 포인터 타입에 대해 구체화를 만들수 있음<br>

아래 예제는 `T*`타입에 대한 구체화를 만들어서, NULL 체크를 하고 있음

```cpp
// partial_specialization_of_class_templates2.cpp
// compile with: /EHsc
#include <iostream>
using namespace std;

// Original template collection class.
template <class T> class Bag {
   T* elem;
   int size;
   int max_size;

public:
   Bag() : elem(0), size(0), max_size(1) {}
   void add(T t) {
      T* tmp;
      if (size + 1 >= max_size) {
         max_size *= 2;
         tmp = new T [max_size];
         for (int i = 0; i < size; i++)
            tmp[i] = elem[i];
         tmp[size++] = t;
         delete[] elem;
         elem = tmp;
      }
      else
         elem[size++] = t;
   }

   void print() {
      for (int i = 0; i < size; i++)
         cout << elem[i] << " ";
      cout << endl;
   }
};

// Template partial specialization for pointer types.
// The collection has been modified to check for NULL
// and store types pointed to.
template <class T> class Bag<T*> {
   T* elem;
   int size;
   int max_size;

public:
   Bag() : elem(0), size(0), max_size(1) {}
   void add(T* t) {
      T* tmp;
      if (t == NULL) {   // Check for NULL
         cout << "Null pointer!" << endl;
         return;
      }

      if (size + 1 >= max_size) {
         max_size *= 2;
         tmp = new T [max_size];
         for (int i = 0; i < size; i++)
            tmp[i] = elem[i];
         tmp[size++] = *t;  // Dereference
         delete[] elem;
         elem = tmp;
      }
      else
         elem[size++] = *t; // Dereference
   }

   void print() {
      for (int i = 0; i < size; i++)
         cout << elem[i] << " ";
      cout << endl;
   }
};

int main() {
   Bag<int> xi;
   Bag<char> xc;
   Bag<int*> xp; // Uses partial specialization for pointer types.

   xi.add(10);
   xi.add(9);
   xi.add(8);
   xi.print();

   xc.add('a');
   xc.add('b');
   xc.add('c');
   xc.print();

   int i = 3, j = 87, *p = new int[2];
   *p = 8;
   *(p + 1) = 100;
   xp.add(&i);
   xp.add(&j);
   xp.add(p);
   xp.add(p + 1);
   delete[] p;
   p = NULL;
   xp.add(p);
   xp.print();
}
```

#### Output

```bash
10 9 8
a b c
Null pointer!
3 87 8 100
```


### Example: Define partial specialization so one type is `int`

```cpp
// partial_specialization_of_class_templates3.cpp
// compile with: /EHsc
#include <iostream>
using namespace std;

template <class Key, class Value> class Dictionary {
   Key* keys;
   Value* values;
   int size;
   int max_size;
public:
   Dictionary(int initial_size) :  size(0) {
      max_size = 1;
      while (initial_size >= max_size)
         max_size *= 2;
      keys = new Key[max_size];
      values = new Value[max_size];
   }
   void add(Key key, Value value) {
      Key* tmpKey;
      Value* tmpVal;
      if (size + 1 >= max_size) {
         max_size *= 2;
         tmpKey = new Key [max_size];
         tmpVal = new Value [max_size];
         for (int i = 0; i < size; i++) {
            tmpKey[i] = keys[i];
            tmpVal[i] = values[i];
         }
         tmpKey[size] = key;
         tmpVal[size] = value;
         delete[] keys;
         delete[] values;
         keys = tmpKey;
         values = tmpVal;
      }
      else {
         keys[size] = key;
         values[size] = value;
      }
      size++;
   }

   void print() {
      for (int i = 0; i < size; i++)
         cout << "{" << keys[i] << ", " << values[i] << "}" << endl;
   }
};

// Template partial specialization: Key is specified to be int.
template <class Value> class Dictionary<int, Value> {
   int* keys;
   Value* values;
   int size;
   int max_size;
public:
   Dictionary(int initial_size) :  size(0) {
      max_size = 1;
      while (initial_size >= max_size)
         max_size *= 2;
      keys = new int[max_size];
      values = new Value[max_size];
   }
   void add(int key, Value value) {
      int* tmpKey;
      Value* tmpVal;
      if (size + 1 >= max_size) {
         max_size *= 2;
         tmpKey = new int [max_size];
         tmpVal = new Value [max_size];
         for (int i = 0; i < size; i++) {
            tmpKey[i] = keys[i];
            tmpVal[i] = values[i];
         }
         tmpKey[size] = key;
         tmpVal[size] = value;
         delete[] keys;
         delete[] values;
         keys = tmpKey;
         values = tmpVal;
      }
      else {
         keys[size] = key;
         values[size] = value;
      }
      size++;
   }

   void sort() {
      // Sort method is defined.
      int smallest = 0;
      for (int i = 0; i < size - 1; i++) {
         for (int j = i; j < size; j++) {
            if (keys[j] < keys[smallest])
               smallest = j;
         }
         swap(keys[i], keys[smallest]);
         swap(values[i], values[smallest]);
      }
   }

   void print() {
      for (int i = 0; i < size; i++)
         cout << "{" << keys[i] << ", " << values[i] << "}" << endl;
   }
};

int main() {
   Dictionary<const char*, const char*> dict(10);
   dict.print();
   dict.add("apple", "fruit");
   dict.add("banana", "fruit");
   dict.add("dog", "animal");
   dict.print();

   Dictionary<int, const char*> dict_specialized(10);
   dict_specialized.print();
   dict_specialized.add(100, "apple");
   dict_specialized.add(101, "banana");
   dict_specialized.add(103, "dog");
   dict_specialized.add(89, "cat");
   dict_specialized.print();
   dict_specialized.sort();
   cout << endl << "Sorted list:" << endl;
   dict_specialized.print();
}
```

#### Output

```bash
{apple, fruit}
{banana, fruit}
{dog, animal}
{100, apple}
{101, banana}
{103, dog}
{89, cat}

Sorted list:
{89, cat}
{100, apple}
{101, banana}
{103, dog}
```

## Templates and Name Resolution

템플릿의 정의에 이름은 세 종류가 있음

- 지역적으로 정의된 이름, 템플릿의 이름 그 자체와 템플릿 내부에 정의된 이름
- 템플릿의 정의 외부를 둘러싼 범위의 이름
- 템플릿 전달인자에 어떤방식으로든 의존하고 있는 이름, 종속 이름(dependent names)으로 불림

처음 두 이름은 함수와 클래스 스콥과 연관이 있지만, 템플릿 정의의 경우 종속 이름으로 인해 추가되는 복잡성을 처리하기 위한 특별한 룰이 필요<br>
이유는 컴파일러는 템플릿이 인스턴스화 되기전까지는 이러한 이름들에 대해 정보가 없기 때문이고, 어떤 템플릿 전달인자가 사용되느냐에 따라 완전히 다른 타입이 되기 때문<br>
비종속 이름의 경우 일반적인 룰을 따르고 템플릿 정의 시점에 조회됨<br>
템플릿 전달인자에 독립적인 이름은 모든 템플릿 구체화에 대해 한번 조회됨<br>
종속 이름은 템플릿이 인스턴스화될 때까지 조회되지 않으며, 각 구체화에 대해 별도로 조회됨

타입은 템플릿 전달인자에 의존적이면 의존 타입임.<br>
특히 타입은 의존적인데 만약 이것이,

- 템플릿 전달인자 그 자체이거나

```cpp
T
```

- 의존적인 타입을 포함한 정규화된 이름(qualified name)이거나

```cpp
T::myType
```

- 정규화되지 않은 부분이 종속 타입인 정규화된 이름이거나

```cpp
N::T
```

- 베이스 타입이 종속 타입인, const나 volatile 타입인 경우
```cpp
const T
```

- 의존 타입에 기반을 둔 포인터, 참조, 배열, 또는 함수 포인터인 경우

```cpp
T *, T &, T [10], T (*)()
```

- 크기가 템플릿 파라미터에 기반을 둔 배열

```cpp
template <int arg> class X {
int x[arg] ; // dependent type
}
```

- 템플릿 타입이 템플릿 파라미터로부터 만들어지는 경우,

```cpp
T<int>, MyTemplate<T>
```

### Type Dependence and Value Dependence

- 템플릿 파라미터에 종속된 이름과 표현식은 템플릿 파라미터가 타입 파라미터인지, 값 파라미터인지에 따라 타입 종속 또는 값 종속으로 분류됨
- 템플릿 파라미터에 종속된 타입을 사용한 템플릿 내부에 선언된 식별자들은 모두 값 종속으로 여겨지며, 값 종속 표현식에 의해 초기화된 정수형(integral) 타입 또는 열거형(enumeration) 타입으로 여겨짐
- 타입 종속 또는 값 종속 표현식은 타입 종속 또는 값 종속 변수가 연관된 표현식을 말함
- 이러한 표현식은 템플릿에 사용되는 매개변수에 따라 의미가 다를 수 있음

## Name Resolution for Dependent Types

`typename` 키워드를 사용해서 컴파일러에게 템플릿 정의에 사용된 qualified names이, 해당 qualified name이 type을 식별하는데 사용된다는 것을 알려줌

```cpp
// template_name_resolution1.cpp
#include <stdio.h>
template <class T> class X
{
public:
   void f(typename T::myType* mt) {}
};

class Yarg
{
public:
   struct myType { };
};

int main()
{
   X<Yarg> x;
   x.f(new Yarg::myType());
   printf("Name resolved by using typename keyword.");
}
```

```bash
Name resolved by using typename keyword.
```

종속 이름을 조회는 템플릿 정의 컨텍스트와 템플릿 인스턴스화 컨텍스트 둘다에서 이름을 검사함<br>
아래 예제에서는, 템플릿 정의 컨텍스트에서 `myFunction(char)`를 찾게됨<br>
템플릿 인스턴스화는 `main`함수에서 일어나며, 따라서 인스턴스화가 일어나는 시점에야 `MyNamespace:myFunction`이 보여지고 선택됨<br>
만약 `MyNamespace:myFunction`이 다른 이름으로 변경되면 `myFunction(char)`가 사용될 것임

모든 이름은 종속 이름인 것처럼 확인되나, 충돌 가능성이 있는 경우는 fully qualified 이름을 사용하는 것이 좋음

```cpp
// template_name_resolution2.cpp
// compile with: /EHsc
#include <iostream>
using namespace std;

void myFunction(char)
{
   cout << "Char myFunction" << endl;
}

template <class T> class Class1
{
public:
   Class1(T i)
   {
      // If replaced with myFunction(1), myFunction(char)
      // will be called
      myFunction(i);
}
};

namespace MyNamespace
{
   void myFunction(int)
   {
      cout << "Int MyNamespace::myFunction" << endl;
   }
};

using namespace MyNamespace;

int main()
{
   Class1<int>* c1 = new Class1<int>(100);
}
```

```bash
Int MyNamespace::myFunction
```

### Template Disambiguation

Visual Studio 2012는 `template` 키워드를 사용해서 disambiguation(명확화?)을 할 때, C++98/03/11 표준 룰을 이용하도록 강제함<br>
아래 예제에서는 Visual Studio 2010이 부적합한 줄과 적합한 줄 모두를 허용<br>
Visual Studio 2012에서는 적합한 줄만 허용됨

```cpp
#include <iostream>
#include <ostream>
#include <typeinfo>
using namespace std;

template <typename T> struct Allocator {
    template <typename U> struct Rebind {
        typedef Allocator<U> Other;
    };
};

template <typename X, typename AY> struct Container {
    #if defined(NONCONFORMANT)
        typedef typename AY::Rebind<X>::Other AX; // nonconformant
    #elif defined(CONFORMANT)
        typedef typename AY::template Rebind<X>::Other AX; // conformant
    #else
        #error Define NONCONFORMANT or CONFORMANT.
    #endif
};

int main() {
    cout << typeid(Container<int, Allocator<float>>::AX).name() << endl;
}
```

Disambiguation 룰에 대한 적합성은 필요함 왜냐하면 C++은 기본적으로 `AY::Rebind`를 템플릿으로 가정하지 않음<br>
따라서 컴파일러는 이어지는 `<`를 작은(less-than) 연산자로 인식함<br>
컴파일러가 `Rebind`를 템플릿으로 인지해야 `<`를 꺽쇠괄호로 올바르게 파싱할 수 있음

```cpp
X: int
AY: Allocator<float>
Allocator<float>::Rebind<int>::Other AX;
Allocator<float>::Rebind<int>::Allocator<int>;
```

#### Ref
- [typeid](https://en.cppreference.com/w/cpp/language/typeid)
