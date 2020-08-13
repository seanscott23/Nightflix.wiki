Our components are organized as follows:

Root
  App
    NavBar
    (main component goes here)
    Footer
The following routes, defined in App, will render components between NavBar and Footer.

 /
   Splash
/login
  SessionForm
/signup
  SessionForm
/feed
  VideosIndex
  VideosIndexItem
/users/:userId
  ProfileComponent
ChirpIndex
ChirpIndexItem
/mylist/new
ChirpForm
/User/:userId
  VideosShow
/mylist/:chirpId/edit
ChirpForm