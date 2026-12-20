# 리소스 정리 체크리스트

- 리전: 서울 (ap-northeast-2)
- 정리일: 2026-12-20
- 추적 기준: 실습 리소스 이름을 모두 `codyssey-b3-1-`로 시작하게 하고, 이 이름이 목록에 남아 있는지 확인했습니다.

실행 중인 EC2, EBS 볼륨, 공인 IPv4 주소는 요금이 발생할 수 있어 먼저 정리했습니다. VPC는 EC2가 사용 중이면 삭제할 수 없으므로 EC2가 완전히 종료된 뒤 삭제했습니다.

| 순서 | 리소스 | 결과 | 근거 |
|---|---|---|---|
| 1 | EC2 `codyssey-b3-1-ec2` | [x] 종료됨 | [화면](images/08-ec2-terminated.png) |
| 2 | EBS 볼륨 | [x] 남은 볼륨 없음 | [화면](images/09-ebs-empty.png) |
| 3 | Elastic IP | [x] 할당된 주소 없음 | [화면](images/10-eip-empty.png) |
| 4 | VPC `codyssey-b3-1-vpc` | [x] 삭제됨 | [화면](images/12-vpc-deleted.png) |
| 5 | 서브넷, 라우트 테이블, 보안 그룹 | [x] VPC와 함께 삭제됨 | [삭제 대상 목록](images/11-vpc-delete-list.png) |
| 6 | 인터넷 게이트웨이 `codyssey-b3-1-igw` | [x] VPC와 함께 삭제됨 | [화면](images/13-igw-deleted.png) |
| 7 | 키 페어 `codyssey-b3-1-key` | [x] 삭제됨 | - |
| 8 | NAT Gateway, 로드 밸런서, RDS | [x] 생성하지 않음 | - |
| 9 | Billing | [ ] 비용 반영 후 확인 예정 | - |

목록에 남아 있는 이름 없는 VPC(`172.31.0.0/16`)와 인터넷 게이트웨이는 AWS가 기본으로 만든 것이며 실습에서 사용하지 않았습니다.

## 근거 화면

### EC2 종료
![EC2 종료됨](images/08-ec2-terminated.png)

### EBS 볼륨 없음
![EBS 볼륨 없음](images/09-ebs-empty.png)

### Elastic IP 없음
![Elastic IP 없음](images/10-eip-empty.png)

### VPC와 하위 리소스 삭제
![VPC 삭제 대상 목록](images/11-vpc-delete-list.png)
![VPC 삭제 완료](images/12-vpc-deleted.png)

### 인터넷 게이트웨이 삭제
![인터넷 게이트웨이 삭제 완료](images/13-igw-deleted.png)
