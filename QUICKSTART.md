# Quick Start Guide

## Prerequisites

Before you begin, ensure you have the following installed:

- Python 3.11 or higher
- Node.js 18 or higher
- npm or yarn

## API Keys Required

You'll need to obtain API keys from the following services:

1. **OpenWeather API** (Required)
   - Sign up at: https://openweathermap.org/api
   - Free tier available

2. **NewsAPI** (Required)
   - Sign up at: https://newsapi.org/
   - Free tier available (100 requests/day)

3. **Groq Cloud API** (Required for GenAI explanations)
   - Sign up at: https://console.groq.com/
   - Free tier available

4. **Twitter/X API** (Optional)
   - For social media data integration
   - Sign up at: https://developer.x.com/

## Installation Steps

### 1. Backend Setup

```powershell
# Navigate to backend directory
cd backend

# Create virtual environment
python -m venv venv

# Activate virtual environment
.\venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Create .env file from example
copy .env.example .env

# Edit .env file and add your API keys
notepad .env
```

**Required .env variables:**

```env
OPENWEATHER_API_KEY=your_key_here
NEWSAPI_KEY=your_key_here
GROQ_API_KEY=your_key_here
```

### 2. Frontend Setup

```powershell
# Navigate to frontend directory (from project root)
cd frontend

# Install dependencies
npm install

# Create .env file (optional - defaults to localhost:8000)
copy .env.example .env
```

## Running the Application

### Start Backend Server

```powershell
# From backend directory with activated venv
cd backend
.\venv\Scripts\activate
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

The backend API will be available at: http://localhost:8000
API Documentation: http://localhost:8000/api/docs

### Start Frontend Development Server

```powershell
# From frontend directory (in a new terminal)
cd frontend
npm run dev
```

The frontend will be available at: http://localhost:5173

## Testing the System

1. **Health Check**
   - Open your browser to http://localhost:5173
   - Check the green "System Status: Operational" indicator

2. **Run Analysis**
   - Navigate to "Analysis" page
   - Enter a city name (e.g., "Mumbai", "Delhi")
   - Click "Analyze"
   - View the risk assessment results

3. **View Alerts**
   - Navigate to "Alerts" page
   - View generated alerts (if any thresholds were exceeded)

## Common Issues

### Backend Issues

**Issue**: `ModuleNotFoundError`
**Solution**: Make sure virtual environment is activated and all dependencies are installed

**Issue**: API errors (401, 403)
**Solution**: Check that your API keys in `.env` are correct and valid

**Issue**: Port 8000 already in use
**Solution**: Stop other services or change port in command: `uvicorn main:app --port 8001`

### Frontend Issues

**Issue**: `Cannot connect to backend`
**Solution**: Ensure backend is running on port 8000

**Issue**: `Module not found` errors
**Solution**: Run `npm install` again

**Issue**: Port 5173 already in use
**Solution**: Vite will automatically try the next available port

## Default Configuration

The system comes with sensible defaults:

- **Alert Threshold**: 0.65 (65% risk index)
- **Risk Weights**:
  - Weather: 40%
  - Text/News: 35%
  - Historical: 25%
- **Severity Thresholds**:
  - High: ≥ 0.70
  - Medium: 0.40 - 0.69
  - Low: < 0.40

You can modify these in `backend/.env` if needed.

## Next Steps

1. Explore the Dashboard to see real-time statistics
2. Try analyzing different cities
3. Check the About page for technical details
4. Review the API documentation at `/api/docs`

## Support

For issues or questions:

- Check the main README.md for detailed documentation
- Review API documentation at http://localhost:8000/api/docs
- Check logs in `backend/logs/` directory

## Production Deployment

For production deployment, see DEPLOYMENT.md (coming soon)

Key considerations:

- Use production-grade WSGI server (Gunicorn)
- Set `DEBUG=False` in backend .env
- Build frontend: `npm run build`
- Use reverse proxy (Nginx)
- Enable HTTPS
- Set up proper logging and monitoring
