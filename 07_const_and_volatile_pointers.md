## Const and volatile pointers

- `const`와 `volatile`은 포인터 처리 방법을 변경함
- `const`: 초기화 이후 포인터를 수정할 수 없음
- `volatile`: 사용자의 앱 이외의 곳에서도 값이 수정될 수 있음을 나타냄
  - `volatile` 키워드는 여러 프로세스들에 의해 접근되는 공유 메모리에 객체를 선언하거나, 인터럽트 서비스 루틴과 통신을 위해 글로벌 데이터 영역에 객체를 선언할 때 유용함
  - 컴파일러는 프로그램이 해당 메모리에 접근할 때마다, 값을 reload함
  - 최적화를 급격하게 저하시킴
  - 그러나 객체가 의도치 않게 수정되었을 때, 프로그램의 성능을 예상 가능하도록 보장하는 유일한 방법임


포인터가 가리키는 object를 `const`나 `volatile`로 선언하는 방법

```cpp
const char *cpch;
volatile char *vpch;
```

포인터의 주소 값을 `const`나 `volatile`로 선언하는 방법

```cpp
char * const pchc;
char * volatile pchv;
```

C++ 언어에서는 `const`로 선언된 포인터나 객체의 값의 변경을 허용하도록 만드는 "할당"을 금지하고 있음<br>
할당을 통해서 원래 객체나 오브젝트가 선언된 정보를 유실할 수 있어서, 원래 선언의 의도에 어긋날 수 있음

```cpp
const char cch = 'A';
char ch = 'B';
```

아래의 할당은 허용됨

```cpp
const char *pch1 = &cch;
const char *const pch4 = &cch;
const char *pch5 = &ch;
char *pch6 = &ch;
char *const pch7 = &ch;
const char *const pch8 = &ch;
```

아래 2개는 허용이 안됨
```cpp
char *pch2 = &cch;   // Error
char *const pch3 = &cch;   // Error
```

`pch2`의 경우 `const` 키워드가 없다보니, constant object가 수정될 수 있어서 금지됨<br>
`pch3`의 경우, 오브젝트가 아닌 포인터가 constant라서 동일한 이유로 금지됨


```cpp
*pch1 = 'A';  // Error: object declared const
pch1 = &ch;   // OK: pointer not declared const
*pch2 = 'A';  // OK: normal pointer
pch2 = &ch;   // OK: normal pointer
*pch3 = 'A';  // OK: object not declared const
pch3 = &ch;   // Error: pointer declared const
*pch4 = 'A';  // Error: object declared const
pch4 = &ch;   // Error: pointer declared const
```

`volatile`로 선언된 포인터나 `const`와 `volatile` 둘다로 선언된 포인터도 같은 룰을 따름

`const` 포인터의 경우 종종 다음과 같이 함수 선언시에 사용됨

```cpp
errno_t strcpy_s( char *strDestination, size_t numberOfElements, const char *strSource );
```

- 위 예제에서 3개의 전달인자 중 2개는 포인터로 선언되었음
- `strDestination`는 `const`로 선언되지 않았으므로 함수 내에서 자유롭게 수정이 가능
- `strSource`는 `const`로 선언되었으므로, 함수에 의해 객체가 수정되지는 않음을 보장

> Note
> 기본 변환 중에 `typename *`를 `const typename *`로 변환할 수 있어서<br>
> `strcpy_s` 메소드에 `char *` 형 포인터를 전달할 수 있음<br>
> 그러나 반대로 `const char *`를 const가 없는 함수 전달인자에 전달할 수는 없음

- `const` 포인터를 일반 포인터에 할당은 가능
- 반대는 안됨

```cpp
// const_pointer.cpp
int *const cpObject = 0;
int *pObject;

int main() {
pObject = cpObject;
cpObject = pObject;   // C3892
}
```

객체를 가리키는 포인터를 가리키는 포인터에 대한 예제

```cpp
// const_pointer2.cpp
struct X {
   X(int i) : m_i(i) { }
   int m_i;
};

int main() {
   // correct
   const X cx(10);
   const X * pcx = &cx;
   const X ** ppcx = &pcx;

   // also correct
   X const cx2(20);
   X const * pcx2 = &cx2;
   X const ** ppcx2 = &pcx2;
}
```
