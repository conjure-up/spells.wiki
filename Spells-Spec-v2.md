# Pre deploy

A pre deployment script tends to be something that needs to edit some particular config like a LXD profile prior to deploying the applications.

## Proposal

A `pre-deploy.yaml`:

```yaml
lxd:
  name: juju-{{ env['JUJU_MODEL'] }}
  config:
    boot.autostart: "true"
    linux.kernel_modules: ip_tables,ip6_tables,netlink_diag,nf_nat,overlay
    raw.lxc: |
      lxc.aa_profile=unconfined
      lxc.mount.auto=proc:rw sys:rw
    security.nesting: "true"
    security.privileged: "true"
  description: ""
  devices:
    aadisable:
      path: /sys/module/nf_conntrack/parameters/hashsize
      source: /dev/null
      type: disk
    aadisable1:
      path: /sys/module/apparmor/parameters/enabled
      source: /dev/null
      type: disk
    eth0:
      mtu: "9000"
      name: eth0
      nictype: bridged
      parent: lxdbr0
      type: nic
    eth1:
      mtu: "9000"
      name: eth1
      nictype: bridged
      parent: conjureup0
      type: nic
    root:
      path: /
      type: disk
```

This would allow the provider **lxd** process a LXD profile, in this case we know we can apply provider specific properties. The YAML could also interpolate variables defined via environment variables.

# Deploy Done

Waiting for applications to be complete can be challenging, one way to solve this is to list the initial applications to be deployed and the expected status.

## Proposal

Is to use `juju-wait` for determining when a deployment is ready. We can accomplish this 2 ways, code this check into conjure-up itself and remove the use of `00-deploy_done` or give the user the flexibility to define their own idea of a ready deployment and have this as an alternative as seen https://github.com/conjure-up/spells/pull/43.