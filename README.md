# منصة التجارة الإلكترونية

## نظرة عامة

منصة التجارة الإلكترونية هي نظام شامل مبني باستخدام Django و Django REST Framework، مصمم خصيصاً لدعم التطبيقات الجوالة والويب. يوفر النظام واجهات برمجة تطبيقات (APIs) قوية وقابلة للتوسع، مما يجعله مثالياً للشركات التي تسعى لبناء منصة تجارة إلكترونية متكاملة.

## المميزات الرئيسية

### 🛍️ إدارة المنتجات
- نظام فئات هرمي متقدم
- دعم العلامات التجارية والخصائص المتنوعة
- إدارة المخزون والتنويعات
- نظام الصور المتعددة للمنتجات
- تتبع الأسعار والخصومات

### 🛒 سلة التسوق والطلبات
- سلة تسوق ديناميكية مع حفظ العناصر
- نظام طلبات متكامل مع تتبع الحالة
- دعم الكوبونات والخصومات
- حساب الشحن والضرائب

### 👥 إدارة المستخدمين
- ملفات شخصية مفصلة للمستخدمين
- نظام العناوين المتعددة
- قائمة الأمنيات والمفضلة
- تاريخ الطلبات والمشتريات

### 💳 نظام المدفوعات
- دعم طرق دفع متعددة
- نظام المحفظة الإلكترونية
- معالجة المرتجعات والاسترداد
- تتبع المعاملات المالية

### ⭐ المراجعات والتقييمات
- نظام مراجعات شامل مع الصور
- تقييمات نجمية
- أسئلة وأجوبة حول المنتجات
- نظام الإعجاب والتفاعل

## التقنيات المستخدمة

### Backend
- **Django 5.2.4**: إطار العمل الرئيسي
- **Django REST Framework 3.15.2**: لبناء واجهات API
- **Django CORS Headers**: لدعم Cross-Origin Resource Sharing
- **Django Filter**: للفلترة المتقدمة في APIs
- **SQLite**: قاعدة البيانات (قابلة للتغيير إلى PostgreSQL/MySQL)

### Frontend
- **HTML5 & CSS3**: البنية الأساسية
- **Bootstrap 5.3 RTL**: للتصميم المتجاوب
- **JavaScript**: للتفاعلات الديناميكية
- **Font Awesome**: للأيقونات
- **Google Fonts (Tajawal)**: للخطوط العربية

## هيكل المشروع

```
ecommerce_platform/
├── ecommerce_platform/          # إعدادات المشروع الرئيسية
│   ├── settings.py              # إعدادات Django
│   ├── urls.py                  # URLs الرئيسية
│   ├── views.py                 # Views الصفحة الرئيسية
│   └── wsgi.py                  # إعدادات WSGI
├── accounts/                    # تطبيق إدارة الحسابات
│   ├── models.py                # نماذج المستخدمين والعناوين
│   ├── serializers.py           # Serializers للAPI
│   ├── views.py                 # Views للحسابات
│   └── urls.py                  # URLs الحسابات
├── products/                    # تطبيق إدارة المنتجات
│   ├── models.py                # نماذج المنتجات والفئات
│   ├── serializers.py           # Serializers للمنتجات
│   ├── views.py                 # Views للمنتجات
│   └── urls.py                  # URLs المنتجات
├── cart/                        # تطبيق سلة التسوق
│   ├── models.py                # نماذج السلة
│   ├── serializers.py           # Serializers للسلة
│   └── urls.py                  # URLs السلة
├── orders/                      # تطبيق إدارة الطلبات
│   ├── models.py                # نماذج الطلبات
│   └── urls.py                  # URLs الطلبات
├── payments/                    # تطبيق المدفوعات
│   ├── models.py                # نماذج المدفوعات
│   └── urls.py                  # URLs المدفوعات
├── reviews/                     # تطبيق المراجعات
│   ├── models.py                # نماذج المراجعات
│   └── urls.py                  # URLs المراجعات
├── templates/                   # قوالب HTML
│   ├── base.html                # القالب الأساسي
│   └── home.html                # صفحة الرئيسية
├── static/                      # الملفات الثابتة
├── media/                       # ملفات الوسائط المرفوعة
├── manage.py                    # أداة إدارة Django
└── requirements.txt             # متطلبات المشروع
```

## تثبيت وتشغيل المشروع

### المتطلبات الأساسية
- Python 3.8 أو أحدث
- pip (مدير حزم Python)

### خطوات التثبيت

