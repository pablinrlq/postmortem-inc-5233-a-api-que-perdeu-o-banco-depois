# Post mortem INC-5233: A api que perdeu o banco depois da migração

> Exercício de **Day 5** do treinamento *Descomplicando o Docker* (LINUXtips / plataforma MESA).
> **Cenário fictício de treinamento**: nenhum sistema, empresa ou cliente real foi afetado.

| | |
|---|---|
| Resultado da revisão | Aprovado na revisão da plataforma |
| MTTR (medido pela plataforma) | 2 min 13 s |
| Formato | post mortem sem culpados, 8 seções |

## Resumo

Após a migração CHG-2291 do docker-01 para o docker-02, a partir de 22:18 UTC a API do Giropops-Senhas respondeu 503 em 100% das requisições com erro "bad address 'db'". O deploy novo removeu o --link db e criou o banco na rede dedicada giropops-net, mas a API continuou na bridge padrão, onde não há resolução de nomes entre containers. Corrigido conectando a API à giropops-net no deploy-api.sh, sem publicar o banco no host.

## Impacto

Desde 22:18 UTC o probe externo GET /health respondeu 503 e 100% das gerações de senha falharam, deixando o Giropops-Senhas indisponível para todos os usuários até a correção. Os dados do banco não foram afetados. O reinício feito no plantão anterior não teve efeito e consumiu tempo de resposta.

## Detecção

Detectado pelo probe externo GET /health, que passou a responder 503 às 22:18 UTC, e o chamado foi escalado ao plantão às 22:40. O docker ps mostrava os dois containers Up, o que não indicava o problema de rede; o log da API trazia "bad address 'db'", mas não havia alerta específico de falha de resolução de nome nem teste de conectividade api->db após o deploy.

## Linha do tempo

- **15:27:24** — assumi o incidente
- **15:27:41** — `$ clear; ls /var/log/incidente/ /opt/giropops/; tail -n 15 /var/log/incidente/*; docker ps -a --format '{{.Names}} {{.Image}} {{.Status}} {{.Networks}} {{.Ports}}'; docker network ls; ls /opt/giropops; cat /opt/giropops/*.sh /opt/giropops/*.yml /opt/giropops/*.yaml 2>/dev/null | head -60` → Listei containers e redes e li o rastro. Revelou o estado real: api Up na rede bridge padrão e db Up na giropops-net, isto é, em redes diferentes; o plantão anterior registrou 503 com "bad address 'db'" e que reiniciar a api não mudou nada. O deploy-api.sh não tinha --network. Hipótese: a api não enxerga o db por estar fora da rede dele.
- **15:27:50** — `$ clear; head -30 /opt/giropops/MIGRACAO.md; docker exec api getent hosts db; echo rc=$?; sed -i 's| -p 5000:5000 \\| --network giropops-net \\\n -p 5000:5000 \\|' /opt/giropops/deploy-api.sh && cat /opt/giropops/deploy-api.sh && bash /opt/giropops/deploy-api.sh && sleep 4 && curl -s localhost:5000` → O MIGRACAO.md confirmou o gatilho: o --link db foi removido e o db recriado na giropops-net, sem ajustar a api. Corrigi o deploy-api.sh para --network giropops-net e refiz o deploy pelo script; /health passou a responder {status: ok, db: ok}, confirmando a hipótese.
- **15:28:25** — `$ clear; docker ps --format '{{.Names}} {{.Networks}} {{.Status}}'; docker exec api sh -c 'nslookup db; ping -c1 -W1 db; cat /etc/resolv.conf'` → A verificação do servidor ainda acusou que o nome db não resolvia. Conferi de dentro da api: agora na giropops-net, ping db respondeu de 172.18.0.2 pelo DNS embutido 127.0.0.11, mas o nslookup mostrou NXDOMAIN nos domínios de busca *.cluster.local herdados pelo resolv.conf do lab (ndots:5).
- **15:28:57** — `$ clear; docker exec api nslookup db >/dev/null 2>&1; echo nslookup=$?; docker exec api ping -c1 -W1 db >/dev/null 2>&1; echo ping=$?; docker exec api sh -c 'command -v getent nslookup ping python3 wget'; docker exec api python3 -c 'import socket;print(socket.gethostbyname("db"))'` → Medi os códigos de saída: ping db retornou 0, mas nslookup db retornou 1 por causa das consultas que falham nos domínios de busca. Entendi que a resolução funcionava, mas a checagem por nslookup falhava por essa configuração do ambiente.
- **15:29:07** — `$ clear; docker run --rm --network giropops-net --dns-search . --entrypoint nslookup giropops/senhas-api:2.4 db; echo rc=$?` → Testei em um container descartável na giropops-net com --dns-search . (sem domínios de busca): nslookup db respondeu 172.18.0.2 com código 0. Isso isolou os domínios de busca herdados como único motivo da falha restante.
- **15:29:37** — `$ clear; sed -i 's| --network giropops-net \\| --network giropops-net --dns-search . \\|' /opt/giropops/deploy-api.sh && grep -n network /opt/giropops/deploy-api.sh && bash /opt/giropops/deploy-api.sh >/dev/null && sleep 4 && docker exec api nslookup db >/dev/null 2>&1; echo nslookup=$?; curl -s loc…` → Incluí --dns-search . no deploy-api.sh, refiz o deploy e repeti os testes: nslookup db dentro da api retornou 0 e /health respondeu ok com db ok. A verificação do servidor passou.
- **22:18** — Cenário: probe externo GET /health passa a responder 503 logo após a migração CHG-2291; 100% das gerações de senha falham.
- **22:21** — Cenário: o plantão anterior reinicia a api; continua 503, porque o restart não muda a rede do container.
- **22:24** — Cenário: log do db mostra banco pronto e nenhuma conexão chegando, indicando problema de caminho de rede e não do banco.
- **22:40** — Cenário: chamado INC-5233 escalado para o plantão seguinte.
- **15:29:48** — conserto confirmado pelo servidor

