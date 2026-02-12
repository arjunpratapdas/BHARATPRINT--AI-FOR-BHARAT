# BharatPrint AI - Design Document

## 1. Architecture Overview

### 1.1 Three-Layer Architecture Model

```
┌─────────────────────────────────────────────────────────────┐
│                    PRESENTATION LAYER                        │
│  (React Frontend - Merchant Dashboard & Customer Portal)     │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│                      AGENT LAYER                             │
│  (Kiro Orchestration + Amazon Bedrock + Amazon Q)            │
│  - Viral Growth & Quality Agent                              │
│  - Secure Routing Agent                                      │
│  - Demand Prediction Agent                                   │
│  - Conversational Support Agent (Amazon Q)                   │
│  - Dynamic Payout Agent                                      │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│                      DATA LAYER                              │
│  (PostgreSQL + S3 + DynamoDB + Encryption Services)          │
│  - User & Merchant Data                                      │
│  - Document Storage (Encrypted)                              │
│  - Job Queue & Status                                        │
│  - Audit Logs & Compliance Records                           │
└─────────────────────────────────────────────────────────────┘
```

### 1.2 System Components

| Component | Technology | Purpose |
|-----------|-----------|---------|
| **Frontend** | React 18 + Tailwind CSS | Merchant dashboard & customer portal |
| **Backend API** | Python Flask/FastAPI | REST API for frontend & agents |
| **Agent Orchestration** | Kiro | Coordinates multi-agent workflows |
| **LLM Backbone** | Amazon Bedrock (Claude 3.5 Sonnet) | Reasoning for all agents |
| **Conversational AI** | Amazon Q | Multilingual support for merchants |
| **Database** | PostgreSQL | Transactional data (users, jobs, payouts) |
| **Document Storage** | Amazon S3 | Encrypted document storage |
| **Cache** | Redis | Real-time queue & session management |
| **Message Queue** | AWS SQS | Async job processing |
| **Encryption** | AWS KMS | Key management & encryption |
| **Monitoring** | CloudWatch + X-Ray | Observability & debugging |

---

## 2. Frontend Design

### 2.1 Design Principles for Low-Literacy Merchants

- **Visual-First**: Minimize text; use icons, colors, and visual indicators
- **QR-First Entry**: All customer flows start with QR code scanning
- **One-Click Actions**: Reduce decision fatigue; pre-populate defaults
- **Multilingual Support**: Hindi, English, regional languages
- **Offline-Ready**: Core features work without internet (sync when online)
- **Large Touch Targets**: Buttons and inputs sized for mobile use

### 2.2 Merchant Dashboard Layout

```
┌─────────────────────────────────────────────────────────────┐
│  BharatPrint | [Merchant Name] | [Earnings] | [Settings]    │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │  LIVE QUEUE (Real-time)                                 │ │
│  │  ┌──────────────────────────────────────────────────┐   │ │
│  │  │ Job #1234 | 5 pages | Ready | [Mark Complete]   │   │ │
│  │  │ Job #1235 | 10 pages | Processing | ETA: 5 min  │   │ │
│  │  │ Job #1236 | 3 pages | Received | [Start]        │   │ │
│  │  └──────────────────────────────────────────────────┘   │ │
│  └─────────────────────────────────────────────────────────┘ │
│                                                               │
│  ┌──────────────────┐  ┌──────────────────┐                 │
│  │ DEMAND FORECAST  │  │ EARNINGS TODAY   │                 │
│  │ Peak: 2-4 PM     │  │ ₹1,250 (+₹150)   │                 │
│  │ Avg: 8 jobs/hr   │  │ [Withdraw]       │                 │
│  └──────────────────┘  └──────────────────┘                 │
│                                                               │
│  ┌──────────────────┐  ┌──────────────────┐                 │
│  │ LEADERBOARD      │  │ PRINT CHAMPION   │                 │
│  │ Rank: #42        │  │ Badge Progress   │                 │
│  │ Referrals: 12    │  │ 8/10 referrals   │                 │
│  └──────────────────┘  └──────────────────┘                 │
│                                                               │
└─────────────────────────────────────────────────────────────┘
```

### 2.3 Customer Portal Flow

```
1. QR Scan
   ↓
2. Upload Document(s)
   ├─ Drag & Drop / File Picker
   ├─ Real-time Encryption
   └─ Preview
   ↓
3. Set Self-Destruct Timer
   ├─ Default: 24 hours post-completion
   └─ Custom: 1-72 hours
   ↓
4. Confirm & Submit
   ├─ Receive Job ID
   └─ Get Merchant Contact Info
   ↓
5. Track Status (Real-time)
   ├─ Live Updates
   ├─ Estimated Completion
   └─ Pickup Instructions
   ↓
6. Rate & Provide Feedback
   ├─ Star Rating (1-5)
   ├─ Optional Comments
   └─ Referral Code Display
```

