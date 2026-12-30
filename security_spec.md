# Security Specification: Shree Ganesh Mobile Showroom

## 1. Data Invariants
1. Public catalog collections (`products`, `brands`, `accessories`, `gallery`, `offers`, `settings`) are readable by all visitors so shoppers never need to log in.
2. All writes (`create`, `update`, `delete`) to catalog, gallery, offers, settings, and admin records require an authenticated, email-verified owner (`request.auth.token.email_verified == true` AND either bootstrapped owner email `darjihiren196@gmail.com` or an existing `/admins/{uid}` record).
3. Document IDs must match `^[a-zA-Z0-9_\-]+$` and be `<= 128` characters.
4. No shadow/unknown fields are allowed on create (`keys().hasOnly(...)`) or update (`affectedKeys().hasOnly(...)`).
5. Every string field has strict `.size()` bounds; every array field has `.size() <= MAX` and first-element type validation.
6. Timestamps (`createdAt`, `updatedAt`) are enforced against `request.time`.
7. `updatedBy` must always equal `request.auth.uid`; `createdAt` is immutable on update.
8. Private `/admins/{uid}` records cannot be self-created or listed by non-admins.
9. Default catch-all denies all unmatched paths.

## 2. Dirty Dozen Test Payloads (Expected: PERMISSION_DENIED)
1. Unauthenticated `create` on `/products/p1`.
2. Signed-in non-admin user `create` on `/products/p1`.
3. Spoofed admin email with `email_verified: false` writing to `/products/p1`.
4. Admin `create` on `/products/bad!id$` (ID poisoning).
5. Admin `create` on `/products/p1` with extra ghost field `isVerified: true`.
6. Admin `create` on `/products/p1` with `modelName` exceeding 120 chars.
7. Admin `create` on `/products/p1` with `images` array of length > 8.
8. Admin `create` on `/products/p1` with forged `updatedBy` not matching `request.auth.uid`.
9. Admin `update` on `/products/p1` modifying immutable `createdAt`.
10. Admin `update` on `/products/p1` sending `price: "free"` (wrong type).
11. Signed-in non-admin attempting `create` on `/admins/{ownUid}` (self-escalation).
12. Signed-in non-admin attempting `list` on `/admins`.
