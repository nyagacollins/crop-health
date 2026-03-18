# 🌾 Crop Health System - Setup Guide

## Project Structure

```
backend/
├── app.py                      # Flask application with routes
├── schema.sql                  # Database schema
├── create_admin.py             # Script to create admin user
├── requirements.txt            # Python dependencies
├── .env.example                # Environment variables template
├── database.db                 # SQLite database (auto-created)
├── static/
│   └── style.css              # Styling for all pages
└── templates/
    ├── home.html              # Landing page (Chat AI + Login)
    ├── chat.html              # Public AI chatbot (no login)
    ├── login.html             # Login page
    ├── farmer_login.html      # Farmer login page
    ├── farmer_signup.html     # Farmer registration page
    ├── farmer_dashboard.html  # Farmer dashboard with image upload
    ├── admin.html             # Admin dashboard
    ├── consultant.html        # Consultant dashboard
    ├── create_user.html       # Create new user (admin only)
    ├── forgot_password_farmer.html  # Farmer password reset
    ├── forgot_password_staff.html   # Staff password reset
    ├── reset_password_farmer.html   # Farmer password reset form
    └── reset_password_staff.html    # Staff password reset form
```

## Features

### 🤖 Public AI Chatbot (No Login Required)
- **Route:** `http://localhost:5000/chat`
- Anyone can ask crop disease questions
- Powered by OpenAI ChatGPT
- Mobile-friendly interface
- Real-time chat with loading indicators

### 🔐 Consultant Portal (Login Required)
- **Route:** `http://localhost:5000/consultant`
- For agricultural consultants
- Access to case management and tools
- Requires login with consultant role

### 🔑 Admin Dashboard (Login Required)
- **Route:** `http://localhost:5000/admin`
- Create new users
- View system statistics
- Requires login with admin role

### 🔐 Password Reset System
- **Farmers**: Forgot password via email → reset code displayed → new password
- **Staff**: Forgot password via username → reset code displayed → new password
- Secure one-time reset codes stored in database
- Password validation (6+ characters, confirmation match)

### 👨‍🌾 Farmer Portal (Registration Required)
- **Routes:** `/farmer-login`, `/farmer-signup`, `/farmer-dashboard`
- Farmer registration with personal details (name, email, phone, location)
- Secure login system with data persistence
- Image upload for crop disease diagnosis
- AI-powered analysis using OpenAI Vision API
- Diagnosis history and results display

---

## Installation & Setup

### 1. Install Dependencies
```bash
cd backend
pip install -r requirements.txt
```

### 2. Set Up OpenAI API Key
1. Get your API key from: https://platform.openai.com/account/api-keys
2. Copy `.env.example` to `.env`:
   ```bash
   cp .env.example .env
   ```
3. Edit `.env` and add your OpenAI API key:
   ```
   OPENAI_API_KEY=sk-your-actual-api-key-here
   ```

### 3. Create Admin User
```bash
python create_admin.py
```
**Default credentials:**
- Username: `admin`
- Password: `admin1234`

Change these in `create_admin.py` before running if desired.

### 4. Run the Application
```bash
python app.py
```

The app will be available at: **http://localhost:5000**

---

## Usage

### From Home Page
- **"Chat with AI"** → Public chatbot (no login needed)
- **"Consultant Portal"** → Login to admin/consultant dashboards
- **"Farmer Portal"** → Register/login as farmer

### Farmer Features
1. **Register**: Create account with personal details
2. **Login**: Access your farmer dashboard
3. **Upload Images**: Take photos or upload crop images for AI diagnosis
4. **View Results**: Get AI-powered disease analysis and recommendations

### Admin Features
1. Login as admin
2. Navigate to "Create New User" 
3. Add new consultant or admin accounts

### Public AI Chat
1. Go to home page
2. Click "Chat with AI"
3. Ask any crop disease question
4. Get AI-powered responses

---

## API Endpoints

