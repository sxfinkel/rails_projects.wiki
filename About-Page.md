Section 1, lecture 17
To create an about page, first create the route in the routes file:

get '/about', to: 'pages#about'

Then define an about action in pages_controller.rb file:
def about
end

Create a new file called about.html.erb in the views/pages folder and fill it in:
<h1>This is the about page</h1>

Then visit the route by going to your application homepage and add in /about to the end of the url