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
### https://www.gig-o-matic.com/api/logout - NOT YET IMPLEMENTED

If you're no longer interested in remaining logged in, POST to the logout endpoint. This will invalidate the auth cookie, so will require the login endpoint to be used before future requests.

```
200 = logout OK
401 = authentication failure (e.g. auth token was not valid when trying to log out - agreed that this is weird)
```

## Agenda

### https://www.gig-o-matic.com/api/agenda

In return will come a json structure:
```
{
    "weighin_plans": [info],
    "upcoming_plans": [info],
}
```
where _info_ is a json structure:
```
{
    "gig": gig_info structure,
    "plan": plan_info structure,
}
```
_gig_info_ is a json structure describing the gig:
```
{
    "date": string describing the date of the gig,
    "band": string containing ID of the band, which can be used to get more information through the 'band' endpoint
    "title": string containing title of the gig,
    "time": string containing the call time of the gig, or start time if there is no call time, or empty string if neither is set
    "status": integer containing 0 if the gig status is unconfirmed, or see [here](https://github.com/SecondLiners/GO2/blob/e8c102a87d62ec909c0143b853e5141f258c922d/gig.py#L62) for other status possibilities
    "id": string containing ID of the gig, which can be used to get more information through the "gig" endpoint
}
```
_plan_info_ is a json structure describing the member's plans for the gig:
```
{
    "value": an integer coding the member's availability for the gig. See [here](https://github.com/SecondLiners/GO2/blob/635ec43d7fa1afada51499a7ab5e57b9721e7026/plan.py#L23) for the definitions; _value_ is a zero-based index into this list. 
    "comment": a string containing the member's comments on availability, which may be an empty string
    "section": string containing ID of the section that the player chooses, for members who have indicated that they play in more than one section; for members who play in only one section this will be an empty string
    "feedback_value": for bands that use a secondary feedback menu, this is an integer indexing into the possible values, which can be accessed through the band info endpoint; if there is no secondary menu in use, this is an empty string
    "id": string containing ID of the plan, which can be used to change the value, comment, or section
}
```
return status:
```
200 = request succeeded
401 = authentication failed
404 = unknown endpoint
```

## Bands

### https://www.gig-o-matic.com/api/band/id (COMING SOON)

## Plans

### https://www.gig-o-matic.com/api/agenda (COMING SOON)

### https://www.gig-o-matic.com/api/plan/id
GET with _ID_ set to a plan ID returned in the _plan_info_ part of an agenda _info_ structure

Returns a json structure equivalent to the _plan_ part of an agenda _info_ structure, but without the _id_ parameter

return status:
```
200 = request succeeded
401 = authentication failed
404 = unknown plan ID or attribute
```

### https://www.gig-o-matic.com/api/plan/id/attr/newvalue
PUT with _id_ set to a value from the _plan_ part of an agenda _info_ structure

_attr_ one of \["value","feedback_value","comment","section"]

for "value", _newvalue_ must be an integer indexing the possibilities for _value_

for "comment", _newvalue_ is a string

for "section", _newvalue_ is a section id as returned in the _sections_ part of a _band_ structure

Returns a json structure equivalent to the _plan_ part of an agenda _plan_info_ structure, but does not return the _id_ value (since it's already part of the request).

return status:
```
200 = request succeeded
401 = authentication failed
404 = unknown plan ID or attribute
```