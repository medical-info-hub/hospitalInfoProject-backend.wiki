# 대용량 API 데이터 수집 성능 최적화

## 📌 개요

병원 상세정보 수집 시스템에서 **79,081개 병원 데이터**를 외부 API로부터 수집하고 DB에 저장하는 과정에서 발생한 성능 병목을 분석하고 최적화한 사례입니다.

## 🔴 문제 상황

### 초기 구현
- **대상 데이터**: 79,081개 병원의 상세정보 (주차, 진료시간 등)
- **데이터 소스**: 공공데이터포털 외부 API
- **처리 방식**: Spring `@Async` + JPA
- **API 호출 제한**: RateLimiter로 초당 8건 제한

### 발견된 심각한 문제
1. **처리 속도 저하**
   - RateLimiter를 8건/초로 설정했으나 **실제로는 초당 5건 정도만 처리**
   - API 호출보다 내부 처리가 느려 설정한 제한 속도에도 미치지 못함

2. **컨테이너 셧다운**
   - 엔티티 변환 오버헤드가 계속 누적
   - 전체 데이터의 **약 20% 처리 시점에서 컨테이너가 셧다운되는 치명적 문제 발생**
   - 메모리/CPU 부하로 인한 시스템 다운

3. **완료 불가능**
   - 예상 소요 시간: 2시간 45분 (79,081건 ÷ 8건/초)
   - 실제로는 **20% 지점에서 실패하여 완료 자체가 불가능**

## 🔍 병목 분석

### 기존 처리 흐름
```
API 호출 → JSON 파싱 → DTO 생성 → Entity 변환 → JPA 저장
                                    ↑
                                  병목!
```

### 병목 지점 상세

**1. JPA Entity 변환 오버헤드**
```java
// HospitalDetailApiItem (DTO) → HospitalDetail (Entity)
private HospitalDetail convertDtoToEntity(HospitalDetailApiItem item) {
    HospitalDetail entity = new HospitalDetail();
    entity.setHospitalCode(item.getHospitalCode());
    entity.setParkingCapacity(item.getParkQty());
    entity.setParkXpnsYn(item.getParkXpnsYn());
    entity.setLunchWeek(item.getLunchWeek());
    // ... 20개 필드 복사
    return entity;
}
```
- 매 API 호출마다 새로운 Entity 객체 생성
- 20개 필드 일일이 복사
- 79,000번 반복 시 누적 오버헤드 발생

**2. JPA 영속성 컨텍스트**
- 1차 캐시에 엔티티 지속적으로 보관
- 대량 데이터 처리 시 메모리 부담 급증
- Dirty Checking, 변경 감지 오버헤드
- **시간이 지날수록 메모리 사용량 증가 → 컨테이너 다운**

**3. 처리 속도 측정 결과**
- 초기: 약 5건/초 처리 (RateLimiter 8 설정에 못 미침)
- 시간 경과: 오버헤드 누적으로 더욱 느려짐
- 20% 지점: **Out of Memory / CPU 부하로 컨테이너 셧다운**

### 핵심 원인
> **API 호출 속도가 아닌, JPA 엔티티 변환 및 영속성 컨텍스트 관리가 병목**

## ✅ 해결 방안

### 1. 엔티티 변환 완전 제거

**Before**
```java
// API 응답 파싱
List<HospitalDetailApiItem> parsed = parser.parse(response);

// DTO → Entity 변환 (오버헤드 발생)
List<HospitalDetail> entities = parsed.stream()
    .map(this::convertDtoToEntity)
    .collect(Collectors.toList());

// JPA 저장
repository.saveAll(entities);
```

**After**
```java
// API 응답 파싱
List<HospitalDetailApiItem> parsed = parser.parse(response, hospitalCode);

// DTO를 직접 사용, 변환 단계 완전 제거
jdbcRepository.batchInsert(parsed);
```

**효과**
- ✅ 객체 생성/복사 오버헤드 완전 제거
- ✅ 메모리 사용량 대폭 감소
- ✅ CPU 효율 개선

