# Requirements Document: Sahara Fraud Protection Assistant

## Introduction

Sahara is an AI-powered mobile assistant designed to protect elderly Indian users from digital fraud through real-time detection and emotionally intelligent intervention. The system analyzes incoming calls, SMS, WhatsApp messages, UPI payment requests, and links to identify fraud patterns, explains risks in a gentle manner, and builds a privacy-preserving community safety network.

Unlike traditional spam blockers that simply block or flag content, Sahara reduces panic through explainable AI that clarifies why something is risky, uses a child-like voice tone to provide comfort, and empowers users to make informed decisions. The system prioritizes on-device processing for privacy, maintains offline-first functionality, and creates a collective protection network through anonymized community reporting.

## Glossary

- **Sahara_System**: The complete fraud protection application including mobile app, on-device AI, and backend services
- **Elder_User**: The primary user of the system, typically 60+ years old with limited digital literacy
- **Fraud_Event**: Any incoming call, message, link, or UPI request that requires risk assessment
- **Risk_Score**: A numerical value (0-100) indicating the likelihood that a Fraud_Event is malicious
- **Community_Graph**: The anonymized network of fraud reports shared across Elder_Users
- **Detection_Engine**: The on-device ML model and pattern matching system that analyzes Fraud_Events
- **Voice_Assistant**: The TTS-based system that delivers alerts in a gentle, child-like tone
- **Link_Sandbox**: The isolated WebView environment for pre-click URL analysis
- **Hash_Value**: SHA-256 hashed representation of phone numbers or identifiers for privacy
- **Cybercrime_Portal**: The Indian government's 1930 helpline and reporting system
- **Sahara_Lite**: The IVR-based version for feature phone users
- **Behavioral_Profile**: The learned pattern of an Elder_User's regular contacts and usage
- **Intent_Score**: ML model output indicating scam intent in message text
- **Pattern_Match_Score**: Confidence level from regex-based scam pattern detection
- **Community_Score**: Risk indicator derived from collective user reports
- **Anomaly_Score**: Deviation metric from Behavioral_Profile
- **TF_Lite_Model**: TensorFlow Lite neural network for on-device NLP classification
- **Explainability_Layer**: The component that generates human-readable risk explanations

## Requirements

### Requirement 1: Call Fraud Detection

**User Story:** As an Elder_User, I want the system to detect fraudulent incoming calls in real-time, so that I can avoid scam interactions before answering or during the call.

#### Acceptance Criteria

1. WHEN an incoming call is received, THE Detection_Engine SHALL analyze the caller number within 2 seconds
2. WHEN the caller number matches known scam patterns, THE Sahara_System SHALL generate a Risk_Score above 70
3. WHEN a Risk_Score exceeds 70, THE Voice_Assistant SHALL deliver an audio alert before the Elder_User answers
4. WHEN a call arrives during odd hours (10 PM to 6 AM), THE Detection_Engine SHALL increase the Anomaly_Score by 15 points
5. WHEN a caller number has been reported by 5 or more Elder_Users, THE Community_Score SHALL be set to 80 or higher
6. WHEN the caller requests OTP or banking credentials during a call, THE Detection_Engine SHALL detect the intent and raise Risk_Score to 90 or higher
7. WHEN the caller number is in the Elder_User's Behavioral_Profile as a regular contact, THE Risk_Score SHALL be reduced by 30 points

### Requirement 2: SMS and Message Fraud Detection

**User Story:** As an Elder_User, I want the system to analyze SMS and WhatsApp messages for fraud patterns, so that I can identify scam messages before taking action.

#### Acceptance Criteria

1. WHEN an SMS is received, THE Detection_Engine SHALL process the message text within 1 second
2. WHEN message text contains UPI payment links, THE Sahara_System SHALL extract and analyze the link before displaying the notification
3. WHEN message text matches bank impersonation patterns, THE Pattern_Match_Score SHALL be set to 85 or higher
4. WHEN message text contains OTP urgency keywords in Hindi or English, THE Intent_Score SHALL be set to 75 or higher
5. WHEN a WhatsApp message is received from an unknown number, THE Detection_Engine SHALL analyze sender metadata and message content
6. WHEN message sender is a newly registered number (less than 30 days old), THE Anomaly_Score SHALL be increased by 20 points
7. WHEN message text is in Hindi, Kannada, Tamil, Telugu, Marathi, or Bengali, THE TF_Lite_Model SHALL process the text in the native language

