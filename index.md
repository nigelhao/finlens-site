# FinLens Privacy Policy

**Effective date: 15 July 2026**

FinLens is a personal finance app for iPhone that helps you log transactions, track budgets, organize savings pockets, split expenses with friends, and monitor your net worth. This policy explains what data FinLens handles, where it goes, and the choices you have.

The short version: **your financial data belongs to you.** We store it only so it can sync across your devices and, when you choose, be shared with your household or split groups. We don't sell it, we don't show ads, and we don't use third-party analytics or tracking.

## At a glance

| | |
|---|---|
| Ads or trackers | **None** — no ad networks, no analytics SDKs, no tracking |
| Selling your data | **Never** |
| Where data is stored | Amazon Web Services (AWS), Singapore region, encrypted in transit and at rest |
| Receipt photos & bank statements | Processed **on your device**, never uploaded |
| AI features | On-device first; short text snippets may go to a cloud model as a fallback |
| Biometrics (Face ID) | Handled entirely by iOS on your device; we never see it |

## Data we collect

### Account information
When you create an account you provide an **email address and password**. Authentication is handled by AWS Cognito; FinLens never stores your password itself. You may optionally set a **display name**, which is shown to members of your household or split groups.

### Financial data you enter
Transactions, budgets, savings pockets, net-worth accounts and their value history, recurring transaction templates, category preferences, and learned merchant rules. This data is stored on your device and synced to our server so it stays consistent across your devices and sign-ins. Each transaction records which account created it, so shared records can be attributed correctly.

### Apple Wallet transactions (optional)
If you enable Automatic Import, FinLens uses Apple's FinanceKit to read new Apple Pay / Wallet transactions **on your device**, with your explicit permission granted through iOS. Only transactions dated after you enable the feature are imported — FinLens never back-fills your history. Imported transactions become ordinary FinLens transactions and sync like anything else. You can turn this off at any time in Settings, and you can revoke access in iOS Settings.

### Receipt photos and bank statements
Receipt images (photographed, shared into the app, or picked from your library) are read using Apple's on-device text recognition. Bank statement files (CSV/PDF) are parsed on your device. **Images and statement files are never uploaded** — only the transactions you choose to save are synced.

## AI features and what leaves your device

FinLens parses natural-language entries ("kopi 2.20 yesterday") and categorizes transactions using rules and on-device Apple Intelligence first. When an entry is ambiguous, FinLens may send a **short text snippet** (the entry text or a merchant name and amount — never images, files, or your full history) to our backend, which uses a large language model hosted on AWS Bedrock to interpret it. These snippets are used only to produce the suggestion you see, are **not used to train AI models**, and are not retained by the model provider under AWS Bedrock's data-handling terms. If the cloud is unreachable, FinLens simply falls back to its built-in rules.

## Sharing features

Sharing is always opt-in, per item:

- **Household sharing.** If you join a household and mark a pocket or account as shared, its data (including its transactions or value history) is visible to household members. Your display name and creator attribution appear on shared records.
- **Split pockets.** Expenses you log in a split pocket are visible to that split's members so the group can settle up. If you leave a split, the group keeps the expenses you contributed — the settlement math depends on them. Settled splits become read-only history for everyone.

Unshared data is private to your account. Other members never see your personal transactions, budgets, or analytics.

## Where your data lives and how it's protected

- Synced data is stored in Amazon Web Services (**ap-southeast-1, Singapore**): AWS Cognito for authentication and Amazon DynamoDB for your data.
- All traffic between the app and our servers uses **TLS encryption**; data is **encrypted at rest** on AWS.
- Sign-in tokens are kept in the iOS Keychain on your device.
- The optional app lock uses Face ID / Touch ID / your passcode via iOS — biometric data never leaves your device and is never available to FinLens.
- Budget alerts are generated **locally on your device**; we do not run a push-notification service.

## Third-party services

| Service | Purpose | Personal data involved |
|---|---|---|
| AWS (Cognito, DynamoDB, Lambda, Bedrock) | Authentication, sync storage, AI fallback | Account info, synced financial data, short AI text snippets |
| Frankfurter (via our server) | Daily currency exchange rates | None — only currency codes and dates |
| Apple (FinanceKit, Vision, Apple Intelligence, Siri/Shortcuts) | On-device import, OCR, parsing, voice logging | Processed on-device under Apple's platform terms |

We do not use advertising networks, analytics providers, or crash-reporting services.

## Data retention and deletion

- **Deleting items:** deleting a transaction, pocket, or account in the app removes it from your device and from our servers on the next sync (a small deletion marker propagates the removal to your other devices, then expires).
- **Deleting your account:** go to **Settings → Account → Delete Account** in the app. This permanently deletes your login and erases all of your data from our servers — transactions, pockets, vault history, budgets, recurring templates, merchant rules, and your profile. Your device's local copy is wiped at the same time, and other devices are locked out immediately. This cannot be undone. You can also email us (address below) and we will do it for you.
- **Local data:** signing out and deleting the app removes FinLens data from your device.
- Shared and split data you contributed may remain visible to the group it was shared with, as described above — members still need it to settle up. A group left with no members is erased entirely.

## Children

FinLens is not directed at children under 13, and we do not knowingly collect data from them. If you believe a child has created an account, contact us and we will delete it.

## Changes to this policy

If we make material changes, we will update this page and the effective date above. Continued use of FinLens after a change means you accept the updated policy.

## Contact

Questions, or a data deletion request?

**Email:** nigelhao@virtuallybutter.com
