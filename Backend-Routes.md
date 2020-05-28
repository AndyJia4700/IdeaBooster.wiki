## HTML
* GET / StaticPagesController#root
## API Endpoints
### users
* POST /api/users (sign up)
### session
* POST /api/session (log in)
* DELETE /api/session (log out)
### projects (without log in)
* GET /api/projects (render projects index for the homepage)
* GET /api/projects/:project_id (render details of each projects by id)
### projects (with log in, creator mode located in user's profile) => (after successful post/patch/delete, save url to /api/projects)
* POST /api/projects/:user_id (user creates a project) 
* PATCH /api/projects/:user_id/:project_id (user updates a project)
* DELETE /api/projects/:user_id/:project_id (user deletes a project)
### rewards (without log in)
* GET /api/projects/:project_id/rewards (render rewards for each project by id)
### rewards (with log in, creator mode located in user's profile)=> (after successful post/patch/delete, save below url to /api/projects/:project_id/rewards)
* POST /api/projects/:user_id/:project_id/rewards (user creates his/her own project reward)
* PATCH /api/projects/:user_id/:project_id/rewards/:reward_id (user creates his/her own project reward)
* DELETE /api/projects/:user_id/:project_id/rewards/:reward_id (user updates his/her own project reward)
### backers
* GET /api/projects/:user_id/:backer_id (render all backed projects for user(backer))
### categories (for search features, but I might use AJAX here so this is not really necessary)
* GET /api/discover/categories (render all categories)
* GET /api/discover/categories/:category_id (render a category by id then render every projects from this category)
### loactions (for search features, but I might use AJAX here so this is not really necessary)
* GET /api/discover/locations (render all locations)
* GET /api/discover/locations/:location_id (render a category by id then render every projects from this location)