### 2. JPA → JDBC 마이그레이션

**JdbcTemplate을 이용한 배치 처리 구현**

```java
@Repository
public class HospitalDetailJdbcRepository {

    @Autowired
    private JdbcTemplate jdbcTemplate;

    @Transactional
    public void batchInsert(List<HospitalDetailApiItem> items) {
        if (items == null || items.isEmpty()) {
            return;
        }

        String sql = "INSERT INTO hospital_detail " +
                "(hospital_code, parking_capacity, park_xpns_yn, weekday_lunch, " +
                "noTrmtHoli, noTrmtSun, mon_open, mon_end, tues_open, tues_end, " +
                "wed_open, wed_end, thurs_open, thurs_end, fri_open, fri_end, " +
                "trmt_sat_start, trmt_sat_end, trmt_sun_start, trmt_sun_end) " +
                "VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)";

        List<Object[]> batchArgs = items.stream()
                .map(item -> new Object[]{
                    item.getHospitalCode(),
                    parseInteger(item.getParkQty()),
                    item.getParkXpnsYn(),
                    item.getLunchWeek(),
                    item.getNoTrmtHoli(),
                    item.getNoTrmtSun(),
                    item.getTrmtMonStart(),
                    item.getTrmtMonEnd(),
                    // ... 필드 매핑
                })
                .collect(Collectors.toList());

        jdbcTemplate.batchUpdate(sql, batchArgs);
    }
}
```

**HikariCP 최적화**
```properties
spring.datasource.hikari.connection-timeout=30000
spring.datasource.hikari.maximum-pool-size=20
spring.datasource.hikari.jdbc-url=jdbc:mariadb://localhost:3306/hospital?rewriteBatchedStatements=true
```
- `rewriteBatchedStatements=true`: 배치 쿼리를 하나의 네트워크 요청으로 통합

**효과**
- ✅ JPA 영속성 컨텍스트 오버헤드 완전 제거
- ✅ 배치 INSERT/UPDATE 성능 극대화
- ✅ 메모리 누적 없이 안정적 처리

### 3. 청크 단위 메모리 효율 처리

**문제**: 전체 79,000개 병원의 기존 데이터를 한 번에 조회 시
- 메모리 부담 과다
- MariaDB SQL placeholder 제한 초과 (prepared statement 제한)

**해결**
```java
@Async("apiExecutor")
public void runBatchAsync(List<String> hospitalCodes) {
    // 100개씩 청크로 분할
    List<List<String>> partitions = partitionList(hospitalCodes, CHUNK_SIZE);

    // 병렬 처리
    List<CompletableFuture<Void>> futures = partitions.stream()
        .map(chunk -> CompletableFuture.runAsync(() -> processChunk(chunk), executor))
        .toList();

    CompletableFuture.allOf(futures.toArray(new CompletableFuture[0])).join();
}

private void processChunk(List<String> chunk, Set<String> processedCodes) {
    // 청크(100개)별로만 기존 데이터 조회
    Map<String, HospitalDetailApiItem> existingMap = loadExistingDetails(chunk);

    for (String hospitalCode : chunk) {
        rateLimiter.acquire();
        // API 호출 및 처리
        HospitalDetailApiResponse response = apiCaller.callApi(queryParams);
        List<HospitalDetailApiItem> parsed = parser.parse(response, hospitalCode);

        // INSERT/UPDATE 분기
        for (HospitalDetailApiItem newItem : parsed) {
            HospitalDetailApiItem existing = existingMap.get(hospitalCode);
            if (existing != null) {
                updateDetailFields(existing, newItem);
                toUpdate.add(existing);
            } else {
                toInsert.add(newItem);
            }
        }
    }
}
```

**효과**
- ✅ 메모리에 100개씩만 로드 (전체 79,000개 대신)
- ✅ MariaDB prepared statement placeholder 제한 회피
- ✅ 메모리 효율적 처리로 컨테이너 안정성 확보

