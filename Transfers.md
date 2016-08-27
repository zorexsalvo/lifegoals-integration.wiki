# COINS Integration
***
### METHOD: POST
BODY:
* access_token (sender)
* amount
* target_address (receiver) 

RESPONSE:  
{    
"transfer":    
        {    
        "id":"1b",    
        "account":"2a",    
        "amount":"0.00010000",    
        "target_address":"address",    
        "payment": "e539a",    
        "exchange": "BTC-PHP",    
        "status":"success",    
        "created_at":"2014-08-28T12:11:36.938Z"    
        }    
}    

***
# UnionBank Integration
***
### METHOD: POST
BODY:
* amount
* source_address
* target_address
* transaction_id

RESPONSE:  
{    
  "status": "S",    
  "channel_id": "UHACK_0089",    
  "error_message": "",    
  "confirmation_no": "T00000010273",    
  "transaction_id": "ZOREXSALVO3"    
}    
