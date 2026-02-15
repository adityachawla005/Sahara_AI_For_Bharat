# Design Document: Sahara Fraud Protection Assistant

## Overview

Sahara is a privacy-first, AI-powered fraud protection system designed specifically for elderly Indian users. The architecture follows a three-tier model: on-device processing for privacy and speed, local SQLite storage for offline capability, and AWS backend for community intelligence sharing.

The system intercepts fraud events (calls, SMS, WhatsApp notifications, links) at the Android OS level, processes them through a lightweight TensorFlow Lite NLP model combined with regex pattern matching, calculates a composite risk score, and delivers emotionally intelligent voice alerts when threats are detected. All phone numbers are hashed using SHA-256 before any storage or transmission, ensuring zero plain-text exposure.

The design prioritizes offline-first operation, sub-2-second detection latency, and explainable AI that reduces panic rather than creating it. The Community Fraud Graph enables collective protection while maintaining individual privacy through cryptographic hashing.

## Architecture

### High-Level System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        ANDROID MOBILE APP                        │
├─────────────────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │ Phone State  │  │ Notification │  │  Broadcast   │          │
│  │  Listener    │  │   Listener   │  │  Receiver    │          │
│  │  (Calls)     │  │ (WhatsApp)   │  │   (SMS)      │          │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘          │
│         │                  │                  │                  │
│         └──────────────────┼──────────────────┘                  │
│                            ▼                                     │
│                  ┌─────────────────────┐                         │
│                  │  Fraud Event Queue  │                         │
│                  └──────────┬──────────┘                         │
│                             ▼                                    │
├─────────────────────────────────────────────────────────────────┤
│                    ON-DEVICE AI LAYER                            │
├─────────────────────────────────────────────────────────────────┤
│  ┌──────────────────────────────────────────────────────────┐   │
│  │              Detection Engine Orchestrator                │   │
│  └────┬─────────────────────────────────────────────────┬───┘   │
│       │                                                  │       │
│       ▼                                                  ▼       │
│  ┌─────────────────┐                          ┌──────────────┐  │
│  │  Text Extractor │                          │ Link Sandbox │  │
│  │  & Preprocessor │                          │  (WebView)   │  │
│  └────────┬────────┘                          └──────┬───────┘  │
│           ▼                                          │           │
│  ┌─────────────────┐                                │           │
│  │  TF Lite Model  │◄─────────────────────────────┘           │
│  │  (NLP Classifier)│                                            │
│  └────────┬────────┘                                            │
│           │                                                      │
│           ▼                                                      │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │              Risk Scoring Engine                         │   │
│  │  • Intent Score (ML)                                     │   │
│  │  • Pattern Match Score (Regex)                           │   │
│  │  • Community Score (Hash Lookup)                         │   │
│  │  • Anomaly Score (Behavioral)                            │   │
│  │  ────────────────────────────────────                    │   │
│  │  Final Risk Score = Weighted Combination                 │   │
│  └────────┬────────────────────────────────────────────────┘   │
│           │                                                      │
│           ▼                                                      │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │           Explainability Layer                           │   │
│  │  Generates human-readable explanations                   │   │
│  └────────┬────────────────────────────────────────────────┘   │
│           │                                                      │
│           ▼                                                      │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │         Voice Assistant (Android TTS)                    │   │
│  │  Delivers gentle, child-like alerts                      │   │
│  └─────────────────────────────────────────────────────────┘   │
├─────────────────────────────────────────────────────────────────┤
│                    LOCAL STORAGE LAYER                           │
├─────────────────────────────────────────────────────────────────┤
│  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────┐  │
│  │  SQLite Database │  │  Behavioral      │  │  Community   │  │
│  │  (Encrypted)     │  │  Profile Cache   │  │  Graph Cache │  │
│  └──────────────────┘  └──────────────────┘  └──────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                            │
                            │ HTTPS (TLS 1.3)
                            │ Hash Values Only
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│                        AWS BACKEND                               │
├─────────────────────────────────────────────────────────────────┤
│  ┌──────────────────────────────────────────────────────────┐   │
│  │                    API Gateway                            │   │
│  │  /sync-community-graph  /query-hash  /report-fraud       │   │
│  └────────┬─────────────────────────────────────────────────┘   │
│           │                                                      │
│           ▼                                                      │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │              AWS Lambda Functions                        │   │
│  │  • SyncCommunityGraphHandler                             │   │
│  │  • QueryHashHandler                                      │   │
│  │  • ReportFraudHandler                                    │   │
│  │  • SaharaLiteIVRHandler                                  │   │
│  └────────┬────────────────────────────────────────────────┘   │
│           │                                                      │
│           ▼                                                      │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │              DynamoDB Tables                             │   │
│  │  • CommunityGraphTable (Hash → Report Count)             │   │
│  │  • UserProfileTable (User ID → Preferences)              │   │
│  │  • FraudReportTable (Report Metadata)                    │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │         CloudWatch + GuardDuty Monitoring                │   │
│  └─────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```


### Event Flow: Incoming Call Detection

```
1. Phone rings → PhoneStateListener captures CALL_STATE_RINGING
2. Extract caller number → Hash with SHA-256
3. Query local Community Graph cache (SQLite) → Get report count
4. Query Behavioral Profile → Check if regular contact
5. Extract metadata: time of day, call frequency in last 24h
6. Calculate Anomaly Score based on time + frequency
7. Calculate Community Score from report count
8. Pattern Match: Check against known scam prefixes
9. Combine scores → Final Risk Score
10. If Risk Score > 70:
    a. Generate explanation via Explainability Layer
    b. Trigger Voice Assistant with alert text
    c. Display visual notification
11. User decision: Answer / Reject / Report
12. If reported: Add hash to Community Graph, queue AWS sync
```

## Components and Interfaces

### Android Layer Components

#### PhoneStateListener
```kotlin
class FraudDetectionPhoneStateListener : PhoneStateListener() {
    override fun onCallStateChanged(state: Int, phoneNumber: String?) {
        when (state) {
            TelephonyManager.CALL_STATE_RINGING -> {
                phoneNumber?.let { 
                    detectionEngine.analyzeIncomingCall(it)
                }
            }
        }
    }
}
```

**Responsibilities:**
- Listen for incoming call events
- Extract caller phone number
- Forward to Detection Engine
- Handle Android permission requirements

**Interfaces:**
- Input: Android TelephonyManager callbacks
- Output: FraudEvent(type=CALL, identifier=phoneNumber, timestamp)


#### SMSBroadcastReceiver
```kotlin
class SMSBroadcastReceiver : BroadcastReceiver() {
    override fun onReceive(context: Context, intent: Intent) {
        if (intent.action == Telephony.Sms.Intents.SMS_RECEIVED_ACTION) {
            val messages = Telephony.Sms.Intents.getMessagesFromIntent(intent)
            messages.forEach { sms ->
                detectionEngine.analyzeSMS(
                    sender = sms.originatingAddress,
                    body = sms.messageBody
                )
            }
        }
    }
}
```

**Responsibilities:**
- Intercept incoming SMS messages
- Extract sender and message body
- Detect UPI links in message text
- Forward to Detection Engine

**Interfaces:**
- Input: Android SMS broadcast intents
- Output: FraudEvent(type=SMS, identifier=sender, content=body)

#### NotificationListenerService
```kotlin
class WhatsAppNotificationListener : NotificationListenerService() {
    override fun onNotificationPosted(sbn: StatusBarNotification) {
        if (sbn.packageName == "com.whatsapp") {
            val extras = sbn.notification.extras
            val sender = extras.getString(Notification.EXTRA_TITLE)
            val message = extras.getString(Notification.EXTRA_TEXT)
            
            detectionEngine.analyzeWhatsAppMessage(sender, message)
        }
    }
}
```

**Responsibilities:**
- Listen for WhatsApp notifications
- Extract sender and message preview
- Handle notification access permission
- Forward to Detection Engine

**Interfaces:**
- Input: Android NotificationListenerService callbacks
- Output: FraudEvent(type=WHATSAPP, identifier=sender, content=message)


### On-Device ML Pipeline

#### Text Preprocessing
```kotlin
class TextPreprocessor {
    fun preprocess(text: String, language: String): FloatArray {
        // 1. Normalize Unicode characters
        val normalized = Normalizer.normalize(text, Normalizer.Form.NFC)
        
        // 2. Remove special symbols but keep language-specific characters
        val cleaned = normalized.replace(Regex("[^\\p{L}\\p{N}\\s]"), " ")
        
        // 3. Tokenize based on language
        val tokens = tokenize(cleaned, language)
        
        // 4. Convert to vocabulary indices
        val indices = tokens.map { vocabulary[it] ?: vocabulary["<UNK>"] }
        
        // 5. Pad/truncate to fixed length (128 tokens)
        val padded = indices.take(128).padEnd(128, 0)
        
        // 6. Convert to float array for TF Lite
        return padded.map { it.toFloat() }.toFloatArray()
    }
}
```

**Input:** Raw text string + language code
**Output:** Float array of shape [1, 128] ready for TF Lite inference

#### TF Lite Model Architecture

**Model Specifications:**
- Architecture: DistilBERT-based multilingual classifier
- Input: Token IDs [1, 128]
- Output: Scam probability [0.0 - 1.0]
- Quantization: INT8 for 4x size reduction
- File size: ~8MB after quantization
- Languages: Hindi, English, Kannada, Tamil, Telugu, Marathi, Bengali

**Inference Pipeline:**
```kotlin
class TFLiteInferenceEngine(private val context: Context) {
    private val interpreter: Interpreter
    
