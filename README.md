# polaris-asr-migration
Practice project simulating the migration of a legacy ASR pipeline to a Polaris-inspired architecture using C++ and Python.
polaris-asr-migration/
│── README.md                # Project overview & documentation
│── docs/
│   └── architecture.png     # System diagram
│   └── migration-plan.md    # Detailed phased migration plan
│
│── cpp-core/
│   └── audio_preprocess.cpp # Simulated audio preprocessing
│   └── decoder.cpp          # Simulated ASR decoder
│   └── Makefile             # Simple build script
│
│── python-services/
│   └── app.py               # FastAPI/Flask REST API
│   └── onboarding.py        # Partner onboarding script
│
│── docker/
│   └── Dockerfile           # Containerize Python service
│   └── docker-compose.yml   # For multi-service simulation
│
│── tests/
│   └── test_decoder.cpp     # Unit test for C++
│   └── test_api.py          # Unit test for Python
│
└── .github/
    └── workflows/
        └── ci.yml           # GitHub Actions (build + test pipeline)
