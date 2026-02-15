# Design Document: FairSync – Explainable AI Banking Agent

## Overview

FairSync is a multi-tier conversational banking system that combines AI-powered natural language processing, blockchain transparency, and decentralized storage to deliver explainable, bias-checked banking decisions. The system architecture separates concerns across five primary layers:

1. **Presentation Layer:** React-based web interface with TailwindCSS styling
2. **Orchestration Layer:** Node.js backend coordinating services and managing OTP authentication
3. **AI Layer:** Python Flask service integrating Gemini for intent recognition and decision reasoning
4. **Conversation Layer:** Voiceflow managing dialogue flows and conversation state
5. **Blockchain & Storage Layer:** Ethereum smart contracts for decision hashing and IPFS for document storage

The design emphasizes transparency through explainable AI summaries, immutability through blockchain anchoring, and accessibility through conversational interfaces supporting both text and voice modalities.

## Architecture

### System Architecture Diagram

```mermaid
graph TB
    subgraph "Presentation Layer"
        UI[React Frontend]
        UI_Voice[Voice Interface]
    end
    
    subgraph "Orchestration Layer"
        Orchestrator[Node.js Backend]
        OTP[OTP Service]
        Twilio[Twilio Integration]
    end
    
    subgraph "AI Layer"
        Flask[Python Flask Service]
        Gemini[Gemini AI]
        Bias[Bias Detector]
    end
    
    subgraph "Conversation Layer"
        VF[Voiceflow Engine]
    end
    
    subgraph "Blockchain & Storage"
        SC[Smart Contract]
        Infura[Infura RPC]
        IPFS[Pinata IPFS]
    end
    
    UI --> Orchestrator
    UI_Voice --> Twilio
    Twilio --> Orchestrator
    Orchestrator --> VF
    Orchestrator --> Flask
    Orchestrator --> OTP
    Orchestrator --> SC
    Orchestrator --> IPFS
    Flask --> Gemini
    Flask --> Bias
    SC --> Infura
    
    style UI fill:#e1f5ff
    style Flask fill:#fff4e1
    style SC fill:#f0e1ff
    style VF fill:#e1ffe1
```

### Component Responsibilities

**React Frontend:**
- Render conversational UI with message history
- Display explainable AI summaries and bias reports
- Show real-time financial calculations
- Provide blockchain transaction verification interface
- Handle MetaMask integration for admin verification
- Listen for blockchain events and update UI

**Node.js Orchestrator:**
- Route requests between frontend, AI service, and Voiceflow
- Manage user sessions and conversation state
- Coordinate OTP generation and verification
- Submit blockchain transactions for decision hashing
- Retrieve and store documents in IPFS
- Implement retry logic for external service failures

**Python Flask AI Service:**
- Process natural language input via Gemini API
- Generate explainable decision summaries
- Perform bias detection analysis
- Calculate financial projections (interest, EMI)
- Return structured decision objects with reasoning

**Voiceflow Engine:**
- Manage conversation flows for FD and loan workflows
- Maintain conversation context and state
- Generate guided questions for information collection
- Handle conversation branching based on user responses
- Provide conversation resumption after interruptions

**Smart Contract (Solidity):**
- Store cryptographic hashes of decision summaries
- Emit events when decisions are recorded
- Provide verification functions for hash lookups
- Maintain timestamp records for audit trail
- Restrict write access to authorized addresses

**IPFS Storage (Pinata):**
- Store banking documents with content addressing
- Return content identifiers (CIDs) for retrieval
- Provide cryptographic verification of document integrity

## Components and Interfaces

### 1. React Frontend Component

**Technology:** React 18+, TailwindCSS, ethers.js, Web3Modal

**Key Components:**

```
ChatInterface
├── MessageList
│   ├── UserMessage
│   ├── SystemMessage
│   └── DecisionSummary
├── InputArea
│   ├── TextInput
│   └── VoiceButton
└── SidePanel
    ├── FinancialCalculator
    ├── BiasReport
    └── BlockchainVerifier

AdminDashboard
├── MetaMaskConnector
├── BlockchainEventMonitor
└── UserPermissionsManager

DocumentViewer
├── IPFSRetriever
└── OTPVerificationModal
```

**Interface: Frontend → Orchestrator**

```typescript
// REST API endpoints
POST /api/chat/message
  Request: { userId: string, message: string, sessionId: string }
  Response: { reply: string, context: object, requiresOTP: boolean }

POST /api/loan/apply
  Request: { userId: string, loanDetails: object }
  Response: { decision: object, explanation: object, biasReport: object, txHash: string }

POST /api/fd/create
  Request: { userId: string, fdDetails: object }
  Response: { accountId: string, projection: object, txHash: string }

POST /api/otp/verify
  Request: { userId: string, otp: string, actionId: string }
  Response: { verified: boolean, token: string }

GET /api/blockchain/verify/:txHash
  Response: { decisionHash: string, timestamp: number, confirmed: boolean }

POST /api/ipfs/upload
  Request: { userId: string, file: File }
  Response: { cid: string, url: string }

GET /api/ipfs/retrieve/:cid
  Request: { userId: string, otp: string }
  Response: { file: Blob, verified: boolean }

// WebSocket for real-time updates
WS /ws/blockchain-events
  Events: { type: 'DecisionRecorded', txHash: string, userId: string }
```

### 2. Node.js Orchestrator Component

**Technology:** Express.js, Socket.io, ethers.js, axios

**Modules:**

```
orchestrator/
├── routes/
│   ├── chatRoutes.js
│   ├── loanRoutes.js
│   ├── fdRoutes.js
│   ├── otpRoutes.js
│   ├── blockchainRoutes.js
│   └── ipfsRoutes.js
├── services/
│   ├── voiceflowService.js
│   ├── aiService.js
│   ├── otpService.js
│   ├── blockchainService.js
│   ├── ipfsService.js
│   └── twilioService.js
├── middleware/
│   ├── authMiddleware.js
│   ├── rateLimiter.js
│   └── errorHandler.js
└── utils/
    ├── sessionManager.js
    └── retryLogic.js
```

**Interface: Orchestrator → AI Service**

