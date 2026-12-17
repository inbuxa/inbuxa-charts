# Changelog

All notable changes to the inbuxa chart.

Chart versions follow the inbuxa suite: release candidates `27.1.0-rc.N`,
then `27.1.0`. Each release says which server, webmail and console images it
runs, pinned by digest.

## 27.1.0-rc.3

The third release candidate: for test clusters and test domains, not live
mail. It runs server 27.1-rc.65, webmail 27.1-rc.20 and console
27.1-rc.29, pinned by digest: what production runs. The chart itself is
the same as rc.2's, and none of the images changes the store's layout, so
from rc.2 it rolls like any upgrade.

### Known limits
- Tested by us on kind, Kubernetes 1.35, 1.36 and 1.37, amd64 and arm64,
  under Pod Security "restricted", with the same nightly tests as rc.2. And
  for seven days on three k3s machines with Cilium, with a fault every day
  and a node's power pulled four times: every fault recovered on its own.
  The soak ran server 27.1-rc.62, webmail 27.1-rc.19 and console
  27.1-rc.28; the changes since are small (the server's own fixes, and
  `/.well-known/source-offer` in place of `/.well-known/source`). Managed
  clouds and other distributions aren't tested yet: that's what tester
  reports are for.
- When PostgreSQL turns connections away, the server can deliver an
  outgoing message it has already delivered a second time
  (inbuxa-server#861, to be fixed in 27.7). The soak saw it twice, after a
  node lost power: budget `max_connections` for twice the server pods'
  pools, as the guide's Scaling and placement page says.
- Push by subscription (`PUSH_URL` in `webmail.extraEnv`) works with one
  webmail replica only, and the chart refuses it with more
  (inbuxa-webmail#149). Push through the relay, the default, has no limit.
- The data store settings are `server.dataStore`, a read-only
  `config.json`: they change through the values, never in the console.
- The 27.1 crossing changes a 2026.x store's layout, which can't be undone
  without a backup taken first. Both install and upgrade refuse it until
  `server.upgrade.acknowledgeLayout` is 3, and mail is down while it runs.
- cert-manager is tested in the lab, with a CA ClusterIssuer: issuing,
  renewal in place, and both rotation policies. It isn't in the nightly
  runs yet, and an ACME issuer isn't tested.
- The lab reaches the pods through port-forwards, so the Gateway API and
  Ingress routes are rendered and checked, but haven't carried live
  traffic in a test yet.
- The rendered manifests on the release page are the chart's defaults,
  with no seed or addresses: a starting point. Render your own with
  `helm template` and your values, and set `generateSecrets: false`.

## 27.1.0-rc.2

The second release candidate: for test clusters and test domains, not live
mail. It runs server 27.1-rc.53, webmail 27.1-rc.18 and console
27.1-rc.27, pinned by digest: what production runs. None of them changes
the store's layout, so from rc.1 it rolls like any upgrade once the
`core` role below is in your store.

### Before you upgrade
- `core` now runs as the role `core` by default: everything but outbound
  delivery, so only `mta` delivers mail. Add the role to your store before
  you upgrade, as an administrator (the seed on the guide's Install page
  has it now):

  ```json
  ["x:ClusterRole/set", {"create": {"core": {
    "name": "core",
    "description": "core: everything but outbound mail",
    "tasks": {"@type": "DisableSome", "taskTypes": {"outboundMta": true}},
    "listeners": {"@type": "EnableAll"}}}}, "roles"]
  ```

  Or keep things as they were with `server.groups.core.role: ""`. If you
  upgrade without adding the role, nothing breaks: a pod whose role isn't
  in the store runs every task, as `core` did before.

### Added
- `server.certificates.certManager.rotationPolicy`: `Never` keeps the
  private key across renewals, so a DANE TLSA record that pins it stays
  valid. The default, `Always`, makes a new key each time, as before.
  (#55)

### Changed
- Only `mta` delivers outbound mail: `core` runs as the role `core`, which
  leaves delivery out. Before, core delivered a share of it too, from its
  own address, which the egress check never looked at. (#54)
- `server.egress.expectedAddresses` also reaches the server, which names
  those addresses in the SPF records it suggests (server 27.1-rc.51 and
  later). Before, the suggested SPF named only the MX hosts, which is
  wrong when mail leaves through an egress gateway.
- The upgrade Job runs on `helm install` too, before the seed. Pointed at a
  store an older release set up, an install now stops for
  `server.upgrade.acknowledgeLayout` as an upgrade does. Before, the seed,
  or the server pods as they started, upgraded the store's layout without
  asking.
- `server.egress.checkUrl` is optional: without it, the addresses still go
  to the server for its SPF records, and the egress check doesn't run.
  Before, the chart refused `expectedAddresses` without it.

### Known limits
- Tested by us on kind only: Kubernetes 1.35, 1.36 and 1.37, amd64 and
  arm64, under Pod Security "restricted", with the same nightly tests as
  rc.1. Managed clouds and other distributions aren't tested yet: that's
  what tester reports are for.
- The full soak, on a three-node cluster with the current chart, runs in
  January, before 27.1.0. The rehearsal on kind passed with no mail lost.
- Push by subscription (`PUSH_URL` in `webmail.extraEnv`) works with one
  webmail replica only, and the chart refuses it with more
  (inbuxa-webmail#149). Push through the relay, the default, has no limit.
- The data store settings are `server.dataStore`, a read-only
  `config.json`: they change through the values, never in the console.
- The 27.1 crossing changes a 2026.x store's layout, which can't be undone
  without a backup taken first. Both install and upgrade refuse it until
  `server.upgrade.acknowledgeLayout` is 3, and mail is down while it runs.
- cert-manager is tested in the lab, with a CA ClusterIssuer: issuing,
  renewal in place, and both rotation policies. It isn't in the nightly
  runs yet, and an ACME issuer isn't tested.
- The lab reaches the pods through port-forwards, so the Gateway API and
  Ingress routes are rendered and checked, but haven't carried live
  traffic in a test yet.
- The rendered manifests on the release page are the chart's defaults,
  with no seed or addresses: a starting point. Render your own with
  `helm template` and your values, and set `generateSecrets: false`.
- The guide now has every page but scaling and placement, which comes
  with the soak's numbers.

## 27.1.0-rc.1

The chart's first release, a release candidate: for test clusters and test
domains, not live mail. It runs server 27.1-rc.49, webmail 27.1-rc.16 and
console 27.1-rc.24, pinned by digest. The guide is at
https://docs.inbuxa.org/kubernetes/, and its page on testing a release
candidate says how to report what you find.

### Known limits
- Tested by us on kind only: Kubernetes 1.35, 1.36 and 1.37, amd64 and
  arm64, under Pod Security "restricted". Every night the lab runs the
  install and mail tests, killing pods, draining nodes and failing over
  PostgreSQL, NATS and S3 with mail flowing, installs through Argo CD and
  Flux, and the 27.1 crossing from a 2026.x store. Managed clouds and other
  distributions aren't tested yet: that's what tester reports are for.
- The week-long soak so far was a rehearsal on kind, on an earlier version
  of the chart. It passed, with no mail lost. The full soak, on a
  three-node cluster with the current chart, runs in January, before
  27.1.0.
- Push by subscription (`PUSH_URL` in `webmail.extraEnv`) works with one
  webmail replica only, and the chart refuses it with more
  (inbuxa-webmail#149). Push through the relay, the default, has no limit.
- The data store settings are `server.dataStore`, a read-only
  `config.json`: they change through the values, never in the console.
- The 27.1 crossing changes a 2026.x store's layout, which can't be undone
  without a backup taken first. The upgrade refuses it until
  `server.upgrade.acknowledgeLayout` is 3, and mail is down while it runs.
- Outbound mail can leave from the `core` pods too, not only `mta`: core
  has no role, so it runs every task, delivery included. Place `core`
  where your outbound address is, as you place `mta`. The egress check
  only follows `mta` for now.
- cert-manager itself isn't in the lab. Certificates from a TLS Secret,
  renewed in place, are tested; the Certificate the chart asks
  cert-manager for is rendered and checked only. It always makes a new
  key on renewal, which changes a DANE `3 1 1` record each time.
- The lab reaches the pods through port-forwards, so the Gateway API and
  Ingress routes are rendered and checked, but haven't carried live
  traffic in a test yet.
- The rendered manifests on the release page are the chart's defaults,
  with no seed or addresses: a starting point. Render your own with
  `helm template` and your values, and set `generateSecrets: false`.
- The guide has the pages for installing, mail in and out, troubleshooting
  and testing. Certificates, security, scaling, upgrading, backups,
  monitoring and the runbooks follow in later release candidates.

### Added
- The repository: the chart's layout, a values schema that refuses unknown
  keys, and CI (`helm lint` under Helm 4 and 3, kubeconform against
  Kubernetes 1.35 to 1.37, kube-linter, helm-unittest).
- The server, as three Deployments: `front` (client protocols and web),
  `mta` (as front, plus outbound delivery) and `core` (everything; two
  replicas that take turns with the scheduler and the alerts, server
  27.1-rc.40). The data store is a value, written as `config.json`; its
  secrets are Secrets mounted under `/etc/inbuxa/secrets`. `kubectl logs`
  shows each pod's log (server 27.1-rc.41 writes it to standard output as
  well as to its log file).
- Pods that run as a non-root user with every capability dropped, a
  read-only root filesystem and the RuntimeDefault seccomp profile. They
  listen on the standard mail ports through the namespaced sysctl
  `net.ipv4.ip_unprivileged_port_start`, which Pod Security "restricted"
  allows.
- A `mail` LoadBalancer Service (front and mta, client addresses kept) and an
  `http` ClusterIP Service (front and core), PodDisruptionBudgets, and
  spreading across nodes and zones.
- `server.seed`: the new store's setup (domain, administrator, blob store,
  coordinator, roles), applied once on install by a pre-install Job running
  the server's `--seed`, before any server pod starts.
- `server.upgrade`: before an upgrade or rollback rolls out, a Job on the
  new image asks the server what it does to the store (`--upgrade-plan`).
  A layout change waits for `upgrade.acknowledgeLayout`. When a layout step
  can't run with older pods up, the server Deployments are scaled to 0
  first, which a rolling update can't do. Then `--upgrade-store` upgrades
  the store.
- `webmail` and `console`, off by default: Deployments, Services, optional
  autoscalers and PodDisruptionBudgets, read-only root filesystems. The
  webmail keeps sessions in sealed cookies, so any replica serves any
  request, and signs in through the server's page. Its app and OAuth client
  secrets are a Secret the chart makes (kept across upgrades) or
  `webmail.existingSecret`, mounted as files rather than set in its
  environment; `webmail.previousAppSecret` reads the old app secret during a
  rotation. The webmail checks its read-only root at start (`IMMUTABLE`).
  Push goes through the webmail's relay, which any replica serves; the chart
  refuses `PUSH_URL` (push by subscription) in `webmail.extraEnv` unless the
  webmail runs exactly one replica (inbuxa-webmail#149).
  Every server pod is told both addresses, so it registers them as OAuth
  clients; the webmail's client secret reaches the server as a mounted file
  too (`INBUXA_WEBMAIL_CLIENT_SECRET_FILE`), never the environment.
- `routes`: the server's, the webmail's and the console's public addresses,
  each by host name, as Gateway API HTTPRoutes or one Ingress.
- The server counts clients by the address the ingress or gateway and the
  webmail pass on (`INBUXA_HTTP_USE_FORWARDED`), so failed sign-ins and
  anonymous requests aren't charged to the proxy: without it, enough wrong
  passwords between all users would ban the ingress for everyone.
  `server.trustedProxies` lists the proxies when the pod network isn't a
  private range. Needs server 27.1-rc.32; older servers ignore it.
- Certificates for the mail ports (`server.certificates`): TLS Secrets
  (`secrets`, or `certManager` to have the chart ask cert-manager for one)
  mounted in every server pod and reread within about two minutes of a
  renewal, with no restart; and `acmeHosts`, which routes the server's own
  ACME HTTP-01 challenges for the mail names to it. Needs server
  27.1-rc.33.
- Mail out from a known address (`server.egress`): with
  `expectedAddresses` and `checkUrl` set, a Job placed like the mta pods
  asks which address it leaves from after each install and upgrade, and
  records the answer on the mta Deployment as an event, a Warning when it
  isn't one of the expected addresses. It never fails an install. Its token
  may create events and nothing else. `podLabels` on each server group, for
  an egress gateway that selects the mta pods.
- Mail in through a load balancer that sends PROXY protocol v2
  (`server.services.mail.proxyProtocol`, off by default): the mail Service
  sends each port to a second listener in the pods that takes the client's
  address from the PROXY header, believed only from `trustedNetworks`, the
  load balancer's own addresses. It needs `externalTrafficPolicy: Local`, and
  server 27.1-rc.32.
- A pre-flight check before each server pod starts (`server.check`, on by
  default): an init container runs `inbuxa --check`, which opens the data
  store, writes, reads and deletes a small object in the blob store, and
  connects to NATS. A pod that can't use one stays in `Init:Error`, and its
  status names the part and why. The server container keeps its last log
  lines as its termination message too. Needs server 27.1-rc.33: an older
  server doesn't know `--check`.
- `tools/docs-pages.py --out <dir>` writes the docs' generated Kubernetes
  pages: the values reference, the Services and their ports, what each
  network policy lets in and out, and the alerts, from `helm template` with
  `ci/docs-values.yaml`. CI builds them, so a change that breaks one fails.
- `charts/inbuxa/VALUES.md`, every value with its default and what the
  schema allows, generated from values.yaml and the schema by
  `tools/values-reference.py`; CI fails when it's out of date. The schema
  checks resources (requests and limits as quantities) and annotation and
  node-selector maps (strings) too, and `tools/bad-values` holds values the
  chart must refuse before anything is applied, each for a stated reason.
- The server's, the webmail's and the console's `publicUrl` must be
  `https://`; plain `http://` is refused.
- Backups and store checks on a schedule. `server.backup` exports the
  whole store nightly to an S3 bucket (`inbuxa --export s3://...`), streamed
  while the server runs, into a folder per export with `export.json`
  written last; `inbuxa --import s3://bucket/prefix` restores the newest
  finished one. `server.storeCheck` runs a quick check nightly and a full
  one weekly; a check that finds problems fails its Job. With the metrics
  rules and kube-state-metrics, InbuxaBackupMissing and
  InbuxaStoreCheckFailed alert on them. Needs server 27.1-rc.34.
- Metrics (`server.metrics`, off by default). `prometheus`: every server
  pod serves `/metrics/prometheus` behind a username and a password the pods
  read as a file, and a headless Service lists them all, with a
  ServiceMonitor that scrapes each pod and labels its group. `rules`:
  PrometheusRules for a pod down, a cluster lease not renewed, a large or
  stuck queue, deliveries bouncing, a certificate about to expire, a slow
  data store, and (from kube-state-metrics) restarts and flapping readiness.
  `otlp`: push to an OpenTelemetry collector, the token from a Secret read as
  a file. `grafanaDashboard`: a dashboard for Grafana's sidecar.
  `networkPolicy.metricsFrom` lets Prometheus through when `httpFrom` is
  narrowed. Needs server 27.1-rc.34.
- `networkPolicy`, on by default: every pod starts from deny all, in and
  out, and gets only what it needs. The server takes mail on its listeners
  from anywhere and connects anywhere; `networkPolicy.httpFrom` and
  `networkPolicy.serverEgress` narrow its HTTP port and its egress. The
  webmail reaches DNS, the server and the web (`networkPolicy.webmailInternet`
  for remote images); the console reaches nothing. The seed and upgrade
  Jobs, which run before the release's own policies exist on a first
  install, are covered by copies of the two they need, run as hooks first.
  Every pod passes Pod Security "restricted", tested in enforce mode.
- Releases (K-C13): a `v*` tag releases the chart from `release/suite.yaml`,
  with the server, webmail and console images pinned by digest once their
  signatures check out; the chart pushed to GHCR and the Gitea registry and
  signed keyless with cosign; rendered manifests; a minisign-signed
  `SHA256SUMS`. `tools/verify-release.sh` checks all of it.
- GitOps (K-C14): `generateSecrets: false` makes the chart refuse to render
  without `webmail.existingSecret` and
  `server.metrics.prometheus.existingSecret`, for Argo CD and
  `helm template | kubectl apply`, which can't read back the secrets the
  chart makes and would replace them on every sync. Every hook also carries
  Argo CD's own annotations, so the order there is safe: the hook network
  policies, then the upgrade check (nothing to do on a new store), then the
  seed, which Argo runs on every sync and which does nothing on a seeded
  store.
- `server.shutdownDelaySeconds` (5 by default): a stopping server pod keeps
  serving that long, with a `preStop` sleep, while Kubernetes takes it out
  of the Services, so a request routed to it in that moment isn't refused.
