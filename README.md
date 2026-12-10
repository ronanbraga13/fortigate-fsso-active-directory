# LAB FortiGate — FSSO e Active Directory

**Status: concluído | 10/12/2026**

Neste LAB implementei a integração do FortiGate com o Microsoft Active Directory utilizando Fortinet Single Sign-On (FSSO), com o objetivo de controlar a navegação de usuários a partir de seus grupos no domínio, sem exigir uma autenticação adicional no firewall.

Validei dois usuários diferentes utilizando o mesmo endpoint e o mesmo endereço IP, recebendo políticas de segurança distintas conforme a identidade identificada pelo FortiGate.

## Ambiente e topologia final

- PNETLab / FortiGate-VM (FortiOS 7.2.8).
- Windows Server 2019: controlador de domínio e DNS (DC01).
- Windows Server 2019: FSSO Collector Agent em servidor dedicado (FSSO01), modo polling.
- Windows 10: endpoint membro do domínio `lab.test`.

```mermaid
flowchart TD
    INET[Internet] --- FGT[FortiGate FW_MATRIZ]
    FGT --- WIN["Windows 10<br/>10.0.10.100/24"]
    FGT --- DC["DC01 - AD DS / DNS<br/>10.0.30.10/28"]
    FGT --- CA["FSSO01 - Collector Agent<br/>10.0.30.20/28"]
    CA -. Consulta de eventos de logon .-> DC
    FGT -. TCP 8000 .-> CA
    FGT -. LDAP TCP 389 .-> DC
```

| Equipamento | IP | Gateway |
| --- | --- | --- |
| Endpoint Windows | 10.0.10.100/24 | 10.0.10.1 |
| DC01 | 10.0.30.10/28 | 10.0.30.1 |
| FSSO01 | 10.0.30.20/28 | 10.0.30.17 |

Na topologia final, os três equipamentos foram conectados diretamente a interfaces do FortiGate. As interfaces dos servidores foram agrupadas na mesma zona, com comunicação interna permitida. O firewall realiza o roteamento e a aplicação das políticas.

## O que implementei

- Active Directory Domain Services e DNS interno para o domínio `lab.test`;
- organização dos usuários, computadores e grupos de segurança em OUs;
- ingresso do endpoint e do servidor FSSO no domínio;
- integração LDAP entre FortiGate e Active Directory;
- instalação e configuração do Collector Agent em servidor dedicado;
- integração do FortiGate com o Collector Agent por TCP/8000;
- reconhecimento automático da identidade e do grupo do usuário no firewall;
- políticas de navegação por identidade;
- bloqueio seletivo de URL usando Web Filter estático;
- auditoria das decisões de segurança em Forward Traffic e Security Events.

## Identidades e políticas

| Usuário de teste | Grupo AD | Política |
| --- | --- | --- |
| joao.silva | GRP_TI | PERMITE_FSSO_TI (ID 4) |
| pedro.costa | GRP_BLOQUEADO | ACESSO_GRP_BLOQUEADO (ID 5) |
| maria.santos | GRP_FINANCEIRO | Grupo preparado no AD; cenário não testado neste LAB |

A política de TI permite navegação sem o filtro restritivo. A política do grupo bloqueado permite tráfego sujeito ao perfil Web Filter, que bloqueia os domínios do YouTube testados. Ambas utilizam a identidade FSSO como critério de origem, além do endereço de rede.

## Resultados observados

| Validação | Resultado |
| --- | --- |
| Collector Agent | Connected — FSSO 5.0.0314 |
| Identidade de João Silva | IP 10.0.10.100, GRP_TI, autenticação FSSO |
| Navegação de João Silva | YouTube carregado; sessões aceitas na política ID 4 |
| Identidade de Pedro Costa | Mesmo endpoint e IP, identificado como PEDRO.COSTA nos logs |
| Navegação de Pedro Costa | Sessões HTTP aceitas na política ID 5 |
| Acesso de Pedro ao YouTube | youtube.com e youtube.com.br bloqueados nos logs de Web Filter |
| Forward Traffic de Pedro | Deny: UTM Blocked para www.youtube.com na política ID 5 |

O principal resultado foi demonstrar que **o mesmo computador e endereço IP podem receber tratamentos de segurança distintos conforme o usuário do domínio**.

O bloqueio de URL foi observado sem assinatura do FortiGuard Web Filter. A validação da página personalizada de bloqueio HTTPS e a inspeção SSL avançada ficaram fora do escopo final. O teste comprova os bloqueios registrados, não a cobertura de todas as formas de acesso ao serviço.

## Validação operacional

No FortiGate, utilizei os comandos abaixo para verificar a conexão do Collector Agent, os usuários recebidos e a tabela de autenticação:

```shell
diagnose debug enable
diagnose debug authd fsso server-status
diagnose debug authd fsso list
diagnose firewall auth list
diagnose debug disable
```

Em **Log & Report → Forward Traffic**, validei a identidade, o destino, a ação e a política correspondente. Em **Security Events → Web Filter**, confirmei as URLs bloqueadas.

[Detalhamento dos testes e evidências registradas](docs/validacao.md)

## Conclusão

A integração FSSO permite associar a atividade de rede à identidade do Active Directory e utilizar grupos de segurança como critério de autorização e filtragem. O LAB foi concluído após a validação prática da identificação de usuários, da aplicação de políticas distintas e dos registros de permissão e bloqueio.

Ambiente exclusivamente de laboratório. Senhas, chaves privadas, backups completos e dados de acesso não são publicados.