```typescript
POST /ai/analyze-intent
  Request: { message: string, context: object }
  Response: { intent: string, entities: object, confidence: number }

POST /ai/generate-decision
  Request: { 
    type: 'loan' | 'fd',
    userInput: object,
    context: object
  }
  Response: {
    decision: 'approved' | 'rejected',
    explanation: {
      factors: Array<{ name: string, weight: number, value: any }>,
      reasoning: string,
      criteria: object
    },
    biasReport: {
      detected: boolean,
      confidence: number,
      flags: Array<string>
    }
  }

POST /ai/calculate-projection
  Request: {
    type: 'fd' | 'loan',
    principal: number,
    rate: number,
    tenure: number
  }
  Response: {
    projection: Array<{ period: number, amount: number }>,
    total: number,
    formula: string
  }
```

**Interface: Orchestrator → Voiceflow**

```typescript
POST /voiceflow/interact
  Request: {
    userId: string,
    message: string,
    sessionId: string
  }
  Response: {
    replies: Array<{ type: string, content: string }>,
    context: object,
    completed: boolean
  }

GET /voiceflow/session/:sessionId
  Response: {
    state: object,
    history: Array<object>,
    lastUpdated: timestamp
  }
```

### 3. Python Flask AI Service Component

**Technology:** Flask, Google Generative AI SDK, NumPy, scikit-learn

**Modules:**

```
ai_service/
├── app.py
├── services/
│   ├── gemini_service.py
│   ├── bias_detector.py
│   ├── decision_engine.py
│   └── financial_calculator.py
├── models/
│   ├── intent_classifier.py
│   └── bias_model.py
└── utils/
    ├── prompt_templates.py
    └── validation.py
```

**Key Algorithms:**

**Intent Recognition (Gemini Integration):**
```python
def analyze_intent(message: str, context: dict) -> dict:
    """
    Uses Gemini to classify user intent and extract entities
    
    Prompt structure:
    - System: You are a banking assistant analyzing customer requests
    - Context: Previous conversation history
    - Task: Classify intent (fd_inquiry, loan_application, document_request, etc.)
    - Output: JSON with intent, entities, confidence
    """
    prompt = build_intent_prompt(message, context)
    response = gemini_client.generate_content(prompt)
    return parse_intent_response(response)
```

**Decision Generation (Explainable AI):**
```python
def generate_loan_decision(user_data: dict) -> dict:
    """
    Generates loan decision with explainable reasoning
    
    Decision factors:
    - Income-to-EMI ratio (weight: 0.35)
    - Employment stability (weight: 0.25)
    - Existing debt burden (weight: 0.20)
    - Credit history proxy (weight: 0.15)
    - Loan purpose (weight: 0.05)
    
    Returns structured explanation with factor contributions
    """
    factors = calculate_decision_factors(user_data)
    score = compute_weighted_score(factors)
    decision = 'approved' if score >= APPROVAL_THRESHOLD else 'rejected'
    
    explanation = {
        'factors': factors,
        'score': score,
        'threshold': APPROVAL_THRESHOLD,
        'reasoning': generate_reasoning_text(factors, decision)
    }
    
    return {'decision': decision, 'explanation': explanation}
```

**Bias Detection Algorithm:**
```python
def detect_bias(decision_data: dict, user_data: dict) -> dict:
    """
    Analyzes decision for potential discriminatory patterns
    
    Checks:
    1. Protected attribute influence (age, gender, location)
    2. Disparate impact analysis
    3. Fairness metrics (demographic parity, equal opportunity)
    
    Returns bias report with confidence scores
    """
    protected_attrs = extract_protected_attributes(user_data)
    
    # Check if protected attributes influenced decision
    influence_scores = {}
    for attr in protected_attrs:
        # Counterfactual analysis: what if attribute was different?
        alt_decision = generate_decision_without_attribute(decision_data, attr)
        influence_scores[attr] = calculate_influence(decision_data, alt_decision)
    
    # Flag high-influence protected attributes
    flags = [attr for attr, score in influence_scores.items() 
             if score > BIAS_THRESHOLD]
    
    return {
        'detected': len(flags) > 0,
        'confidence': max(influence_scores.values()) if flags else 0,
        'flags': flags,
        'details': influence_scores
    }
```

**Financial Calculations:**
```python
def calculate_fd_projection(principal: float, rate: float, tenure: int) -> dict:
    """
    Calculates FD maturity with compound interest
    
    Formula: A = P(1 + r/n)^(nt)
    where n = compounding frequency (quarterly = 4)
    """
    n = 4  # quarterly compounding
    r = rate / 100
    t = tenure / 12  # convert months to years
    
    maturity_amount = principal * ((1 + r/n) ** (n * t))
    interest_earned = maturity_amount - principal
    
    # Generate period-wise breakdown
    projection = []
    for period in range(1, tenure + 1):
        t_period = period / 12
        amount = principal * ((1 + r/n) ** (n * t_period))
        projection.append({'month': period, 'amount': round(amount, 2)})
    
    return {
        'projection': projection,
        'maturity_amount': round(maturity_amount, 2),
        'interest_earned': round(interest_earned, 2),
        'formula': f'A = {principal}(1 + {rate}/400)^(4*{tenure}/12)'
    }

def calculate_loan_emi(principal: float, rate: float, tenure: int) -> dict:
    """
    Calculates EMI using reducing balance method
    
    Formula: EMI = [P * r * (1+r)^n] / [(1+r)^n - 1]
    where r = monthly interest rate, n = tenure in months
    """
    r = (rate / 100) / 12
    n = tenure
    
    emi = (principal * r * ((1 + r) ** n)) / (((1 + r) ** n) - 1)
    total_payment = emi * n
    total_interest = total_payment - principal
    
    # Generate amortization schedule
    balance = principal
    schedule = []
    for month in range(1, n + 1):
        interest_component = balance * r
        principal_component = emi - interest_component
        balance -= principal_component
        
        schedule.append({
            'month': month,
            'emi': round(emi, 2),
            'principal': round(principal_component, 2),
            'interest': round(interest_component, 2),
            'balance': round(max(0, balance), 2)
        })
    
    return {
        'emi': round(emi, 2),
        'total_payment': round(total_payment, 2),
        'total_interest': round(total_interest, 2),
        'schedule': schedule,
        'formula': f'EMI = [{principal} * {r} * (1+{r})^{n}] / [(1+{r})^{n} - 1]'
    }
```

### 4. OTP Service Component

