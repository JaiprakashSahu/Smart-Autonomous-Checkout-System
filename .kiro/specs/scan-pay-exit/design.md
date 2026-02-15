# Design Document: Scan-Pay-Exit System

## 1. Overview

The Scan-Pay-Exit system is a comprehensive smart retail solution that eliminates traditional checkout lines by enabling customers to scan products, pay digitally via UPI, and exit automatically through RFID/EAS validation. The system consists of a React Progressive Web Application for customer interaction, a FastAPI backend for business logic, and hardware components for exit validation.

The architecture follows a microservices approach with clear separation between the web frontend, payment processing, session management, and hardware integration layers. Security is implemented through HMAC-signed QR codes, session TTL enforcement, and server-side payment verification.

Key design principles include performance optimization with sub-200ms response times, security-first architecture with cryptographic validation, mobile-native PWA implementation, fault tolerance with graceful degradation, and comprehensive audit logging for complete traceability.

## 2. Architecture

### High-Level System Architecture

```mermaid
graph TB
    subgraph "Customer Interface"
        PWA[React PWA]
        QRScanner[QR Code Scanner]
        PaymentUI[Payment Interface]
    end
    
    subgraph "Backend Services"
        API[FastAPI Gateway]
        Auth[Authentication Service]
        Session[Session Manager]
        Cart[Cart Manager]
        Payment[Payment Processor]
        Validation[Exit Validation Service]
        Security[Security Module]
        Logger[Audit Logger]
    end
    
    subgraph "External Services"
        Razorpay[Razorpay UPI Gateway]
        Webhook[Payment Webhooks]
    end
    
    subgraph "Data Layer"
        Redis[(Redis Cache)]
        PostgreSQL[(PostgreSQL DB)]
    end
    
    subgraph "Hardware Layer"
        ExitGate[RFID/EAS Exit Gate]
        ESP32[ESP32 Controller]
        RFIDReader[RFID Reader]
        Alarm[Security Alarm]
    end
    
    PWA --> API
    QRScanner --> Security
    PaymentUI --> Payment
    
    API --> Auth
    API --> Session
    API --> Cart
    API --> Payment
    API --> Validation
    
    Auth --> Redis
    Session --> Redis
    Cart --> Redis
    Payment --> PostgreSQL
    Validation --> PostgreSQL
    Logger --> PostgreSQL
    
    Payment --> Razorpay
    Razorpay --> Webhook
    Webhook --> Payment
    
    Payment --> FraudDetection[Fraud Detection Service]
    FraudDetection --> Validation
    
    ExitGate --> ESP32
    ESP32 --> RFIDReader
    ESP32 --> API
    Validation --> ExitGate
    ExitGate --> Alarm
```

## 3. Components and Interfaces

### Frontend Components

**React PWA Application**

The customer-facing application provides the primary interface for shopping interactions:

- QR Scanner Component uses html5-qrcode library for camera-based QR code scanning
- Authentication Component handles seamless login and guest access flows  
- Shopping Cart Component displays real-time product information with pricing
- Payment Component integrates Razorpay UPI with instant confirmation
- Session Management maintains persistent state with offline capability

**PWA Configuration**

- Service worker enables offline capability and app-like experience
- Web app manifest supports mobile device installability
- Camera permissions handling for QR code scanning
- Responsive design optimized for mobile-first experience

### Backend Services

**FastAPI Gateway**

The main API gateway runs on port 8000 and provides the following endpoints:

```python
POST /api/v1/auth/login          # User authentication
POST /api/v1/auth/guest          # Guest session creation
GET  /api/v1/session/{session_id} # Session retrieval
POST /api/v1/cart/add            # Add product to cart
GET  /api/v1/cart/{session_id}   # Cart contents
POST /api/v1/payment/initiate    # Payment initiation
POST /api/v1/payment/webhook     # Payment confirmation
POST /api/v1/exit/validate       # Exit validation
GET  /api/v1/products/{product_id} # Product information
```

