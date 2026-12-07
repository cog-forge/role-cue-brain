---
title: Avatar Marketplace Domain
tags:
  - domain
  - avatar-marketplace
aliases:
  - Avatar Marketplace
---

# Avatar Marketplace Domain

> [!note] Implemented and merged 2026-11-16 to 2026-11-18 (PRs #155 to #158, #160, #163). Open: seller preview images (KAN-381), end-to-end acceptance (KAN-375), formal documentation (KAN-376).

Decision 26 supersedes the former Marketplace exclusion. See [[01_Domains/Avatar-Marketplace/Avatar-Marketplace-Spec|the Vietnamese MVP specification]] for scope and acceptance criteria.

Candidates and Recruiters list their own distributable avatars for Admin review, browse approved listings, and purchase a copy into their own inventory using coins. Seller retains the original and receives the full price; no fee or cash-out in MVP. Admin moderates listings, without owning an avatar inventory or wallet.

Migration 000036 adds `avatar_assets` and `avatar_listings`. `avatars.asset_id` points to the asset that holds `model_path`. No preview_path/source, purchase/entitlement table, purchase_transaction_id, or Marketplace-specific transaction columns. Existing transactions records from/to/amount/status/currency and a human-readable purchase description.

Inventory ownership grants normal use. A new purchase creates an owned avatar row atomically with buyer debit/seller credit and ledger recording. Retry never charges/grants twice. Deleting the bought avatar does not retain a free restore entitlement; a later new purchase requires a new intent/key. Seller delist/source deletion does not remove buyer rows or shared files still referenced.

Ten conceptual capabilities are agreed: seven buyer/seller capabilities and three Admin moderation capabilities. Existing inventory/setup/history are extended, not duplicated. No per-listing sales analytics, individual revoke/refund, resale, gifting, NFT or cash-out. Formal UC IDs/count remain unchanged until documentation reconciliation.

Related: [[01_Domains/Avatar-Voice/README|Avatar inventory]], [[01_Domains/Payment/README|coins/transactions]], [[03_Decisions/Product-Decisions|Decision 26]].

---

## Updates 2026-12-06 to 2026-12-07

* **3D preview (PR #226):** an active listing offers an on-demand 3D preview with camera controls and four Mixamo gestures. The preview uses an authenticated, reduced VRM; the source model stays in private storage. If the preview fails the listing image stays and checkout remains available.
* **Listing prices** are bounded by the Admin business settings (Decision 28; default 1 to 1,000,000 coins).
* **Mails (Decision 34):** listing approved, rejected, suspended and delisted notify the seller; a purchase sends a receipt to the buyer and a sold notice to the seller.
* **Known gap:** nothing in the application writes a preview image for a real user listing; only the demo seed does, so real listings show the placeholder.
