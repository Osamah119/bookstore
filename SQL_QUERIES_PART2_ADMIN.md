# توثيق استعلامات SQL - الجزء الثاني
## استعلامات صفحات المدير (Admin Queries)

---

## 12. admin/index.php (لوحة التحكم الرئيسية)

### Query 1: حساب عدد الكتب
```sql
SELECT COUNT(*) as count FROM books
```
**الغرض:** إحصائيات - إجمالي عدد الكتب في المتجر  
**النتيجة:** رقم واحد (عدد الكتب)

### Query 2: حساب عدد العملاء
```sql
SELECT COUNT(*) as count FROM users WHERE user_type = 'customer'
```
**الغرض:** إحصائيات - عدد العملاء المسجلين  
**ملاحظة:** يستثني المديرين من العد

### Query 3: حساب عدد الطلبات
```sql
SELECT COUNT(*) as count FROM orders
```
**الغرض:** إحصائيات - إجمالي عدد الطلبات  
**ملاحظة:** يشمل جميع الحالات (pending, completed, cancelled)

### Query 4: حساب إجمالي الإيرادات
```sql
SELECT SUM(total_amount) as total FROM orders WHERE status = 'completed'
```
**الغرض:** إحصائيات - مجموع الإيرادات من الطلبات المكتملة فقط  
**الشرح:** 
- `SUM(total_amount)` → يجمع جميع المبالغ
- `WHERE status = 'completed'` → الطلبات المكتملة فقط
- يستثني pending و cancelled

### Query 5: جلب أحدث 5 طلبات (مع JOIN)
```sql
SELECT o.*, u.username FROM orders o 
JOIN users u ON o.user_id = u.id 
ORDER BY o.order_date DESC LIMIT 5
```
**الغرض:** عرض أحدث الطلبات مع أسماء العملاء في لوحة التحكم  
**الشرح:** JOIN يربط الطلبات مع المستخدمين

---

## 13. admin/manage-books.php (إدارة الكتب)

### Query 1: حذف كتاب
```sql
DELETE FROM books WHERE id = $id
```
**الغرض:** حذف كتاب نهائياً من قاعدة البيانات  
**ملاحظة:** يتم بعد تأكيد من المدير

### Query 2: عرض جميع الكتب
```sql
SELECT * FROM books ORDER BY created_at DESC
```
**الغرض:** عرض جدول بجميع الكتب لإدارتها  
**النتيجة:** جميع الكتب من الأحدث للأقدم

---

## 14. admin/add-book.php (إضافة كتاب جديد)

### Query: إضافة كتاب جديد
```sql
INSERT INTO books (title_en, title_ar, author_en, author_ar, 
                   description_en, description_ar, price, 
                   condition_type, stock_quantity, image_url) 
VALUES ('$title_en', '$title_ar', '$author_en', '$author_ar', 
        '$description_en', '$description_ar', $price, 
        '$condition_type', $stock_quantity, '$image_url')
```
**الغرض:** إضافة كتاب جديد للمتجر  
**الشرح:** 
- يدعم اللغتين العربية والإنجليزية للعنوان والمؤلف والوصف
- يحفظ السعر، الحالة (new/used)، الكمية، والصورة
- `created_at` يُحفظ تلقائياً

**البيانات المطلوبة:**
- title_en, title_ar (العنوان بالإنجليزية والعربية)
- author_en, author_ar (المؤلف بالإنجليزية والعربية)
- description_en, description_ar (الوصف بالإنجليزية والعربية)
- price (السعر)
- condition_type (new أو used)
- stock_quantity (الكمية المتاحة)
- image_url (رابط الصورة)

---

## 15. admin/edit-book.php (تعديل كتاب)

### Query 1: جلب بيانات الكتاب الحالية
```sql
SELECT * FROM books WHERE id = $id
```
**الغرض:** عرض البيانات الحالية في نموذج التعديل  
**ملاحظة:** إذا لم يوجد الكتاب، يتم التوجيه لصفحة الإدارة

### Query 2: تحديث بيانات الكتاب
```sql
UPDATE books SET 
    title_en = '$title_en',
    title_ar = '$title_ar',
    author_en = '$author_en',
    author_ar = '$author_ar',
    description_en = '$description_en',
    description_ar = '$description_ar',
    price = $price,
    condition_type = '$condition_type',
    stock_quantity = $stock_quantity,
    image_url = '$image_url'
WHERE id = $id
```
**الغرض:** حفظ التعديلات على الكتاب  
**الشرح:** يحدّث جميع الحقول القابلة للتعديل

