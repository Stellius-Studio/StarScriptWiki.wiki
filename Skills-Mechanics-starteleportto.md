## Description

Moves a selected entity using the safe destination handling described in
[starteleport](Skills-Mechanics-starteleport). In StarScript skill lines the equivalent
syntax is `teleportto{safeteleport=true;...}`.

```yaml
Skills:
  - starteleportto{world=world;c=100,65,100;var=arrival} @self
```
