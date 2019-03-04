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
heroku git:remote -r acceptance -a brivity-acceptance
heroku git:remote -r staging -a brivity-staging
heroku git:remote -r partner-test -a brivity-partner-test
heroku git:remote -r production -a brivity
```