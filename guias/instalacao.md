# Guia de instalação do Tainá

Este guia acompanha você na instalação e nos cuidados do dia a dia. Para escolher
como chegar à caixa de fora da rede local, consulte o
[guia de acesso remoto](acesso-remoto.md). Para conferir e ensaiar cópias de
segurança, consulte o [runbook de backup e restauração](runbook-backup-restore.md).

## O que você vai precisar

- Uma máquina que possa ficar ligada: um Raspberry Pi, mini PC ou servidor.
  O [guia de hardware](compras-hardware.md) apresenta opções.
- Docker Engine e Docker Compose v2 instalados na máquina.
- Um nome para acessar o Tainá, como `arquivos.suacomunidade.org`, e um
  serviço HTTPS na frente do Tainá. O
  [guia de acesso remoto](acesso-remoto.md) explica as opções.
- Um disco ou armazenamento de rede para guardar cópias de segurança fora do
  disco principal, se possível.

O Tainá mantém os arquivos da comunidade nos volumes do Docker. A cópia de
segurança deve ficar em outro disco ou armazenamento de rede para continuar
disponível se o disco principal falhar.

## 1. Prepare a pasta de instalação

Obtenha a pasta `deploy/compose` do repositório do Tainá. Por exemplo, em Linux,
baixe o repositório e copie o conjunto de arquivos para uma pasta própria:

```sh
git clone --depth 1 https://github.com/taina-labs/taina.git taina-source
mkdir -p "$HOME/taina-compose"
cp -R taina-source/deploy/compose/. "$HOME/taina-compose/"
cd "$HOME/taina-compose"
```

A pasta de operação contém `compose.yaml`, o programa `taina` e
`taina.conf.example`. Inicialize a configuração e a pasta padrão de backups:

```sh
./taina init
```

Esse comando cria `taina.conf` a partir do exemplo, sem substituir uma
configuração que já exista. Também cria a pasta local `backups`.

## 2. Configure o endereço e o backup

Abra `taina.conf` em um editor de texto. Os valores abaixo são exemplos.
Troque o nome pelo mesmo endereço que as pessoas vão abrir no navegador:

```ini
hostname = arquivos.suacomunidade.org
url_scheme = https
url_port = 443
backup_enabled = true
backup_dir = /app/backups
```

- `hostname` é somente o nome do host, sem `https://`, caminho ou porta.
- `url_scheme` deve ser `https`.
- `url_port` deve ser `443`.
- `backup_enabled` já vem como `true`.
- `backup_dir` já vem como `/app/backups`, o caminho usado pelo serviço
  dentro do container.

Não há segredos em `taina.conf`. O `secret_key_base` é gerado
automaticamente e guardado em `/app/data`, dentro do volume de dados. Mantenha
os volumes do Docker ao atualizar o serviço.

### Guardar backups em um disco USB ou NAS

Por padrão, a pasta `backups` ao lado de `compose.yaml` é montada no serviço
como `/app/backups`. Para usar um disco USB ou uma pasta de NAS montada na
máquina, monte primeiro esse armazenamento em um caminho estável, por exemplo
`/mnt/backup`, e crie esse caminho antes de iniciar o Compose. Na pasta de
operação, crie ou edite o arquivo `.env` e acrescente:

```ini
TAINA_BACKUP_HOST_DIR=/mnt/backup
```

Essa variável informa o caminho no host. Ela não é uma chave de
`taina.conf`, e não é preciso editar `compose.yaml`. Se o valor ficar vazio,
o Compose usa `./backups`.

Ao executar `./taina backup` com Docker comum, o programa prepara a pasta
montada com permissões `2770` e proprietária `65534:<gid>`, em que `<gid>`
é o grupo do operador. Isso permite que o serviço grave os arquivos e que o
grupo do operador os acesse. Com Docker rootless, siga a orientação de configuração
mostrada pelo programa: nesse modo, o serviço precisa usar o usuário do host
para acessar a pasta.

## 3. Coloque o HTTPS na frente

O Compose deixa o Tainá acessível somente no próprio host, em
`127.0.0.1:4000`. Não abra essa porta diretamente para a rede ou para a
internet. Um proxy HTTPS deve receber as conexões no nome configurado em
`hostname` e encaminhá-las para `http://127.0.0.1:4000`.

Por exemplo, no mesmo host, o Caddy pode encaminhar o endereço público para o
Tainá e obter um certificado Let's Encrypt quando o DNS aponta para essa
máquina e as portas 80 e 443 chegam até ela:

```caddy
arquivos.suacomunidade.org {
    reverse_proxy 127.0.0.1:4000
}
```

O endereço aberto no navegador precisa ser exatamente o valor de `hostname`.
O [guia de acesso remoto](acesso-remoto.md) também explica o uso de Tailscale,
Headscale e NetBird.

## 4. Inicie e acesse a comunidade

Na pasta de operação, inicie o serviço e aguarde a verificação:

```sh
docker compose up --detach --wait
```

Abra `https://arquivos.suacomunidade.org/setup`, trocando o exemplo pelo
endereço configurado. Siga as telas para dar um nome à comunidade e criar a
primeira conta. Essa primeira pessoa cuida da máquina e dos convites.

Para conferir se o serviço está em execução:

```sh
docker compose ps
```

Para acompanhar as mensagens do serviço:

```sh
docker compose logs -f taina
```

Use `Ctrl+C` para parar de acompanhar as mensagens. Isso não para o serviço.

## Cuidados do dia a dia

### Cópia de segurança

O backup fica habilitado por padrão. Para criar uma cópia agora:

```sh
./taina backup
```

O comando grava a cópia em `/app/backups`, que corresponde à pasta no host
definida pelo Compose. O
[runbook de backup e restauração](runbook-backup-restore.md) explica como
verificar as cópias e como ensaiar uma restauração.

Para restaurar uma cópia, primeiro pare o serviço. Use somente o nome do arquivo
que está na pasta de backups:

```sh
docker compose stop taina
./taina restore ARCHIVE_NAME
docker compose up --detach --wait
```

A restauração não para nem inicia o serviço por conta própria. Não apague os
volumes do Docker durante a manutenção: eles guardam os dados e os arquivos da
comunidade.

### Senha de uma conta

Se uma pessoa perdeu a senha, redefina-a pelo comando:

```sh
./taina account reset-password USERNAME
```

Troque `USERNAME` pelo nome da conta.

### Atualizar o Tainá

A versão da imagem fica indicada em `compose.yaml`. Use o arquivo Compose do
release que deseja instalar, sem substituir `taina.conf` nem apagar os volumes.
Depois, na pasta de operação, baixe a imagem e inicie a versão indicada:

```sh
docker compose pull && docker compose up --detach --wait
```

### Se o serviço não responder

Confira primeiro o estado:

```sh
docker compose ps
```

Se precisar de mais detalhes, acompanhe as mensagens:

```sh
docker compose logs -f taina
```

O endereço do navegador deve usar HTTPS, o mesmo host de `hostname`, e o
proxy deve encaminhar para `127.0.0.1:4000`. Se o serviço iniciou mas não abre
para outras pessoas, confira o proxy e o DNS. A porta 4000 foi deixada acessível
somente no próprio host.

## Licença

Este guia faz parte do [Tekoá](https://github.com/taina-labs/tekoa), o
repositório de documentação do [Tainá](https://github.com/taina-labs/taina), sob
a [GNU Affero General Public License v3.0](../LICENSE).
