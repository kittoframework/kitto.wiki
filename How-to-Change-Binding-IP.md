The default binding address is 127.0.0.1. You can specify a different address with any of the following ways:

#### Via the `config/config.ex` file:

```elixir
config :kitto, ip: {127, 0, 0, 1}
```

#### Via ENV:

Change `config/config.ex` to fetch the address from the environment.

```elixir
config :kitto, ip: {:system, "KITT0_IP"}
```

Pass the env variable when starting the server

```
KITTO_IP=0.0.0.0 mix kitto.server
```

See also: https://github.com/kittoframework/kitto/wiki/How-To-Change-HTTP-Port