### 2.4 Key UI Components

| Component | Purpose | Behavior |
|-----------|---------|----------|
| **QR Scanner** | Entry point for customers | Auto-focus, large viewfinder, haptic feedback |
| **Job Queue Card** | Display individual jobs | Swipe to expand, one-click status update |
| **Real-time Counter** | Show live metrics | Updates every 5 seconds (jobs, earnings, referrals) |
| **Demand Chart** | Visualize hourly forecast | Bar chart with color coding (green=low, red=high) |
| **Leaderboard** | Gamification display | Scrollable, shows rank, badges, rewards |
| **Self-Destruct Timer** | Security control | Countdown timer, visual warning at 1 hour |

---

## 3. AI Agent Design

### 3.1 Viral Growth & Quality Agent

**Architecture**:
```
Input: Referral Event (new user sign-up via referral code)
  ↓
[Quality Scoring Module]
  - Analyze referrer's history (conversion rate, fraud score)
  - Analyze referee's behavior (first job completion, payment)
  - Calculate referral quality score (0-100)
  ↓
[K-Factor Optimizer]
  - Estimate viral coefficient impact
  - Adjust reward amount based on quality
  - Update "Print Champion" badge eligibility
  ↓
[Fraud Detection]
  - Detect bot activity (multiple accounts, same IP)
  - Detect referral loops (circular referrals)
  - Flag suspicious patterns for review
  ↓
[Payout Pool Allocation]
  - Calculate reward split (referrer: 60%, referee: 40%)
  - Check payout pool balance
  - Queue payout if funds available
  ↓
Output: Referral Accepted/Rejected + Reward Amount
```

**Key Algorithms**:
- **Quality Score**: `Q = (Referrer_Conversion_Rate × 0.4) + (Referee_Engagement × 0.3) + (Fraud_Score × 0.3)`
- **K-Factor Calculation**: `K = (New_Users_from_Referral / Total_New_Users) × (Avg_Referral_Value / CAC)`
- **Reward Adjustment**: `Reward = Base_Reward × (Quality_Score / 100) × (Payout_Pool_Available / Payout_Pool_Target)`

**Bedrock Integration**:
- Use Claude 3.5 Sonnet for reasoning about referral quality
- Analyze user behavior patterns and detect anomalies
- Generate recommendations for seasonal competitions

---

### 3.2 Secure Routing Agent

**Architecture**:
```
Input: Document Upload Event
  ↓
[Encryption Module]
  - Generate unique encryption key (per document)
  - Encrypt document with AES-256
  - Store key in AWS KMS (separate from document)
  ↓
[Self-Destruct Timer]
  - Parse user-specified timer (1-72 hours)
  - Calculate deletion timestamp
  - Schedule deletion job in SQS
  ↓
[Access Control]
  - Create access token for merchant
  - Token expires after job completion
  - Log all access attempts
  ↓
[Audit Logging]
  - Record: who accessed, when, from where, what action
  - Store in immutable audit log (DynamoDB)
  - Generate compliance reports
  ↓
Output: Encrypted Document + Access Token + Deletion Schedule
```

**Security Guarantees**:
- **Zero-Knowledge**: Platform cannot read document content
- **End-to-End Encryption**: Encrypted before leaving user's device
- **Automatic Deletion**: No manual intervention required
- **Audit Trail**: Complete record of all access attempts
- **Key Rotation**: Encryption keys rotated quarterly

**Bedrock Integration**:
- Use Claude 3.5 Sonnet to detect anomalous access patterns
- Analyze access logs for suspicious behavior
- Generate security recommendations

---

### 3.3 Demand Prediction Agent

**Architecture**:
```
Input: Historical Job Data (volume, timing, complexity)
  ↓
[Data Aggregation]
  - Collect job data for past 30 days
  - Segment by hour, day of week, merchant
  - Normalize for merchant size
  ↓
[Pattern Recognition]
  - Identify hourly patterns (peak hours)
  - Identify weekly patterns (weekday vs. weekend)
  - Identify seasonal patterns (exams, festivals)
  ↓
[Forecasting]
  - Use time-series forecasting (ARIMA, Prophet)
  - Generate 7-day hourly forecast
  - Calculate confidence intervals
  ↓
[Recommendations]
  - Suggest staffing levels for peak hours
  - Alert merchant to predicted demand spikes
  - Recommend resource allocation
  ↓
Output: Hourly Forecast + Recommendations + Confidence Score
```

