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

### Reference

- https://jojoldu.tistory.com/361

## 비교

- `isAfter`, `isBefore`, `isEqual` 세가지 메서드 존재
- `between`도 있음
- 예약 일시를 비교하는 로직이 필요할 때 위의 메서드들을 조합해서 구현 가능 (e.g. 예약 가능한 시간인지 검증하는 로직)
- 예시: Reservation Enttiy의 `hasConflictWith` 메서드 참고