1. **استنساخ المشروع**
```bash
# إذا كان لديك ملف مضغوط
tar -xzf ecommerce_platform.tar.gz
cd ecommerce_platform
```

2. **إنشاء بيئة افتراضية (اختياري ولكن مُوصى به)**
```bash
python -m venv venv
source venv/bin/activate  # على Linux/Mac
# أو
venv\Scripts\activate     # على Windows
```

3. **تثبيت المتطلبات**
```bash
pip install -r requirements.txt
```

4. **تطبيق migrations لقاعدة البيانات**
```bash
python manage.py migrate
```

5. **إنشاء مستخدم إداري (اختياري)**
```bash
python manage.py createsuperuser
```

6. **تشغيل الخادم**
```bash
python manage.py runserver 0.0.0.0:8000
```

7. **الوصول للموقع**
- الموقع الرئيسي: http://localhost:8000
- لوحة الإدارة: http://localhost:8000/admin
- واجهات API: http://localhost:8000/api/

## واجهات برمجة التطبيقات (APIs)

### نظرة عامة على APIs

جميع واجهات API تدعم تنسيق JSON وتتبع معايير REST. يمكن الوصول إليها عبر المسار الأساسي `/api/`.

### المنتجات APIs

#### 1. قائمة المنتجات
```
GET /api/products/
```

**المعاملات المدعومة:**
- `search`: البحث في اسم ووصف المنتج
- `category`: فلترة حسب الفئة
- `brand`: فلترة حسب العلامة التجارية
- `min_price`: الحد الأدنى للسعر
- `max_price`: الحد الأقصى للسعر
- `is_featured`: المنتجات المميزة فقط
- `in_stock_only`: المنتجات المتوفرة فقط
- `ordering`: ترتيب النتائج (price, -price, created_at, -created_at, name)

**مثال على الاستخدام:**
```bash
curl "http://localhost:8000/api/products/?search=لابتوب&min_price=1000&max_price=5000"
```

**استجابة نموذجية:**
```json
{
    "count": 10,
    "next": "http://localhost:8000/api/products/?page=2",
    "previous": null,
    "results": [
        {
            "id": 1,
            "name": "لابتوب Dell XPS 13",
            "short_description": "لابتوب عالي الأداء",
            "sku": "DELL-XPS-13",
            "category": 1,
            "category_name": "إلكترونيات",
            "brand": 1,
            "brand_name": "Dell",
            "price": "4800.00",
            "compare_price": "6000.00",
            "is_active": true,
            "is_featured": true,
            "primary_image": {
                "id": 1,
                "image": "/media/products/laptop.jpg",
                "alt_text": "لابتوب Dell XPS 13",
                "is_primary": true,
                "order": 1
            },
            "is_in_stock": true,
            "discount_percentage": 20,
            "average_rating": 4.5,
            "review_count": 24
        }
    ]
}
```

#### 2. تفاصيل المنتج
```
GET /api/products/{id}/
```

**استجابة نموذجية:**
```json
{
    "id": 1,
    "name": "لابتوب Dell XPS 13",
    "description": "وصف مفصل للمنتج...",
    "short_description": "لابتوب عالي الأداء",
    "sku": "DELL-XPS-13",
    "category": {
        "id": 1,
        "name": "إلكترونيات",
        "description": "أجهزة إلكترونية متنوعة"
    },
    "brand": {
        "id": 1,
        "name": "Dell",
        "description": "شركة Dell للحاسوب"
    },
    "price": "4800.00",
    "compare_price": "6000.00",
    "images": [
        {
            "id": 1,
            "image": "/media/products/laptop1.jpg",
            "alt_text": "لابتوب Dell XPS 13",
            "is_primary": true,
            "order": 1
        }
    ],
    "variations": [
        {
            "id": 1,
            "sku": "DELL-XPS-13-8GB",
            "price": "4800.00",
            "stock_quantity": 10,
            "attributes": [
                {
                    "id": 1,
                    "attribute_name": "الذاكرة",
                    "value": "8GB"
                }
            ]
        }
    ],
    "average_rating": 4.5,
    "review_count": 24,
    "rating_distribution": {
        "1": 0,
        "2": 1,
        "3": 2,
        "4": 8,
        "5": 13
    }
}
```

#### 3. الفئات
```
GET /api/products/categories/
GET /api/products/categories/{id}/
```

#### 4. العلامات التجارية
```
GET /api/products/brands/
```

#### 5. المنتجات المميزة
```
GET /api/products/featured/
```

