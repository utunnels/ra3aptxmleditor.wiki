This node defines the entry point to an exported character. Said character can be imported by another apt using its name. 

### Parents
- [[exports]]

### Attributes
- name
  - type: string
  - description: defines the name of the export node.
- character
  - type: integer
  - description: defines the entry point character of the export node. The value should be the character node's id.

### Bugs
- For some reason, there can be multiple copies of an export node in the same apt file, you can remove the duplicates and there doesn't seem to be any ill effects. 