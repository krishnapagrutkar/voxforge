# VoxForge — AI Voice Studio

<img width="1672" height="941" alt="Fox" src="https://github.com/user-attachments/assets/347bafd0-30fc-4547-a6e4-5d7e92bdf858" />

<p align="center">
  <strong>Expressive Text-to-Speech & Zero-Shot Voice Cloning</strong>
</p>

<p align="center">
  Generate natural, expressive speech and create voice replicas from short audio samples using AI.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=next.js&logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/Chatterbox%20TTS-6C47FF?style=for-the-badge" alt="Chatterbox TTS" />
  <img src="https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white" alt="Prisma" />
  <img src="https://img.shields.io/badge/Clerk-6C47FF?style=for-the-badge&logo=clerk&logoColor=white" alt="Clerk" />
  <img src="https://img.shields.io/badge/Cloudflare%20R2-F38020?style=for-the-badge&logo=cloudflare&logoColor=white" alt="Cloudflare R2" />
  <img src="https://img.shields.io/badge/Modal-000000?style=for-the-badge" alt="Modal" />
</p>

<p align="center">
  <a href="https://railway.com/deploy">
    <img src="https://railway.com/button.svg" alt="Deploy on Railway" />
  </a>
</p>

---

## Overview

**VoxForge** is an AI-powered voice studio for generating expressive speech and creating voice replicas from short audio samples.

The platform combines a modern **Next.js** application with GPU-backed **Chatterbox TTS** inference to provide high-quality text-to-speech and zero-shot voice cloning.

VoxForge is designed with production-ready application patterns including authentication, multi-tenant organizations, usage-based billing, cloud audio storage, generation history, and serverless GPU inference.

---

## ✨ Features

### 🎙️ Text-to-Speech

Generate expressive speech from text with configurable generation parameters.

* Adjustable creativity
* Voice variety controls
* Expression controls
* Flow controls
* High-quality AI-generated speech
* Audio playback and download

### 🧬 Zero-Shot Voice Cloning

Create a voice replica from a short reference recording.

* Upload a voice sample
* Record a voice sample
* Minimum 10-second reference audio
* No model fine-tuning required
* Generate speech using the cloned voice

### 🎤 Voice Library

VoxForge includes a collection of built-in voices.

* 20 pre-seeded voices
* 12 voice categories
* 5 locales
* Reusable system voices
* Custom voice creation

### 🎧 Audio Player

Generated audio can be previewed directly inside the application.

* Waveform visualization
* Play / pause
* Audio seeking
* Download
* Generation metadata

### 🏢 Multi-Tenant Architecture

Team-based access is implemented using Clerk Organizations.

* Organization-based workspaces
* User authentication
* Protected routes
* Data isolation
* Team-level access control

### 💳 Usage-Based Billing

VoxForge supports usage-based billing through Polar.

* Character-based TTS metering
* Voice creation metering
* Configurable pricing
* Subscription support
* Usage tracking

### 🕘 Generation History

Keep track of previously generated content.

* Browse past generations
* Replay generated audio
* Preserve voice metadata
* Access previous TTS results

### 📱 Responsive Interface

The application is designed for desktop and mobile experiences.

* Responsive dashboard
* Mobile-first controls
* Adaptive layouts
* Compact voice controls
* Bottom-sheet interactions

---

## 🏗️ Architecture

```text
                         ┌──────────────────────┐
                         │      VoxForge UI     │
                         │      Next.js         │
                         └──────────┬───────────┘
                                    │
             ┌──────────────────────┼──────────────────────┐
             │                      │                      │
             ▼                      ▼                      ▼
      ┌─────────────┐       ┌─────────────┐       ┌─────────────┐
      │    Clerk    │       │   Prisma    │       │    Polar    │
      │    Auth     │       │ PostgreSQL  │       │   Billing   │
      └─────────────┘       └──────┬──────┘       └─────────────┘
                                    │
                                    ▼
                             ┌─────────────┐
                             │   tRPC API  │
                             └──────┬──────┘
                                    │
                    ┌───────────────┼───────────────┐
                    │               │               │
                    ▼               ▼               ▼
             ┌────────────┐  ┌────────────┐  ┌────────────┐
             │ Cloudflare │  │ Chatterbox │  │ Generation │
             │     R2     │  │    TTS     │  │   History  │
             │   Storage  │  │   Engine   │  │            │
             └────────────┘  └──────┬─────┘  └────────────┘
                                    │
                                    ▼
                             ┌─────────────┐
                             │ Modal GPU   │
                             │ NVIDIA A10G │
                             └─────────────┘
```

---

## 🔄 How It Works

### 1. Enter Text

The user enters the text they want to convert into speech.

### 2. Select a Voice

The user can choose from built-in voices or create a custom voice using a short audio sample.

### 3. Configure Generation

