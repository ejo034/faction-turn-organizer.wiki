# Core
- Register different factions
  - include assets, personnel, goals and tasks
  - include a log of previous actions
  - include basic stats (hp, power/influence)

- Make it possible to simulate a "turn"
  - each faction should pick a task and attempt it
     - simple resolution logic for attempting tasks. Perhaps d6 > 4 to succeed. +1 or -1 for aided or difficult scenarios. 
  - based on task success or failure, it should be checked. If all tasks in a goal is complete, the goal is also done
  - each action should be logged


# Extended functionality
- Register different assets(?)
  - include asset type (unit, resource, network, etc)
  - include asset name
  - include asset special ability

- Make a users configured factions persist
  - local device storage?
  - url hash?

- A map interface?


# Meta
- proglang: typescript?
- use case: hosted on simple web-server, served as basic reactive web pages for widest possible use case. 
