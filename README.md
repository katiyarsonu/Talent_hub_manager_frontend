# TalentHub Frontend - README

## 📋 Project Overview

TalentHub Frontend is a modern, responsive React application for candidate management. Built with React 18, Tailwind CSS, and Context API, it provides a clean and intuitive interface for managing candidates with secure JWT-based authentication.

---

## 🚀 Features

- ✅ User Authentication (Register, Login, Logout)
- ✅ JWT Token Management
- ✅ Protected Routes
- ✅ Candidate Management Dashboard
- ✅ CRUD Operations on Candidates
- ✅ Real-time Search & Filter
- ✅ Form Validation
- ✅ Responsive Design (Mobile, Tablet, Desktop)
- ✅ Toast Notifications
- ✅ Loading States & Error Handling
- ✅ Modern UI with Tailwind CSS
- ✅ Context API for State Management

---

## 🛠️ Technology Stack

- **UI Library:** React 18
- **Routing:** React Router DOM v6
- **Styling:** Tailwind CSS
- **HTTP Client:** Axios
- **State Management:** Context API
- **Notifications:** React Hot Toast
- **Form Validation:** Custom validators
- **Build Tool:** Create React App

---

## 📁 Project Structure

```
frontend/
├── public/
│   └── index.html              # HTML template
├── src/
│   ├── components/
│   │   ├── layout/
│   │   │   ├── Navbar.jsx      # Navigation bar
│   │   │   └── Layout.jsx      # Page layout wrapper
│   │   ├── common/
│   │   │   ├── Button.jsx      # Reusable button
│   │   │   ├── Input.jsx       # Form input component
│   │   │   ├── Modal.jsx       # Modal dialog
│   │   │   ├── LoadingSpinner.jsx # Loading indicator
│   │   │   └── ErrorMessage.jsx   # Error display
│   │   └── candidates/
│   │       ├── CandidateCard.jsx  # Candidate card
│   │       ├── CandidateForm.jsx  # Create/Edit form
│   │       └── CandidateList.jsx  # Candidates grid
│   ├── pages/
│   │   ├── Login.jsx           # Login page
│   │   ├── Register.jsx        # Registration page
│   │   ├── Dashboard.jsx       # Main dashboard
│   │   └── NotFound.jsx        # 404 page
│   ├── context/
│   │   └── AuthContext.jsx     # Authentication context
│   ├── services/
│   │   ├── api.js              # Axios configuration
│   │   ├── authService.js      # Auth API calls
│   │   └── candidateService.js # Candidate API calls
│   ├── utils/
│   │   ├── validation.js       # Form validators
│   │   └── constants.js        # App constants
│   ├── routes/
│   │   ├── PrivateRoute.jsx    # Protected route wrapper
│   │   └── AppRoutes.jsx       # Route configuration
│   ├── App.jsx                 # Root component
│   ├── index.js                # Entry point
│   └── index.css               # Global styles
├── .env.example                # Environment template
├── .gitignore                  # Git ignore rules
├── package.json                # Dependencies & scripts
├── tailwind.config.js          # Tailwind configuration
├── postcss.config.js           # PostCSS configuration
└── README.md                   # Documentation
```

---

## 📦 Installation

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn
- Backend API running (see backend README)

### Step 1: Clone Repository

```bash
git clone <repository-url>
cd frontend
```

### Step 2: Install Dependencies

```bash
npm install
```

### Step 3: Setup Environment Variables

```bash
cp .env.example .env
```

Edit `.env` file:

```env
REACT_APP_API_URL=http://localhost:5000/api
```

**For Production:**
```env
REACT_APP_API_URL=https://your-api-domain.com/api
```

### Step 4: Start Development Server

```bash
npm start
```

The application will open at `http://localhost:3000`

---

## 🌐 Application Routes

| Route | Component | Access | Description |
|-------|-----------|--------|-------------|
| `/` | Redirect | Public | Redirects to login or dashboard |
| `/login` | Login | Public | User login page |
| `/register` | Register | Public | User registration page |
| `/dashboard` | Dashboard | Protected | Main dashboard with candidates |
| `*` | NotFound | Public | 404 error page |

---

## 🎨 UI Components

### Layout Components

#### Navbar
- User information display
- Logout functionality
- Responsive design

#### Layout
- Wrapper for authenticated pages
- Includes Navbar
- Consistent padding and styling

### Common Components

#### Button
```jsx
<Button 
  variant="primary"    // primary, secondary, danger, success
  onClick={handleClick}
  disabled={false}
  fullWidth={false}
>
  Click Me
</Button>
```

#### Input
```jsx
<Input
  label="Email"
  name="email"
  type="email"
  value={email}
  onChange={handleChange}
  placeholder="Enter email"
  error={errors.email}
  required={true}
/>
```

#### Modal
```jsx
<Modal
  isOpen={isOpen}
  onClose={handleClose}
  title="Modal Title"
  size="medium"    // small, medium, large
>
  {/* Modal content */}
</Modal>
```

#### LoadingSpinner
```jsx
<LoadingSpinner 
  size="medium"    // small, medium, large
  message="Loading..." 
/>
```

