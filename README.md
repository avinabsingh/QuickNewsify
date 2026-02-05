# 📰 QuickNewsify – Smart Personalized News Aggregator

QuickNewsify is a full-stack **news aggregation web application** that fetches real-time news articles, filters English-language content, provides personalized recommendations based on user preferences, supports bookmarking, and sends daily email digests.

Built using **Node.js, Express.js, MongoDB, EJS, Passport.js, and NewsAPI**.

---

## 🚀 Features

- ✅ Real-time news fetching using NewsAPI  
- ✅ User authentication (Register / Login)  
- ✅ Personalized news feed  
- ✅ Bookmark favorite articles  
- ✅ Search and keyword-based filtering  
- ✅ Daily email digest using cron jobs  
- ✅ Language detection and filtering (English news only)  
- ✅ Session-based authentication  
- ✅ Secure environment variables  
- ✅ MongoDB Atlas cloud database integration  
- ✅ Automatic redeployment on GitHub push  

---

## 🛠 Tech Stack

### 🔹 Backend
- Node.js  
- Express.js  
- MongoDB (Mongoose)  
- Passport.js (Authentication)  
- Express Session  

### 🔹 Frontend
- EJS Template Engine  
- HTML5  
- CSS3  
- Bootstrap  

### 🔹 APIs & Libraries
- NewsAPI  
- Axios  

### 🔹 Deployment
- Render (Backend Hosting)  
- MongoDB Atlas (Database)  

---

## ⚙ Environment Variables Setup

Create the following environment variables locally or in the **Render Dashboard**:

```env
ATLASDB_URL=your_mongodb_atlas_connection_string  
SESSION_SECRET=your_secure_secret_key  
NEWS_API_KEY=your_newsapi_org_api_key  
