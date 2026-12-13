# AWS Cloud Practitioner Essentials (CLF-C02) — Module 1~6 핵심 정리

> 작성일: `2026-12-13` | 태그: `#aws` `#clf-c02` `#cloud` `#networking` `#storage`

AWS Skill Builder `AWS Cloud Practitioner Essentials` (13모듈 과정) 중 **Module 1 ~ Module 6** 핵심 개념과 시험 빈출 비교 포인트 정리.

---

## Module 1. Introduction to the Cloud (클라우드 개요)
- **클라우드 컴퓨팅 정의:** IT 리소스를 인터넷을 통해 **온디맨드(On-Demand)** 로 제공하고, 사용한 만큼만 지불(Pay-as-you-go)하는 모델
- **배포 모델 (Deployment Models):**
  - **Cloud-based (All-in Cloud):** 모든 애플리케이션을 클라우드에서 실행/신규 구축
  - **On-premises (Private Cloud):** 자체 데이터센터에 가상화·리소스 관리 도구로 배포
  - **Hybrid:** 온프레미스 인프라와 클라우드 리소스를 연계 운영
- **클라우드의 6가지 장점:**
  1. 고정 비용 → 가변 비용 전환 (CapEx → OpEx)
  2. 규모의 경제로 인한 비용 절감
  3. 용량 예측 불필요 (탄력적 확장/축소)
  4. 속도 및 민첩성 향상
  5. 데이터센터 운영·유지보수 투자 중단
  6. 몇 분 만에 전 세계 배포 가능

---

## Module 2. Compute in the Cloud (EC2 & 확장성)
- **Amazon EC2 (Elastic Compute Cloud):** 크기 조정이 가능한 가상 서버 제공
- **주요 인스턴스 패밀리:**
  - `General Purpose` (범용): 컴퓨팅·메모리·네트워킹 균형 (웹 서버, 코드 리포지토리)
  - `Compute Optimized` (컴퓨팅 최적화): 고성능 프로세서 (배치 처리, 고트래픽 웹/게임 서버)
  - `Memory Optimized` (메모리 최적화): 대용량 메모리 데이터셋 처리 (고성능 DB, 인메모리 캐시)
  - `Accelerated Computing` (가속 컴퓨팅): GPU/FPGA 등 하드웨어 가속 (ML, 그래픽)
  - `Storage Optimized` (스토리지 최적화): 높은 순차 읽기/쓰기 IOPS (데이터 웨어하우스, 분산 파일시스템)
- **EC2 요금 모델 비교:**

| 요금 옵션 | 특징 | 적합한 워크로드 |
| :--- | :--- | :--- |
| **On-Demand** | 약정 없음, 초/시간 단위 과금 | 단기·불규칙·예측 불가 워크로드 |
| **Savings Plans** | 1년/3년 일정 사용량(\$/시간) 약정, 최대 72% 절감 | EC2·Fargate·Lambda 걸쳐 유연하게 비용 절감 |
| **Reserved Instances** | 1년/3년 특정 인스턴스 속성 약정, 최대 72% 절감 | 안정적·예측 가능한 상시 워크로드 |
| **Spot Instances** | 유휴 용량 최대 90% 할인, 2분 전 알림 후 중단 가능 | 중단 허용 배치·분석·테스트 작업 |
| **Dedicated Hosts** | 물리 서버 전체 점유 (BYOL, 규정 준수) | 소켓/코어 기반 라이선스·엄격한 규제 |

- **확장성 & 트래픽 분산:**
  - **Amazon EC2 Auto Scaling:** 수요 변화에 따라 인스턴스 수를 자동 증감 (Dynamic / Predictive Scaling)
  - **Elastic Load Balancing (ELB):** 들어오는 트래픽을 여러 대상(EC2 등)에 자동 분산, 단일 진입점 제공

---

## Module 3. Exploring Compute Services (메시징 · 서버리스 · 컨테이너)
- **애플리케이션 분리 (Decoupling) 메시징:**
  - **Amazon SQS (Simple Queue Service):** 메시지 **큐(Queue)** 기반 비동기 처리 (컴포넌트 간 느슨한 결합)
  - **Amazon SNS (Simple Notification Service):** **Pub/Sub** 모델로 단일 토픽에서 여러 구독자(이메일, SMS, SQS, Lambda 등)에게 동시 발행
- **서버리스 (Serverless):**
  - **AWS Lambda:** 서버 프로비저닝 없이 이벤트 기반으로 코드 실행 (최대 실행 시간 15분, 요청 수·실행 시간 기준 과금)
