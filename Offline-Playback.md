# 📥 Offline Playback

Allow encrypted offline video download with time-limited access.

## 🛠 Generate Offline OTP

```php
$otp = VdoCipher::getOfflineOtp('video_id');
```

⏳ Custom Rental Duration

```php
$otp = VdoCipher::getOfflineOtp('video_id', 7 * 24 * 3600); // 7 days
```

📦 With userId and Watermarks

```php
$otp = VdoCipher::getOfflineOtp('video_id', 1296000, [
    'userId' => 'user_123',
    'watermarks' => [
        ['type' => 'rtext', 'text' => 'User: user_123']
    ]
]);
```