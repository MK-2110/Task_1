<div align="center">

# 📷 Photo Library

**A Flutter app with a FastAPI backend to organise photos**

![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)

</div>

## ✨ Features
- Upload, view, update and delete photos
- Organise photos into directories
- REST API behind the mobile app

## 🔄 How it works
```mermaid
flowchart LR
  A[Flutter app] -->|REST| B[FastAPI] --> C[(Database)]
  B --> D[Uploaded files]
```

## 📁 Project layout
```
photo_lib/lib/
  screens/    photo list
  services/   API client
  models/     Photo
lib_backend/  app.py, models.py, schemas.py, database.py
```

## 🚀 Run it
```bash
# backend
pip install fastapi uvicorn sqlalchemy python-multipart
uvicorn lib_backend.app:app --reload
# app
cd photo_lib && flutter run
```

---
<div align="center"><sub>Made by <a href="https://github.com/MK-2110">Mithun Kumar N</a></sub></div>