### Requirement 3: UPI and Link Protection

**User Story:** As an Elder_User, I want the system to scan payment links and URLs before I click them, so that I can avoid phishing sites and fraudulent payment requests.

#### Acceptance Criteria

1. WHEN a UPI link is detected in any message, THE Link_Sandbox SHALL load the URL in a headless WebView within 3 seconds
2. WHEN the Link_Sandbox loads a page, THE Detection_Engine SHALL scan the DOM for fake UPI input fields
3. WHEN a URL contains phishing patterns (typosquatting, suspicious TLDs, IP addresses), THE Pattern_Match_Score SHALL be set to 80 or higher
4. WHEN a UPI handle in a payment request does not match standard bank formats, THE Detection_Engine SHALL flag it as suspicious
5. WHEN the Link_Sandbox detects JavaScript obfuscation or auto-redirect behavior, THE Risk_Score SHALL be increased by 25 points
6. WHEN a link has been reported as fraudulent by 3 or more Elder_Users, THE Community_Score SHALL be set to 90 or higher
7. WHEN the Link_Sandbox completes analysis, THE Sahara_System SHALL display results before allowing the Elder_User to proceed

### Requirement 4: Risk Scoring Engine

**User Story:** As an Elder_User, I want the system to calculate a comprehensive risk score for each fraud event, so that I receive accurate and reliable fraud assessments.

#### Acceptance Criteria

1. WHEN a Fraud_Event is detected, THE Detection_Engine SHALL compute a Risk_Score using Intent_Score, Pattern_Match_Score, Community_Score, and Anomaly_Score
2. WHEN all component scores are available, THE Risk_Score SHALL be calculated within 500 milliseconds
3. WHEN the Intent_Score is above 80, THE Risk_Score SHALL be weighted with 40% contribution from Intent_Score
4. WHEN the Pattern_Match_Score is above 85, THE Risk_Score SHALL be weighted with 30% contribution from Pattern_Match_Score
5. WHEN the Community_Score is above 70, THE Risk_Score SHALL be weighted with 20% contribution from Community_Score
6. WHEN the Anomaly_Score is above 60, THE Risk_Score SHALL be weighted with 10% contribution from Anomaly_Score
7. WHEN the final Risk_Score is computed, THE Sahara_System SHALL store the score with the Fraud_Event metadata

### Requirement 5: Explainable AI Layer

**User Story:** As an Elder_User, I want the system to explain why something is risky in simple language, so that I can understand the threat and make informed decisions.

#### Acceptance Criteria

1. WHEN a Risk_Score exceeds 70, THE Explainability_Layer SHALL generate a human-readable explanation within 1 second
2. WHEN the Community_Score contributes to the Risk_Score, THE explanation SHALL include the number of Elder_Users who reported the threat
3. WHEN the Pattern_Match_Score indicates bank impersonation, THE explanation SHALL state "matches bank scam pattern"
4. WHEN the Intent_Score detects OTP requests, THE explanation SHALL state "caller asking for OTP"
5. WHEN the Anomaly_Score is high due to odd hours, THE explanation SHALL state "odd hour calling"
6. WHEN the sender is a newly registered number, THE explanation SHALL state "newly registered number"
7. WHEN multiple risk factors are present, THE Explainability_Layer SHALL combine them into a coherent explanation in the Elder_User's preferred language

### Requirement 6: Emotional Voice Alert System

**User Story:** As an Elder_User, I want to receive fraud alerts in a gentle, child-like voice, so that I feel supported rather than panicked when facing potential threats.

#### Acceptance Criteria

1. WHEN a Risk_Score exceeds 70, THE Voice_Assistant SHALL deliver an audio alert using Android TTS API
2. WHEN generating voice output, THE Voice_Assistant SHALL use a gentle, child-like tone configuration
3. WHEN the Elder_User's preferred language is Hindi, THE Voice_Assistant SHALL deliver alerts in Hindi
4. WHEN the Elder_User's preferred language is Kannada, Tamil, Telugu, Marathi, or Bengali, THE Voice_Assistant SHALL deliver alerts in the selected language
5. WHEN delivering an OTP scam alert, THE Voice_Assistant SHALL say "banks never ask for OTP, please do not share it" in the Elder_User's language
6. WHEN the alert is delivered, THE Sahara_System SHALL ensure the audio volume is at least 70% of maximum device volume
7. WHEN the Voice_Assistant completes the alert, THE Sahara_System SHALL display a visual notification with the same explanation

