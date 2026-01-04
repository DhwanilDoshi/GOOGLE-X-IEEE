# SIAMS - Smart Inventory & Accounts Management System

A modern, production-ready inventory management system with real-time analytics, customer debt tracking, and comprehensive reporting capabilities.

![SIAMS Dashboard](https://via.placeholder.com/800x400?text=SIAMS+Dashboard)

## Features

### Core Features
- **Product Management** - Track products with SKUs, categories, stock levels, and pricing
- **Purchase Management** - Record purchases from suppliers with automatic stock updates
- **Sales Management** - Process sales with partial payment support and profit tracking
- **Customer & Supplier Management** - Complete contact database
- **Real-time Stock Tracking** - Automatic inventory updates with low stock alerts

### Financial Features
- **Debt Tracking** - See exactly who owes what at a glance
- **Profit Analytics** - Automatic profit calculation per sale
- **Financial Dashboard** - Revenue, expenses, and outstanding receivables
- **Payment Recording** - Track partial payments and outstanding balances

### Authentication & Security
- **Email/Password Authentication** - Secure JWT-based auth
- **Role-Based Access** - Admin, Manager, and Staff roles
- **User Management** - Admins can manage all users

### Analytics & Reporting
- **Interactive Dashboard** - Charts showing sales trends, top products, and debts
- **Excel Export** - Download reports for inventory, sales, purchases, and debts
- **Low Stock Alerts** - Visual indicators for items below minimum stock

## Tech Stack

### Backend
- **FastAPI** - Modern Python web framework
- **SQLAlchemy** - SQL toolkit and ORM
- **SQLite** - Lightweight database (easily upgradable to PostgreSQL)
- **JWT Authentication** - Secure token-based auth
- **Pydantic** - Data validation

### Frontend
- **React 18** - UI library
- **Vite** - Fast build tool
- **TailwindCSS** - Utility-first CSS
- **Chart.js** - Beautiful charts
- **React Router** - Client-side routing
- **Axios** - HTTP client
- **React Hot Toast** - Notifications

## Quick Start

### Prerequisites
- Python 3.9+
- Node.js 18+
- npm or yarn

### Backend Setup

```bash
# Navigate to backend directory
cd backend

# Create virtual environment (recommended)
py -3.11 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Start the server
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

The API will be available at `http://localhost:8000`
- API Docs: `http://localhost:8000/docs`
- Health Check: `http://localhost:8000/health`

### Frontend Setup

```bash
# Navigate to frontend directory
cd frontend

# Install dependencies
npm install

# Start development server
npm run dev
```

The app will be available at `http://localhost:5173`

## First Time Setup

1. **Start both backend and frontend** (follow Quick Start above)

2. **Create your first user account**
   - Navigate to `http://localhost:5173/register`
   - Fill in your details
   - The first user will be created as a regular user

3. **Make yourself an admin** (one-time setup)
   ```bash
   # Using the API directly
   curl -X PUT "http://localhost:8000/api/users/1" \
     -H "Authorization: Bearer YOUR_TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"role": "admin"}'
   ```
   Or use the Swagger UI at `/docs` to update the user role.

4. **Add your data**
   - Create categories (Settings page)
   - Add suppliers (Suppliers page)
   - Add customers (Customers page)
   - Add products (Products page)
   - Start recording purchases and sales!

## Project Structure

```
siams/
├── backend/
│   ├── app/
│   │   ├── __init__.py
│   │   ├── main.py          # FastAPI app setup
│   │   ├── config.py        # App configuration
│   │   ├── database.py      # Database connection
│   │   ├── models.py        # SQLAlchemy models
│   │   ├── schemas.py       # Pydantic schemas
│   │   ├── crud.py          # Database operations
│   │   ├── auth.py          # Authentication logic
│   │   └── routes.py        # API endpoints
│   └── requirements.txt
│
├── frontend/
│   ├── src/
│   │   ├── components/      # Reusable components
│   │   │   └── Layout.jsx   # App layout with sidebar
│   │   ├── context/
│   │   │   └── AuthContext.jsx
│   │   ├── pages/           # Page components
│   │   │   ├── Dashboard.jsx
│   │   │   ├── Products.jsx
│   │   │   ├── Purchases.jsx
│   │   │   ├── Sales.jsx
│   │   │   ├── Customers.jsx
│   │   │   ├── Suppliers.jsx
│   │   │   ├── Debts.jsx
│   │   │   ├── Users.jsx
│   │   │   ├── Settings.jsx
│   │   │   ├── Reports.jsx
│   │   │   ├── Login.jsx
│   │   │   └── Register.jsx
│   │   ├── services/
│   │   │   └── api.js       # API client
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── index.css
│   ├── index.html
│   ├── package.json
│   ├── tailwind.config.js
│   ├── postcss.config.js
│   └── vite.config.js
│
└── README.md
```

## API Endpoints

### Authentication
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/register` | Register new user |
| POST | `/api/auth/login` | Login and get token |
| GET | `/api/auth/me` | Get current user |
| PUT | `/api/auth/me` | Update current user |

### Products
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/products` | List all products |
| POST | `/api/products` | Create product |
| GET | `/api/products/{id}` | Get product |
| PUT | `/api/products/{id}` | Update product |

### Sales & Purchases
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/sales` | List all sales |
| POST | `/api/sales` | Create sale |
| GET | `/api/purchases` | List all purchases |
| POST | `/api/purchases` | Create purchase |

### Analytics
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/analytics/dashboard` | Dashboard stats |
| GET | `/api/analytics/debts` | Customer debts |
| GET | `/api/analytics/sales-trend` | Sales trend |

### Export
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/export/inventory` | Export inventory Excel |
| GET | `/api/export/sales` | Export sales Excel |
| GET | `/api/export/purchases` | Export purchases Excel |
| GET | `/api/export/debts` | Export debts Excel |

## Environment Variables

### Backend (.env file - optional)
```env
SECRET_KEY=your-secret-key-here
DATABASE_URL=sqlite:///./siams.db
DEBUG=True
```

### Frontend (.env file - optional)
```env
VITE_API_URL=http://localhost:8000/api
```

## Production Deployment

### Backend
```bash
# Install production dependencies
pip install gunicorn

# Run with gunicorn
gunicorn app.main:app -w 4 -k uvicorn.workers.UvicornWorker -b 0.0.0.0:8000
```

### Frontend
```bash
# Build for production
npm run build

# Preview production build
npm run preview
```

### Database
For production, consider upgrading to PostgreSQL:
1. Install `psycopg2`: `pip install psycopg2-binary`
2. Update `DATABASE_URL` in config: `postgresql://user:pass@localhost/siams`

## User Roles

| Role | Permissions |
|------|-------------|
| **Admin** | Full access - manage users, settings, all features |
| **Manager** | Access all business features, no user management |
| **Staff** | Basic access - products, sales, purchases |

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is open source and available under the [MIT License](LICENSE).

## Support

For questions or issues, please open an issue on GitHub.

---

Built with FastAPI and React
