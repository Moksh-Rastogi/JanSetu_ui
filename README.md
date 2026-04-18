# JanSetu

JanSetu is a modern, scalable, and highly interactive frontend platform designed to bridge the gap between communities and NGOs. It features rich user experiences such as NGO dashboards for data visualization and a community mapping system.

## 🚀 Features

- **NGO Dashboards**: Interactive metrics and applications visualization utilizing `recharts`.
- **Community Needs Mapping**: Geographically plot and view localized community requirements utilizing an interactive `Leaflet` map.
- **Task Management System**: Complete handling of application tasks with robust form validations.
- **Glassmorphic UI**: Beautiful, premium, and fully responsive user interface featuring modern design aesthetics.
- **Notifications**: Integrated robust toast notification service to keep users seamlessly informed.
- **Theming**: Automatic Dark and Light mode support.

## 💻 Tech Stack

### Core
- **Framework**: Next.js 16 (App Router)
- **Library**: React 19
- **Language**: TypeScript

### Styling & UI component architecture
- **CSS Framework**: Tailwind CSS v4
- **UI Primitives**: Radix UI (shadcn/ui architecture)
- **Icons**: Lucide React
- **Animations**: tw-animate-css

### Key Functionalities
- **Data Visualization**: Recharts
- **Mapping**: Leaflet
- **Forms & Validation**: React Hook Form + Zod
- **Notifications**: Sonner

## 🛠️ Getting Started

### Prerequisites
Make sure you have Node.js installed (v18 or higher recommended).

### Installation

1. Clone the repository:
```bash
git clone https://github.com/Moksh-Rastogi/JanSetu_ui.git
cd JanSetu_ui
```

2. Install dependencies:
Using npm:
```bash
npm install
```
Or using pnpm:
```bash
pnpm install
```

3. Run the development server:
```bash
npm run dev
# or pnpm dev
```

4. Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

## 📂 Project Structure
- `/app` - Next.js App Router endpoints and primary pages.
- `/components` - Reusable UI components (buttons, cards, forms, maps).
- `/lib` - Utility functions and shared definitions.
- `/hooks` - Custom React hooks.
- `/public` - Static assets.