### Requirement 7: Community Fraud Graph

**User Story:** As an Elder_User, I want to contribute to and benefit from a collective fraud detection network, so that the community becomes safer as more users report threats.

#### Acceptance Criteria

1. WHEN an Elder_User reports a Fraud_Event, THE Sahara_System SHALL convert the phone number to a Hash_Value using SHA-256
2. WHEN a Hash_Value is generated, THE Sahara_System SHALL store it in the Community_Graph without storing the plain phone number
3. WHEN the Community_Graph receives a new report, THE Sahara_System SHALL increment the report count for that Hash_Value
4. WHEN querying the Community_Graph for a phone number, THE Sahara_System SHALL hash the number and retrieve the report count within 200 milliseconds
5. WHEN the report count for a Hash_Value exceeds 5, THE Community_Score SHALL be set to 80 or higher
6. WHEN the Community_Graph is updated, THE Sahara_System SHALL sync the Hash_Value to AWS DynamoDB within 10 seconds if network is available
7. WHEN network is unavailable, THE Sahara_System SHALL queue Community_Graph updates in local SQLite and sync when connectivity is restored

### Requirement 8: Cybercrime Reporting and Escalation

**User Story:** As an Elder_User, I want to quickly report fraud and get help, so that I can take immediate action when I encounter a scam.

#### Acceptance Criteria

1. WHEN an Elder_User confirms a Fraud_Event as a scam, THE Sahara_System SHALL display a one-click option to call the Cybercrime_Portal at 1930
2. WHEN the Elder_User selects the report option, THE Sahara_System SHALL initiate a phone call to 1930 within 2 seconds
3. WHEN the Elder_User reports a scam, THE Sahara_System SHALL offer to send an alert SMS to pre-configured family members
4. WHEN family alert is enabled, THE Sahara_System SHALL send SMS to all configured family contacts within 5 seconds
5. WHEN a UPI fraud is reported, THE Sahara_System SHALL display an option to freeze UPI transactions
6. WHEN the Elder_User selects UPI freeze, THE Sahara_System SHALL provide instructions to contact their bank
7. WHEN a report is submitted, THE Sahara_System SHALL add the Fraud_Event to the Community_Graph

### Requirement 9: Behavior Drift Detection

**User Story:** As an Elder_User, I want the system to learn my regular contacts and patterns, so that it can detect unusual activity that might indicate fraud.

#### Acceptance Criteria

1. WHEN the Sahara_System is first installed, THE Detection_Engine SHALL begin building a Behavioral_Profile from call and message history
2. WHEN a contact appears in call logs more than 10 times, THE Detection_Engine SHALL add it to the Behavioral_Profile as a regular contact
3. WHEN a Fraud_Event originates from a number in the Behavioral_Profile, THE Risk_Score SHALL be reduced by 30 points
4. WHEN call frequency from a number suddenly increases by 300% within 24 hours, THE Anomaly_Score SHALL be increased by 25 points
5. WHEN a contact that was previously regular has not communicated in 90 days and suddenly calls, THE Anomaly_Score SHALL be increased by 15 points
6. WHEN messaging patterns deviate from the Behavioral_Profile (e.g., sudden link sharing), THE Detection_Engine SHALL flag the behavior as anomalous
7. WHEN the Behavioral_Profile is updated, THE Sahara_System SHALL store changes in local SQLite within 1 second

### Requirement 10: Sahara Lite for Feature Phones

**User Story:** As an Elder_User with a feature phone, I want basic fraud protection through IVR, so that I can benefit from Sahara without a smartphone.

#### Acceptance Criteria

