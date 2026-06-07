# IPL Dashboard

A dynamic and responsive React application that allows cricket enthusiasts to explore Indian Premier League (IPL) teams, view their recent match results, and dive deep into detailed match statistics with interactive layouts.

---

## 💻 Tech Stack

* **Frontend Library:** React.js (Functional & Class Components)
* **Routing:** `react-router-dom` (v5) for multi-page navigation and dynamic path matching
* **Styling:** Vanilla CSS3 (Custom responsive layouts, Flexbox)
* **Icons & Loaders:** `react-loader-spinner` for asynchronous loading states
* **API Client:** Native Fetch API for asynchronous network requests

---

## 🛠️ Features & Application Structure

The application consists of three primary views, seamlessly connected via client-side routing:

### 1. Home Route (`/`)
* Displays a list of all IPL teams with their official logos and names.
* Fetches the complete team list from an external API on initial mount.
* Each team card acts as a link navigating to the specific team's match history.

### 2. Team Matches Route (`/team-matches/:id`)
* Fetches and displays comprehensive details for a selected team based on its dynamic URL parameter (`:id`).
* **Latest Match Section:** Shows a detailed card of the team's most recent fixture, featuring full details like venue, umpires, result, and innings scores.
* **Recent Matches List:** Displays a responsive grid of older matches indicating whether the team won or lost.

### 3. Not Found Route
* A fallback wildcard route that handles any invalid URLs by rendering a clean structural "Page Not Found" layout.

---

## ⚙️ Core Methods & Implementation Details

### Data Conversion (snake_case to camelCase)
Data is retrieved asynchronously using the native **Fetch API**. To maintain clean camelCase naming conventions across the React application, incoming backend data is formatted upon arrival:

```javascript
getSampleFormattedData = object => ({
  umpires: object.umpires,
  result: object.result,
  manOfTheMatch: object.man_of_the_match,
  id: object.id,
  date: object.date,
  venue: object.venue,
  competingTeam: object.competing_team,
  competingTeamLogo: object.competing_team_logo,
  firstInnings: object.first_innings,
  secondInnings: object.second_innings,
  matchStatus: object.match_status,
})