### 4. 멀티스레드 병렬 처리

**ThreadPool 구성**
```java
@Bean(name = "apiExecutor")
public Executor apiExecutor() {
    ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
    executor.setCorePoolSize(10);
    executor.setMaxPoolSize(15);
    executor.setQueueCapacity(100);
    executor.setThreadNamePrefix("Api-");
    executor.setRejectedExecutionHandler(new ThreadPoolExecutor.CallerRunsPolicy());
    executor.setWaitForTasksToCompleteOnShutdown(true);
    executor.setAwaitTerminationSeconds(30);
    executor.initialize();
    return executor;
}
```

**RateLimiter를 통한 API 호출 제어**
```java
private final RateLimiter rateLimiter = RateLimiter.create(20.0); // 초당 20건

for (String hospitalCode : chunk) {
    rateLimiter.acquire(); // API 호출 전 토큰 획득
    HospitalDetailApiResponse response = apiCaller.callApi(queryParams);
}
```

**Thread-Safe 처리**
```java
// ConcurrentHashMap을 이용한 thread-safe Set
Set<String> processedCodes = ConcurrentHashMap.newKeySet();

// AtomicInteger로 카운터 관리
private final AtomicInteger completedCount = new AtomicInteger(0);
private final AtomicInteger failedCount = new AtomicInteger(0);

completedCount.incrementAndGet();
```

## 📈 성능 개선 결과

### 정량적 지표

| 항목 | Before | After | 개선 효과 |
|------|--------|-------|--------|
| **처리 가능 여부** | ❌ 20% 지점에서 컨테이너 셧다운 | ✅ 100% 완료 가능 | **처리 완료** |
| **처리 속도** | 5건/초 (제한 8에 못 미침) | 20건/초 (안정적) | **286% ↑** |
| **예상 소요 시간** | 불가능 (실패) | 1시간 6분 | **완료 가능** |
| **RateLimiter 활용도** | 8 (처리 불가) | 20 (제한에 맞춰 처리) | **250% ↑** |
| **실패율** | 100% (컨테이너 다운) | 0% | **안정성 확보** |
| **메모리 사용** | 누적 증가 → OOM | 청크별 일정 유지 | **안정화** |

### 처리 속도 측정 (RateLimiter 20 기준)

**실시간 모니터링 결과:**
```
시작 후 21초: 394개 완료
시작 후 48초: 820개 완료 (27초 동안 426개 = 15.8건/초)
시작 후 68초: 1,221개 완료 (20초 동안 401개 = 20.1건/초)
시작 후 8분: 9,692개 완료 (평균 20.2건/초)

→ 평균 처리 속도: 19~20건/초 (RateLimiter 설정과 일치)
→ 안정적으로 처리, 실패 0건
→ 메모리 사용량 일정 유지
```

### 확장 가능성
- 엔티티 변환 오버헤드 제거로 **RateLimiter 30까지 확장 가능**
- 예상 소요 시간: **44분**으로 추가 단축 가능
- 공공 API 제약만 고려하면 더 높은 처리량 확보 가능

## 💡 기술적 인사이트

### 1. 병목은 외부가 아닌 내부에 있었다

> **"느린 건 외부 API가 아니라 우리 코드였다"**

- 외부 API 호출 속도보다 **JPA 엔티티 변환 + 영속성 컨텍스트 관리**가 훨씬 느렸음
- "외부 의존성이 느리다"는 가정을 의심하고 **내부 처리를 먼저 분석**해야 함
- **실제 측정 결과**: 내부 오버헤드로 인해 RateLimiter 제한 속도조차 달성 불가

### 2. JPA vs JDBC: 상황에 맞는 선택

