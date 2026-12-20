# Codyssey B3-1: AWS VPC와 EC2로 웹 서비스 배포하기

서울 리전에 VPC를 직접 구성하고, 퍼블릭 서브넷의 EC2에서 Nginx를 실행해 외부에서 접속할 수 있게 했습니다.

## 접속 방식

- **방식 A: 브라우저 접속**
- URL: `http://43.203.196.122`
- 확인일: 2026-12-20
- 확인 후 과금을 막기 위해 리소스를 모두 삭제했으므로 현재는 접속되지 않습니다. ([정리 내역](docs/cleanup-checklist.md))

![외부 브라우저 접속 성공](docs/images/03-external-success.png)

## 구성도

![아키텍처](docs/architecture.png)

외부 요청은 `사용자 → 인터넷 게이트웨이 → 보안 그룹(80 허용) → EC2의 Nginx` 순서로 도착합니다. 응답은 서브넷에 연결된 라우트 테이블의 `0.0.0.0/0 → 인터넷 게이트웨이` 경로로 나갑니다.

| 리소스 | 설정 | 역할 |
|---|---|---|
| VPC | `10.0.0.0/16` | 격리된 네트워크 |
| 퍼블릭 서브넷 | `10.0.1.0/24`, ap-northeast-2a | EC2를 놓는 구역, 공인 IP 자동 할당 |
| 인터넷 게이트웨이 | VPC에 연결 | VPC와 인터넷 사이의 통로 |
| 라우트 테이블 | `10.0.0.0/16 → local`, `0.0.0.0/0 → IGW` | 목적지별 경로 결정 |
| EC2 | t3.micro, Ubuntu LTS, EBS 8GiB | Nginx 실행 |

모든 리소스 이름은 `codyssey-b3-1-`로 시작하게 해서 실습 리소스를 쉽게 찾고 정리할 수 있게 했습니다.

VPC 리소스 맵: 서브넷이 라우트 테이블을 거쳐 인터넷 게이트웨이로 연결됩니다.

![VPC 리소스 맵](docs/images/06-vpc-resource-map.png)

퍼블릭 라우트 테이블의 경로:

![라우트 테이블 경로](docs/images/07-route-table.png)

## 보안

### 보안 그룹과 IAM의 차이

- **보안 그룹**은 EC2로 들어오고 나가는 **네트워크 통신**을 제어합니다.
- **IAM**은 누가 AWS에서 **어떤 작업**을 할 수 있는지 제어합니다.

### 보안 그룹 인바운드 규칙

| 유형 | 포트 | 소스 | 이유 |
|---|---|---|---|
| HTTP | 80 | `0.0.0.0/0` | 누구나 웹페이지에 접속 |
| SSH | 22 | 내 IP`/32` | 관리자만 서버에 접속 |

![보안 그룹 규칙](docs/images/05-security-group.png)

### IAM 최소 권한

- 루트 계정에는 MFA를 설정하고, VPC와 EC2 작업은 IAM 사용자로 했습니다.
- 서울 리전의 VPC, 보안 그룹, EC2 작업에 필요한 권한만 허용했습니다.
- t2.micro와 t3.micro 이외의 인스턴스 생성은 명시적으로 거부했습니다.
- `AdministratorAccess`와 S3, RDS 등의 권한은 주지 않았습니다.

## 동작 확인

| 확인 | 명령 | 결과 |
|---|---|---|
| EC2에서 인터넷 연결 | `curl -sI https://example.com` | `HTTP/2 200` |
| 서버 내부 응답 | `curl -i http://localhost` | `HTTP/1.1 200 OK` |
| 외부 접속 | 브라우저에서 공인 IP 접속 | 페이지 표시 |

![서버 내부 200 응답](docs/images/04-localhost-200.png)

## 문서

- [트러블슈팅](docs/troubleshooting.md)
- [리소스 정리 체크리스트](docs/cleanup-checklist.md)
