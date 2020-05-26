## Details 
IdeaBooster, a Kickstarter clone, allows people to crowdfund to support their projects or ideas...


##### PS: The following URLs are just the possible routes plan
***

## 1. Hosting on Heroku (06/01/2020, 1 day)

## 2. New account signup, User login, User log out, Demo user login (06/02/2020, 1.5 days)
* Users can sign up, log in, log out
* Users can sign in as Demo User to try this site
* Logged-in users can view their own created projects or backed projects from the profile page (template)
(url: projects/user_id/index)

## 3. Projects basics (06/04/2020, 2.5 days)
* Display IdeaBooster icon on the top of the page, direct to the homepage after clicking it
* Users can view all existing projects from the homepage without logging in

* Users are able to start a project from the homepage then select a category, create a subtitle, select a location, finally verifying age, location, gov ID, and credit card validation. However, only registered users are allowed to save their projects, will direct the user to login page if not logged in, then continue 
(before login url: projects/project_id/new), 
display function button for 'basic' & 'reward'
(after login url: projects/user_id/project_id/new)

* Users (creators) are able to delete their own projects 
(url: projects/user_id/project_id/new)

* Users (creators) are able to edit basic information of their own projects including titles, subtitles, categories, locations, able to upload picture or video, funding goals, launch dates, and durations 
(url: projects/user_id/project_id/edit/basic)

* Users (creators) are able to preview the project details page while editing it 
(url: projects/user_id/project_id/edit/preview)

* Publish the individual project details page as same as the project preview version, then modify the layout of the details page 
(url: projects/project_id/view)

* List all projects to the homepage, but only display the title, adjusted size picture, and creator name 
(url: projects/project_id/view)

* Modify the layout of the site home page for existing projects 
* All users are able to view details of a project by clicking its title or picture from the homepage
* A user (creator) can view his/her created projects list from the profile page

## 4. Project rewards, Backings (06/06/2020, 2 days)
* Users (creators) are able to add rewards to their projects (one reward for each project for now) including titles, pledge amounts, descriptions, estimated delivery dates, reward items, quantities, shipping options, quantity & time limit
(url: projects/user_id/project_id/reward_id/new)
* Users (creators) can edit or delete their rewards without rendering current page(url: projects/user_id/project_id/reward_id/edit)

* Add the 'back' function to each project details page, display the sum of pledge amount, number of backers and the back button (url: projects/project_id/view)
* Link the project reward information to the 'back' page, display all pledge options

* A logged-in user is able to back an existing project by selecting pledge options(will only do one option for now as a demo function), 
(url: projects/project_id/pledge)
then direct this user to the payment page, create a fake credit card payment here as a demo save, 
(url: projects/project_id/pledge/payment) 
update the sum of pledge amount, number of backers from the project details page

* A user can view his/her own backing projects list from the profile page
* Modify the layout of the details 'back' page

## 5. Categories / Discover feature (06/8/2020, 1.5 days)
* The top pledged projects from each category will be published on the homepage, or show projects randomly (maybe...)
* Display all projects to the discover page so that users can search them
* Users are able to select the categories on the homepage checking all projects from the certain category 
(url: category_id/project_id)
* Users can click the explore function from the homepage then select default filter, direct to discover page
(url: discover/)


## 6. Search (06/10/2020, 1.5 day)
* Users can search for projects by inputting partial title keyword from the homepage, then direct users to discover page (url: discover/category_id='?'& xxx_id='?'&...)
* Users can view filtered projects without refreshing current page (Ajax) 
* Users can filter projects by selecting the category, location then select a sort method such as the pledge amount, most backed, most funded, ending date, etc
* Users can choose the optional filters, at the same time updating all filters on the search menu with a delete function for each filter

## 7. Likes (skip)

## 8. Credit card payments (skip)

## 9. Production README (06/11/2020, 0.5 days)

