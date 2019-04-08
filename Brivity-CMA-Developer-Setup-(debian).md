## Installing Dependencies

First you must install the basic packages required:

```bash
sudo apt install nodejs git software-properties-common imagemagick python
```

Install `rvm` to manage your ruby versions:

```bash
sudo apt-add-repository -y ppa:rael-gc/rvm
sudo apt update
sudo apt install rvm
```

At terminal window, click `Edit > Preferences`, select your profile, then under `Command` tab check `Run command as a login shell` and then restart your system.

Install ruby@2.5.3:

```bash
rvm install 2.5.3
```

Install `nvm` to manage your node versions:

```bash
wget -qO- https://raw.githubusercontent.com/creationix/nvm/v0.34.0/install.sh | bash
```

Install node@11.2.0:

```bash
nvm install 11.2.0
nvm  use --default 11.2.0
```

If you get an error saying `command not found: nvm` source your `bashrc` file:

```bash
source ~/.bashrc
```

Install yarn@1.12.3:

```bash
npm install -g yarn@1.12.3
```

Install PostgreSQL@9.6: (Skip if PostgreSQL@9.* installed)

```bash
wget --quiet -O - https://postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -
sudo add-apt-repository "deb https://apt.postgresql.org/pub/repos/apt `lsb_release -sc`-pgdg main"
sudo apt update
sudo apt install postgresql-9.6 libpq-dev
```

Login into psql shell and set the password for the default user `postgres`:

```bash
sudo -u postgres psql postgres

# Set the password
\password postgres

# Exit shell
\q
```

Edit postgres config to user MD5 as the mode of authentication by replacing the entries of `peer` with `md5` in the config file:

```bash
# replace all occurrences of peer with md5
sudo nano /etc/postgresql/9.6/main/pg_hba.conf
```

Restart postgres service:

```bash
sudo service postgresql restart
```

## Project Setup:

Clone the project repository:

```bash
git clone https://github.com/nvntd/brivity-cma
```

Go to the project directory and install the dependencies:

```bash
bundle install

bundle exec figaro install

gem install foreman

yarn install
```

## Database Setup:

Edit the file `database.yml` inside the `config` directory of the project and enter your PostgreSQL credentials.

Setup the DB:

```bash
bundle exec rails db:setup
```

## Run Application Locally

Edit `config/application.yml` with the following keys:

```yaml
MANDRILL_USERNAME: 'BrivityCMA'
MANDRILL_API_KEY: '8OxvED_bVE5r4mdfkKxzKA'
GOOGLE_CLIENT_API_KEY: 'AIzaSyDDV7qiSQAerslwkdQtodqeS_26PTZrkug'
BLUEROOF_API_URL: ''
BRIVITY_API_URL: ''
WALKME_SCRIPT_URL: ''
SLIPSTREAM_LICENSE: '7950-1108-91D1-5743'
RABBITMQ_PATH: 'amqp://brivitycore:6TiRoJmcjniQoY@rabbitmq.brivity-staging.com/brivity'
```

Start the server locally:

```bash
foreman start -f Procfile.dev
```
