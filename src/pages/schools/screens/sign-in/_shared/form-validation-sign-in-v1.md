> **Reusable Component**: This validation schema is shared across multiple versions.  
> **Used in**: v0.0.1

```javascript
const SignInSchema = Yup.object().shape({
  username: Yup.string()
    .min(5, usernameMin)
    .max(100, usernameMax)
    .required(usernameRequired),
  password: Yup.string()
    .min(5, passwordMin)
    .max(50, passwordMax)
    .required(passwordRequired),
});
```

**Validation Triggers:**

- `onBlur`: Validates when user leaves the field
- `onChange`: Real-time validation after first blur
- `onSubmit`: Final validation before API call

**Error Messages:**

- "Minimum 5 characters required" - Username Min Length
- "Maximum 10 characters allowed" - Username Max Length
- "Username is required" - Username Required
- "Password is required" - Empty field
- "Password must be at least 8 characters" - Too short
