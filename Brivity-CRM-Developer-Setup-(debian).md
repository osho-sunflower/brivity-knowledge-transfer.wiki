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
wget --quiet -O - https://postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -
sudo add-apt-repository "deb https://apt.postgresql.org/pub/repos/apt `lsb_release -sc`-pgdg main"
sudo apt update
sudo apt install postgresql-9.4 libpq-dev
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
sudo apt update
sudo apt install oracle-java8-installer
sudo apt install oracle-java8-set-default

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

## Project Setup:

Clone the project repository:

```bash
git clone https://github.com/nvntd/brivity-core
```

Go to the project directory and install the dependencies:

```bash
bundle config gems.contribsys.com 215b4397:7d74d26f
bundle install

gem install foreman

yarn install
```

## Database Setup:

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

## Run Application Locally

Edit `Procfile.dev` and comment the `sneakers-workers` startup command.

Edit `/config/environments/development.rb` and replace lines 102 to 112 with the following:

```ruby
ENV['TIMELINES_SERVICE_URL'] = 'https://timelines.brivity-staging.com'
ENV['TIMELINES_SERVICE_TOKEN'] = '1d882f162b7fc1d018e6434c041b86c76b0beb8161a862911057f3236e36f7feea124273'

ENV['ASSIGNED_PLANS_SERVICE_URL'] = 'http://192.168.1.13:3030'
ENV['ASSIGNED_PLANS_SERVICE_TOKEN'] = 'dev'

ENV['TASKS_SERVICE_URL'] = 'http://192.168.1.13:3070'
ENV['TASKS_SERVICE_TOKEN'] = 'dev'

ENV['NOTIFICATIONS_SERVICE_URL'] = 'http://localhost:3060/api/v1/notifications'
ENV['NOTIFICATIONS_SERVICE_TOKEN'] = 'dev'

ENV['FCM_SERVICE_URL'] = 'https://glk656yx6f.execute-api.us-east-1.amazonaws.com'
ENV['FCM_SERVICE_TOKEN'] = 'A4uv4Q5MgN56cGLChBVzh8rPrsa3HC3Iajy3XT4f'

ENV['DEVISE_JWT_SECRET_KEY'] = '21350b5fecf5f23642a4d5fada50b34ec437eef46b5bb5717dbd2c5a289949aeed53eb87f9ef00ae1a677acb4e63b83665d13b48cecbcec5abc9836f301bbb01'
```

Start the server locally:

```bash
foreman start -f Procfile.dev
```
