# unbound

## Table of contents

- [Requirements](#requirements)
- [Default Variables](#default-variables)
  - [unbound_access_control](#unbound_access_control)
  - [unbound_default_forward_addresses](#unbound_default_forward_addresses)
  - [unbound_forward_ssl_upstream](#unbound_forward_ssl_upstream)
  - [unbound_interface](#unbound_interface)
  - [unbound_port](#unbound_port)
- [Discovered Tags](#discovered-tags)
- [Dependencies](#dependencies)
- [License](#license)
- [Author](#author)

---

## Requirements

None.

## Default Variables

### unbound_access_control

#### Default value

```YAML
unbound_access_control:
  - 127.0.0.1/32 allow_snoop
  - ::1 allow_snoop
```

### unbound_default_forward_addresses

#### Default value

```YAML
unbound_default_forward_addresses:
  - 8.8.8.8@853
  - 1.1.1.1@853
  - 1.0.0.1@853
```

### unbound_forward_ssl_upstream

#### Default value

```YAML
unbound_forward_ssl_upstream: true
```

### unbound_interface

#### Default value

```YAML
unbound_interface: 0.0.0.0
```

### unbound_port

#### Default value

```YAML
unbound_port: 53
```

## Discovered Tags

**_unbound_**

## Dependencies

None.
