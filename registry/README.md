# Azhar Domains Registry — رجسٹری

ہماری اپنی مستقل فری ڈومین سروس۔ کسی کے محتاج نہیں، بالکل فری۔

**Apply / درخواست:** https://masoodazhar.is-a.dev/azhar-domains/

## How it works / طریقہ
1. نام تلاش کریں، دستیابی اصل DNS سے چیک ہوتی ہے۔
2. فارم بھریں، ایک کلک پر درخواست یہاں GitHub issue بن کر جمع ہوتی ہے۔
3. منظوری کے بعد آپ کی فائل `registry/domains/<name>.json` میں شامل ہوتی ہے۔
4. کنیکٹ وزرڈ سے GitHub Pages / Vercel / Netlify / Firebase آسانی سے جوڑیں۔

## Rules / اصول
- ایک نام، ایک مالک۔ پہلے آنے والے کو پہلے۔
- نام 3–30 حروف، صرف انگریزی حروف، نمبر اور `-`۔
- غیر قانونی یا دھوکے والی سائٹ کا نام رد/ختم ہو سکتا ہے۔
- ہمیشہ فری، کوئی تجدید فیس نہیں۔

## Registry file format
```json
{
  "domain": "madrasa.kohatsoft.eu.org",
  "name": "madrasa",
  "base": "kohatsoft.eu.org",
  "owner": "Owner Name",
  "email": "owner@example.com",
  "host": "github",
  "site": "username.github.io",
  "purpose": "Madrasa website",
  "status": "approved",
  "record": { "type": "CNAME", "name": "madrasa", "value": "username.github.io" }
}
```

Azhar Technologies — بالکل فری، مستقل، سب کے لیے۔
