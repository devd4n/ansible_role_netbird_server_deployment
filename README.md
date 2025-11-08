# NetBird Ansible Role

This role installs and manages a self-hosted **NetBird** VPN environment.  
It handles installation, backup, and upgrade of NetBird components via Docker Compose, supports optional reverse proxy configuration, and can optionally configure NetBird with a compatible Identity Provider (IDP).

## Requirements

- A Linux server with **Docker** and **Docker Compose** installed (the role can also install them if not present).  
- `ufw` firewall available if using automatic port configuration.  
- An external role or service to deploy and manage the IDP (e.g., Keycloak, Auth0, Zitadel, AzureAD, Google, Okta, or any generic OIDC provider).  
- Internet access to clone the NetBird GitHub repository and to pull Docker images.  

## Role Variables

All configurable variables are in `defaults/main.yml` and can be overridden via playbooks, `group_vars`, or `-e` parameters.

### General Settings

| Variable | Default | Description |
|----------|---------|-------------|
| `netbird_domain` | `"demo.netbird.io"` | The domain name for NetBird. |
| `lets_encrypt_email` | `"admin@example.com"` | Email for Let's Encrypt certificate registration. |
| `use_letsencrypt` | `true` | Enable or disable Let's Encrypt certificate creation. |
| `repo_url` | `"https://github.com/netbirdio/netbird.git"` | Git repository URL for NetBird. |
| `repo_path` | `"/opt/netbird"` | Directory to clone NetBird repository. |
| `docker_compose_path` | `"{{ repo_path }}/infrastructure_files/artifacts"` | Path where `docker-compose.yml` and artifacts reside. |
| `netbird_version` | `"latest"` | Version of NetBird Docker images. |
| `open_ports` | `[80,443,33073,10000,33080,"3478/udp"]` | Ports to open in firewall. |
| `turn_min_port` / `turn_max_port` | `49152` / `65535` | TURN server port range. |
| `single_account_mode` | `true` | Enable single-account mode. |

### Reverse Proxy Settings (Optional)

| Variable | Default | Description |
|----------|---------|-------------|
| `reverse_proxy.enabled` | `false` | Enable reverse proxy configuration. |
| `reverse_proxy.disable_letsencrypt` | `false` | Disable Let's Encrypt if proxy handles TLS. |
| `reverse_proxy.mgmt_api_port` | `443` | Management API port. |
| `reverse_proxy.signal_port` | `443` | Signal server port. |

### IDP Settings (Optional)

| Variable | Default | Description |
|----------|---------|-------------|
| `idp.provider` | `""` | Identity provider (keycloak, auth0, zitadel, azuread, google, okta, generic). Empty = no IDP. |
| `idp.oidc_configuration_endpoint` | `""` | OIDC discovery endpoint for the IDP. |
| `idp.audience` | `""` | Audience/client for IDP. |
| `idp.client_id` | `""` | Client ID for OIDC authentication. |
| `idp.device_auth_provider` | `"none"` | Optional device authentication provider. |
| `idp.device_auth_client_id` | `""` | Device auth client ID. |
| `idp.use_auth0` | `false` | If using Auth0 specific flow. |
| `idp.extra_env` | `{}` | Any additional environment variables for `setup.env`. |

### Additional Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `setup_env_extra` | `{ NETBIRD_MANAGEMENT_API_PORT: 33073, NETBIRD_SIGNAL_PORT: 33080, TURN_MIN_PORT: {{ turn_min_port }}, TURN_MAX_PORT: {{ turn_max_port }} }` | Extra environment variables added to `setup.env`. |
| `backup_base_dir` | `"{{ docker_compose_path }}/backups"` | Base directory to store backup files. |

## Dependencies

- This role **does not install IDPs**. You must use a separate role or external service for IDP deployment.  
- No other Galaxy roles are required, but Docker, Docker Compose, and `ufw` are required on the host.

## Example Playbooks



### examples/install.yml

```yaml
- hosts: netbird
  become: true
  roles:
    - role: ansible_role_netbird_server_deployment
      vars:
        netbird_domain: "vpn.example.com"
        lets_encrypt_email: "admin@example.com"
        use_letsencrypt: true
        reverse_proxy:
          enabled: false
          disable_letsencrypt: true
        idp:
          provider: "keycloak"
          oidc_configuration_endpoint: "https://idp.example.com/realms/netbird/.well-known/openid-configuration"
          audience: "netbird"
          client_id: "netbird-client"
```

```yaml
- hosts: netbird
  become: true
  tasks:
    - name: Upgrade NetBird Docker images
      include_role:
        name: ansible_role_netbird_server_deployment
        tasks_from: upgrade
```

```yaml
- hosts: netbird
  become: true
  tasks:
    - name: Backup NetBird configuration and database
      include_role:
        name: ansible_role_netbird_server_deployment
        tasks_from: backup
```