    init {
        val model = loadModelFile("fraud_classifier.tflite")
        val options = Interpreter.Options().apply {
            setNumThreads(4)
            setUseNNAPI(true) // Use Android Neural Networks API if available
        }
        interpreter = Interpreter(model, options)
    }
    
    fun predict(inputTokens: FloatArray): Float {
        val output = Array(1) { FloatArray(1) }
        interpreter.run(arrayOf(inputTokens), output)
        return output[0][0] // Scam probability
    }
}
```

**Performance Characteristics:**
- Inference time: 200-400ms on mid-range devices
- Memory usage: ~30MB during inference
- Accuracy: 85% on Hindi, 80% on regional languages


### Risk Scoring Engine

#### Risk Score Formula

The final Risk Score is a weighted combination of four component scores:

```
Risk_Score = (w1 × Intent_Score) + (w2 × Pattern_Match_Score) + 
             (w3 × Community_Score) + (w4 × Anomaly_Score)

Where:
  w1 = 0.40 (Intent Score weight)
  w2 = 0.30 (Pattern Match Score weight)
  w3 = 0.20 (Community Score weight)
  w4 = 0.10 (Anomaly Score weight)
  
  All scores normalized to [0, 100]
```

#### Component Score Calculations

**Intent Score (ML-based):**
```kotlin
fun calculateIntentScore(text: String, language: String): Float {
    val preprocessed = textPreprocessor.preprocess(text, language)
    val probability = tfLiteModel.predict(preprocessed)
    return probability * 100 // Convert to 0-100 scale
}
```

**Pattern Match Score (Regex-based):**
```kotlin
fun calculatePatternMatchScore(text: String, phoneNumber: String): Float {
    var score = 0f
    
    // Bank impersonation patterns
    if (text.matches(Regex("(?i).*(SBI|HDFC|ICICI|Axis).*KYC.*update.*"))) {
        score += 30f
    }
    
    // OTP urgency patterns
    if (text.matches(Regex("(?i).*(urgent|immediately|expire|verify).*OTP.*"))) {
        score += 25f
    }
    
    // Prize/lottery scams
    if (text.matches(Regex("(?i).*(won|prize|lottery|crore).*claim.*"))) {
        score += 20f
    }
    
    // Suspicious phone prefixes (known scam clusters)
    if (phoneNumber.startsWith("+91-9876") || phoneNumber.startsWith("+91-7042")) {
        score += 15f
    }
    
    // UPI link with suspicious domain
    val upiLinkPattern = Regex("upi://pay\\?.*pa=([^&]+)")
    val match = upiLinkPattern.find(text)
    if (match != null) {
        val upiHandle = match.groupValues[1]
        if (!upiHandle.matches(Regex(".*@(paytm|oksbi|okaxis|okicici)"))) {
            score += 20f
        }
    }
    
    return score.coerceIn(0f, 100f)
}
```


**Community Score (Hash lookup):**
```kotlin
fun calculateCommunityScore(phoneNumber: String): Float {
    val hash = hashPhoneNumber(phoneNumber)
    val reportCount = communityGraphCache.getReportCount(hash)
    
    return when {
        reportCount >= 10 -> 100f
        reportCount >= 5 -> 80f
        reportCount >= 3 -> 60f
        reportCount >= 1 -> 40f
        else -> 0f
    }
}

fun hashPhoneNumber(phoneNumber: String): String {
    val normalized = phoneNumber.replace(Regex("[^0-9]"), "")
    val digest = MessageDigest.getInstance("SHA-256")
    val hashBytes = digest.digest(normalized.toByteArray())
    return hashBytes.joinToString("") { "%02x".format(it) }
}
```

**Anomaly Score (Behavioral):**
```kotlin
fun calculateAnomalyScore(
    phoneNumber: String, 
    timestamp: Long,
    behavioralProfile: BehavioralProfile
): Float {
    var score = 0f
    
    // Check if regular contact
    if (behavioralProfile.isRegularContact(phoneNumber)) {
        return 0f // No anomaly for known contacts
    }
    
    // Odd hour calling (10 PM - 6 AM)
    val hour = LocalDateTime.ofInstant(
        Instant.ofEpochMilli(timestamp), 
        ZoneId.systemDefault()
    ).hour
    if (hour >= 22 || hour < 6) {
        score += 15f
    }
    
    // Call frequency spike
    val recentCallCount = behavioralProfile.getCallCountLast24Hours(phoneNumber)
    if (recentCallCount >= 5) {
        score += 25f
    }
    
    // Dormant contact suddenly active
    val daysSinceLastContact = behavioralProfile.getDaysSinceLastContact(phoneNumber)
    if (daysSinceLastContact > 90 && daysSinceLastContact < Int.MAX_VALUE) {
        score += 15f
    }
    
    // New number (not in any call history)
    if (!behavioralProfile.hasAnyHistory(phoneNumber)) {
        score += 10f
    }
    
    return score.coerceIn(0f, 100f)
}
```


#### Risk Score Orchestration

```kotlin
class RiskScoringEngine(
    private val tfLiteEngine: TFLiteInferenceEngine,
    private val textPreprocessor: TextPreprocessor,
    private val communityGraphCache: CommunityGraphCache,
    private val behavioralProfile: BehavioralProfile
) {
    fun calculateRiskScore(fraudEvent: FraudEvent): RiskAssessment {
        val startTime = System.currentTimeMillis()
        
        // Calculate component scores in parallel
        val intentScore = if (fraudEvent.content != null) {
            calculateIntentScore(fraudEvent.content, fraudEvent.language)
        } else 0f
        
        val patternScore = calculatePatternMatchScore(
            fraudEvent.content ?: "",
            fraudEvent.identifier
        )
        
        val communityScore = calculateCommunityScore(fraudEvent.identifier)
        
        val anomalyScore = calculateAnomalyScore(
            fraudEvent.identifier,
            fraudEvent.timestamp,
            behavioralProfile
        )
        
        // Weighted combination
        val finalScore = (0.40f * intentScore) + 
                        (0.30f * patternScore) + 
                        (0.20f * communityScore) + 
                        (0.10f * anomalyScore)
        
        val latency = System.currentTimeMillis() - startTime
        
        return RiskAssessment(
            finalScore = finalScore,
            intentScore = intentScore,
            patternScore = patternScore,
            communityScore = communityScore,
            anomalyScore = anomalyScore,
            latencyMs = latency
        )
    }
}
```


### Explainability Layer

The Explainability Layer converts numerical risk scores into human-readable explanations in the user's preferred language.

```kotlin
class ExplainabilityLayer(private val context: Context) {
    
    fun generateExplanation(
        riskAssessment: RiskAssessment,
        fraudEvent: FraudEvent,
        language: String
    ): String {
        val reasons = mutableListOf<String>()
        
        // Community-based reasons
        if (riskAssessment.communityScore >= 80) {
            val reportCount = (riskAssessment.communityScore / 10).toInt()
            reasons.add(getLocalizedString(
                "community_reports", 
                language, 
                reportCount
            )) // "12 elders reported this number"
        }
        
        // Pattern-based reasons
        if (riskAssessment.patternScore >= 70) {
            if (fraudEvent.content?.contains("KYC", ignoreCase = true) == true) {
                reasons.add(getLocalizedString("bank_scam_pattern", language))
                // "matches bank scam pattern"
            }
            if (fraudEvent.content?.contains("OTP", ignoreCase = true) == true) {
                reasons.add(getLocalizedString("otp_request", language))
                // "caller asking for OTP"
            }
        }
        
        // Anomaly-based reasons
        if (riskAssessment.anomalyScore >= 60) {
            val hour = LocalDateTime.ofInstant(
                Instant.ofEpochMilli(fraudEvent.timestamp),
                ZoneId.systemDefault()
            ).hour
            if (hour >= 22 || hour < 6) {
                reasons.add(getLocalizedString("odd_hour", language))
                // "odd hour calling"
            }
        }
        
        // Intent-based reasons
        if (riskAssessment.intentScore >= 75) {
            reasons.add(getLocalizedString("scam_language_detected", language))
            // "message uses scam language"
        }
        
        return reasons.joinToString(", ")
    }
    
