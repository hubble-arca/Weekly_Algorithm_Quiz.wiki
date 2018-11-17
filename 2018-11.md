<h1 align="center"> Week 3 </h1>

# Quiz 1
## [1002] Turret [[Quiz]](https://www.acmicpc.net/problem/1002)[[Code]](https://github.com/Jhin-Husshuck/Daily_Programming_Quiz/tree/master/2018_11/Week_3/1002_Turret/turret.cpp)
## *Results*
```
Time: 30 ~ 40 min
Completed Time: 2018/11/13 13시
Submits: 1 time
Used Memory: 1984kb
Execution Time: 8ms
Language: C++14
Code Length: 1277 byte
```
## *Analysis*
### 1. Comparatively high execution time and memory
> #### Can be related to...
> * Using Pow Function many times
> * Using a lot of conditional statements (if/else)

### 2. Tried to avoid Sqrt calculation
 * Only used Pow calculation for better performance, but considering the results, it didn't help.

## *Trials*
### 1. 

## *Reflections*
### 1. Use less conditional statements
 * Use || for abbreviation

----------------------------------------

# Quiz 2
## [10866] Deque [[Quiz]](https://www.acmicpc.net/problem/10866) [[Code]](https://github.com/Jhin-Husshuck/Daily_Programming_Quiz/tree/master/2018_11/10866_Deque)
## *Results*
```
Time: 2 hr
Completed Time: 2018/11/16 18:00
Submits: 1 times
Used Memory: 1988kb
Execution Time: 328ms
Language: C++14
Code Length: 3402 byte
```
## *Analysis*
### 1. 코드 길이고 뭐고 생각하지 않고 Deque 를 클래스로 만들었다. 이런 건 뭔가 클래스로 묶지 않으면 찝찝하다. (유니티에서는 스크립팅을 뭐든 클래스 단위로 하니깐 생긴 정신병인가 보다)
### 2. 내가 구현한 Deque의 특징은 데이터를 넣고 뺄 때마다 Realloc을 이용하여 메모리를 동적으로 관리한다는 것이다. 이렇게 만들어 놓으면 int data[10000] 이런식으로 한 번에 크게 많은 메모리를 잡아놓을 필요는 없다는 장점이 있다. (대신 Heap 영역에 데이터가 저장되므로 stack 영역에서 관리하는 것보다 속도가 더 느릴 수도 있고 아무쪼록 동적 할당이니 메모리 관리에는 더 주의해야 한다.)  
### 3. 코드의 또 다른 특징이 있는데, main 함수에서 명령 입력에 맞는 함수를 실행할 때, input으로 받은 string을 직접 사용하는 대신 string 데이터를 enum 타입으로 바꾼 뒤 사용한다는 점이다. 사실, if/else if 로 나열하는 것 보다 switch/case 로 바꾸면 더 예쁠 것 같아서 (이것도 어쩌면 정신병일지 모른다) 이렇게 만들어 본 것으로, 어차피 string을 enum 타입으로 바꿀 때 strcmp를 사용하므로 딱히 성능상의 이득은 없다. (아니 그런데 string 값을 switch에서 사용할 수 없다고?)  
### 4. 하지만 명령 string 데이터를 enum 타입으로 변환해 두어서 얻는 다른 이익은 있다. 예를 들어, '실행 취소'나 '리플레이' 기능을 구현해야 한다고 가정해보자. 그것을 위해서 사용자의 모든 명령을 string 타입 그대로 저장해버리면 다시 사용할 때 그 string에 대한 비교 및 분류 작업을 또 반복해야 한다. enum 타입으로 변환해서 저장해 두었을 경우에는 그럴 필요가 전혀 없다. enum은 사실상 정수처럼 바로 사용할 수 있으니깐 말이다. strcmp를 매번 반복하는 것보다 enum 을 비교하는 것이 훨씬 빠를 것이다.

## *Trials*
### 1. 

## *Reflections*
### 1. 그런데 조금 더 생각해보니 데이터를 넣고 뺄 때마다 매번 동적할당을 시키기 보다는 부족할 때만 메모리를 재할당 시키되, 한 번에 넉넉하게 잡아두는 방법이 있을 것 같다. 데이터 관리는 frontIndex, backIndex와 같은 정수 2개 쓰면 되니깐 문제 없다. 이렇게 하면 가끔씩만 메모리를 Realloc 시키면 되니깐 성능과 메모리 최적화 2마리 토끼를 모두 잡을 수 있다. **나중에 시간이 되면 이 생각을 코드에 반영시켜봐야 겠다.**   

