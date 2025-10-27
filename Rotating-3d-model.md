# 하고자 했던 것

gltf model 을 rotate 하고 싶었음. 
[jetliner-xr] (https://github.com/charlesmuchene/jetliner-xr/blob/8f6f870150ecaddc8c23910bf8724df92664e764/app/src/main/java/com/charlesmuchene/xr/ui/components/Jetliner.kt#L44) 의 코드를 모방해서 rotate 하고자 했음. 

# 문제 

rotate 하기는 했지만, 중간중간 rotate 0 짜리가 렌더링되는 문제가 있었음. 

원인이 되는 코드는 아래와 같음
```kotlin
                gltf_entity?.let { entity ->
                    LaunchedEffect(angle) {
                        val rotation = Quaternion.fromAxisAngle(Vector3.Up, angle)
                        val currentPose = entity.getPose().translation

                        Log.d("RoundedStar", "${rotation} rotation..")
                        entity.setPose(Pose(currentPose, rotation))
                    }
                }
```

# 원인 분석

log.d 에 의해 찍히는 로그를 로그캣으로 확인했음. 
angle 이 순차적으로 증가하지 않고 이전의 것들이 출력되는 것을 확인했음. 
즉, coroutine 특성상 angle 은 순차적으로 launch 했겠지만 setPose 가 호출되는 순서는 보장되지 않는 것이다. 


# 해결 방안

```kotlin
         LaunchedEffect(Unit) {
                    snapshotFlow { angle }.collect { currentAngle ->
                        gltf_entity?.let { entity ->
                            val rotation = Quaternion.fromAxisAngle(Vector3.Up, currentAngle)
                            val translation = entity.getPose().translation
                            entity.setPose(Pose(translation, rotation))

                        }
                    }
          }
```
Unit , 즉 None 에 대해 LauncehdEffect 를 했기 때문에 recomposition 이 일어나더라도 이 coroutine 은 새로 호출되지 않는다. 
snapshotFlow 에 의해 angle 값의 변경에 대해 새로운 값이 currentAngle 로 emit 되는 stream pipeline 에 대한 처리를 해주는 것이다. 
순서를 보장해주기 때문에 중간중간의 끊기는 렌더링이 더이상 발생하지 않는다. 
                




-------

# Goal

Wanted to rotate a GLTF model.
The intention was to mimic the code from [jetliner-xr](https://github.com/charlesmuchene/jetliner-xr/blob/8f6f870150ecaddc8c23910bf8724df92664e764/app/src/main/java/com/charlesmuchene/xr/ui/components/Jetliner.kt#L44).

# Problem

Rotation worked, but intermittently a frame with 0 rotation was rendered.

The problematic code is as follows:
```kotlin
                gltf_entity?.let { entity ->
                    LaunchedEffect(angle) {
                        val rotation = Quaternion.fromAxisAngle(Vector3.Up, angle)
                        val currentPose = entity.getPose().translation

                        Log.d("RoundedStar", "${rotation} rotation..")
                        entity.setPose(Pose(currentPose, rotation))
                    }
                }

```

# Cause Analysis

By checking the logs via Logcat, it was observed that angle does not increase sequentially; previous values appear intermittently.
In other words, due to coroutine behavior, while angle is launched sequentially, the order of setPose calls is not guaranteed.

# Solution

```kotlin
         LaunchedEffect(Unit) {
                    snapshotFlow { angle }.collect { currentAngle ->
                        gltf_entity?.let { entity ->
                            val rotation = Quaternion.fromAxisAngle(Vector3.Up, currentAngle)
                            val translation = entity.getPose().translation
                            entity.setPose(Pose(translation, rotation))

                        }
                    }
          }
```
Since LaunchedEffect(Unit) runs once, this coroutine is not re-launched even if recomposition occurs.
snapshotFlow emits a stream of changes whenever angle updates, and the collected currentAngle is processed sequentially.

This guarantees the order of setPose updates, preventing intermittent 0-rotation frames from appearing in the rendered output.
