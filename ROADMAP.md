# Roadmap do Tainá

**Atualizado em:** 2026-11-29.

O marco `1.0.0` fecha o Cofre da Comunidade web: capturar, guardar, organizar e recuperar arquivos e fotos comunitários pela interface web. O produto substitui nuvens pagas para esse uso, sem tentar reproduzir todos os serviços de uma big tech.

## 1. O que já existe

Verificado no código de `taina` em 2026-11-10:

- Uma comunidade por caixa, SQLite, interface web LiveView e regras de isolamento na aplicação.
- Contas, autenticação, convites, recuperação de senha, papéis, dispositivos, pedidos e concessões de acesso.
- Arquivos e pastas em `casa` ou `praça`, upload, download, preview, cotas, lixeira e restauração.
- Galeria com miniaturas, linha do tempo e visualizador, além do Mural e do Painel de Saúde da comunidade.
- Backup local `.tar.gz` e restauração fria pelo fluxo de deploy.
- Imagens multi-arch, Compose/NixOS e instalação e atualização pelo Oka.
- A API JSON v1 e o app Flutter Okena também existem no repositório, mas não fazem parte do produto entregue no `1.0.0`. O app fica para o `1.1.0`.

A [revisão 0.1.0](tecnico/arquivo/REVIEW_0.1.0.md) é histórica. C1, C2, C4 e os principais achados altos já foram corrigidos.

## 2. Escopo do 1.0.0

O `1.0.0` é web-only. A pessoa usa o navegador para capturar arquivos e fotos, organizar o conteúdo e recuperá-lo. O escopo inclui:

- Zonas `casa` e `praça`, com as regras de acesso e publicação do produto.
- Upload e organização de arquivos e pastas, galeria de fotos, Mural e Painel de Saúde da comunidade.
- Autenticação, convites por link e QR, e recuperação de acesso.
- Backup local e restauração fria pela instalação em `deploy/compose/` e pelos comandos `./taina`. O backup contém `db.dump` e `storage/`, sem `secret_key_base`.

Os detalhes técnicos e limites deste corte estão em [Arquitetura atual](tecnico/ARQUITETURA.md).

### Fechar o produto e validar

- [ ] Tornar zona, filtro e publicação legíveis na galeria web e depois do upload.
- [ ] Provar JPEG e HEIC com geração real de miniatura no container publicado.
- [ ] Observar pessoas não técnicas seguindo apenas o guia de instalação.
- [ ] Ensaiar backup e restauração fria por pessoa não técnica.
- [ ] Ensaiar atualização, integridade dos dados e volta à versão anterior.
- [ ] Manter os resultados do ensaio de recursos limitados, sem transformar evidência qualitativa em benchmark.
- [ ] Validar em duas ou três comunidades, com pelo menos uma usando o produto semanalmente.
- [ ] Medir os cenários previstos para Raspberry Pi 5 somente quando esse hardware estiver disponível.

| Prova | Situação registrada | O que ainda falta |
| --- | --- | --- |
| Instalação | Passou em VM por pessoa técnica. Docker, instalação e disponibilização em rede privada, sem TLS/Tailscale, levaram pouco menos de 20 minutos. | Observar pessoas não técnicas seguindo só o guia. |
| Recursos limitados | A VM restrita em vCPUs, memória e swap funcionou bem, inclusive em picos de uso. É evidência qualitativa, não benchmark formal. | Medir os cenários e manter os resultados no ensaio. |
| Backup local | Backup e restore passaram conforme o guia de ensaio. | Drill por pessoa não técnica, incluindo restauração fria. |
| Update e rollback | Não verificado. | Ensaiar atualização, integridade dos dados e volta à versão anterior. |
| Raspberry Pi 5 | Não comprado; nenhum resultado foi medido nesse hardware. | Foto de 4 MB com miniatura em menos de 3 s, vídeo 1080p, 10 mil arquivos e 5 mil fotos. |
| Pilotos | Não verificado. | Duas ou três comunidades; pelo menos uma usando semanalmente. |

Os resultados ficam no [ensaio de MVP](guias/ensaio-mvp-vm-macos.md). "Funcionou bem" não vira número inventado, e VM não vira certificação de Pi 5.

### Fora do 1.0.0

O `1.0.0` não inclui app Flutter, espelho do rolo da câmera, backup cifrado off-site, kits de recuperação equivalentes nem uma interface guiada para o cenário "a caixa morreu". Também ficam fora E2E, sincronização bidirecional, propagação de exclusões, chat do Guará e governança coletiva por assembleia. As tabelas sem uso do chat do Guará foram removidas do schema do `1.0.0`.

Busca, compartilhamento por link, backup pessoal portátil, upload resumível, universal links, offline-first, streaming, federação, Conecta e hospedagem gerenciada também não fazem parte do corte.

## 3. Direção para o 1.1.0

Estas frentes ficam para o `1.1.0` e não são requisitos para concluir o `1.0.0`:

1. App Flutter Okena para iOS e Android, incluindo espelho unidirecional do rolo da câmera para a `casa`.
2. Backup cifrado off-site, com kits de recuperação equivalentes e uma interface guiada para restaurar uma caixa que morreu.
3. Interface local de métricas da Camada 3 de telemetria.

As demais direções seguem sem compromisso de data: busca e compartilhamento orientados pelos pilotos, backup pessoal portátil da `casa`, universal links, upload resumível, cache e background conforme necessidade real, imagem de appliance NixOS, kits de hardware e streaming quando houver comunidade e capacidade de manutenção.

## 4. Ideias, sem compromisso

- Federação da `praça` entre comunidades parceiras.
- Cópia de backup entre duas Tekoas.
- Live Photos, álbuns do telefone como pastas e substituição de fotos editadas.
- Exportação das próprias contribuições da `praça`.
- Workspace para universidades como produto separado, somente com demanda institucional real.
- Araci, Arapa, Ka'a e Karai como visão de longo prazo.

E2E não faz parte do escopo atual. O host da comunidade é confiável; arquivos locais não são cifrados. A cifragem do backup externo prevista para o `1.1.0` protegerá a cópia contra o provedor, não esconderá os dados de root na caixa.
