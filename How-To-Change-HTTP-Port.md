The default HTTP port is `4000`.
You can specify an different port with any of the following ways:

#### Via a command-line Erlang option:


```bash
elixir --erl '-kitto port 5000' -S mix kitto.server
```

#### Via a command-line Erlang option (iex):

```bash
iex  --erl '-kitto port 5000' -S mix
```

#### Via the `config/config.ex` file:

```elixir
config :kitto, port: 5000
```

#### Via ENV:

Change `config/config.ex` to fetch the port from the environment.

```elixir
config :kitto, port: {:system, "KITT0_PORT"}
```

Pass the env variable when starting the server

```
KITTO_PORT=4444 mix kitto.server
```