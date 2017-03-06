http://guides.rubyonrails.org/routing.html

root_path	GET	/	
pages#home

about_path	GET	/about(.:format)	
pages#about

help_path	GET	/help(.:format)	
pages#help

todos_path	GET	/todos(.:format)	
todos#index

POST	/todos(.:format)	
todos#create

new_todo_path	GET	/todos/new(.:format)	
todos#new

edit_todo_path	GET	/todos/:id/edit(.:format)	
todos#edit

todo_path	GET	/todos/:id(.:format)	
todos#show

PATCH	/todos/:id(.:format)	
todos#update

PUT	/todos/:id(.:format)	
todos#update

DELETE	/todos/:id(.:format)	
todos#destroy

