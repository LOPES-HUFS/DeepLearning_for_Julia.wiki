---
>글을 시작하기에 앞서 이 포스트는 Allen Downey, Ben Lauwens의 저서인 Think Julia: How to Think Like a Computer Scientist 를 바탕으로 작성된 글임을 알려드립니다.

## 사례 연구: 인터페이스 디자인

이번 장에서는 함수들을 설계하는 과정들을 볼 수 있는 사례 연구를 살펴볼 것이다.

연구를 진행하기 위해서는 그림을 생성하는 거북이 그래픽(turtle graphics)을 사용해야 한다. 거북이 그래픽은 표준 라이브러리에 포함되어 있지 않기 때문에 해당 모듈을 줄리아 설정에 추가해야 한다.

### 거북이

모듈(module)은 관련 함수들을 모아 놓은 파일이다. 줄리아는 표준 라이브러리에 일부 모듈을 제공하고 있으며, 따른 패키지들도 모듈로 추가할 수 있다. 

패키지를 추가하는 방법은 다음과 같다. 먼저 REPL 창에 엔터 키를 눌러서 시작한다. 이후 REPL에서 `]`를 입력하면 패키지 설정 모드로 변환된다. 거북이 그래픽을 사용하기 위해서는 아래의 코드를 입력한다.

```Julia
(v1.0) pkg> add https://github.com/BenLauwens/ThinkJulia.jl
```

모듈에서 함수를 사용하려면 먼저 `using`을 사용하여 모듈을 가져와야 한다. 

```Julia
julia> using ThinkJulia
julia> 🐢 = Turtle()
Luxor.Turtle(0.0, 0.0, true, 0.0, (0.0, 0.0, 0.0))
```

 `ThinkJulia` 모듈은 `Luxor.Turtle`이라는 객체를 생성하는 `Turtle`함수를 제공하며, 해당 객체는 `🐢`라는 변수에 할당된다. 

거북이를 만든 후에는 함수를 호출하여 거북이를 이동할 수 있다. 예를 들어 거북이를 앞으로 움직이려면 다음과 같은 코드를 입력하면 된다. 

```Julia
@svg begin
    forward(🐢, 100)
end
```

`@svg` 키워드는 SVG그림을 그리는 매크로를 실행한다. 매크로는 줄리아의 고급 기능 중 하나이다.
`forword`의 인수는 🐢와 픽셀 단위의 거리이므로 실제 크기는 각자 디스플레이에 따라 결정된다.
거북이와 함께 호출할 수 있는 다른 함수로는 거북이를 회전시키는 `turn`이 있으며, 해당 함수의 첫 번째 인수는 🐢가, 두 번째 인수에는 회전 각도가 들어간다.

또한 각각의 거북이듣은 내리거나 올릴 수 있는 펜을 잡고 있다. 펜을 내린다면 거북이가 움직였던 경로들을 남기며, 반대로 펜을 올리면 경로들을 남기지 않는다. 즉, 펜이 내려간 상태에서 거북이가 앞으로 움직이면 거북이가 앞으로 간 경로가 남겨지는 것이다. 이런 함수를 `penup`, `pendown`이라고 부른다.

```Julia
🐢 = Turtle()
@svg begin
    forward(🐢, 100)
    turn(🐢, -90)
    forward(🐢, 100)
end
```

### 간단한 반복

다음과 같이 한번 써보자.

```Julia
🐢 = Turtle()
@svg begin
    forward(🐢, 100)
    turn(🐢, -90)
    forward(🐢, 100)
    turn(🐢, -90)
    forward(🐢, 100)
    turn(🐢, -90)
    forward(🐢, 100)
end
```

위의 예시는 사각형을 그리는 코드이다.
우리는 `for`문을 사용하여 위의 예시와 같은 똑같은 작업을 더 간단하게 수행할 수 있다.

```Julia
julia> for i in 1:4
          println("Hello!")
       end
Hello!
Hello!
Hello!
Hello!
```

해당 예시는 `for`문의 가장 간단한 예시이다. `for`문에 대한 자세한 내용은 다른 장에서 더 살펴볼 예정이다. 
지금부터 위의 간단한 `for`문을 이용해서 사각형을 그려보자.
 ```Julia
🐢 = Turtle()
@svg begin
    for i in 1:4
        forward(🐢, 100)
        turn(🐢, -90)
    end
end
```

`for`문의 문법은 함수를 정의하는 것과 비슷하다. 헤더(header)와 본문이 있으며, 마지막에는 키워드 `end`를 사용한다. 본문에는 여러 개의 명령문들이 포함된다. 

또한 `for`문은 본문을 헤더에 지정된 수만큼 반복하므로 루프(loop)라고도 부른다. 위의 예시의 경우는 4번 반복 실행한다.


### 예시 풀어보기

이번 장에서는 거북이를 사용하여 여러 가지 연습을 해볼 것이다. 

-거북이를 `t` 매개 변수로 사용하는 `square` 함수를 작성하시오.

```Julia
function square()
       t=Turtle()
       @svg begin
           for i in 1:4
               forward(t,100)
               turn(t,-90)
           end
       end
       end
```

-`t`를 `sqaure`의 인수로 전달하는 함수를 작성한 후, 매크로를 실행하시오.

```Julia
function square(t)
           for i in 1:4
               forward(t,100)
               turn(t,-90)
           end
       end
🐢=Turtle()
@svg begin
           square(🐢)
       end
```

