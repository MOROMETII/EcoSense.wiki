# /health
GET  
_params_: **NONE** _succes code_: **200** _succes message_: **JSON**( "status": "ok", "model": "LSTM classifier" )  
_error message_: **JSON**( "status": "error", "message": "Model not loaded" )  

# /labels
GET  
_params_: **NONE** _succes code_: **200** _succes message_: **JSON**( "0": "Low", "1": "Normal", ... )  
_error message_: **JSON**( "error": "Internal server error" )  

# /predict/socket
POST  
_params_: **JSON**( "socket_id": string, "history": [ { "kwh": float, "temp_ambient": float, "humidity": float, "windows_open": int, "timestamp": string }, ... ] )  
_succes code_: **200** _succes message_: **JSON**( "socket_id": ..., "label_id": ..., "label_name": ..., "confidence": ..., "insight": ..., "all_probs": { ... } )  
_error message_: **JSON**( "error": "Missing feature(s) in history rows" )  

# /predict/batch
POST  
_params_: **JSON**( [ { "timestamp": string, "room_id": string, "socket_id": string, "kwh": float, "temp_ambient": float, "humidity": float, "windows_open": int }, ... ] )  
_succes code_: **200** _succes message_: **JSON**( "count": int, "predictions": [ { "timestamp": ..., "socket_id": ..., "predicted_label_id": ..., "predicted_label_name": ..., "confidence": ..., "insight": ... }, ... ] )  
_error message_: **JSON**( "error": "Could not parse rows into a dataframe" )  

# /predict/file
POST  
_params_: **MULTIPART FORM**( "file": CSV )  
_succes code_: **200** _succes message_: **JSON**( "filename": string, "count": int, "label_summary": { "LabelName": count }, "predictions": [ ... ] )  
_error message_: **JSON**( "error": "Missing column(s) in CSV" )  

# /register
POST  
_params_: **JSON**( username, mail, password )  
_succes code_: **200** _succes message_: **JSON**( "status": ... )  
_error message_: **JSON**( "error": ... )  

# /login
GET  
_params_: **URL QUERY**( username | mail, password )  
_succes code_: **200** _succes message_: **JSON**( "status": ... )  
_error message_: **JSON**( "error": ... )  

# /
GET  
_params_: **NONE** _succes code_: **200** _succes message_: **HTML**( Index Page )  
_error message_: **NONE** ---

## Error Handling

| HTTP Code | Error JSON | Description |
| :--- | :--- | :--- |
| 404 | `{"error": "Endpoint not found."}` | The requested URL is incorrect. |
| 405 | `{"error": "Method not allowed."}` | Incorrect HTTP Verb used (e.g. GET instead of POST). |
| 500 | `{"error": "Internal server error.", "detail": "..."}` | Unexpected server failure. |
"""