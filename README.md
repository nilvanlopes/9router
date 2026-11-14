# 9router na LAN

Dashboard: `http://9router.localnetwork`. Endpoint dos clientes:
`http://9router.localnetwork/v1`, com uma API key criada no dashboard.

Build próprio da [tag v0.5.111](https://github.com/decolua/9router/tree/v0.5.111),
fixada no commit `3a978a631ad65529c06e48ce495092d5bba29f46`. O arquivo-fonte é
verificado por SHA-256, Node 22 Alpine é fixado por digest e as dependências
ficam registradas no `package-lock.json`. O manifesto preserva as dependências
e os overrides do upstream, mantendo DOMPurify exatamente em 3.4.17. O Dockerfile
confere o manifesto contra o código fixado e instala com `npm ci`.

O build também aplica o ajuste local em `patches/` para permitir controlar
o túnel pelo dashboard autenticado em `.localnetwork`.

## Preparação e execução

O serviço roda no Docker Swarm, stack `ninerouter`, serviço `ninerouter_9router`.
A rede overlay externa `traefik-local` deve existir. O volume local existente
`ninerouter_data` é externo ao stack e precisa estar neste nó.
Se necessário, na raiz do repositório: `make setup-traefik-local-network`.

Gere o `.env` local

Ou, depois de criar o `.env`, na raiz: `make deploy-9router`.
Consulte `INITIAL_PASSWORD` no `.env` local para entrar e configure os provedores
e a API key dos clientes. Guarde o `.env` com o backup dos dados: trocar os
segredos pode invalidar sessões e chaves existentes.

A rota está em `../traefik/infra/traefik/dynamic/9router.yml`. O provider de
arquivos do Traefik acompanha esse diretório, sem labels de descoberta.
Ela usa o entrypoint `traefik_local`, `traefik-local-lan-only@file` e
`crowdsec@file`, encaminhando a `http://9router:20128`. A regra DNS curinga
`*.localnetwork` do AdGuard já cobre o hostname. O host Linux acessa o IP LAN
do Traefik pela interface IPvlan `local-lan` e usa o AdGuard para resolver
`.localnetwork`; veja [a configuração do host](../traefik/acesso-localnetwork-host/README.md).

## Ligar e desligar o túnel pelo dashboard

Abra `http://9router.localnetwork`, faça login e use o botão de ativar ou
desativar em **Tunnel**. O túnel fornece uma URL pública para usar a API fora
da sua rede. Outro computador da LAN já pode usar o endereço `.localnetwork`.

Na versão original, esses botões são limitados a localhost ou ao token
administrativo da CLI. Como o acesso aqui passa pelo Traefik, a versão
original responde `Local only: CLI token required` mesmo com o dashboard
logado.

O ajuste em `patches/` permite as operações de ativar e desativar o túnel
Cloudflare quando o pedido vem do endereço configurado em
`TUNNEL_DASHBOARD_ORIGIN` e tem uma sessão válida do dashboard. No stack,
esse endereço é `http://9router.localnetwork`. Ele precisa corresponder ao
endereço usado no navegador, incluindo `http` ou `https` e a porta, se houver.

Essa permissão exige login mesmo que a opção de exigir login do dashboard
seja desativada. Acesso pelo endereço público do túnel e as outras operações
administrativas continuam seguindo as restrições originais. A API key usada
pelas CLIs serve para chamar os modelos; ela não autoriza esses botões.

Os arquivos são aplicados durante o build. Se mudar a versão upstream, o
aplicador verifica os trechos que altera e interrompe o build caso seja
necessário revisar o ajuste. Para aplicar a configuração nesta instalação:

```bash
cd /home/pyu/docker/9router
./deploy.py
```

Depois, recarregue o painel. A configuração permite usar os botões; a criação
do túnel ainda depende de o contêiner conseguir baixar e executar o
`cloudflared` e alcançar a Cloudflare.

## Operação

```bash
cd /home/pyu/docker
make deploy-9router
make logs-9router
make restart-9router
docker service ls --filter name=ninerouter
docker service ps --no-trunc ninerouter_9router
# Shell na tarefa deste nó:
docker exec -it "$(docker ps -q --filter label=com.docker.swarm.service.name=ninerouter_9router)" /bin/sh
# Parar e iniciar mantendo dados e o limite de processos:
docker service scale ninerouter_9router=0
docker service scale ninerouter_9router=1
# Remover o serviço, preservando o volume externo:
docker stack rm ninerouter
```

`restart-9router` recria a tarefa no Swarm com a configuração existente.
Para reconstruir e publicar alterações, use `make deploy-9router`.
Não inicie o antigo container Compose enquanto a réplica Swarm estiver ativa.
Nunca remova `ninerouter_data`: ele contém credenciais e banco de dados.
Faça backup consistente com a réplica em zero e guarde todo o volume e `.env`.
Atualizações precisam reconstruir a imagem, pois o runtime não altera o código.

A migração de 26/10/2026 preservou o container Compose parado
`ninerouter-9router-1`, a imagem `local/9router:pre-swarm-20261026` e um backup
consistente em `backups/swarm-migration-20261026T.../`, com `.env`, Compose
anterior, inspect privado e `data.tar`. Para rollback imediato:

```bash
docker service scale ninerouter_9router=0
# Espere não haver tarefas em execução (incluindo tarefas em shutdown):
docker ps --filter label=com.docker.swarm.service.name=ninerouter_9router
docker start ninerouter-9router-1
```

O container parado continua referenciando sua imagem original. Esse rollback
usa os dados atuais do volume; restaurar `data.tar` só é necessário se os dados
também precisarem voltar ao instante do backup, sempre com todos os escritores
parados. Não execute simultaneamente o serviço e o container legado.

Para atualizar a versão, revise a release, o commit, o SHA-256 do arquivo,
o manifesto e os arquivos necessários ao runtime. Regenere o lockfile usando
a mesma base Node, revise a auditoria e teste o login, a rejeição de chamadas
sem chave e a persistência. O build Next.js baixa a fonte Inter do Google e
precisa de acesso à rede nessa etapa. Novas versões da base exigem atualizar
o digest e repetir o build.

O botão de atualização do dashboard mostra instruções voltadas à instalação
por npm. Nesta instalação, atualize a tag/commit fixados e reconstrua a imagem;
instalar pacotes dentro do container não atualiza os arquivos deste projeto.
Antes de uma atualização com dados existentes, salve uma cópia consistente do
volume e do `.env`. Backups locais ficam em `backups/`, ignorado pelo Git.
