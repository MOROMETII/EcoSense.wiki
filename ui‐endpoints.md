# /login
GET   
_params_: **URL QUERY**( username | mail, password )  
_succes code_: **200**   
_succes message_: **JSON**( "status": ... )   
_error message_: **JSON**( "error": ...)   

# /register
POST   
_params_: **JSON**( username, mail, password )  
_succes code_: **200**   
_succes message_: **JSON**( "status": ... )   
_error message_: **JSON**( "error": ...)   