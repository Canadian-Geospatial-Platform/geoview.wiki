# Decisions log for GeoView project


## Store - Zustand

### OpenLayer integration
* __2023-10-18__ The OpenLayer map element is stored in our Zustand store as an attribute of mapState. A decision has been made to reuse this object within Geoview core component and access OpenLayers map function directly to minimize the overlap and complexity for maintenance.
* __2023-10-18__ At the moment some OpenLayers import are part of Geoview core component like for [location.tsx](https://github.com/Canadian-Geospatial-Platform/geoview/blob/develop/packages/geoview-core/src/core/components/nav-bar/buttons/location.tsx) in the nav-bar component. The use of OpenLayer import inside core component breaks the rule of encapsulation but there is minimal impact at this time. It has been decided to keep them for now and reevaluate at a later time before launch of version 1.0 if we have time to fix this.

### Asynchronous viewer behavior
* __2023-10-20__ Loading layers onto the map is a highly asynchronous process. To prevent this complexity from falling into the hands of users, the viewer uses two mechanisms to signal to users that this loading phase is complete and that the map layers can be processed synchronously. The first is a callback routine called _**cgpv.init**_ and the other is an event (_**EVENT_NAMES.LAYER.EVENT_LAYER_ADDED**_) that the user can wait for using a listener.

### Make MUI theme optional
* __2024-01-09__ There are some cases that the user may want to use UI components as a standalone components (without using them in the map, or even where there is no map on the map). In these edge cases, we need to make the customized themes to be optional, since these themes are not provided in [Default MUI Theme Viewer](https://mui.com/material-ui/customization/default-theme/).
For example, `theme.panel.background` needs to be changed to `theme.panel?.background` since there is no `panel` in default theme viewer. Please note we have added `?` after `panel`.