1. WHEN an Elder_User with a feature phone gives a missed call to the Sahara_Lite number, THE Sahara_System SHALL call back within 30 seconds
2. WHEN the IVR system connects, THE Voice_Assistant SHALL greet the Elder_User in their preferred language
3. WHEN the Elder_User inputs a phone number via DTMF, THE Detection_Engine SHALL query the Community_Graph for that Hash_Value
4. WHEN the Community_Graph returns a report count above 5, THE Voice_Assistant SHALL inform the Elder_User that the number has been reported as fraudulent
5. WHEN the Elder_User wants to report a number, THE IVR system SHALL accept DTMF input and add the Hash_Value to the Community_Graph
6. WHEN the IVR session completes, THE Sahara_System SHALL log the interaction in AWS CloudWatch
7. WHEN the IVR system experiences high load, THE AWS Lambda SHALL scale to handle up to 1000 concurrent calls

### Requirement 11: On-Device Privacy and Performance

**User Story:** As an Elder_User, I want my data to remain private and the app to work offline, so that my personal information is protected and I have continuous protection.

#### Acceptance Criteria

1. WHEN a Fraud_Event is analyzed, THE Detection_Engine SHALL process it entirely on-device without sending raw data to AWS
2. WHEN the TF_Lite_Model performs inference, THE processing SHALL complete within 500 milliseconds on devices with 2GB RAM
3. WHEN network connectivity is unavailable, THE Sahara_System SHALL continue detecting fraud using local models and cached Community_Graph data
4. WHEN storing phone numbers locally, THE Sahara_System SHALL store only Hash_Values, never plain numbers
5. WHEN the TF_Lite_Model file size exceeds 10MB, THE Sahara_System SHALL compress or quantize the model to reduce size
6. WHEN the Elder_User uninstalls the app, THE Sahara_System SHALL delete all local data including SQLite database and cached models
7. WHEN the app is idle, THE Sahara_System SHALL consume less than 50MB of RAM

### Requirement 12: AWS Backend Infrastructure

**User Story:** As a system administrator, I want scalable and reliable backend infrastructure, so that the system can support millions of users with high availability.

#### Acceptance Criteria

1. WHEN a mobile app syncs Community_Graph data, THE AWS API Gateway SHALL route the request to the appropriate Lambda function within 100 milliseconds
2. WHEN a Lambda function receives a Hash_Value update, THE function SHALL write to DynamoDB within 200 milliseconds
3. WHEN DynamoDB stores a Hash_Value, THE table SHALL use partition keys based on hash prefixes for even distribution
4. WHEN query load increases, THE DynamoDB table SHALL auto-scale read capacity to maintain sub-200ms response times
5. WHEN AWS GuardDuty detects anomalous API access patterns, THE Sahara_System SHALL trigger CloudWatch alarms
6. WHEN CloudWatch detects Lambda errors exceeding 1% of requests, THE Sahara_System SHALL send alerts to administrators
7. WHEN the system scales from 10 users to 1 million users, THE AWS infrastructure SHALL maintain 99.9% uptime

### Requirement 13: Multilingual NLP Support

**User Story:** As an Elder_User who speaks a regional Indian language, I want the system to understand fraud patterns in my language, so that I receive accurate protection regardless of language.

#### Acceptance Criteria

1. WHEN message text is in Hindi, THE TF_Lite_Model SHALL classify scam intent with at least 85% accuracy
2. WHEN message text is in Kannada, Tamil, Telugu, Marathi, or Bengali, THE TF_Lite_Model SHALL classify scam intent with at least 80% accuracy
3. WHEN message text contains code-mixed language (Hindi-English), THE TF_Lite_Model SHALL process both languages
4. WHEN the TF_Lite_Model is updated, THE Sahara_System SHALL download the new model over WiFi only to save mobile data
5. WHEN preprocessing text for the TF_Lite_Model, THE Detection_Engine SHALL normalize Unicode characters and remove special symbols
6. WHEN the TF_Lite_Model produces an Intent_Score, THE confidence value SHALL be between 0 and 100
7. WHEN the model encounters an unsupported language, THE Detection_Engine SHALL fall back to regex-based Pattern_Match_Score only

### Requirement 14: Security and Data Protection

**User Story:** As an Elder_User, I want my personal data to be encrypted and secure, so that my privacy is protected from unauthorized access.

#### Acceptance Criteria

