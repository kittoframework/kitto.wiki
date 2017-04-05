To configure Kitto to serve static assets you have to use:

```elixir
# File: config/config.exs or config/<environment>.exs

config :kitto, server_assets?: true
```

When your dashboard application is under an umbrella app, see: https://github.com/kittoframework/kitto/wiki/Umbrella-Apps