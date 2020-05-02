Hooks are tied with their corresponding functions. These hooks are available for implementation.

## graph
Hooks for the Graph component.

### `cyNodeDataHook(<String> graphId): callback(<String> nodeId): <Object>`
Called when the Graph component imports node data from the Redux store on component mount. The returned object from the generated callback is appended to each node data imported.

### `nodeSelectHook(): <Redux.Action>`
Called when node selected.

### `nodeUnselectHook(): <Redux.Action>`
Called when node unselected.

## metadata
### `generateMetadataHook(<String> projectId): <Redux.Action>`
Called when project first loads and generates metadata.

## process
### `dataProcessHook(<Object> projectData): <Object>`
Called when project data first received from server for additional data processing. The returned object replaces the project data.