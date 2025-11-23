편의로 가져오는 방법은 아래 패키지를 이용하는 것일듯 

https://github.com/guolindev/PermissionX

android 에서 manifest 에 permission 을 적는것과는 별개로 결국 런타임에 permission 동의를 얻어야 제대로 동작함. 
manifest 에 적는 권한은 앱스토어에서 설치할때 명시될 내용이면서 동시에, runtime 에서 요청하는 것이 manifest 에서 선언했던 것인지를 체크할 목적으로 사용됨. 
그러니까 개발자가 의도한 권한이 맞는지 확인하겠다는 거임. 