**Forecast Accuracy Target**: MAPE < 15%

**Bedrock Integration**:
- Use Claude 3.5 Sonnet for contextual reasoning
- Analyze external factors (holidays, events, weather)
- Generate natural language recommendations for merchants

---

### 3.4 Conversational Support Agent (Amazon Q)

**Architecture**:
```
Input: Merchant Query (natural language, any language)
  ↓
[Language Detection]
  - Detect language (Hindi, English, regional)
  - Translate to English if needed
  ↓
[Intent Recognition]
  - Classify query type (troubleshooting, best practices, account)
  - Extract key entities (job ID, merchant ID, issue type)
  ↓
[Context Retrieval]
  - Fetch merchant's recent activity
  - Retrieve relevant help articles
  - Look up similar resolved queries
  ↓
[Response Generation]
  - Use Amazon Q to generate contextual response
  - Include step-by-step instructions if needed
  - Provide visual aids (screenshots, diagrams)
  ↓
[Escalation Decision]
  - If confidence < 70%, escalate to human support
  - Create support ticket with context
  - Notify human agent
  ↓
Output: Response (AI or Human) + Confidence Score
```

**Supported Languages**: Hindi, English, Tamil, Telugu, Kannada, Marathi, Bengali

**Resolution Rate Target**: > 70% (AI-only, without escalation)

---

### 3.5 Dynamic Payout Agent

**Architecture**:
```
Input: Payout Trigger (daily, weekly, or on-demand)
  ↓
[Earnings Calculation]
  - Calculate base commission (per job)
  - Calculate referral bonuses
  - Apply quality adjustments
  - Deduct any chargebacks or fraud penalties
  ↓
[Payout Pool Check]
  - Check available balance in payout pool
  - Calculate total payouts due
  - Determine if pool is sufficient
  ↓
[Fraud Prevention]
  - Verify no duplicate payouts
  - Check for unusual patterns (sudden spike)
  - Validate merchant account status
  ↓
[Payout Scheduling]
  - Queue payouts in settlement system
  - Generate payout report
  - Schedule bank transfer (48-hour window)
  ↓
[Monitoring]
  - Alert if pool depletion imminent (< 20% remaining)
  - Track cash burn rate
  - Recommend pool replenishment
  ↓
Output: Payout Confirmation + Settlement Report + Pool Status
```

**Payout Pool Management**:
- Fixed monthly budget (e.g., ₹50 lakhs)
- Allocate 60% to merchants, 40% to customers
- Adjust allocation based on growth stage
- Alert if burn rate exceeds 15% of monthly revenue

**Bedrock Integration**:
- Use Claude 3.5 Sonnet for anomaly detection
- Analyze payout patterns for fraud
- Generate financial forecasts and recommendations

---

## 4. AWS Service Mapping

### 4.1 Compute & Orchestration

| Service | Purpose | Configuration |
|---------|---------|----------------|
| **Kiro** | Multi-agent orchestration | Coordinates all 5 agents; manages workflows |
| **AWS Lambda** | Serverless compute | Async job processing, scheduled tasks |
| **ECS/Fargate** | Container orchestration | Backend API, worker services |
| **API Gateway** | REST API management | Rate limiting, authentication, logging |

### 4.2 AI & Machine Learning

| Service | Purpose | Configuration |
|---------|---------|----------------|
| **Amazon Bedrock** | LLM backbone | Claude 3.5 Sonnet for all agents |
| **Amazon Q** | Conversational AI | Multilingual support for merchants |
| **SageMaker** | ML model training | Demand forecasting, fraud detection |

### 4.3 Data & Storage

| Service | Purpose | Configuration |
|---------|---------|----------------|
| **RDS PostgreSQL** | Transactional database | Users, merchants, jobs, payouts |
| **DynamoDB** | NoSQL database | Audit logs, real-time queue, sessions |
| **S3** | Document storage | Encrypted document storage with versioning |
| **ElastiCache Redis** | In-memory cache | Real-time queue, session management |
| **Kinesis** | Data streaming | Real-time job status updates |

### 4.4 Security & Compliance

| Service | Purpose | Configuration |
|---------|---------|----------------|
| **AWS KMS** | Key management | Encryption key storage & rotation |
| **Secrets Manager** | Secret storage | API keys, database credentials |
| **IAM** | Access control | Role-based access for agents & services |
| **CloudTrail** | Audit logging | Track all API calls & data access |
| **VPC** | Network isolation | Private subnets for sensitive services |

