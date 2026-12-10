# Validação do FSSO e controle de navegação

## 1. Conexão do Collector Agent e identificação

Após estabelecer comunicação TCP/8000 com o Collector Agent, validei a integração por CLI. Recorte dos resultados observados (sem segredos):

```text
Server Name   Connection Status   Version       Address
FSSO-MATRIZ   connected           FSSO 5.0.0314 10.0.30.20

IP: 10.0.10.100
User: JOAO.SILVA
Groups: CN=GRP_TI,OU=GRUPOS,OU=MATRIZ,DC=LAB,DC=TEST
Total number of logons listed: 1, filtered: 0
```

Na saída de `diagnose firewall auth list`, a entrada de 10.0.10.100 também apresentou JOAO.SILVA, tipo `fsso` e o grupo GRP_TI. Isso confirma que a informação do Collector Agent foi incorporada à tabela de autenticação do firewall.

## 2. Acesso permitido — João Silva

A política `PERMITE_FSSO_TI` (ID 4) foi configurada com origem na zona de usuários, endereço da rede da Matriz e grupo GRP_TI, saída MGMT, destino all, serviço ALL, ACCEPT e NAT.

Na captura de estatísticas da política foram observados:

| Indicador | Valor |
| --- | --- |
| Hit count | 198 |
| Sessões ativas | 19 |
| Total de bytes | 37,20 MB |

O navegador do endpoint carregou o YouTube. A captura de Forward Traffic mostrou sessões HTTPS aceitas, com origem JOAO.SILVA (10.0.10.100) e política ID 4.

## 3. Acesso restrito — Pedro Costa

Após a troca de usuário no mesmo endpoint, os registros passaram a identificar PEDRO.COSTA (10.0.10.100).

A política `ACESSO_GRP_BLOQUEADO` (ID 5) aplicou o perfil Web Filter para bloquear os domínios do YouTube testados.

| Origem | Destino | Resultado registrado |
| --- | --- | --- |
| PEDRO.COSTA (10.0.10.100) | https://www.youtube.com/ | Blocked (Web Filter) |
| PEDRO.COSTA (10.0.10.100) | https://www.youtube.com.br/ | Blocked (Web Filter) |
| PEDRO.COSTA (10.0.10.100) | www.youtube.com | Deny: UTM Blocked (Forward Traffic, ID 5) |
| PEDRO.COSTA (10.0.10.100) | Outros destinos HTTP | Accept (Forward Traffic, ID 5) |

As evidências comprovam o bloqueio seletivo nas sessões registradas. Não foi concluída a validação de uma página personalizada no navegador ou de todos os protocolos possíveis, incluindo QUIC.

## 4. Critério de conclusão

O LAB está concluído quanto à integração FSSO, identificação automática por usuário e aplicação de políticas distintas baseadas em grupos do Active Directory. O bloqueio foi comprovado pelos logs, sem depender da assinatura de categorização do FortiGuard.

Os resultados acima foram transcritos das capturas reais do laboratório. As imagens originais não fazem parte desta revisão textual do repositório.
