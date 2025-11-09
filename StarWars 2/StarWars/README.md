# Star Wars App



## Features

### Characters
- Browse characters from the Star Wars universe
- View detailed information for each character including:
- Mark characters as favorites
- Pull-to-refresh for latest data
- Infinite scrolling pagination

### Planets
- Browse planets from the Star Wars universe
- View detailed information for each planet including:
- Pull-to-refresh for latest data
- Infinite scrolling pagination

### Starships
- Browse starships from the Star Wars universe
- View detailed information for each starship including:
- Pull-to-refresh for latest data
- Infinite scrolling pagination

### Authentication
- Secure access with biometric authentication (Face ID)
- PIN code fallback for devices without biometric capabilities (PIN is set to: 1234)



### Architecture
- SwiftUI-based user interface
- MVVM architecture pattern
- Apollo Client for GraphQL integration


### Apollo Client Integration
The app uses Apollo iOS client for type-safe GraphQL queries with the following features:
- Generated Swift types from GraphQL schema
- Strong typing for all API responses
- Persistent SQLite cache for improved performance and offline use






### Prerequisites
- Xcode 16.0+
- iOS 18.0+


## Usage Guide

### Authentication
- On first launch, you'll be prompted to enable biometric authentication
- You can also set up a PIN code as a fallback

### Browsing Characters/Planets/Starships
- Use the tab bar at the bottom to switch between characters, planets, and starships
- Scroll through the list to browse items
- Pull down to refresh the list with the latest data
- Scroll to the bottom to automatically load more items

### Viewing Details
- Tap on any list item to view detailed information
- Details are organized into logical sections with relevant icons

### Managing Favorites (Characters)
- Swipe right-to-left on a character to access the favorite/unfavorite action
- Tap the star icon to add/remove from favorites
- Use the "Show Favorites Only" toggle to filter the list

