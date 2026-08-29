<div align="center">
  <img src="public/snapdrop.logo.jpg" alt="SnapDrop Logo" width="100" height="100" style="border-radius: 20%;" />
  <h1>SnapDrop</h1>
  <p><strong>Share Anything Instantly & Securely 🔐</strong></p>

  <p>
    <a href="#-features">Features</a> •
    <a href="#%EF%B8%8F-tech-stack">Tech Stack</a> •
    <a href="#-getting-started">Getting Started</a> •
    <a href="#-project-structure">Project Structure</a> •
    <a href="#-privacy--security">Security</a> •
    <a href="#-contact">Contact</a>
  </p>

  <div>
    <img src="https://img.shields.io/badge/Vite-5.4-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
    <img src="https://img.shields.io/badge/React-18.3-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React" />
    <img src="https://img.shields.io/badge/TypeScript-5.8-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
    <img src="https://img.shields.io/badge/Tailwind_CSS-3.4-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" alt="Tailwind CSS" />
    <img src="https://img.shields.io/badge/Supabase-Database%20%26%20Storage-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white" alt="Supabase" />
  </div>
</div>

<br />

---

## 📖 Overview

**SnapDrop** is a modern, fast, and privacy-focused code and file sharing platform. It allows users to instantly share code snippets, raw text, and file attachments protected by unique 6-character access keys or direct shareable URLs.

Whether you need to share code snippets with syntax highlighting, send media files securely, or publish ephemeral text with self-destruct capabilities, SnapDrop makes it seamless.

---

## ✨ Features

- 🔑 **Unique 6-Character Secret Keys**: Quick, easy-to-share keys generated for every paste.
- 🔗 **Direct Share Links**: One-click URL generation (`/view?key=XXXXXX`) for fast access.
- 🛡️ **Burn After Reading (Self-Destruct)**: Option to automatically delete text and attached files immediately after their first view.
- 📎 **Multi-Format File Attachments**: Support for uploading images, videos, audio, PDFs, archives (`.zip`, `.rar`), and documents.
- 🖼️ **In-Browser File Previews**: Stream videos, view high-res images, and read embedded PDFs directly within the application.
- 🎨 **Code Syntax Highlighting**: Rich formatting powered by VS Code Dark Plus theme for code snippets across multiple programming languages.
- ⏳ **Automatic Expiry Policy**: All pastes automatically expire and clean up after 30 days.
- 📜 **Local History**: Keep track of your recently created and accessed pastes locally in your browser.
- 🌙 **Modern Dark Theme UI**: Sleek, glassmorphism-inspired design crafted with Tailwind CSS and Shadcn UI components.

---

## 🛠️ Tech Stack

### Frontend
- **Framework**: [React 18](https://react.dev/) + [Vite](https://vitejs.dev/)
- **Language**: [TypeScript](https://www.typescriptlang.org/)
- **Styling**: [Tailwind CSS](https://tailwindcss.com/) + [Shadcn UI](https://ui.shadcn.com/) (Radix UI primitives)
- **Icons**: [Lucide React](https://lucide.dev/)
- **State & Data Fetching**: [TanStack Query (React Query)](https://tanstack.com/query)
- **Syntax Highlighting**: [React Syntax Highlighter](https://github.com/react-syntax-highlighter/react-syntax-highlighter)
- **Notifications**: [Sonner](https://sonner.emilkowal.ski/)
- **Analytics**: Vercel Analytics

### Backend & Services
- **Database**: [Supabase PostgreSQL](https://supabase.com/) (Atomic functions, RPCs, Row Level Security)
- **Object Storage**: Supabase Storage (`paste-files` bucket)
- **Edge Functions**: Supabase Edge Functions (`download-file`, `cleanup-expired`)

---

## 🚀 Getting Started

Follow these instructions to set up SnapDrop locally on your machine.

### Prerequisites

Ensure you have the following installed:
- [Node.js](https://nodejs.org/) (v18.0.0 or higher)
- [npm](https://www.npmjs.com/), [yarn](https://yarnpkg.com/), or [bun](https://bun.sh/)

### Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/utkarshofficial999/snapdrop.git
   cd snapdrop
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Configure Environment Variables**:
   Create a `.env` file in the root directory and configure your Supabase credentials:

   ```env
   VITE_SUPABASE_PROJECT_ID="your_supabase_project_id"
   VITE_SUPABASE_URL="https://your_project_id.supabase.co"
   VITE_SUPABASE_PUBLISHABLE_KEY="your_supabase_anon_key"
   ```

4. **Start Development Server**:
   ```bash
   npm run dev
   ```
   Open `http://localhost:5173` in your browser.

5. **Build for Production**:
   ```bash
   npm run build
   ```

---

## 📁 Project Structure

```text
snapdrop/
├── public/                  # Static assets & public files
│   ├── snapdrop.logo.jpg
│   └── robots.txt
├── src/
│   ├── assets/              # Branding assets & logos
│   ├── components/          # React components
│   │   ├── ui/              # Shadcn UI design system components
│   │   └── PasteHistory.tsx # Local history manager component
│   ├── hooks/               # Custom React hooks
│   ├── integrations/        # Supabase client & generated types
│   ├── lib/                 # Utility functions & helpers
│   ├── pages/               # Application routes
│   │   ├── Create.tsx       # Paste creation & file upload page
│   │   ├── View.tsx         # Paste viewer & file preview page
│   │   └── NotFound.tsx     # 404 handler page
│   ├── App.tsx              # Main routing & provider configuration
│   ├── main.tsx             # Application entrypoint
│   └── index.css            # Tailwind & global design system tokens
├── supabase/                # Supabase configuration & migrations
│   ├── functions/           # Edge functions (download-file, cleanup-expired)
│   └── migrations/          # SQL database schema migrations
├── package.json
├── tailwind.config.ts
└── vite.config.ts
```

---

## 🔒 Privacy & Security

- **Short Key Entropy**: Pastes are accessible via randomly generated 6-character keys.
- **One-Time Access**: Pastes marked as "Delete after first view" are deleted immediately upon being retrieved.
- **Automated Lifecycle**: Inactive pastes and attached assets are pruned automatically when their 30-day lifecycle ends.

---

## 📬 Contact & Support

If you have any questions, feedback, or inquiries regarding SnapDrop:

- **Email**: [snapdrop.query24@gmail.com](mailto:snapdrop.query24@gmail.com)
- **GitHub Issues**: [Report an Issue](https://github.com/utkarshofficial999/snapdrop/issues)

---

<div align="center">
  <sub>Built with ❤️ using React, Tailwind CSS, and Supabase.</sub>
</div>
