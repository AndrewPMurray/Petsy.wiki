# Routes

### 1. Landing Page _'/'_ `<Landing />`
* Welcome message
* Large Photo
* Search bar _(later implementation)_
* _redirect '/haunts' here_
* Scroll to see list of haunts
   * `<Haunt List />`

### 2. Haunt Page _'/haunts/hauntId'_ `<Haunt />`
* Photos horizontal view
    * `<HauntPhotos />`
* Name and information on left column (transforms to mini sticky on scroll)
    * `<HauntInfo />`
        * `<HauntTitleBar />`
        * `<HauntSummary />`
* Price and date select right column (sticky)
* Scroll down for Area, Essentials, Amenities sections
    * _within `<HauntInfo />`_
        * `<HauntFeatures />`

### 3. User Trips _'/users/:userId/trips'_
* User information on left column
    * `<UserInfo />`
* Number of trips
    * Upcoming trips
        * `<Trip />`
    * Past trips
        * `<Trip />`
* Saves _(later implementation)_
