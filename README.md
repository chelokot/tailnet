# tailnet

The access policy of my Tailscale network: who may reach what, which tags exist, what is approved automatically, and tests that must hold for every change.

`policy.hujson` is the only source of truth. A push to `main` applies it to the tailnet; a pull request only validates it and runs its `tests`. A change that breaks a test is rejected by Tailscale and the workflow fails, so the tailnet keeps the previous policy. The admin console is read-only for the policy.

GitHub Actions authenticates through OIDC federation with a Tailscale trust credential limited to the policy file and to this repository, so no secret is stored anywhere.