| 구분 | JPA | JDBC |
|------|-----|------|
| **장점** | 개발 생산성 높음<br>객체지향적 설계<br>복잡한 연관관계 관리 | 대용량 배치 처리 탁월<br>성능 최적화<br>메모리 효율적 |
| **단점** | 영속성 컨텍스트 오버헤드<br>대량 데이터 시 메모리 누적 | 보일러플레이트 코드<br>SQL 직접 작성 |
| **적합한 경우** | 복잡한 비즈니스 로직<br>연관관계 매핑<br>소규모 CRUD | 대용량 배치<br>단순 INSERT/UPDATE<br>성능 크리티컬 |

**선택 기준**
- 79,000건의 단순 INSERT/UPDATE → **JDBC가 압도적으로 유리**
- 복잡한 비즈니스 로직, 연관관계 → JPA 적합

### 3. 측정 없는 최적화는 추측일 뿐

**측정 기반 개선**
```
[Before] 초당 7건 → 20% 지점에서 컨테이너 다운
         ↓ 실측으로 병목 파악
[After]  초당 20건 → 100% 완료, 실패 0건
```

- **추측**: "API가 느릴 것이다" ❌
- **실측**: "엔티티 변환이 병목이었다" ✅
- 데이터 기반 의사결정의 중요성

### 4. 대용량 처리에서 메모리 관리의 중요성

**JPA의 함정**
- 1차 캐시가 대량 데이터 처리 시 **메모리 폭탄**이 될 수 있음
- `clear()`, `flush()` 해도 근본적 해결 어려움

**JDBC의 장점**
- 영속성 컨텍스트 없이 즉시 DB 반영
- 청크 단위 처리로 메모리 사용량 일정 유지
- 예측 가능한 메모리 사용 패턴

### 5. 동시성 처리 패턴

**Thread-Safe 구현**
```java
// ❌ 잘못된 예: ArrayList는 thread-safe하지 않음
Set<String> processedCodes = new HashSet<>();

// ✅ 올바른 예: ConcurrentHashMap 사용
Set<String> processedCodes = ConcurrentHashMap.newKeySet();

// ✅ AtomicInteger로 안전한 카운터
private final AtomicInteger completedCount = new AtomicInteger(0);
completedCount.incrementAndGet();
```

**병렬 처리 + API 제한**
- `CompletableFuture`로 청크 병렬 처리
- `RateLimiter`로 외부 API 부하 제어
- 병렬성과 제약의 균형

## 🛠 기술 스택

**Backend**
- Java 21
- Spring Framework 6.0.13 (순수 Spring, Spring Boot 아님)
- Spring Data JPA 3.0.11 (Before)
- Spring JDBC (After)

**Database**
- MariaDB
- JdbcTemplate (Batch 처리)
- HikariCP (Connection Pool)

**Build Tool**
- Maven
- WAR 패키징

**Concurrency**
- Spring @Async (비동기 처리)
- CompletableFuture (병렬 처리)
- Google Guava RateLimiter (API 호출 제어)
- ThreadPoolTaskExecutor (스레드 풀 관리)

**Monitoring**
- Slf4j + Logback
- AtomicInteger (실시간 카운터)

## 📝 핵심 코드

