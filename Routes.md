# Routes

## API Endpoints
### users
* `GET api/users` - For sharing charts with other users
* `POST api/users` - Sign Up

### session
* `POST api/session` - For logging in
* `DELETE api/session` - For logging out

### datasets
* `GET api/datasets` - Show all current user's datasets
* `POST api/datasets` - Add new dataset
* `DELETE api/datasets/:id` - Deletes specific dataset

### charts
* `GET api/charts` - Show all of current users's charts
* `GET api/charts/:id` - Show one chart
* `POST api/charts` - Add new chart
* `DELETE api/charts/:id` - Delete chart

### shares
* `POST api/charts/:id/shares` - Add new share to a chart

***

## Frontend Routes
* `/` - Redirects to dataset view for logged in users -- otherwise renders login page
* `/signup`
* `/datasets` - dataset view
* `/datasets/new` - add new dataset
* `/charts/new` - add new chart
* `/charts` - view all current user's charts
* `/charts/:id` - view specific chart
* `/charts/:id/share` - share specific chart
