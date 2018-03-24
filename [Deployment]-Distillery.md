Creating releases via [distillery](https://github.com/bitwalker/distillery) is supported since version 0.6.0.

## Instructions

1. Add `{:distillery, "1.3.1"}` as a dependency in your `mix.exs` and  run `mix deps.get`
2. Make sure you have `config :kitto, root: :otp_app` in you `config/prod.exs`

### For Applications Generated using installer < 0.6.0

3. Get the latest [`webpack.config.js`](https://raw.githubusercontent.com/kittoframework/kitto/master/installer/templates/new/webpack.config.js)
which builds production assets in `priv/static`.
4. Get the distillery config directory and its contents from https://github.com/kittoframework/kitto/tree/master/installer/templates/new/rel

## Creating the release

Run:

```shell
MIX_ENV=prod mix release --env=prod
```

You can then start the release like:

```shell
_build/prod/rel/<you-dashboard-app>/bin/<your-dashboard-app> foreground
```

Suggested read: 
https://hexdocs.pm/distillery/walkthrough.html#deploying-an-upgrade