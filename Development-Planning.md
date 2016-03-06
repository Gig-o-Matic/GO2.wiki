This is the punch list of new features under construction (or at least consideration). Also look at the 'issues' list.

## Forums
* ~~reimplement 'comments' as per-gig forum~~
* ~~add forums to view all per-gig comments~~
    * hide archived gigs from forum
* ~~add forum topics not linked to a gig~~
    * add description for topics to be displayed on the topic page
* ~~implement pinning~~
    * ~~of topics to the top of a forum~~
    * ~~of posts to the top of a topic~~
* ~~implement public forums~~
    * ~~build admin page to add/delete forums~~
* contents
    * escape HTML
    * add embedding of pictures like band pages do?
* admin stuff
    * build ui for deleting topics/posts
    * make sure superuser has access to all band forums/topics
    * clean up forum page UI
* band admin stuff
    * ~~let band admins disable forums for their bands (but public forums still available)~~
* email stuff
    * email members when
        * a new post appears in any topic (option)
        * a new post appears in any topic I've previously posted to (option)
        * a new topic appears in my bands or any public forum (option)
    * provide link to gig, topic
    * look at email entry - email topics/posts to forums


## Email
* implement queueing/digest
    * for every member, implement a single text document for content and a list of subjects
        * append as new stuff comes up - add an <href #> for indexing?
        * construct a table-of-contents from the list of subjects
    * want to deal with HTML mail or just plain text for now?
    * make receiving a digest the default?
* ~~add gig yes/no links in gig email so one click registers whether you can do it~~
    * ~~implement handlers for special urls encoding the gig id, the user id, and the response. Is there a secure way to do this? Just stringing together the user ID and the gig ID doesn't seem so - anyone could mess with it. Maybe there's a way to encode it with some code that's secret to the app? (But it's in github...so the secret needs to be unique, in the database, with an admin page) - http://bityard.blogspot.com/2010/10/symmetric-encryption-with-pycrypto-part.html~~

## Reminding
* think about reminder emails to members who haven't registered?
* think about 'points' system or tracking time-to-response? post 'top 10' and/or 'bottom 10' statistics?