**Technology:** Node.js, Twilio SDK, Nodemailer

**Implementation:**

```javascript
class OTPService {
  constructor() {
    this.otpStore = new Map(); // In production: use Redis
    this.OTP_EXPIRY = 5 * 60 * 1000; // 5 minutes
    this.MAX_ATTEMPTS = 3;
  }

  generateOTP(userId, actionId) {
    // Generate 6-digit cryptographically secure OTP
    const otp = crypto.randomInt(100000, 999999).toString();
    const expiresAt = Date.now() + this.OTP_EXPIRY;
    
    this.otpStore.set(`${userId}:${actionId}`, {
      otp,
      expiresAt,
      attempts: 0,
      locked: false
    });
    
    return otp;
  }

  async sendOTP(userId, otp, contactInfo) {
    // Send via SMS (Twilio)
    await this.twilioClient.messages.create({
      body: `Your FairSync OTP is: ${otp}. Valid for 5 minutes.`,
      to: contactInfo.phone,
      from: process.env.TWILIO_PHONE
    });
    
    // Send via Email (Nodemailer)
    await this.emailTransporter.sendMail({
      to: contactInfo.email,
      subject: 'FairSync OTP Verification',
      text: `Your OTP is: ${otp}. Valid for 5 minutes.`
    });
  }

  verifyOTP(userId, actionId, inputOTP) {
    const key = `${userId}:${actionId}`;
    const stored = this.otpStore.get(key);
    
    if (!stored) {
      return { verified: false, error: 'OTP not found or expired' };
    }
    
    if (stored.locked) {
      return { verified: false, error: 'Too many attempts. Locked for 30 minutes.' };
    }
    
    if (Date.now() > stored.expiresAt) {
      this.otpStore.delete(key);
      return { verified: false, error: 'OTP expired' };
    }
    
    stored.attempts++;
    
    if (stored.attempts >= this.MAX_ATTEMPTS) {
      stored.locked = true;
      setTimeout(() => this.otpStore.delete(key), 30 * 60 * 1000);
      return { verified: false, error: 'Too many attempts. Locked for 30 minutes.' };
    }
    
    if (stored.otp === inputOTP) {
      this.otpStore.delete(key);
      return { verified: true, token: this.generateSessionToken(userId, actionId) };
    }
    
    return { 
      verified: false, 
      error: `Invalid OTP. ${this.MAX_ATTEMPTS - stored.attempts} attempts remaining.` 
    };
  }
}
```

### 5. Blockchain Service Component

**Technology:** Solidity, ethers.js, Infura

**Smart Contract Design:**

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

contract FairSyncDecisionRegistry {
    struct Decision {
        bytes32 decisionHash;
        uint256 timestamp;
        address recorder;
        string decisionType; // 'loan' or 'fd'
    }
    
    mapping(bytes32 => Decision) public decisions;
    mapping(address => bool) public authorizedRecorders;
    address public admin;
    
    event DecisionRecorded(
        bytes32 indexed decisionHash,
        string decisionType,
        uint256 timestamp,
        address recorder
    );
    
    modifier onlyAuthorized() {
        require(authorizedRecorders[msg.sender] || msg.sender == admin, 
                "Not authorized");
        _;
    }
    
    constructor() {
        admin = msg.sender;
        authorizedRecorders[msg.sender] = true;
    }
    
    function recordDecision(
        bytes32 _decisionHash,
        string memory _decisionType
    ) external onlyAuthorized {
        require(decisions[_decisionHash].timestamp == 0, 
                "Decision already recorded");
        
        decisions[_decisionHash] = Decision({
            decisionHash: _decisionHash,
            timestamp: block.timestamp,
            recorder: msg.sender,
            decisionType: _decisionType
        });
        
        emit DecisionRecorded(_decisionHash, _decisionType, block.timestamp, msg.sender);
    }
    
    function verifyDecision(bytes32 _decisionHash) 
        external 
        view 
        returns (bool exists, uint256 timestamp, string memory decisionType) 
    {
        Decision memory decision = decisions[_decisionHash];
        return (
            decision.timestamp != 0,
            decision.timestamp,
            decision.decisionType
        );
    }
    
    function addAuthorizedRecorder(address _recorder) external {
        require(msg.sender == admin, "Only admin");
        authorizedRecorders[_recorder] = true;
    }
}
```

**Blockchain Service Implementation:**

```javascript
class BlockchainService {
  constructor() {
    this.provider = new ethers.providers.JsonRpcProvider(process.env.INFURA_URL);
    this.wallet = new ethers.Wallet(process.env.PRIVATE_KEY, this.provider);
    this.contract = new ethers.Contract(
      process.env.CONTRACT_ADDRESS,
      CONTRACT_ABI,
      this.wallet
    );
  }

  async recordDecision(decisionSummary, decisionType) {
    // Generate hash of decision summary
    const decisionHash = ethers.utils.keccak256(
      ethers.utils.toUtf8Bytes(JSON.stringify(decisionSummary))
    );
    
    // Submit transaction with retry logic
    let attempts = 0;
    const MAX_RETRIES = 3;
    
    while (attempts < MAX_RETRIES) {
      try {
        const tx = await this.contract.recordDecision(decisionHash, decisionType, {
          gasLimit: 100000
        });
        
        // Wait for confirmation
        const receipt = await tx.wait(1);
        
        return {
          txHash: receipt.transactionHash,
          decisionHash: decisionHash,
          blockNumber: receipt.blockNumber,
          timestamp: Date.now()
        };
      } catch (error) {
        attempts++;
        if (attempts >= MAX_RETRIES) throw error;
        await this.delay(2000 * attempts); // Exponential backoff
      }
    }
  }

  async verifyDecision(decisionHash) {
    const [exists, timestamp, decisionType] = await this.contract.verifyDecision(decisionHash);
    
    return {
      exists,
      timestamp: timestamp.toNumber(),
      decisionType,
      verified: exists
    };
  }

  listenForEvents(callback) {
    this.contract.on('DecisionRecorded', (decisionHash, decisionType, timestamp, recorder, event) => {
      callback({
        type: 'DecisionRecorded',
        decisionHash,
        decisionType,
        timestamp: timestamp.toNumber(),
        recorder,
        txHash: event.transactionHash
      });
    });
  }
}
```

### 6. IPFS Service Component

**Technology:** Pinata SDK, IPFS HTTP Client

**Implementation:**

```javascript
class IPFSService {
  constructor() {
    this.pinata = new PinataSDK(process.env.PINATA_API_KEY, process.env.PINATA_SECRET);
  }

