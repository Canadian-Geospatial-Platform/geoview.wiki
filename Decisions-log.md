# Decisions log for GeoView project


## Store - Zustand

### OpenLayer integration
* __2023-10-18__ The OpenLayer map element is stored in our Zustand store as an attribute of mapState. A decision has been made to reuse this object within Geoview core component and access OpenLayers map function directly to minimize the overlap and complexity for maintenance.
* __2023-10-18__ At the moment some OpenLayers import are part of Geoview core component like for [location.tsx](https://github.com/Canadian-Geospatial-Platform/geoview/blob/develop/packages/geoview-core/src/core/components/nav-bar/buttons/location.tsx) in the nav-bar component. The use of OpenLayer import inside core component breaks the rule of encapsulation but there is minimal impact at this time. It has been decided to keep them for now and reevaluate at a later time before launch of version 1.0 if we have time to fix this.