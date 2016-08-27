# COINS Integration
***
### METHOD: POST
BODY:
* access_token
* type ='COINS' 

RESPONSE:  
{    
   "name": "Account Name",    
   "total_received": "100.00",    
   "currency": "PBTC",    
   "default_address": "1234",    
   "balance": "100.00",    
   "id": "ABC",    
   "pending_balance": "2000.00"    
}    

***
# UnionBank Integration
***
### METHOD: POST
BODY:
* account_no
* type ='UBANK' 

RESPONSE:  
{  
   "status": "ACTIVE",    
   "current_balance": "132557.0000",    
   "currency": "PHP",    
   "avaiable_balance": "132557.0000",    
   "account_name": "UBP 000000014141",    
   "account_no": "000000014141"    
}    
