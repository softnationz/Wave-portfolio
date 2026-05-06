# Wave Portfolio Builder

A modern, dynamic portfolio generator that showcases your GitHub contributions by fetching and displaying your merged pull requests. Built with Next.js, React, and Tailwind CSS, this application provides developers with an elegant way to highlight their open-source contributions and collaborative work.

## 🚀 Features

- **GitHub Integration**: Fetches merged pull requests using GitHub's GraphQL API
- **Real-time Generation**: Dynamically generates portfolio content based on GitHub username
- **Responsive Design**: Clean, modern UI built with Tailwind CSS
- **Server-Side Ready**: Built on Next.js for optimal performance and SEO
- **Lightweight**: Minimal dependencies for fast load times

## 📋 Table of Contents

- [Architecture](#architecture)
- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Code Examples](#code-examples)
- [Technologies](#technologies)
- [Contributing](#contributing)

## 🏗️ Architecture

### System Overview

```
┌─────────────────────────────────────────────────────────────┐
│                        Client Browser                        │
│  ┌────────────────────────────────────────────────────────┐ │
│  │              React Frontend (Next.js)                   │ │
│  │  ┌──────────────┐         ┌──────────────┐            │ │
│  │  │   index.js   │────────▶│   _app.js    │            │ │
│  │  │  (Home Page) │         │ (App Wrapper)│            │ │
│  │  └──────┬───────┘         └──────────────┘            │ │
│  │         │                                               │ │
│  │         │ User Input (GitHub Username)                 │ │
│  │         ▼                                               │ │
│  │  ┌──────────────────────────────────────┐             │ │
│  │  │      State Management (useState)      │             │ │
│  │  └──────────────┬───────────────────────┘             │ │
│  └─────────────────┼─────────────────────────────────────┘ │
└────────────────────┼───────────────────────────────────────┘
                     │
                     │ API Call
                     ▼
┌─────────────────────────────────────────────────────────────┐
│                    API Layer (lib/github.js)                 │
│  ┌────────────────────────────────────────────────────────┐ │
│  │              GraphQL Query Builder                      │ │
│  │  • Constructs GitHub GraphQL queries                   │ │
│  │  • Handles authentication with GitHub token            │ │
│  └──────────────────────┬─────────────────────────────────┘ │
└─────────────────────────┼───────────────────────────────────┘
                          │
                          │ HTTPS Request
                          ▼
┌─────────────────────────────────────────────────────────────┐
│                   GitHub GraphQL API                         │
│  • Authenticates request                                     │
│  • Fetches user's merged pull requests                      │
│  • Returns structured JSON data                             │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       │ Response
                       ▼
┌─────────────────────────────────────────────────────────────┐
│                    Data Flow Back                            │
│  GitHub API → lib/github.js → React State → UI Render       │
└─────────────────────────────────────────────────────────────┘
```

### Component Architecture

```
App (_app.js)
│
└── Home (index.js)
    ├── Form Component
    │   ├── Input Field (username)
    │   └── Submit Button
    │
    └── Results Display
        └── PR Cards (mapped from state)
            ├── PR Title
            ├── Repository Name
            └── Merge Status
```

### Data Flow

1. **User Input**: User enters GitHub username in the form
2. **Event Handling**: Form submission triggers `handleSubmit` function
3. **API Request**: `fetchPRs()` function sends GraphQL query to GitHub API
4. **Authentication**: Request includes GitHub token from environment variables
5. **Data Processing**: GitHub returns merged pull requests data
6. **State Update**: React state updates with fetched PR data
7. **UI Rendering**: Component re-renders to display PR cards

## 🛠️ Installation

### Prerequisites

- Node.js 16.x or higher
- npm or yarn package manager
- GitHub Personal Access Token

### Steps

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd portfolio
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure environment variables**
   ```bash
   cp .env.local.example .env.local
   ```
   Edit `.env.local` and add your GitHub token:
   ```
   GITHUB_TOKEN=your_github_personal_access_token
   ```

4. **Run the development server**
   ```bash
   npm run dev
   ```

5. **Open your browser**
   Navigate to `http://localhost:3000`

## ⚙️ Configuration

### GitHub Token Setup

1. Go to GitHub Settings → Developer settings → Personal access tokens
2. Generate a new token with the following scopes:
   - `read:user`
   - `repo` (for accessing pull request data)
3. Copy the token and add it to your `.env.local` file

### Environment Variables

Create a `.env.local` file in the root directory:

```env
GITHUB_TOKEN=ghp_your_token_here
```

## 📖 Usage

1. Open the application in your browser
2. Enter a GitHub username in the input field
3. Click the "Generate" button
4. View the list of merged pull requests displayed as cards
5. Each card shows:
   - Pull request title
   - Repository name
   - Merge status

## 📁 Project Structure

```
portfolio/
├── lib/
│   └── github.js           # GitHub API integration logic
├── pages/
│   ├── _app.js            # Next.js app wrapper
│   └── index.js           # Main home page component
├── styles/
│   └── globals.css        # Global styles and Tailwind imports
├── .env.local             # Environment variables (not in git)
├── .gitignore             # Git ignore rules
├── next.config.js         # Next.js configuration
├── package.json           # Project dependencies and scripts
├── postcss.config.js      # PostCSS configuration for Tailwind
├── tailwind.config.js     # Tailwind CSS configuration
└── README.md              # Project documentation
```

## 💻 Code Examples

### Fetching GitHub Pull Requests

The core functionality uses GitHub's GraphQL API to fetch merged pull requests:

```javascript
// lib/github.js
export async function fetchPRs(username) {
  const query = `
    query {
      user(login: "${username}") {
        pullRequests(first: 10, states: MERGED) {
          nodes {
            title
            mergedAt
            repository {
              name
            }
          }
        }
      }
    }
  `

  const res = await fetch('https://api.github.com/graphql', {
    method: 'POST',
    headers: {
      Authorization: `Bearer ${process.env.GITHUB_TOKEN}`,
    },
    body: JSON.stringify({ query }),
  })

  const data = await res.json()
  return data.data?.user?.pullRequests?.nodes || []
}
```

### React Component with State Management

```javascript
// pages/index.js
import { useState } from 'react'
import { fetchPRs } from '../lib/github'

export default function Home() {
  const [username, setUsername] = useState('')
  const [prs, setPRs] = useState([])
  const [loading, setLoading] = useState(false)

  const handleSubmit = async (e) => {
    e.preventDefault()
    setLoading(true)
    const data = await fetchPRs(username)
    setPRs(data)
    setLoading(false)
  }

  return (
    <main className="min-h-screen bg-gray-50 p-8">
      <h1 className="text-3xl font-bold mb-6">Wave Portfolio Builder</h1>
      
      <form onSubmit={handleSubmit} className="mb-8">
        <input
          type="text"
          value={username}
          onChange={(e) => setUsername(e.target.value)}
          placeholder="GitHub username"
          className="border p-2 rounded mr-2"
        />
        <button type="submit" className="bg-blue-600 text-white px-4 py-2 rounded">
          {loading ? 'Loading...' : 'Generate'}
        </button>
      </form>

      {prs.length > 0 && (
        <div className="grid gap-4">
          {prs.map((pr, i) => (
            <div key={i} className="bg-white p-4 rounded shadow">
              <h3 className="font-semibold">{pr.title}</h3>
              <p className="text-sm text-gray-600">{pr.repository.name}</p>
              {pr.mergedAt && <p className="text-xs text-green-600">Merged</p>}
            </div>
          ))}
        </div>
      )}
    </main>
  )
}
```

### Tailwind CSS Configuration

```javascript
// tailwind.config.js
module.exports = {
  content: [
    './pages/**/*.{js,ts,jsx,tsx}',
    './components/**/*.{js,ts,jsx,tsx}'
  ],
  theme: { extend: {} },
  plugins: [],
}
```

## 🔧 Technologies

### Core Framework
- **Next.js 14.0.0** - React framework for production-grade applications
- **React 18.2.0** - JavaScript library for building user interfaces
- **React DOM 18.2.0** - React package for working with the DOM

### Styling
- **Tailwind CSS 3.4.0** - Utility-first CSS framework
- **PostCSS 8.4.0** - Tool for transforming CSS with JavaScript
- **Autoprefixer 10.4.0** - PostCSS plugin to parse CSS and add vendor prefixes

### API Integration
- **GitHub GraphQL API v4** - For fetching user pull request data

### Development Tools
- **Node.js** - JavaScript runtime environment
- **npm** - Package manager

## 🚀 Deployment

### Build for Production

```bash
npm run build
```

### Start Production Server

```bash
npm start
```

### Deploy to Vercel (Recommended)

1. Push your code to GitHub
2. Import your repository in Vercel
3. Add `GITHUB_TOKEN` environment variable in Vercel dashboard
4. Deploy

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is open source and available under the MIT License.

## 🐛 Known Issues

- API rate limiting may occur with frequent requests
- Requires valid GitHub token for functionality
- Currently limited to 10 most recent merged PRs

## 🔮 Future Enhancements

- [ ] Add pagination for more than 10 PRs
- [ ] Include PR descriptions and labels
- [ ] Add filtering by repository or date range
- [ ] Export portfolio as PDF
- [ ] Add dark mode support
- [ ] Include contribution statistics and graphs
- [ ] Support for multiple GitHub accounts

## 📧 Contact

For questions or feedback, please open an issue on GitHub.

---

**Built with ❤️ using Next.js and GitHub API**
