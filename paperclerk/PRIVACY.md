# Privacy Policy — PaperClerk

**Effective Date:** November 29, 2026

**Developer:** MLOGICTECH (Modern Logic Tech Solutions)

**Contact:** [support@mlogictech.com](mailto:support@mlogictech.com)
**App Website:** https://mlt-solutions.github.io/app-legal-docs/paperclerk

This Privacy Policy applies to PaperClerk for iOS, iPadOS, macOS, Android, and Windows.

## At a glance

PaperClerk is designed to keep your library on your device on every platform,
including Windows. Optical character recognition and supported on-device AI
extraction run on your device. PaperClerk does not send your library to a
MLOGICTECH-operated server. If you turn on a sync option, PaperClerk transfers the
records and files needed for that option to the cloud account or network folder you
choose. Those copies are stored and governed by the provider you selected.

An optional on-device AI model can be downloaded on iOS, iPadOS, Android, and
Windows. Downloading it contacts the host named in section 3; reading your
documents with it does not need the internet.

PaperClerk does not require a PaperClerk account. Signing in to Google or Microsoft
is only needed when you choose a provider that uses that account for sync.

## 1. Information PaperClerk processes

### Documents and library records

When you import or create items, PaperClerk processes the files and information you
choose to add. This may include original PDFs and images; OCR text; filenames and
folder locations; vendor, date, amount, currency and document type; notes and
references; expenses, payment details and recurring commitments; filing rules,
categories, reports and related preferences. These items are stored in the app's
local database and file storage so you can organize, search, review and export your
library.

OCR and supported AI extraction are performed on the device on every platform. On
Windows, PaperClerk uses an on-device OCR engine and local models. PaperClerk does
not upload a document for OCR or AI extraction. You should review extracted
information before relying on it.

### Optional Android payment-notification capture

On Android, you may enable payment-notification capture and grant Android's
Notification Access permission. When enabled, PaperClerk checks notification text
against your capture rules and can create a local expense draft. The text and draft
remain on your device, are not sent to MLOGICTECH, and are not included in sync.
You can turn off capture or revoke Notification Access in Android settings and
delete drafts from PaperClerk. Payment-notification capture is not available on
Windows.

### Sync connection information

If you add a sync connection, PaperClerk stores the connection details needed to
recognize it on your device. These can include a provider name, account display
name or email address, folder or share location, and locally held authorization or
connection credentials. This information is not sent to MLOGICTECH. Google and
Microsoft sign-in and authorization are handled through their services; the app
uses the authorization needed to access the sync location you selected. SMB
credentials are used to connect to the network share you select, including on
Windows. MLOGICTECH does not receive these connection details on its own servers.

### Purchase status

Pro purchases are processed by the Apple App Store, Google Play, or the Microsoft
Store. PaperClerk reads the resulting entitlement status on your device to enable
the features you bought. MLOGICTECH does not receive your payment card number or
billing credentials and does not operate a purchase-validation server for PaperClerk.

## 2. Optional sync and where copies are stored

Sync is optional. You can use PaperClerk in device-only mode. Available providers
depend on your platform:

| Provider | Platforms | What PaperClerk sends |
|---|---|---|
| Apple CloudKit | iOS, iPadOS, macOS | Library records and associated document files to your private PaperClerk CloudKit database, for syncing between your Apple devices. |
| iCloud Drive mirror | iOS, iPadOS, macOS | A browseable copy of supported library files and database exports to your iCloud Drive. The mirror is not an in-app restore source. |
| Google Drive | iOS, iPadOS, macOS, Android, Windows | Sync records, database data and associated document files to the PaperClerk location in the Google Drive account you authorize. |
| OneDrive | iOS, iPadOS, macOS, Android, Windows | Sync records, database data and associated document files to the PaperClerk location in the OneDrive account you authorize. |
| SMB network share | iOS, iPadOS, macOS, Android, Windows | Sync records, database data and associated document files to the folder on the network share you select. |

Sync may include your document and expense records, commitments and payment
records, imported file contents, filing settings and related sync metadata needed
to keep your library consistent across devices. Android payment-notification raw
text and pending notification drafts are excluded. Each platform keeps a local
database and syncs portable records and files through the selected destination;
MLOGICTECH does not operate a PaperClerk sync server.

The Apple, Google, Microsoft, or network-share provider receives and stores the
copies needed for sync. Its terms, privacy policy, security controls, retention,
and account settings apply to those copies. MLOGICTECH does not control those
providers or have access to your cloud account or network share. Enable sync only
with a destination you trust and are authorized to use.

