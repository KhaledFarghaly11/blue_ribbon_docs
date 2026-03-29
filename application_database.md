# 📦 Database Documentation

---

## Table of Contents

- [Overview](#overview)
- [Schemas](#schemas)
- [Enum Types](#enum-types)
- [Schema: master](#schema-master)
- [Schema: branch\_a](#schema-branch_a)
  - [Academies](#academies)
  - [Access & Guest Invitations](#access--guest-invitations)
  - [Ads & Banners](#ads--banners)
  - [Amenities](#amenities)
  - [Assets & Bookings](#assets--bookings)
  - [Blog](#blog)
  - [Dining](#dining)
  - [Events](#events)
  - [Gym](#gym)
  - [Notifications](#notifications)
  - [Performance Sports](#performance-sports)
  - [Social / Friends](#social--friends)
  - [Studio / Classes](#studio--classes)
  - [Support](#support)
  - [Trainers](#trainers)
  - [Training](#training)
  - [Transactions](#transactions)

---

## Overview

| Property | Value |
|---|---|
| Database Engine | PostgreSQL 17.4 |
| Total Schemas | 3 (`master`, `branch_a`, `public`) |
| master Tables | 30 |
| branch_a Tables | 193 |
| Enum Types | 35 |
| Foreign Key Constraints | 350 |

The database follows a **multi-tenant, multi-branch** architecture:

- **`master` schema** — Shared global data: members, branches, admin users, wallets, roles, referrals.
- **`branch_a` schema** — Branch-specific operational data: all modules (dining, academies, gym, training, events, assets, studio, etc.).
- **`public` schema** — Shared enum types and utility functions.

---

## Schemas

| Schema | Purpose | Tables |
|---|---|---|
| `master` | Global/shared: members, branches, wallets, admin users, roles, referrals | 30 |
| `branch_a` | Branch-level operational data for all feature modules | 193 |
| `public` | Shared enum types & utility SQL functions | — |

---

## Enum Types

### master Enums

| Enum | Values |
|---|---|
| `enum_members_gender` | `male`, `female` |
| `enum_members_persona` | `member`, `guest`, `employee` |
| `enum_members_relationship_to_central` | `spouse`, `ex-spouse`, `child`, `step-child`, `parent`, `sibling`, `support` |

### public Enums

| Enum | Values |
|---|---|
| `amenities_ctas_type` | `phone`, `link` |
| `assets_bookings_payment_method` | `wallet`, `visa` |
| `assets_bookings_source` | `app`, `offline` |
| `assets_invitations_status` | `pending`, `accepted`, `rejected`, `cancelled` |
| `assets_rented_equipments_source` | `app`, `offline` |
| `brackets_gender` | `mixed`, `male`, `female` |
| `cancellation_modules` | `dining_order`, `guest_invitation`, `training_session`, `training_package`, `academy_subscription`, `gym`, `event`, `asset_rental` |
| `card_type` | `mastercard`, `visa`, `meeza` |
| `guest_invitation_source` | `offline`, `app` |
| `guest_ticket_payment_method` | `wallet`, `visa`, `package` |
| `guest_ticket_status` | `active`, `cancelled` |
| `media_type` | `image`, `pdf`, `video` |
| `modules_status` | `normal`, `new`, `soon` |
| `notifications_category` | `profile`, `wallet`, `access`, `dining`, `academies`, `trainings`, `assets`, `gym`, `events`, `generic`, `referrals`, `news` |
| `notifications_type` | `rating`, `reminder`, `alert`, `generic` |
| `permission` | `view`, `create`, `edit`, `delete` |
| `persona_cancelled` | `admin`, `member` |
| `rating_modules` | `dining_order`, `dining_waiter`, `training_session`, `academy_subscription`, `guest_invitation`, `event`, `gym` |
| `reactions` | `like`, `love`, `laugh`, `cry`, `angry` |
| `recurring_pattern` | `daily`, `weekly`, `monthly` |
| `training_booked_sessions_payment_method` | `wallet`, `visa`, `package` |
| `training_booked_sessions_status` | `pending`, `absent`, `attended`, `cancelled` |
| `training_bookings_source` | `app`, `offline` |
| `training_purchased_packages_payment_method` | `wallet`, `visa`, `add_on` |
| `training_purchased_packages_source` | `app`, `offline` |
| `training_settings_key` | `num_of_hours_to_be_refunded`, `min_age_to_book`, `max_active_sessions`, `max_days_to_book_in_advance` |
| `training_ux_layout` | `activity_based`, `trainer_based`, `date_based` |
| `transaction_module` | `guest_invitation`, `wallet`, `dining`, `academies`, `trainings`, `assets_rental`, `gym`, `events`, `bills` |
| `transaction_status` | `success`, `pending`, `failed` |
| `transaction_type` | `cash_in`, `cash_out`, `purchase`, `refund`, `transfer_in`, `transfer_out` |
| `transactions_payment_medium` | `app`, `qr`, `nfc` |
| `transactions_payment_method` | `wallet`, `visa` |

---

## Schema: master

Global tables shared across all branches.

### `admin_users`

> Admin portal users with role-based access control. Supports superadmin and branch-specific roles.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `name` | `varchar(255)` | ❌ | — |  |
| `email` | `varchar(255)` | ❌ | — |  |
| `password` | `varchar(255)` | ❌ | — |  |
| `phone` | `varchar(255)` | ✅ | — |  |
| `is_superadmin` | `boolean` | ❌ | `false` |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |
| `profile_image_id` | `uuid` | ✅ | — | 🔗 FK → `master.media.id` |
| `status` | `varchar` | ✅ | `'invited'` |  |
| `permissions` | `jsonb` | ❌ | `'{}'` |  |
| `accesses` | `jsonb` | ❌ | `'{}'` |  |
| `role_id` | `jsonb` | ❌ | `'[]'` |  |

### `admin_users_branches`

> Maps admin users to the branches they have access to.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `admin_user_id` | `uuid` | ❌ | — | 🔗 FK → `master.admin_users.id` |
| `branch_id` | `uuid` | ❌ | — | 🔗 FK → `master.branches.id` |
| `allow_access` | `boolean` | ❌ | `true` |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `admin_users_roles`

> Junction table assigning roles to admin users.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `admin_user_id` | `uuid` | ❌ | — | 🔗 FK → `master.admin_users.id` |
| `role_id` | `uuid` | ❌ | — | 🔗 FK → `master.role.id` |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `admins_password_resets`

> Tracks password reset tokens for admin users.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |

### `authentications`

> Stores authentication tokens or sessions for members.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |

### `branches`

> Top-level branch entities representing physical club locations.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `image_id` | `uuid` | ❌ | — | 🔗 FK → `master.media.id` |
| `key` | `varchar(255)` | ❌ | — |  |
| `name` | `varchar(255)` | ❌ | — |  |
| `description` | `text` | ❌ | — |  |
| `is_active` | `boolean` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |
| `odoo_id` | `varchar` | ✅ | — |  |

### `branches_configurations`

> Key-value configuration settings scoped to a specific branch.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `branch_id` | `uuid` | ❌ | — | 🔗 FK → `master.branches.id` |
| `key` | `varchar(255)` | ❌ | — |  |
| `value` | `varchar(255)` | ❌ | — |  |
| `is_active` | `boolean` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `cancellation_reasons`

> Predefined cancellation reason texts per module (dining, gym, training, etc.).

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `cancellation_module` | `varchar(255)` | ❌ | — |  |
| `reason` | `varchar(255)` | ❌ | — |  |
| `is_active` | `boolean` | ❌ | `false` |  |
| `sequence` | `float8` | ❌ | — |  |
| `translations` | `jsonb` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `club_settings`

> Global club-level settings stored as key-value pairs.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `key` | `varchar(255)` | ❌ | — |  |
| `value` | `varchar(255)` | ❌ | — |  |
| `is_active` | `boolean` | ❌ | `true` |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `edit_reasons`

> Predefined reasons used when editing bookings or records.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `edit_module` | `varchar` | ❌ | — |  |
| `reason` | `varchar` | ❌ | — |  |
| `is_active` | `boolean` | ❌ | `false` |  |
| `sequence` | `integer` | ❌ | — |  |
| `translations` | `jsonb` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | — |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `interests`

> Member interest tags (e.g. swimming, yoga) linked to interest categories.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `interest_category_id` | `uuid` | ❌ | — | 🔗 FK → `master.interests_categories.id` |
| `name` | `varchar(255)` | ❌ | — |  |
| `is_active` | `boolean` | ❌ | `false` |  |
| `sequence` | `float8` | ❌ | — |  |
| `translations` | `json` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `interests_categories`

> Categories grouping related member interests.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `name` | `varchar(255)` | ❌ | — |  |
| `is_active` | `boolean` | ❌ | `false` |  |
| `sequence` | `float8` | ❌ | — |  |
| `translations` | `json` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `languages`

> Supported languages for localization across the platform.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `language_code` | `varchar(255)` | ❌ | — |  |
| `is_active` | `boolean` | ❌ | `false` |  |
| `is_default` | `boolean` | ❌ | `false` |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |
| `language_name` | `varchar` | ✅ | — |  |

### `low_rating_reasons`

> Predefined reasons a member can select when submitting a low rating.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `rating_module` | `varchar(255)` | ❌ | — |  |
| `reason` | `varchar(255)` | ❌ | — |  |
| `is_active` | `boolean` | ❌ | `false` |  |
| `sequence` | `float8` | ❌ | — |  |
| `translations` | `jsonb` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `media`

> Central media asset store for images, PDFs, and videos used throughout the platform.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `url` | `varchar(255)` | ❌ | — |  |
| `key` | `varchar(255)` | ❌ | — |  |
| `type` | `varchar(255)` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `members`

> Core member registry. Stores personal info, membership type, persona, access credentials, and family relationships.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `odoo_id` | `varchar(255)` | ✅ | — |  |
| `membership_id` | `varchar(255)` | ✅ | — |  |
| `is_testing` | `boolean` | ❌ | — |  |
| `full_name` | `varchar(255)` | ✅ | — |  |
| `first_name` | `varchar(255)` | ✅ | — |  |
| `last_name` | `varchar(255)` | ✅ | — |  |
| `gender` | `varchar(255)` | ✅ | — |  |
| `date_of_birth` | `date` | ✅ | — |  |
| `height` | `numeric(8,2)` | ✅ | — |  |
| `weight` | `numeric(8,2)` | ✅ | — |  |
| `phone` | `varchar(255)` | ✅ | — |  |
| `email` | `varchar(255)` | ✅ | — |  |
| `persona` | `varchar(255)` | ❌ | — |  |
| `membership_finalized_date` | `timestamp` | ✅ | — |  |
| `membership_renewed_date` | `timestamp` | ✅ | — |  |
| `membership_type` | `varchar(255)` | ✅ | — |  |
| `central_member_id` | `uuid` | ✅ | — | 🔗 FK → `master.members.id` |
| `relationship_to_central` | `varchar(255)` | ✅ | — |  |
| `second_parent_id` | `uuid` | ✅ | — | 🔗 FK → `master.members.id` |
| `settings` | `jsonb` | ❌ | `'{}'` |  |
| `access_client_id` | `varchar(255)` | ✅ | — |  |
| `access_pass_id` | `varchar(255)` | ✅ | — |  |
| `access_pass_reference` | `varchar(255)` | ✅ | — |  |
| `access_rfid_number` | `varchar(255)` | ✅ | — |  |
| `one_signal_id` | `varchar(255)` | ✅ | — |  |
| `mixpanel_id` | `varchar(255)` | ✅ | — |  |
| `archived` | `boolean` | ✅ | — |  |
| `allow_access_to_app` | `boolean` | ❌ | — |  |
| `allow_access_to_gate` | `boolean` | ❌ | — |  |
| `translations` | `jsonb` | ❌ | `'{}'` |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |
| `cequens_check_code` | `varchar` | ✅ | — |  |
| `device_id` | `varchar` | ✅ | — |  |
| `profile_image_id` | `uuid` | ✅ | — | 🔗 FK → `master.media.id` |

### `members_branches`

> Maps members to branches, with a flag indicating their default branch.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `member_id` | `uuid` | ❌ | — | 🔗 FK → `master.members.id` |
| `branch_id` | `uuid` | ❌ | — | 🔗 FK → `master.branches.id` |
| `is_default` | `boolean` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `members_interests`

> Junction table recording which interests a member has selected.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `member_id` | `uuid` | ❌ | — | 🔗 FK → `master.members.id` |
| `interest_id` | `uuid` | ❌ | — | 🔗 FK → `master.interests.id` |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `onboarding_screens`

> Content for the app onboarding flow (images and text per screen).

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `title` | `varchar(255)` | ❌ | — |  |
| `description` | `text` | ❌ | — |  |
| `image_id` | `uuid` | ❌ | — | 🔗 FK → `master.media.id` |
| `is_active` | `boolean` | ❌ | `false` |  |
| `sequence` | `float8` | ❌ | — |  |
| `translations` | `jsonb` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `permissions`

> Granular permission definitions (view, create, edit, delete) for admin access control.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |
| `module` | `varchar` | ❌ | — |  |
| `page` | `varchar` | ❌ | — |  |
| `action` | `varchar` | ❌ | — |  |

### `referrals`

> Records referral relationships between members and tracks associated awards.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `referred_by` | `uuid` | ❌ | — | 🔗 FK → `master.members.id` |
| `referral` | `uuid` | ❌ | — | 🔗 FK → `master.members.id` |
| `status` | `varchar(255)` | ❌ | `'pending'` |  |
| `referral_award_id` | `uuid` | ✅ | — | 🔗 FK → `master.referrals_awards.id` |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `referrals_awards`

> Wallet credit awards granted to members upon reaching referral milestones.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `root_member_id` | `uuid` | ❌ | — | 🔗 FK → `master.members.id` |
| `referrals_tier` | `uuid` | ❌ | — | 🔗 FK → `master.referrals_tiers.id` |
| `discount_percentage` | `integer` | ❌ | — |  |
| `expiry_date` | `date` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `referrals_settings`

> Configuration settings governing the referral program behavior.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `key` | `varchar(255)` | ❌ | — |  |
| `value` | `varchar(255)` | ❌ | — |  |
| `is_active` | `boolean` | ❌ | `true` |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `referrals_tiers`

> Defines referral tier thresholds and corresponding award amounts.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `name` | `varchar(255)` | ❌ | — |  |
| `description` | `text` | ❌ | — |  |
| `color` | `varchar(255)` | ❌ | — |  |
| `referrals_goal` | `integer` | ❌ | — |  |
| `discount_percentage` | `integer` | ❌ | — |  |
| `is_active` | `boolean` | ❌ | — |  |
| `sequence` | `float8` | ❌ | — |  |
| `translations` | `json` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `role`

> Admin roles scoped to a branch, used to group permissions.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `branch_id` | `uuid` | ❌ | — | 🔗 FK → `master.branches.id` |
| `name` | `varchar(255)` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `role_permissions`

> Junction table linking roles to their permitted actions.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `role_id` | `uuid` | ❌ | — | 🔗 FK → `master.role.id` |
| `module` | `varchar(255)` | ✅ | — |  |
| `page` | `varchar(255)` | ✅ | — |  |
| `permission` | `varchar(255)` | ✅ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |
| `permission_id` | `uuid` | ❌ | — | 🔗 FK → `master.permissions.id` |

### `wallets`

> Member digital wallets holding balance, PIN, QR/NFC identifiers, and activation state.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `member_id` | `uuid` | ❌ | — | 🔗 FK → `master.members.id` |
| `wallet_id` | `varchar(255)` | ❌ | — |  |
| `wallet_badge` | `varchar(255)` | ❌ | — |  |
| `wallet_rfid` | `varchar(255)` | ✅ | — |  |
| `qr_code_string` | `text` | ✅ | — |  |
| `balance` | `numeric(8,2)` | ❌ | — |  |
| `pin` | `varchar(255)` | ✅ | — |  |
| `pinless_limit` | `numeric(8,2)` | ❌ | `'0'` |  |
| `is_user_activated` | `boolean` | ❌ | `false` |  |
| `is_admin_activated` | `boolean` | ❌ | `false` |  |
| `is_parent_permitted` | `boolean` | ❌ | `false` |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `wallets_saved_cards`

> Saved payment cards (tokenized) linked to a member wallet.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `wallet_id` | `uuid` | ❌ | — | 🔗 FK → `master.wallets.id` |
| `masked_card` | `varchar(255)` | ❌ | — |  |
| `token` | `varchar(255)` | ❌ | — |  |
| `card_type` | `varchar(255)` | ❌ | — |  |
| `is_default` | `boolean` | ❌ | `false` |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `wallets_settings`

> Global wallet feature settings as key-value pairs.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `key` | `varchar(255)` | ❌ | — |  |
| `value` | `varchar(255)` | ❌ | — |  |
| `is_active` | `boolean` | ❌ | `true` |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `wallets_spending_limits`

> Daily/weekly/monthly spending limits set by a parent or admin on a member's wallet.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `limited_by` | `uuid` | ❌ | — | 🔗 FK → `master.members.id` |
| `limited_for` | `uuid` | ❌ | — | 🔗 FK → `master.members.id` |
| `daily` | `numeric(8,2)` | ✅ | — |  |
| `weekly` | `numeric(8,2)` | ✅ | — |  |
| `monthly` | `numeric(8,2)` | ✅ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

---

## Schema: branch\_a

Branch-specific operational tables, organized by feature module.

## Academies

### `academies`

> Academy entities (sports academies, clubs) with branding, contact, and policy content.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `academy_type_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.academies_types.id` |
| `odoo_id` | `varchar(255)` | ❌ | — |  |
| `merchant_username` | `varchar(255)` | ❌ | — |  |
| `name` | `varchar(255)` | ❌ | — |  |
| `description` | `text` | ❌ | — |  |
| `image_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.media.id` |
| `contact_phone` | `varchar(255)` | ✅ | — |  |
| `is_testing` | `boolean` | ❌ | `true` |  |
| `is_active` | `boolean` | ❌ | `false` |  |
| `sequence` | `float8` | ❌ | — |  |
| `rules_regulations` | `text` | ✅ | — |  |
| `liability_form` | `text` | ✅ | — |  |
| `cancellation_policy` | `text` | ✅ | — |  |
| `settings` | `jsonb` | ❌ | — |  |
| `translations` | `jsonb` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `academies_assessments_cancellations`

> Cancellation records for assessment slot bookings.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `booked_assessment_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.academies_booked_assessments.id` |
| `persona_cancelled` | `varchar(255)` | ❌ | — |  |
| `cancelled_by` | `uuid` | ❌ | — |  |
| `cancellation_reason` | `text` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `academies_assessments_slots`

> Scheduled assessment time slots for academy programs.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `academy_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.academies.id` |
| `trainer_id` | `uuid` | ✅ | — | 🔗 FK → `branch_a.academies_trainers.id` |
| `asset_id` | `uuid` | ✅ | — | 🔗 FK → `branch_a.academies_assets.id` |
| `assessment_date` | `date` | ❌ | — |  |
| `start_time` | `time(0) without time zone` | ❌ | — |  |
| `end_time` | `time(0) without time zone` | ❌ | — |  |
| `min_age` | `integer` | ✅ | — |  |
| `max_age` | `integer` | ✅ | — |  |
| `gender` | `varchar(255)` | ❌ | — |  |
| `capacity` | `integer` | ❌ | — |  |
| `is_active` | `boolean` | ❌ | `false` |  |
| `is_cancelled` | `boolean` | ❌ | — |  |
| `reason` | `text` | ✅ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |
| `available_capacity` | `integer` | ✅ | — |  |
| `min_birth_date` | `date` | ✅ | — |  |
| `max_birth_date` | `date` | ✅ | — |  |
| `age_restriction_type` | `varchar` | ❌ | — |  |

### `academies_assets`

> Assets (e.g. courts, equipment) linked to academies.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `asset_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.assets.id` |
| `academy_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.academies.id` |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `academies_attendance`

> Attendance records for academy program sessions.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `session_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.academies_sessions.id` |
| `member_id` | `uuid` | ❌ | — |  |
| `status` | `varchar(255)` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `academies_auto_renewals`

> Tracks automatic renewal configurations for academy subscriptions.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `old_booking_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.academies_bookings.id` |
| `new_booking_id` | `uuid` | ✅ | — | 🔗 FK → `branch_a.academies_bookings.id` |
| `status` | `varchar(255)` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ❌ | — |  |
| `deleted_at` | `timestamptz` | ❌ | — |  |

### `academies_booked_assessments`

> Members booked into assessment slots for academy enrollment.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `assessment_slot_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.academies_assessments_slots.id` |
| `booked_by` | `uuid` | ❌ | — | 🔗 FK → `master.members.id` |
| `booked_for` | `uuid` | ❌ | — | 🔗 FK → `master.members.id` |
| `source` | `varchar(255)` | ❌ | — |  |
| `assessed_by` | `uuid` | ✅ | — | 🔗 FK → `branch_a.trainers.id` |
| `results` | `text` | ✅ | — |  |
| `report_attachment_id` | `uuid` | ✅ | — | 🔗 FK → `branch_a.media.id` |
| `status` | `varchar(255)` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `academies_booked_session_templates`

> Session templates linked to a subscription booking (days/times).

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `session_template_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.academies_sessions_templates.id` |
| `booked_subscription_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.academies_bookings.id` |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `academies_bookings`

> Subscription-based academy program bookings including payment, dates, and renewal info.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `booked_by` | `uuid` | ❌ | — | 🔗 FK → `master.members.id` |
| `booked_for` | `uuid` | ❌ | — | 🔗 FK → `master.members.id` |
| `group_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.academies_programs_groups.id` |
| `subscription_plan_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.academies_subscription_plans.id` |
| `source` | `varchar(255)` | ❌ | — |  |
| `joining_date` | `date` | ❌ | — |  |
| `expiry_date` | `date` | ❌ | — |  |
| `cut_off_date` | `date` | ❌ | — |  |
| `subtotal` | `numeric(8,2)` | ❌ | — |  |
| `discount` | `numeric(8,2)` | ❌ | — |  |
| `total` | `numeric(8,2)` | ❌ | — |  |
| `payment_method` | `varchar(255)` | ❌ | — |  |
| `transaction_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.transactions.id` |
| `is_auto_renewals_allowed` | `boolean` | ❌ | `false` |  |
| `previous_plan_id` | `uuid` | ✅ | — | 🔗 FK → `branch_a.academies_bookings.id` |
| `is_cancelled` | `boolean` | ❌ | `false` |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `academies_cancellation_requests`

> Cancellation requests submitted for academy bookings, with refund tracking.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `booking_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.academies_bookings.id` |
| `requested_by` | `uuid` | ❌ | — |  |
| `requested_for` | `uuid` | ❌ | — | 🔗 FK → `master.members.id` |
| `source` | `varchar(255)` | ❌ | — |  |
| `cancellation_reason_id` | `uuid` | ✅ | — | 🔗 FK → `master.cancellation_reasons.id` |
| `handled_by` | `uuid` | ✅ | — |  |
| `status` | `varchar(255)` | ❌ | `'pending'` |  |
| `refunded_amount` | `numeric(8,2)` | ❌ | `'0'` |  |
| `refund_transaction_id` | `uuid` | ✅ | — | 🔗 FK → `branch_a.transactions.id` |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |
| `reason` | `text` | ❌ | — |  |

### `academies_dropin_cancellations`

> Cancellation records for drop-in trial sessions.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `booked_dropin_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.academies_dropin_trials.id` |
| `persona_cancelled` | `varchar(255)` | ❌ | — |  |
| `cancelled_by` | `uuid` | ❌ | — |  |
| `cancellation_reason` | `text` | ❌ | — |  |
| `refunded_amount` | `numeric(8,2)` | ❌ | — |  |
| `refund_transaction_id` | `uuid` | ✅ | — | 🔗 FK → `branch_a.transactions.id` |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `academies_dropin_trials`

> Drop-in or trial session bookings for academy programs.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `booked_by` | `uuid` | ❌ | — | 🔗 FK → `master.members.id` |
| `booked_for` | `uuid` | ❌ | — | 🔗 FK → `master.members.id` |
| `program_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.academies_programs.id` |
| `session_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.academies_sessions.id` |
| `source` | `varchar(255)` | ❌ | — |  |
| `subtotal` | `float8` | ❌ | — |  |
| `discount` | `float8` | ❌ | — |  |
| `total` | `float8` | ❌ | — |  |
| `payment_method` | `varchar(255)` | ✅ | — |  |
| `transaction_id` | `uuid` | ✅ | — | 🔗 FK → `branch_a.transactions.id` |
| `status` | `varchar(255)` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `academies_edit_requests`

> Requests to move a member from one program group to another.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `booking_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.academies_bookings.id` |
| `requested_by` | `uuid` | ❌ | — | 🔗 FK → `master.members.id` |
| `requested_to` | `uuid` | ❌ | — | 🔗 FK → `master.members.id` |
| `source` | `varchar(255)` | ❌ | `'app'` |  |
| `old_group_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.academies_programs_groups.id` |
| `requested_group_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.academies_programs_groups.id` |
| `edit_reason` | `text` | ❌ | — |  |
| `handled_by` | `uuid` | ✅ | — | 🔗 FK → `master.admin_users.id` |
| `status` | `varchar(255)` | ❌ | `'pending'` |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `academies_eligibility_bypass`

> Records admin overrides allowing members to bypass program eligibility rules.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `program_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.academies_programs.id` |
| `member_id` | `uuid` | ❌ | — | 🔗 FK → `master.members.id` |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `academies_events`

> Events created within an academy (competitions, showcases, etc.).

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `program_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.academies_programs.id` |
| `group_id` | `uuid` | ✅ | — | 🔗 FK → `branch_a.academies_programs_groups.id` |
| `image_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.media.id` |
| `name` | `varchar(255)` | ❌ | — |  |
| `description` | `text` | ❌ | — |  |
| `type` | `varchar(255)` | ❌ | — |  |
| `date` | `date` | ❌ | — |  |
| `attendance_deadline` | `date` | ❌ | — |  |
| `start_time` | `time(0) without time zone` | ❌ | — |  |
| `end_time` | `time(0) without time zone` | ❌ | — |  |
| `asset_id` | `uuid` | ✅ | — | 🔗 FK → `branch_a.assets.id` |
| `location` | `varchar(255)` | ❌ | — |  |
| `trainer_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.trainers.id` |
| `is_active` | `boolean` | ❌ | — |  |
| `translations` | `jsonb` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `academies_events_responses`

> Member RSVP responses to academy events.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `event_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.academies_events.id` |
| `member_id` | `uuid` | ❌ | — |  |
| `response` | `varchar(255)` | ❌ | — |  |
| `status` | `varchar(255)` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `academies_gallery`

> Gallery images associated with an academy.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `academy_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.academies.id` |
| `media_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.media.id` |
| `is_active` | `boolean` | ❌ | `false` |  |
| `sequence` | `integer` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `academies_groups_plans`

> Links subscription plans to academy program groups.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `group_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.academies_programs_groups.id` |
| `subscription_plan_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.academies_subscription_plans.id` |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `academies_program_unlocks`

> Records when a locked program is unlocked for a specific member.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `member_id` | `uuid` | ❌ | — | 🔗 FK → `master.members.id` |
| `program_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.academies_programs.id` |
| `booked_assessment_id` | `uuid` | ✅ | — | 🔗 FK → `branch_a.academies_booked_assessments.id` |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `academies_programs`

> Programs offered by an academy (e.g. beginner swimming, advanced tennis).

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `academy_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.academies.id` |
| `image_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.media.id` |
| `name` | `varchar(255)` | ❌ | — |  |
| `description` | `text` | ❌ | — |  |
| `type_id` | `uuid` | ✅ | — | 🔗 FK → `branch_a.academies_programs_types.id` |
| `level_id` | `uuid` | ✅ | — | 🔗 FK → `branch_a.academies_programs_levels.id` |
| `gender` | `varchar(255)` | ❌ | — |  |
| `age_restriction_type` | `varchar(255)` | ❌ | — |  |
| `min_age` | `integer` | ✅ | — |  |
| `max_age` | `integer` | ✅ | — |  |
| `min_birth_date` | `date` | ✅ | — |  |
| `max_birth_date` | `date` | ✅ | — |  |
| `whatsapp_group_link` | `varchar(255)` | ✅ | — |  |
| `is_locked` | `boolean` | ❌ | `true` |  |
| `is_active` | `boolean` | ❌ | `false` |  |
| `sequence` | `float8` | ❌ | — |  |
| `subscription_type` | `varchar(255)` | ❌ | — |  |
| `settings` | `jsonb` | ❌ | — |  |
| `translations` | `jsonb` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |
| `banner_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.media.id` |

### `academies_programs_gallery`

> Gallery images for a specific academy program.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `program_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.academies_programs.id` |
| `media_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.media.id` |
| `is_active` | `boolean` | ❌ | `false` |  |
| `sequence` | `float8` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `academies_programs_groups`

> Subgroups within a program season (e.g. Mon/Wed group, age band).

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `season_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.academies_programs_seasons.id` |
| `name` | `varchar(255)` | ❌ | — |  |
| `description` | `varchar(255)` | ❌ | — |  |
| `capacity` | `integer` | ❌ | — |  |
| `is_active` | `boolean` | ❌ | — |  |
| `sequence` | `float8` | ❌ | — |  |
| `scheduling_type` | `varchar(255)` | ❌ | — |  |
| `must_choose_sessions` | `integer` | ✅ | — |  |
| `translations` | `jsonb` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |
| `available_capacity` | `integer` | ❌ | — |  |

### `academies_programs_levels`

> Skill/age levels defined for an academy program.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `sequence` | `float8` | ❌ | — |  |
| `name` | `varchar(255)` | ❌ | — |  |
| `description` | `text` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `academies_programs_seasons`

> Seasonal periods (e.g. Fall 2024) that structure program scheduling.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `program_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.academies_programs.id` |
| `name` | `varchar(255)` | ❌ | — |  |
| `start_date` | `date` | ❌ | — |  |
| `end_date` | `date` | ❌ | — |  |
| `open_registration_date` | `timestamp` | ❌ | — |  |
| `close_registration_date` | `timestamp` | ❌ | — |  |
| `is_active` | `boolean` | ❌ | `false` |  |
| `translations` | `jsonb` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |
| `is_visible` | `boolean` | ❌ | — |  |

### `academies_programs_types`

> Program type classifications (e.g. competitive, recreational).

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `name` | `varchar(255)` | ❌ | — |  |
| `description` | `text` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `academies_sessions`

> Individual sessions held for an academy program group.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `session_template_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.academies_sessions_templates.id` |
| `session_date` | `date` | ❌ | — |  |
| `start_time` | `time(0) without time zone` | ❌ | — |  |
| `end_time` | `time(0) without time zone` | ❌ | — |  |
| `used_drop_in` | `integer` | ❌ | `0` |  |
| `status` | `varchar(255)` | ❌ | — |  |
| `reason` | `text` | ✅ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `academies_sessions_cancellation`

> Cancellation records for individual academy sessions.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `session_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.academies_sessions.id` |
| `cancelled_by` | `uuid` | ❌ | — |  |
| `reason` | `text` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `academies_sessions_templates`

> Recurring session schedule templates defining weekday and time patterns.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `group_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.academies_programs_groups.id` |
| `name` | `varchar(255)` | ❌ | — |  |
| `week_day` | `smallint` | ❌ | — |  |
| `start_time` | `time(0) without time zone` | ❌ | — |  |
| `end_time` | `time(0) without time zone` | ❌ | — |  |
| `recurring_frequency` | `bigint` | ❌ | — |  |
| `recurring_from` | `date` | ❌ | — |  |
| `recurring_till` | `date` | ❌ | — |  |
| `is_dropin_allowed` | `boolean` | ❌ | `false` |  |
| `is_free_trial_allowed` | `boolean` | ❌ | `false` |  |
| `drop_in_price` | `numeric(8,2)` | ❌ | `'0'` |  |
| `drop_in_capacity` | `integer` | ❌ | `0` |  |
| `is_active` | `boolean` | ❌ | `false` |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |
| `trainer_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.academies_trainers.id` |
| `asset_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.academies_assets.id` |

### `academies_settings`

> Configuration settings for a specific academy.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `key` | `varchar(255)` | ❌ | — |  |
| `value` | `varchar(255)` | ❌ | — |  |
| `is_active` | `boolean` | ❌ | `true` |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `academies_subscription_plans`

> Pricing and duration plans available for academy program subscriptions.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `odoo_id` | `varchar(255)` | ✅ | — |  |
| `name` | `varchar(255)` | ❌ | — |  |
| `description` | `text` | ❌ | — |  |
| `duration_type` | `varchar(255)` | ❌ | — |  |
| `duration_amount` | `integer` | ❌ | — |  |
| `price` | `numeric(8,2)` | ❌ | — |  |
| `discounted_price` | `numeric(8,2)` | ✅ | — |  |
| `save_percentage` | `numeric` | ✅ | — |  |
| `is_active` | `boolean` | ❌ | `false` |  |
| `sequence` | `float8` | ❌ | — |  |
| `is_freezing_allowed` | `boolean` | ❌ | `false` |  |
| `settings` | `jsonb` | ❌ | — |  |
| `translations` | `jsonb` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `academies_subscriptions_freezes`

> Freeze periods applied to active academy subscriptions.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `booking_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.academies_bookings.id` |
| `start_date` | `date` | ❌ | — |  |
| `end_date` | `date` | ❌ | — |  |
| `days_duration` | `integer` | ❌ | — |  |
| `is_cancelled` | `boolean` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `academies_subscriptions_packages`

> Add-on packages bundled with academy subscription plans.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `subscription_plan_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.academies_subscription_plans.id` |
| `package_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.training_packages.id` |
| `is_extra` | `boolean` | ❌ | `false` |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `academies_subscriptions_ratings`

> Member ratings submitted for their academy subscription experience.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `booked_subscription_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.academies_bookings.id` |
| `member_id` | `uuid` | ❌ | — | 🔗 FK → `master.members.id` |
| `rating` | `integer` | ❌ | — |  |
| `review` | `text` | ✅ | — |  |
| `other_review` | `text` | ✅ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `academies_trainers`

> Trainers assigned to academy programs.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `trainer_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.trainers.id` |
| `academy_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.academies.id` |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `academies_trainers_ratings`

> Ratings given to trainers within an academy context.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `booked_subscription_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.academies_bookings.id` |
| `member_id` | `uuid` | ❌ | — | 🔗 FK → `master.members.id` |
| `trainer_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.trainers.id` |
| `rating` | `bigint` | ❌ | — |  |
| `review` | `text` | ✅ | — |  |
| `other_review` | `text` | ✅ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `academies_types`

> Top-level academy type categories (e.g. swimming, football).

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `image_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.media.id` |
| `name` | `varchar(255)` | ❌ | — |  |
| `description` | `text` | ❌ | — |  |
| `is_active` | `boolean` | ❌ | — |  |
| `sequence` | `float8` | ❌ | — |  |
| `translations` | `jsonb` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `academies_waiting_requests`

> Members on a waiting list for a full academy program group.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `joined_by` | `uuid` | ❌ | — | 🔗 FK → `master.members.id` |
| `joined_for` | `uuid` | ❌ | — | 🔗 FK → `master.members.id` |
| `group_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.academies_programs_groups.id` |
| `notified_at` | `timestamptz` | ✅ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `academies_waiting_sessions`

> Waiting list entries for individual academy sessions.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `waiting_request_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.academies_waiting_requests.id` |
| `session_template_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.academies_sessions_templates.id` |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

---

## Access & Guest Invitations

### `access_guest_ticket_types`

> Defines the types of guest tickets available (e.g. day pass, weekend pass).

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `name` | `varchar(255)` | ❌ | — |  |
| `default_price` | `numeric(8,2)` | ❌ | — |  |
| `day_prices` | `jsonb` | ❌ | — |  |
| `specific_price` | `jsonb` | ❌ | — |  |
| `disabled_dates` | `jsonb` | ❌ | — |  |
| `is_active` | `boolean` | ❌ | `false` |  |
| `sequence` | `float8` | ❌ | — |  |
| `translations` | `jsonb` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `access_guests_invitations`

> Guest invitations sent by members to bring guests into the club.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `source` | `varchar(255)` | ❌ | — |  |
| `member_id` | `uuid` | ❌ | — | 🔗 FK → `master.members.id` |
| `visit_date` | `date` | ❌ | — |  |
| `subtotal` | `numeric(8,2)` | ❌ | — |  |
| `discount` | `numeric(8,2)` | ❌ | — |  |
| `total` | `numeric(8,2)` | ❌ | — |  |
| `transaction_id` | `uuid` | ✅ | — | 🔗 FK → `branch_a.transactions.id` |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `access_guests_tickets`

> Purchased or issued guest access tickets with payment and status tracking.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `booking_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.access_guests_invitations.id` |
| `ticket_type_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.access_guest_ticket_types.id` |
| `guest_name` | `varchar(255)` | ❌ | — |  |
| `guest_phone` | `varchar(255)` | ❌ | — |  |
| `pass_id` | `varchar(255)` | ❌ | — |  |
| `pass_reference` | `varchar(255)` | ❌ | — |  |
| `payment_method` | `varchar(255)` | ❌ | — |  |
| `price` | `numeric(8,2)` | ❌ | — |  |
| `status` | `varchar(255)` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `access_invitations_balances`

> Tracks remaining invitation quota balances per member.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `root_member_id` | `uuid` | ❌ | — | 🔗 FK → `master.members.id` |
| `invitations_balance` | `integer` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `access_invitations_cancellations`

> Cancellation records for guest invitations.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `access_guest_ticket_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.access_guests_tickets.id` |
| `persona_cancelled` | `varchar(255)` | ❌ | — |  |
| `cancelled_by` | `uuid` | ❌ | — |  |
| `cancellation_reason` | `text` | ❌ | — |  |
| `refunded_amount` | `numeric(8,2)` | ❌ | — |  |
| `refund_transaction_id` | `uuid` | ✅ | — | 🔗 FK → `branch_a.transactions.id` |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `access_settings`

> Configuration settings for the access & guest invitation module.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `key` | `varchar(255)` | ❌ | — |  |
| `value` | `varchar(255)` | ❌ | — |  |
| `is_active` | `boolean` | ❌ | `true` |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

---

## Ads & Banners

### `ads_home_banners`

> Promotional banner ads displayed on the app home screen.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `title` | `varchar(255)` | ❌ | — |  |
| `image_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.media.id` |
| `is_redirected` | `boolean` | ❌ | `true` |  |
| `redirection_url` | `varchar(255)` | ✅ | — |  |
| `is_active` | `boolean` | ❌ | `false` |  |
| `sequence` | `float8` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `ads_home_highlights`

> Highlighted content cards shown on the app home screen.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `title` | `varchar(255)` | ❌ | — |  |
| `image_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.media.id` |
| `is_active` | `boolean` | ❌ | `false` |  |
| `sequence` | `float8` | ❌ | — |  |
| `translations` | `jsonb` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `ads_home_stories`

> Short-lived story-format ads shown on the home screen.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `highlight_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.ads_home_highlights.id` |
| `title` | `varchar(255)` | ❌ | — |  |
| `description` | `text` | ❌ | — |  |
| `media_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.media.id` |
| `is_active` | `boolean` | ❌ | `false` |  |
| `sequence` | `float8` | ❌ | — |  |
| `first_cta_active` | `boolean` | ❌ | `false` |  |
| `first_cta_in_app` | `boolean` | ❌ | `false` |  |
| `first_cta_redirection_url` | `varchar(255)` | ✅ | — |  |
| `second_cta_active` | `boolean` | ❌ | `false` |  |
| `second_cta_in_app` | `boolean` | ❌ | `false` |  |
| `second_cta_redirection_url` | `varchar(255)` | ✅ | — |  |
| `translations` | `jsonb` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

---

## Amenities

### `amenities`

> Facility amenities (e.g. pool, sauna, parking) available at the branch.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `image_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.media.id` |
| `category_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.amenities_categories.id` |
| `name` | `varchar(255)` | ❌ | — |  |
| `description` | `text` | ❌ | — |  |
| `is_active` | `boolean` | ❌ | `false` |  |
| `sequence` | `float8` | ❌ | — |  |
| `translations` | `jsonb` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `amenities_categories`

> Category groupings for amenities.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `name` | `varchar(255)` | ❌ | — |  |
| `description` | `varchar(255)` | ❌ | — |  |
| `is_active` | `boolean` | ❌ | `false` |  |
| `sequence` | `float8` | ❌ | — |  |
| `translations` | `jsonb` | ✅ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `amenities_ctas`

> Call-to-action links or phone numbers attached to an amenity.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `amenity_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.amenities.id` |
| `name` | `varchar(255)` | ❌ | — |  |
| `type` | `varchar(255)` | ❌ | — |  |
| `value` | `varchar(255)` | ❌ | — |  |
| `is_active` | `boolean` | ❌ | `false` |  |
| `sequence` | `float8` | ❌ | — |  |
| `translations` | `jsonb` | ❌ | `'{}'` |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `amenities_gallery`

> Gallery images for a specific amenity.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `amenity_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.amenities.id` |
| `media_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.media.id` |
| `is_active` | `boolean` | ❌ | `true` |  |
| `sequence` | `float8` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `amenities_settings`

> Display and behavior settings for the amenities module.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `key` | `varchar` | ❌ | — |  |
| `value` | `varchar` | ❌ | — |  |
| `is_active` | `boolean` | ❌ | `true` |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

---

## Assets & Bookings

### `assets`

> Bookable physical assets (e.g. tennis courts, squash courts, meeting rooms).

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `parent_asset_id` | `uuid` | ✅ | — | 🔗 FK → `branch_a.assets.id` |
| `image_id` | `uuid` | ✅ | — | 🔗 FK → `branch_a.media.id` |
| `type_id` | `uuid` | ✅ | — | 🔗 FK → `branch_a.assets_types.id` |
| `name` | `varchar(255)` | ❌ | — |  |
| `description` | `varchar(255)` | ❌ | — |  |
| `is_active` | `boolean` | ❌ | `false` |  |
| `sequence` | `float8` | ❌ | — |  |
| `disabled_dates` | `jsonb` | ❌ | — |  |
| `booking_capacity` | `integer` | ❌ | `1` |  |
| `invitation_capacity` | `integer` | ❌ | — |  |
| `pass_template_id` | `varchar(255)` | ✅ | — |  |
| `translations` | `jsonb` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `assets_activities`

> Activities that can be performed on assets (e.g. tennis match, training).

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `activity_odoo_id` | `varchar(255)` | ❌ | — |  |
| `equipments_odoo_id` | `varchar(255)` | ✅ | — |  |
| `merchant_username` | `varchar(255)` | ❌ | — |  |
| `name` | `varchar(255)` | ❌ | — |  |
| `description` | `text` | ❌ | — |  |
| `image_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.media.id` |
| `type_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.assets_activities_types.id` |
| `is_testing` | `boolean` | ❌ | `false` |  |
| `is_active` | `boolean` | ❌ | `false` |  |
| `sequence` | `float8` | ❌ | — |  |
| `rules_regulations` | `text` | ✅ | — |  |
| `cancellation_policy` | `text` | ✅ | — |  |
| `settings` | `jsonb` | ❌ | — |  |
| `translations` | `jsonb` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |
| `contact_phone` | `text` | ✅ | — |  |

### `assets_activities_assets`

> Maps activities to the specific assets they can be performed on.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `asset_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.assets.id` |
| `asset_activity_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.assets_activities.id` |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `assets_activities_gallery`

> Gallery images for asset activities.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `asset_activity_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.assets_activities.id` |
| `media_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.media.id` |
| `is_active` | `boolean` | ❌ | `false` |  |
| `sequence` | `float8` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `assets_activities_types`

> Types or categories of asset activities.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `name` | `varchar(255)` | ❌ | — |  |
| `description` | `varchar(255)` | ❌ | — |  |
| `is_active` | `boolean` | ❌ | `false` |  |
| `sequence` | `float8` | ❌ | — |  |
| `translations` | `jsonb` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `assets_booked_slots`

> Individual time slots occupied by an asset booking.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `asset_booking_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.assets_bookings.id` |
| `slot_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.assets_slots.id` |
| `is_cancelled` | `boolean` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `assets_bookings`

> Bookings made for an asset, including payment and source.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `source` | `varchar(255)` | ❌ | `'app'` |  |
| `booked_by` | `uuid` | ❌ | — | 🔗 FK → `master.members.id` |
| `booked_for` | `uuid` | ❌ | — | 🔗 FK → `master.members.id` |
| `asset_activity_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.assets_activities.id` |
| `subtotal` | `numeric(8,2)` | ❌ | — |  |
| `discount` | `numeric(8,2)` | ❌ | — |  |
| `total` | `numeric(8,2)` | ❌ | — |  |
| `payment_method` | `varchar(255)` | ❌ | — |  |
| `transaction_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.transactions.id` |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `assets_bookings_cancellations`

> Cancellation records for asset bookings.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `booked_slot_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.assets_booked_slots.id` |
| `persona_cancelled` | `varchar(255)` | ❌ | — |  |
| `cancelled_by` | `uuid` | ❌ | — |  |
| `cancellation_reason` | `text` | ❌ | — |  |
| `refunded_amount` | `numeric(8,2)` | ❌ | — |  |
| `refund_transaction_id` | `uuid` | ✅ | — | 🔗 FK → `branch_a.transactions.id` |
| `created_at` | `timestamptz` | ❌ | — |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `assets_equipments`

> Rentable equipment items associated with an asset.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `asset_activity_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.assets_activities.id` |
| `name` | `varchar(255)` | ❌ | — |  |
| `image_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.media.id` |
| `price_per_hour` | `numeric(8,2)` | ❌ | — |  |
| `max_rent_count` | `integer` | ❌ | — |  |
| `is_active` | `boolean` | ❌ | `false` |  |
| `sequence` | `float8` | ❌ | — |  |
| `translations` | `jsonb` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `assets_equipments_cancellations`

> Cancellation records for rented equipment.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `booked_equipment_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.assets_rented_equipments.id` |
| `persona_cancelled` | `varchar(255)` | ❌ | — |  |
| `cancelled_by` | `uuid` | ❌ | — |  |
| `cancellation_reason` | `text` | ❌ | — |  |
| `refunded_amount` | `numeric(8,2)` | ❌ | — |  |
| `refund_transaction_id` | `uuid` | ✅ | — | 🔗 FK → `branch_a.transactions.id` |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `assets_invitations`

> Guest invitations tied to an asset booking.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `invited_by` | `uuid` | ❌ | — | 🔗 FK → `master.members.id` |
| `invited_to` | `uuid` | ❌ | — | 🔗 FK → `master.members.id` |
| `booked_slot_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.assets_booked_slots.id` |
| `status` | `varchar(255)` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `assets_rented_equipments`

> Equipment rental records linked to an asset booking.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `equipment_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.assets_equipments.id` |
| `booked_slot_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.assets_booked_slots.id` |
| `source` | `varchar(255)` | ❌ | — |  |
| `quantity` | `integer` | ❌ | — |  |
| `price` | `numeric(8,2)` | ❌ | — |  |
| `is_cancelled` | `boolean` | ❌ | `false` |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `assets_reservations`

> Reservations holding an asset slot prior to full booking.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `module` | `varchar(255)` | ❌ | — |  |
| `table_name` | `varchar(255)` | ❌ | — |  |
| `record_id` | `uuid` | ❌ | — |  |
| `asset_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.assets.id` |
| `parent_asset_id` | `uuid` | ✅ | — | 🔗 FK → `branch_a.assets.id` |
| `reservation_date` | `date` | ❌ | — |  |
| `start_time` | `time(0) without time zone` | ❌ | — |  |
| `end_time` | `time(0) without time zone` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `assets_settings`

> Configuration settings for the assets booking module.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `key` | `varchar(255)` | ❌ | — |  |
| `value` | `varchar(255)` | ❌ | — |  |
| `is_active` | `boolean` | ❌ | `true` |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `assets_slots`

> Available time slots defined for a bookable asset.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `assets_template_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.assets_templates.id` |
| `slot_date` | `date` | ❌ | — |  |
| `start_time` | `time(0) without time zone` | ❌ | — |  |
| `end_time` | `time(0) without time zone` | ❌ | — |  |
| `price` | `numeric(8,2)` | ❌ | — |  |
| `used_capacity` | `integer` | ❌ | — |  |
| `is_active` | `boolean` | ❌ | — |  |
| `is_cancelled` | `boolean` | ❌ | — |  |
| `reason` | `text` | ✅ | — |  |
| `created_at` | `timestamp` | ❌ | — |  |
| `updated_at` | `timestamp` | ✅ | — |  |
| `deleted_at` | `timestamp` | ✅ | — |  |

### `assets_templates`

> Schedule templates for recurring asset slot availability.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `asset_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.assets.id` |
| `week_day` | `integer` | ❌ | — |  |
| `start_time` | `time(0) without time zone` | ❌ | — |  |
| `end_time` | `time(0) without time zone` | ❌ | — |  |
| `interval_duration` | `integer` | ❌ | — |  |
| `interval_price` | `numeric(8,2)` | ❌ | — |  |
| `is_active` | `boolean` | ❌ | `false` |  |
| `recurring_from` | `date` | ❌ | — |  |
| `recurring_to` | `date` | ✅ | — |  |
| `created_at` | `timestamp` | ❌ | `CURRENT_TIMESTAMP` |  |
| `updated_at` | `timestamp` | ✅ | — |  |
| `deleted_at` | `timestamp` | ✅ | — |  |

### `assets_types`

> Type classifications for bookable assets.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `name` | `varchar(255)` | ❌ | — |  |
| `description` | `varchar(255)` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

---

## Blog

### `blog_articles`

> Published blog/news articles with content, media, and metadata.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `category_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.blog_categories.id` |
| `image_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.media.id` |
| `title` | `varchar(255)` | ❌ | — |  |
| `subtitle` | `varchar(255)` | ❌ | — |  |
| `body` | `text` | ✅ | — |  |
| `pdf_id` | `uuid` | ✅ | — | 🔗 FK → `branch_a.media.id` |
| `is_active` | `boolean` | ❌ | `false` |  |
| `sequence` | `float8` | ❌ | — |  |
| `translations` | `jsonb` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `blog_articles_reactions`

> Member emoji reactions (like, love, etc.) on blog articles.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `member_id` | `uuid` | ❌ | — | 🔗 FK → `master.members.id` |
| `blog_articles_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.blog_articles.id` |
| `reaction` | `varchar(255)` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `blog_articles_tags`

> Tags assigned to blog articles for categorization.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `article_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.blog_articles.id` |
| `tag_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.blog_tags.id` |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `blog_categories`

> Categories used to organize blog articles.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `name` | `varchar(255)` | ❌ | — |  |
| `is_active` | `boolean` | ❌ | `false` |  |
| `sequence` | `float8` | ❌ | — |  |
| `translations` | `jsonb` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `blog_tags`

> Individual tag definitions used across blog content.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `name` | `varchar(255)` | ❌ | — |  |
| `translations` | `jsonb` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

---

## Dining

### `dining_banners`

> Promotional banners displayed within the dining module.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `name` | `varchar(255)` | ❌ | — |  |
| `restaurant_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.dining_restaurants.id` |
| `image_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.media.id` |
| `in_app_redirection` | `boolean` | ❌ | `true` |  |
| `redirection_url` | `varchar(255)` | ✅ | — |  |
| `is_active` | `boolean` | ❌ | `false` |  |
| `sequence` | `integer` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `dining_categories`

> Menu categories grouping dining products (e.g. Starters, Mains).

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `restaurant_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.dining_restaurants.id` |
| `name` | `varchar(255)` | ❌ | — |  |
| `is_active` | `boolean` | ❌ | `false` |  |
| `sequence` | `integer` | ❌ | — |  |
| `translations` | `jsonb` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `dining_categories_products`

> Junction table linking menu products to their categories.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `product_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.dining_products.id` |
| `category_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.dining_categories.id` |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `dining_delivery_subzones`

> Sub-zones within a delivery zone for finer delivery routing.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `zone_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.dining_delivery_zones.id` |
| `name` | `varchar(255)` | ❌ | — |  |
| `is_active` | `boolean` | ❌ | `false` |  |
| `sequence` | `float8` | ❌ | — |  |
| `translations` | `jsonb` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `dining_delivery_zones`

> Geographic delivery zones associated with a restaurant.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `name` | `varchar(255)` | ❌ | — |  |
| `is_active` | `boolean` | ❌ | `false` |  |
| `sequence` | `float8` | ❌ | — |  |
| `translations` | `jsonb` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `dining_orders`

> Member food/beverage orders with totals, payment, and delivery details.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `restaurant_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.dining_restaurants.id` |
| `member_id` | `uuid` | ❌ | — | 🔗 FK → `master.members.id` |
| `source` | `varchar(255)` | ❌ | `'app'` |  |
| `stage` | `varchar(255)` | ❌ | — |  |
| `delivery_method` | `varchar(255)` | ❌ | — |  |
| `waiter_id` | `uuid` | ✅ | — | 🔗 FK → `branch_a.dining_waiters.id` |
| `zone_id` | `uuid` | ✅ | — | 🔗 FK → `branch_a.dining_delivery_zones.id` |
| `subzone_id` | `uuid` | ✅ | — | 🔗 FK → `branch_a.dining_delivery_subzones.id` |
| `location_details` | `text` | ✅ | — |  |
| `special_request` | `text` | ✅ | — |  |
| `subtotal` | `numeric(8,2)` | ❌ | — |  |
| `tax` | `numeric(8,2)` | ❌ | `'0'` |  |
| `discount` | `numeric(8,2)` | ❌ | `'0'` |  |
| `delivery_fees` | `numeric(8,2)` | ❌ | `'0'` |  |
| `tips` | `numeric(8,2)` | ❌ | `'0'` |  |
| `total` | `numeric(8,2)` | ❌ | — |  |
| `payment_method` | `varchar(255)` | ❌ | — |  |
| `transaction_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.transactions.id` |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `dining_orders_cancellations`

> Cancellation records for dining orders.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `order_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.dining_orders.id` |
| `persona_cancelled` | `varchar(255)` | ❌ | — |  |
| `cancelled_by` | `uuid` | ❌ | — |  |
| `cancellation_reason` | `text` | ❌ | — |  |
| `refunded_amount` | `numeric(8,2)` | ❌ | — |  |
| `refund_transaction_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.transactions.id` |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `dining_orders_options`

> Selected variant options for items in a dining order.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `variant_options_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.dining_variants_options.id` |
| `order_product_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.dining_orders_products.id` |
| `price` | `numeric(8,2)` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `dining_orders_products`

> Line items (products) within a dining order.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `dining_order_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.dining_orders.id` |
| `product_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.dining_products.id` |
| `total_price` | `numeric(8,2)` | ❌ | — |  |
| `quantity` | `integer` | ❌ | — |  |
| `special_request` | `text` | ✅ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |
| `category_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.dining_categories.id` |

### `dining_orders_tracking`

> Status tracking events for an in-progress dining order.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `dining_order_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.dining_orders.id` |
| `accepted_at` | `timestamp` | ❌ | — |  |
| `ready_at` | `timestamp` | ✅ | — |  |
| `delivery_accepted_at` | `timestamp` | ✅ | — |  |
| `delivery_picked_at` | `timestamp` | ✅ | — |  |
| `delivered_at` | `timestamp` | ✅ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `dining_products`

> Menu items available for ordering, with pricing and media.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `image_id` | `uuid` | ✅ | — | 🔗 FK → `branch_a.media.id` |
| `name` | `varchar(255)` | ❌ | — |  |
| `description` | `text` | ❌ | — |  |
| `price` | `numeric(8,2)` | ❌ | — |  |
| `discounted_price` | `numeric(8,2)` | ✅ | — |  |
| `is_available` | `boolean` | ❌ | — |  |
| `is_upsell` | `boolean` | ❌ | — |  |
| `is_active` | `boolean` | ❌ | `false` |  |
| `sequence` | `integer` | ❌ | — |  |
| `translations` | `jsonb` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `dining_products_variants`

> Variant associations for a product (e.g. size options).

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `product_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.dining_products.id` |
| `variant_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.dining_variants.id` |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `dining_ratings`

> Member ratings for a dining order or waiter.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `dining_order_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.dining_orders.id` |
| `food_rate` | `smallint` | ❌ | — |  |
| `food_review` | `text` | ✅ | — |  |
| `other_review` | `text` | ✅ | — |  |
| `delivery_rate` | `integer` | ✅ | — |  |
| `delivery_review` | `text` | ✅ | — |  |
| `delivery_other_review` | `text` | ✅ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `dining_restaurants`

> Restaurant entities within the branch, with hours, location, and settings.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `odoo_id` | `varchar(255)` | ❌ | — |  |
| `merchant_username` | `varchar(255)` | ❌ | — |  |
| `name` | `varchar(255)` | ❌ | — |  |
| `description` | `text` | ✅ | — |  |
| `disclaimer` | `text` | ✅ | — |  |
| `tags` | `jsonb` | ✅ | — |  |
| `icon_image_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.media.id` |
| `banner_image_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.media.id` |
| `avg_ratings` | `numeric(8,2)` | ❌ | `'0'` |  |
| `no_of_ratings` | `integer` | ❌ | `0` |  |
| `location` | `varchar(255)` | ✅ | — |  |
| `contact_phone` | `varchar(255)` | ✅ | — |  |
| `availability` | `varchar(255)` | ❌ | — |  |
| `is_testing` | `boolean` | ❌ | `false` |  |
| `is_active` | `boolean` | ❌ | `false` |  |
| `sequence` | `integer` | ❌ | — |  |
| `delivery_method` | `varchar(255)` | ❌ | — |  |
| `normal_delivery_mins` | `integer` | ❌ | — |  |
| `busy_delivery_mins` | `integer` | ❌ | — |  |
| `tax_type` | `varchar(255)` | ❌ | `'percentage'` |  |
| `tax_value` | `numeric(8,2)` | ❌ | `'0'` |  |
| `translations` | `jsonb` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `dining_settings`

> Global settings for the dining module.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `key` | `varchar(255)` | ❌ | — |  |
| `value` | `varchar(255)` | ❌ | — |  |
| `is_active` | `boolean` | ❌ | `true` |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `dining_variants`

> Variant groups for products (e.g. "Choose size").

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `title` | `varchar(255)` | ❌ | — |  |
| `subtitle` | `varchar(255)` | ❌ | — |  |
| `min_choices` | `integer` | ❌ | — |  |
| `max_choices` | `integer` | ❌ | — |  |
| `is_required` | `boolean` | ❌ | `false` |  |
| `is_active` | `boolean` | ❌ | `false` |  |
| `sequence` | `float8` | ❌ | — |  |
| `translations` | `jsonb` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `dining_variants_options`

> Individual options within a variant group (e.g. Small, Medium, Large).

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `variant_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.dining_variants.id` |
| `name` | `varchar(255)` | ❌ | — |  |
| `price` | `numeric(8,2)` | ❌ | — |  |
| `discounted_price` | `numeric(8,2)` | ✅ | — |  |
| `is_active` | `boolean` | ❌ | `false` |  |
| `sequence` | `float8` | ❌ | — |  |
| `translations` | `jsonb` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `dining_waiters`

> Waiter profiles linked to a restaurant, with rating support.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `image_id` | `uuid` | ✅ | — | 🔗 FK → `branch_a.media.id` |
| `name` | `varchar(255)` | ❌ | — |  |
| `employee_id` | `varchar(255)` | ✅ | — |  |
| `phone` | `varchar(255)` | ❌ | — |  |
| `has_app_access` | `boolean` | ❌ | `false` |  |
| `is_available` | `boolean` | ❌ | — |  |
| `translations` | `jsonb` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |
| `cequens_check_code` | `varchar(255)` | ✅ | — |  |
| `device_id` | `varchar(255)` | ✅ | — |  |

---

## Events

### `events`

> Events organized by the branch (concerts, tournaments, galas, etc.).

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `image_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.media.id` |
| `name` | `varchar(255)` | ❌ | — |  |
| `description` | `text` | ❌ | — |  |
| `start_date` | `date` | ❌ | — |  |
| `end_date` | `date` | ❌ | — |  |
| `start_time` | `time(0) without time zone` | ❌ | — |  |
| `end_time` | `time(0) without time zone` | ❌ | — |  |
| `location` | `varchar(255)` | ❌ | — |  |
| `is_active` | `boolean` | ❌ | — |  |
| `open_registration_date` | `date` | ✅ | — |  |
| `close_registration_date` | `date` | ✅ | — |  |
| `event_template_id` | `varchar(255)` | ✅ | — |  |
| `canellation_policy` | `text` | ❌ | — |  |
| `settings` | `jsonb` | ❌ | — |  |
| `translations` | `jsonb` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `events_booked_tickets`

> Individual ticket records for members booked into an event.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `booking_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.events_bookings.id` |
| `pass_id` | `varchar(255)` | ❌ | — |  |
| `pass_reference` | `varchar(255)` | ❌ | — |  |
| `status` | `varchar(255)` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `events_bookings`

> Event booking transactions linking a member to ticket purchases.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `source` | `varchar(255)` | ❌ | — |  |
| `member_id` | `uuid` | ❌ | — | 🔗 FK → `master.members.id` |
| `ticket_type_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.events_tickets_types.id` |
| `quantity` | `integer` | ❌ | — |  |
| `subtotal` | `numeric(8,2)` | ❌ | — |  |
| `discount` | `numeric(8,2)` | ❌ | — |  |
| `total` | `numeric(8,2)` | ❌ | — |  |
| `payment_method` | `varchar(255)` | ❌ | — |  |
| `transaction_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.transactions.id` |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `events_ratings`

> Member ratings submitted after attending an event.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `booking_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.events_bookings.id` |
| `rating` | `integer` | ❌ | — |  |
| `review` | `text` | ✅ | — |  |
| `other_review` | `text` | ✅ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `events_settings`

> Configuration settings for the events module.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `key` | `varchar(255)` | ❌ | — |  |
| `value` | `varchar(255)` | ❌ | — |  |
| `is_active` | `boolean` | ❌ | `true` |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `events_tickets_cancellations`

> Cancellation records for event ticket bookings.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `booked_ticket_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.events_booked_tickets.id` |
| `persona_cancelled` | `varchar(255)` | ❌ | — |  |
| `cancelled_by` | `uuid` | ❌ | — |  |
| `cancellation_reason` | `text` | ❌ | — |  |
| `refunded_amount` | `numeric(8,2)` | ❌ | — |  |
| `refund_transaction_id` | `uuid` | ✅ | — | 🔗 FK → `branch_a.transactions.id` |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `events_tickets_types`

> Ticket type definitions for an event (e.g. VIP, General Admission).

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `event_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.events.id` |
| `name` | `varchar(255)` | ❌ | — |  |
| `description` | `text` | ❌ | — |  |
| `price` | `numeric(8,2)` | ❌ | — |  |
| `discounted_price` | `numeric(8,2)` | ✅ | — |  |
| `capacity` | `integer` | ❌ | — |  |
| `is_active` | `boolean` | ❌ | `false` |  |
| `sequence` | `float8` | ❌ | — |  |
| `pass_template_id` | `varchar(255)` | ✅ | — |  |
| `translations` | `jsonb` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

---

## Gym

### `gym_bookings`

> Gym subscription bookings including plan, payment, and date range.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `booked_by` | `uuid` | ❌ | — | 🔗 FK → `master.members.id` |
| `booked_for` | `uuid` | ❌ | — | 🔗 FK → `master.members.id` |
| `subscription_plan_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.gym_subscription_plans.id` |
| `guest_invitations` | `integer` | ❌ | — |  |
| `source` | `varchar(255)` | ❌ | — |  |
| `start_date` | `date` | ❌ | — |  |
| `end_date` | `date` | ❌ | — |  |
| `cut_off_date` | `date` | ❌ | — |  |
| `subtotal` | `numeric(8,2)` | ❌ | — |  |
| `discount` | `numeric(8,2)` | ❌ | — |  |
| `total` | `numeric(8,2)` | ❌ | — |  |
| `payment_method` | `varchar(255)` | ❌ | — |  |
| `transaction_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.transactions.id` |
| `previous_plan_id` | `uuid` | ✅ | — | 🔗 FK → `branch_a.gym_bookings.id` |
| `pass_id` | `varchar(255)` | ✅ | — |  |
| `pass_reference` | `varchar(255)` | ✅ | — |  |
| `is_cancelled` | `boolean` | ❌ | `false` |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `gym_cancellation_requests`

> Cancellation requests submitted for gym subscriptions.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `booking_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.gym_bookings.id` |
| `requested_by` | `uuid` | ❌ | — |  |
| `requested_for` | `uuid` | ❌ | — |  |
| `source` | `varchar(255)` | ❌ | — |  |
| `cancellation_reason` | `text` | ❌ | — |  |
| `handled_by` | `uuid` | ✅ | — | 🔗 FK → `master.admin_users.id` |
| `status` | `varchar(255)` | ❌ | `'pending'` |  |
| `refunded_amount` | `numeric(8,2)` | ✅ | — |  |
| `refund_transaction_id` | `uuid` | ✅ | — | 🔗 FK → `branch_a.transactions.id` |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `gym_content`

> Informational or promotional content displayed in the gym module.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `key` | `varchar(255)` | ❌ | — |  |
| `value` | `text` | ❌ | — |  |
| `translations` | `jsonb` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `gym_drop_ins`

> Single-visit drop-in session bookings for the gym.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `member_id` | `uuid` | ❌ | — | 🔗 FK → `master.members.id` |
| `date` | `date` | ❌ | — |  |
| `subtotal` | `numeric(8,2)` | ❌ | — |  |
| `discount` | `numeric(8,2)` | ❌ | — |  |
| `total` | `numeric(8,2)` | ❌ | — |  |
| `payment_method` | `varchar(255)` | ❌ | — |  |
| `transaction_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.transactions.id` |
| `pass_id` | `varchar(255)` | ❌ | — |  |
| `pass_reference` | `varchar(255)` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `gym_drop_ins_cancellation`

> Cancellation records for gym drop-in visits.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `booked_dropin_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.gym_drop_ins.id` |
| `persona_cancelled` | `varchar(255)` | ❌ | — |  |
| `cancelled_by` | `uuid` | ❌ | — |  |
| `cancellation_reason` | `text` | ❌ | — |  |
| `refunded_amount` | `numeric(8,2)` | ❌ | — |  |
| `refund_transaction_id` | `uuid` | ✅ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `gym_freezes`

> Freeze periods applied to an active gym subscription.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `booked_subscription_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.gym_bookings.id` |
| `start_date` | `date` | ❌ | — |  |
| `end_date` | `date` | ❌ | — |  |
| `days_duration` | `integer` | ❌ | — |  |
| `is_cancelled` | `boolean` | ❌ | `false` |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `gym_gallery`

> Gallery images for the gym module.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `media_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.media.id` |
| `is_active` | `boolean` | ❌ | `false` |  |
| `sequence` | `float8` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |
| `is_logo` | `boolean` | ❌ | — |  |

### `gym_guests_invitations`

> Guest invitations for the gym facility.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `booked_subscription_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.gym_bookings.id` |
| `source` | `varchar(255)` | ❌ | — |  |
| `guest_name` | `varchar(255)` | ❌ | — |  |
| `guest_phone` | `varchar(255)` | ❌ | — |  |
| `visit_date` | `date` | ❌ | — |  |
| `status` | `varchar(255)` | ❌ | — |  |
| `pass_id` | `varchar(255)` | ❌ | — |  |
| `pass_reference` | `varchar(255)` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `gym_plans_packages`

> Add-on packages linked to gym subscription plans.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `subscription_plan_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.gym_subscription_plans.id` |
| `package_id` | `uuid` | ❌ | — |  |
| `is_extra` | `boolean` | ❌ | `false` |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `gym_settings`

> Configuration settings for the gym module.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `key` | `varchar(255)` | ❌ | — |  |
| `value` | `varchar(255)` | ❌ | — |  |
| `is_active` | `boolean` | ❌ | `true` |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `gym_subscription_plans`

> Pricing and duration plans for gym memberships.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `name` | `varchar(255)` | ❌ | — |  |
| `odoo_product_id` | `varchar(255)` | ❌ | — |  |
| `description` | `text` | ❌ | — |  |
| `days_duration` | `integer` | ❌ | — |  |
| `price` | `numeric(8,2)` | ❌ | — |  |
| `discounted_price` | `numeric(8,2)` | ✅ | — |  |
| `save_percentage` | `integer` | ✅ | — |  |
| `total_freeze_days` | `integer` | ❌ | — |  |
| `min_freeze_days` | `integer` | ❌ | — |  |
| `guest_invitations` | `integer` | ❌ | — |  |
| `renew_before_expiry` | `integer` | ❌ | — |  |
| `is_active` | `boolean` | ❌ | — |  |
| `sequence` | `float8` | ❌ | — |  |
| `translations` | `jsonb` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |
| `is_testing` | `boolean` | ❌ | — |  |

### `gym_training_activities`

> Training activities available within the gym.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `activity_type_id` | `uuid` | ❌ | — |  |
| `is_active` | `boolean` | ❌ | `false` |  |
| `sequence` | `float8` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

---

## Localization

### `languages`

> Supported languages for the branch app.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `language_code` | `varchar(255)` | ❌ | — |  |
| `is_active` | `boolean` | ❌ | `false` |  |
| `is_default` | `boolean` | ❌ | `false` |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

---

## Media

### `media`

> Branch-level media assets (images, videos, PDFs).

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `url` | `varchar(255)` | ❌ | — |  |
| `key` | `varchar(255)` | ❌ | — |  |
| `type` | `varchar(255)` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

---

## Reservations

### `members_reservations`

> Slot reservations made by members across various modules.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `module` | `varchar(255)` | ❌ | — |  |
| `table_name` | `varchar(255)` | ❌ | — |  |
| `record_id` | `uuid` | ❌ | — |  |
| `member_id` | `uuid` | ❌ | — | 🔗 FK → `master.members.id` |
| `date` | `date` | ❌ | — |  |
| `start_time` | `time(0) without time zone` | ❌ | — |  |
| `end_time` | `time(0) without time zone` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

---

## Modules

### `modules`

> Feature modules available in the branch app with status and display config.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `key` | `varchar(255)` | ❌ | — |  |
| `is_active_home` | `boolean` | ❌ | `true` |  |
| `home_sequence` | `float8` | ❌ | — |  |
| `is_active_menu` | `boolean` | ❌ | `true` |  |
| `menu_sequence` | `float8` | ❌ | — |  |
| `status` | `varchar(255)` | ❌ | `'normal'` |  |
| `allow_guest` | `boolean` | ❌ | `false` |  |
| `allow_employee` | `boolean` | ❌ | `false` |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

---

## Notifications

### `notifications`

> Push/in-app notifications sent to members.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `member_id` | `uuid` | ❌ | — | 🔗 FK → `master.members.id` |
| `title` | `text` | ❌ | — |  |
| `body` | `text` | ❌ | — |  |
| `data` | `json` | ✅ | — |  |
| `category` | `varchar(255)` | ❌ | — |  |
| `type` | `varchar(255)` | ❌ | — |  |
| `notification_campaign_id` | `uuid` | ✅ | — | 🔗 FK → `branch_a.notifications_campaigns.id` |
| `is_seen` | `boolean` | ❌ | `false` |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `notifications_campaigns`

> Broadcast notification campaigns targeting member segments.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `name` | `varchar(255)` | ❌ | — |  |
| `description` | `text` | ❌ | — |  |
| `message_details` | `json` | ❌ | — |  |
| `campaign_date` | `timestamptz` | ❌ | — |  |
| `is_active` | `boolean` | ❌ | `false` |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

---

## Social / Friends

### `friend_requests`

> Friend requests sent between members within the club app.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `varchar(255)` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `from_member_id` | `uuid` | ❌ | — | 🔗 FK → `master.members.id` |
| `to_member_id` | `uuid` | ❌ | — | 🔗 FK → `master.members.id` |
| `status` | `varchar(255)` | ❌ | `'pending'` |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

---

## Performance Sports

### `performance_booked_packages`

> Packages booked by members for performance sports services.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `booked_by` | `uuid` | ❌ | — | 🔗 FK → `master.members.id` |
| `booked_for` | `uuid` | ❌ | — | 🔗 FK → `master.members.id` |
| `package_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.performance_packages.id` |
| `source` | `varchar(255)` | ❌ | — |  |
| `num_sessions` | `integer` | ❌ | — |  |
| `used_sessions` | `integer` | ❌ | — |  |
| `expiration_date` | `timestamp` | ❌ | — |  |
| `sub_total` | `numeric(8,2)` | ❌ | — |  |
| `discount` | `numeric(8,2)` | ❌ | — |  |
| `total` | `numeric(8,2)` | ❌ | — |  |
| `payment_method` | `varchar(255)` | ❌ | — |  |
| `transaction_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.transactions.id` |
| `is_cancelled` | `boolean` | ❌ | — |  |
| `created_at` | `timestamp` | ❌ | `now()` |  |
| `updated_at` | `timestamp` | ✅ | — |  |
| `deleted_at` | `timestamp` | ✅ | — |  |

### `performance_booked_sessions`

> Individual sessions booked within a performance sports package.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `booking_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.performance_bookings.id` |
| `session_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.performance_sports_sessions.id` |
| `asset_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.performance_sports_assets.id` |
| `payment_method` | `varchar(255)` | ❌ | — |  |
| `booked_package_id` | `uuid` | ✅ | — | 🔗 FK → `branch_a.performance_booked_packages.id` |
| `price` | `numeric(8,2)` | ❌ | — |  |
| `status` | `varchar(255)` | ❌ | — |  |
| `pass_id` | `varchar(255)` | ✅ | — |  |
| `pass_reference` | `varchar(255)` | ✅ | — |  |
| `created_at` | `timestamp` | ❌ | `now()` |  |
| `updated_at` | `timestamp` | ✅ | — |  |
| `deleted_at` | `timestamp` | ✅ | — |  |

### `performance_bookings`

> Booking records for performance sports sessions.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `booked_by` | `uuid` | ❌ | — | 🔗 FK → `master.members.id` |
| `booked_for` | `uuid` | ❌ | — | 🔗 FK → `master.members.id` |
| `source` | `varchar(255)` | ❌ | — |  |
| `subtotal` | `numeric(8,2)` | ❌ | — |  |
| `discount` | `numeric(8,2)` | ❌ | — |  |
| `total` | `numeric(8,2)` | ❌ | — |  |
| `transaction_id` | `uuid` | ✅ | — | 🔗 FK → `branch_a.transactions.id` |
| `created_at` | `timestamp` | ❌ | `now()` |  |
| `updated_at` | `timestamp` | ✅ | — |  |
| `deleted_at` | `timestamp` | ✅ | — |  |
| `performance_service_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.performance_services.id` |

### `performance_cancellations`

> Cancellation records for performance sports bookings.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `booked_session_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.performance_booked_sessions.id` |
| `persona_cancelled` | `varchar(255)` | ❌ | — |  |
| `cancelled_by` | `uuid` | ❌ | — |  |
| `cancellation_reason` | `varchar(255)` | ❌ | — |  |
| `refunded_amount` | `numeric(8,2)` | ❌ | — |  |
| `refund_transaction_id` | `uuid` | ✅ | — | 🔗 FK → `branch_a.transactions.id` |
| `created_at` | `timestamp` | ❌ | `now()` |  |
| `updated_at` | `timestamp` | ✅ | — |  |
| `deleted_at` | `timestamp` | ✅ | — |  |

### `performance_gallery`

> Gallery images for performance sports.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `performance_sports_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.performance_sports.id` |
| `media_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.media.id` |
| `is_active` | `boolean` | ❌ | — |  |
| `sequence` | `integer` | ❌ | — |  |
| `created_at` | `timestamp` | ❌ | `now()` |  |
| `updated_at` | `timestamp` | ✅ | — |  |
| `deleted_at` | `timestamp` | ✅ | — |  |

### `performance_members_ratings`

> Member ratings for performance sports sessions.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `member_id` | `uuid` | ❌ | — | 🔗 FK → `master.members.id` |
| `booked_session_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.performance_booked_sessions.id` |
| `rate` | `smallint` | ❌ | — |  |
| `review` | `text` | ✅ | — |  |
| `other_review` | `text` | ✅ | — |  |
| `created_at` | `timestamp` | ❌ | `now()` |  |
| `updated_at` | `timestamp` | ✅ | — |  |
| `deleted_at` | `timestamp` | ✅ | — |  |

### `performance_packages`

> Packages of sessions offered for performance sports.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `name` | `varchar(255)` | ❌ | — |  |
| `odoo_product_id` | `varchar(255)` | ✅ | — |  |
| `description` | `text` | ❌ | — |  |
| `number_of_sessions` | `integer` | ❌ | — |  |
| `days_to_expire` | `integer` | ❌ | — |  |
| `price` | `numeric(8,2)` | ❌ | — |  |
| `discounted_price` | `numeric(8,2)` | ✅ | — |  |
| `save_text` | `varchar(255)` | ✅ | — |  |
| `is_active` | `boolean` | ❌ | — |  |
| `sequence` | `integer` | ❌ | — |  |
| `translations` | `jsonb` | ❌ | — |  |
| `created_at` | `timestamp` | ❌ | `now()` |  |
| `updated_at` | `timestamp` | ✅ | — |  |
| `deleted_at` | `timestamp` | ✅ | — |  |

### `performance_packages_cancellations`

> Cancellation records for performance packages.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `purchased_package_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.performance_booked_packages.id` |
| `persona_cancelled` | `varchar(255)` | ❌ | — |  |
| `cancelled_by` | `uuid` | ❌ | — | 🔗 FK → `master.members.id` |
| `cancellation_reason` | `text` | ❌ | — |  |
| `refunded_amount` | `numeric(8,2)` | ❌ | — |  |
| `refund_transaction_id` | `uuid` | ✅ | — |  |
| `created_at` | `timestamp` | ❌ | `now()` |  |
| `updated_at` | `timestamp` | ✅ | — |  |
| `deleted_at` | `timestamp` | ✅ | — |  |

### `performance_packages_services`

> Services included within a performance sports package.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `package_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.performance_packages.id` |
| `service_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.performance_services.id` |
| `created_at` | `timestamp` | ❌ | `now()` |  |
| `updated_at` | `timestamp` | ✅ | — |  |
| `deleted_at` | `timestamp` | ✅ | — |  |

### `performance_packages_tags`

> Tags associated with performance packages.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `package_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.performance_packages.id` |
| `performance_tags_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.performance_tags.id` |
| `created_at` | `timestamp` | ❌ | `now()` |  |
| `updated_at` | `timestamp` | ✅ | — |  |
| `deleted_at` | `timestamp` | ✅ | — |  |

### `performance_packages_trainers`

> Trainers assigned to performance sports packages.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `package_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.performance_packages.id` |
| `trainer_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.trainers.id` |
| `created_at` | `timestamp` | ❌ | `now()` |  |
| `updated_at` | `timestamp` | ✅ | — |  |
| `deleted_at` | `timestamp` | ✅ | — |  |

### `performance_services`

> Individual services offered under performance sports.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `performance_sports_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.performance_sports.id` |
| `name` | `varchar(255)` | ❌ | — |  |
| `description` | `text` | ❌ | — |  |
| `is_active` | `boolean` | ❌ | — |  |
| `image_id` | `uuid` | ✅ | — | 🔗 FK → `branch_a.media.id` |
| `translations` | `jsonb` | ❌ | — |  |
| `created_at` | `timestamp` | ❌ | `now()` |  |
| `updated_at` | `timestamp` | ✅ | — |  |
| `deleted_at` | `timestamp` | ✅ | — |  |

### `performance_services_gallery`

> Gallery images for a performance service.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `performance_service_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.performance_services.id` |
| `media_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.media.id` |
| `is_active` | `boolean` | ❌ | — |  |
| `sequence` | `integer` | ❌ | — |  |
| `created_at` | `timestamp` | ❌ | `now()` |  |
| `updated_at` | `timestamp` | ✅ | — |  |
| `deleted_at` | `timestamp` | ✅ | — |  |

### `performance_settings`

> Configuration settings for the performance sports module.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `key` | `varchar(255)` | ❌ | — |  |
| `value` | `varchar(255)` | ❌ | — |  |
| `created_at` | `timestamp` | ❌ | `now()` |  |
| `updated_at` | `timestamp` | ✅ | — |  |
| `deleted_at` | `timestamp` | ✅ | — |  |
| `is_active` | `boolean` | ❌ | — |  |

### `performance_sports`

> Sport types available in the performance module (e.g. squash, padel).

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `performance_types_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.performance_types.id` |
| `name` | `varchar(255)` | ❌ | — |  |
| `image_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.media.id` |
| `description` | `text` | ❌ | — |  |
| `odoo_product_id` | `varchar(255)` | ❌ | — |  |
| `merchant_username` | `varchar(255)` | ❌ | — |  |
| `contact_phone` | `varchar(255)` | ✅ | — |  |
| `is_testing` | `boolean` | ❌ | — |  |
| `is_active` | `boolean` | ❌ | — |  |
| `sequence` | `integer` | ❌ | — |  |
| `rules_regulations` | `text` | ✅ | — |  |
| `cancellation_policy` | `text` | ✅ | — |  |
| `settings` | `jsonb` | ❌ | — |  |
| `translations` | `jsonb` | ❌ | — |  |
| `created_at` | `timestamp` | ❌ | `now()` |  |
| `updated_at` | `timestamp` | ✅ | — |  |
| `deleted_at` | `timestamp` | ✅ | — |  |

### `performance_sports_assets`

> Assets (courts) linked to performance sports.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `performance_sports_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.performance_sports.id` |
| `asset_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.assets.id` |
| `created_at` | `timestamp` | ❌ | `now()` |  |
| `updated_at` | `timestamp` | ✅ | — |  |
| `deleted_at` | `timestamp` | ✅ | — |  |

### `performance_sports_sessions`

> Scheduled sessions for a performance sport.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `bracket_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.performance_sports_sessions_brackets.id` |
| `session_date` | `date` | ❌ | — |  |
| `start_time` | `time(0) without time zone` | ❌ | — |  |
| `end_time` | `time(0) without time zone` | ❌ | — |  |
| `used_capacity` | `integer` | ❌ | — |  |
| `is_active` | `boolean` | ❌ | — |  |
| `created_at` | `timestamp` | ❌ | `now()` |  |
| `updated_at` | `timestamp` | ✅ | — |  |
| `deleted_at` | `timestamp` | ✅ | — |  |
| `capacity` | `integer` | ❌ | — |  |

### `performance_sports_sessions_brackets`

> Bracket configurations for performance sport sessions.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `performance_service_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.performance_services.id` |
| `performance_sports_trainer_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.performance_sports_trainers.id` |
| `name` | `varchar(255)` | ❌ | — |  |
| `recurring_frequency` | `integer` | ✅ | — |  |
| `recurring_from` | `date` | ❌ | — |  |
| `recurring_till` | `date` | ✅ | — |  |
| `age_restriction_type` | `varchar(255)` | ❌ | — |  |
| `start_time` | `time(0) without time zone` | ❌ | — |  |
| `end_time` | `time(0) without time zone` | ❌ | — |  |
| `interval_duration` | `integer` | ❌ | — |  |
| `interval_price` | `float8` | ❌ | — |  |
| `interval_capacity` | `integer` | ❌ | — |  |
| `gender` | `varchar(255)` | ❌ | — |  |
| `is_active` | `boolean` | ❌ | — |  |
| `created_at` | `timestamp` | ❌ | `now()` |  |
| `updated_at` | `timestamp` | ✅ | — |  |
| `deleted_at` | `timestamp` | ✅ | — |  |
| `sports_tag_id` | `uuid` | ✅ | — | 🔗 FK → `branch_a.performance_sports_tags.id` |
| `min_age` | `smallint` | ✅ | — |  |
| `max_age` | `smallint` | ✅ | — |  |
| `min_birth_date` | `date` | ✅ | — |  |
| `max_birth_date` | `date` | ✅ | — |  |
| `week_day` | `varchar` | ✅ | — |  |

### `performance_sports_tags`

> Tags associated with performance sport types.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `performance_tags_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.performance_tags.id` |
| `performance_sports_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.performance_sports.id` |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `performance_sports_trainers`

> Trainers assigned to performance sports.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `performance_sports_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.performance_sports.id` |
| `trainer_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.trainers.id` |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `performance_tags`

> General tags used across performance sports content.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `name` | `varchar(255)` | ❌ | — |  |
| `created_at` | `timestamp` | ❌ | `now()` |  |
| `updated_at` | `timestamp` | ✅ | — |  |
| `deleted_at` | `timestamp` | ✅ | — |  |
| `tag_color` | `varchar` | ❌ | — |  |

### `performance_types`

> Top-level type classifications for performance sports.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `image_id` | `uuid` | ✅ | — | 🔗 FK → `branch_a.media.id` |
| `name` | `varchar(255)` | ❌ | — |  |
| `description` | `text` | ❌ | — |  |
| `is_active` | `boolean` | ❌ | `false` |  |
| `sequence` | `integer` | ❌ | — |  |
| `translations` | `jsonb` | ❌ | — |  |
| `created_at` | `timestamp` | ❌ | `now()` |  |
| `updated_at` | `timestamp` | ✅ | — |  |
| `deleted_at` | `timestamp` | ✅ | — |  |

### `performance_waiting_list`

> Waiting list entries for fully booked performance sessions.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `session_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.performance_sports_sessions.id` |
| `booked_by` | `uuid` | ❌ | — | 🔗 FK → `master.members.id` |
| `booked_for` | `uuid` | ❌ | — | 🔗 FK → `master.members.id` |
| `notified_at` | `timestamp` | ✅ | — |  |
| `created_at` | `timestamp` | ❌ | `now()` |  |
| `updated_at` | `timestamp` | ✅ | — |  |
| `deleted_at` | `timestamp` | ✅ | — |  |

---

## Studio / Classes

### `studio_booked_classes`

> Individual class slots booked by a member in a studio.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `booking_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.studio_bookings.id` |
| `class_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.studio_classes.id` |
| `payment_method` | `varchar(255)` | ❌ | — |  |
| `booked_package_id` | `uuid` | ✅ | — | 🔗 FK → `branch_a.studio_booked_packages.id` |
| `price` | `numeric(8,2)` | ❌ | — |  |
| `status` | `varchar(255)` | ❌ | — |  |
| `pass_id` | `varchar(255)` | ✅ | — |  |
| `pass_reference` | `varchar(255)` | ✅ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `studio_booked_packages`

> Class packages purchased and booked by members.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `purchased_by` | `uuid` | ❌ | — | 🔗 FK → `master.members.id` |
| `purchased_for` | `uuid` | ❌ | — | 🔗 FK → `master.members.id` |
| `package_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.studio_packages.id` |
| `source` | `varchar(255)` | ❌ | — |  |
| `num_classes` | `integer` | ❌ | — |  |
| `used_classes` | `integer` | ❌ | — |  |
| `expiration_date` | `timestamp` | ❌ | — |  |
| `sub_total` | `numeric(8,2)` | ❌ | — |  |
| `referral_discount` | `numeric(8,2)` | ❌ | — |  |
| `total` | `numeric(8,2)` | ❌ | — |  |
| `payment_method` | `varchar(255)` | ❌ | — |  |
| `transaction_id` | `uuid` | ✅ | — |  |
| `is_cancelled` | `boolean` | ❌ | `false` |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `studio_bookings`

> Studio subscription or class booking transactions.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `booked_by` | `uuid` | ❌ | — | 🔗 FK → `master.members.id` |
| `booked_to` | `uuid` | ❌ | — | 🔗 FK → `master.members.id` |
| `source` | `varchar(255)` | ❌ | — |  |
| `subtotal` | `numeric(8,2)` | ❌ | — |  |
| `discount` | `numeric(8,2)` | ❌ | — |  |
| `total` | `numeric(8,2)` | ❌ | — |  |
| `transaction_id` | `uuid` | ✅ | — | 🔗 FK → `branch_a.transactions.id` |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `studio_cancellation`

> Cancellation records for studio bookings.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `booked_class_id` | `uuid` | ❌ | — |  |
| `persona_cancelled` | `varchar(255)` | ❌ | — |  |
| `cancelled_by` | `uuid` | ✅ | — | 🔗 FK → `master.members.id` |
| `cancellation_reason` | `text` | ❌ | — |  |
| `refund_amount` | `numeric(8,2)` | ❌ | — |  |
| `refund_transaction_id` | `uuid` | ✅ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `studio_class_settings`

> Settings and configuration for studio classes.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `key` | `varchar(255)` | ❌ | — |  |
| `value` | `varchar(255)` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `studio_classes`

> Studio class definitions with schedule, capacity, and instructor.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `service_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.studio_services.id` |
| `instructor_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.studio_instructors.id` |
| `asset_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.assets.id` |
| `parent_recurring_id` | `uuid` | ✅ | — |  |
| `is_recurring` | `boolean` | ❌ | — |  |
| `recurring_pattern` | `varchar(255)` | ✅ | — |  |
| `recurring_frequency` | `integer` | ✅ | — |  |
| `start_date` | `timestamp` | ❌ | — |  |
| `end_date` | `timestamp` | ✅ | — |  |
| `min_age` | `integer` | ✅ | `0` |  |
| `max_age` | `integer` | ✅ | `100` |  |
| `name` | `varchar(255)` | ❌ | — |  |
| `days_of_the_week` | `json` | ✅ | — |  |
| `start_time` | `time(0) without time zone` | ❌ | — |  |
| `end_time` | `time(0) without time zone` | ❌ | — |  |
| `interval_duration` | `integer` | ❌ | — |  |
| `interval_price` | `numeric(8,2)` | ❌ | — |  |
| `interval_capacity` | `integer` | ❌ | — |  |
| `class_type` | `varchar(255)` | ❌ | — |  |
| `gender` | `varchar(255)` | ❌ | `'mixed'` |  |
| `is_active` | `boolean` | ❌ | `false` |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `studio_classes_tags`

> Tags assigned to studio classes.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `studio_classes_tags_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.studio_classes_tags_types.id` |
| `studio_classes_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.studio_classes.id` |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `studio_classes_tags_types`

> Tag type definitions used for studio class tagging.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `name` | `varchar(255)` | ❌ | — |  |
| `is_active` | `boolean` | ❌ | `false` |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `studio_instructors`

> Instructor profiles for studio classes.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `odoo_id` | `varchar(255)` | ✅ | — |  |
| `first_name` | `varchar(255)` | ❌ | — |  |
| `last_name` | `varchar(255)` | ❌ | — |  |
| `full_name` | `varchar(255)` | ❌ | — |  |
| `phone_number` | `varchar(255)` | ❌ | — |  |
| `email` | `varchar(255)` | ✅ | — |  |
| `profile_image_id` | `uuid` | ✅ | — | 🔗 FK → `branch_a.media.id` |
| `title` | `varchar(255)` | ❌ | — |  |
| `bio` | `varchar(255)` | ❌ | — |  |
| `is_active` | `boolean` | ❌ | `false` |  |
| `sequence` | `float8` | ❌ | — |  |
| `translations` | `jsonb` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `studio_members_ratings`

> Member ratings for studio classes.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `member_id` | `uuid` | ❌ | — | 🔗 FK → `master.members.id` |
| `booked_studio_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.studio_bookings.id` |
| `rate` | `smallint` | ❌ | — |  |
| `review` | `text` | ✅ | — |  |
| `other_review` | `text` | ✅ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `studio_package_cancellation`

> Cancellation records for studio packages.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `purchased_package_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.studio_booked_packages.id` |
| `persona_cancelled` | `varchar(255)` | ❌ | — |  |
| `cancelled_by` | `uuid` | ❌ | — |  |
| `cancellation_reason` | `text` | ❌ | — |  |
| `refunded_amount` | `numeric(8,2)` | ❌ | — |  |
| `refund_transaction_id` | `uuid` | ✅ | — | 🔗 FK → `branch_a.transactions.id` |
| `created_by` | `timestamp` | ❌ | — |  |
| `updated_by` | `timestamp` | ✅ | — |  |
| `deleted_by` | `timestamp` | ✅ | — |  |

### `studio_packages`

> Class packages offered in the studio module.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `name` | `varchar(255)` | ❌ | — |  |
| `odoo_product_id` | `varchar(255)` | ❌ | — |  |
| `description` | `text` | ❌ | — |  |
| `number_of_sessions` | `integer` | ❌ | — |  |
| `days_to_expire` | `integer` | ❌ | — |  |
| `price` | `numeric(8,2)` | ❌ | — |  |
| `discounted_price` | `numeric(8,2)` | ✅ | — |  |
| `save_text` | `varchar(255)` | ✅ | — |  |
| `is_active` | `boolean` | ❌ | `false` |  |
| `sequence` | `float8` | ❌ | — |  |
| `translations` | `jsonb` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `studio_services`

> Services available within the studio.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `name` | `varchar(255)` | ❌ | — |  |
| `description` | `text` | ❌ | — |  |
| `status` | `varchar(255)` | ❌ | — |  |
| `image_url` | `uuid` | ❌ | — |  |
| `paymob_wallet_id` | `varchar(255)` | ❌ | — |  |
| `odoo_product_id` | `varchar(255)` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `studio_waiting_list`

> Waiting list entries for fully booked studio classes.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `class_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.studio_classes.id` |
| `reserved_by` | `uuid` | ❌ | — | 🔗 FK → `master.members.id` |
| `reserved_to` | `uuid` | ❌ | — | 🔗 FK → `master.members.id` |
| `notified_at` | `timestamp` | ✅ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

---

## Support

### `support_emails`

> Support email addresses configured for the branch.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `email` | `varchar(255)` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `support_faqs_categories`

> Categories grouping FAQ entries in the support section.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `name` | `varchar(255)` | ❌ | — |  |
| `is_active` | `boolean` | ❌ | `false` |  |
| `sequence` | `float8` | ❌ | — |  |
| `translations` | `jsonb` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `support_faqs_questions`

> FAQ question-answer entries for the member help center.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `faq_category_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.support_faqs_categories.id` |
| `question` | `varchar(255)` | ❌ | — |  |
| `answer` | `text` | ❌ | — |  |
| `is_active` | `boolean` | ❌ | `false` |  |
| `sequence` | `float8` | ❌ | — |  |
| `translations` | `jsonb` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `support_pages_keys`

> Keys identifying static support pages (e.g. privacy policy, terms).

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `key` | `varchar(255)` | ❌ | — |  |
| `is_active` | `boolean` | ❌ | `true` |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `support_pages_pdfs`

> PDF documents linked to support pages.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `page_key_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.support_pages_keys.id` |
| `language_id` | `uuid` | ❌ | — | 🔗 FK → `master.languages.id` |
| `pdf_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.media.id` |
| `is_active` | `boolean` | ❌ | `false` |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `support_settings`

> Configuration settings for the support module.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `key` | `varchar(255)` | ❌ | — |  |
| `value` | `varchar(255)` | ❌ | — |  |
| `is_active` | `boolean` | ❌ | `true` |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `support_ticket_categories`

> Top-level categories for support tickets.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `odoo_id` | `varchar(255)` | ✅ | — |  |
| `name` | `varchar(255)` | ❌ | — |  |
| `is_active` | `boolean` | ❌ | `false` |  |
| `sequence` | `float8` | ❌ | — |  |
| `translations` | `jsonb` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `support_ticket_subcategories`

> Subcategories under a support ticket category.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `ticket_category_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.support_ticket_categories.id` |
| `odoo_id` | `varchar(255)` | ✅ | — |  |
| `name` | `varchar(255)` | ❌ | — |  |
| `is_active` | `boolean` | ❌ | `false` |  |
| `sequence` | `float8` | ❌ | — |  |
| `translations` | `jsonb` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `support_tickets`

> Member-submitted support tickets with status and assignment.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `ticket_subcategory_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.support_ticket_subcategories.id` |
| `member_id` | `uuid` | ❌ | — | 🔗 FK → `master.members.id` |
| `email` | `varchar(255)` | ❌ | — |  |
| `subject` | `varchar(255)` | ❌ | — |  |
| `ticket_body` | `text` | ❌ | — |  |
| `attachment_id` | `uuid` | ✅ | — | 🔗 FK → `branch_a.media.id` |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |
| `is_sent_to_odoo` | `boolean` | ❌ | — |  |
| `odoo_id` | `varchar` | ✅ | — |  |

### `support_tickets_email_ccs`

> Additional email addresses CC'd on support ticket notifications.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `support_email_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.support_emails.id` |
| `ticket_subcategory_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.support_ticket_subcategories.id` |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `support_tutorial_sections`

> Top-level sections of the in-app tutorial guide.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `name` | `varchar(255)` | ❌ | — |  |
| `is_active` | `boolean` | ❌ | `false` |  |
| `sequence` | `float8` | ❌ | — |  |
| `translations` | `jsonb` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `support_tutorial_subsections`

> Subsections within a tutorial section.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `tutorial_section_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.support_tutorial_sections.id` |
| `question` | `varchar(255)` | ❌ | — |  |
| `answer` | `text` | ❌ | — |  |
| `is_active` | `boolean` | ❌ | `false` |  |
| `sequence` | `float8` | ❌ | — |  |
| `translations` | `jsonb` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

---

## Trainers

### `trainers`

> Trainer profiles with bio, certifications, and scheduling info.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `odoo_id` | `varchar(255)` | ✅ | — |  |
| `first_name` | `varchar(255)` | ❌ | — |  |
| `last_name` | `varchar(255)` | ❌ | — |  |
| `full_name` | `varchar(255)` | ❌ | — |  |
| `phone_number` | `varchar(255)` | ❌ | — |  |
| `email` | `varchar(255)` | ✅ | — |  |
| `profile_image_id` | `uuid` | ✅ | — | 🔗 FK → `branch_a.media.id` |
| `title` | `varchar(255)` | ❌ | — |  |
| `bio` | `text` | ❌ | — |  |
| `is_active` | `boolean` | ❌ | `false` |  |
| `sequence` | `float8` | ❌ | — |  |
| `translations` | `jsonb` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `trainers_reservations`

> Slot reservations blocking trainer availability.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `module` | `varchar(255)` | ❌ | — |  |
| `table_name` | `varchar(255)` | ❌ | — |  |
| `record_id` | `uuid` | ❌ | — |  |
| `trainer_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.trainers.id` |
| `reservation_date` | `date` | ❌ | — |  |
| `start_time` | `time(0) without time zone` | ❌ | — |  |
| `end_time` | `time(0) without time zone` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `training_activity_types`

> Type classifications for training activities.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `image_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.media.id` |
| `name` | `varchar(255)` | ❌ | — |  |
| `description` | `text` | ❌ | — |  |
| `ux_layout` | `varchar(255)` | ❌ | — |  |
| `is_active` | `boolean` | ❌ | `false` |  |
| `sequence` | `float8` | ❌ | — |  |
| `translations` | `jsonb` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `training_trainer_activities`

> Maps trainers to the activities they are qualified to deliver.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `trainer_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.trainers.id` |
| `activitiy_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.training_activities.id` |
| `revenue_share` | `json` | ✅ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `training_types_tags`

> Tags associated with training activity types.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `activity_type_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.training_activity_types.id` |
| `name` | `varchar(255)` | ❌ | — |  |
| `is_active` | `boolean` | ❌ | `false` |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

---

## Training

### `training_activities`

> Activities (e.g. yoga, boxing) that trainers offer in sessions.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `activity_type_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.training_activity_types.id` |
| `odoo_product_id` | `varchar(255)` | ❌ | — |  |
| `merchant_username` | `varchar(255)` | ❌ | — |  |
| `name` | `varchar(255)` | ❌ | — |  |
| `description` | `text` | ❌ | — |  |
| `image_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.media.id` |
| `contact_phone` | `varchar(255)` | ✅ | — |  |
| `is_testing` | `boolean` | ❌ | `false` |  |
| `is_active` | `boolean` | ❌ | `false` |  |
| `sequence` | `float8` | ❌ | — |  |
| `rules_regulations` | `text` | ❌ | — |  |
| `cancellation_policy` | `text` | ❌ | — |  |
| `settings` | `json` | ❌ | — |  |
| `translations` | `jsonb` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `training_activities_assets`

> Assets linked to training activities.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `activity_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.training_activities.id` |
| `asset_id` | `uuid` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `training_booked_sessions`

> Individual training session slots booked by a member.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `booking_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.training_bookings.id` |
| `session_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.training_sessions.id` |
| `payment_method` | `varchar(255)` | ❌ | — |  |
| `purchased_package_id` | `uuid` | ✅ | — |  |
| `price` | `numeric(8,2)` | ❌ | — |  |
| `status` | `varchar(255)` | ❌ | — |  |
| `pass_id` | `varchar(255)` | ✅ | — |  |
| `pass_reference` | `varchar(255)` | ✅ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `training_bookings`

> Training session booking transactions (pay-per-session).

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `booked_by` | `uuid` | ❌ | — | 🔗 FK → `master.members.id` |
| `booked_for` | `uuid` | ❌ | — | 🔗 FK → `master.members.id` |
| `source` | `varchar(255)` | ❌ | `'app'` |  |
| `subtotal` | `numeric(8,2)` | ❌ | — |  |
| `discount` | `numeric(8,2)` | ❌ | — |  |
| `total` | `numeric(8,2)` | ❌ | — |  |
| `transaction_id` | `uuid` | ✅ | — | 🔗 FK → `branch_a.transactions.id` |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `training_bookings_cancellation`

> Cancellation records for training bookings.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `booked_session_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.training_booked_sessions.id` |
| `persona_cancelled` | `varchar(255)` | ❌ | — |  |
| `cancelled_by` | `uuid` | ❌ | — |  |
| `cancellation_reason` | `text` | ❌ | — |  |
| `refunded_amount` | `numeric(8,2)` | ❌ | — |  |
| `refund_transaction_id` | `uuid` | ✅ | — | 🔗 FK → `branch_a.transactions.id` |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `training_gallery`

> Gallery images for the training module.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `activity_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.training_activities.id` |
| `media_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.media.id` |
| `is_active` | `boolean` | ❌ | `false` |  |
| `sequence` | `float8` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `training_members_ratings`

> Member ratings for completed training sessions.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `member_id` | `uuid` | ❌ | — | 🔗 FK → `master.members.id` |
| `booked_session_id` | `uuid` | ✅ | — | 🔗 FK → `branch_a.training_booked_sessions.id` |
| `rate` | `integer` | ❌ | — |  |
| `review` | `text` | ✅ | — |  |
| `other_review` | `text` | ✅ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `training_packages`

> Multi-session training packages available for purchase.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `name` | `varchar(255)` | ❌ | — |  |
| `odoo_product_id` | `varchar(255)` | ❌ | — |  |
| `description` | `text` | ❌ | — |  |
| `number_of_sessions` | `integer` | ❌ | — |  |
| `days_to_expire` | `integer` | ❌ | — |  |
| `price` | `numeric(8,2)` | ❌ | — |  |
| `discounted_price` | `numeric(8,2)` | ✅ | — |  |
| `save_text` | `varchar(255)` | ✅ | — |  |
| `is_active` | `boolean` | ❌ | `false` |  |
| `sequence` | `float8` | ❌ | — |  |
| `translations` | `jsonb` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `training_packages_activities`

> Activities included in a training package.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `package_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.training_packages.id` |
| `activity_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.training_activities.id` |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `training_packages_cancellation`

> Cancellation records for purchased training packages.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `purchased_package_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.training_purchased_packages.id` |
| `persona_cancelled` | `varchar(255)` | ❌ | — |  |
| `cancelled_by` | `uuid` | ❌ | — |  |
| `cancellation_reason` | `text` | ❌ | — |  |
| `refunded_amount` | `numeric(8,2)` | ❌ | — |  |
| `refund_transaction_id` | `uuid` | ✅ | — | 🔗 FK → `branch_a.transactions.id` |
| `created_by` | `timestamp` | ❌ | — |  |
| `updated_by` | `timestamp` | ✅ | — |  |
| `deleted_by` | `timestamp` | ✅ | — |  |

### `training_packages_tags`

> Tags linked to training packages.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `package_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.training_packages.id` |
| `tag_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.training_types_tags.id` |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `training_packages_trainers`

> Trainers associated with a training package.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `package_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.training_packages.id` |
| `trainer_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.trainers.id` |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `training_purchased_packages`

> Packages purchased by members for training sessions.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `purchased_by` | `uuid` | ❌ | — | 🔗 FK → `master.members.id` |
| `purchased_for` | `uuid` | ❌ | — | 🔗 FK → `master.members.id` |
| `package_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.training_packages.id` |
| `source` | `varchar(255)` | ❌ | — |  |
| `num_sessions` | `integer` | ❌ | — |  |
| `used_sessions` | `integer` | ❌ | — |  |
| `expiration_date` | `timestamp` | ❌ | — |  |
| `sub_total` | `numeric(8,2)` | ❌ | — |  |
| `discount` | `numeric(8,2)` | ❌ | — |  |
| `total` | `numeric(8,2)` | ❌ | — |  |
| `payment_method` | `varchar(255)` | ❌ | — |  |
| `transaction_id` | `uuid` | ✅ | — | 🔗 FK → `branch_a.transactions.id` |
| `is_cancelled` | `boolean` | ❌ | `false` |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `training_sessions`

> Scheduled training sessions offered by a trainer.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `bracket_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.training_sessions_brackets.id` |
| `asset_id` | `uuid` | ✅ | — |  |
| `date` | `timestamp` | ❌ | — |  |
| `start_time` | `timestamp` | ❌ | — |  |
| `end_time` | `timestamp` | ❌ | — |  |
| `used_capacity` | `integer` | ❌ | — |  |
| `is_active` | `boolean` | ❌ | `false` |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `training_sessions_brackets`

> Bracket/slot configurations within a training session.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `activity_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.training_activities.id` |
| `trainer_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.trainers.id` |
| `asset_id` | `uuid` | ✅ | — |  |
| `name` | `varchar(255)` | ❌ | — |  |
| `is_recurring` | `boolean` | ❌ | — |  |
| `recurring_pattern` | `varchar(255)` | ✅ | — |  |
| `recurring_frequency` | `integer` | ✅ | — |  |
| `start_date` | `timestamp` | ❌ | — |  |
| `end_date` | `timestamp` | ✅ | — |  |
| `days_of_the_week` | `json` | ✅ | — |  |
| `start_time` | `time(0) without time zone` | ❌ | — |  |
| `end_time` | `time(0) without time zone` | ❌ | — |  |
| `interval_duration` | `integer` | ❌ | — |  |
| `interval_price` | `float8` | ❌ | — |  |
| `interval_capacity` | `integer` | ❌ | — |  |
| `min_age` | `integer` | ✅ | `0` |  |
| `max_age` | `integer` | ✅ | `100` |  |
| `gender` | `varchar(255)` | ❌ | `'mixed'` |  |
| `is_active` | `boolean` | ❌ | `false` |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `training_sessions_tags`

> Tags applied to training sessions.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `session_bracket_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.training_sessions_brackets.id` |
| `tag_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.training_types_tags.id` |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `training_sessions_waiting_list`

> Waiting list entries for fully booked training sessions.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `session_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.training_sessions.id` |
| `booked_by` | `uuid` | ❌ | — | 🔗 FK → `master.members.id` |
| `booked_for` | `uuid` | ❌ | — | 🔗 FK → `master.members.id` |
| `notified_at` | `timestamp` | ✅ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `training_settings`

> Configuration settings for the training module.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `key` | `varchar(255)` | ❌ | — |  |
| `value` | `varchar(255)` | ❌ | — |  |
| `is_active` | `boolean` | ❌ | `true` |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

---

## Transactions

### `reported_transactions`

> Transactions flagged or reported for review.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `transaction_id` | `uuid` | ❌ | — | 🔗 FK → `branch_a.transactions.id` |
| `reported_by` | `uuid` | ❌ | — | 🔗 FK → `master.members.id` |
| `reported_to` | `uuid` | ❌ | — | 🔗 FK → `master.members.id` |
| `issue_reported` | `text` | ❌ | — |  |
| `is_responded` | `boolean` | ❌ | `false` |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

### `transactions`

> Financial transaction ledger for all branch-level payments and refunds.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `member_id` | `uuid` | ❌ | — | 🔗 FK → `master.members.id` |
| `payment_method` | `varchar(255)` | ❌ | — |  |
| `payment_medium` | `varchar(255)` | ❌ | `'app'` |  |
| `transaction_type` | `varchar(255)` | ❌ | — |  |
| `wallet_txn_id` | `varchar(255)` | ✅ | — |  |
| `visa_txn_id` | `varchar(255)` | ✅ | — |  |
| `pos_merchant` | `varchar(255)` | ✅ | — |  |
| `pos_terminal_id` | `varchar(255)` | ✅ | — |  |
| `module` | `varchar(255)` | ❌ | — |  |
| `subtotal` | `numeric(8,2)` | ❌ | — |  |
| `fees` | `numeric(8,2)` | ❌ | — |  |
| `total` | `numeric(8,2)` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |
| `status` | `varchar(255)` | ❌ | — |  |
| `balance_before` | `numeric` | ❌ | — |  |

### `wallets_disabled_merchants`

> Records merchants that have been disabled for a specific member wallet.

| Column | Type | Nullable | Default | Notes |
|---|---|---|---|---|
| `id` | `uuid` | ❌ | `gen_random_uuid()` | 🔑 Primary Key |
| `disabled_by` | `uuid` | ❌ | — | 🔗 FK → `master.members.id` |
| `disabled_for` | `uuid` | ❌ | — | 🔗 FK → `master.members.id` |
| `restaurant_id` | `uuid` | ❌ | — |  |
| `created_at` | `timestamptz` | ❌ | `now()` |  |
| `updated_at` | `timestamptz` | ✅ | — |  |
| `deleted_at` | `timestamptz` | ✅ | — |  |

---