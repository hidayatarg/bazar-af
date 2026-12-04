# Bazar Privacy Policy

**Public URL:** https://hidayatarg.github.io/bazar-af/privacy.html

**Effective date:** 4 April 2026  



## 1. Who we are

Bazar (“we”, “us”) is a classifieds marketplace mobile app for posting and browsing ads (vehicles, electronics, property), primarily for use in Afghanistan. Staff moderate listings through a separate admin web app that uses the same backend.

## 2. Data we collect

### Account (optional registration)

- Display **name**
- **Phone number** (E.164; used to sign in; no email for marketplace users)
- **Password** (stored only as a secure hash, never in plain text)

### Guest use

- You may browse without an account. Before creating ads or favourites, the app obtains a **guest session** (JWT). Guest ads and favourites stay tied to that session until you register or lose the stored credentials.

### Listings you post

- Photos (1–10; re-encoded on the server)
- Category, subcategory, type (e.g. new/used or sale/rent)
- Title, description, price and currency (AFN or USD)
- Required Afghanistan **province**, optional street **address**
- Optional **contact phone** on the listing (separate from account phone)

### Favourites and profile

- Which approved ads you mark as favourites
- Language preference (English, Pashto, or Dari) stored on the device

### Technical data

- Session tokens (JWT / refresh credentials) for authentication
- Server access logs may include IP address, timestamps, and request paths (operational security)

### Device permissions

- Camera and photo library only when you choose photos for an ad
- Tokens on the device are stored in the platform secure store (SecureStore), not in ordinary app preferences

We do **not** currently use third-party advertising or analytics SDKs in the mobile app.

## 3. How we use data

- Provide and secure the marketplace (accounts, sessions, posting, favourites)
- Show **approved** ads publicly (including photos, title, price, location text, and seller name; account phone may appear as the seller key for registered sellers)
- Allow staff (**administrators and moderators**) to review, approve, reject, or remove listings and to manage staff accounts
- Enforce ownership, rate limits, and abuse prevention

## 4. Sharing

- **Public:** Only approved listings and their associated images are public. Rejected, pending, withdrawn, or sold ads are not shown on the public feed.
- **Staff:** Moderators and admins can see listing content needed for moderation, and admins manage staff accounts.
- We do **not** sell personal data.
- Hosting and infrastructure providers that run our servers may process data solely to operate the service.

## 5. Retention and deletion

- Account data and listings remain while your account exists (and listings remain in moderation history as needed for staff operations until deleted).
- **Delete account** (Profile → Settings → Delete account) permanently deletes your account record and personal data (name, phone, password hash), your listings and photos, favourites, and sessions. You are signed out immediately. The same phone number may register later as a **new** empty account.
- Guest data is lost if device credentials are cleared or the guest session cannot be restored.

## 6. Children

Bazar is not directed at children under 13. Do not create an account if you are under 13. If you believe a child has provided data, contact us so we can delete it.

## 7. Security

We use HTTPS in production, hashed passwords, server-side authorization, and re-encoded media storage. No method of transmission or storage is perfectly secure.

## 8. Changes

We may update this policy. The effective date at the top will change. Continued use after an update means you accept the revised policy. Material changes should also be reflected in the App Store / Play privacy disclosures.

## 9. Contact

For privacy questions or deletion help, use the support contact published on the Bazar App Store / Google Play listing, or contact the operator who runs this deployment.

Replace this section with a real operator email before public launch if required by your store listing.