#### ErrorMessage
```jsx
<ErrorMessage 
  message="Error occurred"
  onClose={handleClose}
/>
```

### Candidate Components

#### CandidateCard
- Displays candidate information
- Edit and delete actions
- Skills tags
- Experience badge

#### CandidateForm
- Create/Edit candidate form
- Field validation
- Department dropdown
- Skills textarea

#### CandidateList
- Grid layout (responsive)
- Loading state
- Empty state
- Maps CandidateCard components

---

## 🔐 Authentication Flow

### Registration
1. User fills registration form
2. Frontend validates input
3. POST request to `/api/auth/register`
4. JWT token received and stored in localStorage
5. User redirected to dashboard
6. AuthContext updated with user info

### Login
1. User enters credentials
2. Frontend validates input
3. POST request to `/api/auth/login`
4. JWT token received and stored in localStorage
5. User redirected to dashboard
6. AuthContext updated with user info

### Logout
1. User clicks logout
2. Token removed from localStorage
3. AuthContext cleared
4. User redirected to login page

### Protected Routes
1. PrivateRoute checks authentication
2. If authenticated → Allow access
3. If not authenticated → Redirect to login
4. Token auto-attached to API requests via Axios interceptor

---

## 📊 State Management

### AuthContext

**Provides:**
- `user` - Current user object
- `loading` - Loading state
- `isAuthenticated` - Authentication status
- `register(userData)` - Register function
- `login(credentials)` - Login function
- `logout()` - Logout function

**Usage:**
```jsx
import { useAuth } from '../context/AuthContext';

function MyComponent() {
  const { user, isAuthenticated, login, logout } = useAuth();
  
  // Use auth state and methods
}
```

### Local Component State

Each component manages its own:
- Form data
- Validation errors
- Loading states
- UI states (modals, etc.)

---

## 🔌 API Integration

### API Configuration (`services/api.js`)

```javascript
// Axios instance with interceptors
- Base URL from environment
- Auto-attaches JWT token to requests
- Handles 401 errors (auto-logout)
- Centralized error handling
```

### Auth Service (`services/authService.js`)

```javascript
authService.register(userData)
authService.login(credentials)
authService.logout()
authService.getCurrentUser()
authService.getToken()
authService.isAuthenticated()
```

### Candidate Service (`services/candidateService.js`)

```javascript
candidateService.getAllCandidates()
candidateService.createCandidate(data)
candidateService.updateCandidate(id, data)
candidateService.deleteCandidate(id)
```

---

## ✅ Form Validation

### Validation Rules (`utils/validation.js`)

```javascript
validateEmail(email)          // Email format check
validatePhone(phone)          // Phone format & length
validatePassword(password)    // Min 6 characters
validateName(name)            // Min 2 characters
validateExperience(exp)       // 0-50 range
validateRequired(value)       // Not empty
```

### Usage Example

```jsx
const validate = () => {
  const newErrors = {};
  
  if (!validateEmail(formData.email)) {
    newErrors.email = 'Please enter a valid email';
  }
  
  if (!validatePassword(formData.password)) {
    newErrors.password = 'Password must be at least 6 characters';
  }
  
  setErrors(newErrors);
  return Object.keys(newErrors).length === 0;
};
```

---

## 🎨 Styling with Tailwind CSS

### Custom Classes (`index.css`)

```css
.container-custom    // Max-width container with padding
.card                // White card with shadow
.btn-primary         // Primary button style
.btn-secondary       // Secondary button style
.btn-danger          // Danger/delete button style
.input-field         // Form input style
```

### Color Palette

```javascript
primary: {
  50-900: Blue shades
}
```

### Responsive Breakpoints

```javascript
sm: '640px'   // Mobile
md: '768px'   // Tablet
lg: '1024px'  // Desktop
xl: '1280px'  // Large Desktop
```

---

## 🚀 Build & Deployment

### Development Build

```bash
npm start
```

### Production Build

```bash
npm run build
```

Generates optimized production build in `build/` folder.

### Deployment Options

#### Option 1: Vercel

```bash
# Install Vercel CLI
npm install -g vercel

# Deploy
vercel

# Follow prompts
# Set environment variable: REACT_APP_API_URL
```

**Vercel Dashboard:**
1. Import GitHub repository
2. Set environment variables
3. Deploy automatically on git push




