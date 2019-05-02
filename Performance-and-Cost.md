For years, the gig-o-matic cost about $2 per month to run. Usually less. But suddenly, the April bill was for $20. I started digging in and found that "frontend instance hours," which had been below the 28 hour/day free tier, were suddenly much higher, and at $.05/hour, 20 extra hours/day were costing more than $1. I went back and found the day when the increase in instance-hours started, and the code I checked in that day, hilariously, had a comment about "increased efficiency."

The BABAM! group has more than 150 members in a dozen sections. When loading the band info page, the gig-o was fetching the list of members and sorting them by section, then fetching the member objects and delivering all of it to the front-end. This was taking long enough that the single request that managed all of it was timing out. I rewrote the front-end so that instead of requesting everything at once, it ajax'ed by section. The main page would show up, and the sections would fill in a bit at a time. Nothing would be doing so much work, and nothing would time out. Worked great.

But, now instead of one request, I was sending a request for each section, all at the same time. This woke up the scaling engine. There's a request queue, and if requests are sitting in there too long, or if there are too many requests in the queue, another instance will be launched. And when an instance is launched, it stays awake for at least 15 minutes. And, if the engine notices that it's launching instances all the time, it will create instances that it doesn't need, so that when a bunch of requests come in there's already an extra instance "warmed up."

When you look at the gig-o requests, though, most of the time it's zero. But BABAM! (and a few other large bands) were now coming in with enough parallel requests to cause 2 or 3 instances to be running all the time. And we were being charged. Boo.

So, here are the parameters I messed with in order to try to get back to where we were:

1) I changed the front-end code so that instead of requesting all of the sections at the same time, they'd be requested one at a time. The second one isn't requested until the first one returns, etc. This makes the loading slower, obviously, but it doesn't matter - it's usually faster than you can scroll down and see anyway.

2) I changed two parameters in app.yaml:

automatic_scaling:
  min_pending_latency: 60ms
  max_concurrent_requests: 40

This means that we're OK accepting a latency of 60ms before the scaling engine needs to think about a new instance - the default is 30ms. We're also OK with 40 requests in the queue - the default before a new instance is brought up is only 8.

BUT - these two things didn't really make a dent. Here's the big one:

automatic_scaling:
  max_idle_instances: 1

This says: no matter how much traffic you think might show up, don't make (and don't bill me for) more than one instance sitting around idle. So now instead of ~2 instances running all the time (meaning ~40 front-end instance hours) there's only one, so ~24 instance hours. Occasionally a new instance might fire up if there are a spate of requests, but the engine won't keep more than one around just in case.

After this change, the daily rent dropped back from ~$1/day to $0.10/day.

I had never thought about or played with the scaling engine before. I have people complaining about performance occasionally, which has pushed me to implement things asynchronous task queues for email, and incremental page loading like described above. I think, for now, I'd rather keep it cheap enough to be free than to boost performance, but clearly we can make that trade-off differently if we need to. There are ~1500 people using the gig-o, which is nothing in the scheme of things - more efficient code should be able to keep everyone happy.


20190502
I noticed that there were days when we were up to three instances - May 1 2019, for one. So I increased the max latency to 100ms in app.yaml, and limited total instances to 2.

see: https://cloud.google.com/appengine/docs/standard/python/config/setting-autoscaling-params-in-explorer

To see the app settings:
https://cloud.google.com/appengine/docs/admin-api/reference/rest/v1/apps.services.versions/get?apix_params=%7B%22name%22%3A%22apps%2Fgig-o-matic%2Fservices%2Fdefault%2Fversions%2F1%22%2C%22view%22%3A%22BASIC%22%7D
