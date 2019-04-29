Install Heroku CLI:

```bash
# mac
brew install heroku

# debian
sudo snap install --classic heroku
```

Login into heroku using Brivity credentials:

```bash
heroku login
```

Add the CRM environments in your local repository:
```bash
# Web staging environments
heroku git:remote -r acceptance -a brivity-acceptance
heroku git:remote -r staging -a brivity-staging
heroku git:remote -r review-1 -a brivity-review-1
heroku git:remote -r review-2 -a brivity-review-2

# API staging environment
heroku git:remote -r partner-test -a brivity-partner-test

# Production environment
heroku git:remote -r production -a brivity
```