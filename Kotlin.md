
##  Flows



Flows 는 비동기 stream 들을 효율적으로 처리할 수 있도록 해준다. 예를 들면, live video steaming, GPS updates, real-time chat message 등이 그러한 것들임. 

Kotlin Flow 는 비동기적/반응형 stream 인데, 시간에 따라 여러 값들을 방출하고 연속적이거나 순차적인 data 를 비동기적으로 처리하는데 이상적임. 
suspend function 은 single value 를 반환하는 것과 달리 Flows 는 데이터 스트림을 효율적으로 처리한다. 

Flows 는 cold stream 인데, 그것은 collect 될때까지 값을 방출하지 않는 다는 것을 의미함. 즉, lazy 하게 실행되고, 성능에 최적화되게 한다. 

Channels vs Flows
Kotlin 은 두가지 형태의 비동기 스트림을 제공한다. 
Channels ; 값을 주고받는데 사용됨. 
Flows ; 값을 emit/collect 하는데 사용됨. emit 이 producer, collect 가 consumer 인 구조의 pipeline



Hot Streams ; consumer 가 없더라도 데이터를 생산함. 예를 들면 FM radio ( Kotlin channel)
Cold Streams ; consumer 가 있을 때만 데이터를 생산함. 각 consumer 는 전체 데이터를 처음부터 받아감. 예를 들면, netflix video streaming ( Kotlin flow)


* Shared Flow
여러 consumer 들간에 flow 가 공유되길 원하고 각 consumer 들마다 완전 처음부터 시작하는걸 방지하고 싶을 때 SharedFlow 를 사용한다. 즉, Hot Flow 의 성격을 지닌 셈. 
즉, 지속적으로 값을 방출하고 consumer 들은 collect 를 시작한 순간부터만 value 를 받을 수 있음. 

* StateFlow

SharedFlow 의 특별한 유형. 이전에 emit 했던 value 들를 state 로 간직하고 있는다. 따라서 얘도 hot flow 고 여러 consumer 들이 최신 상태를 확인할 수 있게 해줌. 


* snapshotFlow

snapshotFlow 는 상태 관측과 kotlin 코루틴의 강력함을 이어주는 Jetpack compose. 
 coroutine scope 내에 있는 composable 의 현재 상태값을 캡쳐하고 그 상태에 대한 지속적인 변화를 관측할 수 있음. 

recomposition 에 의해 불필요한 호출이 발생하는 것을 방지할 수 있다. Compse 에서 compsable 들은 그들의 상태가 변하면 recomposition 이 일어난다. 그러니까 그 함수가 다시 실행된다는 것이다. 굉장히 비효율적일 때는 logging,analytics 같은 부수효과를 위한 상태값들만 필요할 때다. 이놈들은 Recomposition 과는 다른 주기로 실행되어야하는 애들임. 
그러니까 ui recomposition 이랑 처리 로직을 분리하고싶을 때 사용한다는 것. 
예를 들면, 나는 별의 회전을 그릴 때 별의 회전각은 지속적으로 변하고, 이는 ui 의 상태 변화랑은 별개의 상태(회전각)임. ui 렌더링과 분리하기 위해 사용함. 

snapshotFlow.collect{} 문에서 collect 는 suspend 함수로서 item 이 없을때까치 처리하고 item 이 없으면 suspend 함. 그러니까 이 이후로 control flow 가 넘어가지 않음. 


### 출처 
https://medium.com/@chetanshingare2991/kotlin-flows-a-complete-guide-to-asynchronous-streams-in-android-e790a6a9e116
https://medium.com/@tangkegaga/snapshotflow-3895096e6fd9



## Grammar

* also
주로 부수효과를 넣는 용도로 사용되는 구문. 
값 생성과 부수효과를 같은 문맥에서 안전하게 구분해서 사용

* Trailing Lambda 후행 람다

어떤 함수의 마지막 인자가 함수일 때 lambda 식을 함수 호출의 끝으로 미뤄버릴 수 있음. 
이는 lambda 의 동작을 강조하고 가독성을 높이는 효과가 있음. 

* runBlocking은 Kotlin 코루틴에서 일시적으로 일반 함수/스레드 환경을 코루틴 환경으로 변환하는 블록이다.


