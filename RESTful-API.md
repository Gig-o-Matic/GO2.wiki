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
auth=<the authentication key>
```

### http://www.gig-o-matic.com/api/logout (NOT YET AVAILABLE)

Hit the logout endpoint to log out of the gig-o-matic. This will invalidate the authorization cookie.

return status:
```
200: logout successful
401: authentication failed (the cookie does not correspond to an active session)
```

### https://www.gig-o-matic.com/api/agenda

In return will come a json structure:
```
{
    "weighin_plans": [plan],
    "upcoming_plans": [plan]
}
```
where _plan_ is a json structure:
```
{
    "date": string describing the date of the gig,
    "band": string containing ID of the band, which can be used to get more information through the 'band' endpoint
    "title": string containing title of the gig,
    "time": string containing the call time of the gig, or start time if there is no call time, or empty string if neither is set
    "id": string containing ID of the gig, which can be used to get more information through the "gig" endpoint
}
```
return status:
```
200 = request succeeded
401 = authentication failed
404 = unknown endpoint
```