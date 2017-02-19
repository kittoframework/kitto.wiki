This document contains changes required to overcome incompatibilities
introduced between released versions.

## 0.5.0

wip

## 0.3.0 -> 0.3.2

### Umbrella Apps Asset Serving on Production

See: [#77](https://github.com/kittoframework/kitto/issues/77)
 
Umbrella apps have to change their config/config.exs adding:
    
```
config :kitto, otp_app: :name_of_your_app
```
    
Example:
    
For a dashboard generated with `mix kitto.new photos` the value of `:otp_app` must be `:photos`

## 0.3.0 -> 0.3.1

### Error pages

Dashboard apps generated using the 0.3.1 installer include pages which are missing from previous versions.
To get them run:

`curl https://raw.githubusercontent.com/kittoframework/kitto/master/installer/templates/new/dashboards/error.html.eex > dashboards/error.html.eex`

from the root path of your dashboard app.

### Layout

In `/dashboards/layout.html.eex` (which is the default layout) change 
`<%= template %>` to `<%= @template %>`. 

If you've set the `:default_layout` config
to a different layout file, apply this change accordingly.

See: [a539f37c3468](https://github.com/kittoframework/kitto/commit/a539f37c34689c431b913c4277da53f020ab2970)

