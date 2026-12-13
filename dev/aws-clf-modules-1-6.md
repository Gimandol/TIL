# AWS CLF-C02 시험 실전 정리 — Module 1~6 (핵심 비교 · 함정 · 미니 퀴즈)

> 작성일: `2026-12-13` | 태그: `#aws` `#clf-c02` `#exam-prep` `#cloud` `#networking` `#storage`

AWS Skill Builder `AWS Cloud Practitioner Essentials` (13모듈 과정) **Module 1 ~ Module 6** 내용을 **CLF-C02 실전 문제 풀이 기준**으로 압축 정리한 노트.

---

## 1. 문제 키워드 → 정답 서비스 매핑 (초고속 치트시트)

실전 문제 지문에 아래 키워드가 보이면 바로 대응되는 서비스를 떠올릴 것:

| 지문 키워드 | 정답 서비스 / 개념 |
| :--- | :--- |
| 고정비(CapEx) → 변동비(OpEx), 용량 예측 불필요, 규모의 경제 | **클라우드 컴퓨팅 6가지 장점** |
| 약정 없음, 단기·예측 불가 트래픽 | **EC2 On-Demand** |
| 1/3년 사용량(\$/시간) 약정, **EC2·Fargate·Lambda 걸쳐 유연 적용** (최대 66% 절감) | **Compute Savings Plans** *(특정 리전·인스턴스 패밀리 고정 시 최대 72% → EC2 Instance Savings Plans)* |
| 1/3년 특정 인스턴스 유형/리전 약정, 안정적 상시 워크로드 | **Reserved Instances (RI)** |
| **중단 허용(Fault-tolerant)**, 배치/분석, 최대 **90% 할인** | **EC2 Spot Instances** |
| 기존 소켓/코어 라이선스(**BYOL**), 물리 서버 단독 점유·가시성, 규정 준수 | **EC2 Dedicated Hosts** *(라이선스 언급 없이 하드웨어 격리만 요구 시 Dedicated Instances도 후보)* |
| 트래픽 증감에 맞춰 EC2 **자동 추가/제거** | **Amazon EC2 Auto Scaling** |
| 들어오는 트래픽을 여러 EC2/타깃에 **분산**, 단일 진입점 | **Elastic Load Balancing (ELB)** |
| 컴포넌트 간 **느슨한 결합(Decoupling)**, 메시지 **큐(Queue)** | **Amazon SQS** |
| **Pub/Sub**, 하나의 이벤트/알림을 **여러 구독자(이메일·SMS·SQS·Lambda)** 에게 동시 발송 | **Amazon SNS** |
| 서버 관리 없이 **이벤트 기반 코드 실행** (최대 15분) | **AWS Lambda** |
| AWS 네이티브 컨테이너 관리 / 관리형 Kubernetes | **Amazon ECS** / **Amazon EKS** |
| **EC2 호스트 관리 없이** ECS/EKS 컨테이너 실행 (**서버리스 컨테이너**) | **AWS Fargate** |
| 리전 선택 4대 기준 | **규정 준수(Compliance) · 지연 시간(Latency) · 서비스 가용성 · 요금** |
| 물리적으로 분리된 데이터센터, 다중 배치로 **고가용성(HA)** 확보 | **Availability Zone (AZ)** |
| 전 세계 사용자 근처에 정적/동적 콘텐츠 **캐싱**, 지연 시간 단축 | **Amazon CloudFront (Edge Location)** |
| 온프레미스 데이터센터 내부에 AWS 물리 랙/서비스 직접 배치 | **AWS Outposts** |
| 논리적으로 격리된 가상 네트워크 | **Amazon VPC** |
| 퍼블릭 서브넷 ↔ 인터넷 직접 연결 관문 | **Internet Gateway (IGW)** |
| 프라이빗 서브넷의 인스턴스가 **외부 인터넷으로 아웃바운드 통신** (패치 등) | **NAT Gateway** |
| 공용 인터넷 경유 암호화 연결 vs **전용 물리 회선(저지연·고대역폭)** | **Site-to-Site VPN** vs **AWS Direct Connect** |
| 도메인 이름 ↔ IP 변환 (**DNS**), 상태 확인 기반 라우팅 | **Amazon Route 53** |
| **인스턴스 단위**, Stateful, **Allow 규칙만** 지원 | **Security Group (보안 그룹)** |
| **서브넷 단위**, Stateless, **Allow + Deny(특정 IP 차단)** 지원 | **Network ACL (NACL)** |
| 호스트 물리 디스크 직결, **임시(Ephemeral)** 고속 버퍼·캐시 (중지 시 소멸) | **EC2 Instance Store** |
| 단일 EC2용 **영구 블록 스토리지** (동일 AZ, S3에 스냅샷 백업) | **Amazon EBS** |
| **다중 AZ의 여러 EC2**에서 동시 마운트하는 관리형 Linux 파일 시스템(NFS) | **Amazon EFS** |
| 무제한 **객체 스토리지**, **11 9s(99.999999999%) 내구성**, 리전 단위 | **Amazon S3** |
| 액세스 패턴을 모르거나 불규칙하게 변할 때 자동 비용 최적화 | **S3 Intelligent-Tiering** |
| 드물게 조회하지만 **즉시 액세스** 필요 / 재생성 가능한 저비용 단일 AZ | **S3 Standard-IA** / **S3 One Zone-IA** |
| 장기 보관 아카이브 (**밀리초 / 분~시간 / 12시간 이내(Standard)~48시간(Bulk)·최저가**) | **S3 Glacier Instant / Flexible / Deep Archive** |

