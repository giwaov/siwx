# Sign-In with Stacks - Next.js Integration

## Installation

```bash
npm install @stacks/connect @stacks/auth siwx
```

## Setup

### 1. Create Auth Context

```typescript
import { createContext, useContext, useState } from "react";
import { AppConfig, UserSession } from "@stacks/connect";

const appConfig = new AppConfig(["store_write"]);
const userSession = new UserSession({ appConfig });
const AuthContext = createContext(null);

export function AuthProvider({ children }) {
  const [user, setUser] = useState(null);
  return (
    <AuthContext.Provider value={{ user, setUser, userSession }}>
      {children}
    </AuthContext.Provider>
  );
}
```

### 2. Sign-In Component

```typescript
import { showConnect } from "@stacks/connect";

export function SignInButton() {
  const { userSession, setUser } = useContext(AuthContext);
  const handleSignIn = () => {
    showConnect({
      appDetails: { name: "My App", icon: "/logo.svg" },
      onFinish: () => {
        const userData = userSession.loadUserData();
        setUser(userData);
      },
      userSession,
    });
  };
  return <button onClick={handleSignIn}>Sign In with Stacks</button>;
}
```

### 3. Protected API Route

```typescript
import { verifyMessageSignatureRsv } from "@stacks/encryption";

export default function handler(req, res) {
  const { signature, message, publicKey } = req.body;
  const isValid = verifyMessageSignatureRsv({ message, publicKey, signature });
  if (!isValid) return res.status(401).json({ error: "Invalid signature" });
  return res.status(200).json({ data: "Protected content" });
}
```
