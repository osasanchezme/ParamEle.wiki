# ParamEle

An open-source node-based editor for graphical programming. It is a React Application that uses a node-based graphical editor to create visual scripts for a wide range of applications. It is also equipped with a 3D basic renderer to display any graphical 3D data produced by the visual script.

## Applications
The visual scripts built using ParamEle have a wide range of applications. It was born for building parametric structural models, but its core can be easily extended. Currently, it supports:
- **Parametric structural modeling:** Build a fully-parametric structural model, ready to be analyzed and designed in a structural software.
- **Live calculation sheets:** Similar to an Spreadsheet but node-based.

### Future applications
- Math expression builder and renderer
- Webpage/Web Application generator

## External services used
- The [SkyCiv API](https://skyciv.com/api/v3/docs/getting-started/) is used as the main structural solver in ParamEle, the structural model is sent to the API and it responds back with the analysis results that can be also post-processed natively in ParamEle.

## External libraries
ParamEle uses some open-source third-party libraries or packages for some of its core functionality:
- [ReactFlow](https://reactflow.dev/) for the node-based graphical editor. It is open-source and can be found on [GitHub](https://github.com/xyflow/xyflow).
- [Plotly.js](https://plotly.com/graphing-libraries/) for the basic 3D renderer. It is open-source and can be found on [GitHub](https://github.com/plotly/plotly.js)