Creating a Kitto dashboard using the [installer](https://github.com/kittoframework/kitto#installation) populates your new dashboard with a few essential widgets.

Below you can find a list of those core widgets, the data structure they expect to receive and options you can use to tweak their behavior.

All options below are defined using HTML data attributes.  
For example in the widget below, we have defined the `title`, `text` and `moreinfo` options.

All widgets accept a `source` options which specifies the topic on which to listen for data.  
Defaults to the lowercase name of the widget (eg for the "Text" widget, it is "text").

Read [providing-data-to-widgets](https://github.com/kittoframework/kitto/wiki/Providing-Data-to-Widgets) for info on how to send data to a widget.

For additional (3rd party) widgets, read [here](https://github.com/kittoframework/kitto/wiki/Widget-and-Job-Directory).

```html
      <div class="widget-welcome"
           data-widget="Text"
           data-source="text"
           data-title="Hello"
           data-text="This is your shiny new dashboard."
           data-moreinfo="Protip: You can drag the widgets around!">
      </div>
```

## Clock

![clock-widget](http://i.imgur.com/oqsdiQF.png)

### Options

N/A

### Data Source

N/A

## Graph

![graph-widget](http://i.imgur.com/lvn5l6X.png)

### Options

* graph-type: `area` (default), `bar`, `line`

### Data Source

Expects time series data like:

```json
{ "points": [{ "y": 96.0, "x": 11730821} ,{ "y": 17.0, "x": 11730822 }]}
```

Live example: `curl -XGET 'http://kitto.io/events?topics=convergence'`

HTTP API Example

```shell
curl -XPOST http://localhost:4000/widgets/convergence -d '{ "points": [{"x": 1, "y": 42}] }'
```

## List

![list-widget](http://i.imgur.com/UFlQYkm.png)

### Options

* title: The header of the list
* moreinfo: The footer of the list.
* unordered: When set to true, uses a `<ul> for the list

### Data Source

```json
{ "items": [{ "value": 42, "label": "the answer"} ,{ "value": 9001, "label": "Kitto's awesomeness lvl" }]}
```

Live example: `curl -XGET 'http://kitto.io/events?topics=buzzwords'`

HTTP API Example

```shell
curl -XPOST http://localhost:4000/widgets/buzzwords -d '{ "items": [{ "value": 42, "label": "the answer"} ,{ "value": 9001, "label": "Kitto's awesomeness lvl" }]}'
```

## Meter

![meter-widget](http://i.imgur.com/CjgOwVI.png)

### Options

* min: The minimum value of the meter, defaults to 0.
* max: The maximum value of the meter, default to 100.

### Data Source

```json
{ "value": 42 }
```

Live example: `curl -XGET 'http://kitto.io/events?topics=random'`

HTTP API Example

```shell
curl -XPOST http://localhost:4000/widgets/random -d '{ "value": 42 }'
```

## Number

![number-widget](http://i.imgur.com/B3JZFIV.png)

### Options

* title: The header of the widget
* moreinfo: The footer of the widget
* changerate: Set it to "off" if you don't want to display the change rate

### Data Source

```json
{ "value": 42 }
```

Live example: `curl -XGET 'http://kitto.io/events?topics=random'`

HTTP API Example

```shell
curl -XPOST http://localhost:4000/widgets/random -d '{ "value": 42 }'
```

## Text

![text-widget](http://i.imgur.com/Hw2g5b7.png)

### Options



### Data Source

```json
{ "text": "Hello, this is text" }
```

Live example: `curl -XGET 'http://kitto.io/events?topics=text'`

HTTP API Example

```shell
curl -XPOST http://localhost:4000/widgets/text -d '{ "text": "Hello, this is text" }'
```

## Image

![image-widget](http://i.imgur.com/Orpdl37.png)

### Options

N/A

### Data Source

```json
{ "image": "https://imageurl.com" }
```

 