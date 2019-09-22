### Request
POST https://habr.com/json/vote/ 

### Fields
* ti - is a post id
* tt - always? 2
* v - 1 for a positive and -1 for negative

Example: ti=468361&tt=2&v=1

### Possible result
```json
{
"score":"+13",
"votes_count":"17",
"charge_string":"You&nbsp;have <strong>5<\/strong> votes for&nbsp;karma and&nbsp;posts, and also <strong>14<\/strong> votes for comments",
"sign":"positive",
"votes_count_plus":"15",
"votes_count_minus":"2",
"is_positive":"1",
"messages":"ok"
}
```

```json
{
"score":"–4",
"votes_count":"4",
"charge_string":"You&nbsp;have <strong>3<\/strong> votes for&nbsp;karma and&nbsp;posts, and also <strong>14<\/strong> votes for comments",
"sign":"negative",
"votes_count_plus":"0",
"votes_count_minus":"4",
"is_negative":"1",
"messages":"ok"
}
```