  async uploadDocument(file, metadata) {
    // Upload to Pinata
    const options = {
      pinataMetadata: {
        name: metadata.filename,
        keyvalues: {
          userId: metadata.userId,
          documentType: metadata.type,
          uploadDate: new Date().toISOString()
        }
      }
    };
    
    const result = await this.pinata.pinFileToIPFS(file, options);
    
    return {
      cid: result.IpfsHash,
      url: `https://gateway.pinata.cloud/ipfs/${result.IpfsHash}`,
      size: result.PinSize,
      timestamp: result.Timestamp
    };
  }

  async retrieveDocument(cid) {
    const url = `https://gateway.pinata.cloud/ipfs/${cid}`;
    const response = await axios.get(url, { responseType: 'arraybuffer' });
    
    // Verify integrity by recomputing CID
    const retrievedCID = await this.computeCID(response.data);
    const verified = retrievedCID === cid;
    
    return {
      data: response.data,
      verified,
      cid: retrievedCID
    };
  }

  async computeCID(data) {
    // Compute IPFS CID for verification
    const hash = crypto.createHash('sha256').update(data).digest();
    // Simplified - actual CID computation is more complex
    return `Qm${hash.toString('base64').substring(0, 44)}`;
  }
}
```

### 7. Voiceflow Integration

**Conversation Flow Design:**

```
FD Opening Flow:
1. Greeting → Intent Recognition
2. Collect Deposit Amount → Validate (min: 1000, max: 10000000)
3. Collect Tenure → Validate (min: 6 months, max: 120 months)
4. Collect Nominee Details → Validate format
5. Show Interest Projection → Real-time calculation
6. Confirm Details → User approval
7. OTP Verification → Security check
8. Create FD → Backend processing
9. Show Blockchain Hash → Transparency

Loan Application Flow:
1. Greeting → Intent Recognition
2. Collect Loan Amount → Validate (min: 10000, max: 5000000)
3. Collect Loan Purpose → Categorize
4. Collect Income Details → Validate format
5. Collect Employment Info → Validate
6. Show EMI Calculation → Real-time projection
7. AI Decision Processing → Explainable reasoning
8. Show Bias Report → Transparency
9. If Approved: OTP Verification → Security
10. Record on Blockchain → Immutability
11. Show Decision Summary → Complete
```

**Voiceflow API Integration:**

```javascript
async function interactWithVoiceflow(userId, message, sessionId) {
  const response = await axios.post(
    `https://general-runtime.voiceflow.com/state/user/${userId}/interact`,
    {
      action: { type: 'text', payload: message },
      config: { tts: false, stripSSML: true }
    },
    {
      headers: {
        'Authorization': process.env.VOICEFLOW_API_KEY,
        'versionID': process.env.VOICEFLOW_VERSION_ID
      }
    }
  );
  
  // Parse Voiceflow response
  const replies = response.data
    .filter(trace => trace.type === 'text' || trace.type === 'speak')
    .map(trace => trace.payload.message);
  
  return {
    replies,
    context: response.data.find(t => t.type === 'context')?.payload || {},
    completed: response.data.some(t => t.type === 'end')
  };
}
```

## Data Models

### User Model

```typescript
interface User {
  userId: string;
  email: string;
  phone: string;
  name: string;
  createdAt: Date;
  kycStatus: 'pending' | 'verified' | 'rejected';
  permissions: {
    documentAccess: string[]; // Array of admin IDs with access
    dataSharing: boolean;
  };
  sessions: Session[];
}

interface Session {
  sessionId: string;
  startedAt: Date;
  lastActivity: Date;
  conversationState: object;
  voiceflowState: object;
}
```

### Decision Model

```typescript
interface Decision {
  decisionId: string;
  userId: string;
  type: 'loan' | 'fd';
  timestamp: Date;
  status: 'approved' | 'rejected' | 'pending';
  
  explanation: {
    factors: Factor[];
    reasoning: string;
    score: number;
    threshold: number;
  };
  
  biasReport: {
    detected: boolean;
    confidence: number;
    flags: string[];
    details: object;
  };
  
  blockchain: {
    txHash: string;
    decisionHash: string;
    blockNumber: number;
    confirmed: boolean;
  };
  
  inputData: object; // Loan or FD specific data
}

interface Factor {
  name: string;
  weight: number;
  value: any;
  contribution: number; // How much this factor contributed to final score
}
```

### Loan Application Model

```typescript
interface LoanApplication {
  applicationId: string;
  userId: string;
  amount: number;
  purpose: string;
  tenure: number; // months
  
  applicantInfo: {
    monthlyIncome: number;
    employmentType: 'salaried' | 'self-employed' | 'business';
    employmentDuration: number; // months
    existingLoans: number;
    existingEMI: number;
  };
  
  decision: Decision;
  
  emiCalculation: {
    emi: number;
    totalPayment: number;
    totalInterest: number;
    schedule: EMIScheduleEntry[];
  };
  
  otpVerification: {
    verified: boolean;
    verifiedAt: Date;
    attempts: number;
  };
}

interface EMIScheduleEntry {
  month: number;
  emi: number;
  principal: number;
  interest: number;
  balance: number;
}
```

### FD Account Model

```typescript
interface FDAccount {
  accountId: string;
  userId: string;
  principal: number;
  interestRate: number;
  tenure: number; // months
  
  nomineeDetails: {
    name: string;
    relationship: string;
    contact: string;
  };
  
  projection: {
    maturityAmount: number;
    interestEarned: number;
    maturityDate: Date;
    breakdown: ProjectionEntry[];
  };
  
  decision: Decision;
  
  otpVerification: {
    verified: boolean;
    verifiedAt: Date;
  };
  
  status: 'active' | 'matured' | 'closed';
}

interface ProjectionEntry {
  month: number;
  amount: number;
}
```

### Document Model

```typescript
interface Document {
  documentId: string;
  userId: string;
  type: 'identity' | 'income' | 'address' | 'other';
  filename: string;
  
  ipfs: {
    cid: string;
    url: string;
    uploadedAt: Date;
    size: number;
  };
  
