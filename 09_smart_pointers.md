
## Smart pointers

- `std` 네임스페이스의 [<memory>](https://learn.microsoft.com/en-us/cpp/standard-library/memory?view=msvc-170) 헤더 파일에 정의되어 있음
- RAII를 위해 필수
- RAII의 핵심 원칙은 heap-allocated 리소스(동적으로 할당된 메모리, 시스템 오브젝트의 핸들 등)의 소유권을 stack-allocated 오브젝트에게 줌으로써, 파괴자에서 해당 리소스를 delete/free 하거나, clean up 할 수 있도록 하는 것임
- 만약 원시 포인터를 사용중이라면, 즉시 스마트 포인터로에게 전달할 것
- 모던 C++에서는 원시포인터는 성능이 크리티컬 하거나, 소유권에 대한 혼동이 없는 헬퍼 함수, 또는 제한된 범위를 가진 작은 코드 블럭에서만 사용됨

```cpp
void UseRawPointer()
{
    // Using a raw pointer -- not recommended.
    Song* pSong = new Song(L"Nothing on You", L"Bruno Mars");

    // Use pSong...

    // Don't forget to delete!
    delete pSong;   
}

void UseSmartPointer()
{
    // Declare a smart pointer on stack and pass it the raw pointer.
    unique_ptr<Song> song2(new Song(L"Nothing on You", L"Bruno Mars"));

    // Use song2...
    wstring s = song2->duration_;
    //...

} // song2 is deleted automatically here.
```

- 위 예에서 스마트 포인터는 stack에 정의한 클래스 템플릿
- heap-allocated 오브젝트를 가리키는 원시 포인터를 이용하여 초기화 했음
- 스마트 포인터가 초기화되고 나면, 원시포인터를 소유함
- 소유한다는 의미는 스마트 포인터가 원시포인터가 가리키고 있는 메모리를 삭제할 책임을 갖는다는 뜻임
- 스마트 포인터가 stack에 선언되었기 때문에, 스마트 포인터가 범위를 벗어나거나, 심지어 예외가 발생하더라도, 파괴자가 호출됨
- 포인터 연산자인 `->` 나 `*`를 사용해서 스마트 포인터가 가지고 있는 원시 포인터에 접근 가능


> C++의 스마트 포인터는 C#의 객체 생성을 닮아 있음
> 우리는 객체를 생성하지만, 해당 객체의 삭제는 시스템이 알아서 적절한 시점에 처리함
> 한가지 차이가 있다면, C++에서는 백그라운드에서 garbage collector가 돌지는 않음
> 그래서 C++ 방식의 런타임 환경이 더 빠르고 효율적임

> **중요**
> 항상 스마트포인터 생성을 별도의 라인으로 작성할 것
> 파라미터 리스트 안에서 작성해서 특정 파라미터 할당 룰에 의해, 리소스 leak이 발생하지 않도록 할 수 있음

```cpp
class LargeObject
{
public:
    void DoSomething(){}
};

void ProcessLargeObject(const LargeObject& lo){}
void SmartPointerDemo()
{    
    // Create the object and pass it to a smart pointer
    std::unique_ptr<LargeObject> pLarge(new LargeObject());

    //Call a method on the object
    pLarge->DoSomething();

    // Pass a reference to a method.
    ProcessLargeObject(*pLarge);

} //pLarge is deleted automatically when function block goes out of scope.
```

- 스마트 포인터는 성능과 메모리 두가지 측면 모두에서 최대한 효율적으로 설계되었음
- `unique_ptr`안에 있는 데이터 멤버만 캡슐화 됨
- 이 의미는 `unique_ptr`가 원래의 포인터와 크기가 동일하다는 의미임(4 or 8 바이트임)
- 캡슐화된 포인터를 스마트 포인터의 overloaded된 `*`와 `->`로 접근하는 경우에도, 원시포인터의 메소드로 접근하는 것 대비 크게 느리지 않음
- 스마트 포인터는 자체적인 멤버 함수로 `.`을 가지고 있음
- 이 멤버 함수를 활용하여 포인터의 소유권을 reset할 수 있음
- 만약 스마트 포인터가 scope을 벗어나기 전에, 스마트 포인터가 소유하고 있는 메모리를 해제하고 싶을 경우 유용함

```cpp
void SmartPointerDemo2()
{
    // Create the object and pass it to a smart pointer
    std::unique_ptr<LargeObject> pLarge(new LargeObject());

    //Call a method on the object
    pLarge->DoSomething();

    // Free the memory before we exit function block.
    pLarge.reset();

    // Do some other work...

}
```

- 스마트 포인터는 `get`이라는 멤버 함수를 통해 원시 포인터에 직접 접근할수 있음
- `CComPtr`은 public `p` 클래스 멤버를 가지고 있음
- 이렇게 원시 포인터에 대한 직접 접근을 제공함으로써, 스마트 포인터의 메모리 관리 장점을 누리면서도, 스마트 포인터를 지원하지 않는 코드에 원시 포인터를 전달할 수 있음


```cpp
void SmartPointerDemo4()
{
    // Create the object and pass it to a smart pointer
    std::unique_ptr<LargeObject> pLarge(new LargeObject());

    //Call a method on the object
    pLarge->DoSomething();

    // Pass raw pointer to a legacy API
    LegacyLargeObjectFunction(pLarge.get());    
}
```

## 스마트 포인터의 종류

### C++ Standard Library smart pointers

#### `unique_ptr`
- 원시포인터에 대해 오직 하나의 owner만 허용
- 특별히 `shared_ptr`이 필요한 경우가 아니라면 POCO(plain old C++ objects)에 대한 기본 선택지로 사용할 것
- 새로운 owner에게 이동될 수 있으나, 복사나 공유는 되지 않음
- `auto_ptr`은 deprecated 되었으므로 이것으로 대체할 것
- `boost:scoped_ptr`과 비교할 때, `unique_ptr`은 더 작고 효율적임
- 포인터 하나의 크기이면서 동시에 `rvalue` references를 지원해서 C++ 표준 라이브러리 컬렉션에 대해 더빠른 삽입과 조회를 제공함


> 참고: Rvalue / L value: https://husk321.tistory.com/244

#### `shared_ptr`
- 참조 횟수를 세는 스마트 포인터
- 하나의 원시 포인터에 대해 여러명의 소유자를 만들고 싶은 경우 사용
- 예를 들어, 어떤 컨테이너로부터 포인터의 복사값을 반환하면서도, 여전히 원본은 유지하고 싶은 경우
- 원시 포인터는 모든 `shared_ptr`가 범위를 벗어나거나, 소유권을 포기하기 전까지는 삭제되지 않음
- 크기는 2개의 포인터 만큼의 크기임: 하나는 객체를 위해, 다른 하나는 reference count를 담는 control block을 위해 사용

#### `weak_ptr`
- `shared_ptr`과 함께 사용하는 특별한 스마트 포인터
- `weak_ptr`은 하나 이상의 `shared_ptr` 인스턴스에 의해 소유된 객체에 접근하는데 사용
- 단, reference count를 증가시키지 않음
- 특정 객체를 관찰하고 싶으나, 계속 살아있도록(reference count를 증가시켜서) 하고 싶지 않은 경우 사용
- 특정 상황에서, `shared_ptr`간의 순환 참조를 피하기 위해 필요함
