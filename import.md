This node is used to import a character from another apt.  

### Parents
- [[imports]]

### Attributes
- name
  - type: string
  - description: defines the name of the import node. It must match the export entry name of the imported apt.
- movie
  - type: string
  - description: defines the path to the apt to be imported from, for example, "../../common/hud/ig_libHUD". The full path is not required, it seems. For example, you can use "ig_libHUD", since now all apt files are placed in the same folder.
- character
  - type: integer
  - description: defines the entry point character of the import node. The node should be an [[empty]] node, and the value should be its id.
