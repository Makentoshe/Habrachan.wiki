# HabrApi

## Log in using cookies
GET https://habr.com/en/auth/login/   
Redirects to GET https://account.habr.com/login/?state={state}&consumer={consumer}&hl={hl}  
Queries: 
* state - query token received from https://habr.com/en/auth/login/ request
* consumer - if not specified it will be "default". Also can be "habr" or "toster".
* hl - can be "en_US" or "ru_RU". 

POST https://account.habr.com/ajax/login/  
Request performs a logging in. Returns an acc_sess_id cookie 

## All posts in a row

GET https://habr.com/{language}/rss/all/ - returns an xml

{language} - can be "ru" or "en"

## Get specifying post

https://habr.com/{language}/rss/post/{id}/

{language} - can be "ru" or "en"

{id} - integer type represents a post id

## Api version
GET https://habr.com/api/v1/version  
{"version":1.1,"server_time":"2019-09-22T16:13:40+03:00"}

## Api version alert
GET https://habr.com/api/v1/version/app/android