TTS parameters can be adjusted to control the characteristics of the generated speech.

### 4. Generate Audio

The application sends the request to the Chatterbox TTS inference service running on Modal.

### 5. Store Audio

Generated audio and voice reference files are stored using Cloudflare R2.

### 6. Play & Download

The generated result is displayed through the waveform audio player and can be downloaded.

### 7. Track Usage

Generation usage is recorded for billing and account-level usage tracking.

---

## 🛠️ Tech Stack

| Category            | Technology        |
| ------------------- | ----------------- |
| Framework           | Next.js           |
| Frontend            | React             |
| Language            | TypeScript        |
| Styling             | Tailwind CSS      |
| UI                  | shadcn/ui         |
| API                 | tRPC              |
| Database            | PostgreSQL        |
| ORM                 | Prisma            |
| Authentication      | Clerk             |
| Billing             | Polar             |
| Object Storage      | Cloudflare R2     |
| TTS Engine          | Chatterbox TTS    |
| GPU Infrastructure  | Modal             |
| Audio Visualization | WaveSurfer.js     |
| Deployment          | Railway / Node.js |

---

## 📂 Project Structure

```text
src/
├── app/
│   ├── (dashboard)/
│   │   ├── home/
│   │   ├── text-to-speech/
│   │   └── voices/
│   │
│   ├── api/
│   │   └── ...
│   │
│   ├── sign-in/
│   └── sign-up/
│
├── components/
│   ├── ui/
│   └── ...
│
├── features/
│   ├── dashboard/
│   │   └── ...
│   │
│   ├── text-to-speech/
│   │   ├── components/
│   │   ├── hooks/
│   │   └── ...
│   │
│   ├── voices/
│   │   ├── components/
│   │   └── ...
│   │
│   └── billing/
│
├── hooks/
│
├── lib/
│   ├── db/
│   ├── r2/
│   ├── polar/
│   ├── env/
│   └── chatterbox/
│
├── trpc/
│   ├── routers/
│   ├── client/
│   └── server/
│
├── generated/
│   └── prisma/
│
└── types/
```

---

# 🚀 Getting Started

## Prerequisites

Make sure you have:

* Node.js **20.9+**
* npm or pnpm
* PostgreSQL database
* Clerk account
* Cloudflare R2 bucket
* Modal account
* Polar account

---

## 1. Clone the Repository

```bash
git clone https://github.com/your-username/voxforge.git

cd voxforge
```

---

## 2. Install Dependencies

```bash
npm install
```

---

## 3. Configure Environment Variables

Create your environment file:

```bash
cp .env.example .env
```

Configure the required credentials:

```env
# Application
APP_URL=

# Clerk
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=

# Database
DATABASE_URL=

# Cloudflare R2
R2_ACCOUNT_ID=
R2_ACCESS_KEY_ID=
R2_SECRET_ACCESS_KEY=
R2_BUCKET_NAME=

# Chatterbox
CHATTERBOX_API_URL=
CHATTERBOX_API_KEY=

# Polar
POLAR_ACCESS_TOKEN=
POLAR_PRODUCT_ID=

# Polar Meters
POLAR_METER_VOICE_CREATION=
POLAR_METER_TTS_GENERATION=

# Optional
SENTRY_DSN=
```

---

## 4. Set Up the Database

Run the Prisma migrations:

```bash
npx prisma migrate deploy
```

For local development, you can also use:

```bash
npx prisma generate
```

---

# 🎙️ Deploy the Chatterbox TTS Engine

VoxForge uses **Chatterbox TTS** for speech generation and zero-shot voice cloning.

The included `chatterbox_tts.py` service is designed to run on a serverless GPU through Modal.

### Configure R2

Update the TTS service with your R2 configuration:

```python
R2_BUCKET_NAME = "<your-r2-bucket-name>"
R2_ACCOUNT_ID = "<your-r2-account-id>"
```

### Configure Modal Secrets

Create the following secrets:

| Secret               | Keys                                         | Purpose            |
| -------------------- | -------------------------------------------- | ------------------ |
| `cloudflare-r2`      | `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` | R2 access          |
| `chatterbox-api-key` | `CHATTERBOX_API_KEY`                         | API authentication |
| `hf-token`           | `HF_TOKEN`                                   | Model access       |

### Deploy

```bash
modal deploy chatterbox_tts.py
```

The service runs Chatterbox TTS on a serverless NVIDIA A10G GPU.

After deployment, configure the generated endpoint:

```env
CHATTERBOX_API_URL=
```

and:

```env
CHATTERBOX_API_KEY=
```

---

## 🔄 Generate the Chatterbox Client

After deploying the TTS service:

```bash
npm run sync-api
```

This generates the type-safe client from the Chatterbox OpenAPI specification.

---

# 🎤 Seed Built-in Voices

