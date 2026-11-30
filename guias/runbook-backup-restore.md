# Runbook de Backup e Restauração do Tainá

> Documento escrito em 17/06/2026, atualizado conforme o deploy evolui.

Backup que não foi testado não é backup. Este runbook tem duas partes: o
procedimento de restauração (o que fazer quando precisar) e o ensaio (o
"drill"), que é uma exigência do [1.0.0](../ROADMAP.md):
uma pessoa não-técnica precisa conseguir restaurar seguindo este guia, num
ensaio com 100% de sucesso, antes de a comunidade depender disso para valer.

Leia o runbook inteiro uma vez com calma antes de precisar dele de verdade.

## Índice

1. [O que o backup contém](#o-que-o-backup-contém)
2. [Como os backups são feitos](#como-os-backups-são-feitos)
3. [Aviso: restauração é destrutiva](#aviso-restauração-é-destrutiva)
4. [Procedimento de restauração](#procedimento-de-restauração)
5. [Verificação automática](#verificação-automática)
6. [Checklist do ensaio (drill)](#checklist-do-ensaio-drill)

---

## O que o backup contém

Cada backup é um arquivo `.tar.gz` com nome no formato
`taina-backup-AAAAMMDDTHHMMSSZ.tar.gz` (data e hora em UTC). O arquivo contém
somente:

- `db.dump`: um snapshot do banco SQLite, com as contas, pastas, metadados dos
  arquivos e permissões.
- `storage/`: os arquivos e fotos enviados pela comunidade. Arquivos de envio
  ainda em processamento não entram no backup.

O arquivo não inclui o `secret_key_base`. Em uma caixa nova, o Tainá gera um
novo segredo ao iniciar. Os moradores entram novamente com seus nomes de
usuário e senhas existentes.

O `.tar.gz` local não é criptografado e tem o mesmo limite de confiança da
própria caixa. Guarde-o com o mesmo cuidado que os dados da comunidade. O
backup criptografado fora da caixa está planejado para a versão 1.1.0.

## Como os backups são feitos

O Tainá permite fazer um backup pela interface ou pelo comando de operação.

- **Pela interface:** use o botão de backup no Painel, em Saúde da comunidade.
- **Pelo terminal:** no diretório `deploy/compose` da instalação, execute:

  ```sh
  ./taina backup
  ```

O comando grava o arquivo em `/app/backups` dentro do container. No host, essa
pasta vem do diretório definido por `TAINA_BACKUP_HOST_DIR` no arquivo `.env`
do Compose. O padrão é `./backups`, relativo ao diretório do Compose. Por
exemplo, use `TAINA_BACKUP_HOST_DIR=/mnt/backup` para apontar para um disco
montado nesse caminho. O diretório escolhido precisa existir. O [Passo 8 do
guia de instalação](instalacao.md#passo-8-ligar-o-backup) mostra como preparar
o destino de backup.

No Docker rootful, o wrapper prepara a pasta quando necessário: o dono passa a
ser UID `65534` e o GID do grupo do operador no host, no formato
`65534:<gid>`, e as permissões são ajustadas para `2770`. O bit setgid mantém
o grupo nos arquivos criados. No Docker rootless, o serviço precisa usar
`user: "0"` no Compose e a pasta do host deve ser gravável pelo operador; o
wrapper verifica esse acesso.

O backup local é uma cópia em texto claro e não substitui uma cópia em outro
disco. Se a caixa ou o disco falhar, um backup guardado apenas nesse mesmo
disco pode ser perdido junto.

## Aviso: restauração é destrutiva

A restauração **substitui o arquivo do banco** pelo snapshot do backup e troca
a árvore de `storage/` inteira. Tudo que estiver no banco atual e não estiver no
backup é perdido.

Por isso, restaure só quando tiver certeza, e de preferência tire um backup do
estado atual antes (mesmo que seja um estado ruim, ele pode conter algo que você
ainda vai querer). Restauração não é "desfazer": é "voltar exatamente para
aquele ponto, descartando o resto".

## Procedimento de restauração

O cenário típico: o disco falhou, a caixa foi trocada, ou uma operação deu
errado e você precisa voltar para o último backup bom.

Antes de começar, coloque o arquivo escolhido no diretório do host que está
configurado em `TAINA_BACKUP_HOST_DIR`. O Compose monta esse diretório em
`/app/backups`. Se a variável não foi definida, o padrão no host é
`./backups`, relativo ao diretório `deploy/compose`. O comando de restauração
recebe apenas o nome do arquivo, não um caminho completo.

Faça a restauração fria nesta ordem, a partir do diretório `deploy/compose`:

1. **Pare o serviço:**

   ```sh
   docker compose stop taina
   ```

2. **Restaure o arquivo pelo wrapper:**

   ```sh
   ./taina restore ARCHIVE_NAME
   ```

   Substitua o exemplo pelo nome do arquivo copiado para a pasta de backup.
   O wrapper executa a restauração em um container avulso e verifica que o
   serviço está parado. Ele não inicia nem para o serviço por conta própria.

3. **Inicie o serviço e aguarde a verificação de saúde do Compose:**

   ```sh
   docker compose up --detach --wait
   ```

Depois que o serviço estiver pronto, entre pela interface e confira se as
contas, arquivos e fotos esperados estão presentes. Em uma caixa nova, o
primeiro início gera um novo `secret_key_base`; cada morador entra novamente
com o mesmo nome de usuário e a mesma senha que usava antes.

Se a restauração ocorreu em uma caixa que já estava em uso, os dados atuais
foram substituídos pelos dados do arquivo. Faça um novo backup depois de
confirmar que a comunidade voltou ao estado esperado, usando `./taina backup`
ou o botão de backup no Painel, em Saúde da comunidade.

## Verificação automática

O Tainá tem uma verificação de restauração que roda no CI a cada mudança, então
você não precisa torcer para o backup funcionar: ele é exercitado de verdade.

- **No CI:** o job de backup-restore cria um banco SQLite de desenvolvimento e
  roda `mix taina.backup.verify`. Essa tarefa escreve um marcador único no banco
  e no storage, faz um backup, **destrói** os dados, faz o restore, e confirma
  que o marcador voltou idêntico nos dois lugares. Se o ciclo de backup/restore
  quebrar, o CI fica vermelho.
- **Na sua máquina de desenvolvimento (opcional):** você pode rodar a mesma
  verificação contra um banco descartável para ganhar confiança no seu
  ambiente. Uma atenção: essa tarefa é do Mix, então precisa de uma máquina com
  o código-fonte do Tainá e o Elixir instalados. Ela não roda dentro do
  container do release, que não traz o Mix. Ela é destrutiva, então nunca rode
  contra o banco de produção:

  ```sh
  MIX_ENV=dev mix taina.backup.verify
  ```

## Checklist do ensaio (drill)

O ensaio é o gate da Fase 4. Faça com uma pessoa não-técnica conduzindo, você só
observando, e anote onde ela travar (cada tropeço é uma melhoria de documentação
a fazer).

- [ ] A pessoa consegue localizar o arquivo de backup mais recente sozinha.
- [ ] A pessoa entende o aviso de que a restauração é destrutiva.
- [ ] A pessoa segue os três comandos de restauração fria e vê o Tainá voltar.
- [ ] A pessoa confere, na interface, que contas, arquivos e fotos voltaram.
- [ ] O ensaio terminou sem nenhuma intervenção técnica de fora do guia.

Se algum item falhou, conserte o procedimento (ou este runbook) e ensaie de
novo. O critério de lançamento é um ensaio com 100% de sucesso.
