# The Forge - A Personal Homelab

Infraestrutura de auto-hospedagem rodando na Oracle Cloud (ARM A1).

## Stack de serviços

| Serviço             | URL                        | Acesso                        |
| ------------------- | -------------------------- | ----------------------------- |
| Nextcloud           | cloud.maiahub.com.br       | Público                       |
| Collabora (Office)  | office.maiahub.com.br      | Público (via Nextcloud)       |
| Nginx Proxy Manager | npm.maiahub.com.br         | Tailscale                     |
| Portainer           | portainer.maiahub.com.br   | Tailscale                     |
| AdGuard Home        | adguard.maiahub.com.br     | Tailscale                     |
| Uptime Kuma         | uptimekuma.maiahub.com.br  | Tailscale                     |
| Netdata             | netdata.maiahub.com.br     | Tailscale                     |
| Hermes Agent        | hermes.maiahub.com.br      | Tailscale (painel) / Telegram |
| Jellyfin            | jellyfin.maiahub.com.br    | Público — *planejado*         |
| Dawarich            | dawarich.maiahub.com.br    | Tailscale — *planejado*       |

## Infraestrutura

- **Provider:** Oracle Cloud (ARM A1)
- **Shape:** VM.Standard.A1.Flex — 4 OCPU / 24 GB RAM
- **OS:** Ubuntu 26.04 LTS (upgrade de 24.04 em 2026-11-28)
- **Rede privada:** Tailscale (exit node + DNS)
- **VPN de saída:** Proton VPN (kill switch + split tunnel)

## Documentação

| Documento                                   | Descrição                                 |
| ------------------------------------------- | ----------------------------------------- |
| [Overview](docs/overview.md)                | Arquitetura completa, serviços, decisões  |
| [Runbook](RUNBOOK.md)                       | Operações do dia a dia                    |
| [Guias de execução](docs/phases/)           | Passo a passo de cada fase                |
| [ADRs](docs/decisions/)                     | Registro de decisões arquiteturais        |
| [Migration log](docs/migration-log.md)      | Diário da migração Hostinger → Oracle     |
| [Changelog](CHANGELOG.md)                   | Histórico de mudanças na infra            |
| [Diagrama de rede](docs/network-diagram.md) | Topologia, fluxo de tráfego, redes Docker |

## Repositório

[The Forge](https://github.com/rafaelmaia23/the-forge)

## Como replicar do zero

1. Configurar conta OCI
2. Executar `infrastructure/provision.sh` em VM Ubuntu 24.04 ARM
3. Seguir os READMEs de cada serviço em `services/`
4. Ver `RUNBOOK.md` para operações do dia a dia
