USERS

column name	data type	details
id	integer	not null, primary key, unique
first_name	string	not null, index
last_name	string	not null, index
email	string	not null, index, unique
role	string	not null
about_me	text	
pronouns	string	
password_digest	string	not null
session_token	string	not null, index, unique
created_at	datetime	not null
updated_at	datetime	not null