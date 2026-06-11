
---

## `postman-notes.md` üçün məzmun

```md
# Postman Notes

## Postman nədir?

Postman API request-ləri göndərmək, response-ları yoxlamaq və API-lərin düzgün işləyib-işləmədiyini test etmək üçün istifadə olunan alətdir.

QA engineer Postman vasitəsilə backend tərəfdə olan funksiyaları yoxlaya bilər.

Məsələn:

- Login API işləyirmi?
- Register API düzgün user yaradırmı?
- Token olmadan protected endpoint açılırmı?
- Required field boş olanda validation error qayıdırmı?
- Status code düzgün qayıdırmı?
- Response body gözlənilən strukturdadırmı?

---

## Postman-da əsas hissələr

### Method

Request-in tipini göstərir.

Əsas method-lar:

- GET
- POST
- PUT
- PATCH
- DELETE

---

### URL

Request göndərilən endpoint ünvanıdır.

**Nümunə:**

```text
https://example.com/api/users