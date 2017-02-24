# Pre deploy

A pre deployment script tends to be something that needs to edit some particular config like a LXD profile prior to deploying the applications.

## Proposal

A basic shell script that does a sed replace.

```bash
#!/bin/bash

set -eu

# Path to executing script
SCRIPT=$(readlink -e $0)

# Directory housing script
SCRIPTPATH=$(dirname $SCRIPT)

. $CONJURE_UP_SPELLSDIR/sdk/common.sh

if [[ "$JUJU_PROVIDERTYPE" == "lxd" ]]; then
    debug "Running pre-deploy for $CONJURE_UP_SPELL"
    sed "s/##MODEL##/$JUJU_MODEL/" $SCRIPTPATH/lxd-profile.yaml | lxc profile edit "juju-$JUJU_MODEL" || exposeResult "Failed to set profile" $? "false"
fi

exposeResult "Successful pre-deploy." 0 "true"
```

This would allow the provider **lxd** process a LXD profile, in this case we know we can apply provider specific properties. The YAML could also interpolate variables defined via environment variables.

# Deploy Done

Waiting for applications to be complete can be challenging, one way to solve this is to list the initial applications to be deployed and the expected status.

## Proposal

Is to use `juju-wait` for determining when a deployment is ready. We can accomplish this 2 ways, code this check into conjure-up itself and remove the use of `00-deploy_done` or give the user the flexibility to define their own idea of a ready deployment and have this as an alternative as seen https://github.com/conjure-up/spells/pull/43.