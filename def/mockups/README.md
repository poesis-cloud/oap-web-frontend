# OAP mockups

`v1/` is the OAP frontend mock as a static site: the desktop-like application (Workspace,
Conversation, Supervision) over in-browser mocks of every backend, with scripted agents and no
model called. It is a build, not source: the Angular application it comes from is `app/` on the
branch `Nicolas` of this repository. To change it, change the application there, build it, and
copy the output here.

It was served from the corporate site (`pis-site`, then named `pis-corporate-site`, folder `public/oap-<key>/`) until
2026-12-15. The only change made when it moved here is `<base href="./">` in `index.html`, so that
it runs under any path. Routing is by hash (`#/…`).

Preview on the dev VM, from a checkout of the branch:

```bash
poesis-dev-publish --no-build --out def/mockups/v1
```

It is then at `https://dev.poesis.cloud/oap-web-frontend/<branch>/`.
