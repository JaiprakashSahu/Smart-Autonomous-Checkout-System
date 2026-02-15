# Scan-Pay-Exit System Requirements

## 1. Introduction

The Scan-Pay-Exit system is a smart retail solution that enables customers to scan products, pay digitally, and exit automatically without traditional checkout lines. The system combines QR code scanning, UPI payments, and RFID/EAS validation to create a seamless shopping experience while preventing theft and ensuring payment compliance.

## 2. System Components

**Store_QR_Generator** - System component that creates unique QR codes for store entry using HMAC SHA-256 encryption

**Web_App** - Progressive Web Application for customer interaction built with React PWA

**Authentication_Service** - Component handling user login and guest access using JWT tokens

**Session_Manager** - Backend service managing customer shopping sessions with Redis TTL

**Product_Scanner** - QR code scanning functionality in the web app using html5-qrcode library

**Cart_Manager** - Service managing session-linked shopping carts with Redis and PostgreSQL

**Payment_Processor** - UPI payment integration service via Razorpay API

**Exit_Gate** - Physical hardware system with RFID/EAS scanning capability using ESP32 controllers

**Validation_Service** - Backend service verifying payment status for exit using FastAPI

**Security_Module** - Component handling HMAC signing and fraud prevention

**Audit_Logger** - Comprehensive logging system for all system actions stored in PostgreSQL

**RFID_Tag** - Radio Frequency Identification tag attached to products

**EAS_Tag** - Electronic Article Surveillance tag for theft prevention

**Customer_Session** - Unique session identifier linking user to shopping cart

**Product_ID** - Unique identifier for each product in the store

**Payment_Status** - State indicating whether a product has been paid for (values: UNPAID, PAID)

## 3. Functional Requirements

### 3.1 Store Entry and Session Management

*As a customer, I want to scan a store QR code to start shopping, so that I can begin a tracked shopping session.*

1. WHEN a customer scans the store QR code, THE Web_App SHALL open and display the shopping interface
2. WHEN the web app loads, THE Authentication_Service SHALL prompt for login or allow guest access
3. WHEN authentication completes, THE Session_Manager SHALL create a unique customer_session_id
4. WHEN a session is created, THE Session_Manager SHALL link the session to the authenticated user or guest
5. THE Store_QR_Generator SHALL create QR codes that contain store identification and app launch parameters

### 3.2 Product Discovery and Cart Management

*As a customer, I want to scan product QR codes to add items to my cart, so that I can build my purchase list while shopping.*

1. WHEN a customer scans a product QR code, THE Product_Scanner SHALL decode the product_id
2. WHEN a valid product_id is scanned, THE Cart_Manager SHALL add the product to the session-linked cart
3. WHEN a product is added to cart, THE Web_App SHALL display updated cart contents and total price
4. WHEN a customer views their cart, THE Web_App SHALL show all scanned products with names, prices, and quantities
5. THE Cart_Manager SHALL persist cart data linked to the customer_session_id in real-time

### 3.3 Digital Payment Processing

*As a customer, I want to pay for my cart using UPI, so that I can complete my purchase digitally.*

1. WHEN a customer initiates payment, THE Payment_Processor SHALL generate a UPI payment request via Razorpay
2. WHEN payment is completed, THE Payment_Processor SHALL receive webhook confirmation from Razorpay
3. WHEN payment webhook is verified, THE Payment_Processor SHALL mark all cart products as PAID
4. Payment status SHALL be stored at the individual product level, not only at the cart level
5. WHEN products are marked as paid, THE Payment_Processor SHALL update RFID tag status to PAID
6. THE Payment_Processor SHALL store payment confirmation with timestamp and transaction details

### 3.4 Automated Exit Validation

*As a customer, I want to exit the store automatically after payment, so that I can leave without manual checkout.*

1. WHEN a customer approaches the exit gate, THE Exit_Gate SHALL scan all RFID/EAS tags on products
2. WHEN RFID tags are detected, THE Validation_Service SHALL check payment status for each product
3. WHEN all detected products have PAID status, THE Exit_Gate SHALL allow passage without alarm
4. IF any detected product lacks PAID status, THEN THE Exit_Gate SHALL trigger security alarm
5. THE Validation_Service SHALL log all exit attempts with product lists and validation results

### 3.5 Security and Fraud Prevention

*As a store owner, I want robust security measures, so that I can prevent fraud and unauthorized access.*

1. WHEN generating QR codes, THE Security_Module SHALL sign payloads using HMAC SHA-256
2. WHEN processing QR scans, THE Security_Module SHALL verify HMAC signatures before accepting data
3. WHEN a session is created, THE Session_Manager SHALL enforce TTL expiration using Redis
4. WHEN validating exit, THE Validation_Service SHALL verify RFID-to-product mapping integrity
5. THE Security_Module SHALL reject any unsigned or tampered QR code payloads

### 3.6 AI-Based Fraud Risk Detection

*As a store owner, I want the system to analyze shopping and payment patterns to detect suspicious behavior, so that potential fraud or misuse can be identified proactively.*

1. WHEN a customer session is active, THE system SHALL collect behavioral metadata (scan frequency, cart updates, payment attempts, session duration)
2. THE system SHALL generate a fraud risk score using a trained machine learning model
3. WHEN the fraud risk score exceeds a configurable threshold, THE system SHALL flag the session for additional validation
4. THE fraud detection process SHALL not block normal shopping unless explicitly configured
5. THE system SHALL log risk scores and fraud alerts for audit purposes

### 3.7 Comprehensive Audit Trail

*As a store manager, I want detailed logs of all system activities, so that I can audit transactions and investigate issues.*

1. WHEN any system action occurs, THE Audit_Logger SHALL record structured log entries with timestamps
2. WHEN a customer session starts, THE Audit_Logger SHALL log session creation with user and store details
3. WHEN products are scanned, THE Audit_Logger SHALL log product_id, session_id, and scan timestamp
4. WHEN payments are processed, THE Audit_Logger SHALL log payment details, amounts, and confirmation status
5. WHEN exit validation occurs, THE Audit_Logger SHALL log all detected products and validation results

### 3.8 System Deployment and Configuration

*As a system administrator, I want containerized deployment with environment-based configuration, so that I can deploy and manage the system reliably.*

1. WHEN deploying the system, THE deployment SHALL use Docker containers for all services
2. WHEN configuring environments, THE system SHALL load configuration from environment variables
3. WHEN serving the web application, THE system SHALL use Nginx as reverse proxy
4. WHEN scaling the system, THE containerized services SHALL support horizontal scaling
5. THE deployment SHALL support multiple environments (development, staging, production)

### 3.9 Data Persistence and Performance

*As a system operator, I want reliable data storage and fast response times, so that customers have a smooth shopping experience.*

1. WHEN storing product and transaction data, THE system SHALL use PostgreSQL for persistent storage
2. WHEN managing sessions and carts, THE system SHALL use Redis for high-performance caching
3. WHEN processing requests, THE system SHALL respond within 200ms for cart operations
4. WHEN handling concurrent users, THE system SHALL support at least 100 simultaneous shopping sessions
5. THE system SHALL maintain data consistency between Redis cache and PostgreSQL storage

## 4. Out of Scope

The following features are explicitly excluded from this system:

- Computer vision-based item tracking
- Fully cashier-less stores without physical tagging
- Biometric user identification
- Cash-based payment handling