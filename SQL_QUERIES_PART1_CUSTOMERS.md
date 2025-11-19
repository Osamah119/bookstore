# توثيق استعلامات SQL - الجزء الأول
## استعلامات صفحات العملاء

---

## 1. index.php (الصفحة الرئيسية)

### Query: جلب أحدث 6 كتب
```sql
SELECT * FROM books ORDER BY created_at DESC LIMIT 6
```
**الغرض:** عرض أحدث الكتب في الصفحة الرئيسية  
**النتيجة:** 6 صفوف بجميع تفاصيل الكتب

---

## 2. login.php (تسجيل الدخول)

### Query: البحث عن المستخدم
```sql
SELECT * FROM users WHERE username = '$username'
```
**الغرض:** التحقق من وجود المستخدم ومقارنة كلمة المرور  
**النتيجة:** 1 صف (موجود) أو 0 صفوف (غير موجود)

---

## 3. register.php (التسجيل)

### Query 1: التحقق من التكرار
```sql
SELECT * FROM users WHERE username = '$username' OR email = '$email'
```
**الغرض:** التأكد من عدم تكرار اسم المستخدم أو البريد  
**النتيجة:** 0 صفوف (يمكن التسجيل) أو أكثر (خطأ)

### Query 2: إضافة مستخدم جديد
```sql
INSERT INTO users (username, email, password, full_name, user_type) 
VALUES ('$username', '$email', '$hashed_password', '$full_name', 'customer')
```
**الغرض:** إنشاء حساب عميل جديد  
**ملاحظة:** كلمة المرور مشفرة بـ `password_hash()`

---

## 4. books.php (صفحة الكتب)

### Query: جلب الكتب مع البحث والفلترة (ديناميكي)
```sql
SELECT * FROM books WHERE 1=1
[AND (title_en LIKE '%$search%' OR title_ar LIKE '%$search%' 
      OR author_en LIKE '%$search%' OR author_ar LIKE '%$search%')]
[AND condition_type = '$condition']
ORDER BY created_at DESC
```
**الغرض:** عرض الكتب مع إمكانية البحث والفلترة  
**الشرح:** استعلام ديناميكي يبني نفسه حسب المدخلات  
- `WHERE 1=1` → نقطة بداية لإضافة شروط
- البحث في 4 حقول (عنوان ومؤلف بالعربي والإنجليزي)
- فلترة حسب new/used

---

## 5. book-detail.php (تفاصيل الكتاب)

### Query 1: جلب تفاصيل الكتاب
```sql
SELECT * FROM books WHERE id = $book_id
```
**الغرض:** عرض معلومات كتاب واحد

### Query 2: التحقق من وجود الكتاب في السلة
```sql
SELECT * FROM cart WHERE user_id = $user_id AND book_id = $book_id
```
**الغرض:** معرفة إذا كان الكتاب موجود في السلة مسبقاً

### Query 3a: تحديث الكمية (إذا موجود)
```sql
UPDATE cart SET quantity = quantity + $quantity 
WHERE user_id = $user_id AND book_id = $book_id
```
**الغرض:** زيادة كمية الكتاب في السلة

### Query 3b: إضافة للسلة (إذا لم يكن موجود)
```sql
INSERT INTO cart (user_id, book_id, quantity) 
VALUES ($user_id, $book_id, $quantity)
```
**الغرض:** إضافة كتاب جديد للسلة

---

## 6. cart.php (سلة التسوق)

### Query 1: حذف من السلة
```sql
DELETE FROM cart WHERE id = $cart_id AND user_id = $user_id
```
**الغرض:** إزالة عنصر من السلة

### Query 2: تحديث الكمية
```sql
UPDATE cart SET quantity = $quantity 
WHERE id = $cart_id AND user_id = $user_id
```
**الغرض:** تعديل كمية عنصر في السلة

### Query 3: جلب محتويات السلة (مع JOIN)
```sql
SELECT c.*, b.* FROM cart c 
JOIN books b ON c.book_id = b.id 
WHERE c.user_id = $user_id
```
**الغرض:** عرض جميع عناصر السلة مع تفاصيل الكتب  
**الشرح:** JOIN يربط جدول السلة مع جدول الكتب

---

