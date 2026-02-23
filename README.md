# Diagram Sistem e-wallet

```mermaid
erDiagram

USER {
  string user_id PK
  varchar(100) full_name
  varchar(100) email
  varchar(20) phone_number
  varchar(100) password
  datetime registered_at
}

WALLET {
  string wallet_id PK
  string user_id FK
  decimal saldo
  string status
}

TRANSACTION {
  string transaction_id PK
  string wallet_id FK
  string type
  decimal amount
  string description
  datetime created_at
}

MERCHANT {
  string merchant_id PK
  string merchant_name
  string category
  string account_number
}

PAYMENT {
  string payment_id PK
  string transaction_id FK
  string merchant_id FK
  string status
}

TOP_UP {
  string topup_id PK
  string transaction_id FK
  string method
  string status
}

USER ||--|| WALLET : "memiliki"
WALLET ||--o{ TRANSACTION : "mencatat"
TRANSACTION ||--o| PAYMENT : "detail"
TRANSACTION ||--o| TOP_UP : "detail"
PAYMENT }o--|| MERCHANT : "menerima"



```