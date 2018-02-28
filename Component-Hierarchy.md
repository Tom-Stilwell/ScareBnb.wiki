## Functional Component Hierarchy

* Root
  * App
    * Navbar
    * Main Page
      * ExploreBar
    * Footer


## Navbar
* Navbar
  * Components:
    * Logo
    * SessionButtonsContainer + SessionButtons
      * State: session
    * Help
    * BecomeHost

## Session
* SessionFormContainer + SessionForm
  * Route: /#/login and /#/signup
  * State: errors.login

## Main Search
* SearchContainer + SearchBar + SearchFormContainer + SearchForm + SearchFormFocus
  * State: no persisting state; ajax request to homes or experiences table
  * Components:
    * SearchIndexItem
    * SearchFilter

## Feed
* ExploreBar
* PlusAd
* HomesIndexContainer + HomesIndex
  * Route:
  * Components:
    * HomeIndexItem
      * State: homes
* ExperiencesIndexContainer + ExperiencesIndex
  * Route:
  * Components:
    * ExperienceIndexItem
      * State: homes


## HomeShowPage
* MainPhotoBar
* HomeSidebarContainer + HomeSidebar
  * Components:
    * AvailableDates + Price + Bookings
      * State: homes
* Description
* Reviews
  * ReviewSearchContainer + ReviewSearch
    * State: reviews
  * ReviewIndexContainer + ReviewIndex
    * Components:
      * ReviewIndexItem
        * State: reviews
  * HostInfoContainer + HostInfo
    * State: users
  * SimilarListingsContainer + SimilarListingsIndex
    * Components:
      * SimilarListingsItem
        * State: homes
  * OtherOptionsContainer + OtherOptionsIndex
    * Components
      * OtherOptionsItem
        * State: Locations