### HospitalDetailAsyncRunner.java
```java
@Service
public class HospitalDetailAsyncRunner {
    private final RateLimiter rateLimiter = RateLimiter.create(20.0);
    private final Executor executor;
    private final HospitalDetailJdbcRepository jdbcRepository;
    private final HospitalDetailApiCaller apiCaller;
    private final HospitalDetailApiParser parser;

    private static final int CHUNK_SIZE = 100;
    private static final int BATCH_SIZE = 100;

    private final AtomicInteger completedCount = new AtomicInteger(0);
    private final AtomicInteger failedCount = new AtomicInteger(0);

    @Async("apiExecutor")
    public void runBatchAsync(List<String> hospitalCodes) {
        log.info("멀티스레드 배치 시작: {}건", hospitalCodes.size());

        try {
            List<List<String>> partitions = partitionList(hospitalCodes, CHUNK_SIZE);
            Set<String> processedCodes = ConcurrentHashMap.newKeySet();

            List<CompletableFuture<Void>> futures = partitions.stream()
                .map(chunk -> CompletableFuture.runAsync(() ->
                    processChunk(chunk, processedCodes), executor))
                .toList();

            CompletableFuture.allOf(futures.toArray(new CompletableFuture[0])).join();

            log.info("모든 청크 처리 완료: 완료 {}, 실패 {}",
                completedCount.get(), failedCount.get());

        } catch (Exception e) {
            failedCount.addAndGet(hospitalCodes.size());
            log.error("전체 배치 실패: {}", e.getMessage(), e);
        }
    }

    private void processChunk(List<String> chunk, Set<String> processedCodes) {
        // 청크 단위로 기존 데이터 조회 (메모리 효율)
        Map<String, HospitalDetailApiItem> existingMap = loadExistingDetails(chunk);

        List<HospitalDetailApiItem> toInsert = new ArrayList<>();
        List<HospitalDetailApiItem> toUpdate = new ArrayList<>();

        for (String hospitalCode : chunk) {
            rateLimiter.acquire(); // API 호출 속도 제어

            try {
                String queryParams = "ykiho=" + hospitalCode;
                HospitalDetailApiResponse response = apiCaller.callApi(queryParams);

                // 파싱 (엔티티 변환 없이 ApiItem 직접 반환)
                List<HospitalDetailApiItem> parsed = parser.parse(response, hospitalCode);

                if (!parsed.isEmpty()) {
                    for (HospitalDetailApiItem newItem : parsed) {
                        HospitalDetailApiItem existing = existingMap.get(hospitalCode);
                        if (existing != null) {
                            updateDetailFields(existing, newItem);
                            toUpdate.add(existing);
                        } else {
                            toInsert.add(newItem);
                        }
                    }
                }

                completedCount.incrementAndGet();
                processedCodes.add(hospitalCode);

            } catch (Exception e) {
                failedCount.incrementAndGet();
                log.error("API 호출 실패: {}", hospitalCode, e);
            }

            // 배치 크기에 도달하면 DB 저장
            if (toInsert.size() + toUpdate.size() >= BATCH_SIZE) {
                saveBatchAndClear(toInsert, toUpdate);
            }
        }

        // 남은 데이터 처리
        if (!toInsert.isEmpty() || !toUpdate.isEmpty()) {
            saveBatchAndClear(toInsert, toUpdate);
        }
    }

    private synchronized void saveBatchAndClear(
            List<HospitalDetailApiItem> toInsert,
            List<HospitalDetailApiItem> toUpdate) {
        if (!toInsert.isEmpty()) {
            jdbcRepository.batchInsert(toInsert);
            toInsert.clear();
        }
        if (!toUpdate.isEmpty()) {
            jdbcRepository.batchUpdate(toUpdate);
            toUpdate.clear();
        }
    }
}
```

