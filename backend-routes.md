# Backend Routes

# HTML
* ```GET/``` ```StaticPagesController#root```

# API Endpoints 

### **users**
* ```GET /api/users``` - gets user information for all displayed teaTimes
* ```GET /api/users/:id``` - returns information on single user
* ```POST /api/users``` - sign up

### **session**
* ```POST /api/session``` - log in 
* ```DELETE /api/session``` - log out

### **teaTimes**
* ```GET /api/teaTimes``` - list of all teaTimes
* ```GET /api/teaTimes/:id``` - return single teaTime
* ```POST /api/teaTimes``` - creates teaTime
* ```PATCH /api/teaTimes/:id``` - edit a teaTime
* ```DELETE /api/teaTime/:id``` - remove a teaTime

### **Reviews**
* ```GET /api/users/:id/reviews``` - shows all reviews a user had made
* ```GET /api/users/:id/reviews``` - how to show reviews for a certain host???
* ```POST /api/reviews``` - creates a review
* ```GET /api/reviews/:id``` - return single review
* ```PATCH /api/reviews/:id``` - edit a review
* ```DELETE /api/reviews/:id``` - remove a review

## Questions
* maybe more nested routes for the user/host - to show events they'd held previously?
  * GET /api/users/:id/history - gets a list of current and previous teatimes?
    * then I'd have to store previous teaTimes