```


---

## 🔧 Configuration Files

### `tailwind.config.js`

```javascript
module.exports = {
  content: ["./src/**/*.{js,jsx,ts,tsx}"],
  theme: {
    extend: {
      colors: {
        primary: { /* Blue shades */ }
      }
    }
  },
  plugins: []
}
```

### `postcss.config.js`

```javascript
module.exports = {
  plugins: {
    tailwindcss: {},
    autoprefixer: {}
  }
}
```

---

## 📱 Responsive Design

### Mobile (< 640px)
- Single column layout
- Stacked forms
- Full-width buttons
- Hamburger menu (if implemented)

### Tablet (640px - 1024px)
- 2-column grid for candidates
- Responsive forms
- Optimized spacing

### Desktop (> 1024px)
- 3-column grid for candidates
- Side-by-side forms
- Expanded navigation
- Maximum container width

---

## 🧪 Testing

### Manual Testing Checklist

**Authentication:**
- [ ] Register new user
- [ ] Login with valid credentials
- [ ] Login with invalid credentials
- [ ] Logout
- [ ] Protected route redirect when not logged in
- [ ] Access dashboard when logged in

**Candidate Management:**
- [ ] View all candidates
- [ ] Create new candidate
- [ ] Edit existing candidate
- [ ] Delete candidate
- [ ] Search candidates
- [ ] Form validation errors
- [ ] Duplicate email handling

**UI/UX:**
- [ ] Responsive on mobile
- [ ] Responsive on tablet
- [ ] Responsive on desktop

---

## 🐛 Troubleshooting

### Issue: "Module not found"

```bash
# Clear node_modules and reinstall
rm -rf node_modules package-lock.json
npm install
```

### Issue: API Connection Failed

**Check:**
1. Backend server is running
2. `REACT_APP_API_URL` is correct in `.env`
3. CORS is enabled on backend
4. Network tab in browser DevTools

### Issue: Authentication Not Working

**Check:**
1. Token is being saved in localStorage
2. Token is being sent in API requests (Network tab)
3. Token format is correct: `Bearer <token>`
4. Backend JWT_SECRET matches

### Issue: White Screen After Build

**Solutions:**
```bash
# Check console for errors
# Ensure all environment variables are set
# Verify build command completed successfully
# Check if routing is configured for SPA
```

### Issue: Tailwind Styles Not Applied

```bash
# Rebuild CSS
npm run build

# Check tailwind.config.js content paths
# Verify PostCSS is installed
```



## 📝 Available Scripts

| Script | Command | Description |
|--------|---------|-------------|
| start | `npm start` | Start development server |
| build | `npm run build` | Create production build |
| test | `npm test` | Run test suite |
| eject | `npm run eject` | Eject from Create React App |

---

## 🔒 Security Best Practices

### Implemented:
- ✅ JWT stored in localStorage (XSS mitigation)
- ✅ No sensitive data in Git repository
- ✅ Environment variables for configuration
- ✅ Input validation on all forms
- ✅ HTTPS in production (recommended)
- ✅ Auto-logout on 401 errors
- ✅ Password fields use type="password"


---

## 📦 Dependencies

### Production Dependencies

```json
{
  "react": "^18.2.0",
  "react-dom": "^18.2.0",
  "react-router-dom": "^6.20.1",
  "axios": "^1.6.2",
  "react-hot-toast": "^2.4.1"
}
```

### Development Dependencies

```json
{
  "react-scripts": "5.0.1",
  "autoprefixer": "^10.4.16",
  "postcss": "^8.4.32",
  "tailwindcss": "^3.3.6"
}
```

---

## 🌍 Environment Variables

| Variable | Description | Example | Required |
|----------|-------------|---------|----------|
| REACT_APP_API_URL | Backend API URL | http://localhost:5000/api | Yes |

**Note:** All custom environment variables must start with `REACT_APP_`

---

## 📱 Features Breakdown

### Dashboard Page
- Candidate statistics cards
- Search bar with real-time filtering
- Add candidate button
- Responsive candidate grid
- Edit/Delete actions per card

### Login/Register Pages
- Clean form design
- Real-time validation
- Error message display
- Password strength indicator (optional)
- Remember me (optional)

### Candidate Form
- Name, email, phone inputs
- Experience number input
- Department dropdown
- Skills textarea
- Form validation
- Success/Error feedback

---

## 🎯 User Experience Features

### Toast Notifications
- Success messages (green)
- Error messages (red)
- Auto-dismiss after 3-4 seconds
- Non-blocking UI

### Loading States
- Spinner during API calls
- Button disabled during submission
- Skeleton screens (optional)

### Error Handling
- Network errors
- Validation errors
- 404 errors
- Unauthorized errors

---

## 🤝 Contributing

1. Fork the repository
2. Create feature branch (`git checkout -b feature/AmazingFeature`)
3. Follow code style guidelines
4. Test thoroughly
5. Commit changes (`git commit -m 'Add AmazingFeature'`)
6. Push to branch (`git push origin feature/AmazingFeature`)
7. Open Pull Request


---

## 📄 License

This project is licensed under the MIT License.

---

## 👨‍💻 Author

**Your Name**
- Email: your-email@example.com
- GitHub: [@katiyarsonu](https://github.com/katiyarsonu)

---

## 🙏 Acknowledgments

- React Documentation
- Tailwind CSS
- React Router
- Axios
- React Hot Toast
- Create React App

---

## 📞 Support

For issues and questions:
- Create an issue on GitHub
- Email: katiyarsonu2110@gmail.com

---



**Built with ❤️ using React and Tailwind CSS**

---

## 🚀 Quick Start

```bash
# Clone repository
git clone <repo-url>
cd frontend

# Install dependencies
npm install

# Create .env file
echo "REACT_APP_API_URL=http://localhost:5000/api" > .env

# Start development server
npm start

# Open http://localhost:3000
```

---

