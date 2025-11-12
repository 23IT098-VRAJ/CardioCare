# Cardio Care Flask Backend API

A modern Flask-based REST API server for the Cardio Care cardiovascular health assessment system. This backend provides secure user authentication and comprehensive health assessment management with a PostgreSQL database.

## 🏗️ Architecture

- **Framework**: Flask 3.0.0 with SQLAlchemy ORM
- **Database**: PostgreSQL 12+ with JSONB support  
- **Authentication**: JWT tokens with Flask-Bcrypt password hashing
- **API**: RESTful endpoints with CORS support for React frontend

## 📋 Features

### Authentication & Security
- User registration and login with email/password
- JWT token-based authentication
- Secure password hashing with Flask-Bcrypt
- Protected routes with authentication middleware

### Health Assessment System
- 21-parameter cardiovascular health assessments
- JSONB storage for flexible data structure
- Assessment history and analytics
- Risk score calculations and trends

### API Endpoints
- `POST /api/register` - User registration
- `POST /api/login` - User authentication  
- `GET /api/profile` - User profile information
- `POST /api/assessments` - Create new assessment
- `GET /api/assessments` - Get user assessment history
- `GET /api/assessments/:id` - Get specific assessment
- `GET /api/dashboard/stats` - Dashboard analytics

## 🚀 Quick Start

### 1. Install Dependencies

```bash
# Create virtual environment (recommended)
python -m venv cardio_env
cardio_env\Scripts\activate  # Windows
source cardio_env/bin/activate  # Linux/Mac

# Install requirements
pip install -r requirements.txt
```

### 2. Database Setup

```bash
# Copy environment template
copy .env.example .env  # Windows
cp .env.example .env    # Linux/Mac

# Edit .env file with your database credentials
# Example:
DB_HOST=localhost
DB_PORT=5432
DB_NAME=cardio_care
DB_USER=postgres
DB_PASSWORD=your_password
JWT_SECRET=your-super-secret-jwt-key-min-32-characters
```

### 3. Initialize Database

```bash
# Create database tables
python init_db.py

# Optional: Add test users for development
python init_db.py --seed
```

### 4. Start Server

```bash
# Start Flask development server
python app.py

# Server will start on http://localhost:5000
```

## 📊 Database Schema

### Users Table
```sql
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    full_name VARCHAR(255) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

### Assessments Table
```sql
CREATE TABLE assessments (
    assessment_id SERIAL PRIMARY KEY,
    user_id INTEGER REFERENCES users(id) ON DELETE CASCADE,
    assessment_data JSONB NOT NULL,
    prediction_result JSONB,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

## 🔧 Configuration

### Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `DB_HOST` | PostgreSQL host | localhost |
| `DB_PORT` | PostgreSQL port | 5432 |
| `DB_NAME` | Database name | cardio_care |
| `DB_USER` | Database user | postgres |
| `DB_PASSWORD` | Database password | (required) |
| `JWT_SECRET` | JWT signing secret | (required) |
| `JWT_EXPIRATION_HOURS` | Token expiration | 24 |
| `FLASK_ENV` | Environment mode | development |
| `FLASK_HOST` | Server host | 0.0.0.0 |
| `FLASK_PORT` | Server port | 5000 |

### Database Connection String
Alternatively, use a full DATABASE_URL:
```bash
DATABASE_URL=postgresql://user:password@localhost:5432/cardio_care
```

## 📡 API Usage Examples

### User Registration
```bash
curl -X POST http://localhost:5000/api/register \
  -H "Content-Type: application/json" \
  -d '{
    "fullName": "John Doe",
    "email": "john@example.com", 
    "password": "securepassword"
  }'
```

### User Login
```bash
curl -X POST http://localhost:5000/api/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "john@example.com",
    "password": "securepassword"
  }'
```

### Create Assessment
```bash
curl -X POST http://localhost:5000/api/assessments \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -d '{
    "assessment_data": {
      "age": 45,
      "obesity": 0,
      "smoking": 1,
      "cholesterol_level": 200,
      ...
    },
    "prediction_result": {
      "risk_level": "Medium",
      "risk_score": 0.65
    }
  }'
```

## 🧪 Testing

### Run Setup Tests
```bash
python test_setup.py
```

### API Health Check
```bash
curl http://localhost:5000/health
```

## 📁 Project Structure

```
server/
├── app.py              # Main Flask application
├── models.py           # SQLAlchemy database models
├── init_db.py          # Database initialization script
├── test_setup.py       # Setup verification tests
├── requirements.txt    # Python dependencies
├── .env.example        # Environment template
└── setup_flask.sh      # Virtual environment setup
```

## 🔒 Security Features

- **Password Security**: Bcrypt hashing with salt
- **JWT Tokens**: Secure authentication with expiration
- **SQL Injection Protection**: SQLAlchemy ORM parameterization
- **CORS Configuration**: Controlled cross-origin access
- **Input Validation**: Request data validation and sanitization

## 🚀 Production Deployment

### Environment Setup
```bash
# Set production environment
export FLASK_ENV=production

# Use strong JWT secret (32+ characters)
export JWT_SECRET="your-super-secure-production-secret-key"

# Configure production database
export DATABASE_URL="postgresql://user:pass@prod-host:5432/cardio_care"
```

### WSGI Server (Gunicorn)
```bash
pip install gunicorn
gunicorn -w 4 -b 0.0.0.0:5000 app:app
```

## 🛠️ Development

### Database Management
```bash
# Reset database (CAUTION: Deletes all data)
python init_db.py --reset

# Add development test data
python init_db.py --seed
```

### Debug Mode
Set `FLASK_ENV=development` in your `.env` file for:
- Auto-reload on code changes
- Detailed error messages
- Debug toolbar support

## 📝 API Response Format

### Success Response
```json
{
  "message": "Operation successful",
  "data": { ... },
  "timestamp": "2024-01-15T10:30:00Z"
}
```

### Error Response
```json
{
  "error": "Error type",
  "message": "Detailed error description",
  "timestamp": "2024-01-15T10:30:00Z"
}
```

## 🤝 Contributing

1. Follow PEP 8 style guidelines
2. Add docstrings to all functions
3. Include error handling for all endpoints
4. Test database operations thoroughly
5. Update this README for new features

## 📞 Support

For issues and questions:
- Check the health endpoint: `GET /health`
- Review server logs for error details
- Verify database connection and credentials
- Ensure all required environment variables are set