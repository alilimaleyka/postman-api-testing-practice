# API Test Cases

## TC-001: Valid login request

**Module:** Authentication  
**Method:** POST  
**Endpoint:** /login  
**Priority:** High

**Precondition:**
- İstifadəçinin aktiv hesabı mövcuddur.
- Login endpoint işləkdir.

**Request Body:**
```json
{
  "email": "test@example.com",
  "password": "Test12345"
}