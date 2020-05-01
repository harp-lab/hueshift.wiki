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
Hueshift component layouts are React components at their core. Like other React components, layouts are bundled during the client application build. They serve allow for direct modular customization of key client application views.

Since layouts are React components, there are no strict implementation requirements. It may be a good idea to limit layouts to defining the application view composition, separating out the individual React components.

### Engine
The hueshift analysis engine is executed during server application runtime. By providing the runtime executable and specifying the engine command, hueshift enables the modular integration of any analysis engine.

Client end-user project inputs are passed to the server-side analysis engine on user requests for analysis processing. The analysis output is stored persistently by the server for client application retrieval and visualization.

### Configurations
hueshift handles the configuration of many utilities, such as webpack that bundles the client application. Specifying configurations will extend the default hueshift configuration, allowing for granular control and customization.