  access: {
    permissions: string[]; // Array of user IDs with access
    accessLog: AccessLogEntry[];
  };
  
  verification: {
    verified: boolean;
    verifiedBy: string;
    verifiedAt: Date;
  };
}

interface AccessLogEntry {
  accessedBy: string;
  accessedAt: Date;
  action: 'view' | 'download';
  ipAddress: string;
}
```

### Blockchain Event Model

```typescript
interface BlockchainEvent {
  eventId: string;
  type: 'DecisionRecorded';
  txHash: string;
  blockNumber: number;
  timestamp: Date;
  
  data: {
    decisionHash: string;
    decisionType: string;
    recorder: string;
  };
  
  processed: boolean;
  processedAt: Date;
}
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*



### Property 1: OTP Uniqueness and Expiration

**Category:** Security

**Statement:** For any user U and action A, the OTP generated at time T must be unique, expire after exactly 5 minutes, and be invalidated after successful verification.

**Formal Expression:**
```
∀ user U, action A, time T:
  OTP(U, A, T) ≠ OTP(U, A, T') where T ≠ T'
  ∧ valid(OTP(U, A, T)) = true ⟺ (current_time - T) ≤ 300 seconds
  ∧ verify_success(OTP(U, A, T)) ⟹ valid(OTP(U, A, T)) = false
```

**Rationale:** Ensures OTP security by preventing reuse and enforcing time-based expiration.

**Testability:** Property-based test generating random user/action pairs and verifying uniqueness, expiration timing, and single-use constraint.

---

### Property 2: Decision Immutability on Blockchain

**Category:** Integrity

**Statement:** Once a decision hash is recorded on the blockchain, it cannot be modified or deleted, and the recorded hash must match the hash of the original decision summary.

**Formal Expression:**
```
∀ decision D, hash H, timestamp T:
  record_blockchain(H, T) ⟹ 
    (∀ T' > T: retrieve_blockchain(H, T') = (H, T))
    ∧ H = SHA256(serialize(D))
```

**Rationale:** Guarantees immutable audit trail for AI decisions, preventing tampering or retroactive modification.

**Testability:** Property-based test recording decisions, retrieving them at later times, and verifying hash consistency and immutability.

---

### Property 3: Explainable AI Completeness

**Category:** Transparency

**Statement:** Every automated decision must include an explainable summary containing all decision factors, their weights, and human-readable reasoning.

**Formal Expression:**
```
∀ decision D:
  automated(D) ⟹ 
    ∃ explanation E where:
      E.factors ≠ ∅
      ∧ ∀ f ∈ E.factors: (f.name ≠ null ∧ f.weight > 0 ∧ f.value ≠ null)
      ∧ E.reasoning ≠ ""
      ∧ Σ(f.weight for f in E.factors) = 1.0
```

**Rationale:** Ensures transparency by requiring complete explanations for all AI decisions.

**Testability:** Property-based test generating various decision scenarios and verifying explanation completeness and weight normalization.

---

### Property 4: Bias Detection Execution

**Category:** Fairness

**Statement:** Every credit decision (loan approval/rejection) must undergo bias detection analysis before finalization, and high-confidence bias flags must trigger admin review.

**Formal Expression:**
```
∀ credit_decision D:
  finalize(D) ⟹ 
    ∃ bias_report B where:
      B.analyzed = true
      ∧ B.timestamp < D.finalized_timestamp
      ∧ (B.confidence > 0.8 ⟹ D.admin_review_required = true)
```

**Rationale:** Ensures fairness by mandating bias analysis for all credit decisions and flagging potentially discriminatory outcomes.

**Testability:** Property-based test creating decisions with various user attributes and verifying bias detection runs before finalization.

---

### Property 5: OTP Attempt Limiting

**Category:** Security

**Statement:** After 3 failed OTP verification attempts for a given action, the action must be locked for exactly 30 minutes.

**Formal Expression:**
```
∀ user U, action A, time T:
  failed_attempts(U, A, T) = 3 ⟹ 
    locked(U, A) = true
    ∧ ∀ T' where T < T' < T + 1800: verify_allowed(U, A, T') = false
    ∧ verify_allowed(U, A, T + 1800) = true
```

**Rationale:** Prevents brute-force attacks on OTP verification while allowing eventual retry.

**Testability:** Property-based test simulating failed attempts and verifying lock timing and unlock behavior.

---

### Property 6: Conversation State Persistence

**Category:** Reliability

**Statement:** If a conversation is interrupted, the system must preserve conversation state for at least 24 hours, allowing resumption from the last checkpoint.

**Formal Expression:**
```
∀ conversation C, interruption_time T:
  interrupted(C, T) ⟹ 
    ∀ T' where T < T' < T + 86400:
      retrieve_state(C, T') = state(C, T)
    ∧ retrieve_state(C, T + 86400) may be null
```

**Rationale:** Ensures user experience continuity by preserving conversation context across interruptions.

**Testability:** Property-based test interrupting conversations at random points and verifying state retrieval within 24-hour window.

---

### Property 7: Financial Calculation Accuracy

**Category:** Correctness

**Statement:** FD interest calculations must use compound interest formula with quarterly compounding, and loan EMI calculations must use reducing balance method, both producing mathematically correct results.

**Formal Expression:**
```
∀ principal P, rate R, tenure T:
  FD_maturity(P, R, T) = P × (1 + R/400)^(4T/12)
  ∧ EMI(P, R, T) = [P × r × (1+r)^T] / [(1+r)^T - 1]
    where r = R/(100×12)
  ∧ |calculated - expected| < 0.01  // Precision tolerance
```

**Rationale:** Ensures financial accuracy in projections and calculations presented to users.

**Testability:** Property-based test with known financial scenarios and verification against standard financial formulas.

---

### Property 8: Document Integrity Verification

**Category:** Integrity

**Statement:** When a document is retrieved from IPFS, its content identifier (CID) must match the stored CID, proving the document has not been tampered with.

**Formal Expression:**
```
∀ document D, stored_CID C:
  retrieve_ipfs(C) = content ⟹ 
    compute_CID(content) = C
    ∧ verified(D) = true
```

**Rationale:** Guarantees document integrity through cryptographic verification using content addressing.

**Testability:** Property-based test uploading documents, retrieving them, and verifying CID consistency.

---

