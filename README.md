# 🧾 zzangpay-server

**QR 결제요청 생성 / 검증 + 결제 상태 관리 + 온체인 트랜잭션 모니터링 서버 (Sepolia Testnet)**

`zzangpay-server`는 `zzangpay-mobile`이 온체인 결제를 수행할 수 있도록  
**결제요청(Payment Request)을 생성하고 QR Payload를 발급**하며,  
모바일로부터 전달받은 **TxHash를 기반으로 Sepolia 체인에서 결제 성공 여부를 확인(모니터링)하고 상태를 업데이트**하는 백엔드 서버입니다.

> 핵심 원칙  
> - 서버는 **사용자의 Private Key를 절대 보지 않습니다**
> - 트랜잭션 **서명 및 전송은 모바일 앱이 수행**
> - 서버는 **결제요청 관리 + 체인 조회(읽기) + 상태 관리**만 수행

---

# 🚀 Project Overview

zzangpay는 **Web2 결제 UX + Web3 블록체인 인프라**를 결합한 QR 결제 시스템입니다.

Backend는 다음과 같은 역할을 수행합니다.

- 결제 요청 생성
- QR Payload 발급
- 결제 요청 조회 API 제공
- TxHash 수신 및 상태 관리
- Sepolia 네트워크에서 트랜잭션 확인
- 결제 상태 업데이트

---

# 🏗 System Architecture

```
Merchant System
      │
      │ 결제 요청 생성
      ▼
zzangpay-api (Backend)
      │
      │ QR Code 발급
      ▼
User (Scan QR)
      │
      ▼
zzangpay-mobile
      │
      │ 결제 요청 조회
      │ 트랜잭션 서명
      │ 트랜잭션 전송
      ▼
Ethereum Sepolia Network
      │
      ▼
Transaction Confirmed
      │
      ▼
zzangpay-api (Tx Monitoring & Status Update)
```

---

# 📌 Backend Responsibilities

### 1️⃣ Payment Request 관리

- 결제 요청 생성
- 결제 요청 조회
- 결제 만료 처리
- 중복 결제 방지
- 결제 상태 관리

---

### 2️⃣ QR Payload 생성

QR 코드에는 최소한의 정보만 포함합니다.

```
{
  "schema": "zzangpay:qr:v1",
  "paymentRequestId": "payreq_20260304_0001",
  "apiBaseUrl": "https://api.zzangpay.dev"
}
```

실제 결제 정보는 **Backend API에서 조회합니다.**

---

### 3️⃣ Blockchain Transaction Monitoring

모바일에서 전달받은 TxHash를 기준으로

- 트랜잭션 존재 여부 확인
- receipt 조회
- confirmations 계산
- 결제 성공/실패 판단

---

# 💳 Payment Status State Machine

```
REQUESTED
   │
   │ (mobile sends tx)
   ▼
SENT
   │
   │ (confirmations >= N)
   ▼
CONFIRMED
```

예외 상태

```
REQUESTED -> EXPIRED
REQUESTED -> CANCELED
SENT -> FAILED
```

---

# ⛓ On-chain Transaction Verification

서버는 TxHash를 기반으로 다음을 검증합니다.

- Transaction receipt 존재 여부
- Transaction status
- Confirmations 수
- 송금 주소 검증 (옵션)

---

# 🧰 Tech Stack

Backend

- Node.js
- TypeScript
- NestJS

Database

- mysql
- TypeORM

Blockchain

- ethers.js
- Ethereum Sepolia

Infrastructure

- 

---

# 📁 Project Structure

```
Empty

```

---

# ✅ MVP Scope

- 결제 요청 생성
- QR Payload 발급
- 결제 요청 조회 API
- TxHash 수신
- Sepolia 트랜잭션 조회
- 결제 상태 업데이트

# 🔒 Security

- 서버는 Private Key를 절대 저장하지 않음
- 결제 트랜잭션은 모바일에서 서명
- QR Payload에는 최소 정보만 포함
- (권장) QR Payload 서명 검증

# 🗺 Future Roadmap

- ERC20 결제 지원
- Payment Smart Contract
- Merchant Dashboard
- 실시간 결제 상태 WebSocket
- DAO 기반 모임통장 결제
