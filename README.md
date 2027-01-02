# mess.systems tech radar

The technology radar of **mess.systems**: which products and specifications the organisation uses, how firmly, and why.

It is a simplified radar in plain Markdown: one table, four rings, and one card per technology. There is no site and no generator; the files in this repository are the radar.

The radar covers the technologies named in the [mess.systems naming standard](https://github.com/mess-systems/naming-standard). Each card links back to the sections of the standard that name it.

## Rings

| Ring | Meaning |
|---|---|
| **Adopt** | The default choice. New work uses it unless a recorded reason says otherwise. |
| **Trial** | In use within a limited scope. New use outside that scope needs a reason. |
| **Assess** | Being evaluated. Not for production use until it moves to Trial or Adopt. |
| **Hold** | No new adoption. Existing use may continue until it is replaced. |

A technology may enter the radar at Assess while it is being evaluated; it leaves Assess for Trial, Adopt, or removal.

## Categories

Categories are the [domain codes](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#42-domains) of the naming standard, so the radar and the standard use one vocabulary. Each card names the capabilities it serves and the [blueprints](https://github.com/mess-systems/blueprints) it takes part in; technologies that serve every capability (configuration, provisioning, databases, telemetry, protocols) are marked **cross-cutting (platform)** instead of a single code; capabilities are taken from the standard's [capability codes](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#43-capability-codes-unique-across-all-domains).

| Code | Domain |
|---|---|
| `iam` | identity, access, PKI, secrets, passwords |
| `gov` | architecture, policy, CMDB, ADRs |
| `sec` | detection, vuln mgmt, SIEM |
| `net` | DNS, mesh, edge, firewall |
| `infra` | compute, storage, backup, hypervisor |
| `sdlc` | code, CI, artifacts, GitOps |
| `adlc` | AI/agent lifecycle, evals, policy sidecars |
| `obs` | metrics, logs, traces, alerting |
| `ai` | inference, gateway, speech, vision, agents |
| `data` | warehouse, pipelines, catalog, BI, document store |
| `itsm` | service desk, change |
| `collab` | chat, wiki, docs, video |
| `device` | employee devices, device-side agents, virtual desktops |

Codes from the standard that have no entry yet are not listed.

## Radar

| Technology | Category | Ring | Card | Capabilities | Blueprints |
|---|---|---|---|---|---|
| [ACME](technologies/acme.md) | `iam` | Adopt | [acme.md](technologies/acme.md) | `pki` |   |
| [Keycloak](technologies/keycloak.md) | `iam` | Adopt | [keycloak.md](technologies/keycloak.md) | `sso` | [`obs-mcp-readonly`](https://github.com/mess-systems/blueprints/tree/main/obs-mcp-readonly), [`infra-backup`](https://github.com/mess-systems/blueprints/tree/main/infra-backup), [`b2c-ai-platform`](https://github.com/mess-systems/blueprints/tree/main/b2c-ai-platform) |
| [OpenBao](technologies/openbao.md) | `iam` | Adopt | [openbao.md](technologies/openbao.md) | `secrets` | [`device-workstation-stages`](https://github.com/mess-systems/blueprints/tree/main/device-workstation-stages), [`infra-backup`](https://github.com/mess-systems/blueprints/tree/main/infra-backup), [`b2c-ai-platform`](https://github.com/mess-systems/blueprints/tree/main/b2c-ai-platform) |
| [OpenID Connect](technologies/oidc.md) | `iam` | Adopt | [oidc.md](technologies/oidc.md) | `sso` | [`infra-backup`](https://github.com/mess-systems/blueprints/tree/main/infra-backup), [`b2c-ai-platform`](https://github.com/mess-systems/blueprints/tree/main/b2c-ai-platform) |
| [SPIFFE](technologies/spiffe.md) | `iam` | Adopt | [spiffe.md](technologies/spiffe.md) | `spiffe` |   |
| [WebAuthn](technologies/webauthn.md) | `iam` | Adopt | [webauthn.md](technologies/webauthn.md) | `sso` | [`b2c-ai-platform`](https://github.com/mess-systems/blueprints/tree/main/b2c-ai-platform) |
| [OAuth 2.0](technologies/oauth-2.md) | `iam` | Adopt | [oauth-2.md](technologies/oauth-2.md) | `sso` | [`b2c-ai-platform`](https://github.com/mess-systems/blueprints/tree/main/b2c-ai-platform) |
| [JSON Web Token (JWT)](technologies/jwt.md) | `iam` | Adopt | [jwt.md](technologies/jwt.md) | `sso`, `gateway` | [`b2c-ai-platform`](https://github.com/mess-systems/blueprints/tree/main/b2c-ai-platform) |
| [Transport Layer Security (TLS)](technologies/tls.md) | `iam` | Adopt | [tls.md](technologies/tls.md) | `pki` | [`b2c-ai-platform`](https://github.com/mess-systems/blueprints/tree/main/b2c-ai-platform) |
| [Authentik](technologies/authentik.md) | `iam` | Trial | [authentik.md](technologies/authentik.md) | `sso` | [`b2c-ai-platform`](https://github.com/mess-systems/blueprints/tree/main/b2c-ai-platform) |
| [Pomerium](technologies/pomerium.md) | `iam` | Trial | [pomerium.md](technologies/pomerium.md) | `sso` |   |
| [SPIRE](technologies/spire.md) | `iam` | Trial | [spire.md](technologies/spire.md) | `endpoint`, `spiffe` | [`endpoint`](https://github.com/mess-systems/blueprints/tree/main/endpoint), [`infra-backup`](https://github.com/mess-systems/blueprints/tree/main/infra-backup) |
| [GitHub](technologies/github.md) | `iam` | Trial | [github.md](technologies/github.md) | `sso` | [`b2c-ai-platform`](https://github.com/mess-systems/blueprints/tree/main/b2c-ai-platform) |
| [FreeIPA](technologies/freeipa.md) | `iam` | Assess | [freeipa.md](technologies/freeipa.md) | `directory` |   |
| [Vaultwarden](technologies/vaultwarden.md) | `iam` | Assess | [vaultwarden.md](technologies/vaultwarden.md) | `passwords` | [`endpoint`](https://github.com/mess-systems/blueprints/tree/main/endpoint) |
| [Zitadel](technologies/zitadel.md) | `iam` | Assess | [zitadel.md](technologies/zitadel.md) | `b2b` | [`b2c-ai-platform`](https://github.com/mess-systems/blueprints/tree/main/b2c-ai-platform) |
| [Cloudflare Turnstile](technologies/cloudflare-turnstile.md) | `iam` | Assess | [cloudflare-turnstile.md](technologies/cloudflare-turnstile.md) | `sso` | [`b2c-ai-platform`](https://github.com/mess-systems/blueprints/tree/main/b2c-ai-platform) |
| [Okta](technologies/okta.md) | `iam` | Assess | [okta.md](technologies/okta.md) | `b2b` | [`b2c-ai-platform`](https://github.com/mess-systems/blueprints/tree/main/b2c-ai-platform) |
| [Microsoft Entra ID](technologies/microsoft-entra-id.md) | `iam` | Assess | [microsoft-entra-id.md](technologies/microsoft-entra-id.md) | `b2b` | [`b2c-ai-platform`](https://github.com/mess-systems/blueprints/tree/main/b2c-ai-platform) |
| [StrongDM](technologies/strongdm.md) | `iam` | Hold | [strongdm.md](technologies/strongdm.md) | `sso` |   |
| [Teleport](technologies/teleport.md) | `iam` | Hold | [teleport.md](technologies/teleport.md) | `sso` |   |
| [Open Policy Agent](technologies/opa.md) | `gov` | Adopt | [opa.md](technologies/opa.md) | `policy` |   |
| [MkDocs](technologies/mkdocs.md) | `gov` | Trial | [mkdocs.md](technologies/mkdocs.md) | `adr`, `archrepo` |   |
| [OpenFastTrace](technologies/openfasttrace.md) | `gov` | Trial | [openfasttrace.md](technologies/openfasttrace.md) | `archrepo`, `ci` |   |
| [NetBox](technologies/netbox.md) | `gov` | Trial | [netbox.md](technologies/netbox.md) | `cmdb` |   |
| [Opengrep](technologies/opengrep.md) | `sec` | Adopt | [opengrep.md](technologies/opengrep.md) | `scan` |   |
| [Suricata](technologies/suricata.md) | `sec` | Adopt | [suricata.md](technologies/suricata.md) | `ids` |   |
| [Trivy](technologies/trivy.md) | `sec` | Adopt | [trivy.md](technologies/trivy.md) | `scan` |   |
| [Wazuh](technologies/wazuh.md) | `sec` | Adopt | [wazuh.md](technologies/wazuh.md) | `endpoint`, `siem` | [`endpoint`](https://github.com/mess-systems/blueprints/tree/main/endpoint), [`infra-backup`](https://github.com/mess-systems/blueprints/tree/main/infra-backup) |
| [gitleaks](technologies/gitleaks.md) | `sec` | Trial | [gitleaks.md](technologies/gitleaks.md) | `scan` | [`adlc-app-pipeline`](https://github.com/mess-systems/blueprints/tree/main/adlc-app-pipeline) |
| [Cilium](technologies/cilium.md) | `net` | Adopt | [cilium.md](technologies/cilium.md) | `firewall` |   |
| [Keenetic](technologies/keenetic.md) | `net` | Adopt | [keenetic.md](technologies/keenetic.md) | `firewall` |   |
| [MikroTik](technologies/mikrotik.md) | `net` | Adopt | [mikrotik.md](technologies/mikrotik.md) | `firewall` |   |
| [NetBird](technologies/netbird.md) | `net` | Adopt | [netbird.md](technologies/netbird.md) | `endpoint`, `mesh` | [`endpoint`](https://github.com/mess-systems/blueprints/tree/main/endpoint) |
| [nftables](technologies/nftables.md) | `net` | Adopt | [nftables.md](technologies/nftables.md) | `firewall` | [`net-mesh`](https://github.com/mess-systems/blueprints/tree/main/net-mesh), [`data-sql-access`](https://github.com/mess-systems/blueprints/tree/main/data-sql-access) |
| [Traefik](technologies/traefik.md) | `net` | Adopt | [traefik.md](technologies/traefik.md) | `ingress` | [`obs-mcp-readonly`](https://github.com/mess-systems/blueprints/tree/main/obs-mcp-readonly) |
| [WireGuard](technologies/wireguard.md) | `net` | Adopt | [wireguard.md](technologies/wireguard.md) | `mesh` | [`net-mesh`](https://github.com/mess-systems/blueprints/tree/main/net-mesh), [`data-sql-access`](https://github.com/mess-systems/blueprints/tree/main/data-sql-access) |
| [Cloudflare](technologies/cloudflare.md) | `net` | Trial | [cloudflare.md](technologies/cloudflare.md) | `ingress` | [`b2c-ai-platform`](https://github.com/mess-systems/blueprints/tree/main/b2c-ai-platform) |
| [Ansible](technologies/ansible.md) | `infra` | Adopt | [ansible.md](technologies/ansible.md) | cross-cutting (platform) | [`endpoint`](https://github.com/mess-systems/blueprints/tree/main/endpoint), [`device-workstation-stages`](https://github.com/mess-systems/blueprints/tree/main/device-workstation-stages), [`infra-backup`](https://github.com/mess-systems/blueprints/tree/main/infra-backup) |
| [Cloudflare R2](technologies/cloudflare-r2.md) | `infra` | Adopt | [cloudflare-r2.md](technologies/cloudflare-r2.md) | `backup`, `storage` | [`infra-backup`](https://github.com/mess-systems/blueprints/tree/main/infra-backup) |
| [CloudNativePG](technologies/cloudnative-pg.md) | `infra` | Adopt | [cloudnative-pg.md](technologies/cloudnative-pg.md) | `k8s`, `backup` | [`infra-backup`](https://github.com/mess-systems/blueprints/tree/main/infra-backup) |
| [Kubernetes](technologies/kubernetes.md) | `infra` | Adopt | [kubernetes.md](technologies/kubernetes.md) | `k8s` | [`obs-mcp-readonly`](https://github.com/mess-systems/blueprints/tree/main/obs-mcp-readonly), [`infra-backup`](https://github.com/mess-systems/blueprints/tree/main/infra-backup) |
| [OpenTofu](technologies/opentofu.md) | `infra` | Adopt | [opentofu.md](technologies/opentofu.md) | cross-cutting (platform) |   |
| [Proxmox VE](technologies/proxmox-ve.md) | `infra` | Adopt | [proxmox-ve.md](technologies/proxmox-ve.md) | `compute` | [`device-workstation-stages`](https://github.com/mess-systems/blueprints/tree/main/device-workstation-stages), [`infra-backup`](https://github.com/mess-systems/blueprints/tree/main/infra-backup) |
| [RustFS](technologies/rustfs.md) | `infra` | Adopt | [rustfs.md](technologies/rustfs.md) | `storage` | [`device-workstation-stages`](https://github.com/mess-systems/blueprints/tree/main/device-workstation-stages) |
| [SMB 3](technologies/smb.md) | `infra` | Adopt | [smb.md](technologies/smb.md) | `backup`, `storage` | [`infra-backup`](https://github.com/mess-systems/blueprints/tree/main/infra-backup) |
| [Zstandard](technologies/zstd.md) | `infra` | Adopt | [zstd.md](technologies/zstd.md) | `backup` | [`infra-backup`](https://github.com/mess-systems/blueprints/tree/main/infra-backup) |
| [kubernetes-mcp-server](technologies/kubernetes-mcp-server.md) | `infra` | Trial | [kubernetes-mcp-server.md](technologies/kubernetes-mcp-server.md) | `k8s` | [`obs-mcp-readonly`](https://github.com/mess-systems/blueprints/tree/main/obs-mcp-readonly) |
| [Restic](technologies/restic.md) | `infra` | Trial | [restic.md](technologies/restic.md) | `backup` | [`device-workstation-stages`](https://github.com/mess-systems/blueprints/tree/main/device-workstation-stages), [`infra-backup`](https://github.com/mess-systems/blueprints/tree/main/infra-backup) |
| [kind and k3s](technologies/k3s.md) | `infra` | Assess | [k3s.md](technologies/k3s.md) | `k8s` |   |
| [Proxmox Backup Server](technologies/proxmox-backup-server.md) | `infra` | Assess | [proxmox-backup-server.md](technologies/proxmox-backup-server.md) | `backup` | [`infra-backup`](https://github.com/mess-systems/blueprints/tree/main/infra-backup) |
| [Restic rest-server](technologies/restic-rest-server.md) | `infra` | Assess | [restic-rest-server.md](technologies/restic-rest-server.md) | `backup` | [`infra-backup`](https://github.com/mess-systems/blueprints/tree/main/infra-backup) |
| [Kata Containers](technologies/kata-containers.md) | `infra` | Assess | [kata-containers.md](technologies/kata-containers.md) | `k8s` | [`sdlc-ci-runners`](https://github.com/mess-systems/blueprints/tree/main/sdlc-ci-runners) |
| [Cloudflare Workers](technologies/cloudflare-workers.md) | `infra` | Assess | [cloudflare-workers.md](technologies/cloudflare-workers.md) | `compute` | [`b2c-ai-platform`](https://github.com/mess-systems/blueprints/tree/main/b2c-ai-platform) |
| [Argo CD](technologies/argo-cd.md) | `sdlc` | Adopt | [argo-cd.md](technologies/argo-cd.md) | `gitops` | [`obs-mcp-readonly`](https://github.com/mess-systems/blueprints/tree/main/obs-mcp-readonly) |
| [Forgejo](technologies/forgejo.md) | `sdlc` | Adopt | [forgejo.md](technologies/forgejo.md) | `git` |   |
| [Harbor](technologies/harbor.md) | `sdlc` | Adopt | [harbor.md](technologies/harbor.md) | `oci` |   |
| [NORA](technologies/nora.md) | `sdlc` | Adopt | [nora.md](technologies/nora.md) | `hub-cache` | [`device-workstation-stages`](https://github.com/mess-systems/blueprints/tree/main/device-workstation-stages) |
| [SonarQube](technologies/sonarqube.md) | `sdlc` | Adopt | [sonarqube.md](technologies/sonarqube.md) | `scan` |   |
| [Unleash](technologies/unleash.md) | `sdlc` | Adopt | [unleash.md](technologies/unleash.md) | `flags` |   |
| [Git](technologies/git.md) | `sdlc` | Adopt | [git.md](technologies/git.md) | `git` | [`b2c-ai-platform`](https://github.com/mess-systems/blueprints/tree/main/b2c-ai-platform) |
| [Backstage](technologies/backstage.md) | `sdlc` | Trial | [backstage.md](technologies/backstage.md) |   |   |
| [Dev Containers](technologies/dev-containers.md) | `sdlc` | Trial | [dev-containers.md](technologies/dev-containers.md) | `endpoint`, `ci` | [`device-workstation-stages`](https://github.com/mess-systems/blueprints/tree/main/device-workstation-stages) |
| [Copier](technologies/copier.md) | `sdlc` | Trial | [copier.md](technologies/copier.md) | `delivery` | [`adlc-app-pipeline`](https://github.com/mess-systems/blueprints/tree/main/adlc-app-pipeline) |
| [Renovate](technologies/renovate.md) | `sdlc` | Trial | [renovate.md](technologies/renovate.md) | `delivery` | [`adlc-app-pipeline`](https://github.com/mess-systems/blueprints/tree/main/adlc-app-pipeline) |
| [GitHub Actions](technologies/github-actions.md) | `sdlc` | Trial | [github-actions.md](technologies/github-actions.md) | `ci` | [`adlc-app-pipeline`](https://github.com/mess-systems/blueprints/tree/main/adlc-app-pipeline), [`sdlc-ci-runners`](https://github.com/mess-systems/blueprints/tree/main/sdlc-ci-runners) |
| [Jenkins](technologies/jenkins.md) | `sdlc` | Assess | [jenkins.md](technologies/jenkins.md) | `ci` |   |
| [Actions Runner Controller](technologies/actions-runner-controller.md) | `sdlc` | Assess | [actions-runner-controller.md](technologies/actions-runner-controller.md) | `ci` | [`sdlc-ci-runners`](https://github.com/mess-systems/blueprints/tree/main/sdlc-ci-runners) |
| [BuildKit](technologies/buildkit.md) | `sdlc` | Assess | [buildkit.md](technologies/buildkit.md) | `ci` | [`sdlc-ci-runners`](https://github.com/mess-systems/blueprints/tree/main/sdlc-ci-runners) |
| [Attic](technologies/attic.md) | `sdlc` | Assess | [attic.md](technologies/attic.md) | `packages` | [`device-workstation-stages`](https://github.com/mess-systems/blueprints/tree/main/device-workstation-stages) |
| [IDPBuilder](technologies/idpbuilder.md) | `sdlc` | Assess | [idpbuilder.md](technologies/idpbuilder.md) |   |   |
| [OpenChoreo](technologies/openchoreo.md) | `sdlc` | Assess | [openchoreo.md](technologies/openchoreo.md) |   |   |
| [Red Hat Developer Hub (community build)](technologies/redhat-developer-hub.md) | `sdlc` | Assess | [redhat-developer-hub.md](technologies/redhat-developer-hub.md) |   |   |
| [Backstage only for a skills catalog](technologies/backstage-skills-catalog.md) | `sdlc` | Hold | [backstage-skills-catalog.md](technologies/backstage-skills-catalog.md) |   |   |
| [Custom portal like Backstage](technologies/custom-portal-like-backstage.md) | `sdlc` | Hold | [custom-portal-like-backstage.md](technologies/custom-portal-like-backstage.md) |   |   |
| [Alertmanager](technologies/alertmanager.md) | `obs` | Adopt | [alertmanager.md](technologies/alertmanager.md) | `alerts` | [`infra-backup`](https://github.com/mess-systems/blueprints/tree/main/infra-backup) |
| [Grafana](technologies/grafana.md) | `obs` | Adopt | [grafana.md](technologies/grafana.md) | `dashboards` | [`obs-mcp-readonly`](https://github.com/mess-systems/blueprints/tree/main/obs-mcp-readonly) |
| [Grafana Loki](technologies/loki.md) | `obs` | Adopt | [loki.md](technologies/loki.md) | `logs` | [`obs-mcp-readonly`](https://github.com/mess-systems/blueprints/tree/main/obs-mcp-readonly), [`infra-backup`](https://github.com/mess-systems/blueprints/tree/main/infra-backup) |
| [Grafana Tempo](technologies/tempo.md) | `obs` | Adopt | [tempo.md](technologies/tempo.md) | `traces` | [`adlc-agent-evals`](https://github.com/mess-systems/blueprints/tree/main/adlc-agent-evals) |
| [OpenLLMetry](technologies/openllmetry.md) | `obs` | Adopt | [openllmetry.md](technologies/openllmetry.md) | `llm-traces` |   |
| [OpenTelemetry](technologies/opentelemetry.md) | `obs` | Adopt | [opentelemetry.md](technologies/opentelemetry.md) | cross-cutting (platform) |   |
| [Prometheus](technologies/prometheus.md) | `obs` | Adopt | [prometheus.md](technologies/prometheus.md) | `metrics` | [`obs-mcp-readonly`](https://github.com/mess-systems/blueprints/tree/main/obs-mcp-readonly), [`device-workstation-stages`](https://github.com/mess-systems/blueprints/tree/main/device-workstation-stages), [`infra-backup`](https://github.com/mess-systems/blueprints/tree/main/infra-backup) |
| [mcp-grafana](technologies/mcp-grafana.md) | `obs` | Trial | [mcp-grafana.md](technologies/mcp-grafana.md) | `dashboards` | [`obs-mcp-readonly`](https://github.com/mess-systems/blueprints/tree/main/obs-mcp-readonly) |
| [Telegraf](technologies/telegraf.md) | `obs` | Trial | [telegraf.md](technologies/telegraf.md) | `metrics` |   |
| [Zabbix](technologies/zabbix.md) | `obs` | Assess | [zabbix.md](technologies/zabbix.md) | `alerts` |   |
| [CubeSandbox](technologies/cubesandbox.md) | `adlc` | Adopt | [cubesandbox.md](technologies/cubesandbox.md) | `sandbox` |   |
| [DeepEval](technologies/deepeval.md) | `adlc` | Adopt | [deepeval.md](technologies/deepeval.md) | `evals` | [`adlc-agent-evals`](https://github.com/mess-systems/blueprints/tree/main/adlc-agent-evals) |
| [agentregistry](technologies/agentregistry.md) | `adlc` | Trial | [agentregistry.md](technologies/agentregistry.md) | `registry` |   |
| [promptfoo](technologies/promptfoo.md) | `adlc` | Trial | [promptfoo.md](technologies/promptfoo.md) | `evals` | [`adlc-agent-evals`](https://github.com/mess-systems/blueprints/tree/main/adlc-agent-evals) |
| [OpenSpec](technologies/openspec.md) | `adlc` | Trial | [openspec.md](technologies/openspec.md) | `delivery` | [`adlc-app-pipeline`](https://github.com/mess-systems/blueprints/tree/main/adlc-app-pipeline) |
| [AGENTS.md](technologies/agents-md.md) | `adlc` | Trial | [agents-md.md](technologies/agents-md.md) | `skills` | [`adlc-app-pipeline`](https://github.com/mess-systems/blueprints/tree/main/adlc-app-pipeline) |
| [Agent Skills](technologies/agent-skills.md) | `adlc` | Trial | [agent-skills.md](technologies/agent-skills.md) | `skills` | [`adlc-app-pipeline`](https://github.com/mess-systems/blueprints/tree/main/adlc-app-pipeline) |
| [skills-registry](technologies/skills-registry.md) | `adlc` | Trial | [skills-registry.md](technologies/skills-registry.md) | `skills`, `registry` | [`b2c-ai-platform`](https://github.com/mess-systems/blueprints/tree/main/b2c-ai-platform) |
| [agentevals](technologies/agentevals.md) | `adlc` | Assess | [agentevals.md](technologies/agentevals.md) | `evals` | [`adlc-agent-evals`](https://github.com/mess-systems/blueprints/tree/main/adlc-agent-evals) |
| [SimPy](technologies/simpy.md) | `adlc` | Assess | [simpy.md](technologies/simpy.md) |   |   |
| [Google OR-Tools](technologies/or-tools.md) | `adlc` | Assess | [or-tools.md](technologies/or-tools.md) | `delivery` |   |
| [agentgateway](technologies/agentgateway.md) | `ai` | Adopt | [agentgateway.md](technologies/agentgateway.md) | `gateway` | [`endpoint`](https://github.com/mess-systems/blueprints/tree/main/endpoint), [`obs-mcp-readonly`](https://github.com/mess-systems/blueprints/tree/main/obs-mcp-readonly), [`adlc-agent-evals`](https://github.com/mess-systems/blueprints/tree/main/adlc-agent-evals), [`b2c-ai-platform`](https://github.com/mess-systems/blueprints/tree/main/b2c-ai-platform) |
| [Langfuse](technologies/langfuse.md) | `ai` | Adopt | [langfuse.md](technologies/langfuse.md) | `llm-traces` | [`adlc-agent-evals`](https://github.com/mess-systems/blueprints/tree/main/adlc-agent-evals), [`b2c-ai-platform`](https://github.com/mess-systems/blueprints/tree/main/b2c-ai-platform) |
| [LangGraph](technologies/langgraph.md) | `ai` | Adopt | [langgraph.md](technologies/langgraph.md) | `inference` |   |
| [LiveKit](technologies/livekit.md) | `ai` | Adopt | [livekit.md](technologies/livekit.md) | `stt` |   |
| [Model Context Protocol](technologies/mcp.md) | `ai` | Adopt | [mcp.md](technologies/mcp.md) | cross-cutting (platform) | [`obs-mcp-readonly`](https://github.com/mess-systems/blueprints/tree/main/obs-mcp-readonly) |
| [TinyFish](technologies/tinyfish.md) | `ai` | Adopt | [tinyfish.md](technologies/tinyfish.md) | `inference` |   |
| [Unsloth](technologies/unsloth.md) | `ai` | Adopt | [unsloth.md](technologies/unsloth.md) | `inference` |   |
| [vLLM](technologies/vllm.md) | `ai` | Adopt | [vllm.md](technologies/vllm.md) | `inference` |   |
| [DeepSeek Harness](technologies/deepseek-harness.md) | `ai` | Trial | [deepseek-harness.md](technologies/deepseek-harness.md) | `inference` | [`b2c-ai-platform`](https://github.com/mess-systems/blueprints/tree/main/b2c-ai-platform) |
| [kagent](technologies/kagent.md) | `ai` | Trial | [kagent.md](technologies/kagent.md) | `inference` | [`adlc-agent-evals`](https://github.com/mess-systems/blueprints/tree/main/adlc-agent-evals) |
| [Langflow](technologies/langflow.md) | `ai` | Trial | [langflow.md](technologies/langflow.md) | `inference` |   |
| [Laya](technologies/laya.md) | `ai` | Trial | [laya.md](technologies/laya.md) | `guard` |   |
| [agentdesktop](technologies/agentdesktop.md) | `ai` | Trial | [agentdesktop.md](technologies/agentdesktop.md) | `endpoint` | [`endpoint`](https://github.com/mess-systems/blueprints/tree/main/endpoint) |
| [LibreChat](technologies/librechat.md) | `ai` | Trial | [librechat.md](technologies/librechat.md) | `assistant` | [`endpoint`](https://github.com/mess-systems/blueprints/tree/main/endpoint) |
| [Onyx](technologies/onyx.md) | `ai` | Trial | [onyx.md](technologies/onyx.md) | `kb` |   |
| [Mess Harness](technologies/mess-harness.md) | `ai` | Trial | [mess-harness.md](technologies/mess-harness.md) | `assistant` | [`b2c-ai-platform`](https://github.com/mess-systems/blueprints/tree/main/b2c-ai-platform) |
| [Hermes Agent](technologies/hermes-agent.md) | `ai` | Trial | [hermes-agent.md](technologies/hermes-agent.md) | `assistant` |  |
| [Nano Banana 3](technologies/nano-banana-3.md) | `ai` | Trial | [nano-banana-3.md](technologies/nano-banana-3.md) | `inference` |  |
| [OpenRouter](technologies/openrouter.md) | `ai` | Trial | [openrouter.md](technologies/openrouter.md) | `inference` |  |
| [llama.cpp](technologies/llama-cpp.md) | `ai` | Assess | [llama-cpp.md](technologies/llama-cpp.md) | `inference` |   |
| [Mem0](technologies/mem0.md) | `ai` | Assess | [mem0.md](technologies/mem0.md) | `kb` |   |
| [LiteLLM](technologies/litellm.md) | `ai` | Hold | [litellm.md](technologies/litellm.md) | `gateway` |   |
| [Activepieces](technologies/activepieces.md) | `data` | Adopt | [activepieces.md](technologies/activepieces.md) | `orchestrate` |   |
| [Apache Airflow](technologies/airflow.md) | `data` | Adopt | [airflow.md](technologies/airflow.md) | `orchestrate` |   |
| [Apache CouchDB](technologies/couchdb.md) | `data` | Adopt | [couchdb.md](technologies/couchdb.md) | `docstore` |   |
| [Apache Superset](technologies/superset.md) | `data` | Adopt | [superset.md](technologies/superset.md) | `bi` |   |
| [ClickHouse](technologies/clickhouse.md) | `data` | Adopt | [clickhouse.md](technologies/clickhouse.md) | `warehouse` |   |
| [DBeaver Community](technologies/dbeaver.md) | `data` | Adopt | [dbeaver.md](technologies/dbeaver.md) | `sql` | [`data-sql-access`](https://github.com/mess-systems/blueprints/tree/main/data-sql-access) |
| [dbt](technologies/dbt.md) | `data` | Adopt | [dbt.md](technologies/dbt.md) | `transform` |   |
| [DuckDB](technologies/duckdb.md) | `data` | Adopt | [duckdb.md](technologies/duckdb.md) | `sql` |   |
| [MarkItDown](technologies/markitdown.md) | `data` | Adopt | [markitdown.md](technologies/markitdown.md) | `convert` |   |
| [OpenMetadata](technologies/openmetadata.md) | `data` | Adopt | [openmetadata.md](technologies/openmetadata.md) | `data-catalog` |   |
| [PostgreSQL](technologies/postgresql.md) | `data` | Adopt | [postgresql.md](technologies/postgresql.md) | cross-cutting (platform) | [`infra-backup`](https://github.com/mess-systems/blueprints/tree/main/infra-backup), [`b2c-ai-platform`](https://github.com/mess-systems/blueprints/tree/main/b2c-ai-platform) |
| [S3 API](technologies/s3.md) | `data` | Adopt | [s3.md](technologies/s3.md) | `objects` | [`infra-backup`](https://github.com/mess-systems/blueprints/tree/main/infra-backup) |
| [Temporal](technologies/temporal.md) | `data` | Adopt | [temporal.md](technologies/temporal.md) | `orchestrate` |   |
| [Cube](technologies/cube.md) | `data` | Trial | [cube.md](technologies/cube.md) | `semantic` | [`semantic-layer-cube`](https://github.com/mess-systems/blueprints/tree/main/semantic-layer-cube) |
| [DataGrip](technologies/datagrip.md) | `data` | Assess | [datagrip.md](technologies/datagrip.md) | `sql` | [`data-sql-access`](https://github.com/mess-systems/blueprints/tree/main/data-sql-access) |
| [Qdrant](technologies/qdrant.md) | `data` | Assess | [qdrant.md](technologies/qdrant.md) | `kb` |   |
| [SurrealDB](technologies/surrealdb.md) | `data` | Assess | [surrealdb.md](technologies/surrealdb.md) | `docstore` |   |
| [Cloudflare D1](technologies/cloudflare-d1.md) | `data` | Assess | [cloudflare-d1.md](technologies/cloudflare-d1.md) | `sql` | [`b2c-ai-platform`](https://github.com/mess-systems/blueprints/tree/main/b2c-ai-platform) |
| [DBOS Transact](technologies/dbos.md) | `data` | Assess | [dbos.md](technologies/dbos.md) | `orchestrate` |   |
| [PM4Py](technologies/pm4py.md) | `data` | Assess | [pm4py.md](technologies/pm4py.md) |   |   |
| [marimo](technologies/marimo.md) | `data` | Assess | [marimo.md](technologies/marimo.md) | `bi` |   |
| [DataHub](technologies/datahub.md) | `data` | Hold | [datahub.md](technologies/datahub.md) | `data-catalog` |   |
| [Kestra](technologies/kestra.md) | `data` | Hold | [kestra.md](technologies/kestra.md) | `orchestrate` |   |
| [n8n](technologies/n8n.md) | `data` | Hold | [n8n.md](technologies/n8n.md) | `orchestrate` |   |
| [Absurd](technologies/absurd.md) | `data` | Hold | [absurd.md](technologies/absurd.md) | `orchestrate` |   |
| [Inngest](technologies/inngest.md) | `data` | Hold | [inngest.md](technologies/inngest.md) | `orchestrate` |   |
| [Restate](technologies/restate.md) | `data` | Hold | [restate.md](technologies/restate.md) | `orchestrate` |   |
| [GLPI](technologies/glpi.md) | `itsm` | Hold | [glpi.md](technologies/glpi.md) | `service-desk` |   |
| [Matrix](technologies/matrix.md) | `collab` | Adopt | [matrix.md](technologies/matrix.md) | `chat` | [`endpoint`](https://github.com/mess-systems/blueprints/tree/main/endpoint) |
| [Mermaid](technologies/mermaid.md) | `collab` | Adopt | [mermaid.md](technologies/mermaid.md) | `docs` |  |
| [IBM Plex](technologies/ibm-plex.md) | `collab` | Adopt | [ibm-plex.md](technologies/ibm-plex.md) | `docs` |  |
| [Mattermost](technologies/mattermost.md) | `collab` | Trial | [mattermost.md](technologies/mattermost.md) | `chat` |   |
| [D2](technologies/d2.md) | `collab` | Trial | [d2.md](technologies/d2.md) | `docs` |  |
| [Figma](technologies/figma.md) | `collab` | Trial | [figma.md](technologies/figma.md) | `docs` |  |
| [Docker](technologies/docker.md) | `device` | Adopt | [docker.md](technologies/docker.md) | `endpoint` |   |
| [Kasm Workspaces](technologies/kasm-workspaces.md) | `device` | Adopt | [kasm-workspaces.md](technologies/kasm-workspaces.md) | `vdi` | [`endpoint`](https://github.com/mess-systems/blueprints/tree/main/endpoint) |
| [RustDesk](technologies/rustdesk.md) | `device` | Adopt | [rustdesk.md](technologies/rustdesk.md) | `endpoint` | [`endpoint`](https://github.com/mess-systems/blueprints/tree/main/endpoint) |
| [Ubuntu LTS](technologies/ubuntu-lts.md) | `device` | Adopt | [ubuntu-lts.md](technologies/ubuntu-lts.md) | `endpoint` | [`endpoint`](https://github.com/mess-systems/blueprints/tree/main/endpoint), [`device-workstation-stages`](https://github.com/mess-systems/blueprints/tree/main/device-workstation-stages) |
| [WinBoat](technologies/winboat.md) | `device` | Adopt | [winboat.md](technologies/winboat.md) | `endpoint` | [`endpoint`](https://github.com/mess-systems/blueprints/tree/main/endpoint) |
| [chezmoi](technologies/chezmoi.md) | `device` | Trial | [chezmoi.md](technologies/chezmoi.md) | `endpoint` | [`endpoint`](https://github.com/mess-systems/blueprints/tree/main/endpoint), [`device-workstation-stages`](https://github.com/mess-systems/blueprints/tree/main/device-workstation-stages) |
| [Fleet](technologies/fleet.md) | `device` | Trial | [fleet.md](technologies/fleet.md) | `endpoint` | [`endpoint`](https://github.com/mess-systems/blueprints/tree/main/endpoint), [`device-workstation-stages`](https://github.com/mess-systems/blueprints/tree/main/device-workstation-stages) |
| [Podman](technologies/podman.md) | `device` | Trial | [podman.md](technologies/podman.md) | `endpoint` | [`endpoint`](https://github.com/mess-systems/blueprints/tree/main/endpoint), [`device-workstation-stages`](https://github.com/mess-systems/blueprints/tree/main/device-workstation-stages) |
| [Coder](technologies/coder.md) | `device` | Assess | [coder.md](technologies/coder.md) | `vdi` | [`device-workstation-stages`](https://github.com/mess-systems/blueprints/tree/main/device-workstation-stages) |
| [Determinate Nix Installer](technologies/determinate-nix-installer.md) | `device` | Assess | [determinate-nix-installer.md](technologies/determinate-nix-installer.md) | `endpoint` | [`device-workstation-stages`](https://github.com/mess-systems/blueprints/tree/main/device-workstation-stages) |
| [Fedora Atomic Desktops](technologies/fedora-atomic.md) | `device` | Assess | [fedora-atomic.md](technologies/fedora-atomic.md) | `endpoint` | [`device-workstation-stages`](https://github.com/mess-systems/blueprints/tree/main/device-workstation-stages) |
| [Nix and NixOS](technologies/nix.md) | `device` | Assess | [nix.md](technologies/nix.md) | `endpoint` | [`device-workstation-stages`](https://github.com/mess-systems/blueprints/tree/main/device-workstation-stages) |
| [Omarchy](technologies/omarchy.md) | `device` | Assess | [omarchy.md](technologies/omarchy.md) | `endpoint` | [`endpoint`](https://github.com/mess-systems/blueprints/tree/main/endpoint), [`device-workstation-stages`](https://github.com/mess-systems/blueprints/tree/main/device-workstation-stages) |
| [Toolbx and Distrobox](technologies/toolbx-distrobox.md) | `device` | Assess | [toolbx-distrobox.md](technologies/toolbx-distrobox.md) | `endpoint` | [`device-workstation-stages`](https://github.com/mess-systems/blueprints/tree/main/device-workstation-stages) |
| [CachyOS](technologies/cachyos.md) | `device` | Hold | [cachyos.md](technologies/cachyos.md) | `endpoint` | [`endpoint`](https://github.com/mess-systems/blueprints/tree/main/endpoint), [`device-workstation-stages`](https://github.com/mess-systems/blueprints/tree/main/device-workstation-stages) |

## Cards

Every card in [technologies/](technologies/) has the same sections:

- **What it is**: two or three lines and a link to the official site.
- **Why mess.systems uses it**: the role it plays, tied to the naming standard.
- **Alternatives considered**: comparable options and why this one.
- **Where it applies**: links to the sections of the naming standard that name it.
- **Capabilities and blueprints**: the [capability codes](https://github.com/mess-systems/naming-standard/blob/main/01-naming-conventions.md#43-capability-codes-unique-across-all-domains) the technology serves and the [blueprints](https://github.com/mess-systems/blueprints) (reference architectures) it takes part in.
- **Review trigger**: the event that reopens the decision.
- **History**: every ring change with its date.

## Changing the radar

A ring change, a new entry, or a removal is a pull request with a short rationale. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

Text licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE) ([license deed](https://creativecommons.org/licenses/by/4.0/)). You may share and adapt it, including commercially, with attribution: "mess.systems tech radar (https://github.com/mess-systems/tech-radar), CC BY 4.0".
