Welcome to the incident-investigator wiki!
incident-investigator/
│
├── README.md
├── .gitignore
├── docker-compose.yml
│
├── docs/
│   ├── V1_REQUIREMENTS.md
│   ├── ARCHITECTURE.md
│   └── DATABASE.md
│
├── apps/
│   ├── web/                 # Next.js + TypeScript
│   └── api/                 # FastAPI
│
├── services/
│   ├── video/
│   ├── detection/
│   ├── tracking/
│   ├── pose/
│   ├── activity/
│   ├── reconstruction/
│   ├── investigation/
│   └── reporting/
│
├── tests/
└── infrastructure/
    └── docker/