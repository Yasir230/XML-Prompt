# XML Prompt Generator

Convert simple prompts into detailed XML-formatted prompts for ChatGPT, Claude, and Replit Agent. Professional XML prompt generation made easy.

![XML Prompt Generator](https://img.shields.io/badge/Built%20with-React%20%2B%20TypeScript-blue)
![License](https://img.shields.io/badge/license-MIT-green)

## Features

- **Multi-Platform Support**: Generate XML prompts for ChatGPT, Claude, and Replit Agent
- **Template Library**: Pre-built templates for coding, writing, analysis, and more
- **Modern UI**: Clean, responsive design with dark mode support
- **Mobile-Friendly**: Optimized for all screen sizes and devices
- **Real-Time Generation**: Instant XML prompt conversion
- **Export Options**: Copy or download generated XML

## Tech Stack

- **Frontend**: React, TypeScript, Vite (Client-side)
- **UI Components**: shadcn/ui, Radix UI
- **Styling**: Tailwind CSS
- **Backend**: Express, Node.js (Serverless-ready)
- **Data Management**: In-memory storage

## Getting Started

### Prerequisites

- Node.js 18+ installed on your system
- npm or pnpm package manager

### Installation

1. Clone the repository:
```bash
git clone https://github.com/YOUR_USERNAME/xml-prompt-generator.git
cd xml-prompt-generator
```

2. Install dependencies:
```bash
npm install
```

3. Start the application (You need two terminals):

   **Terminal 1 (Backend API):**
   ```bash
   npm run dev
   ```
   *Runs on http://localhost:5000*

   **Terminal 2 (Frontend Client):**
   ```bash
   npm run dev:client
   ```
   *Runs on http://localhost:5173*

## Deployment

### Deploy to Vercel (Recommended)

This project is configured to be deployed entirely on Vercel (Frontend + Backend).

1. Push your code to GitHub.
2. Go to [Vercel](https://vercel.com).
3. Import your repository.
4. Vercel will automatically detect the configuration from `vercel.json`.
   - **Build Command**: `npm run build`
   - **Output Directory**: `dist`
5. Click **Deploy**.

Your app will be live with the frontend serving static assets and the backend running as Serverless Functions at `/api/*`.

## Project Structure

```
xml-prompt-generator/
├── api/                 # Vercel Serverless entry point
├── client/              # Frontend React application
│   ├── src/             # Source code
│   └── vite.config.ts   # Vite configuration
├── server/              # Backend Express server
│   ├── index.ts         # Server entry point
│   ├── routes.ts        # API routes & Logic
│   └── storage.ts       # Templates data
├── shared/              # Shared types and schemas
└── package.json         # Project dependencies and scripts
```

## How It Works (Logic)

1.  **Templates**: The system stores XML templates in `server/storage.ts`. Each template has a structure with placeholders (e.g., `{objective}`, `{requirements}`).
2.  **Generation**:
    - User selects a platform (ChatGPT, Claude, etc.) and a template type.
    - User enters a prompt.
    - The Frontend sends this data to `POST /api/generate`.
3.  **Processing**:
    - The Backend (`server/routes.ts`) receives the request.
    - It finds the matching template.
    - It intelligently fills the placeholders using the user's prompt.
    - It returns the fully formed XML string.

## API Endpoints

- `GET /api/templates/:platform` - Get templates for a specific platform
- `POST /api/generate` - Generate XML from a prompt

## Development Scripts

- `npm run dev`: Start the Backend server (Express)
- `npm run dev:client`: Start the Frontend development server (Vite)
- `npm run build`: Build the Frontend for production

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Credits

Created by **Yaris Akbar**
