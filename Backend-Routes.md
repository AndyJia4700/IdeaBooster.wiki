## HTML
* GET / StaticPagesController#root
## API Endpoints
### users
* POST /api/users (sign up)
### session
* POST /api/session (log in)
* DELETE /api/session (log out)
### projects (without log in)
* GET /api/projects (render all projects index)
* GET /api/projects/:project_id (render details of each projects by id)
### projects (with log in, creator mode located in user's profile) => (after successful post/patch/delete, save url to /api/projects)
* POST /api/projects(user creates a project) 
* PATCH /api/projects/:project_id (user updates a project)
* DELETE /api/projects/:project_id (user deletes a project)
### rewards (without log in)
* GET /api/projects/:project_id/rewards (render rewards for each project by id)
### rewards (with log in, creator mode located in user's profile)=> (after successful post/patch/delete, save below url to /api/projects/:project_id/rewards)
* POST /api/projects/rewards (user creates his/her own project reward)
* PATCH /api/projects/rewards/:reward_id (user creates his/her own project reward)
* DELETE /api/projects/:user_id/:project_id/rewards/:reward_id (user updates his/her own project reward)

### categories & loactions (for discover features)
* GET /api/projects/categories?{} (query strings, not sure how to set up yet)
* GET /api/projects/locations?{} (query strings, not sure how to set up yet)



