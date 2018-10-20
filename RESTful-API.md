# REST api documentation

## Authorization
The Gig-o uses cookies for authorization - it's maybe old-school but we get it for free from the WebApp2 framework. Eventually it would be straightforward to move to JWT or something modern.

### https://www.gig-o-matic.com/api/authenticate
POST with two parameters:
email: the user's email
password: the users's password

In return, one cookie will be returned, which can be found in the body in the 'set-cookie' parameter.
```
auth=<the authentication key>
```

return status:
```
200 = authentication OK
401 = authentication failure
```

In future calls, include the authentication key as a 'set-cookie' parameter in the header:
```
auth=<the key>
```

### https://www.gig-o-matic.com/api/agenda

In return will come a json structure:
```
{
    "weighin_plans": [<plan>],
    "upcoming_plans": [<plan>]
}
```
where <plan> is a json structure:
```
{
    "date": "2018/11/01 00:00",
    "band": "ag9kZXZ-Z2lnLW8tbWF0aWNyIwsSBEJhbmQiCGJhbmRfa2V5DAsSBEJhbmQYgICAgMDugQoM",
    "title": "baboom",
    "time": "6:00pm",
    "id": "ag9kZXZ-Z2lnLW8tbWF0aWNyMwsSBEJhbmQiCGJhbmRfa2V5DAsSBEJhbmQYgICAgMDugQoMCxIDR2lnGICAgIDAp4wKDA"
}
```
return status:
```
200 = request succeeded
401 = authentication failed
404 = unknown endpoint
```