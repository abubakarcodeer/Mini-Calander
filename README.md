# VidTube - YouTube API React App

**VidTube** is a React web app that lets you browse and watch trending YouTube videos from the USA. Search, explore, and view video details seamlessly using the YouTube Data API.

---

## 🚀 Features

* Fetch trending and popular YouTube videos from the USA
* Search for videos by keyword
* View video details (title, description, views, channel)
* Watch videos directly in the app
* Responsive and user-friendly UI

---

## 🧩 Technologies Used

* React.js
* JavaScript
* YouTube Data API v3
* Axios / Fetch API
* CSS / Tailwind (or your chosen styling)

---

## 🔑 Getting a YouTube API Key

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project
3. Enable the **YouTube Data API v3**
4. Generate an API key

> ⚠️ Keep your API key private. Do not expose it in public repositories.

---

## ⚙️ API Endpoint Used

```text
https://www.googleapis.com/youtube/v3/videos?part=snippet,statistics&chart=mostPopular&regionCode=US&key={YOUR_API_KEY}
```

### Parameters:

| Parameter  | Description                            |
| ---------- | -------------------------------------- |
| part       | Data to retrieve (snippet, statistics) |
| chart      | Type of videos (mostPopular)           |
| regionCode | Country code (US)                      |
| key        | Your API Key                           |

---

## 📦 Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/abubakarcodeer/VidTube.git
cd VidTube
```

### 2. Install Dependencies

```bash
npm install
# or
yarn install
```

### 3. Add Environment Variable

Create a `.env` file in the root directory:

```env
REACT_APP_YOUTUBE_API_KEY=your_api_key_here
```

---

## 🧪 Example Fetch Usage in React

```javascript
import axios from 'axios';

const API_KEY = process.env.REACT_APP_YOUTUBE_API_KEY;
const fetchPopularVideos = async () => {
  try {
    const response = await axios.get(`https://www.googleapis.com/youtube/v3/videos?part=snippet,statistics&chart=mostPopular&regionCode=US&key=${API_KEY}`);
    console.log(response.data.items);
  } catch (error) {
    console.error(error);
  }
};

fetchPopularVideos();
```

---

## 📸 Sample Response

```json
{
  "items": [
    {
      "id": "xYz123",
      "snippet": {
        "title": "Sample Video",
        "description": "Video description",
        "channelTitle": "Channel Name"
      },
      "statistics": {
        "viewCount": "12345"
      }
    }
  ]
}
```

---

## ❗ Common Errors

| Error | Reason             |
| ----- | ------------------ |
| 401   | Invalid API Key    |
| 403   | API quota exceeded |
| 404   | Video not found    |

---

## 📄 License

This project is licensed under the **MIT License**.

---

## 👨‍💻 Author

**AbuBakar**
Front-End Developer | React & React Native

---

## ⭐ Support

If you like this project, please give it a ⭐ on GitHub.