| Route | Method | Description | Auth Required |
|-------|--------|-------------|----------------|
| `/` | GET | Home landing page | ❌ No |
| `/chat` | GET | AI chatbot page | ❌ No |
| `/chat_api` | POST | Process chat messages | ❌ No |
| `/login` | GET, POST | User login | ❌ No |
| `/farmer-login` | GET, POST | Farmer login | ❌ No |
| `/farmer-signup` | GET, POST | Farmer registration | ❌ No |
| `/farmer-dashboard` | GET, POST | Farmer dashboard with image upload | ✅ Farmer only |
| `/admin` | GET | Admin dashboard | ✅ Yes |
| `/consultant` | GET | Consultant dashboard | ✅ Yes |
| `/create-user` | GET, POST | Create new user | ✅ Admin only |
| `/forgot-password-farmer` | GET, POST | Farmer forgot password | ❌ No |
| `/forgot-password-staff` | GET, POST | Staff forgot password | ❌ No |
| `/reset-password-farmer` | GET, POST | Farmer password reset | ❌ No |
| `/reset-password-staff` | GET, POST | Staff password reset | ❌ No |
| `/logout` | GET | Logout | ✅ Yes |

---

## Environment Variables

Create a `.env` file in the `backend/` directory:

```
OPENAI_API_KEY=sk-your-api-key-here
```

---

## Database Schema

### Users Table (Staff)
```sql
CREATE TABLE users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    username TEXT NOT NULL UNIQUE,
    password TEXT NOT NULL,
    role TEXT NOT NULL  -- 'admin' or 'consultant'
);
```

### Farmers Table
```sql
CREATE TABLE farmers (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,
    email TEXT NOT NULL UNIQUE,
    phone TEXT NOT NULL,
    location TEXT NOT NULL,
    password TEXT NOT NULL,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

### Diagnoses Table
```sql
CREATE TABLE diagnoses (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    farmer_id INTEGER NOT NULL,
    image_path TEXT,
    diagnosis TEXT NOT NULL,
    confidence REAL,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (farmer_id) REFERENCES farmers (id)
);
```

### Password Resets Table
```sql
CREATE TABLE password_resets (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_type TEXT NOT NULL,  -- 'farmer' or 'staff'
    identifier TEXT NOT NULL, -- email for farmers, username for staff
    reset_code TEXT NOT NULL,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    expires_at DATETIME NOT NULL
);
```

---

## Customization

### Change AI System Prompt
Edit `app.py` line ~72, modify the `"content"` field in the system message:

```python
"content": "Your custom system prompt here..."
```

### Change AI Model
Edit `app.py` line ~70, change the model name:

```python
model="gpt-3.5-turbo"  # or "gpt-4" (requires higher API tier)
```

### Adjust Response Length
Edit `app.py` line ~73, modify `max_tokens`:

```python
max_tokens=500  # Increase for longer responses
```

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| **"Invalid API key"** | Check your `.env` file and ensure the API key is correct |
| **Module not found (openai)** | Run `pip install -r requirements.txt` |
| **Port 5000 already in use** | Change port in `app.py`: `app.run(debug=True, port=5001)` |
| **Database errors** | Delete `database.db` and restart (it will reinitialize) |
| **No response from AI** | Ensure you have OpenAI credits and API access |
| **Image upload fails** | Check file permissions and ensure uploads folder exists |
| **Farmer registration fails** | Ensure email is unique and all fields are filled |
| **Password reset code not working** | Check database for expired codes (codes expire after 1 hour) |
| **Login redirects not working** | Clear browser cache and check session configuration |

---

## Security Notes

⚠️ **For Production:**
- Change `app.secret_key` to a random string
- Use environment variables for all sensitive data
- Enable HTTPS
- Add rate limiting for `/chat_api` and image uploads
- Implement user authentication tokens
- Never commit `.env` file to git
- Add file type validation for image uploads
- Implement CSRF protection for forms
- Add password strength requirements
- Consider email integration for password resets instead of displaying codes

---

## Support

For issues or questions:
1. Check the troubleshooting section
2. Review OpenAI API documentation
3. Check Flask documentation

Happy farming! 🌾
# crop-health