    private fun getLocalizedString(key: String, language: String, vararg args: Any): String {
        // Load from localized string resources
        val resourceId = context.resources.getIdentifier(key, "string", context.packageName)
        return context.getString(resourceId, *args)
    }
}
```

**Localization Resources (strings.xml):**
```xml
<!-- Hindi -->
<string name="community_reports">%d बुजुर्गों ने इस नंबर की रिपोर्ट की</string>
<string name="bank_scam_pattern">बैंक घोटाले के पैटर्न से मेल खाता है</string>
<string name="otp_request">कॉलर OTP मांग रहा है</string>
<string name="odd_hour">अजीब समय पर कॉल</string>

<!-- English -->
<string name="community_reports">%d elders reported this number</string>
<string name="bank_scam_pattern">matches bank scam pattern</string>
<string name="otp_request">caller asking for OTP</string>
<string name="odd_hour">odd hour calling</string>
```


### Voice Assistant System

```kotlin
class VoiceAssistant(private val context: Context) {
    private val tts: TextToSpeech
    
    init {
        tts = TextToSpeech(context) { status ->
            if (status == TextToSpeech.SUCCESS) {
                configureTTS()
            }
        }
    }
    
    private fun configureTTS() {
        // Set gentle, child-like voice parameters
        tts.setPitch(1.2f) // Slightly higher pitch for child-like quality
        tts.setSpeechRate(0.85f) // Slower for clarity
    }
    
    fun deliverAlert(
        explanation: String,
        language: String,
        riskScore: Float
    ) {
        // Set language
        val locale = when (language) {
            "hi" -> Locale("hi", "IN")
            "kn" -> Locale("kn", "IN")
            "ta" -> Locale("ta", "IN")
            "te" -> Locale("te", "IN")
            "mr" -> Locale("mr", "IN")
            "bn" -> Locale("bn", "IN")
            else -> Locale.ENGLISH
        }
        tts.language = locale
        
        // Construct alert message
        val alertText = buildAlertMessage(explanation, riskScore, language)
        
        // Ensure volume is audible
        val audioManager = context.getSystemService(Context.AUDIO_SERVICE) as AudioManager
        val currentVolume = audioManager.getStreamVolume(AudioManager.STREAM_MUSIC)
        val maxVolume = audioManager.getStreamMaxVolume(AudioManager.STREAM_MUSIC)
        val targetVolume = (maxVolume * 0.7).toInt()
        
        if (currentVolume < targetVolume) {
            audioManager.setStreamVolume(
                AudioManager.STREAM_MUSIC,
                targetVolume,
                0
            )
        }
        
        // Deliver alert
        tts.speak(alertText, TextToSpeech.QUEUE_FLUSH, null, "fraud_alert")
    }
    
    private fun buildAlertMessage(
        explanation: String,
        riskScore: Float,
        language: String
    ): String {
        val prefix = when (language) {
            "hi" -> "दादाजी, सावधान रहें। "
            else -> "Be careful. "
        }
        
        val advice = when {
            riskScore >= 90 -> when (language) {
                "hi" -> "यह बहुत खतरनाक है। कृपया कॉल न उठाएं।"
                else -> "This is very dangerous. Please do not answer."
            }
            riskScore >= 70 -> when (language) {
                "hi" -> "यह संदिग्ध लग रहा है। सावधानी बरतें।"
                else -> "This looks suspicious. Be cautious."
            }
            else -> ""
        }
        
        return "$prefix$explanation. $advice"
    }
}
```


### Link Sandbox

The Link Sandbox provides pre-click URL analysis using a headless WebView to detect phishing sites and fake UPI forms.

```kotlin
class LinkSandbox(private val context: Context) {
    
    fun analyzeLinkSafely(url: String): LinkAnalysisResult {
        val startTime = System.currentTimeMillis()
        var riskScore = 0f
        val findings = mutableListOf<String>()
        
        // Phase 1: Static URL analysis
        riskScore += analyzeURLPattern(url, findings)
        
        // Phase 2: Dynamic page analysis (if URL passes basic checks)
        if (riskScore < 80) {
            riskScore += analyzeDOMContent(url, findings)
        }
        
        val latency = System.currentTimeMillis() - startTime
        
        return LinkAnalysisResult(
            url = url,
            riskScore = riskScore,
            findings = findings,
            latencyMs = latency
        )
    }
    
    private fun analyzeURLPattern(url: String, findings: MutableList<String>): Float {
        var score = 0f
        
        // Typosquatting detection
        val suspiciousDomains = listOf("paytm", "googlepay", "phonepe", "sbi", "hdfc")
        val domain = extractDomain(url)
        suspiciousDomains.forEach { legitimate ->
            if (domain.contains(legitimate) && domain != legitimate) {
                score += 30f
                findings.add("Typosquatting: $domain mimics $legitimate")
            }
        }
        
        // IP address instead of domain
        if (domain.matches(Regex("\\d+\\.\\d+\\.\\d+\\.\\d+"))) {
            score += 25f
            findings.add("Uses IP address instead of domain name")
        }
        
        // Suspicious TLDs
        val suspiciousTLDs = listOf(".tk", ".ml", ".ga", ".cf", ".gq")
        if (suspiciousTLDs.any { url.contains(it) }) {
            score += 20f
            findings.add("Suspicious top-level domain")
        }
        
        // Excessive subdomains
        val subdomainCount = domain.split(".").size
        if (subdomainCount > 4) {
            score += 15f
            findings.add("Excessive subdomains")
        }
        
        return score.coerceIn(0f, 100f)
    }
    
    private fun analyzeDOMContent(url: String, findings: MutableList<String>): Float {
        var score = 0f
        
        val webView = WebView(context)
        webView.settings.javaScriptEnabled = true
        
        val latch = CountDownLatch(1)
        var pageContent = ""
        
        webView.webViewClient = object : WebViewClient() {
            override fun onPageFinished(view: WebView?, url: String?) {
                view?.evaluateJavascript(
                    "(function() { return document.body.innerHTML; })();"
                ) { html ->
                    pageContent = html
                    latch.countDown()
                }
            }
        }
        
        webView.loadUrl(url)
        
        // Wait max 3 seconds for page load
        latch.await(3, TimeUnit.SECONDS)
        
        // Analyze page content
        if (pageContent.contains("upi", ignoreCase = true) && 
            pageContent.contains("input", ignoreCase = true)) {
            score += 25f
            findings.add("Contains UPI input fields")
        }
        
        if (pageContent.contains("otp", ignoreCase = true)) {
            score += 20f
            findings.add("Requests OTP input")
        }
        
        // Check for obfuscated JavaScript
        if (pageContent.contains("eval(") || pageContent.contains("atob(")) {
            score += 20f
            findings.add("Contains obfuscated JavaScript")
        }
        
        return score.coerceIn(0f, 100f)
    }
    
    private fun extractDomain(url: String): String {
        return try {
            val uri = URI(url)
            uri.host ?: url
        } catch (e: Exception) {
            url
        }
    }
}
```


## Data Models

### Core Data Structures

```kotlin
data class FraudEvent(
    val id: String = UUID.randomUUID().toString(),
    val type: EventType, // CALL, SMS, WHATSAPP, LINK
    val identifier: String, // Phone number or URL
    val content: String? = null, // Message text or null for calls
    val timestamp: Long = System.currentTimeMillis(),
    val language: String = "en"
)

enum class EventType {
    CALL, SMS, WHATSAPP, LINK
}

data class RiskAssessment(
    val finalScore: Float,
    val intentScore: Float,
    val patternScore: Float,
    val communityScore: Float,
    val anomalyScore: Float,
    val latencyMs: Long
)

data class BehavioralProfile(
    val userId: String,
    val regularContacts: Set<String>, // Hashed phone numbers
    val callHistory: Map<String, List<Long>>, // Hash -> timestamps
    val messageHistory: Map<String, List<Long>>,
    val lastUpdated: Long
) {
    fun isRegularContact(phoneNumber: String): Boolean {
        val hash = hashPhoneNumber(phoneNumber)
        return regularContacts.contains(hash)
    }
    
    fun getCallCountLast24Hours(phoneNumber: String): Int {
        val hash = hashPhoneNumber(phoneNumber)
        val oneDayAgo = System.currentTimeMillis() - (24 * 60 * 60 * 1000)
        return callHistory[hash]?.count { it > oneDayAgo } ?: 0
    }
    
    fun getDaysSinceLastContact(phoneNumber: String): Int {
        val hash = hashPhoneNumber(phoneNumber)
        val lastCall = callHistory[hash]?.maxOrNull() ?: return Int.MAX_VALUE
        val daysSince = (System.currentTimeMillis() - lastCall) / (24 * 60 * 60 * 1000)
        return daysSince.toInt()
    }
    
    fun hasAnyHistory(phoneNumber: String): Boolean {
        val hash = hashPhoneNumber(phoneNumber)
        return callHistory.containsKey(hash) || messageHistory.containsKey(hash)
    }
}

