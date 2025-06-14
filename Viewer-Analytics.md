# 📈 Viewer-Based Analytics

Track how each user interacts with your videos by linking the OTP to a `userId`.

## 🧑‍💻 Basic Usage

```php
$otp = VdoCipher::getVideoAnalytics('video_id', 'user_123');
```

⏱️ Optional TTL
```php
$otp = VdoCipher::getVideoAnalytics('video_id', 'user_123', 600); // TTL 10 mins
```

> The user ID must be a string (max 36 chars) and only contain alphanumeric characters, dashes (-) or underscores (_).

### 🚨 Use Case:
- Detect password sharing
- Understand user engagement
- Trace piracy attempts