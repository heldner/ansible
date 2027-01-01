# v2ray

Install mpv and mplayer

## Table of contents

- [Requirements](#requirements)
- [Default Variables](#default-variables)
  - [v2ray_http_port](#v2ray_http_port)
  - [v2ray_mode](#v2ray_mode)
  - [v2ray_server_socket](#v2ray_server_socket)
  - [v2ray_socks_port](#v2ray_socks_port)
- [Discovered Tags](#discovered-tags)
- [Dependencies](#dependencies)
- [License](#license)
- [Author](#author)

---

## Requirements

- Minimum Ansible version: `2.12`

## Default Variables

### v2ray_http_port

#### Default value

```YAML
v2ray_http_port: 1081
```

### v2ray_mode

#### Default value

```YAML
v2ray_mode: server
```

### v2ray_server_socket

#### Default value

```YAML
v2ray_server_socket: /dev/shm/v2ray.socket
```

### v2ray_socks_port

#### Default value

```YAML
v2ray_socks_port: 1080
```

## Discovered Tags

**_v2ray_**

## Dependencies

None.

## License

ISC

## Author

Stanislav Korolev
