# OGAYS – Firestore veri modeli taslağı

## `users/{uid}`
- `displayName`: string
- `role`: `security | admin | staff`
- `active`: boolean
- `phone`: string (yalnızca gerekli ise; erişimi kısıtlı)
- `createdAt`: timestamp

## `incidents/{incidentId}`
- `type`: `red_code | fire | earthquake | medical | suspicious`
- `status`: `active | resolved | cancelled | drill`
- `area`: genel alan etiketi
- `description`: kısa, hassas kişisel veri içermeyen açıklama
- `createdBy`: uid
- `createdAt`: server timestamp
- `resolvedBy`: uid veya null
- `resolvedAt`: timestamp veya null
- `isDrill`: boolean

## `incidents/{incidentId}/acknowledgements/{uid}`
- `status`: `received`
- `acknowledgedAt`: server timestamp
- `clientPlatform`: `android | ios | web`

## `incidents/{incidentId}/delivery_status/{uid}`
- `pushRequestedAt`: timestamp
- `pushProviderResult`: sağlayıcı sonucu
- `smsRequestedAt`: timestamp veya null
- `smsProviderResult`: sağlayıcı sonucu
- Not: teslimat durumu personel teyidi değildir.

## `audit_logs/{logId}`
- `actorUid`: uid
- `action`: string
- `incidentId`: string
- `createdAt`: server timestamp
- `metadata`: asgari ve kişisel veri içermeyen alanlar

## Kritik sunucu kuralları
1. İstemci doğrudan alarmı `resolved` yapamamalı; Cloud Function rol ve yetki kontrolü yapmalı.
2. Alarm oluşturma işlemi yalnızca `security` veya `admin` rolüne açık olmalı.
3. Kullanıcı yalnızca kendi acknowledgement kaydını oluşturabilmeli.
4. Kullanıcı rolünü istemci tarafından değiştirememeli.
5. Bildirim gönderimi ve audit kaydı sunucu tarafında yapılmalı.
6. Deneme alarmı `isDrill=true` ile ayrılmalı ve gerçek alarm kanallarına karışmamalı.
