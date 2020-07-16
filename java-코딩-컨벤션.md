## 패키지 
- 기능 단위로 패키지를 생성한다.

## 어노테이션 순서
- 중요한 어노테이션이 아래에 위치 한다.
```java
@"Lombok Annotation"
@"Spring Annotation"
@"Custom Annotation"
public class Taggle {
}
```

## 프로덕션 코드 컨벤션 
- [캠퍼스 핵데이 Java 코딩 컨벤션](https://naver.github.io/hackday-conventions-java/)
- [객체 지향 생활 체조 9원칙](https://developerfarm.wordpress.com/2012/02/03/object_calisthenics_summary/)을 지킨다.
- DTO, Entity 필드 제외한 모든 곳에 final을 사용한다