**Authentication Service**

- JWT token generation and validation
- Guest session creation with temporary credentials
- User credential verification against PostgreSQL
- Session linking to authenticated users or guest identifiers

**Session Manager**

- Redis-based session storage with configurable TTL (default: 4 hours)
- Session creation with unique customer_session_id generation
- Session validation and expiration handling
- Cross-service session state synchronization

**Cart Manager**

- Real-time cart operations (add, remove, update quantities)
- Session-linked cart persistence in Redis
- Product validation against PostgreSQL catalog
- Cart total calculation with tax and discount logic

**Payment Processor**

- Razorpay UPI integration using razorpay-python SDK
- Order creation and payment link generation
- Webhook signature verification using HMAC SHA-256
- Payment status updates and RFID tag marking
- Transaction logging and audit trail maintenance

**Exit Validation Service**

- RFID tag to product mapping verification
- Payment status validation for detected products
- Exit decision logic (allow/alarm)
- Real-time communication with ESP32 exit gate controller

**Security Module**

- HMAC SHA-256 signing for QR code payloads
- QR code signature verification and tamper detection
- Session security enforcement and TTL management
- RFID-to-product mapping integrity validation

**Fraud Detection Service**

A machine learning-based module that evaluates customer session behavior and generates a fraud risk score.

- Collect behavioral features from session, cart, and payment data
- Perform feature engineering on collected metadata
- Run a trained ML model to compute risk_score
- Return risk_score to Exit Validation Service
- Log risk evaluations for audit and model improvement

Technology Stack: Python, Scikit-learn or XGBoost, feature pipeline from PostgreSQL and Redis, optional model retraining batch job

**Audit Logger**

- Structured logging using Python logging with JSON formatting
- Comprehensive event tracking (sessions, scans, payments, exits)
- Log persistence to PostgreSQL with indexed timestamps
- Audit trail generation for compliance and investigation

### Hardware Integration

**ESP32 Exit Gate Controller**

- WiFi connectivity for REST API communication with backend
- RFID/EAS tag detection using RC522 or similar reader modules
- GPIO control for security alarm activation
- Real-time product detection and validation requests

**RFID/EAS System**

- UHF RFID tags attached to products with unique identifiers
- EAS (Electronic Article Surveillance) backup for theft prevention
- Tag programming with product_id and payment status flags
- Multi-tag simultaneous detection capability

## 4. Data Models

### Core Entities

**User Model**
```python
class User:
    user_id: UUID           # Unique identifier
    email: str              # Contact email
    phone: str              # Mobile number
    name: str               # Display name
    created_at: datetime    # Registration timestamp
    is_guest: bool          # Guest vs registered user
    guest_identifier: str | None  # Temporary guest ID
```

**Session Model**
```python
class CustomerSession:
    session_id: UUID        # Unique session identifier
    user_id: UUID | None    # Associated user (null for guests)
    store_id: UUID          # Store location
    created_at: datetime    # Session start time
    expires_at: datetime    # Session expiration
    status: SessionStatus   # ACTIVE, EXPIRED, COMPLETED
    cart_total: Decimal     # Current cart value
```

**Product Model**
```python
class Product:
    product_id: UUID        # Unique product identifier
    name: str               # Product name
    price: Decimal          # Unit price
    barcode: str            # Barcode identifier
    rfid_tag_id: str        # RFID tag identifier
    category: str           # Product category
    store_id: UUID          # Store location
    is_active: bool         # Available for purchase
```

**Cart Model**
```python
class CartItem:
    session_id: UUID        # Shopping session
    product_id: UUID        # Product reference
    quantity: int           # Item quantity
    unit_price: Decimal     # Price per unit
    added_at: datetime      # Addition timestamp
    
class Cart:
    session_id: UUID        # Session identifier
    items: List[CartItem]   # Cart contents
    total_amount: Decimal   # Subtotal
    tax_amount: Decimal     # Tax calculation
    final_amount: Decimal   # Total payable
```