data class CommunityGraphEntry(
    val hash: String, // SHA-256 of phone number
    val reportCount: Int,
    val lastReported: Long,
    val reportedBy: Set<String> // User IDs (also hashed)
)

data class LinkAnalysisResult(
    val url: String,
    val riskScore: Float,
    val findings: List<String>,
    val latencyMs: Long
)
```


### SQLite Database Schema

```sql
-- Community Graph Cache
CREATE TABLE community_graph (
    hash TEXT PRIMARY KEY,
    report_count INTEGER NOT NULL DEFAULT 0,
    last_reported INTEGER NOT NULL,
    last_synced INTEGER
);

CREATE INDEX idx_report_count ON community_graph(report_count);

-- Behavioral Profile
CREATE TABLE behavioral_profile (
    user_id TEXT PRIMARY KEY,
    regular_contacts TEXT NOT NULL, -- JSON array of hashes
    last_updated INTEGER NOT NULL
);

CREATE TABLE call_history (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    contact_hash TEXT NOT NULL,
    timestamp INTEGER NOT NULL,
    duration INTEGER
);

CREATE INDEX idx_call_timestamp ON call_history(timestamp);
CREATE INDEX idx_call_contact ON call_history(contact_hash);

CREATE TABLE message_history (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    contact_hash TEXT NOT NULL,
    timestamp INTEGER NOT NULL,
    message_type TEXT NOT NULL -- SMS, WHATSAPP
);

CREATE INDEX idx_message_timestamp ON message_history(timestamp);
CREATE INDEX idx_message_contact ON message_history(contact_hash);

-- Fraud Event Log
CREATE TABLE fraud_events (
    id TEXT PRIMARY KEY,
    event_type TEXT NOT NULL,
    identifier_hash TEXT NOT NULL,
    risk_score REAL NOT NULL,
    intent_score REAL,
    pattern_score REAL,
    community_score REAL,
    anomaly_score REAL,
    timestamp INTEGER NOT NULL,
    user_action TEXT, -- ANSWERED, REJECTED, REPORTED, IGNORED
    reported_to_community INTEGER DEFAULT 0
);

CREATE INDEX idx_fraud_timestamp ON fraud_events(timestamp);
CREATE INDEX idx_fraud_risk_score ON fraud_events(risk_score);

-- Sync Queue (for offline operation)
CREATE TABLE sync_queue (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    operation TEXT NOT NULL, -- REPORT_FRAUD, SYNC_GRAPH
    payload TEXT NOT NULL, -- JSON
    created_at INTEGER NOT NULL,
    retry_count INTEGER DEFAULT 0
);

CREATE INDEX idx_sync_created ON sync_queue(created_at);
```


### AWS Backend Infrastructure

#### DynamoDB Table Schemas

**CommunityGraphTable:**
```json
{
  "TableName": "SaharaCommunityGraph",
  "KeySchema": [
    { "AttributeName": "hash_prefix", "KeyType": "HASH" },
    { "AttributeName": "hash_suffix", "KeyType": "RANGE" }
  ],
  "AttributeDefinitions": [
    { "AttributeName": "hash_prefix", "AttributeType": "S" },
    { "AttributeName": "hash_suffix", "AttributeType": "S" },
    { "AttributeName": "report_count", "AttributeType": "N" }
  ],
  "GlobalSecondaryIndexes": [
    {
      "IndexName": "ReportCountIndex",
      "KeySchema": [
        { "AttributeName": "report_count", "KeyType": "HASH" }
      ],
      "Projection": { "ProjectionType": "ALL" }
    }
  ],
  "BillingMode": "PAY_PER_REQUEST",
  "StreamSpecification": {
    "StreamEnabled": true,
    "StreamViewType": "NEW_AND_OLD_IMAGES"
  }
}
```

**Item Structure:**
```json
{
  "hash_prefix": "a3f2", // First 4 chars of SHA-256
  "hash_suffix": "b8c9d1e2f3...", // Remaining chars
  "report_count": 12,
  "last_reported": 1704067200000,
  "reported_by_hashes": ["user_hash_1", "user_hash_2", ...],
  "first_reported": 1703462400000
}
```

**Partition Key Strategy:**
- Split SHA-256 hash into prefix (4 chars) and suffix
- Provides ~65,536 partitions (16^4) for even distribution
- Prevents hot partitions as fraud numbers distribute randomly

**UserProfileTable:**
```json
{
  "TableName": "SaharaUserProfiles",
  "KeySchema": [
    { "AttributeName": "user_id", "KeyType": "HASH" }
  ],
  "AttributeDefinitions": [
    { "AttributeName": "user_id", "AttributeType": "S" }
  ],
  "BillingMode": "PAY_PER_REQUEST"
}
```

**Item Structure:**
```json
{
  "user_id": "hashed_device_id",
  "preferred_language": "hi",
  "family_contacts": ["hashed_contact_1", "hashed_contact_2"],
  "created_at": 1703462400000,
  "last_active": 1704067200000,
  "reports_submitted": 5
}
```


#### Lambda Functions

**SyncCommunityGraphHandler:**
```python
import json
import boto3
from datetime import datetime

dynamodb = boto3.resource('dynamodb')
table = dynamodb.Table('SaharaCommunityGraph')

def lambda_handler(event, context):
    """
    Syncs community graph updates from mobile devices
    """
    body = json.loads(event['body'])
    updates = body.get('updates', [])
    
    for update in updates:
        hash_value = update['hash']
        hash_prefix = hash_value[:4]
        hash_suffix = hash_value[4:]
        user_hash = update['user_hash']
        
        # Atomic increment of report count
        response = table.update_item(
            Key={
                'hash_prefix': hash_prefix,
                'hash_suffix': hash_suffix
            },
            UpdateExpression="""
                SET report_count = if_not_exists(report_count, :zero) + :inc,
                    last_reported = :timestamp,
                    reported_by_hashes = list_append(
                        if_not_exists(reported_by_hashes, :empty_list),
                        :user
                    )
            """,
            ExpressionAttributeValues={
                ':zero': 0,
                ':inc': 1,
                ':timestamp': int(datetime.now().timestamp() * 1000),
                ':empty_list': [],
                ':user': [user_hash]
            },
            ReturnValues='UPDATED_NEW'
        )
    
    return {
        'statusCode': 200,
        'body': json.dumps({
            'synced': len(updates),
            'timestamp': int(datetime.now().timestamp() * 1000)
        })
    }
```

**QueryHashHandler:**
```python
import json
import boto3

dynamodb = boto3.resource('dynamodb')
table = dynamodb.Table('SaharaCommunityGraph')

def lambda_handler(event, context):
    """
    Queries report count for given hashes
    """
    body = json.loads(event['body'])
    hashes = body.get('hashes', [])
    
    results = []
    for hash_value in hashes:
        hash_prefix = hash_value[:4]
        hash_suffix = hash_value[4:]
        
        response = table.get_item(
            Key={
                'hash_prefix': hash_prefix,
                'hash_suffix': hash_suffix
            }
        )
        
        item = response.get('Item', {})
        results.append({
            'hash': hash_value,
            'report_count': item.get('report_count', 0),
            'last_reported': item.get('last_reported', 0)
        })
    
    return {
        'statusCode': 200,
        'body': json.dumps({'results': results})
    }
```


**SaharaLiteIVRHandler:**
```python
import json
import boto3
from boto3.dynamodb.conditions import Key

dynamodb = boto3.resource('dynamodb')
community_table = dynamodb.Table('SaharaCommunityGraph')
polly = boto3.client('polly')