## 7. checkout.php (إتمام الطلب - Transaction)

**⚠️ مهم:** جميع الاستعلامات التالية ضمن Transaction واحدة

### Query 1: جلب محتويات السلة
```sql
SELECT c.*, b.* FROM cart c 
JOIN books b ON c.book_id = b.id 
WHERE c.user_id = $user_id
```

### Query 2: إنشاء طلب جديد
```sql
INSERT INTO orders (user_id, total_amount) 
VALUES ($user_id, $total)
```
**ملاحظة:** يتم الحصول على order_id عبر `$conn->insert_id`

### Query 3: إضافة عناصر الطلب (لكل كتاب)
```sql
INSERT INTO order_items (order_id, book_id, quantity, price) 
VALUES ($order_id, $book_id, $quantity, $price)
```
**الشرح:** يُنفذ لكل عنصر في السلة

### Query 4: تحديث المخزون (لكل كتاب)
```sql
UPDATE books SET stock_quantity = stock_quantity - $quantity 
WHERE id = $book_id
```
**الشرح:** تقليل المخزون تلقائياً

### Query 5: تفريغ السلة
```sql
DELETE FROM cart WHERE user_id = $user_id
```
**الشرح:** حذف جميع عناصر السلة بعد النجاح

**آلية Transaction:**
```php
$conn->begin_transaction();
try {
    // تنفيذ الـ 5 queries
    $conn->commit(); // تأكيد
} catch {
    $conn->rollback(); // التراجع
}
```

---

## 8. order-success.php

### Query: جلب تفاصيل الطلب
```sql
SELECT * FROM orders WHERE id = $order_id AND user_id = $user_id
```
**الغرض:** عرض معلومات الطلب المكتمل

---

## 9. my-orders.php (سجل الطلبات)

### Query: جلب الطلبات مع عدد العناصر
```sql
SELECT o.*, COUNT(oi.id) as item_count 
FROM orders o 
LEFT JOIN order_items oi ON o.id = oi.order_id 
WHERE o.user_id = $user_id 
GROUP BY o.id 
ORDER BY o.order_date DESC
```
**الغرض:** عرض جميع طلبات المستخدم  
**الشرح:** 
- LEFT JOIN لربط الطلبات بعناصرها
- COUNT لحساب عدد العناصر
- GROUP BY لتجميع حسب الطلب

---

## 10. order-details.php (تفاصيل طلب معين)

### Query 1: جلب معلومات الطلب
```sql
SELECT * FROM orders WHERE id = $order_id AND user_id = $user_id
```

### Query 2: جلب عناصر الطلب (مع JOIN)
```sql
SELECT oi.*, b.title_en, b.title_ar, b.author_en, b.author_ar 
FROM order_items oi 
JOIN books b ON oi.book_id = b.id 
WHERE oi.order_id = $order_id
```
**الغرض:** عرض جدول بجميع الكتب في الطلب

---

## 11. contact.php (اتصل بنا)

### Query: حفظ رسالة العميل
```sql
INSERT INTO contact_messages (name, email, message) 
VALUES ('$name', '$email', '$msg')
```
**الغرض:** حفظ رسالة العميل للمراجعة لاحقاً

---

## 📊 ملخص الجزء الأول

| الملف | عدد Queries |
|------|-------------|
| index.php | 1 |
| login.php | 1 |
| register.php | 2 |
| books.php | 1 |
| book-detail.php | 4 |
| cart.php | 3 |
| checkout.php | 5 |
| order-success.php | 1 |
| my-orders.php | 1 |
| order-details.php | 2 |
| contact.php | 1 |
| **الإجمالي** | **22 استعلام** |

### أنواع الاستعلامات:
- **SELECT:** 13 استعلام
- **INSERT:** 5 استعلامات
- **UPDATE:** 3 استعلامات
- **DELETE:** 1 استعلام

### استخدام JOIN:
- **عدد استعلامات JOIN:** 5 استعلامات
- cart.php, checkout.php, my-orders.php, order-details.php

### استخدام Transaction:
- **checkout.php:** 5 queries في transaction واحدة

---

**📌 انتقل إلى:** [الجزء الثاني - صفحات المدير](SQL_QUERIES_PART2_ADMIN.md)
