## Dumping from Prod
This should be done regularly just to have a backup in case something goes terribly wrong. Command is as follows:
```
pg_dump -h ${HOST} -p ${PORT} -U tcf_django tcf_db > ${FILE_NAME}
```

`HOST` and `PORT` you can find in our secrets document, or by logging into our DigitalOcean account directly. `FILE_NAME` can be whatever you want; typical format is just the date e.g. `sept25.sql`. You'll also be prompted to input a password for the `tcf_django` user, which you can also find in the same places as the other secrets.

Also note: as of September 25, we still have unnecessary silk logging records in our prod DB from March when we forgot to turn off logging in prod. Should revisit that eventually<sup>*TM*</sup> but it probably doesn't matter too much for now. The dumps will also have a lot of irrelevant session information, but I don't think that's much of an issue.

## Scuffed Data Manipulation Method
In the past, our dev site on Heroku used the same database as our prod site on Google App Engine, so we were able to simply use Heroku shell for convenience to run the Django shell to query our most recent data. However, because this is really bad practice, we decoupled the two. This unfortunately means that we can't use the dev Heroku shell anymore.

Additionally, as it turns out, Google App Engine doesn't let you SSH into their "Standard Environment" instances. This leaves us two options, which are both pretty bad but work: either do an SQL dump from DigitalOcean directly and load it into your local environment, or do what *I* did, which is to simply spin up an entirely *new* Heroku deployment that is **EXCLUSIVELY** to be used for DB access. Seriously, the site doesn't even work because I didn't bother setting up `ALLOWED_HOSTS` — all I use it for is the Django shell that's hooked up directly to our prod DB. Anyways, if you need a quick-and-dirty way to access our prod data, I recommend you do the same.