def lambda_handler(event, context):
    """
    Handles IVR interactions for Sahara Lite (feature phone users)
    """
    # Parse IVR input
    dtmf_input = event.get('dtmf_input', '')
    action = event.get('action', 'query')
    language = event.get('language', 'hi')
    
    if action == 'query':
        # User wants to check if a number is fraudulent
        phone_number = dtmf_input
        hash_value = hash_phone_number(phone_number)
        hash_prefix = hash_value[:4]
        hash_suffix = hash_value[4:]
        
        response = community_table.get_item(
            Key={
                'hash_prefix': hash_prefix,
                'hash_suffix': hash_suffix
            }
        )
        
        item = response.get('Item', {})
        report_count = item.get('report_count', 0)
        
        # Generate voice response
        if report_count >= 5:
            message = get_localized_message('high_risk', language, report_count)
        elif report_count >= 1:
            message = get_localized_message('medium_risk', language, report_count)
        else:
            message = get_localized_message('no_reports', language)
        
        # Convert to speech using Polly
        speech_response = polly.synthesize_speech(
            Text=message,
            OutputFormat='mp3',
            VoiceId=get_voice_for_language(language),
            Engine='neural'
        )
        
        return {
            'statusCode': 200,
            'body': json.dumps({
                'message': message,
                'audio_url': upload_to_s3(speech_response['AudioStream']),
                'report_count': report_count
            })
        }
    
    elif action == 'report':
        # User wants to report a fraudulent number
        phone_number = dtmf_input
        hash_value = hash_phone_number(phone_number)
        hash_prefix = hash_value[:4]
        hash_suffix = hash_value[4:]
        user_hash = event.get('caller_id_hash', 'anonymous')
        
        # Same update logic as SyncCommunityGraphHandler
        community_table.update_item(
            Key={
                'hash_prefix': hash_prefix,
                'hash_suffix': hash_suffix
            },
            UpdateExpression="""
                SET report_count = if_not_exists(report_count, :zero) + :inc,
                    last_reported = :timestamp
            """,
            ExpressionAttributeValues={
                ':zero': 0,
                ':inc': 1,
                ':timestamp': int(datetime.now().timestamp() * 1000)
            }
        )
        
        message = get_localized_message('report_success', language)
        
        return {
            'statusCode': 200,
            'body': json.dumps({'message': message})
        }

def hash_phone_number(phone_number):
    import hashlib
    normalized = ''.join(filter(str.isdigit, phone_number))
    return hashlib.sha256(normalized.encode()).hexdigest()

def get_voice_for_language(language):
    voices = {
        'hi': 'Aditi',
        'en': 'Raveena',
        'ta': 'Aditi',
        'te': 'Aditi'
    }
    return voices.get(language, 'Aditi')
```


#### API Gateway Configuration

```yaml
openapi: 3.0.0
info:
  title: Sahara Fraud Protection API
  version: 1.0.0

paths:
  /sync-community-graph:
    post:
      summary: Sync community graph updates from mobile devices
      security:
        - BearerAuth: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                updates:
                  type: array
                  items:
                    type: object
                    properties:
                      hash:
                        type: string
                      user_hash:
                        type: string
      responses:
        '200':
          description: Successfully synced
          
  /query-hash:
    post:
      summary: Query report counts for phone number hashes
      security:
        - BearerAuth: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                hashes:
                  type: array
                  items:
                    type: string
      responses:
        '200':
          description: Query results
          content:
            application/json:
              schema:
                type: object
                properties:
                  results:
                    type: array
                    items:
                      type: object
                      properties:
                        hash:
                          type: string
                        report_count:
                          type: integer
                        last_reported:
                          type: integer

  /ivr-handler:
    post:
      summary: Handle Sahara Lite IVR interactions
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                dtmf_input:
                  type: string
                action:
                  type: string
                  enum: [query, report]
                language:
                  type: string
                caller_id_hash:
                  type: string
      responses:
        '200':
          description: IVR response

components:
  securitySchemes:
    BearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT
```


#### CloudWatch Monitoring and Alarms

```yaml
Metrics:
  - Lambda Invocations:
      - SyncCommunityGraphHandler invocation count
      - QueryHashHandler invocation count
      - SaharaLiteIVRHandler invocation count
  
  - Lambda Errors:
      - Error rate per function
      - Throttling events
      - Duration metrics
  
  - DynamoDB Metrics:
      - Read/Write capacity units consumed
      - Throttled requests
      - System errors
  
  - API Gateway Metrics:
      - Request count
      - 4xx/5xx error rates
      - Latency (p50, p95, p99)

Alarms:
  - HighErrorRate:
      Metric: Lambda Errors
      Threshold: > 1% of invocations
      Action: SNS notification to admin
  
  - HighLatency:
      Metric: API Gateway Latency p95
      Threshold: > 500ms
      Action: SNS notification
  
  - DynamoDBThrottling:
      Metric: Throttled requests
      Threshold: > 10 per minute
      Action: Auto-scale capacity + SNS notification
  
  - AnomalousTraffic:
      Metric: GuardDuty findings
      Threshold: High severity finding
      Action: SNS notification + Lambda to block IP
```

#### Auto-Scaling Configuration

```python
# DynamoDB Auto-Scaling
auto_scaling_config = {
    'MinCapacity': 5,
    'MaxCapacity': 1000,
    'TargetValue': 70.0,  # Target 70% utilization
    'ScaleInCooldown': 60,
    'ScaleOutCooldown': 30
}

# Lambda Concurrency
lambda_config = {
    'ReservedConcurrentExecutions': 100,  # Initial
    'ProvisionedConcurrency': 10  # Keep 10 warm
}
```


### Security Architecture

#### Data Privacy Strategy

**Zero Plain-Text Storage:**
```kotlin
// All phone numbers are hashed before storage or transmission
fun processPhoneNumber(phoneNumber: String): ProcessedNumber {
    val normalized = phoneNumber.replace(Regex("[^0-9]"), "")
    val hash = MessageDigest.getInstance("SHA-256")
        .digest(normalized.toByteArray())
        .joinToString("") { "%02x".format(it) }
    
    // Original number is NEVER stored or logged
    return ProcessedNumber(
        hash = hash,
        // No plain text field
    )
}
```

**Encryption Layers:**
1. **In Transit:** TLS 1.3 for all API calls
2. **At Rest (AWS):** DynamoDB encryption with AWS KMS
3. **At Rest (Mobile):** SQLCipher for local database
4. **In Memory:** Sensitive data cleared after use

**Authentication Flow:**
```kotlin
class AuthenticationManager {
    fun generateDeviceToken(): String {
        // Generate unique device ID (hashed)
        val deviceId = Settings.Secure.getString(
            context.contentResolver,
            Settings.Secure.ANDROID_ID
        )
        val hashedDeviceId = hashString(deviceId)
        
        // Request JWT from AWS Cognito
        val token = cognitoClient.getToken(hashedDeviceId)
        
        // Token expires in 24 hours
        return token
    }
    
    fun attachAuthHeader(request: Request): Request {
        val token = tokenCache.getValidToken() ?: generateDeviceToken()
        return request.newBuilder()
            .addHeader("Authorization", "Bearer $token")
            .build()
    }
}
```

#### AWS Security Configuration

**IAM Policies:**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "dynamodb:GetItem",
        "dynamodb:PutItem",
        "dynamodb:UpdateItem",
        "dynamodb:Query"
      ],
      "Resource": "arn:aws:dynamodb:*:*:table/SaharaCommunityGraph",
      "Condition": {
        "StringEquals": {
          "dynamodb:LeadingKeys": ["${cognito-identity.amazonaws.com:sub}"]
        }
      }
    }
  ]
}
```

**GuardDuty Integration:**
- Monitor for unusual API access patterns
- Detect compromised credentials
- Alert on data exfiltration attempts
- Automatic IP blocking for malicious actors


### Scalability Model

#### Growth Stages

**Stage 1: Hackathon Demo (10-100 users)**
- Single AWS region (ap-south-1 Mumbai)
- DynamoDB on-demand capacity
- Lambda with default concurrency
- Estimated cost: $5-10/month

**Stage 2: Early Adoption (100-10,000 users)**
- DynamoDB auto-scaling enabled
- Lambda reserved concurrency: 100
- CloudFront CDN for model distribution
- Estimated cost: $50-100/month

**Stage 3: Growth Phase (10,000-100,000 users)**
- Multi-AZ deployment
- DynamoDB global tables (read replicas)
- Lambda provisioned concurrency: 50
- ElastiCache for hot hash lookups
- Estimated cost: $500-1,000/month

**Stage 4: Scale (100,000-1,000,000 users)**
- Multi-region deployment
- DynamoDB global tables (active-active)
- Lambda@Edge for regional processing
- S3 + CloudFront for model distribution
- Estimated cost: $5,000-10,000/month

#### Performance Projections

| Users | Daily Events | DynamoDB RCU | DynamoDB WCU | Lambda Invocations | Monthly Cost |
|-------|--------------|--------------|--------------|-------------------|--------------|
| 100 | 1,000 | 5 | 2 | 1,000 | $5 |
| 1,000 | 10,000 | 50 | 20 | 10,000 | $25 |
| 10,000 | 100,000 | 500 | 200 | 100,000 | $150 |
| 100,000 | 1,000,000 | 5,000 | 2,000 | 1,000,000 | $1,500 |
| 1,000,000 | 10,000,000 | 50,000 | 20,000 | 10,000,000 | $15,000 |


### Failure Handling

#### On-Device Failure Scenarios

