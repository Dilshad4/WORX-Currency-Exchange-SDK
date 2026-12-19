# حزمة تطوير WORX لصرف العملات

حزمة تطوير TypeScript احترافية لواجهة برمجة تطبيقات WORX v1 لصرف العملات. احصل على أسعار صرف العملات في الوقت الفعلي مع ميزات شاملة تشمل التخزين المؤقت الذكي والتحويل دون اتصال والدعم متعدد اللغات.

[![npm version](https://badge.fury.io/js/worx-currency-sdk.svg)](https://www.npmjs.com/package/worx-currency-sdk)
[![TypeScript](https://img.shields.io/badge/TypeScript-Ready-blue.svg)](https://www.typescriptlang.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

**🌍 الدعم متعدد اللغات**: [English](https://github.com/Dilshad4/WORX-Currency-Exchange-SDK/blob/main/README.md) | [کوردی](https://github.com/Dilshad4/WORX-Currency-Exchange-SDK/blob/main/README-ku.md)

## المميزات

- 🚀 **دعم كامل لـ TypeScript** - تعريفات أنواع كاملة و IntelliSense
- 💰 **أسعار صرف في الوقت الفعلي** - أكثر من 17 عملة مدعومة منها الدينار العراقي والدولار الأمريكي واليورو والجنيه الإسترليني
- 👀 **قوائم مراقبة العملات** - راقب عملات محددة مع تتبع شخصي
- 📊 **البيانات التاريخية والتحليلات** - اتجاهات الأسعار والتغيرات والتحليلات الشاملة
- 🔄 **إعادة المحاولة التلقائية** - منطق إعادة المحاولة المدمج مع التأخير التدريجي
- 🚦 **حد معدل ذكي** - التعامل التلقائي مع حدود المعدل مع الوعي بالاشتراك
- 🎯 **إدارة الاشتراكات** - دعم خطط مجانية وبرو وتجارية وبلاتينية ومخصصة
- 🔐 **مصادقة آمنة** - مصادقة رمز Bearer مع معالجة الأخطاء
- 📱 **متعدد المنصات** - يعمل بسلاسة في Node.js والمتصفحات الحديثة
- 💾 **تخزين مؤقت ذكي** - تخزين مؤقت ذكي مع TTL قابل للتكوين لتحسين حصص API
- 🔄 **استطلاع في الوقت الفعلي** - استطلاع تلقائي مع فترات مدارة واستعادة الأخطاء
- 💱 **تحويل دون اتصال** - حول العملات باستخدام الأسعار المخزنة مؤقتاً بدون استدعاءات API
- 🌍 **دعم متعدد اللغات** - أسماء العملات ورسائل الخطأ بالإنجليزية والكردية والعربية
- ⚡ **محسن الأداء** - حجم حزمة أدنى مع دعم tree-shaking
- 🛡️ **مقاومة الأخطاء** - معالجة شاملة للأخطاء مع رموز خطأ مفصلة

## التثبيت

```bash
npm install worx-currency-sdk
```

```bash
yarn add worx-currency-sdk
```

```bash
pnpm add worx-currency-sdk
```

## البدء السريع

```typescript
import WorxClient from 'worx-currency-sdk';

// تهيئة العميل
const client = new WorxClient({
  apiToken: 'your-api-token-here'
});

// الحصول على جميع أسعار الصرف المتاحة
const rates = await client.getRates();
console.log(rates);

// الحصول على عملة محددة مع التاريخ
const eurData = await client.getCurrency('EUR');
console.log(eurData.currency.price, eurData.currency.trend);

// إضافة عملة إلى قائمة المراقبة
await client.addWatchedCurrency('GBP');

// الحصول على العملات المراقبة
const watched = await client.getWatchedCurrencies();
console.log(watched);
```

## العملات المدعومة

- **USD** - الدولار الأمريكي
- **EUR** - اليورو
- **GBP** - الجنيه البريطاني
- **TRY** - الليرة التركية
- **IRR** - الريال الإيراني
- **NOK** - الكرونة النرويجية
- **SEK** - الكرونة السويدية
- **JOD** - الدينار الأردني
- **SAR** - الريال السعودي
- **AED** - الدرهم الإماراتي
- **CAD** - الدولار الكندي
- **AUD** - الدولار الأسترالي
- **CHF** - الفرنك السويسري
- **DKK** - الكرونة الدنماركية
- **QAR** - الريال القطري
- **KWD** - الدينار الكويتي
- **IQD** - الدينار العراقي

## كيف تُكتب الأسعار

- **EUR، GBP، CHF، KWD، CAD، AUD**: دولارات مقابل وحدة واحدة (`1.0685` تعني 1 يورو = 1.0685 دولار)
- **NOK، SEK، DKK**: دولارات مقابل 10 وحدات
- **البقية**: وحدات مقابل دولار واحد (`1685` تعني 1 دولار = 1685 دينار)

`convert()` تراعي ذلك تلقائياً.

## مرجع API

### تكوين العميل

```typescript
const client = new WorxClient({
  apiToken: 'your-token',        // مطلوب: رمز API الخاص بك
  timeout: 30000,                // اختياري: مهلة الطلب بالميلي ثانية (افتراضي: 30000)
  retries: 3,                    // اختياري: عدد المحاولات (افتراضي: 3)
  retryDelay: 1000              // اختياري: التأخير بين المحاولات بالميلي ثانية (افتراضي: 1000)
});
```

### الطرق الرئيسية

#### `getRates(options?: RequestOptions)`

احصل على جميع أسعار الصرف بناءً على تفضيلات المراقبة الخاصة بالمستخدم.

```typescript
const rates = await client.getRates();

// بنية الاستجابة
interface RatesResponse {
  rates: Array<{
    currency: string;
    name: string;
    flag: string;
    price: number;
    sell: number;
    purchase: number;
    usd: number;
    lastUpdated: string;
    isWatched: boolean;
    watchedAt?: string;
    watchId?: string;
  }>;
  pagination: {
    total: number;
    count: number;
  };
  filters: {
    isWatchingMode: boolean;
    watchedCount: number;
    description: string;
  };
}
```

#### `getCurrency(currency: SupportedCurrency, options?: RequestOptions)`

احصل على معلومات مفصلة لعملة محددة بما في ذلك التاريخ والتحليلات.

```typescript
const eurData = await client.getCurrency('EUR');

// الاستجابة تشمل:
// - currency: معلومات العملة المفصلة مع السعر والاتجاه والتغيرات
// - history: مصفوفة من النقاط السعرية التاريخية
// - analytics: أعلى وأدنى ومتوسط الأسعار وعدد نقاط البيانات
```

#### `getWatchedCurrencies(options?: RequestOptions)`

احصل على العملات المراقبة الخاصة بالمستخدم مع أسعارها الحالية.

```typescript
const watched = await client.getWatchedCurrencies();

// الاستجابة تشمل:
// - watchedCurrencies: مصفوفة من كائنات العملة المراقبة
// - summary: العدد الإجمالي والحد الأقصى المسموح والمساحات المتبقية
// - filters: إحصائيات حول توفر بيانات الأسعار
```

#### `addWatchedCurrency(currency: SupportedCurrency, options?: RequestOptions)`

أضف عملة إلى قائمة المراقبة الخاصة بك.

```typescript
const result = await client.addWatchedCurrency('GBP');

// الاستجابة تشمل:
// - watchedCurrency: كائن العملة المراقبة الجديد
// - summary: إحصائيات قائمة المراقبة المحدثة
// - message: رسالة نجاح
```

#### `removeWatchedCurrency(currency: SupportedCurrency, options?: RequestOptions)`

أزل عملة من قائمة المراقبة الخاصة بك.

```typescript
const result = await client.removeWatchedCurrency('GBP');

// الاستجابة تشمل:
// - removed: معلومات حول العملة المحذوفة
// - summary: إحصائيات قائمة المراقبة المحدثة
// - message: رسالة نجاح
```

#### `getCurrencies(options?: RequestOptions)`

احصل على جميع العملات المتاحة مع البيانات الوصفية وحالة التوفر.

```typescript
const currencies = await client.getCurrencies();

// الاستجابة تشمل:
// - currencies: كائن مع مصفوفات مراقبة ومتاحة وغير متاحة
// - summary: إحصائيات عامة
// - metadata: العملة الأساسية والعملات المدعومة ووقت آخر تحديث
```

#### `getGoldPrices(options?: RequestOptions)`

احصل على أحدث أسعار الذهب والفضة. **للخطط المدفوعة فقط**: في الخطة المجانية يتم رمي `WorxError` بالرمز `PLAN_UPGRADE_REQUIRED`.

```typescript
const { gold, silver } = await client.getGoldPrices();

gold.ounceUsd;                                          // الأونصة العالمية، دولار
gold.mithqalIqd.find((item) => item.karat === 21)?.price; // مثقال عيار 21 (5 غرامات)، دينار
gold.bar995KgUsd.sell;                                  // سبيكة 1 كغ، دولار
silver.gramIqd;                                         // غرام واحد، دينار
```

#### `getAccountInfo(options?: RequestOptions)`

احصل على معلومات الحساب بما في ذلك حدود المعدل وتفاصيل الاشتراك.

```typescript
const account = await client.getAccountInfo();

// الاستجابة تشمل:
// - user: معرف المستخدم
// - remainingRequests: طلبات API اليومية المتبقية
// - rateLimitRemaining: طلبات الدقيقة المتبقية
// - timestamp: الطابع الزمني الحالي
```

#### `isCurrencySupported(currency: string)`

تحقق مما إذا كان رمز العملة مدعوماً من قبل API.

```typescript
const isSupported = await client.isCurrencySupported('EUR'); // true
const isNotSupported = await client.isCurrencySupported('XYZ'); // false
```

## الأدوات المساعدة

تتضمن حزمة التطوير دوال مساعدة مفيدة:

```typescript
import { 
  validateCurrencyCode, 
  formatCurrency, 
  calculatePercentageChange,
  getCurrencySymbol,
  getSupportedCurrencies,
  roundCurrencyValue
} from 'worx-currency-sdk';

// التحقق من صحة رموز العملات
const isValid = validateCurrencyCode('EUR'); // true

// تنسيق قيم العملات برموز صحيحة
const formatted = formatCurrency(1234.5678, 'USD'); // $1234.5678
const formatted2 = formatCurrency(1500, 'IQD'); // 1500.0000 ع.د

// حساب التغيرات المئوية
const change = calculatePercentageChange(105, 100); // 5

// الحصول على رموز العملات
const symbol = getCurrencySymbol('EUR'); // €
const symbolArabic = getCurrencySymbol('SAR'); // ﷼

// الحصول على جميع العملات المدعومة
const currencies = getSupportedCurrencies(); // ['USD', 'EUR', 'GBP', ...]

// تقريب القيم بدقة محددة للعملة
const rounded = roundCurrencyValue(1234.56789, 'USD'); // 1234.5679 (4 منازل عشرية)
const roundedIQD = roundCurrencyValue(1234.56789, 'IQD'); // 1235 (بدون منازل عشرية)
```

## معالجة الأخطاء

توفر حزمة التطوير معلومات خطأ مفصلة:

```typescript
import { WorxError } from 'worx-currency-sdk';

try {
  const rates = await client.getRates();
} catch (error) {
  if (error instanceof WorxError) {
    console.log('رمز الخطأ:', error.code);
    console.log('رمز الحالة:', error.statusCode);
    console.log('الرسالة:', error.message);
    console.log('التفاصيل:', error.details);
    
    // معلومات تحديد المعدل
    if (error.code === 'RATE_LIMIT_EXCEEDED') {
      console.log('إعادة المحاولة بعد:', error.retryAfter, 'ثانية');
      console.log('المتبقي:', error.rateLimitRemaining);
    }
  }
}
```

## رموز الخطأ

- `UNAUTHORIZED` - رمز API غير صالح
- `RATE_LIMIT_EXCEEDED` - تم تجاوز حد المعدل، تحقق من retryAfter
- `SUBSCRIPTION_LIMIT_EXCEEDED` - تم الوصول لحد الاشتراك اليومي
- `PLAN_UPGRADE_REQUIRED` - الخطة الحالية لا تشمل هذه البيانات (أسعار الذهب في الخطة المجانية)
- `VALIDATION_ERROR` - معاملات إدخال غير صالحة
- `CURRENCY_NOT_FOUND` - العملة غير متاحة
- `WATCH_LIMIT_EXCEEDED` - تم الوصول للحد الأقصى من العملات المراقبة
- `WATCH_NOT_FOUND` - العملة المراقبة غير موجودة
- `ACCESS_DENIED` - الوصول للعملة مرفوض (ليست في قائمة المراقبة)
- `TIMEOUT_ERROR` - انتهت مهلة الطلب
- `NETWORK_ERROR` - مشكلة في الاتصال بالشبكة
- `INTERNAL_SERVER_ERROR` - خطأ في الخادم

## تحديد المعدل

تتعامل حزمة التطوير تلقائياً مع حدود المعدل:

- **الخطة المجانية**: 24 استدعاء API يومياً (طلب واحد في الساعة)
- **الخطة البرو**: 1500 استدعاء API يومياً (حوالي 62 في الساعة)
- **الخطة التجارية**: 4000 استدعاء API يومياً (حوالي 166 في الساعة)
- **الخطة البلاتينية**: 8640 استدعاء API يومياً (6 في الدقيقة، 360 في الساعة)

معلومات حد المعدل متاحة في رؤوس الاستجابة وتفاصيل الخطأ. ستعيد حزمة التطوير تلقائياً المحاولة عند تجاوز حدود المعدل مع استراتيجيات التأخير المناسبة.

## خطط الاشتراك

### الخطة المجانية - مجاناً
- **استدعاءات API**: 24 يومياً (واحد في الساعة)
- **Webhooks**: غير متاحة
- **الدعم**: دعم البريد الإلكتروني
- **مثالية لـ**: الاختبار والمشاريع الشخصية الصغيرة

### الخطة البرو - 4.95$/شهر
- **استدعاءات API**: 1500 يومياً
- **Webhooks**: غير متاحة
- **الدعم**: دعم البريد الإلكتروني
- **مثالية لـ**: المشاريع الصغيرة والمتوسطة

### الخطة التجارية - 9.95$/شهر
- **استدعاءات API**: 4000 يومياً
- **Webhooks**: نقطة webhook واحدة
- **الدعم**: دعم البريد الإلكتروني والدردشة المباشرة
- **مثالية لـ**: الشركات النامية والتطبيقات الإنتاجية

### الخطة البلاتينية - 24.95$/شهر
- **استدعاءات API**: 8640 يومياً (6 في الدقيقة)
- **Webhooks**: 5 نقاط webhook
- **الدعم**: دعم 24/7 بالبريد الإلكتروني والدردشة والهاتف
- **مثالية لـ**: التطبيقات المؤسسية والخدمات عالية الحجم

### الخطة المخصصة - اتصل للحصول على السعر
- **استدعاءات API**: مخصصة حسب احتياجاتك
- **Webhooks**: مخصصة حسب احتياجاتك
- **الدعم**: دعم الهاتف والبريد الإلكتروني والدردشة
- **تسعير مخصص**: مُفصل حسب متطلباتك
- **مثالية لـ**: المنظمات ذات الاحتياجات الخاصة

## الاستخدام المتقدم

### تكوين التخزين المؤقت الذكي

```typescript
// تكوين إعدادات التخزين المؤقت
const client = new WorxClient({
  apiToken: 'your-token',
  cache: {
    enabled: true,
    ttl: 300000  // 5 دقائق TTL للتخزين المؤقت
  }
});

// مسح التخزين المؤقت عند الحاجة
client.clearCache();

// التحقق من توفر البيانات المخزنة مؤقتاً
const rates = await client.getRates(); // يستخدم التخزين المؤقت إذا كان متاحاً
```

### الاستطلاع في الوقت الفعلي

```typescript
// بدء استطلاع تحديثات الأسعار
client.startPolling({
  interval: 60000,  // استطلاع كل دقيقة
  currencies: ['EUR', 'GBP', 'TRY'], // اختياري: عملات محددة
  onUpdate: (rates) => {
    console.log('أسعار جديدة مستلمة:', rates);
  },
  onError: (error) => {
    console.error('خطأ في الاستطلاع:', error.message);
  }
});

// إيقاف الاستطلاع
client.stopPolling();

// فحص حالة الاستطلاع
const isPolling = client.isPolling();
```

### تحويل العملات دون اتصال

```typescript
// تحويل العملات باستخدام الأسعار المخزنة مؤقتاً (بدون استدعاء API)
const convertedAmount = client.convert(100, 'USD', 'EUR');
if (convertedAmount !== null) {
  console.log(`100 USD = ${convertedAmount} EUR`);
} else {
  console.log('التحويل غير متاح - الأسعار غير مخزنة مؤقتاً');
}
```

### أسماء العملات متعددة اللغات

```typescript
// الحصول على أسماء العملات بلغات مختلفة
const eurName = client.getCurrencyName('EUR', 'en'); // "Euro"
const eurNameKu = client.getCurrencyName('EUR', 'ku'); // "یۆرۆ"
const eurNameAr = client.getCurrencyName('EUR', 'ar'); // "اليورو"

// الاستخدام في تطبيقك
const displayName = client.getCurrencyName('IQD', 'ar'); // "الدينار العراقي"
```

### خيارات الطلب المخصصة

```typescript
// إعدادات المهلة الزمنية وإعادة المحاولة المخصصة
const rates = await client.getRates({
  timeout: 10000,    // مهلة زمنية 10 ثوانٍ
  retries: 1,        // محاولة واحدة فقط
  retryDelay: 500    // تأخير 500ms بين المحاولات
});
```

### العمل مع البيانات التاريخية

```typescript
const eurData = await client.getCurrency('EUR');

// الوصول إلى الأسعار التاريخية
eurData.history.forEach(point => {
  console.log(`${point.timestamp}: ${point.price}`);
});

// استخدام التحليلات
console.log('أعلى سعر:', eurData.analytics.highestPrice);
console.log('أدنى سعر:', eurData.analytics.lowestPrice);
console.log('متوسط السعر:', eurData.analytics.averagePrice);
```

### مراقبة تغيرات العملات

```typescript
// إضافة العملات إلى قائمة المراقبة
await client.addWatchedCurrency('EUR');
await client.addWatchedCurrency('GBP');
await client.addWatchedCurrency('TRY');

// الحصول على الأسعار الحالية للعملات المراقبة فقط
const watchedRates = await client.getRates();
console.log('وضع المراقبة:', watchedRates.filters.isWatchingMode); // true

// مراقبة اتجاهات عملة محددة
const eur = await client.getCurrency('EUR');
console.log(`اتجاه EUR: ${eur.currency.trend}`); // 'up', 'down', or 'stable'
console.log(`تغيير السعر: ${eur.currency.changePercent}%`);
```

## دعم TypeScript

حزمة التطوير مكتوبة بـ TypeScript وتوفر تعريفات أنواع كاملة:

```typescript
import { 
  WorxClient, 
  RatesResponse, 
  CurrencyResponse,
  SupportedCurrency,
  WorxError 
} from 'worx-currency-sdk';

// جميع الاستجابات مكتوبة بالكامل
const client = new WorxClient({ apiToken: 'token' });
const rates: RatesResponse = await client.getRates();
const currency: CurrencyResponse = await client.getCurrency('EUR');
```

## دعم المتصفح

تعمل حزمة التطوير في المتصفحات الحديثة مع دعم fetch. للمتصفحات الأقدم، ضمّن polyfill للـ fetch:

```typescript
// للمتصفحات الأقدم
import WorxClient from 'worx-currency-sdk';

const client = new WorxClient({ apiToken: 'your-token' });
```

## نصائح الأداء

### تحسين استخدام API للخطط المجانية

```typescript
// استخدم التخزين المؤقت بفعالية لتقليل استدعاءات API
const client = new WorxClient({
  apiToken: 'your-free-plan-token',
  // ttl بالميلي ثانية
  cache: { enabled: true, ttl: 3600000 } // 60 دقيقة (3600000 ms) للخطط المجانية
});

// دمج العمليات عند الإمكان
const [rates, account] = await Promise.all([
  client.getRates(),
  client.getAccountInfo()
]);
```

### التطبيقات في الوقت الفعلي

```typescript
// استخدم الاستطلاع للوحات المباشرة
client.startPolling({
  interval: 120000, // دقيقتان للخطط المجانية
  currencies: ['USD', 'EUR', 'GBP'], // راقب عملات محددة
  onUpdate: (rates) => updateUI(rates)
});

// طبق نهج offline-first
const convertedAmount = client.convert(amount, 'USD', 'EUR');
if (convertedAmount === null) {
  // احتياطي لاستدعاء API في حالة فقدان التخزين المؤقت
  const eurData = await client.getCurrency('EUR');
  // استخدم السعر الطازج للتحويل
}
```

## أفضل الممارسات

1. **إدارة التخزين المؤقت**: فعّل التخزين المؤقت لتحسين استخدام الحصة، خاصة على الخطط المجانية
2. **معالجة الأخطاء**: تعامل دائماً مع `WorxError` لتجربة مستخدم مناسبة
3. **تحديد المعدل**: راقب `rateLimitRemaining` في الاستجابات لتجنب الوصول للحدود
4. **الدعم دون اتصال**: استخدم طريقة `convert()` للحسابات دون اتصال
5. **متعدد اللغات**: استخدم `getCurrencyName()` لعرض العملات المحلية
6. **تنظيف الموارد**: اتصل بـ `client.destroy()` عند الانتهاء لتنظيف فترات الاستطلاع

## الرخصة

هذا المشروع مرخص تحت رخصة MIT - راجع ملف [LICENSE](LICENSE) للتفاصيل.

## الدعم

- 📧 البريد الإلكتروني: worx@dilshad.net