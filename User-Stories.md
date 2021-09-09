## Sign up 
* As an unregistered and unauthorized user:
    * I want to be presented with a splash page that:
        * Shows me a sample of the curriculum. (Algorithm visualization)
        * Has a button to sign up that redirects me to the sign-up page
            * When I'm on the `/signup` page:
                * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
                * I would like the website to log me in upon successful completion of the sign-up form.
            * When I enter invalid data on the sign-up form:
                * I would like the website to inform me of the validations I failed to pass, and repopulate the form with 
                my valid entries (except my password).
            * So that I can try again without needing to refill forms I entered valid data into.

## Log in 

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
 * When I'm on the `/login` page:
   * I would like to be able to enter my email and password on a clearly laid out form.
   * I would like the website to log me in upon successful completion of the lob-up form.

 * When I enter invalid data on the log-in form:
   * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

## Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on any page to allow me to visit the site as a guest without signing up or logging in.

     * I can click on a Demo User button to log me in and allow me access as a normal user.
         * So that I can test the site's features and functionality without needing to stop and enter credentials.

## Log Out 

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar on any page.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying a list of games
        * So that I can easily log out to keep my information secure.

## Profile Page

* As a logged in user, I want to be able to easily access my profile page via a button on the navigation bar.
    * While on my profile page:
        * I can view my name, username, email, profile picture, and current learning path.
        * I can easily edit my name, username, and profile picture.
        * I can easily remove lessons from my learning path.
        * I can click on the lessons in my learning path to access the lesson page.

## Search

* As a user, I want to be able to search for courses or lessons by keyword and have the results displayed in a dropdown or new page.
    * As a logged out user, when I click on a result, I want to be able to see a course or lesson description and a prompt to create an account.
    * As a logged in user, when I click on a result, I want to be navigated to the content of the course or lesson so that I can learn.

## Curriculum

* As a logged in user:
    * I want to be able to see:
        * The course name and description
        * Course content (all the lessons in the course)
    * I want to be able to click on a specific lesson
        * So that I can:
            * View the lesson (Lesson content, A REPL, Algorithm visualizations when applicable)
            * Upvote or downvote a lesson
            * Read and leave comments on the lesson

* As a logged out user, I want to be able to see:
    * The course name and description
    * A prompt to log in or create an account to create my own learning path
        * So that I can access the restricted material
