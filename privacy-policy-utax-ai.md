# UTAX AI Privacy Policy

**Last updated:** December 22, 2026
**Effective date:** October 1, 2026

This policy applies to the UTAX AI mobile application on iOS and Android.

UTAX AI is an AI-powered tax and accounting information assistant operated by
HUMBLE BEE AI, MCHJ ("we," "us," and "our").
This policy explains what information the app processes, why it is used, and the
choices available to you.

## 1. What the app does

UTAX AI lets you send tax-related questions and optional attachments to receive
AI-assisted information. The app does not replace advice from a qualified tax,
legal, or financial professional. Do not submit information you are not
comfortable sharing with the service.

## 2. Information we collect or process

The app may collect or process:

- **Account information:** when you use Google Sign-In, your name, email address,
  Google account identifier, and profile image if provided by Google. When you use
  Telegram Sign-In, your Telegram account identifier, name, username, and profile
  image if provided by Telegram. When you use Sign in with Apple, your Apple ID
  user identifier, your email address (which may be an Apple private relay
  address), and your name if you choose to share it. We also process
  authentication tokens and a UTAX AI user/account identifier to verify your
  sign-in and associate your conversations with your account. UTAX AI does not
  receive your Google, Telegram, or Apple ID password, or your Google or Telegram
  sign-in codes.
- **Phone number sign-in:** when you sign in with your phone number, we process
  the number and a one-time SMS code. The code is sent through an SMS provider in
  Uzbekistan and is used only to confirm that the number is yours.
- **Contact phone number:** after signing in, you enter a contact phone number
  with its country code to complete registration. We store this number on your
  UTAX AI account as editable contact information, and display it in your profile,
  where you can correct or change it. We check its format but do not verify
  ownership of a contact number through SMS. It is separate from your verified
  sign-in identity and is not used for advertising tracking.
- Chat messages and questions you submit.
- Photos, camera images, and files you choose to attach to a chat.
- **Voice recordings:** when you dictate a message, the voice recording is sent to
  our server to turn it into text, and our API does not store the recording.
- **Financial information you choose to submit:** for example, income, assets,
  debts, or other tax/accounting information contained in your messages or
  uploaded documents. Providing these details is optional; use general questions
  or remove identifying details when possible.
- Conversation identifiers and message history needed to display and continue
  your chats.
- Local app preferences, including selected language and appearance mode.
- Basic technical and request information processed by the UTAX AI backend, such
  as app version, device type, request metadata, and error logs.
- **Diagnostics:** crash reports and technical error information collected by
  Sentry when error reporting is enabled, including stack traces and relevant
  app/device and request context. Diagnostic information may be associated with
  account or device context; it is not used for advertising tracking.

Account details, conversations, and attachments may be linked to your UTAX AI
account. Local appearance and language preferences are stored on your device.

When provided by Google or Telegram during verified sign-in, we store your
display name and profile photo URL on your UTAX AI account to show your profile
across our clients. The backend stores the photo link, not a copy of the profile
image. The app may cache profile information and the displayed image locally.
These stored account fields are covered by the retention and deletion provisions
below.

Telegram Sign-In requests the `openid` and `profile` scopes. It does not request
your phone number or permission for the bot to message you, and does not give
UTAX AI access to your Telegram private chats or contacts.

UTAX AI does not intentionally collect payment card data, advertising identifiers,
precise location, contacts, health data, or biometric data.

## 3. Camera, photo library, and file access

The app requests access only when you choose the related action:

- **Camera:** to take a photo and attach it to a chat.
- **Photo library:** to select one or more existing images for a chat.
- **Files:** to select files through your device's system file picker.

UTAX AI does not access photos or files that you have not selected.

## 4. How we use information

We use information to:

- Authenticate users through Google, Telegram, Apple, or phone number sign-in and
  maintain their UTAX AI accounts.
- Send your question and selected attachments to the UTAX AI service.
- Create, maintain, and display your chat conversations.
- Provide tax-related AI-assisted responses.
- Store your local preferences and selected app language.
- Investigate errors, improve reliability, and protect the service from abuse.
- Respond to support, privacy, and deletion requests.

