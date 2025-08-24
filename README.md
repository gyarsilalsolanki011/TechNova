# 📱 TechNova News App

A modern Android application to stay updated with the **latest technology news** from top sources.  
Built with **Jetpack Compose**, **Material 3**, and **News APIs** for real-time updates.

---

## ✨ Features
- 📰 Latest **Tech News** from trusted sources  
- 🔍 Search news by keyword  
- 📑 Categorized sections (AI, Gadgets, Startups, Programming, etc.)  
- 🌙 Light & Dark theme support  
- 📱 Clean Material 3 UI (Jetpack Compose)  
- ⚡ Offline caching (Room/SQLite) *(optional)*  

---

## 🛠️ Tech Stack
- **Language**: Kotlin  
- **UI**: Jetpack Compose + Material 3  
- **Architecture**: MVVM (Model-View-ViewModel)  
- **Networking**: Retrofit + OkHttp  
- **Image Loading**: Coil  
- **Dependency Injection**: Hilt / Koin  
- **Async / Coroutines**: Kotlin Coroutines + Flow  

---

## 🔗 API Integration
This app fetches news from:
- [NewsAPI.org](https://newsapi.org) *(recommended)*  
- or **RSS Feeds** like TechCrunch, The Verge, Wired  

Example request:
```http
GET https://newsapi.org/v2/everything?q=technology&apiKey=YOUR_API_KEY

