# MovieDB

A full-stack movie database and social platform built with Node.js, Express.js, MongoDB, Pug templating, and vanilla JavaScript.

## Overview

MovieDB is a web application that allows users to browse movies, discover actors and directors, write reviews, follow their favorite people and users, and receive personalized recommendations. The platform supports both regular users and contributing users who can add new movies and people to the database. The frontend features AJAX-powered interactions for a seamless user experience without full page reloads.

## Features

### User Management
- **Authentication**: Secure login and registration with session-based authentication
- **User Profiles**: View and manage personal profile, watchlist, and reviews
- **Role System**: Regular users can browse and review; contributing users can add content

### Movie Browsing
- **Search & Filter**: Search by title, filter by genre, and search by actor name
- **Pagination**: Browse through 2,500+ movies with paginated results
- **Movie Details**: View comprehensive movie information including cast, crew, plot, and awards
- **Similar Movies**: Discover related films based on shared cast members
- **Average Ratings**: See aggregate ratings calculated from user reviews

### People Directory
- **Filmography**: View complete acting, directing, and writing credits for any person
- **Frequent Collaborators**: Discover professionals who frequently work together
- **Follow System**: Follow actors, directors, and writers to receive updates

### Social Features
- **Watchlist**: Save movies to watch later (add/remove via AJAX)
- **Reviews**: Write reviews with ratings (1-10 scale)
- **Follow Users**: Follow other users to see their activity (AJAX-powered)
- **Follow People**: Follow actors, directors, and writers (AJAX-powered)
- **Notifications**: Receive alerts when followed entities have new activity (dismiss via AJAX)

### Recommendations
- **Personalized Suggestions**: Get movie recommendations based on watchlist genre preferences

### Content Contribution
- **Add Movies**: Contributing users can add new movies with full metadata
- **Add People**: Contributing users can add new actors, directors, and writers
- **Autocomplete**: Real-time search suggestions when entering people names

## Tech Stack

| Layer | Technology |
|-------|------------|
| Runtime | Node.js |
| Framework | Express.js |
| Database | MongoDB |
| ODM | Mongoose |
| Templating | Pug |
| Session Management | express-session |
| Frontend | Vanilla JavaScript, CSS |
| AJAX | XMLHttpRequest |

## Project Structure

```
moviedb/
├── server.js              # Main application entry point
├── database-init.js       # Database seeding script
├── package.json           # Dependencies and scripts
│
├── Models/
│   ├── MovieModel.js      # Movie schema and model
│   ├── PeopleModel.js     # Person schema with collaborator methods
│   ├── UserModel.js       # User schema with recommendation methods
│   ├── ReviewModel.js     # Review schema
│   └── NotificationModel.js # Notification schema
│
├── Routers/
│   ├── movie-router.js    # Movie CRUD and search endpoints
│   ├── person-router.js   # Person CRUD endpoints
│   ├── user-router.js     # User management and social features
│   └── review-router.js   # Review CRUD endpoints
│
├── public/                # Static assets
│   ├── CSS/
│   │   ├── home.css       # Landing page styles
│   │   ├── login.css      # Authentication page styles
│   │   ├── profile.css    # User profile styles
│   │   ├── movie.css      # Movie detail page styles
│   │   ├── movies.css     # Movie list styles
│   │   ├── person.css     # Person detail page styles
│   │   ├── people.css     # People list styles
│   │   ├── review.css     # Review page styles
│   │   ├── search.css     # Search page styles
│   │   ├── contribute.css # Contribution portal styles
│   │   └── otheruser.css  # Other user profile styles
│   │
│   └── JS/
│       ├── home.js        # Landing page scripts
│       ├── login.js       # Authentication scripts
│       ├── profile.js     # Profile AJAX handlers (follow/unfollow, watchlist, notifications)
│       ├── movie.js       # Movie page AJAX handlers
│       ├── person.js      # Person page AJAX handlers
│       └── contribute.js  # Contribution form with autocomplete
│
├── views/                 # Pug templates
└── movie-data-2500.json   # Seed data for movies
```

## Installation

### Prerequisites
- Node.js (v12 or higher)
- MongoDB (v4.0 or higher)
- npm

### Setup

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd moviedb
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start MongoDB**
   
   Ensure MongoDB is running on `localhost:27017`
   ```bash
   mongod
   ```

4. **Initialize the database**
   
   This seeds the database with movies, people, and sample users:
   ```bash
   node database-init.js
   ```

5. **Start the server**
   ```bash
   npm start
   # or
   node server.js
   ```

6. **Access the application**
   
   Open your browser and navigate to:
   ```
   http://localhost:3000
   ```

## API Endpoints

The application supports both HTML (browser) and JSON (API) responses via content negotiation.

### Authentication
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/login` | Login page |
| POST | `/login` | Authenticate user |
| GET | `/logout` | End session |

### Movies
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/movies` | List movies (paginated, filterable) |
| GET | `/movies/:id` | Get movie details |
| POST | `/movies` | Create movie (contributing users) |

**Query Parameters for GET /movies:**
- `page`: Page number for pagination
- `Title`: Search by title (regex)
- `Genre`: Filter by genre(s)
- `Actor`: Search by actor name

