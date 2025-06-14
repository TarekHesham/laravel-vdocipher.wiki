# ⚙️ Advanced Configuration

Customize and override settings dynamically in your app.

## 🔑 Change API Key

```php
VdoCipher::setApiKey('new-api-key');
```

🌐 Change Base URL

```php
VdoCipher::setBaseUrl('https://your-api.vdocipher.com');
```

💧 Override Watermarks

```php
VdoCipher::setWatermarks([
    [
        'type'  => 'rtext',
        'text'  => 'Dynamic Watermark',
        'alpha' => '0.6',
        'size'  => '20',
    ]
]);
```