---

## 2. 시험 빈출 비교표 (헷갈리는 3대 영역)

### A. Security Group vs. Network ACL (Module 5)
| 비교 항목 | Security Group | Network ACL (NACL) |
| :--- | :--- | :--- |
| **적용 범위** | 인스턴스(ENI) 레벨 | 서브넷 레벨 |
| **상태 유지** | **Stateful** (인바운드 허용 시 응답 자동 허용) | **Stateless** (인바운드·아웃바운드 각각 규칙 필요) |
| **허용/거부 규칙** | **Allow만 가능** (기본: 인바운드 전체 거부 / 아웃바운드 전체 허용) | **Allow + Deny 모두 가능** (기본 NACL: 전체 허용 / 커스텀 NACL: 규칙 추가 전 전체 거부) |
| **규칙 평가** | 모든 규칙을 종합 평가 | **낮은 번호부터 순서대로** 평가 (일치 시 종료) |
| **실전 출제 포인트** | 기본 방화벽 역할 | **"특정 악성 IP 대역을 명시적으로 차단(Deny)"** 나오면 무조건 NACL |

### B. EBS vs. EFS vs. S3 vs. Instance Store (Module 6)
| 서비스 | 스토리지 유형 | 범위(Scope) | 영구성 | 핵심 실전 포인트 |
| :--- | :--- | :--- | :--- | :--- |
| **Instance Store** | 블록 (임시) | 단일 EC2 호스트 | **비영구** (중지/종료 시 삭제) | 버퍼·캐시·스크래치 데이터 |
| **Amazon EBS** | 블록 (영구) | **단일 AZ** (단일 EC2 연결) | 영구 (EC2 종료 후에도 유지 가능) | OS 부트 볼륨, EC2 위 DB, 스냅샷은 S3 저장 |
| **Amazon EFS** | 파일 (NFS) | **리전 (다중 AZ 공유)** | 영구 | 여러 Linux EC2가 **동시에 파일 공유**, 자동 확장 |
| **Amazon S3** | 객체 (Object) | **리전 (다중 AZ 자동 복제)** | 영구 (**11 9s** 내구성) | 정적 웹사이트, 이미지/영상, 데이터 레이크, 백업 |

### C. S3 스토리지 클래스 (조회 속도 vs 비용)
```
[자주 액세스 / 비쌈]                                           [장기 아카이브 / 최저가]
S3 Standard → Intelligent-Tiering → Standard-IA / One Zone-IA → Glacier Instant → Glacier Flexible → Glacier Deep Archive
                                                                  (밀리초)         (분~시간)          (12시간 이내~48시간)
```

---

## 3. 실전 함정 (오답 주의 Top 6)

