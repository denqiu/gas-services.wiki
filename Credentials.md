Refer to https://developers.google.com/identity/protocols/oauth2 for more information.

# Directions

1. Create Credentials
1. Help me choose: Application Data > Service Account

# Breakdown

Good question — and the answer depends on **how your service will run and who (or what) needs to access it.**

Looking at [Google’s OAuth 2.0 credential types](https://developers.google.com/identity/protocols/oauth2), here’s the breakdown relevant to your case (document + email services, mostly automation, no end-users):

---

### 🔑 Credential Types and When to Use Them

1. **OAuth 2.0 Client ID (Web application / Desktop / Mobile)**

   * Use if: You are building an **app where end-users log in with Google** (e.g., web app with “Sign in with Google”).
   * Not really your case since you don’t expect “users.”

2. **Service Account**

   * Use if: Your code (script, backend service, GitHub Action, cron job, etc.) needs to access Google APIs **without user interaction**.
   * Examples: Reading/writing Google Drive files, sending Gmail through an automated job.
   * This is usually the right fit for backend automation and GitHub Actions.
   * You generate a JSON key (careful: secure it!) and authenticate with it.

3. **API Key**

   * Use if: You’re calling a public Google API that doesn’t require user-specific permissions (like Maps APIs).
   * Not good for Drive or Gmail since they require specific user data & scopes.

---

### ✅ For your setup:

* **Document services (Google Drive, Docs API, etc.):**
  👉 A **Service Account** is the best fit. It acts like a "robot user" with its own identity. You can share folders/files with it just like you would with a real Google account.

* **Email services (Gmail API, if you’re automating email send/receive):**

  * If it’s sending emails **on behalf of yourself or a shared account** → **Service Account with domain-wide delegation** (if G Suite/Workspace admin approves).
  * If it’s just personal Gmail automation, you may need **OAuth client credentials** (end-user auth flow). Service accounts don’t work directly with consumer Gmail accounts unless delegated.

---

👉 So the decision is:

* **If you want both document + email services automated with no users involved** → Use **Service Accounts**, but note Gmail may need extra configuration if you’re not on Google Workspace.
* **If you’re only accessing your own Gmail (personal account)** → You’ll probably need an **OAuth client credential (desktop/web app flow)** and store your refresh token securely.

---

Do you want me to walk you through **step-by-step setup of a Service Account with Drive API first** (since that’s cleaner), then we can separately handle Gmail auth depending on whether you’re on Workspace or personal Gmail?