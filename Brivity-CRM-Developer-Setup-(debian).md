# Brivity Core

## Developer Setup (debian)

### Dependencies

First you must install the basic packages required:

```bash
sudo apt install nodejs git software-properties-common imagemagick python
```

Install `rvm` to manage your ruby versions:

```bash
sudo apt-add-repository -y ppa:rael-gc/rvm
sudo apt-get update
sudo apt-get install rvm
```

At terminal window, click `Edit > Preferences`, select your profile, then under `Command` tab check `Run command as a login shell` and then restart your system.

Install ruby@2.4.2:

```bash
rvm install 2.4.2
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

Install PostgreSQL@9.4:

```bash
sudo add-apt-repository "deb https://apt.postgresql.org/pub/repos/apt `lsb_release -sc`-pgdg main"
wget --quiet -O - https://postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -
sudo apt update
sudo apt-get install postgresql-9.4 libpq-dev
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
sudo nano /etc/postgresql/9.4/main/pg_hba.conf
```

Restart postgres service:

```bash
sudo service postgresql restart
```

Install the other needed programs:

```bash
# Oracle JDK 8
sudo add-apt-repository ppa:webupd8team/java 
sudo apt install oracle-java8-installer oracle-java8-set-default

# ElasticSearch
wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo apt-key add -
echo "deb https://artifacts.elastic.co/packages/6.x/apt stable main" | sudo tee -a /etc/apt/sources.list.d/elastic-6.x.list
sudo apt update

sudo apt install elasticsearch
sudo systemctl start elasticsearch
sudo systemctl enable elasticsearch

# Redis
sudo apt install redis-server
sudo systemctl start redis-server
sudo systemctl enable redis-server

# Memcached
sudo apt install memcached
sudo systemctl start memcached
sudo systemctl enable memcached
```

Go to the project directory and install the dependencies:

```bash
bundle config gems.contribsys.com 215b4397:7d74d26f
bundle install

gem install foreman

yarn install
```

##### Database Setup:

Edit the file `database.yml` inside the `config` directory of the project and enter your PostgreSQL credentials.

Create and fill the DB:

```bash
bundle exec rake db:create db:schema:load db:migrate
bundle exec rake db:fixtures:load
```

Import data into ElasticSearch:

```bash
bundle exec rake elasticsearch:import_data
```

## Run application locally

Edit `Procfile.dev` and comment the `sneakers-workers` startup command.

Start the server locally:

```bash
foreman start -f Procfile.dev
```
