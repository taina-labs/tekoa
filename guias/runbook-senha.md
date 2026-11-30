# Runbook de Recuperação de Senha do Tainá

> Documento escrito em 22/10/2026, depois do achado C1 da revisão 0.1.0.

O Tainá não usa e-mail: ninguém recebe um "esqueci minha senha" por fora. A
recuperação existe em três camadas, da mais comum para a mais grave. Leia as
três antes de agir: cada uma serve para uma pessoa em uma situação diferente.

## Índice

1. [As três camadas](#as-três-camadas)
2. [Camada 1: a pessoa lembra da senha atual](#camada-1-a-pessoa-lembra-da-senha-atual)
3. [Camada 2: a pessoa não consegue entrar](#camada-2-a-pessoa-não-consegue-entrar)
4. [Camada 3: quem esqueceu foi o zelador](#camada-3-quem-esqueceu-foi-o-zelador)

## As três camadas

| Quem | Situação | Caminho |
|---|---|---|
| Qualquer morador | Ainda entra (ou lembra da senha atual) | Conta, "Trocar minha senha" |
| Qualquer morador | Não entra | Conta de quem cuida, "Gerar link de redefinição" em Moradores |
| O zelador (ou quem cuida) | Não entra e ninguém com acesso à interface pode gerar o link | `./taina account reset-password USERNAME` |

Regra de ouro: as duas primeiras camadas bastam para 99% dos casos e não
exigem shell. A terceira existe porque uma comunidade pequena pode ter um
único zelador, e se for ele quem esquece, não sobra ninguém dentro para gerar
o link. É o cenário mais grave e o motivo desta tarefa existir.

## Camada 1: a pessoa lembra da senha atual

Quem está com a conta aberta (ou lembra da senha que usa hoje) troca a própria
senha em **Conta > Trocar minha senha**. Confirma a senha atual, escolhe uma
nova com pelo menos 8 caracteres, e pronto. Ninguém mais é avisado: é assunto
da pessoa.

Recomende essa troca de vez em quando, do jeito que se recomenda trocar a
senha de qualquer serviço.

## Camada 2: a pessoa não consegue entrar

Quem cuida da comunidade (zelador) gera um link de redefinição em
**Moradores**, no menu da pessoa (ícone de link, ao lado do nome). O link vale
1 hora e só pode ser usado uma vez. Antes de gerar ou entregar o link,
confirme a identidade do morador pessoalmente ou por um canal confiável já
combinado com ele. Explique o que será feito e informe o morador pelo mesmo
canal usado para entregar o link.

Detalhe importante: o link não aparece para a própria linha do zelador, porque
quem está dentro troca a senha na camada 1. O link é para quem está fora.

## Camada 3: quem esqueceu foi o zelador

Se a única pessoa com acesso à interface esqueceu a senha, quem tem acesso à
máquina pode definir uma nova senha pelo comando de operação. Confirme a
identidade do zelador pessoalmente ou por um canal confiável antes de fazer a
alteração. Avise o morador e combine como receberá a nova senha.

### O que você precisa

- Acesso ao diretório `deploy/compose` da instalação, ao Docker e ao serviço
  Compose do Tainá. Não é necessário ter o código-fonte, Elixir ou Mix.
- O nome de usuário da conta. O comando também aceita o handle completo, se
  essa for a identificação usada pela pessoa.

### O procedimento

1. **Entre no diretório de deploy.** Use a pasta `deploy/compose` copiada para
   a caixa.

2. **Rode o comando:**

   ```sh
   ./taina account reset-password maria
   ```

   Troque `maria` pelo nome de usuário da conta. O comando usa o wrapper
   `./taina`, que inicia um container avulso com
   `docker compose run --rm --no-deps` e executa `/app/bin/cli`. Quando há um
   terminal interativo, o wrapper conecta a entrada e a saída para que o Tainá
   peça a senha nova duas vezes, sem exibi-la. Escolha uma senha com pelo menos
   8 caracteres. Não coloque a senha no comando.

3. **Avise o morador.** Combine a entrega da senha por um canal confiável.
   Depois do primeiro acesso, a pessoa deve trocar a senha em **Conta > Trocar
   minha senha**, para que só ela conheça a senha da conta.

### Transparência e cuidado comunitário

O comando altera a senha fora da interface e a operação não aparece
automaticamente no Mural. Informe o morador sobre a alteração e registre a
ação no meio de transparência que a comunidade usa, com a data, quem executou
e para qual conta. Se a comunidade mantém esse registro em um caderno, anote
nele. O comando também revoga as outras sessões da conta.
