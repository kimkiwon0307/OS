<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/5c62b93f-771c-4f5e-8a6f-4427575acfc3" />

# 1장 1교시 - Linux 서버 구축 및 네트워크 초기 설정

## 1. 학습 목표
- Ubuntu 기반 3-Tier 인프라 초기 환경 구축
- Hostname, IP, Gateway, DNS 개념 이해
- SSH 원격 접속 및 서버 간 통신 검증
- 네트워크 및 SSH 장애 대응

## 2. 실습 환경

| 구분 | Hostname | OS |
|---|---|---|
| WEB | linux-web01 | Ubuntu 24.04 |
| WAS | linux-was01 | Ubuntu 24.04 |
| DB | linux-db01 | Ubuntu 24.04 |

- 가상화 환경: VMware
- 네트워크: NAT
- 서버 구성: WEB / WAS / DB

## 3. 핵심 개념

| 개념 | 설명 |
|---|---|
| Kernel | CPU, 메모리, 프로세스 등 시스템 자원 관리 |
| Hostname | 서버를 식별하는 이름 |
| IP | 네트워크상 서버의 주소 |
| Gateway | 다른 네트워크로 패킷을 전달하는 장치 |
| DNS | 도메인 이름을 IP 주소로 변환 |
| DHCP | IP 주소 자동 할당 |
| Static IP | IP 주소 수동 설정 |
| SSH | 암호화 기반 원격 접속(TCP 22) |

## 4. 핵심 명령어

| 명령어 | 설명 |
|---|---|
| cat /etc/os-release | OS 정보 확인 |
| uname -r | 커널 버전 확인 |
| hostnamectl | Hostname 확인 및 설정 |
| ip -br addr | IP 주소 확인 |
| ip route | 라우팅 및 Gateway 확인 |
| resolvectl status | DNS 설정 확인 |
| ping -c 4 IP | 네트워크 통신 확인 |
| nslookup | DNS 조회 |
| ss -lntp | TCP LISTEN 포트 확인 |
| systemctl status ssh | SSH 서비스 상태 확인 |
| journalctl -u ssh | SSH 서비스 로그 확인 |

## 5. 장애 대응

**장애 상황: SSH 원격 접속 불가**

1. IP 주소 확인
2. 네트워크 통신 확인
3. SSH 서비스 상태 확인
4. TCP 22번 포트 확인
5. 방화벽 확인
6. 로그 분석
7. 장애 복구 및 재접속 검증

## 6. 실습 결과

- [x] Ubuntu 서버 3대 구축
- [x] Hostname 설정
- [x] IP 및 네트워크 확인
- [x] SSH 설치 및 원격 접속
- [x] 서버 간 통신 검증
- [x] SSH 장애 발생 및 복구

## 7. 핵심 정리

Linux 서버 운영의 기본은 시스템 상태, 네트워크, 서비스, 포트, 로그를 확인하는 것이다.

장애 발생 시 단순히 서비스를 재시작하는 것이 아니라 단계별 점검을 통해 원인을 파악하고 복구 후 정상 동작을 검증해야 한다.
