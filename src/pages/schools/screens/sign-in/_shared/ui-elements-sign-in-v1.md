> **Reusable Component**: This section is shared across multiple versions.  
> **Used in**: v0.0.1

#### 1. Username Field

- **Type**: Text Input
- **Label**: "Username"
- **Placeholder**: "Username"
- **Required**: Yes
- **Attributes**:
  - `id`: `username`
  - `name`: `username`
  - `type`: `text`
  - `maxLength`: `100`
  - `minLength`: `5`

#### 2. Password Field

- **Type**: Password Input
- **Label**: "Password"
- **Placeholder**: "Password"
- **Required**: Yes
- **Features**: Masked input by default
- **Attributes**:
  - `id`: `password`
  - `name`: `password`
  - `type`: `password`
  - `minLength`: `5`
  - `maxLength`: `50`

#### 3. Sign In Button

- **Type**: Submit Button
- **Label**: "Sign In"
- **States**:
  - Default: Enabled
  - Loading: Disabled with spinner
  - Success: Brief success state before redirect
  - Error: Returns to enabled state
- **Attributes**:
  - `type`: `submit`
  - `disabled`: when form is submitting

#### 4. Additional Elements

- **Error Message** (Optional)
  - When signin API is giving the error message that time error message component will render
  - Default: Hidden
