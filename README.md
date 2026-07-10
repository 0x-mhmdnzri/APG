# APG (Artix Payment Gateway)

> A modular, provider-agnostic payment gateway platform built with ASP.NET Core MVC and .NET.

---

# Overview

APG (Artix Payment Gateway) is designed as a unified payment platform that hides payment service provider (PSP) implementation details from merchants.

Instead of integrating directly with Pasargad, SEP, Mellat, or other PSPs, merchants integrate once with APG.

APG is responsible for:

* Payment creation
* User redirection
* Transaction verification
* Refunds
* Reversals
* Callback processing
* Merchant webhooks
* Transaction history
* Audit logging
* Multi-gateway support

---

# Goals

* Provider-independent architecture
* Clean Architecture
* Domain-Driven Design (DDD)
* Extensible gateway integrations
* High availability
* Idempotent APIs
* Complete audit trail
* Secure payment processing

---

# High-Level Architecture

```
                    Merchant Application
                            │
                            │ HTTPS
                            ▼
                 ┌──────────────────────────┐
                 │        APG.Web           │
                 │ ASP.NET Core MVC         │
                 └────────────┬─────────────┘
                              │
              ┌───────────────┴───────────────┐
              ▼                               ▼
      Application Layer               MVC Views
              │
              ▼
         Domain Layer
              │
              ▼
     Infrastructure Layer
              │
    ┌─────────┴─────────────┐
    ▼                       ▼
 SQL Server             Payment Providers
                             │
          ┌──────────────────┼────────────────────┐
          ▼                  ▼                    ▼
      Pasargad             SEP               ZarinPal
```

---

# Solution Structure

```
APG
│
├── src
│   ├── APG.Web
│   ├── APG.Application
│   ├── APG.Domain
│   ├── APG.Infrastructure
│   ├── APG.Contracts
│   └── APG.SharedKernel
│
├── tests
│   ├── APG.UnitTests
│   └── APG.IntegrationTests
│
├── docker-compose.yml
├── Directory.Build.props
├── Directory.Packages.props
└── README.md
```

---

# Project Responsibilities

## APG.Web

Presentation layer.

Responsibilities:

* REST APIs
* MVC Views
* Redirect users
* Receive callbacks
* Authentication
* Authorization
* Model validation

---

## APG.Application

Application use cases.

Responsibilities:

* Commands
* Queries
* Payment workflow
* Validation
* Business orchestration

---

## APG.Domain

Core business rules.

Contains:

* Aggregates
* Entities
* Value Objects
* Domain Events
* Enumerations
* Repository Contracts

No external dependencies.

---

## APG.Infrastructure

Infrastructure implementations.

Contains:

* Entity Framework Core
* SQL Server
* Payment gateway clients
* RabbitMQ
* Caching
* Logging
* External services

---

## APG.Contracts

Shared DTOs.

Contains:

* Requests
* Responses
* API Models

---

## APG.SharedKernel

Common abstractions.

Contains:

* Result pattern
* Base Entity
* Base Aggregate
* Exceptions
* Constants

---

# Payment Lifecycle

```
Merchant

    │

POST /api/payments

    │

    ▼

Create Payment

    │

    ▼

Generate Transaction

    │

    ▼

Redirect Customer

    │

    ▼

Payment Provider

    │

    ▼

Callback

    │

    ▼

Verify Transaction

    │

    ▼

Update Database

    │

    ▼

Notify Merchant
```

---

# Payment State Machine

```
Pending
    │
    ▼
Redirected
    │
    ▼
CallbackReceived
    │
    ▼
Verifying
    │
    ├──────────────┐
    ▼              ▼
Verified      VerificationFailed
    │
    ▼
Settled
    │
    ▼
Refunded
```

---

# API Endpoints

---

## Create Payment

```
POST /api/payments
```

Creates a new payment request.

Request

```json
{
  "amount": 100000,
  "currency": "IRR",
  "callbackUrl": "https://merchant.com/payment/callback",
  "invoiceNumber": "INV-1001",
  "description": "Order Payment",
  "gateway": "Pasargad"
}
```

Response

```json
{
  "paymentId": "GUID",
  "status": "Pending",
  "redirectUrl": "https://pep.shaparak.ir/payment.aspx?... "
}
```

---

## Get Payment

```
GET /api/payments/{paymentId}
```

Returns payment details.

---

## Verify Payment

```
POST /api/payments/{paymentId}/verify
```

Performs server-to-server verification.

Normally called internally after callback.

---

## Refund Payment

```
POST /api/payments/{paymentId}/refund
```

Refunds a successful payment.

---

## Reverse Transaction

```
POST /api/payments/{paymentId}/reverse
```

Reverses a payment before settlement.

---

## Get Transactions

```
GET /api/transactions
```

Returns paginated transaction history.

Supports filtering by:

* Status
* Gateway
* Merchant
* Date
* Invoice Number

---

## Get Transaction

```
GET /api/transactions/{transactionId}
```

Returns transaction details.

---

## Register Webhook

```
POST /api/webhooks
```

Registers a merchant webhook endpoint.

---

## Pasargad Callback

```
POST /callback/pasargad
```

Receives callback from Pasargad.

Responsibilities:

* Validate callback
* Verify payment
* Update payment status
* Notify merchant

---

## Health Check

```
GET /health
```

Returns application health.

---

# Gateway Abstraction

```
                    IPaymentGateway
                           ▲
        ┌──────────────────┼──────────────────┐
        │                  │                  │
        ▼                  ▼                  ▼
PasargadGateway      SepGateway      ZarinPalGateway
```

Every gateway implements the same contract.

Example operations:

* CreatePayment
* VerifyPayment
* ReversePayment
* RefundPayment

---

# Database Overview

```
Merchant
    │
    ├────────────┐
    ▼            ▼

Payment      Webhook

    │
    ▼

Transaction

    │
    ▼

Refund
```

---

# Security

Implemented security measures include:

* HTTPS only
* HMAC request signing (where supported)
* JWT authentication for merchant APIs
* API keys
* Idempotency keys
* Request validation
* Callback verification
* Replay attack prevention
* Audit logging

---

# Error Handling

All APIs return a consistent response envelope.

```json
{
  "success": true,
  "data": {},
  "errors": [],
  "traceId": "..."
}
```

---

# Logging

Every request generates a correlation identifier.

Logged information includes:

* Merchant ID
* Payment ID
* Transaction ID
* Gateway
* Processing duration
* Client IP
* Request outcome

Sensitive data such as card numbers and CVV values are never logged.

---

# Planned Features

* Pasargad integration
* SEP integration
* Mellat integration
* ZarinPal integration
* Wallet support
* Scheduled settlements
* Webhook retry queue
* RabbitMQ event publishing
* Dashboard
* OpenTelemetry
* Prometheus metrics
* Grafana dashboards
* Docker support
* Kubernetes deployment
* Multi-tenancy
* Rate limiting
* Distributed caching
* Outbox pattern
* Inbox pattern
* Background jobs
* Automatic reconciliation

---

# Technology Stack

* .NET 10
* ASP.NET Core MVC
* Entity Framework Core
* SQL Server
* RabbitMQ
* Docker
* Redis
* Serilog
* OpenTelemetry
* Swagger / OpenAPI
* xUnit

---

# Design Principles

* Provider-agnostic domain model
* Single Responsibility Principle
* Dependency Inversion Principle
* Clean Architecture
* CQRS-ready application layer
* Idempotent write operations
* Event-driven integrations
* Immutable audit history
* Explicit state transitions
* Secure-by-default APIs
