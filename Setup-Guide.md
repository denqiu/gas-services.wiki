# ChatGPT

Perfect 👍 Let’s put together a minimal workflow for your use case. This will:

* Install dependencies with **pnpm**
* Run your script
* Authenticate to Google Drive using a service account

---

### 1. Set up Google API access

1. Go to [[Google Cloud Console](https://console.cloud.google.com/)](https://console.cloud.google.com/).
2. Enable **Google Drive API**.
3. Create a **Service Account** (IAM → Service Accounts → Create).
4. Download the service account JSON credentials.
5. Add the JSON file contents to GitHub secrets as `GOOGLE_CREDENTIALS`.

---

### 2. Add workflow file

Create `.github/workflows/run-script.yml` in your repo:

```yaml
name: Run Script

on:
  workflow_dispatch: # manual trigger
  schedule:
    - cron: "0 6 * * *" # optional: run every day at 6am UTC

jobs:
  run-script:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup pnpm
        uses: pnpm/action-setup@v3
        with:
          version: 9 # or latest stable

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: "pnpm"

      - name: Install dependencies
        run: pnpm install

      - name: Run script
        env:
          GOOGLE_CREDENTIALS: ${{ secrets.GOOGLE_CREDENTIALS }}
        run: |
          echo "$GOOGLE_CREDENTIALS" > credentials.json
          pnpm start
```

---

### 3. Script side (Node.js)

In your script, you’ll need something like this to load credentials:

```js
import { google } from "googleapis";
import fs from "fs";

const auth = new google.auth.GoogleAuth({
  keyFile: "credentials.json",
  scopes: ["https://www.googleapis.com/auth/drive"],
});

const drive = google.drive({ version: "v3", auth });

// Example: list files
async function listFiles() {
  const res = await drive.files.list({ pageSize: 10 });
  console.log("Files:", res.data.files);
}

listFiles().catch(console.error);
```

---

✅ Now, when you push to GitHub and run the workflow (manually or on a schedule), it will:

* Spin up a VM (free within limits)
* Install deps with pnpm
* Authenticate with Google Drive API
* Run your script

---

Do you want me to also add an example of **using Svelte + Vite** later in this workflow, or should we keep this workflow purely for scripts first?