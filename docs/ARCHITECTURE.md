# البنية التقنية — Digital Real Estate Platform

## المعمارية العامة

تطبيق Laravel 13 أحادي المستودع بخمسة لوحات Filament 5 + واجهة سوق عامة + REST API. عزل البيانات بين المكاتب يتم عبر `BelongsToOrganization` global scope على كل الموديلات التشغيلية.

```
┌─────────────────────────────────────────────────────────┐
│  Public Market (/)        Filament Panels                │
│  بحث/فلاتر/عروض/معاينات     /admin  /agency  /owner      │
│  حفظ بحث/تقييم مكاتب         /tenant /vendor             │
└──────────┬──────────────────────┬───────────────────────┘
           │                      │
     ┌─────▼─────┐          ┌─────▼──────┐
     │ Services  │          │ Eloquent   │
     │ PdfRenderer│         │ Models +   │
     │ AvmService │         │ Scopes     │
     │ SmsNotifier│         └─────┬──────┘
     │ Gateways   │               │
     └─────┬─────┘          ┌─────▼──────┐
           │                │ MariaDB    │
     ┌─────▼─────┐          │ (25+       │
     │ mPDF /    │          │ migrations)│
     │ Moyasar / │          └────────────┘
     │ S3 / SMTP │
     └───────────┘
```

## المكدس

| الطبقة | التقنية |
|--------|---------|
| Backend | Laravel 13.46 · PHP 8.4 |
| Admin UI | Filament 5.12 (Livewire 3) — 5 panel providers |
| DB | MariaDB/MySQL — 30+ migrations |
| PDF | mPDF 8.3 (خط xbriyaz مدمج للعربية) |
| Excel | maatwebsite/excel 4 + PhpSpreadsheet (csv+xlsx) |
| PDF parse | smalot/pdfparser 2 |
| QR | endroid/qr-code 6 (GD) |
| API | Laravel Sanctum 4 |
| S3 | league/flysystem-aws-s3-v3 |
| Queue/Mail | sync/ database — MAIL_MAILER=log محلياً |

## البوابات والصلاحيات

- `User::canAccessPanel()` يوجّه كل دور للوحته: `super_admin/support/arbitrator` → admin، `agency_manager/agent/accountant/maintenance_coordinator` → agency، `owner`/`tenant`/`vendor` → بواباتهم.
- **صلاحيات دقيقة داخل المكتب**: عمود `users.permissions` (JSON) + `User::hasAgencyPermission($key)` — 7 مفاتيح (`contracts, invoices, payments, ledger, reports, settings, import`). الافتراضيات حسب الدور (manager=الكل، accountant=المالية+التقارير) والمنح الصريحة في permissions تتجاوزها — تُدار من `/admin` Users.
- `BelongsToOrganization` يضيف `organization_id` تلقائياً عند الإنشاء ويقيّد الاستعلامات — يعزل بيانات كل مكتب.

## التدفقات المالية

```
Contract (payment_schedule) ──RentInvoiceGenerator──▶ Invoice (INV-YYYY-NNNNN)
        │                                                    │
        │                                          status: issued→paid/overdue
        │                                                    │
Payment (RCP-YYYY-NNNNN) ◀── سند قبض يدوي / Moyasar callback / دفعة مجمعة
        │
        └── created hook → invoice.paid_amount += amount → refreshStatus()
```

- `platform:scan-financials` (يومي 06:00): تعليم المتأخرات + إشعار DB + بريد `InvoiceDueReminder` + SMS للمتأخرين.
- `platform:match-saved-searches` (يومي 07:00): إشعار أصحاب البحث المحفوظ.
- `platform:backup-db` (يومي 05:00): mysqldump → `storage/app/backups` (احتفاظ 14) → S3 إن وُجدت بيانات.
- `platform:extract-document-text`: استخراج نص PDF/نصوص/صور OCR إلى `documents.ocr_text`.

## المستندات والطباعة

