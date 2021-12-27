This is the second child of the movieclip node. It hold the list of all exported characters as its children. 

### Children
- [[export]]

### Parents
- [[movieclip]]

### Attributes
- name
  - type: string
  - description: defines the name of the export node.
- character
  - type: integer/any
  - description: defines the entry point character of the export node.

### Bugs
- For some reason, there can be multiple copies of an export node in the same apt file, you can remove the duplicates and there doesn't seem to be any ill effects. 