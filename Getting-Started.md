# 🚀 Getting Started

Welcome to `laravel-vdocipher`! This package helps you integrate the VdoCipher video platform into your Laravel application quickly and easily.

## 📦 Installation

```bash
composer require elfarmawy/vdocipher
```

📁 Publish the Config File
```
php artisan vendor:publish --provider="ElFarmawy\VdoCipher\Providers\VdoCipherServiceProvider" --tag=config
```

⚙️ Configure .env
```
VDOCIPHER_API_KEY=your-api-key
VDOCIPHER_BASE_URL=https://dev.vdocipher.com/api # OPTIONAL
VDOCIPHER_OTP_TTL=300
```

> You can also customize watermarks inside config/vdocipher.php.

---

## ✅ Ready to Go!

Start using the VdoCipher facade to call methods like:
```php
$otp = VdoCipher::getOtp('video_id');
```