### 4.5 Monitoring & Observability

| Service | Purpose | Configuration |
|---------|---------|----------------|
| **CloudWatch** | Metrics & logs | Agent performance, API latency, errors |
| **X-Ray** | Distributed tracing | Trace requests across agents & services |
| **SNS** | Notifications | Alerts for pool depletion, fraud detection |
| **EventBridge** | Event routing | Trigger agents based on events |

---

## 5. Data Flow Diagrams

### 5.1 Customer Document Upload Flow

```
Customer (Phone)
    ↓
[QR Scan] → BharatPrint Portal
    ↓
[Upload Document] → API Gateway
    ↓
[Encrypt (AES-256)] → AWS KMS
    ↓
[Store in S3] + [Create Access Token]
    ↓
[Schedule Self-Destruct] → SQS
    ↓
[Notify Merchant] → SNS
    ↓
[Real-time Update] → Merchant Dashboard (WebSocket)
```

### 5.2 Merchant Queue Management Flow

```
Incoming Job (SQS)
    ↓
[Demand Prediction Agent] → Estimate Complexity
    ↓
[Prioritize in Queue] → DynamoDB
    ↓
[Real-time Update] → Merchant Dashboard
    ↓
[Merchant Updates Status] → API
    ↓
[Notify Customer] → SMS + In-app
    ↓
[Job Completion] → Trigger Payout Agent
```

### 5.3 Referral & Payout Flow

```
New User Sign-up (via Referral Code)
    ↓
[Quality Agent] → Score Referral Quality
    ↓
[Fraud Detection] → Check for Bot Activity
    ↓
[K-Factor Optimizer] → Calculate Reward
    ↓
[Payout Pool Check] → Verify Funds Available
    ↓
[Queue Payout] → SQS
    ↓
[Daily Settlement] → Bank Transfer (48 hours)
    ↓
[Update Leaderboard] → Real-time Display
```

---

## 6. Responsible AI & Compliance

### 6.1 GDPR Compliance

- **Data Minimization**: Collect only necessary data (name, phone, email)
- **Consent Management**: Explicit opt-in for data processing
- **Right to Deletion**: Users can request data deletion (except audit logs)
- **Data Portability**: Export user data in standard format (JSON)
- **Privacy Policy**: Clear, transparent, available in multiple languages

### 6.2 India's DPDP Act Compliance

- **Data Principal Rights**: Honor all rights under DPDP Act
- **Consent Records**: Maintain audit trail of all consents
- **Data Localization**: Store all data in India (AWS Mumbai region)
- **Grievance Redressal**: Dedicated support for data-related complaints
- **Data Protection Officer**: Designated DPO for oversight

### 6.3 Document Security & Encryption

- **Encryption at Rest**: AES-256 encryption for all documents in S3
- **Encryption in Transit**: TLS 1.3 for all data transmission
- **Key Management**: AWS KMS for encryption key storage & rotation
- **Zero-Knowledge Architecture**: Platform cannot access document content
- **Automatic Deletion**: Documents deleted per user-specified timer

### 6.4 Audit Logging & Compliance

- **Immutable Audit Logs**: All access attempts logged in DynamoDB
- **Audit Trail**: Who accessed, when, from where, what action
- **Compliance Reports**: Automated reports for GDPR/DPDP audits
- **Retention Policy**: Audit logs retained for 7 years (regulatory requirement)
- **Access Control**: Only authorized personnel can view audit logs

### 6.5 Fraud Prevention & Detection

- **Referral Fraud Detection**: Identify bot activity, circular referrals, duplicate accounts
- **Payout Fraud Detection**: Detect unusual patterns, chargebacks, unauthorized withdrawals
- **Document Tampering Detection**: Verify document integrity, detect unauthorized modifications
- **Account Takeover Detection**: Monitor for suspicious login attempts, unusual activity
- **Manual Review**: Escalate high-risk cases to human review

### 6.6 Bias & Fairness

- **Algorithmic Fairness**: Ensure demand forecasting doesn't discriminate by merchant size
- **Referral Quality Scoring**: Prevent bias against new merchants or customers
- **Payout Allocation**: Ensure fair distribution across all merchants
- **Monitoring**: Regular audits for bias in AI agent decisions
- **Transparency**: Explain AI decisions to users (e.g., why referral was rejected)

### 6.7 Responsible AI Principles

