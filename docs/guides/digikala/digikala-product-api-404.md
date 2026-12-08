# دیجی‌کالا: پیش‌نمایش محصول ۴۰۴ می‌دهد

تاریخ مشاهده: ۱۵ نوامبر ۲۰۲۶

محصول روی سایت دیجی‌کالا هست. مسیر خود پیوندیار هم هست. درخواست خروجی بک‌اند به API قدیمی دیجی‌کالا ۴۰۴ می‌گیرد و همان خطا به کلاینت برمی‌گردد. تا آدرس خواندن محصول عوض نشود، `POST /api/products/ingest/digikala` و publish برای همهٔ dkpها همین جواب را می‌دهند.

## علامت

`POST /api/products/ingest/digikala` با لینک محصول، `dkp-…`، یا فقط عدد dkp، در چند ثانیه این را برمی‌گرداند:

```json
{
  "success": false,
  "error": "Request failed with status code 404",
  "details": { "status": 404 }
}
```

`upload_media: true` و `false` هر دو همین است. این متن axios است، نه `Endpoint not found` خود پیوندیار. روت در OpenAPI هست و هندلر اجرا می‌شود؛ کلاینت HTTP داخل هندلر از بالادست ۴۰۴ گرفته.

نمونهٔ بازتولید:

- صفحه: `https://www.digikala.com/product/dkp-23095656/`
- عنوان روی سایت: مغز بادام کوهی الوک - ۱۸ گرم
- همان خطا برای dkp قدیمی `23094746` که قبلاً وارد شده بود هم دیده شد. پس محصول حذف نشده و محدود به یک لیست نیست.

publish (`POST /api/products/ingest/digikala/publish`) به همین خواندن محصول وابسته است و تا preview جواب بدهد محصولی ساخته نمی‌شود. اگر ایمپورت فروشنده هم هر محصول را با همین کلاینت می‌خواند، بعد از این تغییر باید دوباره تست شود.

## علت

API عمومی قبلی محصول دیگر جواب نمی‌دهد. از مرورگر، روی شبکهٔ ایران:

| درخواست | نتیجه |
|---|---|
| `GET https://api.digikala.com/v2/product/23095656/` | `404` و بدنهٔ `{"status":404}` |
| `GET https://api.digikala.com/v1/categories/` | همان `{"status":404}` |
| `GET https://api.digikala.com/product/v1/products/23095656/` | `200` |

صفحهٔ محصول دیجی‌کالا خودش مورد سوم را صدا می‌زند. مورد اول و مسیرهای قدیمی `v1` / `v2` حتی برای دسته و محصول نمونهٔ داک (`8500838`) هم `{"status":404}` می‌دهند. در ریپوی فرانت آدرس `api.digikala.com` نیست؛ این فراخوانی فقط سمت بک‌اند است.

## آدرس جدید

```
GET https://api.digikala.com/product/v1/products/{id}/
```

`{id}` بخش عددی `dkp-` است، بدون پیشوند. برای نمونه:

```
GET https://api.digikala.com/product/v1/products/23095656/
```

جواب ۲۰۰، حدود ۲۰ کیلوبایت، این شکل را دارد:

```json
{
  "status": 200,
  "data": {
    "product": {
      "id": 23095656,
      "title_fa": "مغز بادام کوهی الوک - 18 گرم",
      "status": "marketable",
      "images": {
        "main": { "url": "https://dkstatics-public.digikala.com/...", "webp_url": "..." },
        "list": [{ "url": "...", "webp_url": "..." }]
      },
      "category": { "id": 10356, "title_fa": "تخمه و مغز طعم‌دار محلی" },
      "brand": { "title_fa": "متفرقه" },
      "default_variant": {
        "id": 0,
        "price": {
          "selling_price": 380000,
          "rrp_price": 380000,
          "discount_percent": 0
        }
      },
      "variants": []
    }
  }
}
```

`default_variant.id` در نمونه واقعی عدد واریانت است؛ اینجا صفر گذاشته شده. `variants` برای این کالا یک عضو داشت.

فیلدهایی که مپر فعلی احتمالاً لازم دارد:

| مصرف | مسیر در جواب جدید |
|---|---|
| شناسه | `data.product.id` |
| عنوان | `data.product.title_fa` |
| عکس اصلی | `data.product.images.main.url` |
| بقیهٔ عکس‌ها | `data.product.images.list[].url` |
| دسته | `data.product.category.id` و `title_fa` |
| برند | `data.product.brand.title_fa` |
| واریانت پیش‌فرض | `data.product.default_variant.id` |
| قیمت | `data.product.default_variant.price.selling_price` و `rrp_price` |

`selling_price` در این نمونه `380000` است. واحد را با تبدیل فعلی مقایسه کنید؛ عوض شدن مسیر، واحد پول را عوض نمی‌کند. عکس‌ها URL کامل `dkstatics-public.digikala.com` هستند و query ریسایز `x-oss-process` دارند.

درخواست‌های جانبی همان صفحه، که برای ساخت محصول لازم نیستند:

- `GET /product/v1/products/{id}/digipay-credit/`
- `GET /v1/product/{id}/seller-vouchers/`
- `GET /v1/product/{id}/cpc/`

## کار بک‌اند

1. جایی که محصول دیجی‌کالا خوانده می‌شود را پیدا کنید (جستجو برای `v2/product` یا `api.digikala.com`).
2. خواندن محصول را به `GET /product/v1/products/{id}/` ببرید.
3. مپر عنوان، عکس، قیمت، دسته و واریانت را با مسیرهای جدول بالا میزان کنید.
4. خطای ۴۰۴ بالادست را از «محصول پیدا نشد» جدا کنید. امروز این بدنه یعنی مسیر API مرده است، نه dkp نامعتبر.

## تست قبول

1. `GET https://api.digikala.com/product/v1/products/23095656/` از سرور پیوندیار `200` بدهد و `data.product.title_fa` برابر «مغز بادام کوهی الوک - 18 گرم» باشد.
2. `POST /api/products/ingest/digikala` با همان URL، preview بدهد و دیگر `Request failed with status code 404` ندهد.
3. یک publish آزمایشی روی غرفهٔ تست، محصول را بسازد.
4. اگر ایمپورت فروشنده از همین کلاینت استفاده می‌کند، preview فروشنده را هم یک‌بار بعد از تغییر بزنید.
