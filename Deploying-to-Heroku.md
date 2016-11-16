You can have a look at the [demo dashboard code](https://github.com/kittoframework/demo/tree/heroku) deployed at Heroku at https://kitto.herokuapp.com

Use [heroku-buildpack-elixir](https://github.com/HashNuke/heroku-buildpack-elixir)
to manage Elixir/OTP installation, mix dependencies and compilation.

### Create a Heroku app

```shell
heroku create --buildpack "https://github.com/HashNuke/heroku-buildpack-elixir.git" 
```

> Given you're using git for your dashboard, this command will create a `heroku` remote

More info about deploying with git: https://devcenter.heroku.com/articles/git

### Configure Binding Address

```elixir
config :kitto,
  ip: {0, 0, 0, 0},
  port: {:system, "PORT"} # set by Heroku
```

### Deploy

```shell
git push heroku master
```