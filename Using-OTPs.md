# 🔐 Using OTPs

OTPs are temporary keys that allow secure playback of your videos.

## 🎯 Generate Playback OTP
```php
$otp = VdoCipher::getOtp('video_id', [
    'userId' => 'user_123',
]);
```

## 💧 Add Watermarks
```php
$otp = VdoCipher::getOtp('video_id', [
    'watermarks' => [
        [
            'type' => 'rtext',
            'text' => 'Your Watermark',
            'alpha' => '0.4',
            'color' => '0x00FF00',
        ]
    ],
]);
```

## 🚫 Disable Watermarks
```php
$otp = VdoCipher::getOtp('video_id', ['watermarks' => false]);
```