**TF Lite Model Crash:**
```kotlin
class RobustDetectionEngine {
    fun analyzeEvent(event: FraudEvent): RiskAssessment {
        return try {
            // Attempt ML inference
            val intentScore = tfLiteEngine.predict(event.content)
            calculateFullRiskScore(event, intentScore)
        } catch (e: Exception) {
            Log.e("Sahara", "TF Lite inference failed", e)
            // Fallback to regex-only detection
            calculateFallbackRiskScore(event)
        }
    }
    
    private fun calculateFallbackRiskScore(event: FraudEvent): RiskAssessment {
        // Use only pattern matching and community scores
        val patternScore = calculatePatternMatchScore(event.content, event.identifier)
        val communityScore = calculateCommunityScore(event.identifier)
        val anomalyScore = calculateAnomalyScore(event.identifier, event.timestamp)
        
        val finalScore = (0.50f * patternScore) + 
                        (0.35f * communityScore) + 
                        (0.15f * anomalyScore)
        
        return RiskAssessment(
            finalScore = finalScore,
            intentScore = 0f, // ML unavailable
            patternScore = patternScore,
            communityScore = communityScore,
            anomalyScore = anomalyScore,
            latencyMs = 0
        )
    }
}
```

**Network Unavailable:**
```kotlin
class OfflineFirstSyncManager {
    fun syncCommunityGraph() {
        if (!isNetworkAvailable()) {
            Log.i("Sahara", "Network unavailable, queuing sync")
            return
        }
        
        val pendingUpdates = syncQueue.getPendingUpdates()
        if (pendingUpdates.isEmpty()) return
        
        try {
            val response = apiClient.syncCommunityGraph(pendingUpdates)
            if (response.isSuccessful) {
                syncQueue.clearSynced(pendingUpdates)
            }
        } catch (e: IOException) {
            Log.w("Sahara", "Sync failed, will retry", e)
            // Updates remain in queue for next attempt
        }
    }
    
    // Retry with exponential backoff
    fun scheduleRetry(attempt: Int) {
        val delayMs = min(300000, 1000 * (2.0.pow(attempt))).toLong()
        workManager.enqueueUniqueWork(
            "sync_retry",
            ExistingWorkPolicy.REPLACE,
            OneTimeWorkRequestBuilder<SyncWorker>()
                .setInitialDelay(delayMs, TimeUnit.MILLISECONDS)
                .build()
        )
    }
}
```


#### AWS Backend Failure Scenarios

**Lambda Timeout:**
```python
def lambda_handler(event, context):
    # Set timeout buffer
    timeout_buffer = 5000  # 5 seconds
    deadline = context.get_remaining_time_in_millis() - timeout_buffer
    
    updates = json.loads(event['body']).get('updates', [])
    processed = []
    
    for update in updates:
        if context.get_remaining_time_in_millis() < timeout_buffer:
            # Approaching timeout, return partial success
            return {
                'statusCode': 206,  # Partial Content
                'body': json.dumps({
                    'processed': len(processed),
                    'remaining': len(updates) - len(processed),
                    'message': 'Partial sync due to timeout'
                })
            }
        
        # Process update
        process_update(update)
        processed.append(update)
    
    return {
        'statusCode': 200,
        'body': json.dumps({'processed': len(processed)})
    }
```

**DynamoDB Throttling:**
```python
import time
from botocore.exceptions import ClientError

def update_with_retry(table, key, update_expression, max_retries=3):
    for attempt in range(max_retries):
        try:
            return table.update_item(
                Key=key,
                UpdateExpression=update_expression,
                ReturnValues='UPDATED_NEW'
            )
        except ClientError as e:
            if e.response['Error']['Code'] == 'ProvisionedThroughputExceededException':
                if attempt < max_retries - 1:
                    # Exponential backoff
                    time.sleep(0.1 * (2 ** attempt))
                    continue
                else:
                    raise
            else:
                raise
```

**AWS Region Outage:**
```kotlin
class MultiRegionAPIClient {
    private val regions = listOf(
        "https://api-ap-south-1.sahara.com",
        "https://api-ap-southeast-1.sahara.com"
    )
    
    fun syncWithFailover(updates: List<Update>): Response {
        for (region in regions) {
            try {
                val response = httpClient.post("$region/sync-community-graph") {
                    body = json.encodeToString(updates)
                }
                if (response.status.isSuccess()) {
                    return response
                }
            } catch (e: Exception) {
                Log.w("Sahara", "Region $region failed, trying next", e)
                continue
            }
        }
        throw AllRegionsFailedException()
    }
}
```


**False Positive Handling:**
```kotlin
class FalsePositiveFeedbackLoop {
    fun handleUserFeedback(
        fraudEvent: FraudEvent,
        riskAssessment: RiskAssessment,
        userAction: UserAction
    ) {
        when (userAction) {
            UserAction.MARKED_SAFE -> {
                // User indicated this was a false positive
                
                // 1. Add to local whitelist
                behavioralProfile.addTrustedContact(fraudEvent.identifier)
                
                // 2. Log for model retraining
                feedbackLogger.logFalsePositive(
                    event = fraudEvent,
                    assessment = riskAssessment
                )
                
                // 3. Reduce future scores for this contact
                localOverrides.setScoreMultiplier(
                    fraudEvent.identifier,
                    multiplier = 0.5f
                )
            }
            
            UserAction.CONFIRMED_FRAUD -> {
                // User confirmed this was actually fraud
                
                // 1. Report to community graph
                communityGraphCache.reportFraud(fraudEvent.identifier)
                
                // 2. Queue AWS sync
                syncQueue.enqueue(SyncOperation.REPORT_FRAUD, fraudEvent)
                
                // 3. Log for model improvement
                feedbackLogger.logTruePositive(
                    event = fraudEvent,
                    assessment = riskAssessment
                )
            }
        }
    }
}
```

## Error Handling

### Error Categories and Responses

**Category 1: Critical Errors (System Cannot Function)**
- TF Lite model file corrupted or missing
- SQLite database corruption
- Android permissions revoked

**Response:**
- Display user-friendly error message
- Offer to reinstall/repair
- Fall back to regex-only detection if possible
- Log error to CloudWatch for monitoring

**Category 2: Degraded Performance (System Functions with Limitations)**
- Network unavailable
- AWS backend timeout
- TF Lite inference slow (>1s)

**Response:**
- Continue with offline/fallback mode
- Queue operations for retry
- Display offline indicator to user
- Maintain core fraud detection capability

**Category 3: Non-Critical Errors (Minor Feature Impact)**
- Voice TTS unavailable
- Family SMS notification failed
- Community graph sync delayed

**Response:**
- Log error silently
- Retry in background
- Provide visual fallback (notification instead of voice)
- Do not interrupt user experience


## Correctness Properties

A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.

### Detection and Scoring Properties

Property 1: Call analysis latency bound
*For any* incoming call event, the Detection_Engine should complete analysis and produce a Risk_Score within 2 seconds of receiving the caller number.
**Validates: Requirements 1.1, 15.1**

Property 2: SMS analysis latency bound
*For any* SMS message, the Detection_Engine should complete text processing and risk assessment within 1 second of message receipt.
**Validates: Requirements 2.1, 15.2**

Property 3: Link analysis latency bound
*For any* URL detected in a message, the Link_Sandbox should complete loading and DOM scanning within 3 seconds.
**Validates: Requirements 3.1, 15.3**

Property 4: Risk score calculation latency
*For any* fraud event with all component scores available, the final Risk_Score calculation should complete within 500 milliseconds.
**Validates: Requirements 4.2, 15.4**

Property 5: Pattern matching triggers high risk scores
*For any* phone number or message text matching known scam patterns (bank impersonation, OTP urgency, suspicious prefixes), the resulting Risk_Score should be at least 70.
**Validates: Requirements 1.2, 2.3**

Property 6: High risk scores trigger voice alerts
*For any* fraud event with Risk_Score exceeding 70, the Voice_Assistant should be triggered to deliver an audio alert.
**Validates: Requirements 1.3, 6.1**

Property 7: Odd hour calls increase anomaly score
*For any* incoming call between 10 PM and 6 AM, the Anomaly_Score should be increased by at least 15 points compared to the same call during normal hours.
**Validates: Requirements 1.4**

Property 8: Known contacts reduce risk scores
*For any* fraud event where the identifier (phone number or sender) exists in the Behavioral_Profile as a regular contact, the final Risk_Score should be reduced by 30 points.
**Validates: Requirements 1.7, 9.3**


Property 9: Community reports determine community score
*For any* phone number hash with 5 or more community reports, the Community_Score should be set to 80 or higher.
**Validates: Requirements 1.5, 7.5**

Property 10: Risk score weighting formula correctness
*For any* fraud event, the final Risk_Score should equal (0.40 × Intent_Score) + (0.30 × Pattern_Match_Score) + (0.20 × Community_Score) + (0.10 × Anomaly_Score), with all component scores normalized to [0, 100].
**Validates: Requirements 4.1, 4.3, 4.4, 4.5, 4.6**

