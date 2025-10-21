# Data Model: Like Products

This document captures entities and schema considerations for the Like feature. The default
implementation for the training exercise is client-side-only likes (localStorage). Server-side
persistence is optional and documented below.

Entities

- Product (existing):
  - id: integer
  - name: string
  - description: string
  - price: integer
  - ... (existing fields)

- User (existing/optional):
  - id: integer
  - name/email: string

- Like (optional server-side entity):
  - id: integer (primary key)
  - product_id: integer (FK -> products.id)
  - user_id: integer (FK -> users.id)
  - created_at: timestamp

Validation rules

- product_id MUST reference an existing product.
- For server-side likes, (user_id, product_id) SHOULD be unique to prevent duplicates.

State transitions

- initial: not liked
- action: like -> create Like record (client-side: mark in localStorage)
- action: unlike -> delete Like record (client-side: remove key)

Migration notes (server-side)

- Add `likes` table with composite unique constraint on (user_id, product_id).
- Backfill is not required for the client-side default.
