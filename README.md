# Doordash (Errand-Running App)

Despite the repo name, this isn't a food-delivery clone — it's an errand-running platform for Cameroon, where users post errands (tasks someone else needs run) and vendors/runners pick them up, chat with the requester, and get paid via MTN or Orange Mobile Money.

## What it does

- Users register, log in (including Google OAuth), and post errands with details and a budget
- Vendors browse and accept errands
- Built-in chat between a user and the vendor handling their errand
- Payments are processed through the MeSomb API, Cameroon's mobile money payment gateway, supporting both MTN and Orange Money
- Transaction history and user/vendor profile management

## Tech stack

**Client** (`Client/`)
- React (Create React App)
- Redux Toolkit for state (`userSlice`, `venderSlice`)
- React Router for navigation
- Axios for API calls
- `react-google-login` for Google sign-in
- Bootstrap + SweetAlert2 for UI

**Server** (`Server/`)
- Node.js + Express
- MongoDB with Mongoose (`User`, `Transaction`, `Errand`, `Chat`, `ExpiredToken` models)
- Passport with `passport-google-oauth20` for Google OAuth
- JSON Web Tokens for session auth
- `@hachther/mesomb` for MTN/Orange Mobile Money payments
- Joi for request validation
- bcrypt for password hashing

## Architecture

```mermaid
flowchart LR
    Client["React Client"] -->|REST / Axios| Server["Express API"]
    Server --> DB[(MongoDB)]
    Server -->|OAuth| Google["Google OAuth 2.0"]
    Server -->|Mobile Money| MeSomb["MeSomb Payment API"]
    MeSomb --> MTN["MTN MoMo"]
    MeSomb --> Orange["Orange Money"]
```

Requests flow from the React client to the Express API, which persists errands, transactions, chats and users in MongoDB, delegates login to Google OAuth, and routes payments through MeSomb to the MTN/Orange mobile money networks.

## Local setup

**Server**
```bash
cd Server
npm install
```

Create a `.env` file in `Server/` with (placeholder values — use your own):
```
PORT=5000
MONGO_URI=your-mongodb-connection-string
JWT_SECRET=your-jwt-secret
GOOGLE_CLIENT_ID=your-google-client-id
GOOGLE_SECRET=your-google-client-secret
MESOMB_APP_KEY=your-mesomb-app-key
MESOMB_ACCESS_KEY=your-mesomb-access-key
MESOMB_SECRET_KEY=your-mesomb-secret-key
```

```bash
npm start
```

**Client**
```bash
cd Client
npm install
npm start
```

## Deployment

The server needs MongoDB and outbound access to Google and MeSomb, so it's not a static deploy — a small VM or a free-tier host like Render/Railway for the API, paired with a managed MongoDB Atlas cluster, would work. The client is a standard CRA build and can be deployed separately to Vercel or Netlify, pointed at the server's URL.

---

Developed by Nfor Nde Nyambi — https://nde.ndetek.com