You can pause sync or switch to device-only mode in PaperClerk. Turning sync off,
disconnecting an account, or uninstalling PaperClerk does not necessarily delete
copies already written to a cloud folder, provider recycle bin, revision history,
or network backup. Remove those copies using the provider's tools if you want them
deleted. A deletion made in a synced library is propagated as supported by the
provider and connected devices; provider retention or backups may keep a copy.

## 3. Other network requests

### Optional on-device AI model download

PaperClerk can use a small open model, Qwen3 0.6B (published by Alibaba Cloud's
Qwen team under the Apache License 2.0), to read documents on your device. It is
not included in the app and is downloaded only when you choose to download it.

| Platform | What is downloaded | Downloaded from |
|---|---|---|
| iOS and iPadOS | The model file, about 475 MiB | Hugging Face (huggingface.co) |
| Android | The model file, about 475 MiB | Hugging Face (huggingface.co) |
| Windows | The model file, about 500 MiB, and the llama.cpp engine that runs it | The Ollama model registry (registry.ollama.ai) and GitHub (github.com) |
| macOS | Nothing; PaperClerk for macOS does not download a model | Not applicable |

The download request does not contain your documents, extracted text, filing
data, or account details. As with any web request, the host and its delivery
network receive standard connection information, such as your IP address and
basic device, operating system, or app identifiers, and handle it under their own
terms and privacy policies:
[Hugging Face](https://huggingface.co/privacy),
[Ollama](https://ollama.com/privacy), and
[GitHub](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement).

PaperClerk checks the downloaded files against a fixed checksum before using them.
After that, the model runs on your device without an internet connection. You can
remove it in PaperClerk's settings at any time.

Some devices also offer a model provided by the platform itself: Apple
Intelligence, managed by Apple, or Gemini Nano on some Android devices, downloaded
and managed by Android through Google. Their downloads and settings are governed
by Apple's or Google's terms.

### Currency conversion

If you use online currency conversion, PaperClerk requests a historical rate from
the selected rate source: Frankfurter or the open Currency API by fawazahmed0. The
request contains the currency pair and date, not your document, filename, amount,
or account details. Rates are cached on your device. These services may receive
standard connection information such as your IP address under their own policies.
You can use a manual exchange rate instead.

### Platform services

The app uses Apple StoreKit, Google Play Billing, or the Microsoft Store for
purchases, and the relevant Google or Microsoft authorization service when you
connect those providers. These services process information under their own terms
and privacy policies. PaperClerk does not include in-app advertising or a
third-party analytics or crash-reporting service.

## 4. Storage, security, and privacy controls

PaperClerk stores its database, imported files, settings, and any pending local
drafts in app-managed storage on your device. On Windows, local data is kept in your
user app-data folder, and documents are filed into a folder you choose on your PC
(by default, a PaperClerk folder under your Documents). The operating system's app
sandbox and the security configuration of your device apply to local data. Use a
device passcode and keep your operating system up to date.

The **Hide amounts** option masks amounts in supported parts of the app until you
unlock them. This is a display and access control; it does not encrypt the database
or original files against someone who can access the device's app storage.

Cloud providers use their own security measures. Network-share encryption depends
on the SMB server, network, and connection configuration. PaperClerk cannot
guarantee the security of a provider, server, network, or device you control.

## 5. Data deletion and retention

PaperClerk has no MLOGICTECH-hosted user account or central library to delete. You
can remove records and files in the app, clear pending local drafts, or delete the
app and its local data using your device's controls. On Windows, use **Windows:**
Settings → Apps → Installed apps → PaperClerk → Uninstall. Documents already filed
into a folder you chose remain in that folder; delete them separately if you want
them removed. Before deleting the app, export or back up anything you want to keep.

For synced data, delete the relevant PaperClerk folder or files in the provider's
service as well. Provider recycle bins, version history, snapshots, backups, and
other devices may retain copies according to that provider's settings and policies.
Keep any recovery copies you created under your own control.

## 6. Children's privacy

PaperClerk is designed for adults and is not directed to children under 13. We do
not knowingly collect children's information on MLOGICTECH-operated servers. If
you believe a child has used provider sync in a way that raises a privacy concern,
contact us and the relevant provider.

## 7. Changes to this policy

We may update this policy when PaperClerk's features or data practices change. We
will update the effective date above. The current version is available at the URL
below.

## 8. Contact

For questions about this policy, contact:

**MLOGICTECH**

**Email:** [support@mlogictech.com](mailto:support@mlogictech.com)

---

*Privacy Policy URL: https://mlt-solutions.github.io/app-legal-docs/paperclerk/PRIVACY*
