# Software Architecture Documentation

## Introduction

### References

* [mermaid syntax](https://mermaid.js.org/syntax/entityRelationshipDiagram.html)
* [mermaid in github md](https://github.blog/2022-02-14-include-diagrams-markdown-files-mermaid/)

## Examples

### box thingy

```mermaid
  graph TD;
      A-->B;
      A-->C;
      B-->D;
      C-->D;
```

### Flowchart

```mermaid
flowchart TD
    A[Start] --> B{Is it?}
    B -->|Yes| C[OK]
    C --> D[Rethink]
    D --> B
    B ---->|No| E[End]
```

### Message sequence chart

```mermaid
sequenceDiagram
    Alice->>John: Hello John, how are you?
    John-->>Alice: Great!
    Alice-)John: See you later!
```

### class diagram

```mermaid
classDiagram
    class Animal
    Vehicle <|-- Car
```

### Context diagram

```mermaid
  graph TD;
      A-->B;
      A-->C;
      B-->D;
      C-->D;
```

### State progress example

[UML2 state diagram](https://sparxsystems.com/resources/tutorials/uml2/state-diagram.html)

```mermaid
stateDiagram-v2
    [*] --> Still
    Still --> [*]
    Moving : Move text\n+ On Entry / entry_code\n+ On Exit / exit_code
    Still --> Moving : Trigger[Guard]/Effect
    Moving --> Still
    Moving --> Crash
    Crash --> [*]
```
