---
layout: default
title: ColdClock Privacy Policy
---

# ColdClock Privacy Policy

Last updated: **November 29, 2026**

ColdClock is published by **Tony Latree**, based in France. For privacy questions or requests, contact [tony.latree@gmail.com](mailto:tony.latree@gmail.com?subject=ColdClock%20privacy).

## Your food library and outage records

ColdClock stores your food library, product details, label notes, package states, outage times and answers to storage checks on your device. Food guidance is calculated on your device. The app's product-lookup requests do not send your library, notes, outage times or storage-check answers to a server.

The app uses a local database. It also keeps a local product cache for repeated lookups. A cached product is normally refreshed after seven days; this is a freshness limit, rather than an automatic deletion date. The cache holds up to 100 product records.

ColdClock has no account or developer-operated cloud synchronization service. Your device's operating system may include app data in backups, depending on your settings.

## Camera access

If you choose to scan a barcode, ColdClock requests camera permission and reads the barcode on your device. The app does not save or upload camera images or recordings. It uses the decoded barcode number for the product lookup described below.

You can enter a barcode or add food manually without camera access. Camera permission can be changed in your device's Settings.

## Online product lookups

When a product is not available from your saved details or a fresh local cache, ColdClock requests information from **Open Food Facts**. The request includes the barcode and an app-identification header. Like other HTTPS requests, it exposes your IP address and normal connection metadata to the receiving service.

If the result is missing or incomplete, ColdClock can send the barcode to the **ColdClock product service**, which requests additional information from **USDA FoodData Central**. This service forwards the product query using its own credentials; it does not forward your IP address, food library or storage-check answers to USDA. The service is hosted on **Railway**, whose HTTPS infrastructure processes the barcode request and connection metadata to deliver, secure and troubleshoot the service. Earlier installed builds may still use our previous HTTPS entry point through **Tailscale** while they are updated.

The ColdClock product service also uses a shared memory cache of up to 500 public product records to avoid repeating the same USDA lookup. These records contain product details and barcodes, without a user or device identifier. They are reused for up to one hour, replaced as new records are added and cleared when the service restarts. The one-hour period is a freshness limit, rather than an automatic deletion date.

These services process requests to identify products and operate, secure and troubleshoot their services. Open Food Facts also describes technical analysis and popularity measurement in its privacy policy. Such processing can include keeping request and connection logs. ColdClock does not include advertising or a behavioral analytics SDK, and does not use these requests for targeted advertising.

Relevant policies:

- [Open Food Facts privacy policy](https://world.openfoodfacts.org/privacy)
- [USDA privacy policy](https://www.usda.gov/privacy-policy)
- [Railway privacy policy](https://railway.com/legal/privacy)
- [Tailscale privacy policy](https://tailscale.com/privacy-policy)

## Retention and deletion

- **Local app data:** food records and outage information remain in the app's local storage until that storage is removed. Marking a package as consumed, discarded or removed, or removing it from an outage, can retain its history. A migration backup of earlier local records may also remain in the database.
- **Product cache:** older entries are replaced as new products are cached, subject to the 100-record limit. Refreshing a product updates its cached record.
- **Product-service logs:** the ColdClock product handler does not write a per-user search history or maintain a server-side copy of your library. Railway's technical HTTP logs can include the barcode in the request path, IP address, time, response status and client software information. External providers and network infrastructure may retain technical logs under their own policies. Open Food Facts currently lists a three-year period for visitor IP/log data in its general privacy policy; provider-specific policies govern the requests they receive.
- **Support correspondence:** if you contact us, we receive your email address, message and any attachments you choose to send. We use them to answer and follow up on your request, and retain them for that purpose and any applicable legal obligations. The support mailbox uses Gmail, subject to [Google's privacy policy](https://policies.google.com/privacy).

To remove ColdClock's on-device data on iPhone, choose **Delete App** in iOS Settings. **Offload App** preserves app data. Device backups may retain an older copy and a later restore may bring it back; manage those backups through your Apple settings. We cannot remotely read or erase the local database on your phone.

For data held in support correspondence or the ColdClock service, contact us with your request. For information held by an external service, its privacy policy explains its contact and rights process; we can help identify the relevant service. We may need enough information to locate a record, and some records may have to be retained where the law requires it.

## These support and privacy pages

These pages are hosted on **GitHub Pages**. GitHub states that it logs and stores visitors' IP addresses for security, including for visitors who are not signed in. See the [GitHub Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement). We do not add advertising, analytics scripts or a contact form to these pages.

Opening a source website or an external link is also subject to that website's privacy practices.

## Your choices and rights

You can use manual food entry and saved outage guidance without an online product lookup. You can decline or revoke camera permission. Support messages are voluntary; please send only information needed to explain the issue.

Where European data-protection law applies, the legal bases for our processing are providing the service you request and our legitimate interests in service security and answering support requests. Camera access is controlled through your device permission settings.

Depending on the law that applies to you, you may request access, correction, deletion, restriction, objection or portability of personal data we hold about you. Contact **Tony Latree** at [tony.latree@gmail.com](mailto:tony.latree@gmail.com?subject=ColdClock%20privacy). You may also complain to your local data-protection authority, including the [CNIL in France](https://www.cnil.fr/fr/plaintes).

The external services listed above may process information outside your country, including in the United States. Their policies describe their processing locations and applicable transfer protections. Contact us for questions about the recipients involved in a ColdClock request.

## Changes

We will update this page when ColdClock's data practices change and revise the date above. Material changes will also be explained through an appropriate app or update notice.

[ColdClock support](../support/) · [All apps](../../)
