### 📌 Use Microsoft's Official **OAuth 2.0 Authorization Code Flow** Guide

You can use a **manual authentication** method using just a browser and `curl`/Postman to retrieve your tokens.

---

### 🔧 Step-by-Step: Get OAuth Tokens for Personal [Outlook.com](http://outlook.com/)

### ✅ Step 1: Register an App at Azure Portal

1. Go to: [https://portal.azure.com/](https://portal.azure.com/)
2. Navigate to:
    
    `Azure Active Directory > App registrations > New registration`
    
3. Set:
    - **Name:** `Spark Mail Sender`
    - **Supported account types:** “Accounts in any organizational directory and personal Microsoft accounts”
    - **Redirect URI:** `http://localhost:3000/api/auth/callback` (or `http://localhost:3000` for testing)

---

### ✅ Step 2: Add API Permission

1. Go to your App → **API permissions**
2. Add permission → Microsoft Graph → **Delegated** → `Mail.Send`
3. Click “**Grant admin consent**” (if required)

---

### ✅ Step 3: Get `client_id` and `client_secret`

1. Go to **Certificates & secrets**
2. Create a **new client secret**
3. Note down:
    - Application (client) ID
    - Secret value
    - Tenant = `common` for personal accounts

---

### ✅ Step 4: Manually Login via Browser

Open this in your browser (replace the placeholders):

```
bash
CopyEdit
https://login.microsoftonline.com/common/oauth2/v2.0/authorize?
  client_id=YOUR_CLIENT_ID
  &response_type=code
  &redirect_uri=http://localhost:3000/api/auth/callback
  &response_mode=query
  &scope=offline_access%20https://graph.microsoft.com/Mail.Send

```

Once you log in, you'll be redirected to your `redirect_uri` with a `code` in the query string.

---

### ✅ Step 5: Exchange Code for Tokens

Use `curl` or Postman:

```bash
bash
CopyEdit
curl -X POST https://login.microsoftonline.com/common/oauth2/v2.0/token \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "client_id=YOUR_CLIENT_ID" \
  -d "client_secret=YOUR_CLIENT_SECRET" \
  -d "grant_type=authorization_code" \
  -d "code=CODE_FROM_BROWSER" \
  -d "redirect_uri=http://localhost:3000/api/auth/callback"

```

You'll receive:

- `access_token` (valid 1 hour)
- `refresh_token` (valid ~90 days)

---

### ✅ Step 6: Use Refresh Token Programmatically

To get a new `access_token` when needed:

```
ts
CopyEdit
// refreshAccessToken.ts
export async function refreshAccessToken(refreshToken: string) {
  const res = await fetch("https://login.microsoftonline.com/common/oauth2/v2.0/token", {
    method: "POST",
    headers: {
      "Content-Type": "application/x-www-form-urlencoded",
    },
    body: new URLSearchParams({
      client_id: process.env.MS_CLIENT_ID!,
      client_secret: process.env.MS_CLIENT_SECRET!,
      grant_type: "refresh_token",
      refresh_token: refreshToken,
      scope: "https://graph.microsoft.com/Mail.Send",
    }),
  })

  const data = await res.json()
  return data.access_token
}

```

---

### 📨 Then Use the Access Token:

```
ts
CopyEdit
await fetch("https://graph.microsoft.com/v1.0/me/sendMail", {
  method: "POST",
  headers: {
    Authorization: `Bearer ${accessToken}`,
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    message: {
      subject: "New CV Received",
      body: {
        contentType: "Text",
        content: "A new CV has been submitted...",
      },
      toRecipients: [
        {
          emailAddress: {
            address: "yourname@outlook.com",
          },
        },
      ],
    },
    saveToSentItems: "true",
  }),
})

```

---

##