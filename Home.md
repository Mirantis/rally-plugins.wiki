Welcome to the rally-plugins wiki!

# Getting started

To add custom rally plugins to rally plugin list, just pip the repo:

```sh
pip install .
```

Then you can check that custom plugins included in rally plugins list:

```sh
rally plugin list
```

# Dependencies

*rally-plugins* depends on [rally-openstack](https://github.com/openstack/rally-openstack) package.

# Current state

Currently there are next services:

- service for Grafana, that push metric by pushgateway and check it in
  specified grafana datasource
- service for Kubernetes rally plugins

There are scenarios for Grafana, Elasticsearch and Kubernetes.
