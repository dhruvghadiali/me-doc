import BaseURLV1 from './_shared/base-url-v1.md';
import EndPointV1 from './_shared/end-point-v1.md';
import UIElementsV1 from './_shared/ui-elements-sign-in-v1.md';
import FormValidationV1 from './_shared/form-validation-sign-in-v1.md';

[← Back to Schools](../../../schools) / [Screens](../../../schools#screens) / **Sign In**

---

# Sign In Screen

The Sign In screen allows school administrators to authenticate and access the school management portal.

**Current Version:** v0.0.1 | **Last Updated:** February 3, 2026

---

## Screen Components

### UI Elements

#### Version 1
<UIElementsV1 />

---
## Form Validation

### Validation Schema

#### Version 1
<FormValidationV1 />

---

## API Integration

### Endpoints

#### Version 1
<EndPointV1/>

### Base URL

#### Version 1
<BaseURLV1/>

### Request

**Headers:**

```json
{
  "Content-Type": "application/json"
}
```

**Request Body:**

```json
{
  "username": "testschooladmin01",
  "password": "123456789"
}
```

### Response

#### Success Response (200 OK)

```json
{
  "data": [
    {
      "id": "690f93332aa85002393cee05",
      "first_name": "rajesh",
      "last_name": "modi",
      "username": "8141466162",
      "email": "rajeshmodi@ranginternationalschool.com",
      "phone_number": "8141466162",
      "is_active": true,
      "is_account_verified": true,
      "created_at": "2025-11-08T19:00:03.250Z",
      "updated_at": "2025-11-08T19:00:03.250Z",
      "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjY5MGY5MzMzMmFhODUwMDIzOTNjZWUwNSIsImlhdCI6MTc3MDEzNDc1NywiZXhwIjoxNzcwMTM4MzU3fQ.ZD0HevGlCQwf7QVQbSbsy5fvx9_GOQuETLiWz-zIpdg",
      "school": {
        "id": "690f93332aa85002393cedff",
        "school_address_id": "690f93332aa85002393cee07",
        "affiliate_number": "RGI57895SSGC",
        "name": "rang international school",
        "short_name": "rang",
        "email": "contact@ranginternationalschool.com",
        "phone_number": "9909917100",
        "school_type": "private",
        "education_boards": [
          {
            "_id": "690f8f412aa85002393cec89",
            "education_board": "state board",
            "id": "690f8f412aa85002393cec89"
          }
        ],
        "address": "near sky city bungalows",
        "state": "gujarat",
        "district": "bharuch",
        "city": "ankleshwar",
        "area_name": "diva gam",
        "zipcode": "393001"
      },
      "organization": {
        "id": "690f93322aa85002393ceded",
        "name": "samagra shiksha gujarat council",
        "short_name": "SSGC",
        "email": "contact@ssgc.com",
        "phone_number": "7923223000",
        "government_registration_number": "SSGC772457ER",
        "address": "b 112, sky city apartment",
        "state": "gujarat",
        "district": "bharuch",
        "city": "ankleshwar",
        "area_name": "diva gam",
        "zipcode": "393001",
        "members": [
          {
            "id": "690f93322aa85002393cedf6",
            "first_name": "manish",
            "last_name": "parmar",
            "email": "manishparmar@ssgc.com",
            "phone_number": "7923223001",
            "position": "president",
            "aadhaar_number": "897456789524",
            "address": "88, sai villa, near abc circle",
            "state": "gujarat",
            "district": "bharuch",
            "city": "ankleshwar",
            "area_name": "diva gam",
            "zipcode": "393001"
          }
        ]
      }
    }
  ],
  "message": "School admin signin process successfully completed",
  "status": 200
}
```

#### Error Responses

**Invalid Credentials (401 Unauthorized)**

```json
{
    "data": [],
    "message": "Invalid credentials",
    "status": 401
}
```


### API Error Codes Reference

| Code                  | HTTP Status | Description              | User Action            |
| --------------------- | ----------- | ------------------------ | ---------------------- |
| `INVALID_CREDENTIALS` | 401         | Wrong username/password  | Re-enter credentials   |
| `INTERNAL_ERROR`      | 500         | Server error             | Try again later        |

---

## Redux Integration

### Authentication Slice

**File:** `src/slices/authentication/authenticationSlice.jsx`

```javascript
    initialState: {
        user: {},
        token: "",
        error: "",
        loader: false,
    }
```