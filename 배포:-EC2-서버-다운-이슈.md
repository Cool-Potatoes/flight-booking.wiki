
### <mark style='background-color: #ffd33d'><font color= "white">💡 문제 상황</font></mark>

- EC2 인스턴스가 메모리 부족으로 인해 자주 다운되는 문제가 발생
![image](https://github.com/user-attachments/assets/602121e9-b265-4121-95d4-cf1a15d7e303)
- 애플리케이션의 메모리 사용량 증가로 인해 메모리 부족 현상 발생.
- t2.micro 인스턴스의 메모리 용량(1GB)이 애플리케이션을 운영하기에 부족

---

### <mark style='background-color: #ffd33d'><font color= "white"> 🚀 해결 방법: Kafka를 활용한 비동기 처리 </font></mark>

**1. 스왑 메모리 추가**
- EC2 인스턴스에서 스왑 공간을 추가하여 메모리 부족 문제를 완화:<br>
```sudo fallocate -l 1G /swapfile   # 1GB 스왑 파일 생성
sudo chmod 600 /swapfile        # 권한 설정
sudo mkswap /swapfile           # 스왑 영역으로 설정
sudo swapon /swapfile           # 스왑 활성화
echo '/swapfile swap swap defaults 0 0' | sudo tee -a /etc/fstab  # 부팅 시 자동 적용
```

**2. Docker Compose에 리소스 제한 추가**
- Docker Compose 파일에 컨테이너별 리소스 제한을 설정하여 과도한 메모리 및 CPU 사용 
```deploy:
  resources:
    limits:
      cpus: "0.5"          # 최대 0.5 vCPU 사용
      memory: 512M         # 최대 512MB 메모리 사용
    reservations:
      cpus: "0.2"          # 최소 0.2 vCPU 예약
      memory: 256M         # 최소 256MB 메모리 예약
```

**3. EC2 인스턴스 업그레이드**
- t2.micro → t3.micro → t3.medium→t3.large으로 점진적으로 업그레이드.
- **AWS Management Console**을 통해 인스턴스 유형 변경:
    - EC2 인스턴스를 중지 → 인스턴스 유형 수정 → 인스턴스 재시작.
- t3.large(2 vCPU, 8GB RAM)로 업그레이드하여 시스템의 안정성과 성능을 확보.

---

### <mark style='background-color: #ffd33d'><font color= "white"> 📈 결과 </font></mark>

- 메모리 부족 문제 해결 및 애플리케이션 다운 현상 완화.
