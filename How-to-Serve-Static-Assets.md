To configure Kitto to serve static assets you have to use:

```elixir
# File: config/config.exs or config/<environment>.exs

config :kitto, server_assets?: true
```

When your dashboard application is under an umbrella app, see: https://github.com/kittoframework/kitto/wiki/Umbrella-Apps

By default static assets will be compiled under `priv/static` (see: [webpack.config.js][webpack.config.js]), if you're not using distillery, you'll have to provide that path using the following config:

```elixir
# File: config/config.exs or config/<environment>.exs

config :kitto, server_assets?: true, 
  assets_path: "priv/static" # Add this
```

[webpack.config.js]: https://github.com/kittoframework/kitto/blob/master/installer/templates/new/webpack.config.js#L10