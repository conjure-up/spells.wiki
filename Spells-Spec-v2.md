# Pre deploy

A pre deployment script tends to be something that needs to edit some particular config like a LXD profile prior to deploying the applications.

## Proposal

A `pre-deploy.yaml`:

```yaml
lxd:
  script: |
    sed "s/##MODEL##/$JUJU_MODEL/" $STEP_PATH/lxd-profile.yaml | lxc profile edit "juju-$JUJU_MODEL"
```

This would allow the provider **lxd** process an arbitrary script to update it's LXD profile. The YAML could also interpolate variables defined via environment variables.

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