## Causa raiz

No docker-01 a API alcançava o banco pelo --link db, que injeta o nome no /etc/hosts. Na migração o checklist removeu o --link (depreciado) e recriou o db na rede definida pelo usuário giropops-net para fechar a porta 6379 (SEC-118), mas o deploy-api.sh continuou subindo a api sem --network, ou seja, na bridge padrão. A bridge padrão não tem o DNS embutido do Docker para nomes de containers, e os dois containers ficaram em redes diferentes; assim o nome db não resolvia e a API não alcançava o banco. Reiniciar a api não mudava a rede, por isso não resolveu.

## Resolução

A correção principal foi colocar a api na mesma rede definida pelo usuário do banco: no /opt/giropops/deploy-api.sh acrescentei --network giropops-net ao docker container run, mantendo DB_HOST=db, DB_PORT=6379 e -p 5000:5000, sem publicar a 6379 (SEC-118) e sem usar IP. Na giropops-net o DNS embutido do Docker (127.0.0.11) resolve o nome db, o que a bridge padrão não faz. Refiz o deploy com bash deploy-api.sh, então a correção vale após restart e no próximo deploy. Na verificação do lab, o nslookup db falhava só por domínios de busca *.cluster.local herdados do ambiente; o teste com container descartável provou isso e acrescentei --dns-search . no mesmo script. Validação registrada no terminal: docker inspect com a api na giropops-net, ping e nslookup db retornando 172.18.0.2 com código 0, curl localhost:5000/health com {status: ok, db: ok} e o conserto confirmado pelo servidor.

## O que ajudou e o que atrapalhou

Ajudou: o MIGRACAO.md mostrando a remoção do --link e a nova rede giropops-net, o docker ps com a coluna de redes (api em bridge, db em giropops-net) e as anotações do plantão anterior com o erro "bad address 'db'". Atrapalhou: os dois containers apareciam Up, o restart da api parecia uma ação razoável mas não mudava nada, o deploy-api.sh não declarava a rede e, no lab, domínios de busca herdados faziam o nslookup retornar erro mesmo com o nome resolvendo.

## Ações para não repetir

1) Declarar a rede em todos os scripts de deploy (ou migrar para Docker Compose, que coloca os serviços na mesma rede por padrão). 2) Incluir no checklist de migração um teste de conectividade api->db por nome após o deploy. 3) Adicionar ao probe de saúde um alerta específico quando o /health indicar falha do banco. 4) Revisar o deploy da API junto com qualquer mudança de rede do banco.
