### <mark style='background-color: #ffd33d'><font color= "white">💡 문제 상황</font></mark>

- Kafka의 비동기 메시지를 처리할 때 Producer와 Consumer를 구분하여 사용
- 이전 서비스에서 받은 데이터가 다음 서비스에 필요한 데이터면 DTO를 통해 메타데이터를 넘겨줘야 함.
![image](https://github.com/user-attachments/assets/9fdf6fcc-2ec8-403d-ac64-2a17a7d27ba0)
- 하지만 서비스 로직이 여러 차례를 거쳐 실행될 때, <br>
서비스 1 에서 유저로부터 데이터 a, b를 받았지만 서비스 2 에서는 데이터 a 만 필요하고, <br>
연계되는 서비스 3에서는 데이터 a, b이 필요하다면 중간 전송 시에 데이터 a, b 를 계속 전송해야 할까?
- 만약 그렇다면 메타데이터로 인해서 서비스의 부하가 걸릴 것으로 예상.

---

### <mark style='background-color: #ffd33d'><font color= "white"> 🚀 해결 방법 </font></mark>

- **메타데이터 크기가 작고 간단하다면**: 필요한 데이터만 전송.
- **데이터 추적성이 중요한 경우**: 전체 데이터를 전송하되 필요한 부분만 사용.
- **대규모 시스템에서 메시지 크기 최적화가 필요하다면**: 외부 저장소와 참조 방식 활용.
- **Kafka의 기능을 최대한 활용하고 싶다면**: 헤더 활용.

---

### <mark style='background-color: #ffd33d'><font color="white"> 📈 결과 </font></mark>

- 데이터 추적성이 중요한 경우이기 때문에 **전체를 전송하고 필요한 부분만 사용**하기로 결정.
- 만약 메타데이터가 크기가 크다면, 중간 부분을 동기화로 바꿈으로써 해결 가능.