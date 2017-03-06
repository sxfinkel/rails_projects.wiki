#To run 
rails s -b $IP -p $PORT

#git
git config --global user.name "Susans Finkel"
git config --global user.email "susan.finkel@outlook.com"
git init

#to add all files
#git add -A

git remote add origin git@github.com:sxfinkel/rails_projects.git
git push -u origin master

#pages
1. create a new page under pages folder
2. add to pages controller - example -  
def help
end
3.add to the routes.rb filesget '/help', to: 'pages#help'


