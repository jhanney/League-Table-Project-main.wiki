Football Leagues App Documentation
Project Overview
This project is a Progressive Web Application (PWA) built using the Ionic framework with Angular. The app displays information about the top four European football leagues: English Premier League, Bundesliga, La Liga, and Serie A. Users can view league standings, search for Premier League teams only, view detailed team information, and save favourite teams.
Features

Display standings for four major European football leagues
Color-coded standings table showing Champions League, Europa League, and relegation positions
Search functionality to find teams across all leagues
Detailed team information pages
Ability to save favourite teams using local storage
Data caching to reduce API calls and improve performance
Sharing functionality for league standings

Technologies Used

Ionic CLI 7.0
Angular standalone components
TypeScript
Capacitor for native functionality
@ionic/storage-angular for data persistence
Football-data.org API for football data

Project Structure

Home Page: Displays the four leagues with search functionality
League Pages: Display standings tables for each league
Team Details Page: Shows detailed information about a selected team
Services:

LeagueService: Handles API calls to football-data.org
ShareService: Implements sharing functionality using Capacitor
StorageService: Manages data persistence



Implementation Details
Data Binding
The application demonstrates various types of data binding:

Interpolation ({{ }}) throughout the templates to display dynamic data
Property binding ([property]="value") for attributes like routerLink and ngClass
Event binding ((event)="handler()") for user interactions
Two-way data binding ([(ngModel)]="property") for the team search functionality

Routing
Angular Router is implemented to navigate between different views:

Home page to league standings
League standings to team details
Search results to team details

Capacitor Plugin
The app uses the Capacitor Share plugin to allow users to share league standings with others. This implementation satisfies the project requirement for using at least one Ionic Native/Capacitor plugin.
Data Persistence
Ionic Storage is used to implement data persistence, allowing users to:

Save favorite teams
Cache API responses to improve performance and reduce API calls

External Data
The app reads JSON data from the football-data.org API using Observables and HttpClient. The data is retrieved, processed, and displayed in a user-friendly format.

Challenges and Solutions
CORS Issues
This article was useful: https://medium.com/@navneetskahlon/angular-proxy-how-to-bypass-cors-errors-using-proxy-conf-json-7ee80509d399
One of the significant challenges was dealing with CORS (Cross-Origin Resource Sharing) restrictions when trying to access the football-data.org API directly from the browser. The browser's security policy prevents web applications from making requests to a different domain than the one serving the application.
Solution: Implemented a proxy configuration file (proxy.conf.json) to route API requests through the local development server. This file is included in the repository and configured in angular.json:
json{
  "/api": {
    "target": "https://api.football-data.org",
    "secure": true,
    "changeOrigin": true,
    "pathRewrite": {
      "^/api": "/v4"
    }
  }
}
This proxy setup intercepts requests to /api/* endpoints and forwards them to the actual API at https://api.football-data.org/v4/*, bypassing CORS restrictions. The proxy acts as a middleman, making the request server-side (where CORS doesn't apply) and then passing the response back to the client application.

Routing with Standalone Components
Implementing routing with Angular standalone components presented some challenges, particularly with passing data between components.
Solution: Used the Angular Router's state property to pass data between routes, and the ActivatedRoute service to retrieve route parameters.

Dependency Injection Errors
Encountered issues with providing HttpClient to standalone components, resulting in "NullInjectorError: No provider for HttpClient" errors.
Solution: Updated the main.ts file to include provideHttpClient() in the application providers, ensuring HttpClient is available throughout the application.

TypeScript Compilation Errors
Faced TypeScript compilation errors related to "Cannot redeclare block-scoped variable" when trying to implement Ionic Storage.
Solution: Installed the missing @ionic/storage-angular package 

Code Examples
Two-Way Data Binding for Search
html<ion-searchbar [(ngModel)]="teamSearch" placeholder="Search for a team"></ion-searchbar>
Capacitor Share Implementation
typescriptasync shareLeagueStandings(leagueName: string, standings: any[]) {
  let shareText = `${leagueName} Standings:\n\n`;
  
  standings.forEach(team => {
    shareText += `${team.position}. ${team.team.name} - ${team.points} pts\n`;
  });
  
  try {
    await Share.share({
      title: `${leagueName} Standings`,
      text: shareText,
      dialogTitle: 'Share with friends'
    });
  } catch (error) {
    console.error('Error sharing:', error);
  }
}
Data Persistence with Ionic Storage
typescriptasync toggleFavourite() {
  let favourites = await this.storage.get('favouriteTeams') || [];
  
  if (this.isFavourite) {
    favourites = favourites.filter((team: any) => team.id !== this.teamId);
  } else {
    const teamToAdd = {
      id: this.teamId,
      name: this.teamData?.team?.name || this.teamDetails?.name
    };
    favourites.push(teamToAdd);
  }
  
  await this.storage.set('favouriteTeams', favourites);
  this.isFavourite = !this.isFavourite;
}
Installation and Setup

Clone the repository from GitHub
Install dependencies: npm install
Start the development server: ionic serve

Future Improvements

Add searching for all teams not just premier league
Add fixture information for upcoming matches
Implement player statistics and information
Add more leagues and competitions
Implement push notifications for match updates
Add dark mode support