----------------------------------------
# Quiz 3
## [7576] Tomato [[Quiz]](https://www.acmicpc.net/problem/7576) [[Code]](https://github.com/Jhin-Husshuck/Daily_Programming_Quiz/tree/master/2018_11/Week_3/7576_Tomato/main.cpp)
```
Time: 12 hr
Completed Time: 2018/11/16 17시
Submits: 14 times
Used Memory: 1988kb
Execution Time: 328ms
Language: C++14
Code Length: 3402 byte
```
## *Analysis*
### 1. 처음에 Rotten 상태의 토마토의 위치를 Queue에 Push하고, 그 토마토들 상/하/좌/우 위치에 있는 썩지 않은 토마토를 Rotten 상태로 만든 뒤, 새로 Rotten 상태가 된 토마토를 Queue에 Push 하는 것을 반복하는 방법이다. 너무 간단해서 더 좋은 방법이 있지 않을 까 싶었는데, 결국 이것이 정답이었다.

## *Trials*
### 1. 위의 방법이 생각보다 너무 쉬워서 더 좋은 방법이 있지 않을 까 고민하면서 90%의 시간을 소모한 것 같다. 그 중 하나는 '토마토' 클래스를 만들어서 자신의 위치한 곳에서 상/하/좌/우에 존재하는 썩지 않은 토마토 객체를 Queue에 저장해 두는 방법이었다. 이렇게 하면, 토마토 객체의 관계가 그래프처럼 형성된다. 하지만 메모리를 무지막지 하게 잡아먹었다. 특히, 토마토 클래스 안에 Queue를 만들면 메모리가 폭발적으로 증가하는 것을 확인할 수 있었다. (이것 때문에 "메모리 제한(128MB)"을  몇 번이나 어겼는지 모르겠다.)
### 2. 그리고 성능에서도 오히려 손해를 보고 있었다. 썩은 토마토 근처에 썩지 않은 토마토가 있는지 없는지 검사하는 횟수는 사실상 동일 했기 때문이다. 먼저 계산 해놓고 저장해 놓느냐, 아니면 그때 그때 바로 계산하느냐의 차이였을 뿐이다.

## *Reflections*
### 1. 어쟀든 처음에 생각한 방법으로 돌아오니 메모리도 적게 들고 실행 속도도 빨라졌다.
### 2.  그래도 뭔가 아쉬우니 특정 상황에서 더 빠르게 실행할 수 있는 코드를 고안해서 추가하였다. (썩은 사과를 하나도 발견하지 못하면 실행 종료 시키는 코드, 전체 사과 갯수와 최종적으로 썩은 사과 갯수를 비교해서 혹시 썩지 않은 사과가 없는지 검사하는 코드 등).

------------------------------------------------------
# Quiz 4
## [9019] DSLR [[Quiz]](https://www.acmicpc.net/problem/9019)[[Code]](https://github.com/Jhin-Husshuck/Daily_Programming_Quiz/tree/master/2018_11/Week_3/9019_DSLR/main.cpp)
## *Results*
```
Time: 12 hr
Completed Time: 2018/11/16 17시
Submits: 14 times
Used Memory: 1988kb
Execution Time: 2268ms
Language: C++14
Code Length: 3477 byte
```
## *Analysis*
### 1. 
## *Trials*
### 1. 
## *Reflections*
### 1. 

-----------------------------------------------------------------
# Quiz 5
## [14891] Gears [[Quiz]](https://www.acmicpc.net/problem/14891)[[Code]](https://github.com/Jhin-Husshuck/Daily_Programming_Quiz/tree/master/2018_11/Week_3/14891_Gears)
## *Results*
```
Time: 1 hr
Completed Time: 2018/11/17 18시
Submits: 1 time
Used Memory: 1988 kb
Execution Time: 0 ms
Language: C++14
Code Length: 2614 byte
```
## *Analysis*
### 1. 

## *Trials*
### 1. 

## *Reflections*
### 1. 