### People
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/people` | List/search people |
| GET | `/people/:id` | Get person details with filmography |
| POST | `/people` | Create person (contributing users) |

### Users
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/users/:id` | Get user profile |
| POST | `/users` | Register new user |
| PUT | `/users/:id` | Update user (contributing status) |
| POST | `/users/:id/watchList` | Add movie to watchlist |
| DELETE | `/users/:id/watchList/:movieId` | Remove from watchlist |
| POST | `/users/:id/followedPeople` | Follow a person |
| DELETE | `/users/:id/followedPeople/:personId` | Unfollow person |
| POST | `/users/:id/followedUsers` | Follow a user |
| DELETE | `/users/:id/followedUsers/:userId` | Unfollow user |
| DELETE | `/users/:id/notifications/:notifId` | Dismiss notification |

### Reviews
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/reviews/:id` | Get review details |
| POST | `/reviews` | Create review |

### Other
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/search` | Search page with filters |
| GET | `/contribute` | Contributing user portal |

## Database Schema

### Movie
```javascript
{
  Title: String,           // Required
  Year: Number,            // Required
  Released: String,        // Required
  Runtime: String,         // Required
  Genre: [String],
  Director: [ObjectId],    // References Person
  Writer: [ObjectId],      // References Person
  Actors: [ObjectId],      // References Person
  Reviews: [ObjectId],     // References Review
  Plot: String,            // Required
  Awards: String,
  Poster: String
}
```

### Person
```javascript
{
  Name: String,            // Required
  Acted: [ObjectId],       // References Movie
  Directed: [ObjectId],    // References Movie
  Wrote: [ObjectId],       // References Movie
  Followers: [ObjectId]    // References User
}
```

### User
```javascript
{
  userName: String,        // Required
  Password: String,        // Required
  Contributing: Boolean,   // Required
  usersFollowing: [ObjectId],   // References User
  peopleFollowing: [ObjectId],  // References Person
  watchList: [ObjectId],        // References Movie
  Reviews: [ObjectId],          // References Review
  Notifications: [ObjectId],    // References Notification
  Followers: [ObjectId]         // References User
}
```

### Review
```javascript
{
  userId: ObjectId,        // Required, references User
  movieId: ObjectId,       // Required, references Movie
  reviewText: String,      // Required
  reviewSummary: String,   // Required
  Rating: Number           // Required (1-10)
}
```

### Notification
```javascript
{
  goTo: ObjectId,          // Required, references Movie or Review
  Name: String,            // Required
  Details: String,         // Required
  Person: Boolean          // Required (true if about Person, false if about User)
}
```

## Sample Users

The database initializer creates these sample accounts:

| Username | Password | Contributing |
|----------|----------|--------------|
| Hood20 | Bananabus2 | No |
| JelloEater34 | Orange1 | Yes |
| Meowow | PooPooPeePee123 | Yes |
| Neemu | Funkymonkey1 | No |

## Key Implementation Details

### Frequent Collaborators Algorithm
The `getFrequentCollabs()` method in PeopleModel traverses a person's entire filmography, counting co-occurrences of other professionals across all their movies. Results are sorted by collaboration frequency and limited to the top 5.

### Recommendation Engine
The `Recommended()` method in UserModel analyzes genres from the user's recent watchlist entries, then queries for unwatched movies matching those genres with randomized selection for variety.

### Notification System
When contributing users add new movies, the system automatically notifies followers of all involved people (actors, directors, writers). Similarly, posting a review triggers notifications to the reviewer's followers.

### Content Negotiation
All main endpoints check the `Accept` header and return either rendered HTML (for browsers) or JSON (for API consumers), enabling the same routes to serve both the web interface and AJAX requests.

### Client-Side AJAX Interactions
The frontend JavaScript modules (`profile.js`, `movie.js`, `person.js`) use XMLHttpRequest to send DELETE/PUT/POST requests for:
- Following/unfollowing users and people
- Adding/removing movies from watchlist
- Dismissing notifications
- Updating contributing status

On successful responses, the DOM is immediately updated (elements removed, text changed) to provide instant feedback without page reloads.

### Autocomplete for Contribution Form
The `contribute.js` module implements real-time autocomplete by:
1. Attaching `oninput` listeners to actor/director/writer input fields
2. Querying `/people/?Name=<partial>` with JSON accept header as users type
3. Populating `<select>` dropdowns with matching results
4. Preventing duplicate entries when adding people to the movie

### Design System
The CSS files implement a consistent warm color palette:
- Primary: `rgb(161, 116, 56)` - amber/brown for headers and accents
- Secondary: `rgb(207, 181, 64)` - gold for headings
- Text: `rgb(136, 108, 108)` - muted brown for body text
- Light: `rgb(243, 224, 224)` - cream for light text on dark backgrounds

## Data Source

Movie data sourced from the [OMDb API](https://www.omdbapi.com/) (Open Movie Database), a free web service providing movie information. The dataset contains 2,500 films with metadata including cast, crew, plot summaries, release dates, awards, and poster images.

## Dependencies

```json
{
  "express": "^4.17.1",
  "express-session": "^1.17.1",
  "mongoose": "^5.12.2",
  "pug": "^3.0.2"
}
```

## Author

Huda Hussain - Carleton University COMP 2406
