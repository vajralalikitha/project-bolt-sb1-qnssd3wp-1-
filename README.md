# Image Prediction API

A full-stack web application that uses AI to classify uploaded images. Built with React, Tailwind CSS, Supabase Edge Functions, and TensorFlow.js.

## Features

- Upload images (JPG, JPEG, PNG) via click or drag-and-drop
- Preview uploaded images before prediction
- AI-powered image classification with confidence scores
- Prediction history stored in Supabase database
- Responsive, professional dashboard UI
- Loading animations and comprehensive error handling

## Tech Stack

- **Frontend:** React 18, TypeScript, Tailwind CSS, Axios, Lucide React
- **Backend:** Supabase Edge Functions (Deno runtime)
- **ML Model:** TensorFlow.js MobileNet (ImageNet labels)
- **Database:** Supabase PostgreSQL with Row Level Security

## Project Structure

```
├── src/
│   ├── components/          # Reusable UI components
│   │   ├── ErrorAlert.tsx
│   │   ├── HistoryTable.tsx
│   │   ├── ImageUploader.tsx
│   │   ├── LoadingSpinner.tsx
│   │   └── PredictionResult.tsx
│   ├── hooks/
│   │   └── usePrediction.ts # Business logic hook
│   ├── services/
│   │   └── api.ts           # API client (Axios + fetch)
│   ├── types/
│   │   └── index.ts         # TypeScript interfaces
│   ├── utils/
│   │   └── fileValidation.ts
│   ├── App.tsx
│   ├── main.tsx
│   └── index.css
├── supabase/
│   └── functions/
│       └── predict/         # Edge function for predictions
│           └── index.ts
├── .env
├── package.json
├── tailwind.config.js
├── tsconfig.json
└── vite.config.ts
```

## Installation

```bash
# Install dependencies
npm install

# The Supabase credentials are pre-configured in .env
# VITE_SUPABASE_URL and VITE_SUPABASE_ANON_KEY
```

## Running Locally

```bash
# Start the Vite dev server
npm run dev
```

The app will be available at `http://localhost:5173`.

## Building for Production

```bash
npm run build
```

Output is generated in the `dist/` directory.

## API Endpoint

The prediction endpoint is a Supabase Edge Function:

```
POST /functions/v1/predict
Content-Type: multipart/form-data

Form field: image (File)
```

### Response

```json
{
  "success": true,
  "prediction": {
    "label": "golden retriever",
    "confidence": 0.9234
  },
  "filename": "dog.jpg"
}
```

## Environment Variables

| Variable | Description |
|----------|-------------|
| `VITE_SUPABASE_URL` | Supabase project URL |
| `VITE_SUPABASE_ANON_KEY` | Supabase anonymous API key |

These are pre-populated in `.env` for this project.

## Database Schema

### `predictions` table

| Column | Type | Description |
|--------|------|-------------|
| `id` | uuid | Primary key |
| `filename` | text | Uploaded image filename |
| `label` | text | Predicted class label |
| `confidence` | numeric | Confidence score (0-1) |
| `created_at` | timestamptz | Prediction timestamp |

## Component Overview

| Component | Purpose |
|-----------|---------|
| `ImageUploader` | Drag-and-drop file upload with preview |
| `PredictionResult` | Displays label and animated confidence bar |
| `LoadingSpinner` | Animated loading state during prediction |
| `HistoryTable` | Table of past predictions with badges |
| `ErrorAlert` | Dismissible error notification |

## License

MIT
