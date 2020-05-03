# Work packages

* Widget interface
  * Prop types at runtime
  * Default props
  * Widget registration
  * How functional widgets should share common code
* Positioning and layouts
* Filesystem layout and file serving
  * Opening files in different screen locations
* Performance and benchmarking
  * Coniql
  * Websocket performannce, including arrays
  * Benchmarking suite
  * JS code
* Plotting (2D and 3D)
  * Server-side plotting
  * Nivo charts, plotly
  * How does Jupyter do plotting?
* Understand Z-ordering and click pass-through
* Themes, styles and classes
* JavaScript VTypes and handling EPICS7
  * Do we need to handle arbitrary structures?
* Load EDM files directly
* Databrowser
* GDA UIs
* Packaging as an Electron app
* Editor
* Formula functions as in Phoebus
* Review existing projects
  * _React Automation Studio_
* Documentation

# Outstanding tasks

* Complete macro changes
* Handle multiple PVs on one widget (see Phoebus widget runtime code)
  * Could all these PVs be part of a single device?
* Define rule capabilities
* Prototype Pyburt UI
* Can a widget define its own new prop type?
* Simplify 'wrappers' and avoid extra divs where possible
* Allow group-box style border on any widget
* Forbid unrecognised parameters in prop-types

# Fixes

* Handle unrecognised protocol (`xyz://`) better