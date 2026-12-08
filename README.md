# Photo Library

A photo library with a Flutter mobile app (`photo_lib`) and a FastAPI backend (`lib_backend`).

## Features
- Upload, view, update and delete photos
- Organise photos into directories

## Built with
Flutter, Dart, Python, FastAPI

## Run it
```bash
# backend
pip install fastapi uvicorn sqlalchemy python-multipart
uvicorn lib_backend.app:app --reload
# app
cd photo_lib && flutter run
```