### Property 9: Sensitive Action OTP Requirement

**Category:** Security

**Statement:** All sensitive actions (loan approval, FD creation, document access) must require successful OTP verification before execution.

**Formal Expression:**
```
∀ action A where sensitive(A):
  execute(A) ⟹ 
    ∃ OTP verification V where:
      V.action = A
      ∧ V.verified = true
      ∧ V.timestamp < execute_timestamp(A)
      ∧ execute_timestamp(A) - V.timestamp < 300  // Within 5 minutes
```

**Rationale:** Ensures security by requiring recent OTP verification for all sensitive operations.

**Testability:** Property-based test attempting sensitive actions with and without OTP verification, verifying enforcement.

---

### Property 10: Blockchain Transaction Retry Logic

**Category:** Reliability

**Statement:** If a blockchain transaction fails, the system must retry up to 3 times with exponential backoff before reporting failure.

**Formal Expression:**
```
∀ transaction TX:
  submit(TX) fails ⟹ 
    ∃ retries R where:
      R.count ≤ 3
      ∧ ∀ i ∈ [1, R.count]: delay(i) = 2000 × i milliseconds
      ∧ (R.count = 3 ∧ all_failed) ⟹ report_failure(TX)
```

**Rationale:** Improves reliability by handling transient blockchain network issues through retry logic.

**Testability:** Property-based test simulating transaction failures and verifying retry count and timing.

---

### Property 11: Admin Authorization Verification

**Category:** Security

**Statement:** Admin functions must only be accessible to wallet addresses explicitly authorized in the smart contract, verified through MetaMask signature.

**Formal Expression:**
```
∀ admin_function F, wallet_address W:
  execute(F, W) ⟹ 
    authorized(W) = true
    ∧ ∃ signature S where:
      verify_signature(S, W) = true
      ∧ S.timestamp > current_time - 300  // Signature within 5 minutes
```

**Rationale:** Ensures only authorized administrators can access privileged functions through cryptographic verification.

**Testability:** Property-based test attempting admin functions with authorized and unauthorized wallets, verifying access control.

---

### Property 12: Bias Report Inclusion in Blockchain Hash

**Category:** Transparency

**Statement:** The decision hash stored on blockchain must include the bias detection report, ensuring bias analysis results are immutably recorded.

**Formal Expression:**
```
∀ decision D, bias_report B:
  blockchain_hash(D) = H ⟹ 
    H = SHA256(serialize(D.explanation ∪ B))
    ∧ B ⊆ retrieve_decision(H)
```

**Rationale:** Ensures transparency by making bias detection results part of the immutable audit trail.

**Testability:** Property-based test recording decisions and verifying bias reports are included in blockchain-stored data.

---

### Property 13: Real-Time Calculation Response Time

**Category:** Performance

**Statement:** Financial calculations (FD projections, EMI schedules) must complete and return results within 2 seconds of parameter input.

**Formal Expression:**
```
∀ calculation C, input_time T:
  request_calculation(C, T) ⟹ 
    ∃ result R where:
      R.timestamp - T ≤ 2000 milliseconds
      ∧ R.complete = true
```

**Rationale:** Ensures responsive user experience during conversational interactions requiring real-time feedback.

**Testability:** Property-based test with various calculation parameters, measuring response times.

---

### Property 14: User Permission Revocation Immediacy

**Category:** Security

**Statement:** When a user revokes document access permission, the revocation must take effect immediately, preventing further access within 1 second.

**Formal Expression:**
```
∀ user U, document D, admin A, revoke_time T:
  revoke_access(U, D, A, T) ⟹ 
    ∀ T' > T: access_allowed(A, D, T') = false
    ∧ (T' - T) < 1000 milliseconds for first denial
```

**Rationale:** Ensures user control over data by enforcing immediate permission revocation.

**Testability:** Property-based test revoking permissions and attempting access immediately after, verifying denial timing.

---

### Property 15: Conversation Intent Recognition Confidence

**Category:** Correctness

**Statement:** The system must only proceed with an action if intent recognition confidence exceeds 0.7; otherwise, it must request clarification.

**Formal Expression:**
```
∀ user_message M, intent I:
  recognize_intent(M) = (I, confidence C) ⟹ 
    (C ≥ 0.7 ⟹ proceed_with_action(I))
    ∧ (C < 0.7 ⟹ request_clarification(M))
```

**Rationale:** Prevents incorrect actions based on misunderstood user intent, improving accuracy and user trust.

**Testability:** Property-based test with ambiguous messages, verifying clarification requests for low-confidence intents.

---

### Property 16: Decision Factor Weight Normalization

**Category:** Correctness

**Statement:** The sum of all decision factor weights in an explainable summary must equal 1.0 (100%), ensuring proper weight distribution.

**Formal Expression:**
```
∀ decision D, explanation E:
  E = explain(D) ⟹ 
    Σ(f.weight for f in E.factors) = 1.0
    ∧ ∀ f ∈ E.factors: 0 < f.weight ≤ 1.0
```

**Rationale:** Ensures mathematical correctness in factor weight representation and prevents misleading explanations.

**Testability:** Property-based test generating decisions and verifying weight sum equals 1.0 with appropriate precision.

---

### Property 17: Blockchain Event Ordering

**Category:** Consistency

**Statement:** Blockchain events must be processed in the order they were emitted, maintaining chronological consistency.

**Formal Expression:**
```
∀ events E1, E2:
  E1.blockNumber < E2.blockNumber ⟹ 
    process_time(E1) < process_time(E2)
  ∧ (E1.blockNumber = E2.blockNumber ∧ E1.logIndex < E2.logIndex) ⟹ 
    process_time(E1) < process_time(E2)
```

**Rationale:** Maintains consistency in event processing and audit trail chronology.

**Testability:** Property-based test emitting multiple events and verifying processing order matches blockchain order.

---

### Property 18: Voice-to-Text Conversion Accuracy

**Category:** Correctness

**Statement:** When voice recognition confidence is below 0.8, the system must request user confirmation or clarification before proceeding.

**Formal Expression:**
```
∀ voice_input V, transcription T:
  transcribe(V) = (T, confidence C) ⟹ 
    (C < 0.8 ⟹ request_confirmation(T))
    ∧ (C ≥ 0.8 ⟹ proceed_with_input(T))
```