### HospitalDetailJdbcRepository.java
```java
@Repository
public class HospitalDetailJdbcRepository {

    @Autowired
    private JdbcTemplate jdbcTemplate;

    private static final RowMapper<HospitalDetailApiItem> ROW_MAPPER = (rs, rowNum) -> {
        HospitalDetailApiItem item = new HospitalDetailApiItem();
        item.setHospitalCode(rs.getString("hospital_code"));
        item.setParkQty(rs.getString("parking_capacity"));
        item.setParkXpnsYn(rs.getString("park_xpns_yn"));
        item.setLunchWeek(rs.getString("weekday_lunch"));
        // ... 필드 매핑
        return item;
    };

    @Transactional
    public void batchInsert(List<HospitalDetailApiItem> items) {
        if (items == null || items.isEmpty()) {
            return;
        }

        String sql = "INSERT INTO hospital_detail " +
                "(hospital_code, parking_capacity, park_xpns_yn, weekday_lunch, " +
                "noTrmtHoli, noTrmtSun, mon_open, mon_end, tues_open, tues_end, " +
                "wed_open, wed_end, thurs_open, thurs_end, fri_open, fri_end, " +
                "trmt_sat_start, trmt_sat_end, trmt_sun_start, trmt_sun_end) " +
                "VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)";

        List<Object[]> batchArgs = items.stream()
                .map(item -> new Object[]{
                    item.getHospitalCode(),
                    parseInteger(item.getParkQty()),
                    item.getParkXpnsYn(),
                    item.getLunchWeek(),
                    item.getNoTrmtHoli(),
                    item.getNoTrmtSun(),
                    item.getTrmtMonStart(),
                    item.getTrmtMonEnd(),
                    item.getTrmtTueStart(),
                    item.getTrmtTueEnd(),
                    item.getTrmtWedStart(),
                    item.getTrmtWedEnd(),
                    item.getTrmtThurStart(),
                    item.getTrmtThurEnd(),
                    item.getTrmtFriStart(),
                    item.getTrmtFriEnd(),
                    item.getTrmtSatStart(),
                    item.getTrmtSatEnd(),
                    item.getTrmtSunStart(),
                    item.getTrmtSunEnd()
                })
                .collect(Collectors.toList());

        int[] results = jdbcTemplate.batchUpdate(sql, batchArgs);
        log.info("병원 상세정보 INSERT 완료: {}건", results.length);
    }

    @Transactional
    public void batchUpdate(List<HospitalDetailApiItem> items) {
        if (items == null || items.isEmpty()) {
            return;
        }

        String sql = "UPDATE hospital_detail SET " +
                "parking_capacity = ?, park_xpns_yn = ?, weekday_lunch = ?, " +
                "noTrmtHoli = ?, noTrmtSun = ?, " +
                "mon_open = ?, mon_end = ?, tues_open = ?, tues_end = ?, " +
                "wed_open = ?, wed_end = ?, thurs_open = ?, thurs_end = ?, " +
                "fri_open = ?, fri_end = ?, trmt_sat_start = ?, trmt_sat_end = ?, " +
                "trmt_sun_start = ?, trmt_sun_end = ? " +
                "WHERE hospital_code = ?";

        List<Object[]> batchArgs = items.stream()
                .map(item -> new Object[]{
                    parseInteger(item.getParkQty()),
                    item.getParkXpnsYn(),
                    item.getLunchWeek(),
                    item.getNoTrmtHoli(),
                    item.getNoTrmtSun(),
                    item.getTrmtMonStart(),
                    item.getTrmtMonEnd(),
                    item.getTrmtTueStart(),
                    item.getTrmtTueEnd(),
                    item.getTrmtWedStart(),
                    item.getTrmtWedEnd(),
                    item.getTrmtThurStart(),
                    item.getTrmtThurEnd(),
                    item.getTrmtFriStart(),
                    item.getTrmtFriEnd(),
                    item.getTrmtSatStart(),
                    item.getTrmtSatEnd(),
                    item.getTrmtSunStart(),
                    item.getTrmtSunEnd(),
                    item.getHospitalCode() // WHERE 조건
                })
                .collect(Collectors.toList());

        int[] results = jdbcTemplate.batchUpdate(sql, batchArgs);
        log.info("병원 상세정보 UPDATE 완료: {}건", results.length);
    }

    /**
     * 청크 단위로 기존 데이터 조회 (메모리 효율)
     */
    public Map<String, HospitalDetailApiItem> findByHospitalCodeInAsMap(
            List<String> hospitalCodes) {
        if (hospitalCodes == null || hospitalCodes.isEmpty()) {
            return Map.of();
        }

        String placeholders = hospitalCodes.stream()
                .map(code -> "?")
                .collect(Collectors.joining(","));

        String sql = "SELECT * FROM hospital_detail WHERE hospital_code IN ("
                + placeholders + ")";

        List<HospitalDetailApiItem> results = jdbcTemplate.query(
                sql, ROW_MAPPER, hospitalCodes.toArray());

        return results.stream()
                .collect(Collectors.toMap(
                        HospitalDetailApiItem::getHospitalCode,
                        item -> item
                ));
    }

    private Integer parseInteger(String value) {
        if (value == null || value.trim().isEmpty()) {
            return null;
        }
        try {
            return Integer.valueOf(value.trim());
        } catch (NumberFormatException e) {
            log.warn("정수 변환 실패: {}", value);
            return null;
        }
    }
}
```

