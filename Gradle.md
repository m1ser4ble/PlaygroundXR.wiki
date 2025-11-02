
android project build system 은 gradle 을 사용함. 
task 들로 구분해서 빌드 시에 정해진 task 들을 병렬적으로 실행시켜버리는 시스템인데, 
android project 는 linter/formatter 도 모두 이 gradle 의 task 로 통합시켜버렸다. 
이 task 들의 설치 및 배포를 용이하게 하기 위해서 gradle 은 plugin 을 도입했고 

https://plugins.gradle.org/plugin/com.diffplug.gradle.spotless

여기서 적절한 plugin 의 목록을 탐색 및 정보를 획득할 수 있다. 

gradle system 에 대해 적절한 사용법은 
https://github.com/mkutz/great-gradle-goodies/blob/main/build.gradle.kts
이곳을 참고 