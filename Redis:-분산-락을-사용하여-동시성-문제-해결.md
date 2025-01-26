### <mark style='background-color: #ffd33d'><font color= "white">💡 문제 상황</font></mark>

- 한 좌석에 대해 여러 사용자가 동일한 좌석을 동시에 예약하려고 할 때, 동시성 문제로 인하여
데이터 정합성이 부정됨.
- 예를 들어, A 사용자에게는 예약 가능한 좌석이라고 떠서 예약을 시도중인데, 그 좌석은 이미 B 사용자에게 예매가 된 상황.

---

### <mark style='background-color: #ffd33d'><font color= "white"> 🚀 해결 방법 </font></mark>

- Redis 분산 락 적용
   1. 좌석 변경 시도 시 seatId를 사용하여 Lock Key를 설정함.
   2. Lock Key를 통해 좌석의 예약가능 여부를 리턴, 분산 락을 적용하여 자원 변경이 이루어지지 않도록 제한하여 동시성 문제 차단.
   3. Lock 만료 시간을 3분으로 설정하여 좌석 변경이 완료된 후에도 3분동안은 접근을 제한하도록 설정함
- 분산 락 구현 방법
    - SETNX 락 방식을 사용하였음.
        - Redis에서 키가 존재하지 않으면 값을 설정하는 방식.
        - opsForValue().setIfAbsent() 메서드를 사용하여 락을 얻고, **락을 설정하는 키가 없다면 락을 획득**하고, 이미 락이 걸려 있는 경우에는 획득하지 못하는 구조.
        - 키 만료 시간을 3분으로 설정.
        - 간단한 명령어로 비교적 사용하기 쉬운 방식.

---

### <mark style='background-color: #ffd33d'><font color="white"> 📈 결과 </font></mark>

<details>
    <summary>현재 구현되어 있는 Ticket Update의 전체 로직입니다.</summary>
    <ul>
      <li>텍스트</li>
이미지
    </ul>
<ul>
      <li>구조도</li>
이미지
    </ul>
</details>

<details>
    <summary>테스트 코드</summary>
    <ul>
      <li>업데이트 메서드에서의 Lock 적용 부분</li>
이미지
<li>RedisLock 설정 파일</li>
이미지
<li>RedisLock에서 사용하는 RedisTemplate에 필요한 Config 파일</li>
이미지
    </ul>
</details>

<details>
    <summary>테스트 결과</summary>
    <ul>
      <li>기존 에러율 96%에서 99%로 상승하였습니다. ( Lock 기능이 잘 적용된다는 증거입니다 )</li>
    </ul>
</details>

- 관련 PR : [Ticket Update 비동기화 (Kafka), DB Lock 적용 by wkdehf217 · P…](https://github.com/Cool-Potatoes/flight-booking/pull/80)