# REST api documentation

## Authorization
The Gig-o uses cookies for authorization - it's maybe old-school but we get it for free from the WebApp2 framework. Eventually it would be straightforward to move to JWT or something modern.

### https://www.gig-o-matic.com/api/authenticate
POST with two parameters:
```
email: the user's email
password: the users's password
```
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
### https://www.gig-o-matic.com/api/session
POST with no paramters

This call returns 200 if there is an active session for the current user, 401 otherwise.

return status:
```
200 = authentication OK
401 = authentication failure
```

### https://www.gig-o-matic.com/api/logout

If you're no longer interested in remaining logged in, POST to the logout endpoint. This will invalidate the auth cookie, so will require the login endpoint to be used before future requests.

```
200 = logout OK
401 = authentication failure (e.g. auth token was not valid when trying to log out - agreed that this is weird)
```
## Member

### https://www.gig-o-matic.com/api/member/id
GET with _id_ set to a member ID

Returns a json structure describing the member:
```
{
    "display_name": name of the member to display (e.g. nickname if set, otherwise name)
}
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
    "band": simple_band_info structure
}
```
_gig_info_ is a json structure describing the gig:
```
{
    "date": string describing the date of the gig,
    "enddate": string describing the end date of the gig, if any
    "band": string containing ID of the band, which can be used to get more information through the 'band' endpoint
    "title": string containing title of the gig,
    "time": string containing the call time of the gig, or start time if there is no call time, or empty string if neither is set
    "status": integer containing 0 if the gig status is unconfirmed, or see [here](https://github.com/SecondLiners/GO2/blob/e8c102a87d62ec909c0143b853e5141f258c922d/gig.py#L62) for other status possibilities
    "is_private": boolean describing whether gig should be hidden from public access
    "rss_description": string containing the description of the gig for RSS feeds
    "band": string containing ID of the band, which can be used to get more information through the "band" endpoint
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
_simple_band_info is a json structure describing the band:
```
{
    "name": a string containing the name of the band
    "shortname": a string containing the short name of the band, if set, otherwise empty string
}
```
return status:
```
200 = request succeeded
401 = authentication failed
404 = unknown endpoint
```

## Bands

### https://www.gig-o-matic.com/api/bands
GET

Returns a list of json structures describing the bands to which the current member belongs, as described in the *band* endpoint below
return status:
```
200 = request succeeded
401 = authentication failed
```

### https://www.gig-o-matic.com/api/band/id
GET with _id_ set to a band ID e.g. returned in the _gig_info_ part of an agenda _info_ structure

Returns a json structure describing the band:
```
    "name": string containing the band of the band
    "shortname": string containing the "short name" of the band
    "description": string containing the description of the band
    "plan_feedback": if the band uses the secondary feedback popup, this is the set of options as a list of strings
    "simple_planning": true if the band uses "simple planning" which requires only plan values 1, 3, and 5
    "sections": a list containing _section_ descriptions
    "is_confirmed": a boolean describing whether the member has been confirmed as a member of the band
    "is_multisectional": a boolean describing whether the member plays in more than one section of the band
    "default_section": an id indicating the default section the member plays in
    "is_occasional": a boolean describing whether the member is occasional
    "hide_from_schedule": a boolean describing whether the member wishes to hide gigs from this band from the schedule
    "color": and int which is a zero-based index into a list of colors found in colors.py, used to distinguish bands from each other on the agenda page
```
where a _section_ description is a structure:
```
    "name": string containing the name of the section
    "id": id of the section which can be used to reference it in other endpoints
```
return status:
```
200 = request succeeded
401 = authentication failed
404 = unknown band ID or attribute
```
### https://www.gig-o-matic.com/api/band/members/id
GET with _id_ set to a band ID e.g. returned in the _gig_info_ part of an agenda _info_ structure

Returns a json structure a list of member info structures e.g. returned by the member api
```
200 = request succeeded
401 = authentication failed
404 = unknown band ID or attribute
```

## Gigs

### https://www.gig-o-matic.com/api/gig/id
GET with _id_ set to a gig ID e.g. returned in the _gig_info_ part of an agenda _info_ structure

Returns a json structure:
```
    "status": an integer describing the status of the gig as defined [here](https://github.com/SecondLiners/GO2/blob/2106332d7b63fcb20f58b270cbe1349513c68ede/gig.py#L64)
    "title": string containing the title of the gig
    "calltime": string containing the call time of the gig.
    "paid": string containing whatever is in the gig's "pay info" field
    "setlist": string containing whatever is in the gig's "setlist" field
    "band": string containing the id of the band, which can be used to reference the band in other endpoints
    "contact": string containing the id of the contact if there is one - this is an id that can be used with other endpoints
    "settime": string containing the gig's set time
    "details": string containing whatever is in the gig's "details" field
    "address": string containing whatever is in the gig's "address" field
    "date": string representing the date of the gig
    "is_in_trash": true if the gig has been put in the trash
    "postgig": string containing whatever is in the gig's "post-gig plans" field
    "endtime": string containing the gig's end time
    "dress": string containing whatever is in the gig's "dress" field
    "leader": string containing the name of the leader as set in the gig's "leader" field. NOT a member id.
```
return status:
```
200 = request succeeded
401 = authentication failed
404 = unknown plan ID or attribute
```
### https://www.gig-o-matic.com/api/gig/plans/id
GET with _id_ set to a gig ID e.g. returned in the _gig_info_ part of an agenda _info_ structure

Returns a json structure which is a list of objects:
```
   "the_member_key": string containing id of member
   "the_member_name": string containing the member's display name (name, or nickname if there is one)
   "the_plan": equivalent to the _plan_ part of an agenda _info_ structure
```

return status:
```
200 = request succeeded
401 = authentication failed
404 = unknown plan ID or attribute
```



## Plans

### https://www.gig-o-matic.com/api/plan/id
GET with _id_ set to a plan ID e.g. returned in the _plan_info_ part of an agenda _info_ structure

Returns a json structure equivalent to the _plan_ part of an agenda _info_ structure, but without the _id_ parameter

return status:
```
200 = request succeeded
401 = authentication failed
404 = unknown plan ID or attribute
```

### https://www.gig-o-matic.com/api/plan/id/attr/newvalue
PUT with _id_ set to a value from the _plan_ part of an agenda _info_ structure

_attr_ one of \["value","feedback_value","section"]

for "value" or "feedback_value", _newvalue_ must be an integer indexing the possibilities for _value_

for "section", _newvalue_ is a section id as returned in the _sections_ part of a _band_ structure

return status:
```
200 = request succeeded
401 = authentication failed
404 = unknown plan ID or attribute
```

### https://www.gig-o-matic.com/api/plan/id/attr
POST with _id_ set to a value from the _plan_ part of an agenda _info_ structure

_attr_ one of \["comment","value","feedback_value","section"]

The new value of the attribute is passed in the body of the request, with the key set to the name of the _attr_. For example, the parameter "comment" in the body with value of "this is some comment" will set the comment to that string.

return status:
```
200 = request succeeded
400 = error in the message (usually the new value isn't found in the body)
401 = authentication failed
404 = unknown plan ID or attribute
```