1. WHEN data is transmitted to AWS, THE Sahara_System SHALL use TLS 1.3 encryption
2. WHEN Hash_Values are stored in DynamoDB, THE table SHALL use encryption at rest
3. WHEN the Elder_User's phone number is processed, THE Sahara_System SHALL never log or store the plain number in any backend system
4. WHEN API requests are made to AWS, THE Sahara_System SHALL include authentication tokens with 24-hour expiration
5. WHEN the SQLite database is created, THE Sahara_System SHALL enable SQLCipher encryption with a device-specific key
6. WHEN the Elder_User grants permissions, THE Sahara_System SHALL request only necessary Android permissions (Phone, SMS, Notifications, Internet)
7. WHEN the app detects a rooted device, THE Sahara_System SHALL display a security warning but continue functioning

### Requirement 15: Performance and Latency

**User Story:** As an Elder_User, I want fraud detection to happen instantly, so that I can make quick decisions about incoming threats.

#### Acceptance Criteria

1. WHEN an incoming call is received, THE Detection_Engine SHALL complete analysis and display results within 2 seconds
2. WHEN an SMS is received, THE Detection_Engine SHALL complete analysis within 1 second
3. WHEN a link is scanned in the Link_Sandbox, THE analysis SHALL complete within 3 seconds
4. WHEN the Risk_Score is calculated, THE computation SHALL take less than 500 milliseconds
5. WHEN the Voice_Assistant delivers an alert, THE audio SHALL begin playing within 1 second of Risk_Score calculation
6. WHEN querying the Community_Graph, THE local SQLite lookup SHALL complete within 100 milliseconds
7. WHEN syncing with AWS, THE API response time SHALL be under 500 milliseconds for 95% of requests

## Non-Functional Requirements

### Performance

- The TF_Lite_Model SHALL perform inference in under 500ms on devices with 2GB RAM
- The Detection_Engine SHALL analyze incoming events with end-to-end latency under 2 seconds
- The Link_Sandbox SHALL load and scan URLs within 3 seconds
- The Voice_Assistant SHALL begin audio playback within 1 second of alert trigger
- The app SHALL consume less than 50MB RAM when idle
- The app SHALL consume less than 100MB RAM during active fraud detection

### Scalability

- The AWS infrastructure SHALL support 10 users initially with ability to scale to 1 million users
- DynamoDB SHALL auto-scale to handle 10,000 reads per second during peak load
- Lambda functions SHALL scale to handle 5,000 concurrent executions
- The Community_Graph SHALL support 100 million Hash_Values without performance degradation
- API Gateway SHALL handle 50,000 requests per minute during viral growth scenarios

### Privacy and Security

- All phone numbers SHALL be stored as SHA-256 Hash_Values only
- No plain text phone numbers SHALL be transmitted to AWS backend
- All data in transit SHALL use TLS 1.3 encryption
- All data at rest in DynamoDB SHALL use AWS encryption
- Local SQLite database SHALL use SQLCipher encryption
- The system SHALL comply with Indian data protection regulations
- User data SHALL be deletable within 24 hours of uninstall request

### Offline-First

- The Detection_Engine SHALL function without internet connectivity using cached models and local Community_Graph data
- The TF_Lite_Model SHALL be bundled with the app for offline inference
- Community_Graph updates SHALL queue locally and sync when connectivity is restored
- The app SHALL display offline status indicators when AWS backend is unreachable

### Model Constraints

- The TF_Lite_Model file size SHALL not exceed 10MB
- The model SHALL support 6 Indian languages: Hindi, Kannada, Tamil, Telugu, Marathi, Bengali
- The model SHALL achieve minimum 80% accuracy on scam intent classification
- The model SHALL be quantized to int8 for reduced size and faster inference

### Availability

- The AWS backend SHALL maintain 99.9% uptime
- The mobile app SHALL continue functioning during AWS outages using local processing
- Lambda functions SHALL have automatic retry logic for transient failures
- DynamoDB SHALL use on-demand capacity mode to handle traffic spikes

### Usability

- The Voice_Assistant SHALL use simple, non-technical language
- Alerts SHALL be delivered in the Elder_User's preferred language
- The UI SHALL use large fonts (minimum 18sp) and high contrast colors
- The app SHALL require no more than 3 taps to report a fraud event

## Constraints