-변의 길이가 `len`이 되도록 본문을 수정한 후, `len`이라는 다른 매개 변수를 `square`에 추가하시오. 

```Julia
function square(t, len)
           for i in 1:4
               forward(t, len)
               turn(t, -90)
           end
       end
@svg begin
           square(🐢,200)
       end
```

-`square`의 복사본을 만들고 이름을 `polygon`으로 변경하시오. 그 후 새로운 매개변수 `n`을 추가하고 본문을 수정하시오. (n의 외부각도는 360/n 으로 수정하면 된다.)

```Julia
function polygon(t,len,n)
           for i in 1:n
               forward(t,len)
               turn(t,-360/n)
           end
       end
@svg begin
           polygon(🐢,100,5)
       end
```

-`t` 와 반지름 `r`를 매개 변수로 하는 `circle`함수를 작성하시오.
 
```Julia

Function circle(t, r)
	circum = 2* π *r
	n=20
	len=circum/n
	polygon(t, len, n)
end
```

### 캡슐화

첫 번째 연습에서는 사각형 그리기 코드를 함수 정의에 넣은 후 거북이를 매개 변수를 전달하여 함수를 호출하도록 요청한다. 해당 코드는 다음과 같다.

```Julia
function square(t)
    for i in 1:4
        forward(t, 100)
        turn(t, -90)
    end
end
🐢 = Turtle()
@svg begin
    square(🐢)
end
       end
```

`square`함수 가장 안쪽에 있는 명령문  `forward`와 `turn`은 `for`문에 속해있다는 것을 나타내기 위해 두 번 들여쓰기로 작성한다.

위의 예시와 같이 코드 조각들을 함수로 감싸는 것을 캡슐화(Encapsulation)라고 한다. 캡슐화의 이점 중 하나는 코드에 이름을 첨부하여 프로그램 과정을 명확하게 정리할 수 있다는 것이다. 또한 한 번 캡슐화를 진행한 이후에는 코드를 재사용할 때 함수 하나만 호출하면 되기 때문에 간편하다.

### 일반화

다음으로는  `len`이라는 매개 변수를 추가하는 것이다. 코드는 아래와 같다.

```Julia
function square(t, len)
    for i in 1:4
        forward(t, len)
        turn(t, -90)
    end
end
🐢 = Turtle()
@svg begin
    square(🐢, 100)
end
```

함수에 매개 변수를 추가하는 것은 해당 함수를 보다 다양한 환경에서 일반적으로 사용할 수 있게 만들어주기 때문에 일반화(Generalization)라고 한다. 매개 변수 `len`을 추가함으로써 `square`함수는 이제 사각형의 길이를 조정할 수 있게 되었다. 

```Julia
function polygon(t, n, len)
    angle = 360 / n
    for i in 1:n
        forward(t, len)
        turn(t, -angle)
    end
end
🐢 = Turtle()
@svg begin
    polygon(🐢, 7, 70)
end
```

위의 코드는 칠각형을 그리는 코드 예시이다.

### 인터페이스 디자인

다음 단계는 반지름 `r`를 매개 변수로 하는 `circle`함수를 작성하는 것이다.  다음은 다각형 함수인 `polygon`을 사용하여 20면 다각형을 그리는 코드이다.

```Julia
function circle(t, r)
    circumference = 2 * π * r
    n = 20
    len = circumference / n
    polygon(t, n, len)
end
@svg begin
    circle(t, r)
end
```

첫 번째 줄은 반지름이 `r`인 원의 둘레를 계산한다. `n`은 각도가 변형되는 수이며, `len`은 선분의 길이이기 때문에 둘레를 `n`으로 나눠 정의한다. 그러면 20면 다각형을 그릴 수 있다.

위의 해결안은 문제는 `n`이 상수라는 것이다. 즉, 매우 큰 원의 경우 선분이 너무 길고 작은 원의 경우는 작은 선분을 그리는데 시간이 낭비된다. 따라서 `n`을 매개 변수로 사용하여 일반화한다면, 이 문제를 해결할 수 있다.
하지만 이런 일반화는 사용자에게 더 많은 제어권을 부여하지만 인터페이스는 덜 깨끗해진다.

함수의 인터페이스(interface)는 어떻게 사용되는지에 대한 요약이다. 구체적으로 인터페이스는 매개 변수는 무엇인지, 반환 값은 무엇인지 등의 내용들을 포함하고 있다고 보면 된다. 
보통 사용자가 불필요한 세부 사항을 처리할 필요 없이 작업이 수행되는 함수들을 인터페이스가 깨끗하다고 말한다.

예를 들어, 위의 예제에서 `r`은 그릴 원을 지정하므로 인터페이스에 속한다. 하지만 `n`은 원을 그리는 방법에 대한 세부 사항과 관련이 있기 때문에 인터페이스에 속하지 않는다. 
따라서 인터페이스를 어지럽히지 말고 둘레에 따라 적절한 `n`값을 선택하는게 좋다.

```Julia
function circle(t, r)
    circumference = 2 * π * r
    n = trunc(circumference / 3) + 3
    len = circumference / n
    polygon(t, n, len)
end
@svg begin
    circle(t, r)
end

```
위의 코드는 `len`의 값이 3에 가까울 수 있도록 `n`을 자동 설정한 코드다. `len`의 값은 호선의 길이로서 3정도가 원 크기와 상관없이 가장 적합하기에 3으로 결정하였다. 

`n`값에 3을 더해준 것은 다각형의 선분이 적어도 3 이상이라는 것을 보장한다. 
