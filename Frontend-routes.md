Our components are organized as follows:

`Root`
  * `App`
    * `NavBar`
    * `(main component goes here)`
    * `Footer`
The following routes, defined in App, will render components between NavBar and Footer.

* `/`
   * `Splash`
* `/login`
  * `loginForm` - where user logs in
* `/signup` - where user signs up
  * `SignupForm`
* `/browse`
   * `home page under users profile and different sections like popular, action, comedy etc.`
* `/browse/mylist`
   * `list of my liked videos`
* `/browse/genre`
   * `videos that match that genre`
* `/search`
  * `search page for videos`