VoxForge includes 20 built-in voices.

Run:

```bash
npx prisma db seed
```

This seeds:

* Voice metadata
* Voice categories
* Locale information
* System voice references

Voice audio files are stored in Cloudflare R2.

---

# 💳 Configure Polar Billing

VoxForge uses Polar for usage-based billing.

Create the following meters.

### Voice Creation

```text
Name: voice_creation
Aggregation: Count
```

### Text-to-Speech Characters

```text
Name: tts_generation
Aggregation: Sum
Property: characters
```

Create a Polar product and attach the required metered prices.

Example:

```text
TTS Characters
$0.003 / character

Voice Creation
$0.25 / generation
```

The exact pricing can be configured according to your deployment requirements.

Set the product ID:

```env
POLAR_PRODUCT_ID=
```

Make sure the meter names match the configured `POLAR_METER_*` environment variables.

---

# ▶️ Run Locally

Start the development server:

```bash
npm run dev
```

Open:

```text
http://localhost:3000
```

---

# ☁️ Self-Hosting

VoxForge is designed to be self-hosted.

You will need:

### Database

A PostgreSQL database for application data.

Recommended:

* Prisma Postgres
* Neon
* Supabase
* Any managed PostgreSQL provider

### Storage

Cloudflare R2 is used for:

* Voice reference recordings
* Generated audio
* System voice files

### GPU Inference

Modal provides serverless GPU infrastructure for Chatterbox TTS.

### Authentication

Clerk provides:

* Authentication
* Organizations
* Protected routes
* Multi-tenant access

### Billing

Polar provides usage-based billing and metering.

### Application Hosting

The Next.js application can be deployed to:

* Railway
* Docker
* Any compatible Node.js hosting provider

---

# ⚡ Development Workflow

```text
User
  │
  ▼
VoxForge Dashboard
  │
  ├── Select Voice
  │
  ├── Enter Text
  │
  └── Configure TTS
  │
  ▼
Next.js / tRPC
  │
  ▼
Chatterbox TTS API
  │
  ▼
Modal GPU
  │
  ▼
Generated Audio
  │
  ▼
Cloudflare R2
  │
  ▼
Waveform Player
  │
  ▼
Playback / Download
```

---

# 📊 Usage & Billing

VoxForge tracks usage at the generation level.

Two primary usage metrics are supported:

| Metric         | Description                           |
| -------------- | ------------------------------------- |
| TTS Characters | Number of characters processed        |
| Voice Creation | Number of voice generation operations |

These metrics can be connected to Polar metered billing.

---

# 🔐 Security & Multi-Tenancy

VoxForge is designed around isolated user and organization data.

Authentication is handled through Clerk.

The application separates:

* Users
* Organizations
* Voice data
* Audio generations
* Billing usage
* Generation history

Sensitive credentials are stored through environment variables and service-level secrets.

---

# 📜 Available Scripts

| Command            | Description                      |
| ------------------ | -------------------------------- |
| `npm run dev`      | Start the development server     |
| `npm run build`    | Build the production application |
| `npm run start`    | Start the production server      |
| `npm run lint`     | Run ESLint                       |
| `npm run sync-api` | Generate Chatterbox API types    |

---

# 🧩 Core Components

### Text-to-Speech

Converts written text into expressive AI-generated speech.

### Voice Cloning

Creates a voice replica from a short reference recording using zero-shot voice cloning.

### Voice Library

Provides built-in voices organized by category and locale.

### Audio Storage

Cloudflare R2 stores voice references and generated audio.

### GPU Inference

Modal hosts the Chatterbox inference engine on NVIDIA GPUs.

### Authentication

Clerk manages users, organizations, and protected application routes.

### Billing

Polar manages usage-based billing and metering.

### Database

Prisma provides type-safe database access to PostgreSQL.

---

# 🧭 Project Goals

VoxForge aims to provide a complete developer-friendly voice platform where users can:

* Generate expressive speech
* Create custom voice replicas
* Manage voices
* Store generated audio
* Replay previous generations
* Track usage
* Manage team workspaces
* Scale GPU inference independently

The architecture is designed to separate the application layer, data layer, storage layer, billing system, and AI inference infrastructure.

---

# 🙏 Acknowledgements

VoxForge is powered by open-source and developer-focused technologies.

* **Chatterbox TTS** by Resemble AI — the speech synthesis and zero-shot voice cloning model.
* **Modal** — serverless GPU infrastructure used for TTS inference.
* **Next.js** — application framework.
* **Prisma** — database ORM.
* **Clerk** — authentication and organizations.
* **Polar** — usage-based billing.
* **Cloudflare R2** — object storage.
* **WaveSurfer.js** — audio waveform visualization.

---

# 📄 License

This project is intended for educational and development purposes.

Please review the repository license before deploying or using the project in production.

