SDK 의 일종으로 Tango 와 협력해서 모바일 AR 을 강화하는 기본 기술을 개발했고 그 결과임. 
ARCore 는 android 로도 사용가능하며 특별한 장치없이 카메라 만 있으며 ㄴ됨. 

opengl, unreal 과 연동이 되면서 다음의 기능에 집중함. 

* 모션 추적: ARCore는 휴대폰의 카메라를 사용하여 실내의 특징 점을 관찰하고 IMU 센서 데이터를 활용함으로써 휴대폰의 움직임에 따른 휴대폰의 위치와 방향(포즈)을 결정합니다. 이에 따라 가상 물체가 계속 정확하게 배치됩니다.
* 환경 이해: 일반적으로 AR 물체는 바닥이나 탁자 위에 놓입니다. ARCore는 모션 추적에 사용하는 것과 동일한 특징 점을 활용하여 수평면을 감지할 수 있습니다.
* 조명 추정: ARCore는 환경에서 주변 조명을 관찰하고 개발자들이 주변 환경에 맞추는 방식으로 가상 물체에 빛을 비추어 가상 물체의 모습을 훨씬 더 사실적으로 구현합니다.

IMU(inertia measurement unit) sensor : 움직임, 동작에 대한 정보를 제공하는 센서 . 2개이상의 센서들이 결합된 모듈 혹은 유닛임. 
여기에는 가속도계(Acceelerometer) , 각가속도계(Gyroscope), 지자계 ( Magentometer) 가 있다. 

사원수 ( Quaternion)  : 

짐벌락


출처: 

https://developers-kr.googleblog.com/2017/09/arcore-augmented-reality-at-android.html
https://m.blog.naver.com/ycpiglet/222891697796