- `PrintController` يخدم 4 مسارات auth: `print/invoices|receipts|statements` + `print/reports/collections` — مع فحص IDOR (المالك/المستأجر يرى مستنداته فقط).
- `?pdf=1` على نفس المسار يولّد PDF عبر `PdfRenderer` + قوالب `resources/views/pdf/*` (جداول خالصة — mPDF لا يدعم flex).
- `ZatcaQr` يبني TLV (tags 1–5) base64 → PNG data-URI مضمّن في الفاتورة.

## السوق العام

- `ListingSearch` service يوحّد منطق الفلاتر — يخدم `MarketController@index` و`MatchSavedSearches` و`GET /api/listings`.
- العروض `Offer` والمعاينات `Visit` تُنشأ من صفحة الإعلان بلا حساب (org_id من الإعلان).
- `Review` polymorphic على Organization — الزوار يقيّمون بـ `reviewer_name`، المسجلون بـ `reviewer_id`؛ `/admin` يعتدل النشر.

## API

```
POST /api/auth/login        → {email,password} → {token, user}
GET  /api/listings          → فلاتر q/purpose/city/min_price/max_price + pagination
GET  /api/listings/{id}     → تفاصيل + صور + غرف
GET  /api/user              → auth:sanctum
POST /api/auth/logout       → auth:sanctum
```

## التكاملات القابلة للتفعيل

| الخدمة | الوضع | ملف الإعداد |
|--------|-------|-------------|
| Moyasar | `PaymentGateway` interface + MoyasarGateway كامل + callback `/payments/moyasar/callback` | `config/payments.php` |
| SMS | `SmsNotifier` webhook عام + تطبيع أرقام | `config/sms.php` |
| OCR | tesseract عبر `Process` (ara+eng) | `config/ocr.php` |
| زاتكا | Phase-1 TLV QR على PDF — Phase-2 تتطلب شهادات CRS | `app/Services/ZatcaQr.php` |
| AVM | محرك محلي (متوسط سعر المتر × المساحة) + `estimateViaAi()` جاهز | `config/avm.php` |
| S3 | رفع تلقائي بعد النسخ المحلي | `config/filesystems.php` |

## بنية المجلدات

```
app/
  Console/Commands/     4 أوامر مجدولة (scan-financials, match-saved-searches, backup-db, extract-document-text)
  Enums/                13 enum عربي (HasLabel+HasColor)
  Filament/
    Agency/             Resources + Pages (settings, aging, import) + Widgets + RelationManagers
    Admin|Owner|Tenant|Vendor/   الموارد لكل بوابة
    Forms/Components/   MapPicker (Leaflet)
    Pages/Auth/         Login مخصص بأزرار البوابات
    Resources/          موارد لوحة الإدارة (تتشاركها كل اللوحات عبر discover)
  Http/Controllers/     Market, Print, Export, Payment, Registration, Api/*
  Mail/                 InvoiceIssued, InvoiceDueReminder
  Models/Concerns/      Auditable, BelongsToOrganization
  Services/             PdfRenderer, AvmService, ListingSearch, DocumentTextExtractor,
                        SmsNotifier, ZatcaQr, Payments/{GatewayManager,ManualGateway,MoyasarGateway}
  Exports/              InvoicesExport, PaymentsExport
resources/views/
  filament/…            تخصيص مكونات Filament
  market/               السوق العام (index/show/login/register)
  pdf/                  قوالب mPDF (invoice/receipt/statement/collections-report)
  print/                قوالب طباعة المتصفح
  emails/               قوالب البريد
routes/
  web.php               السوق + طباعة + تصدير + دفع + تسجيل
  api.php               Sanctum API
  console.php           الجدولة اليومية
```

## الاختبارات والنشر

- `php artisan test` — 12 اختباراً (سوق، طباعة، صلاحيات، استيراد)
- `vendor/bin/pint --dirty` — تنسيق PSR-12
- متطلبات `.env` للإنتاج: `DB_*`, `MAIL_*`, `APP_URL`، واختيارياً مفاتيح التكاملات أعلاه
