# 🌐 Import Videos from URL

Upload videos directly from public HTTP/FTP links without file uploads.

## 🔗 Example

```php
$response = VdoCipher::importVideoFromUrl(
    'https://example.com/video.mp4',
    'root', // Folder ID (optional)
    'My Video Title' // Title (optional)
);
```

✅ Response Example

```json
{
  "id": "4b02d06e...",
  "title": "My Video Title",
  "description": "",
  "status": "Queued",
  "upload_time": 174992141,
  "length": "0",
  "public": "2",
  "stream_type": "vod",
  "poster": "URL_Here"
}
```

# 📌 Notes
- Make sure the URL is publicly accessible.
- Folder ID root saves to top-level.