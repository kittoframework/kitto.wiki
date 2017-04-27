The easiest way to get started with Kitto is to use the installer.

See: https://github.com/kittoframework/kitto#installation on how get the installer.

Run the installer

```bash
mix kitto.new <your_dashboard>
```

Jump to the created directory for your dashboard

```bash
cd <your_dashboard>
```

If you chose not to fetch dependencies during installation you can get them with:

```bash
mix deps.get # Elixir dependencies
npm install  # JavaScript dependencies
```

Start the server

```bash
mix kitto.server
```

Changes made to your assets will be reflected immediately by [Webpacks' hot-module-replacement](https://github.com/webpack/docs/wiki/hot-module-replacement-with-webpack)

The dashboard created with the installer comes with 2 sample dashboards.

* [http://localhost:4000/dashboards/sample](http://localhost:4000/dashboards/sample) (Showcases various widgets)
* [http://localhost:4000/dashboards/jobs](http://localhost:4000/dashboards/jobs) (Displays internal stats about jobs)

The directory setup is:

* `assets` — All your js,stylesheets to be used in your dashboards. Consult `webpack.config.js` to see how they're loaded. 
* `dashboards` — One .html.eex file for each dashboard.
* `jobs` — Definitions on data retrieval actions. Their role is to provide data for the widgets.
* `lib` — Elixir modules to be used by your jobs.
* `widgets` — All the html/scss/js for individual widgets.

### Further Reading

Below you can find a series of blog posts by @davejlong and @zorbash to help you make your first steps with Kitto.

* [Writing Jobs](https://davejlong.com/2016/11/17/writing-jobs-for-kitto/)
* [Writing Widgets](https://davejlong.com/2016/11/22/writing-widgets-for-kitto/)
* [Deploying Kitto with Resin](https://zorbash.com/post/deploying-kitto-with-resin-io/)

### Open-Source Dashboards Built With Kitto

* [kittoframework/demo](https://github.com/kittoframework/demo)
* [AdvancedEnergyEconomy/voltmeter](https://github.com/AdvancedEnergyEconomy/voltmeter)
* [cagedata/dashboard](https://github.com/cagedata/dashboard)