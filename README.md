🎬 Sound Cinema - AI-Powered Movie Recommendation Platform
Sound Cinema is a modern movie community platform where users not only rate movies but also review them based on the "moods" they evoke and specific scenes. Built on the ASP.NET Core architecture, it features a machine learning-powered personalized movie recommendation engine using ML.NET based on users' viewing history.

🚀 Key Features
🧠 AI-Powered Recommendation Engine: Utilizes ML.NET (Matrix Factorization / Collaborative Filtering) to analyze users' past ratings and generate a personalized "Recommended for You" list.

🎯 Dynamic Compatibility Score: Calculates a real-time "% Match" score by cross-referencing the moods of movies the user previously rated highly with the attributes of the currently viewed movie.

⚡ TMDB API Automation: Features a custom module in the admin panel that fetches hundreds of popular movies—complete with up-to-date posters and localized overviews—from The Movie Database (TMDB) API and seeds them to the database with a single click.

🎭 Mood and Scene-Focused Reviews: Users go beyond a simple 1-10 rating; they can select dominant moods (e.g., "Inspiring", "Suspenseful") and add specific timeframe tags (e.g., "Final Scene").

🙈 Smart Spoiler Protection: Reviews flagged as containing spoilers are automatically blurred and only become visible when the user explicitly clicks on them.

🎨 Modern and Clean UI: Features a soft-shadowed, fully responsive (mobile-friendly) design powered by Bootstrap 5, utilizing a bright and fresh color palette.

🛠️ Technologies Used
Backend: C#, ASP.NET Core MVC

Machine Learning (AI): ML.NET (Microsoft.ML.Recommender)

Database (ORM): Entity Framework Core & SQLite (Supports MS SQL Server in production)

External APIs: TMDB REST API

Frontend: HTML5, CSS3, Bootstrap 5

Architectural Patterns: Dependency Injection, Background Services, Data Seeding

📌 Installation (For Developers)
To run this project locally on your machine, follow these steps:

Clone the repository: git clone [https://github.com/yourusername/SoundCinema.git](https://github.com/muhammedemrealbayrak/SoundCinema)

Restore the required NuGet packages: dotnet restore

Enter your TMDB API key in the _apiKey field inside Services/TmdbService.cs to enable the auto-fetch feature.

Update the database: dotnet ef database update

Run the application: dotnet run
