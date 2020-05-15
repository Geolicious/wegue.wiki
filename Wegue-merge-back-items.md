This page describes briefly the items developed within the Geolicious project that are
candidates for merging/integrating back into the meggsimum/wegue repo.

They are divided as follows:

1. Architecture and Workflow: Architectural principles/Main Application structure
1. Components - Reusable single more or less standalone components (under src/components)
1. Bug fixes

# 1. Architecture and Workflow
Basically: how are developers going to use Wegue, what is needed in terms of
structuring code, config and more.

Items:

## Overall workflow
## Config file location
## Application structure
## CLI for starter/template app
## Support for Side Panels

Up to now `type: win`, but also need side panel/drawer support ("Google Maps Style"), 
as used for Routing now.

# 2. Components

The following components were new or enhanced.

New 
## i18N Language Switch
## Permalink and Share Button
## Print PDF (client-side)
## Download GPX
## (HERE) Routing?
## Dynamic Layer list/loading
## User Location on Map

Enhanced
## Feature Info Window
## LayerList
## Header Content Support
## Enhanced (SVG) Icon Styling support, dynamic construct of Pin Markers

Plus
## Webfont support
## tooltips Toolbar and Menu

# 3. Bug fixes

Several bug-fixes were made, though many in the NPLH (private) app repo.

1. theming: appeared very hard to go from `dark` to `non dark` Vuetify theme
1. Layerlist scroll bars at overflow