- **Transparency**: Clear communication about AI usage
- **Accountability**: Humans responsible for AI decisions
- **Fairness**: No discrimination based on protected characteristics
- **Privacy**: Respect user privacy and data protection
- **Safety**: Prevent misuse and harmful outcomes

---

## 7. Integration Points

### 7.1 Third-Party Integrations

| Service | Purpose | Integration Type |
|---------|---------|------------------|
| **Twilio** | SMS notifications | REST API |
| **Razorpay** | Payment processing | REST API + Webhooks |
| **Firebase** | Push notifications | REST API |
| **Google Maps** | Merchant location | REST API |

### 7.2 Internal Integrations

| Component | Integration | Protocol |
|-----------|-------------|----------|
| **Frontend ↔ Backend** | REST API + WebSocket | HTTP/HTTPS + WS |
| **Backend ↔ Agents** | Kiro Orchestration | Internal RPC |
| **Agents ↔ Bedrock** | AWS SDK | HTTPS |
| **Backend ↔ Database** | SQL Driver | TCP |

---

## 8. Deployment Architecture

### 8.1 Environment Setup

```
Development
  ├─ Local Kiro + Bedrock (mock)
  ├─ PostgreSQL (local)
  └─ S3 (local mock)

Staging
  ├─ ECS Fargate (2 instances)
  ├─ RDS PostgreSQL (Multi-AZ)
  ├─ S3 (encrypted)
  └─ Real Bedrock + Amazon Q

Production
  ├─ ECS Fargate (Auto-scaling, 3-10 instances)
  ├─ RDS PostgreSQL (Multi-AZ, read replicas)
  ├─ S3 (encrypted, versioned, replicated)
  ├─ CloudFront (CDN for static assets)
  └─ Real Bedrock + Amazon Q (high quota)
```

### 8.2 CI/CD Pipeline

```
Git Push
  ↓
[GitHub Actions]
  ├─ Run Tests (unit, integration)
  ├─ Code Quality Checks (linting, security)
  ├─ Build Docker Image
  └─ Push to ECR
  ↓
[Deploy to Staging]
  ├─ Run E2E Tests
  ├─ Performance Tests
  └─ Security Scan
  ↓
[Manual Approval]
  ↓
[Deploy to Production]
  ├─ Blue-Green Deployment
  ├─ Health Checks
  └─ Rollback on Failure
```

---

## 9. Performance & Scalability

### 9.1 Performance Targets

| Metric | Target | Monitoring |
|--------|--------|-----------|
| Page Load Time | < 2 seconds | CloudWatch |
| API Response Time (p95) | < 500ms | X-Ray |
| Document Upload Speed | > 5 MB/s | CloudWatch |
| Real-time Queue Update | < 1 second | Kinesis |
| Demand Forecast Generation | < 30 seconds | Lambda Logs |

### 9.2 Scalability Strategy

- **Horizontal Scaling**: Auto-scale ECS tasks based on CPU/memory
- **Database Scaling**: Read replicas for read-heavy queries
- **Caching**: Redis for frequently accessed data (queue, leaderboard)
- **Async Processing**: SQS for long-running tasks (payout, deletion)
- **CDN**: CloudFront for static assets (frontend, images)

### 9.3 Load Testing

- Simulate 100K concurrent users
- Test 10K jobs/hour at peak
- Verify auto-scaling triggers correctly
- Validate database performance under load

---

## 10. Rollout Plan

### Phase 1: MVP (Months 1-3)
- Core features: QR upload, merchant queue, basic payout
- Single city pilot (Bangalore)
- 100 merchants, 5K customers

### Phase 2: Growth (Months 4-6)
- Add demand prediction & referral system
- Expand to 5 cities
- 500 merchants, 50K customers
- Implement K-factor optimization

### Phase 3: Scale (Months 7-12)
- Add conversational support (Amazon Q)
- Expand to 20 cities
- 5K merchants, 500K customers
- Implement seasonal competitions

### Phase 4: Optimization (Year 2+)
- Advanced analytics for merchants
- Integration with POS systems
- International expansion
- Enterprise features

---

## 11. Success Criteria

| Milestone | Target | Timeline |
|-----------|--------|----------|
| MVP Launch | 100 merchants, 5K customers | Month 3 |
| K-factor > 1.2 | Viral growth achieved | Month 6 |
| 50K MAU | Growth target | Month 9 |
| 5K Active Merchants | Merchant base | Month 12 |
| Zero Security Incidents | 100% compliance | Ongoing |
| 70% AI Support Resolution | Conversational AI effective | Month 9 |