- **컨테이너 (Containers):**
  - **Amazon ECS:** AWS 네이티브 컨테이너 오케스트레이션
  - **Amazon EKS:** 관리형 Kubernetes 서비스
  - **AWS Fargate:** ECS/EKS용 **서버리스 컴퓨팅 엔진** (EC2 호스트 관리 불필요)

---

## Module 4. Going Global (글로벌 인프라)
- **Region (리전):** 전 세계 지리적 영역. 선택 기준 4가지 = **규정 준수(Compliance), 지연 시간(Latency), 서비스 가용성, 요금(Pricing)**
- **Availability Zone (AZ, 가용 영역):** 리전 내 물리적으로 분리된 1개 이상의 데이터센터 (독립 전력·냉각·네트워크, 고속 광섬유 연결 → 다중 AZ 배치로 고가용성 확보)
- **Edge Locations (엣지 로케이션):** **Amazon CloudFront (CDN)** 가 콘텐츠를 사용자 가까이에 캐싱하여 지연 시간 단축, **Amazon Route 53** DNS 및 **AWS Shield / WAF** 보호에도 활용
- **AWS Outposts:** 온프레미스 데이터센터 내부에 AWS 인프라·서비스를 확장 배치

---

## Module 5. Networking (네트워킹)
- **Amazon VPC (Virtual Private Cloud):** 논리적으로 격리된 가상 네트워크 공간
  - **Public Subnet:** **Internet Gateway (IGW)** 를 통해 외부 인터넷과 직접 통신 가능 (웹 서버 등)
  - **Private Subnet:** 외부 직접 접근 차단 (DB, 내부 애플리케이션), 외부 통신 필요 시 NAT Gateway 경유
- **하이브리드 연결:**
  - **AWS Site-to-Site VPN:** 공용 인터넷 위 암호화 터널 (빠른 구축)
  - **AWS Direct Connect:** 온프레미스 ↔ AWS 간 **전용 물리 회선** (안정적 대역폭, 저지연, 보안 강화)
- **네트워크 보안 계층 비교 (시험 단골!):**

| 구분 | Security Group (보안 그룹) | Network ACL (NACL) |
| :--- | :--- | :--- |
| **적용 단위** | 인스턴스(ENI) 레벨 | 서브넷 레벨 |
| **상태 유지** | **Stateful** (인바운드 허용 시 응답 아웃바운드 자동 허용) | **Stateless** (인바운드·아웃바운드 각각 규칙 명시 필요) |
| **규칙 유형** | **Allow(허용) 규칙만** 지원 | **Allow(허용) + Deny(거부)** 모두 지원 |
| **평가 방식** | 모든 규칙을 종합 평가 | 번호 순서대로 평가 (일치 시 즉시 적용) |

- **Amazon Route 53:** 고가용성 DNS 웹 서비스 (도메인 이름을 IP 주소로 변환)

---

## Module 6. Storage (스토리지)
- **스토리지 3종 핵심 비교:**

| 서비스 | 유형 | 특징 및 주요 용도 |
| :--- | :--- | :--- |
| **Amazon EBS** | 블록 스토리지 | 단일 EC2 인스턴스에 연결되는 가상 하드 드라이브 (동일 AZ 내, 스냅샷으로 S3 백업) |
| **Amazon EFS** | 파일 스토리지 | **여러 EC2 인스턴스(다중 AZ)** 에서 동시에 마운트 가능한 관리형 NFS 파일 시스템 (Linux) |
| **Amazon S3** | 객체 스토리지 | 리전 단위 무제한 확장, **99.999999999% (11 9s) 내구성**, 정적 웹 호스팅·이미지/로그/데이터 레이크 |

- *(참고)* **EC2 Instance Store:** 호스트 물리 서버에 직결된 **임시(Ephemeral)** 블록 스토리지 — 인스턴스 중지/종료 시 데이터 소멸
- **Amazon S3 주요 스토리지 클래스:**
  - `S3 Standard`: 자주 액세스하는 데이터 (최소 3개 AZ)
  - `S3 Intelligent-Tiering`: 액세스 패턴이 불규칙/변화할 때 자동으로 비용 최적 티어로 이동
  - `S3 Standard-IA` / `One Zone-IA`: 드물게 액세스하지만 즉시 조회 필요 (One Zone-IA는 단일 AZ, 재생성 가능한 백업)
  - `S3 Glacier Instant / Flexible / Deep Archive`: 장기 아카이브 보관 (조회 지연 시간: 밀리초 → 분/시간 → 12시간, Deep Archive가 최저 비용)

---

## 다음 학습 범위
- **Module 7 ~ 13:** Databases (RDS/DynamoDB/Aurora/Redshift) → AI/ML & Analytics → Security (Shared Responsibility, IAM) → Monitoring & Governance (CloudWatch/CloudTrail) → Pricing & Support → Migration → Well-Architected Framework