### Technical Constraints

- Android version support: Android 8.0 (API 26) and above
- The system requires Android permissions: READ_PHONE_STATE, READ_SMS, RECEIVE_SMS, READ_CALL_LOG, BIND_NOTIFICATION_LISTENER_SERVICE, INTERNET
- NotificationListenerService requires explicit user permission grant in Android settings
- WhatsApp message detection is limited to notification content (cannot access WhatsApp database directly)
- TF Lite model size must remain under 10MB for reasonable app download size
- On-device processing limits model complexity to mobile-optimized architectures

### Regulatory Constraints

- The system must comply with Indian IT Act 2000 and amendments
- Data storage and processing must align with proposed Indian Data Protection Bill guidelines
- Cybercrime reporting must integrate with official 1930 helpline infrastructure
- User consent must be obtained for all data collection and processing activities

### Hackathon Scope Constraints

- Initial implementation focuses on core fraud detection for calls, SMS, and UPI links
- Advanced features like WhatsApp Business API integration are post-hackathon scope
- Initial language support limited to Hindi and English, with other languages in roadmap
- Community Graph starts with 1000 seed fraud numbers from public databases
- AWS free tier and hackathon credits constrain initial infrastructure capacity

### Privacy Constraints

- Zero plain-text phone number storage in any backend system
- All identifiers must be hashed using SHA-256 before transmission or storage
- No personally identifiable information (PII) shall be logged in CloudWatch
- Community Graph data cannot be reverse-engineered to identify individual users

## Assumptions

- Elder_Users have Android smartphones running Android 8.0 or higher
- Elder_Users will grant necessary Android permissions during onboarding
- Elder_Users have basic familiarity with answering calls and reading SMS
- Internet connectivity is available at least once per day for Community_Graph sync
- AWS infrastructure will be available with 99.9% uptime SLA
- The 1930 Cybercrime helpline is operational and accessible via phone calls
- Scam patterns evolve slowly enough that weekly model updates are sufficient
- Elder_Users have at least one family member who can be configured as emergency contact
- Feature phone users (Sahara Lite) have access to DTMF-capable phones
- The TF Lite model can be trained on publicly available scam datasets and synthetic data

## Success Metrics

### Fraud Prevention Metrics

- **Fraud Prevented Rate**: Percentage of actual scams successfully detected and prevented (target: 85%)
- **False Positive Rate**: Percentage of legitimate events incorrectly flagged as fraud (target: <5%)
- **Detection Latency**: Average time from event occurrence to alert delivery (target: <2 seconds)
- **Community Participation Rate**: Percentage of users who report at least one fraud event per month (target: 30%)

### User Experience Metrics

- **Elder Satisfaction Score**: User-reported satisfaction with alert clarity and tone (target: 4.5/5)
- **Alert Comprehension Rate**: Percentage of users who understand why something was flagged (target: 90%)
- **Panic Reduction Score**: Self-reported anxiety levels compared to traditional spam blockers (target: 40% reduction)
- **App Retention Rate**: Percentage of users still active after 30 days (target: 75%)

### Technical Performance Metrics

- **Model Accuracy**: Scam intent classification accuracy on test set (target: 85%)
- **API Response Time**: 95th percentile AWS API latency (target: <500ms)
- **App Crash Rate**: Crashes per 1000 sessions (target: <1)
- **Offline Functionality**: Percentage of fraud detection working without internet (target: 95%)

### Community Impact Metrics

- **Community Graph Growth**: Number of unique Hash_Values in Community_Graph (target: 100,000 in 6 months)
- **Cross-User Protection**: Number of users protected by reports from other users (target: 60% of user base)
- **Cybercrime Reports Filed**: Number of successful 1930 helpline connections (target: 1000 per month)
- **Family Alert Effectiveness**: Percentage of family members who respond to fraud alerts (target: 70%)

### Business Metrics

- **User Acquisition Cost**: Cost per Elder_User onboarded (target: <$2)
- **AWS Infrastructure Cost**: Monthly AWS spend per 1000 active users (target: <$50)
- **Viral Coefficient**: Average number of new users referred by existing users (target: 1.5)
- **Hackathon Demo Success**: Successful demonstration of end-to-end fraud detection in live demo (target: 100%)
