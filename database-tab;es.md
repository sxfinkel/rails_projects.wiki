#Create 
rails generate migration create_todos

#updated migrated table
t.string :name
t.text :description

#migrate table
rails db:migrate

#console
rails console command brings you to the console

#model name
todo.rob, class definition - TOdo