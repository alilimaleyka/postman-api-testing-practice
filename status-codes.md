# HTTP Status Codes

## 200 OK

Request uğurla icra olunub.

**Nümunə:**
GET request göndərilir və data uğurla qayıdır.

---

## 201 Created

Yeni məlumat uğurla yaradılıb.

**Nümunə:**
POST request ilə yeni istifadəçi yaradılır.

---

## 400 Bad Request

Request düzgün göndərilməyib.

**Nümunə:**
Required field boş göndərilib.

---

## 401 Unauthorized

İstifadəçi login olmayıb və ya token yoxdur.

**Nümunə:**
Authorization token olmadan protected endpoint-ə request göndərilir.

---

## 403 Forbidden

İstifadəçinin icazəsi yoxdur.

**Nümunə:**
Adi user admin endpoint-ə daxil olmaq istəyir.

---

## 404 Not Found

Axtarılan data və ya endpoint tapılmayıb.

**Nümunə:**
Mövcud olmayan user ID ilə request göndərilir.

---

## 500 Internal Server Error

Server tərəfində xəta baş verib.

**Nümunə:**
Server request-i emal edə bilmir.