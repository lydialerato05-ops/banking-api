# 🏦 Banking & Transaction API

A production-ready RESTful Banking API built with **Spring Boot 3**, **Spring Data JPA**, and an **H2 in-memory database**.

---

## 🚀 Tech Stack

| Layer        | Technology                  |
|--------------|-----------------------------|
| Framework    | Spring Boot 3.2             |
| Language     | Java 17                     |
| Database     | H2 (in-memory)              |
| ORM          | Spring Data JPA / Hibernate |
| Validation   | Jakarta Bean Validation     |
| Build Tool   | Maven                       |
| Boilerplate  | Lombok                      |

---

## 📁 Project Structure

```
banking-api/
├── src/
│   ├── main/
│   │   ├── java/com/banking/
│   │   │   ├── BankingApiApplication.java      # Entry point
│   │   │   ├── controller/
│   │   │   │   ├── AccountController.java      # Account endpoints
│   │   │   │   └── TransactionController.java  # Transaction endpoints
│   │   │   ├── service/
│   │   │   │   ├── AccountService.java         # Account business logic
│   │   │   │   └── TransactionService.java     # Transaction + transfer logic
│   │   │   ├── model/
│   │   │   │   ├── Account.java                # Account entity
│   │   │   │   └── Transaction.java            # Transaction entity
│   │   │   ├── repository/
│   │   │   │   ├── AccountRepository.java
│   │   │   │   └── TransactionRepository.java
│   │   │   ├── dto/
│   │   │   │   └── BankingDtos.java            # All request/response DTOs
│   │   │   └── exception/
│   │   │       ├── AccountNotFoundException.java
│   │   │       ├── InsufficientFundsException.java
│   │   │       └── GlobalExceptionHandler.java
│   │   └── resources/
│   │       ├── application.properties          # App config
│   │       └── data.sql                        # Seed data
│   └── test/
│       └── java/com/banking/
│           └── BankingApiApplicationTests.java # Integration tests
└── pom.xml
```

---

## ▶️ Running the Application

```bash
# Clone / navigate to project
cd banking-api

# Build and run
./mvnw spring-boot:run

# Or build the JAR
./mvnw clean package
java -jar target/banking-api-1.0.0.jar
```

API will be available at: **http://localhost:8080**

H2 Console: **http://localhost:8080/h2-console**
- JDBC URL: `jdbc:h2:mem:bankingdb`
- Username: `sa`
- Password: *(empty)*

---

## 📌 API Endpoints

### Accounts — `/api/v1/accounts`

| Method | Endpoint                        | Description                  |
|--------|---------------------------------|------------------------------|
| POST   | `/api/v1/accounts`              | Create a new account         |
| GET    | `/api/v1/accounts`              | List all accounts            |
| GET    | `/api/v1/accounts/{id}`         | Get account by ID            |
| GET    | `/api/v1/accounts/number/{num}` | Get account by number        |
| GET    | `/api/v1/accounts/{id}/summary` | Balance summary + stats      |
| GET    | `/api/v1/accounts/search?name=` | Search by owner name         |
| PUT    | `/api/v1/accounts/{id}`         | Update account               |
| DELETE | `/api/v1/accounts/{id}`         | Delete account               |

### Transactions — `/api/v1/transactions`

| Method | Endpoint                              | Description                    |
|--------|---------------------------------------|--------------------------------|
| POST   | `/api/v1/transactions`                | Debit or Credit an account     |
| POST   | `/api/v1/transactions/transfer`       | Transfer between accounts      |
| GET    | `/api/v1/transactions`                | All transactions               |
| GET    | `/api/v1/transactions/account/{id}`   | Transactions for one account   |
| GET    | `/api/v1/transactions/ref/{ref}`      | Look up by reference number    |

---

## 🧾 Sample Requests

### Create Account
```json
POST /api/v1/accounts
{
  "ownerName": "Lerato Dlamini",
  "accountType": "SAVINGS",
  "initialDeposit": 5000.00
}
```

### Deposit (Credit)
```json
POST /api/v1/transactions
{
  "accountId": 1,
  "transactionType": "CREDIT",
  "amount": 1500.00,
  "description": "Salary deposit"
}
```

### Withdraw (Debit)
```json
POST /api/v1/transactions
{
  "accountId": 1,
  "transactionType": "DEBIT",
  "amount": 250.00,
  "description": "Grocery store"
}
```

### Transfer Between Accounts
```json
POST /api/v1/transactions/transfer
{
  "fromAccountId": 1,
  "toAccountId": 2,
  "amount": 1000.00,
  "description": "Rent payment"
}
```

---

## 🧪 Running Tests

```bash
./mvnw test
```

Tests cover:
- Account creation
- Credit & debit transactions
- Overdraft protection (insufficient funds)
- Fund transfers between accounts

---

## 🔒 Business Rules

- ❌ Debit blocked if balance is insufficient
- ❌ Transfers to the same account are rejected
- ❌ Transactions on SUSPENDED/CLOSED accounts are rejected
- ✅ All amounts validated (must be > 0)
- ✅ Unique account numbers auto-generated
- ✅ Unique reference numbers per transaction

---

## 🗃️ Enums

**AccountType:** `SAVINGS`, `CHEQUE`, `FIXED_DEPOSIT`

**AccountStatus:** `ACTIVE`, `SUSPENDED`, `CLOSED`

**TransactionType:** `CREDIT`, `DEBIT`, `TRANSFER`

**TransactionStatus:** `PENDING`, `COMPLETED`, `FAILED`, `REVERSED`
