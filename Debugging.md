To enable [Plug.Debugger](https://hexdocs.pm/plug/Plug.Debugger.html) which presents errors occurring in the router,
like  in the image below: 

![aaaa](http://i.imgur.com/MdSzVWu.png)



You have to set in your `config/config.exs`

```elixir
config :kitto, :debug, true
```

Make sure to recompile Kitto after making changes to the config, using `mix deps.compile kitto --force`.