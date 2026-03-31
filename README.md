# ipdock Unraid Templates

Unraid Community Applications templates for [ipdock.io](https://ipdock.io) — Dynamic DNS for self-hosters.

## Install via Community Applications

Search for **ipdock** in the Unraid Community Applications plugin.

Or add this template repository manually:
```
https://github.com/ipdock/unraid-templates
```

## ipdock Client

The ipdock client container automatically keeps your hostname updated whenever your public IP changes.

### Quick Setup

1. Sign up at [ipdock.io](https://ipdock.io) and create a hostname
2. Copy your API token from the dashboard
3. Install the template and paste your token

That's it. No scripts. No cron jobs. No config files.

### Configuration

| Variable | Required | Description |
|---|---|---|
| `IPDOCK_TOKEN` | ✅ Yes | Your ipdock API token |
| `IPDOCK_HOSTNAME` | No | Override hostname (defaults to token's hostname) |
| `IPDOCK_INTERVAL` | No | Update interval in seconds (default: 300) |
| `IPDOCK_API_URL` | No | API URL (default: https://api.ipdock.io) |

## Support

- Documentation: [ipdock.io/docs](https://ipdock.io/docs)
- Issues: [github.com/ipdock/unraid-templates/issues](https://github.com/ipdock/unraid-templates/issues)
