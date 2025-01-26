### <mark style='background-color: #ffd33d'><font color= "white"> **🚩 도입 배경**</font></mark>

- 서비스 확장성과 독립성을 위해 기존의 Monolithic 구조에서 벗어나고자 함
- 트래픽 급증 및 요구사항 변화에 유연하게 대응 가능한 아키텍처 필요

---
### <mark style='background-color: #ffd33d'><font color= "white">**🔍 기술적 선택지**</font></mark>

- **Microservices Architecture (MSA)**
    - 각 서비스가 독립적으로 배포 및 운영 가능
    - 특정 서비스에 트래픽이 몰릴 경우 개별적으로 확장 가능
    - ❗복잡한 서비스 간 통신 및 관리 오버헤드 발생
- **Monolithic Architecture**
    - 단일 애플리케이션 구조로 개발 및 배포가 간단
    - 모든 기능이 하나의 코드베이스에서 처리되므로 초기 학습 및 운영 부담 적음
    - ❗트래픽 급증 시 확장이 어렵고, 전체 시스템 장애 가능성 존재

---

### <mark style='background-color: #ffd33d'><font color= "white">**📌 결론**</font></mark>

- 서비스의 독립적인 배포 및 관리가 가능하며
트래픽 급증 시 개별 서비스 확장으로 유연하게 대응 가능한 MSA 채택