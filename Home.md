# Concepts
Fundamentally, hueshift statically bundles and hosts a JavaScript application. The framework abstracts the development of visualization applications by providing a template React/Redux application and component libraries. The application can be extended with framework extension interfaces or 'FEXTs'. Developer tools such as documentation generation and development environment are provided. The aim is to provide a common core for the development of analysis visualization applications.

**hueshift does not require a configuration file to run**. Of course, it is [designed to be configurable](/harp-lab/hueshift/wiki/configuration) for your project needs.

You only need to understand the FEXT concepts that you intend to utilize to get started.

## FEXTs
FEXTs interfaces can be separated into two types: statically bundled and dynamically called. Bundled interface implementations are included into the client application when building. These generally include all React components and Redux store functions. Dynamically called interfaces are typically called by the server application during runtime. The engine is notably a called interface.

### Store Hooks/Reducers
Redux store hooks are functions that are included during application bundling. Hooks are always called when their corresponding parent function is called. They typically are interlinked with application event handlers, such as those that involve application user interaction.

Store reducers are more general purpose interfaces that are bundled with the application during build. Their implementation allows for fine-grained extension of the hueshift client application Redux store.

### Component Layouts
React component layouts provide custom application views. While there are no restrictions on their implementation, they should primarily aim to specify a composition of other components. There are no default component layouts and as such, all layouts must be implemented.

### Engine
The analysis engine is executed by the server application on project processing. Both the runtime engine and command configuration must be provided. The server will pass a project input to the engine and store the output for client application retrieval. Analysis engine results are persistent.

### Configurations
Several configuration options are provided to further extend or customize core hueshift functionality.