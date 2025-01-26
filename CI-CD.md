### <mark style='background-color: #ffd33d'><font color= "white"> **🚩 도입 배경**</font></mark>

- **MSA(Microservices Architecture)** 구조로 설계된 프로젝트에서, 서비스별 독립성과 확장성을 보장할 수 있는 배포 및 운영 환경이 필요했습니다.
- 지속적인 코드 변경과 서비스 추가로 인해 수작업 배포의 비효율성이 증가하였고, 자동화된 CI/CD 파이프라인이 요구되었음
- 트래픽 급증과 장애 상황에서도 안정적으로 운영하기 위해 클라우드 기반의 인프라(AWS EC2, RDS) 와 자동화된 배포 시스템(**GitHub Actions**)을 결합하여 구현

---
### <mark style='background-color: #ffd33d'><font color= "white">**🔍 기술적 선택지**</font></mark>

 **1. AWS EC2**

- **독립적인 가상 서버 환경**을 제공하여 MSA 아키텍처에서 서비스 간 독립성과 확장성을 보장.
- **Auto Scaling** 기능으로 트래픽 급증 시 유연하게 대응.
- 서비스별 인스턴스 분리로 장애 발생 시 영향 최소화.

 **2. AWS RDS**

- **PostgreSQL** 기반의 관리형 데이터베이스 서비스.
- **Multi-AZ 배포**를 통해 데이터의 고가용성과 무결성을 보장.
- 데이터 처리량 증가 시 인스턴스 크기 조정으로 확장성 제공.

 **3. GitHub Actions 기반 CI/CD**

- GitHub와 완벽히 통합된 **CI/CD 파이프라인**으로 코드 변경 시 자동으로 빌드, 테스트, 배포 실행.
- Docker 및 Docker Compose를 활용해 컨테이너화된 애플리케이션의 자동화된 빌드 및 푸시 구현.
- **자동화된 서버 배포**: EC2 서버에 Docker 기반 애플리케이션을 순차적으로 배포.

<br>

❗ Kubernetes 기반 컨테이너
  - 서비스별 컨테이너화를 통해 자원을 효율적으로 사용 가능.
  - 초기 구축 난이도가 높고, 학습 및 설정에 많은 시간이 소요

---

### <mark style='background-color: #ffd33d'><font color= "white">**📌 결론**</font></mark>

**1. EC2를 통한 독립성과 확장성 확보**

- **Auto Scaling**으로 트래픽 증가 시 유연하게 대응.
- 서비스별 개별 운영을 통해 장애 전파를 차단하여 안정성을 보장.

 **2. RDS로 데이터 안정성과 관리 효율성 확보**

- **Multi-AZ 배포**로 장애 발생 시에도 데이터 가용성을 유지.
- 데이터 처리량 변화에 따라 RDS 크기를 유연하게 조정하여 확장성 강화.

 **3. GitHub Actions 기반 CI/CD로 배포 자동화**

- **코드 푸시 → 빌드 → 테스트 → 배포**로 이어지는 CI/CD 파이프라인 구축.
- Docker 및 Docker Compose를 활용한 컨테이너화된 배포로 효율성 증대.
- **Slack 알림 통합**을 통해 팀원 간 배포 상태 실시간 공유.