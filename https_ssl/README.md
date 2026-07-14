# HTTPS SSL

This project secures a load-balanced web infrastructure with HTTPS and SSL
termination at HAProxy.

## Infrastructure

| Server | Role | IP address |
| ------ | ---- | ---------- |
| `7139-web-01` | First Nginx server | `44.201.123.60` |
| `7139-web-02` | Second Nginx server | `18.233.154.155` |
| `7139-lb-01` | HAProxy load balancer and SSL termination point | `54.237.154.102` |

## Domain

The project uses `jargsai.tech`.

The `www` and `lb-01` subdomains point to the load balancer. The `web-01`
and `web-02` subdomains point to their respective Nginx servers.

## Files

| File | Description |
| ---- | ----------- |
| `0-world_wide_web` | Displays DNS information for the required subdomains. |
| `1-haproxy_ssl_termination` | HAProxy configuration that accepts HTTPS traffic on port 443. |
| `2-redirect_http_to_https` | HAProxy configuration that redirects HTTP traffic to HTTPS. |

## Concepts

- HTTPS
- TLS certificates
- Encryption
- Authentication
- SSL termination
- DNS records
- HAProxy
- HTTP to HTTPS redirection