1. **"특정 IP를 차단(Deny)해야 한다"** → Security Group은 Deny 규칙이 없으므로 **Network ACL**이 정답.
2. **"EBS는 리전 전체의 여러 EC2에 동시 연결된다"** → **거짓(X)**. EBS는 **단일 AZ** 종속이며, 다중 AZ 공유 파일시스템은 **EFS**.
3. **"EC2를 중지(Stop)했다 다시 켜면 Instance Store 데이터가 유지된다"** → **거짓(X)**. 재부팅(Reboot)은 유지되지만 **중지(Stop)/종료(Terminate) 시 소멸**한다.
4. **"중요한 프로덕션 데이터베이스에 Spot Instance를 사용한다"** → **거짓(X)**. Spot은 2분 알림 후 중단될 수 있어 배치·상태 비저장(Stateless) 작업에만 적합.
5. **"CloudFront는 가용 영역(AZ)에 콘텐츠를 캐싱한다"** → **거짓(X)**. CloudFront는 전 세계 **엣지 로케이션(Edge Location)** 을 사용한다.
6. **"AWS Direct Connect는 기본적으로 트래픽을 암호화한다"** → **거짓(X)**. 전용 물리 회선으로 보안을 높이지만 기본 암호화는 없으며, 암호화가 필요하면 **VPN과 병행**한다.

---

## 4. 실전 미니 퀴즈 (자가 점검 6문항)

**Q1.** 트래픽 패턴을 예측하기 어렵고, 객체별 액세스 빈도가 수시로 바뀌는 대용량 이미지를 운영 부담 없이 가장 비용 효율적으로 저장할 S3 클래스는?
<details>
<summary>정답 및 해설 보기</summary>

- **정답:** `S3 Intelligent-Tiering`
- **해설:** 액세스 패턴이 불규칙하거나 예측 불가할 때 자동으로 최적의 액세스 계층으로 이동시켜 비용을 절감한다.
</details>

**Q2.** 여러 가용 영역(AZ)에 분산 배치된 Linux EC2 인스턴스들이 하나의 공통 파일 디렉터리에 동시에 읽기/쓰기를 수행해야 한다. 가장 적합한 서비스는?
<details>
<summary>정답 및 해설 보기</summary>

- **정답:** `Amazon EFS`
- **해설:** 다중 AZ·다중 Linux EC2 동시 마운트 공유 파일 스토리지(NFS)는 EFS. (EBS는 단일 AZ, S3는 객체 스토리지)
</details>

**Q3.** VPC 내 특정 서브넷으로 들어오는 의심스러운 IP 대역의 트래픽을 명시적으로 차단(Deny)하려고 한다. 어떤 기능을 사용해야 하는가?
<details>
<summary>정답 및 해설 보기</summary>

- **정답:** `Network ACL (NACL)`
- **해설:** Security Group은 Allow 규칙만 지원하므로 명시적 Deny가 필요하면 서브넷 단위의 NACL을 사용한다.
</details>

**Q4.** 주문 서비스와 결제 서비스가 서로 직접 호출하지 않고, 주문이 폭주해도 메시지가 유실되지 않도록 비동기 큐로 느슨하게 결합(Decouple)하려고 한다. 적합한 서비스는?
<details>
<summary>정답 및 해설 보기</summary>

- **정답:** `Amazon SQS`
- **해설:** 큐 기반 느슨한 결합은 SQS. 여러 구독자에게 동시에 알림을 푸시(Pub/Sub)하는 경우는 SNS.
</details>

**Q5.** 컨테이너 기반 애플리케이션을 운영하되, 기반이 되는 EC2 서버의 프로비저닝·패치·크기 조정 부담을 완전히 없애고 싶다. ECS/EKS와 함께 선택해야 할 컴퓨팅 엔진은?
<details>
<summary>정답 및 해설 보기</summary>

- **정답:** `AWS Fargate`
- **해설:** Fargate는 ECS/EKS용 서버리스 컨테이너 컴퓨팅 엔진이다.
</details>

**Q6.** 법적 규정으로 7년간 보관해야 하는 감사 로그가 있다. 거의 조회할 일이 없으며, 조회 요청 시 12시간 이내 복구만 되면 된다. 가장 저렴한 S3 스토리지 클래스는?
<details>
<summary>정답 및 해설 보기</summary>

- **정답:** `S3 Glacier Deep Archive`
- **해설:** 연 1~2회 미만 액세스 + 12시간 복구 허용 조건에서 최저 비용 스토리지 클래스다.
</details>

---

## 다음 목표
- `Module 7 (Databases)` ~ `Module 13 (Well-Architected)` 완주 후 동일 포맷으로 Part 2 실전 정리 추가
