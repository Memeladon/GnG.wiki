# GnG Monopoly
The new take on Monopoly was inspired by a streamer event like HPGolia. Now the project is just starting to be developed and there is still a lot to come.

## Database:
![Database](https://github.com/user-attachments/assets/cca733be-e1c4-4472-926a-6ae311e264c9)
***

## Project backend dependencies
```
backend v0.1.0
├── apscheduler v3.11.0
│   └── tzlocal v5.2
│       └── tzdata v2024.2
├── asyncpg v0.30.0
├── fastapi v0.115.6
│   ├── pydantic v2.10.4
│   │   ├── annotated-types v0.7.0
│   │   ├── pydantic-core v2.27.2
│   │   │   └── typing-extensions v4.12.2
│   │   └── typing-extensions v4.12.2
│   ├── starlette v0.41.3
│   │   └── anyio v4.8.0
│   │       ├── idna v3.10
│   │       └── sniffio v1.3.1
│   └── typing-extensions v4.12.2
├── faststream v0.5.34
│   ├── anyio v4.8.0 (*)
│   ├── fast-depends v2.4.12
│   │   ├── anyio v4.8.0 (*)
│   │   └── pydantic v2.10.4 (*)
│   └── typing-extensions v4.12.2
├── pydantic-settings v2.7.1
│   ├── pydantic v2.10.4 (*)
│   └── python-dotenv v1.0.1
├── redis v5.2.1
└── sqlalchemy v2.0.36
    └── typing-extensions v4.12.2
```