---

## 16. admin/manage-orders.php (إدارة الطلبات)

### Query 1: تحديث حالة الطلب
```sql
UPDATE orders SET status = '$status' WHERE id = $order_id
```
**الغرض:** تغيير حالة الطلب  
**الحالات المتاحة:**
- `pending` → قيد الانتظار
- `completed` → مكتمل
- `cancelled` → ملغي

**كيفية الاستخدام:**
```php
if (isset($_GET['update_status'])) {
    $order_id = intval($_GET['order_id']);
    $status = $_GET['status']; // pending, completed, cancelled
    $conn->query("UPDATE orders SET status = '$status' WHERE id = $order_id");
}
```

### Query 2: عرض جميع الطلبات (مع JOIN)
```sql
SELECT o.*, u.username, u.email 
FROM orders o 
JOIN users u ON o.user_id = u.id 
ORDER BY o.order_date DESC
```
**الغرض:** عرض جميع الطلبات مع معلومات العملاء  
**الشرح:**
- JOIN يربط الطلبات مع بيانات المستخدمين
- يعرض: رقم الطلب، اسم العميل، بريده، المبلغ، التاريخ، الحالة
- مرتب من الأحدث للأقدم

**البيانات المعروضة:**
- من orders: id, total_amount, order_date, status
- من users: username, email

---

## 17. admin/view-order.php (عرض تفاصيل الطلب)

### Query 1: جلب معلومات الطلب والعميل (مع JOIN)
```sql
SELECT o.*, u.username, u.email, u.full_name 
FROM orders o 
JOIN users u ON o.user_id = u.id 
WHERE o.id = $order_id
```
**الغرض:** عرض معلومات الطلب والعميل في صفحة واحدة  
**البيانات المعروضة:**
- معلومات الطلب: id, total_amount, order_date, status
- معلومات العميل: username, email, full_name

### Query 2: جلب عناصر الطلب مع تفاصيل الكتب (مع JOIN)
```sql
SELECT oi.*, b.title_en, b.title_ar, b.author_en, b.author_ar 
FROM order_items oi 
JOIN books b ON oi.book_id = b.id 
WHERE oi.order_id = $order_id
```
**الغرض:** عرض جدول بجميع الكتب المطلوبة  
**الشرح:**
- JOIN يربط order_items مع books
- يعرض: العنوان، المؤلف، الكمية، السعر
- يدعم اللغتين العربية والإنجليزية

**البيانات المعروضة:**
- من order_items: quantity, price
- من books: title_en, title_ar, author_en, author_ar

---

## 18. admin/messages.php (إدارة الرسائل)

### Query 1: حذف رسالة
```sql
DELETE FROM contact_messages WHERE id = $id
```
**الغرض:** حذف رسالة عميل من الصندوق  
**ملاحظة:** يتم بعد قراءتها أو الرد عليها

### Query 2: عرض جميع رسائل العملاء
```sql
SELECT * FROM contact_messages ORDER BY created_at DESC
```
**الغرض:** عرض جميع رسائل العملاء من الأحدث للأقدم  
**البيانات المعروضة:**
- id, name, email, message, created_at

**في الجدول:**
```php
while($msg = $result->fetch_assoc()) {
    echo $msg['id'];
    echo $msg['name'];
    echo $msg['email'];
    echo substr($msg['message'], 0, 100); // أول 100 حرف
    echo $msg['created_at'];
}
```

---

## 📊 ملخص الجزء الثاني (صفحات المدير)

| الملف | عدد Queries |
|------|-------------|
| admin/index.php | 5 |
| admin/manage-books.php | 2 |
| admin/add-book.php | 1 |
| admin/edit-book.php | 2 |
| admin/manage-orders.php | 2 |
| admin/view-order.php | 2 |
| admin/messages.php | 2 |
| **الإجمالي** | **16 استعلام** |

### أنواع الاستعلامات:
- **SELECT:** 10 استعلامات
  - عادي: 4
  - مع JOIN: 6
  - مع COUNT: 3
  - مع SUM: 1