**Payment Model**
```python
class Payment:
    payment_id: UUID        # Unique payment identifier
    session_id: UUID        # Associated session
    razorpay_order_id: str  # Razorpay order reference
    razorpay_payment_id: str # Razorpay payment reference
    amount: Decimal         # Payment amount
    status: PaymentStatus   # PENDING, COMPLETED, FAILED, REFUNDED
    payment_method: str     # UPI/Card/Wallet
    created_at: datetime    # Payment initiation
    completed_at: datetime | None # Payment completion
    webhook_signature: str  # Security signature
```

**RFID Tag Model**
```python
class RFIDTag:
    tag_id: str             # RFID tag identifier
    product_id: UUID        # Associated product
    payment_status: PaymentStatus # Payment state
    last_scanned_at: datetime | None # Last scan time
    is_active: bool         # Tag operational status
```

### Database Schema

**PostgreSQL Tables**

| Table | Purpose | Key Features |
|-------|---------|--------------|
| users | User accounts and authentication | Indexed email, phone |
| customer_sessions | Shopping session tracking | TTL cleanup, status indexing |
| products | Product catalog | Full-text search, category indexing |
| payments | Transaction records | Immutable audit trail |
| rfid_tags | Hardware tag mapping | Real-time status updates |
| audit_logs | System activity logs | Time-series partitioning |
| stores | Store configuration | Multi-tenant support |

**Redis Data Structures**

| Key Pattern | Type | Purpose | TTL |
|-------------|------|---------|-----|
| session:{session_id} | Hash | Session state and metadata | 4 hours |
| cart:{session_id} | Hash | Shopping cart contents | 4 hours |
| user_session:{user_id} | String | Active session mapping | 4 hours |
| qr_nonce:{nonce} | String | QR replay prevention | 5 minutes |

## 5. Error Handling

### Frontend Error Handling

**QR Code Scanning Errors**
- Camera permission denied: Fallback to manual product ID entry
- Invalid QR code format: Display user-friendly error message
- Network connectivity issues: Queue scans for retry when online
- Malformed or tampered QR codes: Security warning and scan rejection

**Payment Flow Errors**
- UPI app not available: Display alternative payment methods
- Payment timeout: Automatic retry mechanism with exponential backoff
- Network failures during payment: Status polling and recovery
- Insufficient funds: Clear error messaging and retry options

### Backend Error Handling

**Session Management Errors**
- Session expiration: Automatic cleanup and user notification
- Concurrent session conflicts: Last-writer-wins with audit logging
- Redis connectivity issues: Graceful degradation to PostgreSQL
- Session state corruption: Recovery from persistent storage

**Payment Processing Errors**
- Webhook signature verification failures: Security alert and payment rejection
- Razorpay API failures: Retry logic with exponential backoff
- Database transaction failures: Rollback and consistency maintenance
- Duplicate payment attempts: Idempotency key validation

**Exit Validation Errors**
- RFID reader hardware failures: Manual override capability
- Manual override SHALL be logged with operator identity and timestamp
- Network connectivity issues: Offline validation with sync
- Payment status inconsistencies: Security alert and manual review
- Multiple unpaid items: Detailed alarm notification

### Hardware Error Handling

**ESP32 Controller Errors**
- WiFi connectivity loss: Local caching and retry mechanisms
- RFID reader malfunctions: Hardware reset and error reporting
- Power supply issues: Battery backup and graceful shutdown
- API communication failures: Offline mode with sync queue

## 6. Testing Strategy

The testing strategy employs a dual approach combining unit tests for specific scenarios and property-based tests for comprehensive validation of universal system properties.

### Unit Testing Focus Areas

