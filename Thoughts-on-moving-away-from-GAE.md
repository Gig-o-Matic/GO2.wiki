http://mikelev.in/2013/10/figuring-out-python-webapp2-and-wsgi-on-and-off-the-gae/

Conversation with Ben Klang:
I go back and forth. On the one hand, there are so many new tools that could make for a nicer user experience, easier extension, etc. and I would not be averse to just throwing current Gig-o out the window and starting over. I've done it before.

Curious: was GO1 near feature parity with GO2? How long did the rewrite take you, to the point where people used it?


GO2 does much more than GO1. The first version did not support multiple bands for a member - in fact, it didn't handle multiple bands at all. If other bands wanted to use it, they had to install it on their own server and it wasn't easy. GO1 didn't do any email notifications, there was only a basic "can be there / can't be there", no calendar feed, no concept of occasional members, no way to invite others (you had to just go and sign up), etc. It was way better than using a spreadsheet - google sheets wasn't even around - but it was pretty basic. (The code is here if you feel brave.)

TImewise with GO2, looks like the first commit was 8/24/13 and I started with beta-testers around 11/1. So two months. The first version handled multiple bands and multiple bands for a member, email, etc.

On the other hand, the GAE/WebApp2/NDB/Jinja/Bootstrap stack has been *completely* bulletproof - seriously, in many years of running it I have never encountered a single problem with any of the structure. There's value in that - when I look at what our engineers go through today with the pile of libraries that go into our application, it seems pretty nice to stay where we are.

This is why I’d advocate for something like Heroku. It’s almost identical in concept to AppEngine: no servers to manage, just deploy your app to them and they run it. I think their basic tier starts at $7/mo.  The main advantage over GAE is that we can use *any* development framework/tools we want, and data is stored in Postgres, both of which make development a lot easier. It’s also more future-proof since it’s “just a normal app” that can run anywhere, rather than an app which can only run on GAE. 

Makes sense. GAE was the easiest option at the time, but Heroku looks great. I don't think there's all that much aside from the database that we'd necessarily have to change - the task queue system, I guess.

It looks like ndb is pretty closely tied to Google App Engine’s “standard” platform.  I don’t think we’ll have the option to stay on ndb if we move. Even if we go to GAE’s “flexible” platform, ndb is not supported there.  I think what we would need to do is write something that exports the ndb data in a way that we can import it into a regular SQL engine.  Your idea of moving the data between two ORMs is probably the easiest path.

Yeah, NDB is easy but I have often felt like I was jumping through hoops because I couldn't do "real" queries. The app engine console lets you export data - I've done it before, a while back.

Oh, the gig-o does also use the document-based database, too, for storing archived gigs. Shouldn't be a giant deal to migrate it. That's the only way to do a full-text search - NDB doesn't support it - but I didn't end up implementing the search anyway. 
Money-wise, the GAE-version costs between $.10 and $.15 per day to run - mostly because of all the database reads associated with the awful way I implemented the calendar feed (new strategy on-deck for implementation). I've been shelling out the $3/month. If it ends up more than that, we can figure out how to get a grant from the Honk! committee, or ask the bands to kick in - both Honk! and various bands have offered along the way.
I'll ask my pals at the Honk! committee if they'd kick in to fund Heroku. 

If we wanted to step into this, how would you do it? Build a version using sqlalchemy or something as the ORM, still inside the GAE dev environment? Then try to run it outside the GAE environment?

We would need to find out if we can use sqlalchemy inside GAE. I’m not sure it’s supported, or where we could save the data.

Hm. I assume (probably wrongly?) that we can run a hybrid locally - have sqlalchemy talk to a server on my own machine while running in the dev environment. It wouldn't run on the google server, but would let us develop the ORM piece - once that's working, it can all just move to heroku. Right?

So I'm all for this. I'd like to finish working on the move to bootstrap4 (which isn't that important but has just been on my mind for a while). Do you want to look at ORM tools and pick one to start playing with?

Thanks, Ben. It's pretty exciting.