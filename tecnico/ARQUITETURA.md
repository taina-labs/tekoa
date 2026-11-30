# Arquitetura atual

**Revisado em:** 2026-11-29.

Este documento registra as decisões que orientam o código e o corte técnico do `1.0.0`. Detalhes de endpoints e formas de dados vivem no código e no OpenAPI. As RFCs em [arquivo](arquivo/INDICE.md) preservam o histórico, não são contrato atual.

## Estado atual: 1.0.0

### Produto e fronteiras

- **Uma comunidade por caixa.** Sem troca de comunidade ou feed entre instâncias.
- **Casa e praça.** Novos conteúdos nascem na `casa`. A dona e concessões explícitas leem a casa; toda moradora lê a `praça`. Publicar é explícito e reversível. Zona de pasta não cascateia.
- **Zeladoria sem atalho.** `zelador` cuida da máquina; `morador` usa o cofre. Pode haver vários zeladores, mas nenhum ganha leitura automática da casa alheia.
- **Identidade sem e-mail.** Login por `username`, `display_name` opcional, convites por link/QR e recuperação por token ou CLI de operador.
- **Host confiável.** A casa local é protegida por software e confiança, não por criptografia. Quem tem root lê os dados. E2E não está no escopo.
- **Vocabulário.** Tupi-Guarani para nomes internos de subsistemas; pt-BR para conceitos sociais no banco, código e interface; inglês para encanamento invisível.

### Código e interface web

- Monolito modular Elixir 1.20/OTP 28, Phoenix/LiveView, SQLite/WAL, Oban e libvips.
- Ypy é uma fronteira interna em `lib/ypy`, com núcleo puro e efeitos nas bordas. A antiga dependência externa do Hex foi revertida. A superfície de cripto e lexicon do Ypy fica congelada para o `1.0.0`.
- Não há PostgreSQL nem RLS. Isolamento e autorização são da aplicação e têm testes próprios.
- A API v1 usa token Bearer por dispositivo, revogável, sem cookie e sem tempo real. O OpenAPI no repositório `taina` é o contrato. A API não altera o recorte web-only do `1.0.0`.
- O schema do `1.0.0` não mantém tabelas sem uso do chat do Guará; elas foram removidas.
- A interface web cobre arquivos e fotos comunitários, zonas `casa` e `praça`, galeria, Mural, Painel de Saúde, autenticação e convites.

### Transparência local

O `1.0.0` entrega as duas camadas visíveis e a base interna de telemetria:

1. **Mural:** registro social append-only de quem fez o quê.
2. **Painel / Saúde da comunidade:** estado do sistema em linguagem simples.
3. **Base interna:** eventos e medições de OTP, Phoenix e Ecto, disponíveis localmente para operação.

Tudo permanece na caixa. A aplicação não envia dados para SaaS de observabilidade nem telefona para casa. A interface local de métricas da Camada 3 fica para o `1.1.0`.

### Backup local e restauração fria

O backup local é um arquivo plaintext `.tar.gz` que contém somente `db.dump` e `storage/`. Ele não contém `secret_key_base`.

O backup local compartilha a mesma fronteira de confiança da caixa. Ele não protege os dados de alguém que tenha acesso ao arquivo ou root no equipamento. Ao restaurar em uma caixa nova, o primeiro boot gera um `secret_key_base` novo. As moradoras entram novamente com suas contas.

No Compose, a restauração é fria e explícita:

```sh
docker compose stop taina
./taina restore ARCHIVE_NAME
docker compose up --detach --wait
```

### Limite de deploy

O deploy Compose do `1.0.0` usa um único serviço de aplicação, `taina`. A porta publicada no host é `127.0.0.1:4000`; dentro do container, o servidor escuta em `0.0.0.0:4000`. Um proxy reverso à frente encerra HTTPS. Em `taina.conf`, `url_scheme` deve ser `https`, `url_port` deve corresponder à URL pública e `hostname` deve corresponder ao hostname servido pelo proxy.

## Próximos passos: 1.1.0

Os itens abaixo não fazem parte do estado entregue pelo `1.0.0`. São direções para o `1.1.0`.

### App Okena e espelho do rolo

O app Flutter Okena para iOS e Android, incluindo o espelho unidirecional do rolo da câmera, fica para o `1.1.0`. O alvo descrito para o espelho é uma pasta "Rolo de câmera" na `casa`:

- Seleção manual da galeria e captura pela câmera usam a mesma fila de upload e servem de base para o espelho.
- Fotos e vídeos; edição gera novo conteúdo. Live Photos podem entrar inicialmente só como foto, se isso estiver visível para a pessoa.
- Nunca publica na `praça`, nunca baixa a casa de volta e nunca propaga exclusões.
- Wi-Fi por padrão; dados móveis são opt-in. Cota ou rede inadequada pausa a fila com motivo legível.
- A promessa é convergência, não execução contínua. A interface explica que o sistema agenda o trabalho em background.
- Configuração e estado ficam somente no app. Não é necessária uma tela de espelho na web.

A direção técnica prevista é manter registro local por identificador e data de modificação do asset, hash e estado do upload; consultar o manifesto da caixa; e tratar respostas perdidas sem criar duplicatas. Uploads devem respeitar cota, retry e cancelamento. Esses comportamentos não são requisitos do `1.0.0`.

### Backup cifrado off-site e recuperação

O backup cifrado off-site e a recuperação por kits equivalentes ficam para o `1.1.0`. A intenção descrita para esse corte é cifrar antes de enviar. O provedor não receberia conteúdo, nomes, árvore de pastas ou manifesto legível; volume agregado e horários continuariam visíveis. Isso protegeria a cópia externa, não cifraria o disco local nem impediria root de ler a caixa.

- Cada cofre teria segredo aleatório próprio, sem depender de senha humana.
- A comunidade receberia kits legíveis e imprimíveis, que podem ser guardados por pessoas diferentes.
- Todo kit equivalente abriria o cofre. Não está previsto um limiar `k-de-n`.
- Quem tiver um kit e acesso ao cofre poderá decifrar os dados.
- Se a caixa e todos os kits forem perdidos, não haverá recuperação por suporte, Zeetech ou provedor.
- Kits e segredos não devem aparecer em logs, telemetria ou mural.

A direção técnica considera snapshot consistente do SQLite, sincronização incremental de blobs por conteúdo e validação dos objetos antes de substituir estado vivo. São necessários testes de objeto ausente ou adulterado e de retomada de execução interrompida. Rotação de kits, retenção e política de custo precisam ser resolvidas antes de uso prolongado.

A interface guiada para o cenário "a caixa morreu", incluindo configuração e drill de restauração em uma instalação nova, também fica para o `1.1.0`. Não é um fluxo entregue no `1.0.0`.

### Interface local de métricas da Camada 3

A base interna de telemetria de OTP, Phoenix e Ecto é parte do `1.0.0`. A interface local de métricas da Camada 3 fica para o `1.1.0`. Métricas e eventos continuam soberanos, armazenados e consultados na caixa, sem envio a serviços externos.

## Fora do escopo do 1.0.0

- E2E, sincronização bidirecional e propagação de exclusões.
- Chat do Guará. As tabelas sem uso foram removidas do schema do `1.0.0`.
- Governança coletiva por assembleia. Propostas, votos e quórum exigem decisão de produto própria e ficam além do `1.0.0`.
- Espelho do rolo, app Flutter, backup cifrado off-site, kits equivalentes, interface guiada "a caixa morreu" e interface de métricas da Camada 3, todos direcionados ao `1.1.0`.
- Sem Shamir, escrow de chave ou recuperação por suporte no escopo descrito para o backup off-site.
