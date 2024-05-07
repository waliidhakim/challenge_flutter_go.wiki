# Login system
## Logging in
How to log in :
`POST /user/login`
```json
{
  "password": "123456789",
  "phone": "0123456780"
}
```
This will set the JWT in the response HTTP cookie (might change latter if Flutter needs something different).

## Checking for logged in status
When a request is made, the user gives the server his JWT Token through his HTTP cookie, we get that token and do the basic JWT stuff to check for the validity of his token.
This is all done if the route is protected with the following middleware.

# New middleware for requiring auth
## Usage 
Place this `middlewares.RequireAuth` in the middle of a route between the path and the controller
```go
router.DELETE("/user/:id", middlewares.RequireAuth, controllers.UserDelete)
```
# Role check in controller
## Checking functions 
To check is the user is an admin
```go
roleCheck.IsAdmin(context *gin.Context)
```
To check if the targeted user (eg: DELETE /user/:id) is also the user making the request
```go
roleCheck.IsAccountOwner(context *gin.Context, userId interface{})
```
To check for both (the most useful one since admins have all rights and the user can still have actions on his account)
```go
roleCheck.IsAdminOrAccountOwner(context *gin.Context, userId interface{})
```
## Usage
In this exemple we return an HTTP error if the user doesnt have the rights to perform an action on that route. Only the admin or the account owner can delete his account.
```go
func UserDelete(context *gin.Context) {
	id := context.Param("id")
	if !roleCheck.IsAdminOrAccountOwner(context, id) {
		context.Status(http.StatusUnauthorized)
		return
	}
	initializers.DB.Delete(&models.User{}, id)
	context.Status(http.StatusOK)
}
```