### HospitalDetailApiParser.java (변환 제거)
```java
@Component
public class HospitalDetailApiParser {

    /**
     * API 응답을 파싱하여 HospitalDetailApiItem 리스트 반환
     * (엔티티 변환 생략)
     */
    public List<HospitalDetailApiItem> parse(
            HospitalDetailApiResponse response, String hospitalCode) {
        List<HospitalDetailApiItem> items = new ArrayList<>();

        try {
            if (response != null && response.getResponse() != null
                    && response.getResponse().getBody() != null
                    && response.getResponse().getBody().getItems() != null
                    && response.getResponse().getBody().getItems().getItem() != null) {

                List<HospitalDetailApiItem> apiItems =
                        response.getResponse().getBody().getItems().getItem();

                for (HospitalDetailApiItem item : apiItems) {
                    item.setHospitalCode(hospitalCode);
                    normalizeItem(item); // 문자열 정리 (trim)
                    items.add(item);
                }
            } else {
                // 빈 데이터인 경우 빈 객체 생성
                HospitalDetailApiItem emptyItem = new HospitalDetailApiItem();
                emptyItem.setHospitalCode(hospitalCode);
                items.add(emptyItem);
            }
        } catch (Exception e) {
            log.error("파싱 중 예외 발생 - 빈 Item 생성: {}", hospitalCode, e);
            HospitalDetailApiItem emptyItem = new HospitalDetailApiItem();
            emptyItem.setHospitalCode(hospitalCode);
            items.add(emptyItem);
        }

        return items;
    }

    private void normalizeItem(HospitalDetailApiItem item) {
        item.setParkQty(safeGetString(item.getParkQty()));
        item.setParkXpnsYn(safeGetString(item.getParkXpnsYn()));
        item.setLunchWeek(safeGetString(item.getLunchWeek()));
        // ... 모든 필드 trim 처리
    }

    private String safeGetString(String value) {
        if (value == null || value.trim().isEmpty())
            return null;
        return value.trim();
    }
}
```

## 🎯 결론

대용량 API 데이터 수집에서 **JPA 엔티티 변환 오버헤드로 인해 20% 지점에서 컨테이너가 다운되는 치명적 문제**를 발견하고, **JDBC 마이그레이션을 통해 처리 불가능했던 작업을 1시간 6분 내 안정적으로 완료**할 수 있게 되었습니다.

### 핵심 개선 사항
| Before | After |
|--------|-------|
| ❌ 20% 지점에서 컨테이너 셧다운 | ✅ 100% 완료 |
| ❌ 초당 7건 처리 (제한 8에 못 미침) | ✅ 초당 20건 안정 처리 |
| ❌ 메모리 누적 → OOM | ✅ 일정한 메모리 사용 |
| ❌ 완료 불가능 | ✅ 1시간 6분 소요 |

### 학습 포인트
- ✅ **문제 분석**: "느린 건 외부 API가 아니라 내부 처리였다"
- ✅ **기술 선택**: 상황에 맞는 JPA vs JDBC 판단 능력
- ✅ **실측 기반**: 추측이 아닌 측정 데이터로 의사결정
- ✅ **동시성 처리**: Thread-safe한 병렬 처리 구현
- ✅ **메모리 관리**: 청크 단위 처리로 안정성 확보

이 과정을 통해 **대용량 배치 처리에서 JPA의 한계와 JDBC의 효율성**을 체감하고, **실측 기반 성능 최적화**의 중요성을 학습했습니다.

---

**작성일**: 2025-11-30
**Repository**: [medical-info-hub/hospitalInfoProject-backend](https://github.com/medical-info-hub/hospitalInfoProject-backend)