#### 6. المنتجات ذات الصلة
```
GET /api/products/{id}/related/
```

#### 7. اقتراحات البحث
```
GET /api/products/search/suggestions/?q=لابتوب
```

#### 8. خيارات الفلترة
```
GET /api/products/filters/?category=1
```

### سلة التسوق APIs

#### 1. عرض السلة
```
GET /api/cart/
```

#### 2. إضافة منتج للسلة
```
POST /api/cart/add/
Content-Type: application/json

{
    "product_id": 1,
    "variation_id": 1,
    "quantity": 2
}
```

#### 3. تحديث كمية منتج
```
PUT /api/cart/items/{item_id}/
Content-Type: application/json

{
    "quantity": 3
}
```

#### 4. حذف منتج من السلة
```
DELETE /api/cart/items/{item_id}/
```

#### 5. مسح السلة
```
DELETE /api/cart/clear/
```

### الطلبات APIs

#### 1. قائمة الطلبات
```
GET /api/orders/
```

#### 2. إنشاء طلب جديد
```
POST /api/orders/
Content-Type: application/json

{
    "shipping_address": {
        "first_name": "أحمد",
        "last_name": "محمد",
        "phone": "+966501234567",
        "address_line_1": "شارع الملك فهد",
        "city": "الرياض",
        "postal_code": "12345"
    },
    "payment_method": "credit_card",
    "coupon_code": "SAVE10"
}
```

#### 3. تفاصيل الطلب
```
GET /api/orders/{id}/
```

#### 4. تتبع الطلب
```
GET /api/orders/{id}/tracking/
```

### الحسابات APIs

#### 1. تسجيل مستخدم جديد
```
POST /api/accounts/register/
Content-Type: application/json

{
    "username": "ahmed123",
    "email": "ahmed@example.com",
    "password": "securepassword123",
    "first_name": "أحمد",
    "last_name": "محمد",
    "phone": "+966501234567"
}
```

#### 2. تسجيل الدخول
```
POST /api/accounts/login/
Content-Type: application/json

{
    "username": "ahmed123",
    "password": "securepassword123"
}
```

#### 3. الملف الشخصي
```
GET /api/accounts/profile/
PUT /api/accounts/profile/
```

#### 4. العناوين
```
GET /api/accounts/addresses/
POST /api/accounts/addresses/
PUT /api/accounts/addresses/{id}/
DELETE /api/accounts/addresses/{id}/
```

#### 5. قائمة الأمنيات
```
GET /api/accounts/wishlist/
POST /api/accounts/wishlist/add/
DELETE /api/accounts/wishlist/{item_id}/
```

### المراجعات APIs

#### 1. مراجعات المنتج
```
GET /api/reviews/product/{product_id}/
```

#### 2. إضافة مراجعة
```
POST /api/reviews/
Content-Type: application/json

{
    "product": 1,
    "rating": 5,
    "title": "منتج ممتاز",
    "comment": "جودة عالية وسعر مناسب",
    "recommend": true
}
```

#### 3. تحديث مراجعة
```
PUT /api/reviews/{id}/
```

#### 4. حذف مراجعة
```
DELETE /api/reviews/{id}/
```

## أمان APIs

### المصادقة والتفويض

النظام يدعم عدة طرق للمصادقة:

1. **Session Authentication**: للواجهة الويب
2. **Token Authentication**: للتطبيقات الجوالة
3. **Basic Authentication**: للاختبار والتطوير

### CORS (Cross-Origin Resource Sharing)

تم تكوين CORS للسماح بالطلبات من جميع المصادر في بيئة التطوير. في بيئة الإنتاج، يُنصح بتحديد المصادر المسموحة:

```python
# في settings.py
CORS_ALLOWED_ORIGINS = [
    "https://yourdomain.com",
    "https://app.yourdomain.com",
]
```

### حماية CSRF

تم تفعيل حماية CSRF لجميع العمليات التي تغير البيانات. تأكد من تضمين CSRF token في النماذج.

## التخصيص والتطوير

### إضافة منتجات تجريبية

لإضافة بيانات تجريبية للاختبار:

```python
# في Django shell
python manage.py shell

from products.models import Category, Brand, Product

# إنشاء فئة
category = Category.objects.create(
    name="إلكترونيات",
    description="أجهزة إلكترونية متنوعة"
)

# إنشاء علامة تجارية
brand = Brand.objects.create(
    name="Dell",
    description="شركة Dell للحاسوب"
)

# إنشاء منتج
product = Product.objects.create(
    name="لابتوب Dell XPS 13",
    description="لابتوب عالي الأداء مع معالج Intel Core i7",
    short_description="لابتوب عالي الأداء",
    sku="DELL-XPS-13",
    category=category,
    brand=brand,
    price=4800.00,
    compare_price=6000.00,
    stock_quantity=10,
    is_active=True,
    is_featured=True
)
```