Property 11: Risk scores are persisted with events
*For any* fraud event that has been analyzed, querying the fraud_events table should return the stored Risk_Score and all component scores.
**Validates: Requirements 4.7**

### Link Protection Properties

Property 12: UPI link extraction and analysis
*For any* message containing a UPI payment link (matching pattern "upi://pay"), the Link_Sandbox should extract the URL and perform analysis before the message is fully displayed.
**Validates: Requirements 2.2**

Property 13: Phishing pattern detection in URLs
*For any* URL containing phishing indicators (typosquatting of known domains, IP addresses instead of domains, suspicious TLDs like .tk/.ml/.ga), the Pattern_Match_Score should be at least 80.
**Validates: Requirements 3.3**

Property 14: Invalid UPI handle detection
*For any* UPI payment request with a handle that does not match standard bank formats (not ending in @paytm, @oksbi, @okaxis, @okicici, etc.), the Detection_Engine should flag it as suspicious with increased risk score.
**Validates: Requirements 3.4**

Property 15: JavaScript obfuscation detection
*For any* webpage loaded in Link_Sandbox that contains eval() or atob() JavaScript functions, the Risk_Score should be increased by at least 25 points.
**Validates: Requirements 3.5**

Property 16: Fake UPI field detection
*For any* webpage loaded in Link_Sandbox that contains both "upi" and "input" keywords in the DOM, the Link_Sandbox should flag it as containing fake UPI input fields.
**Validates: Requirements 3.2**

Property 17: Link community scoring
*For any* URL hash with 3 or more community reports, the Community_Score should be set to 90 or higher.
**Validates: Requirements 3.6**


### Explainability Properties

Property 18: Explanation generation latency
*For any* fraud event with Risk_Score exceeding 70, the Explainability_Layer should generate a human-readable explanation within 1 second.
**Validates: Requirements 5.1**

Property 19: Community reports in explanations
*For any* fraud event where Community_Score contributes to the final Risk_Score, the generated explanation should include the number of users who reported the threat (e.g., "12 elders reported this number").
**Validates: Requirements 5.2**

Property 20: Bank scam pattern explanations
*For any* fraud event where Pattern_Match_Score indicates bank impersonation (score >= 70 with bank keywords), the explanation should contain the phrase "matches bank scam pattern" or its localized equivalent.
**Validates: Requirements 5.3**

Property 21: OTP request explanations
*For any* fraud event where Intent_Score detects OTP requests (score >= 75 with OTP keywords), the explanation should contain the phrase "caller asking for OTP" or its localized equivalent.
**Validates: Requirements 5.4**

Property 22: Odd hour explanations
*For any* fraud event where Anomaly_Score is high due to odd hour timing (call between 10 PM - 6 AM), the explanation should contain the phrase "odd hour calling" or its localized equivalent.
**Validates: Requirements 5.5**

Property 23: Multi-factor explanations
*For any* fraud event with multiple risk factors (e.g., high Community_Score AND high Pattern_Match_Score), the Explainability_Layer should combine all contributing factors into a single coherent explanation string.
**Validates: Requirements 5.7**

### Voice Assistant Properties

Property 24: Multilingual voice alert support
*For any* user with preferred language set to Hindi, Kannada, Tamil, Telugu, Marathi, or Bengali, the Voice_Assistant should deliver alerts using the correct Android TTS locale for that language.
**Validates: Requirements 6.3, 6.4, 2.7**

Property 25: OTP scam alert messaging
*For any* fraud event identified as an OTP scam (Intent_Score >= 75 with OTP keywords), the Voice_Assistant should deliver an alert containing "banks never ask for OTP, please do not share it" in the user's preferred language.
**Validates: Requirements 6.5**

Property 26: Alert volume enforcement
*For any* voice alert delivery, the system should ensure the audio stream volume is set to at least 70% of the device's maximum volume before speaking.
**Validates: Requirements 6.6**

Property 27: Visual notification accompaniment
*For any* voice alert delivered by the Voice_Assistant, a visual notification containing the same explanation text should be displayed simultaneously.
**Validates: Requirements 6.7**


### Privacy and Security Properties

Property 28: Phone number hashing (round-trip privacy)
*For any* phone number processed by the system, the number should be converted to a SHA-256 hash, and no plain-text version of the number should exist in local storage, logs, or transmitted data.
**Validates: Requirements 7.1, 7.2, 11.4, 14.3**

Property 29: Community graph report counting
*For any* Hash_Value in the Community_Graph, when a new report is added, the report_count should increment by exactly 1.
**Validates: Requirements 7.3**

Property 30: Community graph query performance
*For any* phone number query to the Community_Graph, the system should hash the number, perform the SQLite lookup, and return the report count within 200 milliseconds.
**Validates: Requirements 7.4, 15.6**

Property 31: Network-available sync timing
*For any* Community_Graph update when network connectivity is available, the Hash_Value should be synced to AWS DynamoDB within 10 seconds.
**Validates: Requirements 7.6**

Property 32: Offline queue and sync
*For any* Community_Graph update when network is unavailable, the update should be queued in the local sync_queue table, and when connectivity is restored, all queued updates should be synced to AWS.
**Validates: Requirements 7.7**

Property 33: TLS encryption for AWS communication
*For any* API request to AWS backend, the connection should use TLS 1.3 encryption.
**Validates: Requirements 14.1**

Property 34: Authentication token expiration
*For any* API request to AWS, the request should include a Bearer token with expiration time set to 24 hours from issuance.
**Validates: Requirements 14.4**

Property 35: SQLCipher database encryption
*For any* SQLite database created by the application, SQLCipher encryption should be enabled with a device-specific key.
**Validates: Requirements 14.5**

Property 36: Minimal permission requests
*For any* installation of the application, the system should request only the following Android permissions: READ_PHONE_STATE, READ_SMS, RECEIVE_SMS, READ_CALL_LOG, BIND_NOTIFICATION_LISTENER_SERVICE, INTERNET.
**Validates: Requirements 14.6**

Property 37: Root detection warning
*For any* device detected as rooted, the system should display a security warning but continue functioning normally.
**Validates: Requirements 14.7**


### Reporting and Escalation Properties

Property 38: Cybercrime portal call initiation
*For any* confirmed fraud event where the user selects the report option, the system should initiate a phone call intent to 1930 within 2 seconds.
**Validates: Requirements 8.2**

Property 39: Family alert SMS delivery
*For any* fraud report where family alert is enabled, the system should create SMS intents for all configured family contacts within 5 seconds.
**Validates: Requirements 8.4**

Property 40: Report adds to community graph
*For any* fraud event that is reported by a user, the system should add the hashed identifier to the Community_Graph with incremented report count.
**Validates: Requirements 8.7**

### Behavioral Profile Properties

Property 41: Initial profile building
*For any* fresh installation of the app, the Detection_Engine should build a Behavioral_Profile by analyzing call and message history from the device.
**Validates: Requirements 9.1**

Property 42: Regular contact threshold
*For any* phone number that appears in call logs more than 10 times, the Detection_Engine should add its hash to the Behavioral_Profile's regular_contacts set.
**Validates: Requirements 9.2**

Property 43: Call frequency spike detection
*For any* phone number where call frequency increases by 300% or more within a 24-hour window compared to historical average, the Anomaly_Score should be increased by at least 25 points.
**Validates: Requirements 9.4**

Property 44: Dormant contact reactivation detection
*For any* phone number that was previously a regular contact but has not communicated in 90+ days and suddenly calls, the Anomaly_Score should be increased by at least 15 points.
**Validates: Requirements 9.5**

Property 45: Behavioral pattern deviation detection
*For any* contact that suddenly exhibits unusual behavior (e.g., starts sending links when they never did before), the Detection_Engine should flag the behavior as anomalous and increase the Anomaly_Score.
**Validates: Requirements 9.6**

Property 46: Behavioral profile update latency
*For any* update to the Behavioral_Profile, the changes should be persisted to the local SQLite database within 1 second.
**Validates: Requirements 9.7**


### On-Device Processing and Performance Properties

Property 47: On-device privacy preservation
*For any* fraud event analyzed, all processing (ML inference, pattern matching, risk scoring) should occur entirely on-device without transmitting raw phone numbers, message content, or user data to AWS.
**Validates: Requirements 11.1**

Property 48: TF Lite inference performance
*For any* text input to the TF_Lite_Model on a device with 2GB RAM, inference should complete within 500 milliseconds.
**Validates: Requirements 11.2**

Property 49: Offline fraud detection capability
*For any* fraud event when network connectivity is unavailable, the Detection_Engine should continue to analyze and score the event using local TF Lite model and cached Community_Graph data.
**Validates: Requirements 11.3**

