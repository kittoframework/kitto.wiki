A Kitto dashboard application consists of the following supervision tree.

For documentation of specific modules, see [here](https://hexdocs.pm/kitto/api-reference.html).

![supervision-tree](http://i.imgur.com/uTvAI7Y.png)

This image is obtained for the `application` tab of [observer](http://erlang.org/doc/man/observer.html).

Remember that you can start observer using `:observer.start` in an `iex` session.

### [notifier_sup](https://hexdocs.pm/kitto/Kitto.Notifier.html)

Is the process supervising:

* `notifier_cache` Keeps the last message emitted by a job
* `notifier_connections` Keeps the active connections to which messages can be broadcasted

### [runner_sup](https://hexdocs.pm/kitto/Kitto.Runner.html)

Is the process supervising job processes

In the above image jobs included in the [demo](https://github.com/kittoframework/demo) are displayed.

### [stats_server](https://hexdocs.pm/kitto/Kitto.StatsServer.html)

Keeps stats about registered jobs.

If you've started kitto interactively (`iex -s mix`) you can peek at the current stats like:

```elixir
Kitto.StatsServer.stats
```
