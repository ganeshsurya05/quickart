# QuickKart Backend API

## Quick Start

```bash
npm install
npm start
```

Server runs on `http://localhost:5000`

## Default Credentials

**User:**
- Phone: 9876543210
- Password: 1234

**Delivery Partner:**
- Phone: 9888888888
- Password: 1234

## API Endpoints

### Authentication
- `POST /auth/register` - Register user/partner
- `POST /auth/login` - Login user/partner

### Shops
- `GET /shops/nearby` - Get nearby shops
- `GET /shops/:id` - Get shop items

### Orders
- `POST /orders/create` - Create order
- `GET /orders` - Get all orders
- `GET /orders/:id` - Get order details
- `GET /orders/user/:userId` - Get user orders

### Delivery
- `GET /delivery/available-orders` - Get pending orders
- `POST /delivery/accept` - Accept order
- `POST /delivery/update-status` - Update order status

### Admin
- `GET /admin/dashboard` - Dashboard stats
- `GET /admin/users` - All users
- `GET /admin/partners` - All partners
- `GET /admin/orders` - All orders