- Authentication flows with valid and invalid credentials
- Payment webhook signature verification edge cases
- QR code HMAC validation with tampered payloads
- Session expiration and cleanup scenarios
- RFID tag detection and validation logic
- Error handling and recovery mechanisms

### Property-Based Testing Configuration

- Framework: Hypothesis for Python backend, fast-check for TypeScript frontend
- Minimum 100 iterations per property test for statistical confidence
- Custom generators for realistic test data (products, sessions, payments)
- Shrinking enabled for minimal failing examples
- Integration with CI/CD pipeline for continuous validation

### Testing Infrastructure

- Docker containers for isolated test environments
- Test databases with realistic data volumes
- Mock Razorpay webhooks for payment flow testing
- Simulated RFID hardware for exit validation testing
- Performance testing under concurrent user loads

## 7. Correctness Properties

A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.

After analyzing the acceptance criteria, the following correctness properties were identified that can be consolidated to eliminate redundancy while maintaining comprehensive coverage:

### Property Reflection

Several properties were identified as logically redundant:
- Properties for individual logging requirements (6.2-6.5) can be consolidated into a comprehensive logging property (6.1)
- Authentication and session creation properties (1.2-1.4) can be combined into a session lifecycle property
- Cart operations properties (2.2, 2.3, 2.5) can be unified into a cart consistency property
- Payment flow properties (3.1, 3.3, 3.4, 3.5) can be consolidated into payment processing integrity

### Core Properties

**Property 1: QR Code Security Integrity**
For any QR code generated by the system, the payload must be HMAC-signed, and any QR code processed must have valid signature verification before data acceptance
**Validates: Requirements 5.1, 5.2, 5.5**

**Property 2: Session Lifecycle Consistency**
For any user authentication (login or guest), the system must create a unique session ID, link it to the user, and enforce TTL expiration
**Validates: Requirements 1.2, 1.3, 1.4, 5.3**

**Property 3: Product Scanning and Cart Consistency**
For any valid product QR code scanned during an active session, the product must be decoded, added to the session-linked cart, and persisted in real-time with updated UI display
**Validates: Requirements 2.1, 2.2, 2.3, 2.5**

**Property 4: Cart Display Completeness**
For any cart view request, the displayed cart must contain all scanned products with complete information (names, prices, quantities)
**Validates: Requirements 2.4**

**Property 5: Payment Processing Integrity**
For any payment initiation, the system must generate a UPI request, process webhook confirmations, mark products as PAID, update RFID tag status, and store transaction records
**Validates: Requirements 3.1, 3.2, 3.3, 3.4, 3.5**

**Property 6: Exit Validation Security**
For any exit attempt, all detected RFID tags must be validated for payment status, with passage allowed only when all products are PAID, otherwise triggering security alarm
**Validates: Requirements 4.1, 4.2, 4.3, 4.4**

**Property 7: RFID Mapping Integrity**
For any exit validation, the RFID-to-product mapping must be verified for integrity before making allow/alarm decisions
**Validates: Requirements 5.4**

**Property 8: Comprehensive Audit Logging**
For any system action (session creation, product scanning, payment processing, exit validation), structured log entries with timestamps must be recorded
**Validates: Requirements 6.1, 6.2, 6.3, 6.4, 6.5**

**Property 9: Configuration Loading Consistency**
For any system startup, configuration must be loaded from environment variables and applied consistently across all services
**Validates: Requirements 7.2**

**Property 10: Data Storage Consistency**
For any data operation, product and transaction data must persist to PostgreSQL while session and cart data use Redis, maintaining consistency between cache and persistent storage
**Validates: Requirements 8.1, 8.2, 8.5**

**Property 11: Fraud Risk Evaluation Integrity**
For any active session, the system must generate a fraud risk score based on defined behavioral features before exit validation is finalized
**Validates: Requirements 3.6**

### Example-Based Tests

**Example 1: Store QR Code App Launch**
Test that scanning the specific store QR code opens the web app with the shopping interface
**Validates: Requirements 1.1**