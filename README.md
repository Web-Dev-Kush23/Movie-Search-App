# 🎬 Movie Search App

A modern and responsive **Movie Search Application** built using **Next.js, React.js, Axios, and TMDB API**.  

This application allows users to search for movies, view movie details, ratings, posters, release dates, and more using data fetched from **The Movie Database (TMDB) API**.

# 🚀 Features

- 🔍 Search Movies by Name
- 🎬 View Movie Details
- ⭐ Movie Ratings & Popularity
- 🖼️ Display Movie Posters
- 📅 Release Date Information
- ⚡ Fast API Integration using Axios
- 📱 Fully Responsive UI
- 🌐 Dynamic Data Fetching from TMDB API

# 🛠️ Tech Stack

## Frontend
- **Next.js**
- **React.js**
- **JavaScript**
- **CSS / Tailwind CSS**

## API & Networking
- **Axios**
- **TMDB API**

# 📂 Project Structure

```bash
movie-search-app/
│
├── app/
│   ├── page.js
│   └── movie/[id]/page.js
│
├── services/
│   └── movie-api-service.js
│
├── components/
│   ├── MovieCard.js
│   ├── SearchBar.js
│   └── Loader.js
│
├── public/
├── styles/
├── .env.local
├── package.json
└── README.md
```

# ⚙️ Installation & Setup

## 1️⃣ Clone the Repository

```bash
git clone https://github.com/your-username/movie-search-app.git
```

## 2️⃣ Navigate to Project Folder

```bash
cd movie-search-app
```

## 3️⃣ Install Dependencies

```bash
npm install
```

# 🔐 TMDB API Setup

This project uses the **TMDB API** for fetching movie data.

## ✅ Step 1 — Create TMDB Account

Visit:

:contentReference[oaicite:0]{index=0}

Create a free account.

## ✅ Step 2 — Generate API Access Token

Go to:

:contentReference[oaicite:1]{index=1}

Generate:

- API Key
- Read Access Token (Bearer Token)

## ✅ Step 3 — Create `.env.local`

Create a file in the root directory:

```bash
.env.local
```

Add:

```env
NEXT_PUBLIC_MOVIE_API_URL=https://api.themoviedb.org/3

NEXT_PUBLIC_MOVIE_API_TOKEN=your_tmdb_bearer_token
```

## ✅ Step 4 — Restart Development Server

```bash
npm run dev
```

# ▶️ Run the Application

```bash
npm run dev
```

Application runs on:

```bash
http://localhost:3000
```

# 🔗 API Integration Example

## `movie-api-service.js`

```js
import axios from "axios";

const BASE_URL = process.env.NEXT_PUBLIC_MOVIE_API_URL;

const TOKEN = process.env.NEXT_PUBLIC_MOVIE_API_TOKEN;

const searchMovies = (searchValue) => {

  return axios.get(
    `${BASE_URL}/search/movie`,
    {
      params: {
        query: searchValue,
      },

      headers: {
        accept: "application/json",
        Authorization: `Bearer ${TOKEN}`,
      },
    }
  );
};

export default {
  searchMovies,
};
```

# 📸 Screenshots

Add screenshots here.

```md
![Home Page](./screenshots/home.png)
![Movie Search](./screenshots/search.png)
![Movie Details](./screenshots/details.png)
```

# 📌 Functionalities

## 🔍 Search Movies
Users can search movies dynamically using movie titles.

## 🎬 Movie Details
View detailed movie information including:
- Title
- Rating
- Release Date
- Overview
- Poster

## ⚡ Real-Time API Calls
Movie data is fetched dynamically from TMDB API using Axios.

# 🌐 API Endpoints Used

## Search Movies

```bash
GET /search/movie
```

## Get Movie Details

```bash
GET /movie/{movie_id}
```

# 🧠 Concepts Used

- React Hooks
- useState
- useEffect
- Axios API Calls
- Environment Variables
- Dynamic Routing in Next.js
- Client Components
- API Authentication

# 📌 Future Enhancements

- ✅ Trending Movies Section
- ✅ Pagination
- ✅ Debounced Search
- ✅ Watchlist Feature
- ✅ Dark Mode
- ✅ Genre Filtering
- ✅ Skeleton Loading UI
- ✅ Authentication

# 🚀 Deployment

Deploy easily on:

- Vercel
- Netlify

# 🛡️ Security Note

⚠️ Never commit `.env.local` to GitHub.

Add to `.gitignore`:

```bash
.env.local
```


# 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a feature branch
3. Commit changes
4. Push to branch
5. Open Pull Request

# 📄 License

This project is licensed under the MIT License.


# 👨‍💻 Author

**Himanshu Kushwaha**

- GitHub: https://github.com/Web-Dev-Kush23
- LinkedIn: https://linkedin.com/in/himanshu-kushwaha-fullstack
---

⭐ If you like this project, don't forget to star the repository!