We do not sell personal information or use it for third-party advertising or
cross-app tracking.

## 5. Service providers and data sharing

UTAX AI communicates with systems and service providers needed to deliver the
chat service. Messages, attachments, and conversation identifiers may be processed
by those systems to provide, secure, maintain, and support the service.

- **Google** provides the Google Sign-In authentication service. Its independent
  processing is described in the [Google Privacy Policy](https://policies.google.com/privacy).
- **Telegram** provides the Telegram Sign-In authentication service. Its
  independent processing is described in the [Telegram Privacy Policy](https://telegram.org/privacy).
- **Apple** provides the Sign in with Apple authentication service. Its
  independent processing is described in the [Apple Privacy Policy](https://www.apple.com/legal/privacy/).
- **An SMS provider in Uzbekistan** receives your phone number and the one-time
  code to deliver the sign-in message.
- **AI and storage providers** process submitted messages, selected attachments,
  and relevant account/conversation identifiers on our behalf to provide the
  service. We do not authorize these providers to use UTAX AI user content to
  train their own models.
- **Sentry** processes crash and technical error reports on our behalf to help
  investigate failures and improve reliability when error reporting is enabled.

We may share information only with service providers operating the service, when
required by law or legal process, to protect rights and safety, or with your
consent or at your direction.

## 6. Local storage

The app may store information locally on your device, including chat metadata,
selected attachment references or copies, and app preferences. Deleting the app
removes its local storage from your device, but does not necessarily remove data
already sent to the backend service.

## 7. Data retention and deletion

We retain information only as long as reasonably needed to provide and operate the
service, comply with legal obligations, resolve disputes, and protect the service.

You can choose not to attach photos or files and can delete the app to remove its
local data. Starting with UTAX AI 1.0.7, you can request account deletion while
signed in through **Settings → Account → Delete account**, type **DELETE**, and
confirm. Once accepted, the account is disabled and you are signed out; the app
clears the account's local chat and attachment cache and sign-in credentials.
Automatic background cleanup removes profile and sign-in identifiers, contact
phone number, server-side chats and messages, uploaded attachments and extracted
text, AI memory, and user-specific vector-index copies from the live service.

An **account deletion started** confirmation means the request was accepted, not
that cleanup has finished. Cleanup retries if a service is temporarily
unavailable, and completion is confirmed only after the relevant cleanup succeeds.
Limited content-free technical records may remain to prevent pending operations
from restoring deleted data. Backups and independent provider logs are not
immediately erased by this process and remain subject to their applicable
retention requirements. No fixed completion deadline is promised.

If you cannot use in-app deletion, or want to request deletion of specific
server-side chats or attachments, contact **utaxsoliq@gmail.com**. For Google
Sign-In accounts, use the associated email address where possible. For Telegram
Sign-In accounts, include your Telegram username or account identifier so support
can verify the request. You may also request deletion of specific conversations
while keeping your account. Include enough non-sensitive information to identify
the request, such as the approximate chat date. Do not send passwords,
authentication tokens, sign-in codes, or sensitive documents.

Signing out or deleting the app alone does not delete server-side data. Contact
support for the status of a deletion request. Deleting a UTAX AI account does not
delete your Google, Telegram, or Apple account or data independently held by those
providers.

## 8. Security and international processing

We use reasonable technical and organizational safeguards to protect information
processed through UTAX AI. No method of transmission or storage is completely
secure.

Information may be processed in countries or regions where UTAX AI or its service
providers operate.

## 9. Children

UTAX AI is not intended for children. If you believe a child has provided personal
information through the app, contact us so we can review the request.

## 10. Changes to this policy

We may update this Privacy Policy from time to time. If we make material changes,
we will update the "Last updated" date and provide notice where required.

## 11. Contact

For privacy, support, deletion requests, or general questions, contact
**utaxsoliq@gmail.com**.
