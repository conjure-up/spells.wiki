# Deploy Done

Waiting for applications to be complete can be challenging, one way to solve this is to list the initial applications to be deployed and the expected status.

## Proposal

A `deploy-done.yaml` to describe what a _ready_ deployment looks like:

```yaml
applications:
  glance:
    units: 1
    ready-states: [active]
  openstack-dashboard:
    units: 1
    ready-states: [active]
```

**conjure-up** would then process this YAML for verifying an initial deployment is "ready" for post processing.