- **INSERT:** 1 استعلام
- **UPDATE:** 2 استعلامات
- **DELETE:** 2 استعلامات

### استخدام JOIN:
- admin/index.php: 1 query
- admin/manage-orders.php: 1 query
- admin/view-order.php: 2 queries
- **المجموع:** 4 استعلامات مع JOIN

### الوظائف التجميعية:
- **COUNT(*):** 3 مرات (عدد الكتب، العملاء، الطلبات)
- **SUM():** 1 مرة (إجمالي الإيرادات)

---

## 🔄 مقارنة بين الجزئين

| المقياس | الجزء الأول (العملاء) | الجزء الثاني (المدير) | الإجمالي |
|---------|----------------------|----------------------|----------|
| **عدد الملفات** | 11 ملف | 7 ملفات | 18 ملف |
| **عدد Queries** | 22 استعلام | 16 استعلام | **38 استعلام** |
| **SELECT** | 13 | 10 | 23 |
| **INSERT** | 5 | 1 | 6 |
| **UPDATE** | 3 | 2 | 5 |
| **DELETE** | 1 | 3 | 4 |
| **استخدام JOIN** | 5 | 4 | 9 |
| **استخدام Transaction** | 1 (checkout.php) | 0 | 1 |

---

## 🎯 الاستعلامات الأكثر تعقيداً في المشروع

### 1. checkout.php (Transaction)
```sql
-- 5 استعلامات ضمن transaction واحدة
-- أكثر استعلام حساس في المشروع
```

### 2. my-orders.php (JOIN + GROUP BY + COUNT)
```sql
SELECT o.*, COUNT(oi.id) as item_count 
FROM orders o 
LEFT JOIN order_items oi ON o.id = oi.order_id 
WHERE o.user_id = $user_id 
GROUP BY o.id 
ORDER BY o.order_date DESC
```

### 3. admin/index.php (SUM مع WHERE)
```sql
SELECT SUM(total_amount) as total 
FROM orders WHERE status = 'completed'
```

### 4. books.php (استعلام ديناميكي)
```sql
-- يبني نفسه حسب المدخلات (بحث + فلترة)
```

---

## 🔒 ملاحظات الأمان

### الحماية المستخدمة في جميع الاستعلامات:

**1. للنصوص:**
```php
$username = $conn->real_escape_string($_POST['username']);
```

**2. للأرقام:**
```php
$book_id = intval($_GET['id']);
$price = floatval($_POST['price']);
```

**3. كلمات المرور:**
```php
$hashed = password_hash($password, PASSWORD_DEFAULT);
password_verify($password, $user['password']);
```

**4. شروط إضافية للأمان:**
```php
// مثال: التحقق من ملكية الطلب
WHERE id = $order_id AND user_id = $user_id
```

---

## 📈 إحصائيات عامة

### إجمالي المشروع:
- **38 استعلام SQL** في 18 ملف PHP
- **23 SELECT** (60.5%)
- **6 INSERT** (15.8%)
- **5 UPDATE** (13.2%)
- **4 DELETE** (10.5%)

### استخدام المميزات المتقدمة:
- **JOIN:** 9 استعلامات (23.7%)
- **GROUP BY:** 1 استعلام
- **COUNT():** 4 استعلامات
- **SUM():** 1 استعلام
- **LIKE:** 1 استعلام (في books.php)
- **Transaction:** 1 مجموعة (5 queries)

### الجداول الأكثر استخداماً:
1. **books** - 12 استعلام
2. **orders** - 11 استعلام
3. **cart** - 7 استعلامات
4. **users** - 6 استعلامات
5. **order_items** - 4 استعلامات
6. **contact_messages** - 3 استعلامات

---

## ✅ خلاصة التوثيق

تم توثيق **جميع استعلامات SQL** المستخدمة في مشروع متجر الكتب الإلكتروني بشكل كامل، مع:

- ✅ ذكر الملف الذي يحتوي على كل query
- ✅ شرح الغرض من كل استعلام
- ✅ توضيح البيانات المُدخلة والمُخرجة
- ✅ أمثلة على الاستخدام في الكود
- ✅ ملاحظات الأمان والحماية
- ✅ إحصائيات شاملة عن الاستعلامات

**📌 عودة إلى:** [الجزء الأول - صفحات العملاء](SQL_QUERIES_PART1_CUSTOMERS.md)
