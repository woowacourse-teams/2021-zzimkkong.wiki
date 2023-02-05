# LocalDateTime
- 타임존 정보가 없는 datetime
- 찜꽁 서버 내부에서는 모든 LocalDateTime 데이터는 따로 변환이 필요한 상황이 아닌 이상 `UTC`로 간주한다

## 객체 생성

- 기본적인 생성은 정적 팩토리 메서드 패턴을 통해서 생성 가능
- 이외에도 많은 메서드들이 존재해서 날짜 데이터를 만들어 낼 수 있음

```
// LocalDate 생성
LocalDate targetDate = LocalDate.of(2021, 7, 9);

// LocalDateTime 생성
LocalDateTime targetDateTime = targetDate.atTime(1, 0, 0);

// 혹은 LocalDateTime.of를 통해 바로 생성 가능
LocalDateTime targetDateTime = LocalDateTime.of(2021, 7, 9, 1, 0, 0);

// 현재 시간 (system 상 시간)
LocalDate now = LocalDate.now();

// 년, 월, 일, 시간 더하기도 가능
LocalDate theDayAfterTargetDate = targetDate.plusDays(1L);
```

## Request and Response

### Request상황 (@RequestBody, @RequestParam @ModelAttribute…)
- @DateTimeFormat 사용
- 단, @RequestBody (JSON)의 경우에는 @JsonFormat 도 사용가능
- 두 어노테이션 모두 있으면 @JsonFormat이 진행된다
- @JsonFormat이 틀리면 @DateTimeFormat이 맞더라도 직렬화는 실패한다
- 단, @DateTimeFormat이 있다면 @DateTimeFormat의 포맷으로 직렬화가 진행된다.


#### 예시
```
// @RequestBody (DTO)

public class ReservationSaveRequest {
    @NotNull(message = "비어있는 항목을 입력해주세요.")
    private Long spaceId;

    @DateTimeFormat(pattern = "yyyy-MM-dd'T'HH:mm:ss")
    @NotNull(message = "비어있는 항목을 입력해주세요.")
    private LocalDateTime startDateTime;

    …
}

// @ReqeustParam
@GetMapping("/reservations")
public ResponseEntity<ReservationFindAllResponse> findAll(
        @PathVariable Long mapId,
        @RequestParam @DateTimeFormat(pattern = "yyyy-MM-dd") LocalDate date) {
    …
}

```

### Response 상황
- Response Body에서는 @JsonFormat만 가능

```
public class ReservationResponse {
    @JsonProperty
    private Long id;
    @JsonFormat(shape = JsonFormat.Shape.STRING, pattern = "yyyy-MM-dd'T'HH:mm:ss")
    private LocalDateTime startDateTime;
    
    …
}
```

- @JsonFormat 사용시 다른 필드들이 인식되지 않는 이슈가 발생
- @JsonFormat을 붙여준 필드 이외의 필드들에 모두 @JsonProperty 어노테이션을 붙여줘야 다른 response DTO 필드들도 인식됨
- 그리고 최상위 DTO에서 @JsonIgnoreProperties(ignoreUnknown = true)를 붙여줘야 했음
- 안그러면 ‘timestamp’라는 Unknown 필드가 ignore 되지 않았다는 에러 메세지가 떴음
- 아직도 원인을 모르겠음

```
@JsonIgnoreProperties(ignoreUnknown = true)
public class ReservationFindAllResponse {
    @JsonProperty
    private List<ReservationSpaceResponse> data;
    …
}
```

# ZonedDateTime
- 타임존 정보를 포함한 datetime
- `LocalDateTime + TimeZone`의 결합 형태라고 생각하면 된다

## 객체 생성

```
// LocalDateTime에 timezone 정보를 입혀서 생성
LocalDateTime dateTime = LocalDateTime.now();
ZonedDateTime zonedDateTime = dateTime.atZone(TimeZone.getTimeZone("Asia/Seoul").toZoneId()); 

// 즉, zonedDateTime은 dateTime이 한국 시간대임을 나타내고있는 시간데이터 객체

// 팩토리 메서드도 있다
ZonedDateTime zonedDateTime = ZonedDateTime.of(dateTime, ZoneId.of("Asia/Seoul"))
```

## 변환하기

```
// step
1 LocalDateTime dateTime = LocalDateTime.now();
2 ZonedDateTime zonedDateTimeKST = ZonedDateTime.of(dateTime, ZoneId.of("Asia/Seoul"));
3 ZonedDateTime zonedDateTimeUTC = zonedDateTimeKST.withZoneSameInstant(ZoneId.of("UTC")); // 다른 타임존으로 변환된 ZonedDateTime
4 LocalDateTime dateTimeConverted = zonedDateTimeUTC.toLocalDateTime();
```

- 위의 변환이 의미하는 바를 구체적인 예시로 풀어서 설명하면 다음과 같다:

```
// 위와 비교해서 보세요
1 LocalDateTime dateTime = 2022-02-17 10:00:00 // 순수한 DateTime (어떠한 타임존 정보도 없다. 걍 2022년 2월 17일 오전 10시)
2 ZonedDateTime zonedDateTimeKST = 한국 2022-02-17 10:00:00
3 ZonedDateTime zonedDateTimeUTC = 한국 2022-02-17 10:00:00을 UTC로 변환한 시간. 즉, UTC 2022-02-17 01:00:00 입니다 (한국은 UTC 표준 시간대 보다 9시간 앞선다)
4 LocalDateTime dateTimeConverted = 2022-02-17 01:00:00
```

- 이 로직은 TimeZoneUtils의 convert 메서드에 구현되어있다
- 이런 Zone에 따른 변환과정이 이해가 가기 시작했다면 이제 타임존관련 코드는 가소로울 것

## 비교

- `isAfter`, `isBefore`, `isEqual` 세가지 메서드 존재
- `between`도 있음
- 예약 일시를 비교하는 로직이 필요할 때 위의 메서드들을 조합해서 구현 가능 (e.g. 예약 가능한 시간인지 검증하는 로직)
- 예시: Reservation Enttiy의 `hasConflictWith` 메서드 참고


### Reference

- https://jojoldu.tistory.com/361
- JavaDoc 