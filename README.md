# Team Task Manager - Frontend

A modern React-based frontend for the Team Task Manager application. Built with Vite for fast development and production builds, featuring authentication, project management, and task tracking.

## 🚀 Features

✅ **User Authentication**
- Signup and login with email/password
- JWT token management
- Persistent authentication state with Context API
- Protected routes

✅ **Dashboard**
- Overview of all tasks and projects
- Task statistics (total, completed, in progress, overdue)
- Quick access to recent tasks
- Status tracking

✅ **Project Management**
- Create and manage projects
- View all projects
- Add/remove team members
- Assign roles to members (Admin/Member)
- Project details and editing

✅ **Task Management**
- Create tasks within projects
- Assign tasks to team members
- Update task status (To Do, In Progress, Completed)
- Set task priorities (Low, Medium, High)
- View task details
- Filter and track overdue tasks

✅ **Responsive UI**
- Clean and intuitive interface
- Mobile-friendly design
- CSS3 styling
- Navigation component with logout

## 📋 Tech Stack

- **Framework:** React 18
- **Build Tool:** Vite
- **Routing:** React Router v6
- **HTTP Client:** Axios
- **State Management:** React Context API
- **Styling:** CSS3
- **Package Manager:** npm

## 🛠️ Installation & Setup

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn

### Setup Instructions

1. **Navigate to frontend directory:**
   ```bash
   cd frontend
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Create `.env` file:**
   ```bash
   cp .env.example .env
   ```

4. **Update `.env` with your backend URL:**
   ```env
   VITE_API_URL=https://task-manager-n9z6.onrender.com/
   ```

5. **Start development server:**
   ```bash
   npm run dev
   ```

The frontend will be running at `http://localhost:5173`

## 📝 Available Scripts

```bash
# Development server with hot reload
npm run dev

# Build for production
npm run build

# Preview production build locally
npm run preview

# Run with serve package
npm run serve
```

## 🏗️ Project Structure

```
frontend/
├── src/
│   ├── pages/
│   │   ├── Login.jsx           # Login page
│   │   ├── Signup.jsx          # User registration
│   │   ├── Dashboard.jsx       # Main dashboard
│   │   ├── Projects.jsx        # Projects list
│   │   ├── ProjectDetail.jsx   # Project details & tasks
│   │   └── *.css               # Page styles
│   ├── components/
│   │   ├── Navbar.jsx          # Navigation bar
│   │   ├── ProjectForm.jsx     # Create/edit projects
│   │   ├── TaskForm.jsx        # Create/edit tasks
│   │   ├── TaskList.jsx        # Display tasks
│   │   ├── MemberList.jsx      # Team members
│   │   └── *.css               # Component styles
│   ├── context/
│   │   └── AuthContext.jsx     # Global auth state
│   ├── utils/
│   │   └── api.js              # Axios API client
│   ├── App.jsx                 # Main app component
│   ├── App.css                 # App styles
│   ├── main.jsx                # React entry point
│   └── index.css               # Global styles
├── index.html                  # HTML entry point
├── vite.config.js              # Vite configuration
├── package.json                # Dependencies
├── .env.example                # Environment template
├── Dockerfile                  # Docker configuration
├── nginx.conf                  # Nginx config
└── railway.toml                # Railway deployment config
```

## 🔗 API Integration

The frontend connects to the backend API using Axios. The base URL is configured in:
- `src/utils/api.js` - Axios instance with interceptors

### API Client Features
- Automatic JWT token injection in headers
- Base URL from environment variable `VITE_API_URL`
- Error handling and request/response interceptors
- Centralized API endpoints

## 🎨 Components Overview

### Pages
- **Login.jsx** - User authentication form
- **Signup.jsx** - New user registration
- **Dashboard.jsx** - Main dashboard with stats and recent tasks
- **Projects.jsx** - List of user's projects with create/edit/delete
- **ProjectDetail.jsx** - Individual project view with tasks and members

### Components
- **Navbar.jsx** - Navigation with user info and logout
- **ProjectForm.jsx** - Reusable form for project creation/editing
- **TaskForm.jsx** - Form for creating and assigning tasks
- **TaskList.jsx** - Display tasks with status and assignment info
- **MemberList.jsx** - Show project members with roles

## 🚀 Deployment

### Render Deployment

1. Push code to GitHub repository
2. Create account at https://railway.app
3. Connect GitHub repository to Railway
4. Set environment variable:
   ```
   VITE_API_URL=https://your-backend-url.onrender.com/
   ```
5. Deploy using Railway's web interface

### Build Command
```bash
npm install && npm run build
```

### Start Command
```bash
npm run preview
```

### Alternative: Docker

Build and run with Docker:
```bash
docker build -t task-manager-frontend .
docker run -p 3000:80 task-manager-frontend
```

## 🔐 Authentication Flow

1. User signs up or logs in
2. Backend returns JWT token
3. Token stored in localStorage
4. Token automatically included in all API requests via Axios interceptors
5. Protected routes check token validity before rendering
6. Logout clears token and redirects to login

## 🧪 Development Tips

### Using Context API
Authentication state is managed globally using React Context:
```javascript
import { AuthContext } from './context/AuthContext';
const { user, token, login, logout } = useContext(AuthContext);
```

### Making API Calls
```javascript
import { projectAPI } from './utils/api';
const projects = await projectAPI.getAll();
```

### Routing
Routes are configured in `App.jsx` using React Router v6:
```javascript
<Routes>
  <Route path="/login" element={<Login />} />
  <Route path="/dashboard" element={<Dashboard />} />
  // Protected routes here
</Routes>
```

## 📦 Dependencies

Key dependencies:
- `react` - UI framework
- `react-router-dom` - Client-side routing
- `axios` - HTTP client
- `vite` - Build tool
- `serve` - Static file server

## 🐛 Troubleshooting

### API Connection Issues
- Verify `VITE_API_URL` environment variable
- Check if backend is running
- Ensure CORS is enabled on backend
- Check browser console for detailed errors

### Build Issues
- Clear `node_modules` and `dist` folders
- Run `npm install` again
- Check Node.js version compatibility

### Login Issues
- Clear browser localStorage
- Check if backend is accepting requests
- Verify JWT token in network tab
- Check if password hashing matches

## 📝 Environment Variables

Create `.env` file in frontend directory:
```env
VITE_API_URL=https://task-manager-n9z6.onrender.com/
```

## 🔗 Related Repositories

- **Backend:** https://github.com/masood-01/TAsk-Manager-
- **Full Stack:** https://github.com/masood-01/TAsk-Manager-

## 📄 License

This project is open source and available under the MIT License.

## 👨‍💻 Author

Developed as a full-stack team task management solution.

---

For questions or issues, please refer to the main repository documentation.
