# 🔌 Automação de Rede com Ansible: backup de configuração e ACLs (Cisco + Huawei)

[![Lint](https://github.com/ryan-foramiglio/ansible-network-automation/actions/workflows/lint.yml/badge.svg)](https://github.com/ryan-foramiglio/ansible-network-automation/actions/workflows/lint.yml)
![Ansible](https://img.shields.io/badge/Ansible_Automation_Platform-EE0000?style=flat-square&logo=ansible&logoColor=white)
![Cisco IOS](https://img.shields.io/badge/Cisco_IOS-1BA0D7?style=flat-square&logo=cisco&logoColor=white)
![Huawei VRP](https://img.shields.io/badge/Huawei_VRP-FF0000?style=flat-square&logo=huawei&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)

Projeto de referência baseado numa automação que implementei em produção com **Ansible Automation Platform 2.6**, cobrindo **cerca de 600 switches (400 Huawei e 200 Cisco)**: backup de configuração e padronização de ACLs em escala.

> ⚠️ **Tudo aqui é fictício.** O inventário usa endereços de documentação ([RFC 5737](https://www.rfc-editor.org/rfc/rfc5737)) e não há nenhuma configuração, hostname ou credencial de cliente.

---

## O que este repositório faz

| Playbook | Função |
| :--- | :--- |
| `playbooks/backup.yml` | Coleta a configuração de cada switch e grava em `backups/AAAAMMDD/FABRICANTE/SITE/<host>.cfg`, sem as linhas que mudam a cada coleta (assim o diff entre backups mostra só mudança real). Gera um **relatório de falhas** e termina com erro se algum switch ficou sem backup, para o AAP disparar alerta. |
| `playbooks/acl.yml` | Aplica uma **ACL de gerência padronizada** nas linhas VTY (SSH), no formato de **GMUD**: pré-checagem, execução em lotes, validação e rollback. Suporta `--check --diff` para prévia sem alterar nada. |

```mermaid
flowchart LR
    AAP["AAP<br/>(agendamento semanal)"] --> PB["backup.yml"]
    PB --> C["Switches Cisco<br/>show running-config"]
    PB --> H["Switches Huawei<br/>display current-configuration"]
    C --> B["backups/AAAAMMDD/<br/>CISCO/SITE/host.cfg"]
    H --> B2["backups/AAAAMMDD/<br/>HUAWEI/SITE/host.cfg"]
    PB --> R["ERROS/relatorio_backup.txt"]
    R -->|"algum switch sem backup"| F["Job falha → alerta"]
```

---

## Estrutura

```text
.
├── ansible.cfg
├── requirements.yml              # coleções (netcommon, cisco.ios, community.network)
├── execution-environment.yml     # EE para o AAP (ansible-builder v3)
├── inventory/
│   ├── hosts.yml                 # switches → cisco_ios / huawei_vrp
│   └── group_vars/
│       ├── all.yml               # onde gravar os backups
│       ├── cisco_ios.yml         # comando de backup, regex de limpeza, VTY
│       ├── huawei_vrp.yml
│       └── switches/
│           ├── main.yml          # conexão network_cli
│           ├── acl.yml           # ACL de gerência (fonte única para os dois fabricantes)
│           └── vault.yml.example # credenciais para uso local
└── playbooks/
    ├── backup.yml
    ├── acl.yml
    ├── tasks/
    │   ├── backup_config.yml
    │   ├── acl_cisco_ios.yml
    │   └── acl_huawei_vrp.yml
    └── templates/
        └── relatorio_backup.txt.j2
```

---

## Como usar

### Pré-requisitos

```bash
# Opção 1: pacote completo (o Ansible 11 já traz as três coleções)
pip install "ansible>=11,<12" ansible-pylibssh

# Opção 2: ansible-core + coleções do Galaxy
pip install ansible-core ansible-pylibssh
ansible-galaxy collection install -r requirements.yml

# Credenciais (uso local; no AAP use uma credencial "Network")
cp inventory/group_vars/switches/vault.yml.example inventory/group_vars/switches/vault.yml
ansible-vault encrypt inventory/group_vars/switches/vault.yml
```

### Backup

```bash
ansible-playbook playbooks/backup.yml --ask-vault-pass                    # todos os switches
ansible-playbook playbooks/backup.yml -e target=huawei_vrp --ask-vault-pass # só Huawei
ansible-playbook playbooks/backup.yml --limit sw-sitea-cisco-01 --ask-vault-pass
```

Exemplo de relatório (`backups/AAAAMMDD/ERROS/relatorio_backup.txt`):

```text
Total de switches: 6
Com backup:        4
Sem backup:        2

Switches sem backup:
- sw-siteb-cisco-01 (CISCO / SITE_B): sem resposta (inacessível)
- sw-siteb-huawei-02 (HUAWEI / SITE_B): The command exited with a non-zero return code.
```

### ACL de gerência (GMUD)

```bash
# 1. Prévia: mostra o que mudaria, sem alterar nada
ansible-playbook playbooks/acl.yml --check --diff --ask-vault-pass

# 2. Piloto em um switch
ansible-playbook playbooks/acl.yml --limit sw-sitea-cisco-01 --ask-vault-pass

# 3. Execução em lotes de 20% (padrão)
ansible-playbook playbooks/acl.yml --ask-vault-pass
```

| Fase | Como o playbook trata |
| :--- | :--- |
| **Pré-checagem** | `assert` anti-lockout: aborta se o controller não estiver liberado na ACL. Backup automático em `backups/AAAAMMDD/PRE-GMUD/`. |
| **Execução** | `serial: 20%` e `max_fail_percentage: 0`: para no primeiro erro. Cisco via `cisco.ios.ios_acls` (`state: replaced`, idempotente). Huawei só aplica se a ACL ou o vínculo não estiverem conformes. |
| **Validação** | Relê a ACL e o vínculo nas VTY e confere cada rede liberada. |
| **Rollback** | Ver abaixo. |

**Rollback:** remover o vínculo da ACL nas VTY devolve o acesso imediatamente:

- Cisco: `line vty 0 15` → `no access-class MGMT-SSH in`
- Huawei: `user-interface vty 0 4` → `undo acl inbound`

Depois, se necessário, reaplicar o trecho da ACL salvo no backup `PRE-GMUD` daquele switch.

---

## Uso no Ansible Automation Platform

- **Projeto** apontando para este repositório e **inventário** com o grupo `switches` (filhos `cisco_ios` e `huawei_vrp`).
- **Credencial do tipo Network** no lugar do `vault.yml`.
- **Execution Environment** construído a partir do `execution-environment.yml`:

  ```bash
  ansible-builder build -t ee-network-automation:latest
  ```

- **Job Templates:**
  - *Backup de switches*: agendamento semanal; a variável de ambiente `BACKUP_ROOT` aponta para um volume persistente.
  - *GMUD: ACL de gerência*: survey com `target` e `acl_serial`; rodar primeiro em modo check.
- **Notificações** no status de falha: o backup falha de propósito quando algum switch fica sem backup.

---

## Nota sobre o Huawei

A coleção `community.network`, que traz o suporte a Huawei (`ce`), foi **descontinuada e não tem substituta oficial**. Ela está fixada em `>=5.0.0,<6.0.0` no `requirements.yml`, e o pacote `ansible` 11 é a última versão que ainda a inclui. Por isso o CI usa esse pacote.

Os comandos de configuração vão **numa única task** (`system-view` → comandos → `return`), porque o `network_cli` volta ao modo de usuário a cada nova task. Isso funciona tanto em **VRP (linha S)** quanto em **CloudEngine**; para CloudEngine em modo two-stage, use `huawei_commit: true`.

---

## Boas práticas aplicadas

- **Idempotência:** rodar de novo não muda nada se o switch já está conforme.
- **Check mode / diff** para prévia de mudança.
- **Execução em lotes** com parada no primeiro erro.
- **Proteção contra lockout** antes de mexer em ACL de acesso.
- **Backup antes de qualquer mudança.**
- **Credenciais fora do Git** (Vault ou credencial do AAP) e `host_key_checking` ligado.
- **CI com yamllint, syntax-check e ansible-lint** (perfil `production`).

---

## Autor

**Ryan Foramiglio**: Platform Engineer | OpenShift & Kubernetes | Ansible Automation Platform

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Ryan_Foramiglio-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ryan-foramiglio/)
[![GitHub](https://img.shields.io/badge/GitHub-ryan--foramiglio-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/ryan-foramiglio)
