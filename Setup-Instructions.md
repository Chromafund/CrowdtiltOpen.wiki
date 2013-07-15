## Install

### Dependencies
To run Crowdhoster you'll need the following prerequisites installed:

* [Homebrew](http://mxcl.github.io/homebrew/) (for downloading software packages)
 
```
$ ruby -e "$(curl -fsSL https://raw.github.com/mxcl/homebrew/go)"
```
* [Git](http://git-scm.com/) (version control)

```
$ brew install git
```
* RVM, ruby 1.9.3, and the Rails gem

```
$ \curl -L https://get.rvm.io | bash -s stable --rails --ruby=1.9.3
$ rvm use 1.9.3 --default
```
* Install [Postgres](https://devcenter.heroku.com/articles/heroku-postgresql#local-setup) (database)

* Install [ImageMagick](http://www.imagemagick.org/script/index.php) (image processing software)

```
$ brew install imagemagick
```

### Service Providers
To run Crowdhoster you'll also need to complete the following:

* Sign up for a [Balanced](https://www.balancedpayments.com/) account (test marketplace and live marketplace)    
* Sign up for the [Crowdtilt API](https://www.crowdtilt.com/learn/developers) - Email [support.api@crowdtilt.com](mailto:support.api@crowdtilt.com?subject=API Key Request for Crowdhoster&body=Hi! I'd like to deploy a Crowdhoster app. The Github readme sent me here to ask for an API key. Thanks!) to get your API keys    
* Sign up for [AWS](http://aws.amazon.com/s3/) (free) and set up a bucket for your assets    
* Sign up for [Mailgun](http://www.mailgun.com/) (free)    

### Local Setup

Clone the Crowdhoster repo into a new directory    

```
$ git clone https://github.com/Crowdtilt/Crowdhoster {DIRECTORY}
```

Switch to the newly created project directory

```
$ cd {DIRECTORY}
```

Create a .env file in the project root…easiest way is to create a copy of the .env.example file


```
$ cp .env.example .env
```


Then open up the .env file and fill in the variables with your app_name and credentials. Leave "ENABLE_ASSET_SYNC" set to 'true' if you plan to use AWS to host your assets (recommended):

```
APP_NAME=myawesomeapp
CROWDTILT_SANDBOX_KEY=crowdtiltsandboxkey
CROWDTILT_SANDBOX_SECRET=crowdtiltsandboxsecret
CROWDTILT_PRODUCTION_KEY=crowdtiltproductionkey
CROWDTILT_PRODUCTION_SECRET=crowdtiltproductionsecret
ENABLE_ASSET_SYNC=true
AWS_BUCKET=awsbucket
AWS_ACCESS_KEY_ID=awsaccesskey
AWS_SECRET_ACCESS_KEY=awssecretaccesskey
MAILGUN_DOMAIN=myawesomeapp.mailgun.org
MAILGUN_PASSWORD=mailgunpassword
MAILGUN_USERNAME=postmaster@myawesomeapp.mailgun.org
```

Install the gems
 
```
$ bundle install
```

Create and migrate the DB
 
```
$ foreman run rake db:create
$ foreman run rake db:migrate
```

Start the server

```
$ foreman start
```

Run the console

```
$ foreman run rails c
```

### Deploying to Heroku

1. [Sign up for a Heroku Account](https://www.heroku.com/)    
2. [Install the Heroku Toolbelt](https://toolbelt.heroku.com/)    

Create a new Heroku app

```
$ heroku create {APP NAME}
```

Enable the use of environment variables during asset precompiling

```
$ heroku labs:enable user-env-compile
```

Install the Heroku config plugin if you don't already have it installed

```
$ heroku plugins:install git://github.com/ddollar/heroku-config.git
```

Push the configuration to Heroku

```
$ heroku config:push 
```

Deploy the code to Heroku

```
$ git push heroku master
```

Migrate the database

```
$ heroku run rake db:migrate
```

Launch the app!

```
$ heroku open
```
---
Brought to you by the team at [Crowdtilt](http://crowdtilt.com) // Group fund anything
