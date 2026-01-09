# Database Schema Architecture

This system utilizes a relational PostgreSQL schema designed for high integrity and clear auditing of the payment lifecycle.

## 1. Merchants Table
Contains the core profile and authentication credentials for onboarded businesses.
* **Primary Key:** `id` (UUID)

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `id` | UUID | Yes | Unique Merchant ID (Auto-generated) |
| `name` | VARCHAR(255) | Yes | Name of the merchant |
| `email` | VARCHAR(255) | Yes | Unique email address |
| `api_key` | VARCHAR(64) | Yes | Public key for API authentication |
| `api_secret` | VARCHAR(64) | Yes | Secret key for API authentication |
| `is_active` | BOOLEAN | Yes | Defaults to `true` |
| `created_at` | TIMESTAMP | Yes | Creation time |

## 2. Orders Table
Logs the payment "intent." A merchant creates an order before a customer attempts to pay.
* **Primary Key:** `id` (String: "order_" + 16 chars)
* **Foreign Key:** `merchant_id` references `Merchants(id)`

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `id` | VARCHAR(64) | Yes | Unique Order ID |
| `merchant_id` | UUID | Yes | **FK** to Merchants table |
| `amount` | INTEGER | Yes | Amount in paise (Min 100) |
| `currency` | VARCHAR(3) | Yes | Currency Code (Default: INR) |
| `status` | VARCHAR(20) | Yes | `created`, `paid` |
| `receipt` | VARCHAR(255) | No | Optional merchant receipt ID |
| `notes` | JSONB | No | Metadata key-value pairs |

## 3. Payments Table
Records every transaction attempt. Each order may have multiple payment records if initial attempts fail.
* **Primary Key:** `id` (String: "pay_" + 16 chars)
* **Foreign Keys:** * `merchant_id` references `Merchants(id)`
    * `order_id` references `Orders(id)`

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `id` | VARCHAR(64) | Yes | Unique Payment ID |
| `order_id` | VARCHAR(64) | Yes | **FK** to Orders table |
| `merchant_id` | UUID | Yes | **FK** to Merchants table |
| `amount` | INTEGER | Yes | Transaction amount in paise |
| `method` | VARCHAR(20) | Yes | `upi` or `card` |
| `status` | VARCHAR(20) | Yes | `processing`, `success`, `failed` |
| `vpa` | VARCHAR(255) | No | UPI ID (Only for UPI method) |
| `card_network`| VARCHAR(20) | No | `visa`, `mastercard`, etc. |
| `card_last4` | VARCHAR(4) | No | Last 4 digits of card |
| `error_code` | VARCHAR(50) | No | Error code if failed |
| `error_desc` | TEXT | No | Detailed error message |

## Entity Relationships & Constraints

## Logic Overview
- Merchants (1) : (N) Orders: A merchant can generate unlimited payment requests.

- Orders (1) : (N) Payments: Supports "Retry Logic." If a user's card fails, they can try a different method under the same Order ID.

- Data Integrity: Deleting a Merchant will restrict or cascade (depending on policy) the associated Orders and Payments to maintain audit trails.