### تخصيص التصميم

يمكن تخصيص التصميم من خلال:

1. **تعديل ملف `templates/base.html`** لتغيير التخطيط العام
2. **تعديل CSS في القالب** لتغيير الألوان والخطوط
3. **إضافة ملفات CSS مخصصة** في مجلد `static/css/`

### إضافة وظائف جديدة

لإضافة وظائف جديدة:

1. **إنشاء تطبيق جديد**: `python manage.py startapp app_name`
2. **إضافة التطبيق إلى `INSTALLED_APPS`**
3. **إنشاء النماذج والـ APIs المطلوبة**
4. **تحديث URLs الرئيسية**

## النشر في بيئة الإنتاج

### إعدادات الإنتاج

قم بإنشاء ملف `settings_production.py`:

```python
from .settings import *

DEBUG = False
ALLOWED_HOSTS = ['yourdomain.com', 'www.yourdomain.com']

# قاعدة بيانات الإنتاج
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'ecommerce_db',
        'USER': 'db_user',
        'PASSWORD': 'db_password',
        'HOST': 'localhost',
        'PORT': '5432',
    }
}

# إعدادات الأمان
SECURE_SSL_REDIRECT = True
SECURE_HSTS_SECONDS = 31536000
SECURE_HSTS_INCLUDE_SUBDOMAINS = True
SECURE_HSTS_PRELOAD = True
```

### خادم الويب

استخدم Gunicorn مع Nginx:

```bash
# تثبيت Gunicorn
pip install gunicorn

# تشغيل الخادم
gunicorn ecommerce_platform.wsgi:application --bind 0.0.0.0:8000
```

### إعداد Nginx

```nginx
server {
    listen 80;
    server_name yourdomain.com;
    
    location /static/ {
        alias /path/to/ecommerce_platform/static/;
    }
    
    location /media/ {
        alias /path/to/ecommerce_platform/media/;
    }
    
    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

## الصيانة والمراقبة

### النسخ الاحتياطي

```bash
# نسخ احتياطي لقاعدة البيانات
python manage.py dumpdata > backup.json

# استعادة النسخة الاحتياطية
python manage.py loaddata backup.json
```

### مراقبة الأداء

- استخدم Django Debug Toolbar في بيئة التطوير
- راقب استعلامات قاعدة البيانات
- استخدم أدوات مراقبة مثل Sentry للأخطاء

### التحديثات

```bash
# تحديث المتطلبات
pip install -r requirements.txt --upgrade

# تطبيق migrations جديدة
python manage.py migrate

# جمع الملفات الثابتة
python manage.py collectstatic
```

## الدعم والمساعدة

### الموارد المفيدة

- [توثيق Django الرسمي](https://docs.djangoproject.com/)
- [توثيق Django REST Framework](https://www.django-rest-framework.org/)
- [دليل Bootstrap RTL](https://getbootstrap.com/docs/5.3/getting-started/rtl/)

### المشاكل الشائعة

#### 1. خطأ في CORS
```python
# في settings.py
CORS_ALLOW_ALL_ORIGINS = True  # للتطوير فقط
```

#### 2. مشاكل الملفات الثابتة
```bash
python manage.py collectstatic --clear
```

#### 3. مشاكل قاعدة البيانات
```bash
python manage.py migrate --run-syncdb
```

## الخلاصة

منصة التجارة الإلكترونية هذه توفر أساساً قوياً لبناء متجر إلكتروني متكامل مع دعم كامل للتطبيقات الجوالة. النظام مصمم ليكون قابلاً للتوسع والتخصيص، مما يجعله مناسباً للمشاريع الصغيرة والكبيرة على حد سواء.

البنية المعمارية المرنة وواجهات API الشاملة تجعل من السهل إضافة وظائف جديدة أو دمج النظام مع خدمات خارجية. كما أن التصميم المتجاوب والدعم الكامل للغة العربية يجعله مثالياً للأسواق العربية.

---

**تم تطوير هذا المشروع بواسطة Manus AI**

**تاريخ الإنشاء**: يوليو 2025  
**الإصدار**: 1.0.0  
**الترخيص**: MIT License

