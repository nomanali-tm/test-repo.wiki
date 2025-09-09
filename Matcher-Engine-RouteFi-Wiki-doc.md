# RouteFi Matcher Engine API Documentation

**Base URL:** `http://13.134.143.39:3000`

## Overview

The RouteFi Matcher Engine provides a comprehensive API for managing decentralized exchange orders, token mappings, price feeds, and system health monitoring. This API enables frontend applications to create, manage, and track trading orders with advanced matching capabilities.

## Table of Contents

- [Health Endpoints](#health-endpoints)
- [Order Management](#order-management)
- [Token Mapping Management](#token-mapping-management)
- [Price Feed](#price-feed)
- [Matcher](#matcher)
- [Data Models](#data-models)
- [Error Handling](#error-handling)

---

## Health Endpoints

### Check System Health

```http
GET /health
```

**Description:** Returns overall system health status including database connectivity.

**Response:**

```json
{
  "status": "healthy",
  "timestamp": "2024-01-15T10:30:00.000Z",
  "uptime": 3600.5,
  "database": "connected",
  "version": "1.0.0"
}
```

### Readiness Check

```http
GET /health/ready
```

**Description:** Kubernetes readiness probe endpoint.

**Response:**

```json
{
  "status": "ready",
  "timestamp": "2024-01-15T10:30:00.000Z",
  "database": "connected"
}
```

### Liveness Check

```http
GET /health/live
```

**Description:** Kubernetes liveness probe endpoint.

**Response:**

```json
{
  "status": "alive",
  "timestamp": "2024-01-15T10:30:00.000Z",
  "uptime": 3600.5
}
```

---

## Order Management

### Create Order

```http
POST /orders
Content-Type: application/json
```

**Description:** Creates a new trading order.

**Request Body:**

```json
{
  "tokenIn": "0x55d398326f99059fF775485246999027B3197955",
  "tokenOut": "0xbb4CdB9CBd36B01bD1cBaEBF2De08d9173bc095c",
  "amountIn": "1000000000000000000000",
  "minAmountReceive": "1000000000000000000",
  "nonce": 1756892980382,
  "expiry": 1756896580,
  "creator": "0xB8a70eCf2bf8B28F62B54E2C5A6C934Cc292d9e9",
  "chainId": 56,
  "signature": "0x1234567890abcdef...",
  "orderType": "buy",
  "slippage": "0.5"
}
```

**Response (201 Created):**

```json
{
  "id": "64f8a1b2c3d4e5f6a7b8c9d0",
  "creator": "0xB8a70eCf2bf8B28F62B54E2C5A6C934Cc292d9e9",
  "tokenIn": "0x55d398326f99059fF775485246999027B3197955",
  "tokenOut": "0xbb4CdB9CBd36B01bD1cBaEBF2De08d9173bc095c",
  "amountIn": "1000000000000000000000",
  "minAmountReceive": "1000000000000000000",
  "nonce": 1756892980382,
  "expiry": 1756896580,
  "status": "pending",
  "orderType": "buy",
  "limitPrice": "1000000000000000000",
  "pair": "USDT/BNB",
  "chainId": 56,
  "signature": "0x1234567890abcdef...",
  "slippage": "0.5",
  "createdAt": "2024-01-15T10:30:00.000Z",
  "updatedAt": "2024-01-15T10:30:00.000Z"
}
```

### Get Orders

```http
GET /orders?tokenIn=0x...&tokenOut=0x...&status=pending&orderType=buy&limit=50&offset=0
```

**Description:** Retrieves orders with optional filtering.

**Query Parameters:**

- `tokenIn` (optional): Input token address
- `tokenOut` (optional): Output token address
- `status` (optional): Order status (`pending`, `executed`, `cancelled`, `expired`)
- `orderType` (optional): Order type (`buy`, `sell`)
- `limit` (optional): Number of orders to return (default: 100)
- `offset` (optional): Number of orders to skip (default: 0)

**Response:**

```json
{
  "orders": [
    {
      "id": "64f8a1b2c3d4e5f6a7b8c9d0",
      "creator": "0xB8a70eCf2bf8B28F62B54E2C5A6C934Cc292d9e9",
      "tokenIn": "0x55d398326f99059fF775485246999027B3197955",
      "tokenOut": "0xbb4CdB9CBd36B01bD1cBaEBF2De08d9173bc095c",
      "amountIn": "1000000000000000000000",
      "minAmountReceive": "1000000000000000000",
      "nonce": 1756892980382,
      "expiry": 1756896580,
      "status": "pending",
      "orderType": "buy",
      "limitPrice": "1000000000000000000",
      "pair": "USDT/BNB",
      "chainId": 56,
      "signature": "0x1234567890abcdef...",
      "slippage": "0.5",
      "createdAt": "2024-01-15T10:30:00.000Z",
      "updatedAt": "2024-01-15T10:30:00.000Z"
    }
  ],
  "total": 1
}
```

### Get Order by ID

```http
GET /orders/{id}
```

**Description:** Retrieves a specific order by its ID.

**Path Parameters:**

- `id`: Order ID

**Response:**

```json
{
  "id": "64f8a1b2c3d4e5f6a7b8c9d0",
  "creator": "0xB8a70eCf2bf8B28F62B54E2C5A6C934Cc292d9e9",
  "tokenIn": "0x55d398326f99059fF775485246999027B3197955",
  "tokenOut": "0xbb4CdB9CBd36B01bD1cBaEBF2De08d9173bc095c",
  "amountIn": "1000000000000000000000",
  "minAmountReceive": "1000000000000000000",
  "nonce": 1756892980382,
  "expiry": 1756896580,
  "status": "pending",
  "orderType": "buy",
  "limitPrice": "1000000000000000000",
  "pair": "USDT/BNB",
  "chainId": 56,
  "signature": "0x1234567890abcdef...",
  "slippage": "0.5",
  "createdAt": "2024-01-15T10:30:00.000Z",
  "updatedAt": "2024-01-15T10:30:00.000Z"
}
```

### Get Orders by Creator

```http
GET /orders/creator/{creator}
```

**Description:** Retrieves all orders created by a specific address.

**Path Parameters:**

- `creator`: Creator's wallet address

**Response:**

```json
[
  {
    "id": "64f8a1b2c3d4e5f6a7b8c9d0",
    "creator": "0xB8a70eCf2bf8B28F62B54E2C5A6C934Cc292d9e9",
    "tokenIn": "0x55d398326f99059fF775485246999027B3197955",
    "tokenOut": "0xbb4CdB9CBd36B01bD1cBaEBF2De08d9173bc095c",
    "amountIn": "1000000000000000000000",
    "minAmountReceive": "1000000000000000000",
    "nonce": 1756892980382,
    "expiry": 1756896580,
    "status": "pending",
    "orderType": "buy",
    "limitPrice": "1000000000000000000",
    "pair": "USDT/BNB",
    "chainId": 56,
    "signature": "0x1234567890abcdef...",
    "slippage": "0.5",
    "createdAt": "2024-01-15T10:30:00.000Z",
    "updatedAt": "2024-01-15T10:30:00.000Z"
  }
]
```

### Cancel Order

```http
PATCH /orders/{id}/cancel
Content-Type: application/json
```

**Description:** Cancels an existing order.

**Path Parameters:**

- `id`: Order ID

**Request Body:**

```json
{
  "signature": "0x1234567890abcdef..."
}
```

**Response:**

```json
{
  "id": "64f8a1b2c3d4e5f6a7b8c9d0",
  "creator": "0xB8a70eCf2bf8B28F62B54E2C5A6C934Cc292d9e9",
  "tokenIn": "0x55d398326f99059fF775485246999027B3197955",
  "tokenOut": "0xbb4CdB9CBd36B01bD1cBaEBF2De08d9173bc095c",
  "amountIn": "1000000000000000000000",
  "minAmountReceive": "1000000000000000000",
  "nonce": 1756892980382,
  "expiry": 1756896580,
  "status": "cancelled",
  "orderType": "buy",
  "limitPrice": "1000000000000000000",
  "pair": "USDT/BNB",
  "chainId": 56,
  "signature": "0x1234567890abcdef...",
  "slippage": "0.5",
  "createdAt": "2024-01-15T10:30:00.000Z",
  "updatedAt": "2024-01-15T10:35:00.000Z"
}
```

---

## Token Mapping Management

### Add Token Mapping

```http
POST /token-mappings
Content-Type: application/json
```

**Description:** Adds a new token mapping to the system.

**Request Body:**

```json
{
  "tokenAddress": "0x55d398326f99059fF775485246999027B3197955",
  "symbol": "USDT",
  "name": "Tether USD",
  "cmcId": 825,
  "decimals": 18,
  "isActive": true
}
```

**Response (201 Created):**

```json
{
  "id": "64f8a1b2c3d4e5f6a7b8c9d1",
  "tokenAddress": "0x55d398326f99059fF775485246999027B3197955",
  "symbol": "USDT",
  "name": "Tether USD",
  "cmcId": 825,
  "decimals": 18,
  "isActive": true,
  "createdAt": "2024-01-15T10:30:00.000Z",
  "updatedAt": "2024-01-15T10:30:00.000Z"
}
```

### Get All Token Mappings

```http
GET /token-mappings
```

**Description:** Retrieves all token mappings.

**Response:**

```json
[
  {
    "id": "64f8a1b2c3d4e5f6a7b8c9d1",
    "tokenAddress": "0x55d398326f99059fF775485246999027B3197955",
    "symbol": "USDT",
    "name": "Tether USD",
    "cmcId": 825,
    "decimals": 18,
    "isActive": true,
    "createdAt": "2024-01-15T10:30:00.000Z",
    "updatedAt": "2024-01-15T10:30:00.000Z"
  },
  {
    "id": "64f8a1b2c3d4e5f6a7b8c9d2",
    "tokenAddress": "0xbb4CdB9CBd36B01bD1cBaEBF2De08d9173bc095c",
    "symbol": "BNB",
    "name": "BNB",
    "cmcId": 1839,
    "decimals": 18,
    "isActive": true,
    "createdAt": "2024-01-15T10:30:00.000Z",
    "updatedAt": "2024-01-15T10:30:00.000Z"
  }
]
```

### Get Token Mapping by ID

```http
GET /token-mappings/{id}
```

**Description:** Retrieves a specific token mapping by its ID.

**Path Parameters:**

- `id`: Token mapping ID

**Response:**

```json
{
  "id": "64f8a1b2c3d4e5f6a7b8c9d1",
  "tokenAddress": "0x55d398326f99059fF775485246999027B3197955",
  "symbol": "USDT",
  "name": "Tether USD",
  "cmcId": 825,
  "decimals": 18,
  "isActive": true,
  "createdAt": "2024-01-15T10:30:00.000Z",
  "updatedAt": "2024-01-15T10:30:00.000Z"
}
```

### Toggle Token Status

```http
PATCH /token-mappings/{tokenAddress}/status
Content-Type: application/json
```

**Description:** Activates or deactivates a token mapping.

**Path Parameters:**

- `tokenAddress`: Token contract address

**Request Body:**

```json
{
  "isActive": false
}
```

**Response:**

```json
{
  "id": "64f8a1b2c3d4e5f6a7b8c9d1",
  "tokenAddress": "0x55d398326f99059fF775485246999027B3197955",
  "symbol": "USDT",
  "name": "Tether USD",
  "cmcId": 825,
  "decimals": 18,
  "isActive": false,
  "createdAt": "2024-01-15T10:30:00.000Z",
  "updatedAt": "2024-01-15T10:35:00.000Z"
}
```

---

## Price Feed

### Get Price

```http
GET /price-feed?tokenIn=0x...&tokenOut=0x...
```

**Description:** Gets the current price for a token pair.

**Query Parameters:**

- `tokenIn`: Input token address
- `tokenOut`: Output token address

**Response:**

```json
{
  "tokenIn": "0x55d398326f99059fF775485246999027B3197955",
  "tokenOut": "0xbb4CdB9CBd36B01bD1cBaEBF2De08d9173bc095c",
  "price": "0.0003"
}
```

### Get All Prices

```http
GET /price-feed/prices
```

**Description:** Gets prices for all supported token pairs.

**Response:**

```json
{
  "USDT/BNB": "0.0003",
  "USDT/ETH": "0.0004",
  "BNB/ETH": "1.33"
}
```

---

## Matcher

### Test Matcher

```http
POST /matcher/test
```

**Description:** Tests the matcher functionality.

**Response:**

```json
{
  "message": "Matcher test completed",
  "status": "success"
}
```

---

## Data Models

### Order Status

- `pending`: Order is waiting to be matched
- `executed`: Order has been successfully executed
- `cancelled`: Order has been cancelled by creator
- `expired`: Order has expired

### Order Type

- `buy`: Buy order (selling tokenIn for tokenOut)
- `sell`: Sell order (buying tokenIn with tokenOut)

### Order Response Fields

- `id`: Unique order identifier
- `creator`: Wallet address of order creator
- `tokenIn`: Input token contract address
- `tokenOut`: Output token contract address
- `amountIn`: Amount of input token (in wei)
- `minAmountReceive`: Minimum amount to receive (in wei)
- `nonce`: Unique nonce for order
- `expiry`: Order expiry timestamp (Unix)
- `status`: Current order status
- `orderType`: Type of order (buy/sell)
- `limitPrice`: Limit price for the order
- `pair`: Human-readable token pair (e.g., "USDT/BNB")
- `chainId`: Blockchain network ID
- `signature`: Cryptographic signature
- `slippage`: Slippage tolerance percentage
- `executedAmount`: Amount actually executed (if executed)
- `receivedAmount`: Amount actually received (if executed)
- `transactionHash`: Blockchain transaction hash (if executed)
- `executedAt`: Execution timestamp (if executed)
- `createdAt`: Order creation timestamp
- `updatedAt`: Last update timestamp

---

## Error Handling

### Common Error Responses

**400 Bad Request:**

```json
{
  "statusCode": 400,
  "message": "Validation failed",
  "error": "Bad Request"
}
```

**404 Not Found:**

```json
{
  "statusCode": 404,
  "message": "Order not found",
  "error": "Not Found"
}
```

**500 Internal Server Error:**

```json
{
  "statusCode": 500,
  "message": "Internal server error",
  "error": "Internal Server Error"
}
```

### Validation Errors

The API uses class-validator for request validation. Common validation errors include:

- Invalid Ethereum address format
- Missing required fields
- Invalid enum values
- Invalid number formats
- Expired timestamps

---

## Integration Notes

### Authentication

Currently, the API does not require authentication. All endpoints are publicly accessible.

### Rate Limiting

No rate limiting is currently implemented. Consider implementing rate limiting for production use.

### WebSocket Support

The API currently only supports HTTP/HTTPS. WebSocket support for real-time updates may be added in future versions.

### CORS

Ensure CORS is properly configured for your frontend domain.

### Error Handling

Always check the HTTP status code and handle errors appropriately in your frontend application.

---

---

_This documentation is generated for RouteFi Matcher Engine v1.0.0_
