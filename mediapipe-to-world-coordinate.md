https://github.com/hiukim/mind-ar-js
위의 github 에서도 비슷한 내용을 다룰 것이라고 봄. 
https://scratchapixel.com/lessons/3d-basic-rendering/3d-viewing-pinhole-camera/how-pinhole-camera-works-part-1.html


거의 대다수 gemini 의 도움을 받아 처리함.. 

mediapipe 로부터 HandLandmark 를 얻을 수 있는데 각 handlandmark 의 x,y,z 는 다음과 같은 특성을 지니고 있다. 

* 기준점 0,0 은 이미지의 가장 좌상단을 기준으로함. 
* y 가 증가한다는 것은 이미지로 보았을 때 더 아래에 있다는 의미.
* x 가 증가한다는 것은 이미지로 보았을 때 더 우측에 있다는 의미. 

이 이미지로부터 얻은 2d 좌표계를 우리는 3d 좌표계로 변환해야한다. 
우리가 entity 를 배치할 때 사용하는 3d 좌표계는  world coordinate , activity space 라고 부른다. 
이는 기준점 0,0,0 이 처음 앱을 실행했을 때의 위치를 의미한다. 

결국 삼각함수와 비례식에 의해서 3d 좌표계로 변환할 수 있는데, 
카메라 렌즈의 시야각(FieldOfView, fov) 이 있고, 그로부터 직사각형을 받아들였다면, 
렌즈와 직사각형 평면에 수선을 그으면 직삼각형이 나오게 된다. 

```
    ImageWidth
------------------
\       |       /
 \      |      /
  \ fx->|     /
   \    |    /      fx = (imageWidth / 2.0) / Math.tan(fovH / 2.0)
    \   |   /       a = fovH/2.0
     \  |  /
      \a| /
       \|/
```
이렇게 pixel 상에서의 렌즈-image 거리를 얻을 수 있다. 

android xr jetpack 에서는 이 시야각을 어떻게 얻을 수 있냐면,,, 다음과 같음. 
```
val cameraView = session.scene.spatialUser.cameraViews.firstNotNullOfOrNull { it.value }
// galaxy xr 에서는 camera view 가 두개 제공된다. 왼쪽눈 오른쪽눈. 
val fov = cameraView.fov
val fovH = fov.angleLeft.absoluteValue +  fov.angleRight.absoluteValue
```


3d 좌표계에서는 meter 단위의 좌표계를 사용하기 때문에, 이를 미터단위로 환산할 필요가 있다. 
일반적으로 사람의 중지 뿌리와 손목 사이의 거리가 0.09m 정도 인 것으로 depthMeter ( 실제 렌즈-물체의 거리) 를 추정할 수 있다. 

```
  val depthMeters = (fx * 0.09) / distanceInPixels

```
이것 역시 같은 비례식일 뿐이고 distanceInPixels 는 단순히 wrist 와 middle mcp 의 pixel 상에서의 거리(L2 norm )을 의미한다. 


mediapipe 에서의 좌표계를 camera space 의 좌표계로 변환을 해야하는데, 
이는 다음과 같이 표현할 수 있다. 
```
            val pixelX = (handlandmark.x() - 0.5f) * inputW
            val pixelY = (0.5f - handlandmark.y()) * inputH 

```
여기서 y 가 반전이 되는 이유는 mediapipe 에서는 y 가 커질수록 아래를 의미하지만, 3d 좌표계에서는 y 가 커질수록 위를 의미하기 때문. 


```
            val metricX = (pixelX * estimatedDepth) / fx
            val metricY = (pixelY * estimatedDepth) / fy
            val metricZ = -estimatedDepth 

```
이제 다시 똑같은 비례식에 의해 pixel 단위에서 meter 단위로 변환을 해주면 된다. 
metrixX,metricY, metricZ 가 바로 camera 좌표계에서의 손의 3d 좌표가 됨. 
그럼 이제 camera 좌표계를 다시 acitivity 좌표계로 변환을 해줘야하는데, 다음과 같이 처리하면 된다. 

```
val cameraView = session.scene.spatialUser.cameraViews.firstNotNullOfOrNull { it.value }
// left eye 
           
val cameraPose = cameraView.activitySpacePose
val handInActivitySpace = cameraPose.transformPoint(palmTranslation)
```
