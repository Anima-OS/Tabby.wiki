Every app package should contain a manifest file named `package.json`. It will tell `tabby` how to open the app and controls how the runtime behaves.

## Quick Start

```json
{
  "main": "index.html",
  "name": "demo",
  "description": "Tabby demo app",
  "version": "0.1.0",
  "keywords": [ "demo", "tabby" ],
  "window": {
    "title": "Tabby demo",
    "icon": "icon.png",
    "toolbar": true,
    "frame": false,
    "width": 800,
    "height": 500,
    "position": "mouse",
    "min_width": 400,
    "min_height": 200,
    "max_width": 800,
    "max_height": 600
  }
}
```

## Basic Format

`package.json` ought to adhere to the basic [JSON format](http://www.json.org/).

## Required Fields

Each application has to provide all the following fields as part of its manifest:


## Optional fields

## Security related fields

### unsafe
*(boolean)* setting `unsafe` to ``true`` will allow an app to break out of parts of its sandbox and interact with the underlying runtime through the ``components`` model.