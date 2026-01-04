# Software Architecture Documentation

## Introduction

### References

* [mermaid syntax](https://mermaid.js.org/syntax/entityRelationshipDiagram.html)
* [mermaid in github md](https://github.blog/2022-02-14-include-diagrams-markdown-files-mermaid/)
* [Game design document](https://en.wikipedia.org/wiki/Game_design_document)

## Examples

### Primary presentation

```mermaid
  graph LR;
      A-->B;
      A-->C;
      B-->D;
      C-->E;
      B-->F;
```

#### Layered presentation

```mermaid
  block-beta
    columns 1
    A["Top layer"]
    B["Middle layer"]
    C["Bottom layer"]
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

[Sequence diagrams](https://mermaid.js.org/syntax/sequenceDiagram.html)

```mermaid
sequenceDiagram
    participant Alice
    Alice->>John: Send message
    John-->>Alice: reply message
    Alice-)John: big arrow message
```

The 'participant XXX' is used if you want XXX to be first but XXX is not the first to send a message.

### class diagram

```mermaid
classDiagram
    class Animal
    Vehicle <|-- Car
```

### Context diagram

```mermaid
  graph TD;
      B[Adjacent1]---|connect info|A((The Work));
      C[Adjacent2]---A;
```

### State progress example

[UML2 state diagram](https://sparxsystems.com/resources/tutorials/uml2/state-diagram.html)

#### State diagram one

```mermaid
stateDiagram-v2
    [*] --> Still
    Still --> [*]
    Moving : Moving\n\n+ On Entry / entry_code\n+ On Exit / exit_code
    Still --> Moving : Trigger[Guard]/Effect
    Moving --> Still
    Moving --> Crash
    Crash --> [*]
```

#### State diagram two

```mermaid
stateDiagram-v2
    [*] --> setup : start_application
    ChooseTeam : Choose team \n\n+ On Entry / team_choice_state_on_enter\n+ On Exit / team_choice_state_on_exit
    setup --> ChooseTeam
    ChooseTeam --> ChooseTeam : tick
    PlayGame : Play game \n\n+ On Entry / gameplay_state_on_enter\n+ On Exit / gameplay_state_on_exit
    ChooseTeam --> PlayGame : player ready[>=2 players]
    PlayGame --> PlayGame : tick
    PlayGame --> Exit : players done[no more]
    PlayGame --> ChooseTeam : players done[want more]
    Exit --> [*]
```

### Interface diagram

```mermaid
graph BT
  subgraph Z [   ]
    Outside1[-]
    Outside2[-]
  end

  subgraph X [Module C]
    Inside2[*]
    Inside3[*]
    Inside4[*]
    A --- Inside1
    A --- Inside2
    B --- Inside3
    B --- Inside4
    Inside1[*]
  end

  A --- Outside1
  B --- Outside2
  X ~~~ Z
  ```

#### Deployment

```mermaid
graph TB
  subgraph VM1 [Game VM]
    CS2[CS2 server]
    Filebeat
  end

  subgraph VM2 [Statistics VM]
    HAProxy
    subgraph Docker
      Logstash
      Elasticsearch
      Kibana
      Statistics2web
      WebServer
    end
  end
```
