### **문제 정의**

![](https://velog.velcdn.com/images/codejomo99/post/13b32e79-fdd2-4293-8d98-d4480a3c6822/image.png)

1. **간병인 리스트 조회 시 잘못된 총 개수 반환**
    - DB에 존재하는 간병인 수는 **9명**이지만, `Page<Caregiver>`의 `totalElements` 값은 **36개**로 잘못 표시됨.
    - `Page` 객체의 총 개수가 `JOIN`으로 인해 중복 계산되고 있음.
2. **1:N 관계로 인한 조인 중복**
    - 간병인이 여러 개의 서비스 또는 지역을 등록한 경우, `LEFT JOIN`에 의해 **간병인-서비스-지역 조합 수만큼 row가 증가**함.
    - 이로 인해 `count(*)`는 실제 간병인 수가 아닌 조합 수를 기준으로 집계됨.

### **가설**

- JPA에서 `count(*)`가 아닌 `COUNT(DISTINCT)`를 사용하면 중복된 row를 제외하고 고유한 간병인 수만 계산할 수 있다.
- QueryDSL에서도 `countDistinct()`를 사용하면 문제 해결이 가능할 것이다.

### **해결 방안**

1. **중복 제거를 위한 DISTINCT 사용**
    - JPA 쿼리에서 `COUNT(DISTINCT cg.id)`를 사용하여 중복된 간병인 ID 제거.
2. **QueryDSL 쿼리 수정**
    - `.select(caregiver.id.countDistinct())`로 변경하여 고유한 간병인 수만 집계.
3. **Page 객체 구성 로직 개선**
    - `fetchResults()` 또는 `fetch()` 이후 `countQuery.fetchOne()`로 정확한 total count 반환.

### **해결 완료**

### ✅ QueryDSL 코드 수정 전

```java
JPAQuery<Long> caregiverCountQuery = jpaQueryFactory
    .select(caregiver.count())
    .from(caregiver);

```

### ✅ QueryDSL 코드 수정 후

```java
JPAQuery<Long> caregiverCountQuery = jpaQueryFactory
    .select([caregiver.id](http://caregiver.id/).countDistinct())
    .from(caregiver);

```

### **문제 해결 결과**

- `totalElements`가 실제 간병인 수(9명)와 정확히 일치함.
- 페이징 처리와 UI 표시에 더 이상 오류가 없음.

![](https://velog.velcdn.com/images/codejomo99/post/531184ad-163e-458e-bcec-0eace091562f/image.png)

### **회고**

- `1:N` 관계에서 `JOIN`을 사용할 경우 **쿼리 결과 중복**이 발생할 수 있다는 점을 반드시 고려해야 함.
- 페이징 처리 시 `total count`는 단순히 `count(*)`를 사용하는 것이 아니라, **실제 단위 기준(여기선 [caregiver.id](http://caregiver.id/))**에 따라 `DISTINCT`를 적용하는 것이 중요함.
- 향후 유사한 구조의 페이징 쿼리를 작성할 때는 **QueryDSL의 countDistinct() 활용**을 적극 고려할 예정.