**Rationale:** Prevents errors from misheard voice input, especially critical for financial transactions.

**Testability:** Property-based test with various voice inputs and confidence levels, verifying confirmation requests.

---

### Property 19: Session Timeout Enforcement

**Category:** Security

**Statement:** User sessions must automatically expire after 15 minutes of inactivity, requiring re-authentication.

**Formal Expression:**
```
∀ session S, last_activity_time T:
  (current_time - T) > 900 seconds ⟹ 
    valid(S) = false
    ∧ any_request(S) ⟹ require_authentication()
```

**Rationale:** Protects user accounts from unauthorized access on unattended devices.

**Testability:** Property-based test creating sessions, simulating inactivity, and verifying timeout enforcement.

---

### Property 20: Data Encryption in Transit and at Rest

**Category:** Security

**Statement:** All sensitive data must be encrypted using TLS 1.3+ in transit and AES-256 at rest, with no plain-text storage or transmission.

**Formal Expression:**
```
∀ sensitive_data D:
  transmit(D) ⟹ encrypted(D, TLS_1.3_or_higher)
  ∧ store(D) ⟹ encrypted(D, AES_256)
  ∧ ¬∃ log L where: plain_text(D) ∈ L
```

**Rationale:** Ensures data protection compliance and prevents unauthorized data access.

**Testability:** Property-based test monitoring network traffic and storage, verifying encryption standards.

---

## Testing Strategy

### Unit Testing

**Scope:** Individual functions and components in isolation

**Key Areas:**
- Financial calculation functions (FD interest, EMI)
- OTP generation and verification logic
- Hash computation and verification
- Intent recognition parsing
- Bias detection algorithms

**Framework:** Jest (JavaScript), pytest (Python)

**Coverage Target:** 80% code coverage minimum

---

### Integration Testing

**Scope:** Interaction between components and external services

**Key Areas:**
- Frontend ↔ Orchestrator API communication
- Orchestrator ↔ AI Service integration
- Orchestrator ↔ Voiceflow conversation flow
- Blockchain transaction submission and event listening
- IPFS upload and retrieval
- OTP delivery via Twilio and email

**Framework:** Jest with supertest, pytest with requests

**Approach:** Mock external services for controlled testing, use testnet for blockchain tests

---

### Property-Based Testing

**Scope:** Verification of correctness properties across wide input ranges

**Framework:** fast-check (JavaScript), Hypothesis (Python)

**Properties to Test:**
- All 20 correctness properties defined above
- Focus on security properties (OTP, encryption, authorization)
- Financial calculation accuracy across parameter ranges
- Blockchain immutability and integrity
- Bias detection execution and reporting

**Strategy:**
- Generate random but valid inputs for each property
- Execute system operations with generated inputs
- Verify property holds for all generated cases
- Shrink failing cases to minimal counterexamples

---

### End-to-End Testing

**Scope:** Complete user workflows from frontend to blockchain

**Key Scenarios:**
- Complete FD account opening workflow
- Complete loan application workflow with approval
- Complete loan application workflow with rejection
- Document upload and retrieval with OTP verification
- Admin verification and blockchain event monitoring
- Voice banking interaction flow

**Framework:** Playwright or Cypress for frontend, custom scripts for backend

**Environment:** Dedicated test environment with Sepolia testnet

---

### Security Testing

**Scope:** Vulnerability assessment and penetration testing

**Key Areas:**
- Authentication and authorization bypass attempts
- OTP brute-force resistance
- SQL injection and XSS prevention
- Smart contract vulnerability scanning
- Rate limiting effectiveness
- Session management security

**Tools:** OWASP ZAP, Slither (smart contract), manual testing

---

### Performance Testing

**Scope:** System behavior under load and stress conditions

**Key Metrics:**
- Response time for API endpoints (target: < 3 seconds)
- AI decision generation time (target: < 5 seconds)
- Blockchain transaction confirmation time
- Concurrent user capacity (target: 100+ users)
- IPFS retrieval time (target: < 5 seconds)

**Tools:** Apache JMeter, k6, custom load generators

---

## Deployment Architecture

### Development Environment

```
Local Development:
- Frontend: React dev server (localhost:3000)
- Orchestrator: Node.js (localhost:5000)
- AI Service: Flask (localhost:5001)
- Blockchain: Ganache local testnet or Sepolia
- IPFS: Pinata cloud service
- Voiceflow: Cloud-hosted
```

### Testing Environment

```
Test Deployment:
- Frontend: Vercel or Netlify
- Backend Services: Heroku or Railway
- Database: PostgreSQL (Heroku Postgres)
- Blockchain: Ethereum Sepolia testnet
- IPFS: Pinata
- Monitoring: LogRocket, Sentry
```

### Production-Ready Architecture (Future)

```
Production Deployment:
- Frontend: CDN (CloudFlare, AWS CloudFront)
- Backend: Kubernetes cluster with auto-scaling
- Database: PostgreSQL with read replicas
- Cache: Redis for session and OTP storage
- Blockchain: Ethereum mainnet
- IPFS: Pinata with backup gateway
- Load Balancer: NGINX or AWS ALB
- Monitoring: Datadog, Prometheus, Grafana
```

---

## Security Considerations

### Authentication & Authorization

1. **Multi-Factor Authentication:** OTP-based verification for all sensitive actions
2. **Session Management:** 15-minute timeout, secure token storage, CSRF protection
3. **Role-Based Access Control:** Separate user and admin roles with distinct permissions
4. **MetaMask Verification:** Cryptographic signature verification for admin actions

### Data Protection

1. **Encryption:** TLS 1.3 in transit, AES-256 at rest
2. **Password Security:** bcrypt hashing with work factor 12+
3. **Input Validation:** Sanitization of all user inputs to prevent injection attacks
4. **Rate Limiting:** Prevent brute-force and DoS attacks

### Blockchain Security

1. **Smart Contract Auditing:** Thorough testing and security review before deployment
2. **Access Control:** Only authorized addresses can record decisions
3. **Gas Optimization:** Minimize transaction costs while maintaining security
4. **Event Monitoring:** Real-time monitoring for suspicious transactions

### IPFS Security

1. **Content Verification:** CID-based integrity checking
2. **Access Control:** OTP-required document retrieval
3. **Permission Management:** User-controlled access lists
4. **Audit Logging:** Complete access history for all documents