Property 50: Idle memory consumption
*For any* measurement of app memory usage when the app is idle (no active fraud detection), RAM consumption should be less than 50MB.
**Validates: Requirements 11.7**

Property 51: Voice alert playback latency
*For any* fraud event with Risk_Score > 70, audio playback by the Voice_Assistant should begin within 1 second of the Risk_Score calculation completing.
**Validates: Requirements 15.5**

### NLP and Multilingual Properties

Property 52: Code-mixed language processing
*For any* message text containing code-mixed language (e.g., Hindi-English), the TF_Lite_Model should process both languages and produce a valid Intent_Score.
**Validates: Requirements 13.3**

Property 53: Model download over WiFi only
*For any* TF Lite model update, the download should only occur when the device is connected to WiFi, not mobile data.
**Validates: Requirements 13.4**

Property 54: Text preprocessing normalization
*For any* text input to the TF_Lite_Model, the preprocessing step should normalize Unicode characters and remove special symbols before tokenization.
**Validates: Requirements 13.5**

Property 55: Intent score bounds
*For any* inference output from the TF_Lite_Model, the Intent_Score should be a value between 0 and 100 (inclusive).
**Validates: Requirements 13.6**

Property 56: Unsupported language fallback
*For any* message text in a language not supported by the TF_Lite_Model, the Detection_Engine should fall back to using only Pattern_Match_Score (regex-based detection) without attempting ML inference.
**Validates: Requirements 13.7**

### IVR System Properties

Property 57: IVR interaction logging
*For any* completed IVR session in Sahara Lite, the system should log the interaction details (caller, action, result) to AWS CloudWatch.
**Validates: Requirements 10.6**


## Testing Strategy

### Dual Testing Approach

The Sahara system requires both unit testing and property-based testing to ensure comprehensive correctness validation. These approaches are complementary:

- **Unit tests** validate specific examples, edge cases, and error conditions
- **Property tests** validate universal properties across all inputs through randomization

Together, they provide comprehensive coverage where unit tests catch concrete bugs and property tests verify general correctness across the input space.

### Property-Based Testing

**Framework Selection:**
- **Android/Kotlin:** Use [Kotest Property Testing](https://kotest.io/docs/proptest/property-based-testing.html) or [junit-quickcheck](https://github.com/pholser/junit-quickcheck)
- **Python (AWS Lambda):** Use [Hypothesis](https://hypothesis.readthedocs.io/)

**Configuration:**
- Each property test MUST run minimum 100 iterations due to randomization
- Each property test MUST include a comment tag referencing the design property
- Tag format: `// Feature: sahara-fraud-protection, Property N: [property description]`

**Property Test Coverage:**

Each of the 57 correctness properties listed above should have a corresponding property-based test. Examples:

```kotlin
// Feature: sahara-fraud-protection, Property 1: Call analysis latency bound
@Property
fun `call analysis completes within 2 seconds for any phone number`(
    @ForAll phoneNumber: String
) {
    val startTime = System.currentTimeMillis()
    val result = detectionEngine.analyzeIncomingCall(phoneNumber)
    val latency = System.currentTimeMillis() - startTime
    
    assertThat(latency).isLessThan(2000)
    assertThat(result.riskScore).isBetween(0f, 100f)
}

// Feature: sahara-fraud-protection, Property 10: Risk score weighting formula correctness
@Property
fun `risk score follows weighting formula for any component scores`(
    @ForAll @InRange(min = "0", max = "100") intentScore: Float,
    @ForAll @InRange(min = "0", max = "100") patternScore: Float,
    @ForAll @InRange(min = "0", max = "100") communityScore: Float,
    @ForAll @InRange(min = "0", max = "100") anomalyScore: Float
) {
    val expected = (0.40f * intentScore) + 
                   (0.30f * patternScore) + 
                   (0.20f * communityScore) + 
                   (0.10f * anomalyScore)
    
    val assessment = riskScoringEngine.calculateFromComponents(
        intentScore, patternScore, communityScore, anomalyScore
    )
    
    assertThat(assessment.finalScore).isCloseTo(expected, within(0.01f))
}

// Feature: sahara-fraud-protection, Property 28: Phone number hashing (round-trip privacy)
@Property
fun `phone numbers are hashed and never stored in plain text`(
    @ForAll phoneNumber: String
) {
    val hash = hashPhoneNumber(phoneNumber)
    
    // Verify hash is SHA-256 (64 hex characters)
    assertThat(hash).hasSize(64)
    assertThat(hash).matches("[0-9a-f]{64}")
    
    // Verify no plain text in database
    val dbContent = database.rawQuery("SELECT * FROM community_graph", null)
    while (dbContent.moveToNext()) {
        val storedValue = dbContent.getString(0)
        assertThat(storedValue).doesNotContain(phoneNumber)
    }
}
```


### Unit Testing

Unit tests complement property tests by focusing on specific scenarios, edge cases, and integration points.

**Unit Test Focus Areas:**

1. **Specific Examples:**
   - Test known scam phone numbers produce high risk scores
   - Test legitimate bank messages are not flagged
   - Test specific UPI handles (valid vs invalid)

2. **Edge Cases:**
   - Empty phone numbers
   - Malformed URLs
   - Unicode edge cases in text processing
   - Null or missing message content
   - Database connection failures

3. **Integration Points:**
   - Android service lifecycle (PhoneStateListener, NotificationListener)
   - TTS initialization and fallback
   - SQLite transaction handling
   - Network connectivity changes

4. **Error Conditions:**
   - TF Lite model file missing
   - Database corruption recovery
   - AWS API timeout handling
   - Permission denial scenarios

**Example Unit Tests:**

```kotlin
@Test
fun `empty phone number returns zero risk score`() {
    val result = detectionEngine.analyzeIncomingCall("")
    assertThat(result.riskScore).isEqualTo(0f)
}

@Test
fun `known scam prefix +91-9876 produces high risk score`() {
    val result = detectionEngine.analyzeIncomingCall("+91-9876543210")
    assertThat(result.riskScore).isGreaterThan(70f)
}

@Test
fun `TF Lite model failure falls back to regex detection`() {
    // Simulate model crash
    whenever(tfLiteEngine.predict(any())).thenThrow(RuntimeException())
    
    val result = detectionEngine.analyzeEvent(fraudEvent)
    
    // Should still produce a risk score using regex only
    assertThat(result.finalScore).isGreaterThan(0f)
    assertThat(result.intentScore).isEqualTo(0f) // ML unavailable
}

@Test
fun `offline mode queues community graph updates`() {
    // Simulate no network
    whenever(networkManager.isConnected()).thenReturn(false)
    
    communityGraphCache.reportFraud("test_hash")
    
    // Verify queued in sync_queue table
    val queuedItems = database.query("sync_queue")
    assertThat(queuedItems.count).isEqualTo(1)
}
```

### Integration Testing

**Android Integration Tests:**
- Test PhoneStateListener receives call events
- Test NotificationListenerService captures WhatsApp notifications
- Test SMSBroadcastReceiver intercepts SMS
- Test TTS voice output on real device
- Test SQLite database operations
- Test permission request flows

**AWS Integration Tests:**
- Test Lambda function invocations
- Test DynamoDB read/write operations
- Test API Gateway routing
- Test CloudWatch logging
- Test authentication token validation

### Performance Testing

**Latency Benchmarks:**
- Call analysis: < 2 seconds (Property 1)
- SMS analysis: < 1 second (Property 2)
- Link analysis: < 3 seconds (Property 3)
- Risk calculation: < 500ms (Property 4)
- Voice alert: < 1 second (Property 51)

**Load Testing:**
- Simulate 100 concurrent fraud events
- Measure memory usage under load
- Test database query performance with 100k+ entries
- Test AWS Lambda cold start times

**Device Testing:**
- Test on low-end devices (2GB RAM)
- Test on various Android versions (8.0+)
- Test battery consumption over 24 hours
- Test storage usage growth over time

### Security Testing

**Privacy Validation:**
- Verify no plain-text phone numbers in logs
- Verify no PII transmitted to AWS
- Verify database encryption enabled
- Verify TLS 1.3 for all API calls

**Penetration Testing:**
- Test for SQL injection in database queries
- Test for XSS in WebView sandbox
- Test authentication token security
- Test for data leakage in error messages

### Acceptance Testing

**User Scenario Tests:**
1. Install app → Grant permissions → Receive scam call → Verify alert
2. Receive SMS with UPI link → Verify link analysis → Verify warning
3. Report fraud → Verify community graph update → Verify AWS sync
4. Offline mode → Receive fraud event → Verify detection works → Go online → Verify sync
5. Change language preference → Receive alert → Verify correct language

**Success Criteria:**
- 85% fraud detection rate on test dataset
- < 5% false positive rate
- 90% user comprehension of explanations
- All 57 correctness properties pass
- All critical unit tests pass
- Performance benchmarks met on target devices
