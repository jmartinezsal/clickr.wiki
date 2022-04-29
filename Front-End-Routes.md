# Front-End Routes

## <code> / </code>
This will be the home page (home page will differ if user is logged in or not)
* GET - /

## <code>/signup: </code>
Allows for new users to signup on the website.

* GET - /signup
* POST - /signup

## <code>/login: </code>
Allows current users to login and brings them to the /explore page. There will also be a demo user button which signs a user up with random credentials and signs them in for the purpose of quickly demoing the website.

* GET - /login
* POST - /login

## <code>/photos </code>
All the photos from the current day will be shown in this page.  Anyone can click on the photos of this page and will be directed to the specific /photos/:id
* GET - /photos

## <code>/photos/:id </code>
The specific photo page will be shown 
* GET - /photos/:id
* POST - /photos/upload
* PUT - /photos/:id/edit
* DELETE - /photos/:id/delete

## <code>/albums</code>
* GET - /albums

## <code>/albums/:id </code>
* GET - /albums/:id
* POST - /albums/create 
* PUT - /albums/:id/edit
* DELETE - /albums/:id/delete