---

## Scalability Considerations

### Horizontal Scaling

- **Stateless Services:** Orchestrator and AI service designed for horizontal scaling
- **Load Balancing:** Distribute requests across multiple service instances
- **Database Replication:** Read replicas for query performance
- **Cache Layer:** Redis for session state and frequently accessed data

### Vertical Scaling

- **AI Service:** GPU acceleration for Gemini API calls if needed
- **Database:** Increase compute resources for complex queries
- **Blockchain RPC:** Premium Infura plan for higher throughput

### Performance Optimization

- **Caching Strategy:** Cache AI responses for common queries
- **Database Indexing:** Optimize queries with appropriate indexes
- **Lazy Loading:** Load conversation history and documents on demand
- **CDN:** Serve static frontend assets from edge locations

---

## Monitoring and Observability

### Application Monitoring

- **Metrics:** Response times, error rates, throughput
- **Logging:** Structured logs with correlation IDs
- **Tracing:** Distributed tracing across services
- **Alerting:** Automated alerts for errors and performance degradation

### Blockchain Monitoring

- **Transaction Status:** Track pending, confirmed, and failed transactions
- **Gas Prices:** Monitor and adjust gas prices for timely confirmation
- **Event Processing:** Ensure all blockchain events are captured and processed
- **Smart Contract Health:** Monitor contract state and balance

### User Experience Monitoring

- **Session Analytics:** Track user flows and drop-off points
- **Error Tracking:** Capture and analyze frontend errors
- **Performance Metrics:** Real User Monitoring (RUM) for page load times
- **Conversation Analytics:** Analyze intent recognition accuracy and conversation completion rates

---

## Error Handling Strategy

### User-Facing Errors

- **Clear Messages:** Plain language explanations of what went wrong
- **Actionable Guidance:** Specific steps users can take to resolve issues
- **Graceful Degradation:** Provide limited functionality when services are unavailable
- **Retry Options:** Allow users to retry failed operations

### System Errors

- **Automatic Retry:** Exponential backoff for transient failures
- **Circuit Breakers:** Prevent cascading failures across services
- **Fallback Mechanisms:** Alternative paths when primary services fail
- **Error Logging:** Comprehensive error details for debugging

### Blockchain Errors

- **Transaction Failures:** Retry with adjusted gas prices
- **Network Congestion:** Queue transactions and notify users of delays
- **Smart Contract Errors:** Validate inputs before submission to prevent reverts
- **Event Processing Failures:** Maintain event queue for reprocessing

---

## Compliance and Regulatory Considerations

### Data Privacy

- **User Consent:** Explicit consent for data collection and processing
- **Data Minimization:** Collect only necessary information
- **Right to Access:** Users can view all stored data
- **Right to Deletion:** Users can request data deletion (within regulatory constraints)
- **Data Portability:** Export user data in standard formats

### AI Transparency

- **Model Documentation:** Maintain records of AI models and training data
- **Decision Explanations:** Provide clear reasoning for all automated decisions
- **Human Review:** Enable human override of AI decisions
- **Bias Auditing:** Regular bias testing and reporting

### Financial Regulations

- **Disclaimer:** Clear communication that system is for demonstration purposes
- **No Real Transactions:** Explicit prohibition of real money handling
- **Audit Trail:** Immutable blockchain records for all decisions
- **Reporting:** Capability to generate compliance reports for regulators

---

## Future Enhancements

### Phase 2: Enhanced AI Capabilities

- **Multi-Language Support:** Extend to Spanish, Hindi, Mandarin
- **Advanced NLP:** Sentiment analysis and emotion detection
- **Personalized Recommendations:** AI-driven financial product suggestions
- **Predictive Analytics:** Forecast user financial needs

### Phase 3: Expanded Banking Products

- **Savings Accounts:** Conversational account opening and management
- **Credit Cards:** Application and approval workflows
- **Investment Products:** Mutual funds, stocks, bonds
- **Insurance:** Policy recommendations and applications

### Phase 4: Production Readiness

- **Core Banking Integration:** Connect with real banking systems
- **Regulatory Compliance:** GDPR, PCI-DSS, SOC 2 certification
- **Mainnet Deployment:** Migrate to Ethereum mainnet
- **Advanced Fraud Detection:** ML-based fraud prevention

### Phase 5: Advanced Features

- **Biometric Authentication:** Fingerprint, facial recognition
- **Cross-Chain Support:** Multi-blockchain integration
- **DeFi Integration:** Decentralized finance product offerings
- **Mobile Native Apps:** iOS and Android applications

---

## Glossary

- **CID (Content Identifier):** Cryptographic hash used by IPFS for content addressing
- **Decision Hash:** SHA-256 hash of a decision summary stored on blockchain
- **EMI (Equated Monthly Installment):** Fixed monthly payment for loan repayment
- **FD (Fixed Deposit):** Time-bound deposit account with fixed interest rate
- **Gemini:** Google's large language model for AI reasoning
- **IPFS (InterPlanetary File System):** Decentralized storage protocol
- **MetaMask:** Browser extension for Ethereum wallet management
- **OTP (One-Time Password):** Temporary password for authentication
- **Sepolia:** Ethereum test network for development and testing
- **Voiceflow:** Platform for building conversational AI applications

---

## References

### Technical Documentation

- Ethereum Smart Contract Development: https://docs.soliditylang.org/
- IPFS Documentation: https://docs.ipfs.tech/
- Gemini API: https://ai.google.dev/docs
- Voiceflow API: https://www.voiceflow.com/api
- Twilio API: https://www.twilio.com/docs

### Standards and Best Practices

- OWASP Security Guidelines: https://owasp.org/
- WCAG 2.1 Accessibility: https://www.w3.org/WAI/WCAG21/quickref/
- RESTful API Design: https://restfulapi.net/
- Smart Contract Security: https://consensys.github.io/smart-contract-best-practices/

### Research Papers

- Explainable AI: "Explanation in Artificial Intelligence: Insights from the Social Sciences"
- Bias Detection: "Fairness and Machine Learning: Limitations and Opportunities"
- Blockchain for Banking: "Blockchain Technology in the Financial Sector: A Systematic Review"

---

**Document Version:** 1.0  
**Last Updated:** 2025-01-15  
**Status:** Complete - Ready for Implementation
