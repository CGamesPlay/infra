# Headscale

## Installation

Add Headscale to the environment configuration, and register it as an OIDC client in Authelia. Add secret.template.yml to your environment's secrets.yml in the default namespace, using the plaintext client secret generated below as `OIDC_CLIENT_SECRET`.

Only users in the `network` group are allowed to register nodes.

```bash
# Generate a client secret and hash it.
kubectl exec -it -n admin deployment/authelia -- authelia crypto hash generate --random
```

```jsonnet
// Environment config
{
  local config = self,
  domain: 'lvh.me',
  workloads: {
    core: {
      authelia_config: {
        identity_providers: {
          oidc: {
            clients: [
              {
                client_id: 'headscale',
                client_name: 'Headscale',
                client_secret: '$argon2id$v=19$m=65536,t=3,p=4$...',
                consent_mode: 'implicit',
                authorization_policy: 'one_factor',
                pkce_challenge_method: 'S256',
                redirect_uris: [
                  'https://headscale.' + config.domain + '/oidc/callback',
                ],
                scopes: ['openid', 'email', 'profile', 'groups'],
              },
            ],
          },
        },
      },
    },
    headscale: {
      // Optional overrides.
      // dns_base_domain: 'ts.example.com',  // must differ from the server domain
      // prefixes_v6: 'fd7a:115c:a1e0:xxxx::/64',
    },
  }
}
```

## Connecting a client

```bash
tailscale up --login-server https://headscale.lvh.me
```

This opens an Authelia login. Since Headscale 0.29, nodes get no key expiry by default (`node.expiry: 0`); set `node.expiry` to e.g. `180d` to match Tailscale SaaS.

## Administration

```bash
kubectl exec deployment/headscale -- headscale nodes list
kubectl exec deployment/headscale -- headscale users list
```
