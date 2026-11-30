# Guia de acesso remoto ao Tainá

O Tainá fica em uma máquina da comunidade, como um Raspberry Pi, mini PC ou
servidor. O Compose o deixa acessível somente no próprio host, em
`127.0.0.1:4000`. Isso é intencional: não abra essa porta diretamente na rede
ou na internet.

Para acessar o Tainá, inclusive de outro aparelho na rede local, coloque um
terminador HTTPS na frente dele. Esse serviço recebe a conexão e encaminha para
`http://127.0.0.1:4000`. O nome que as pessoas abrem no navegador precisa ser
igual ao valor de `hostname` em `taina.conf`, com:

```ini
hostname = arquivos.suacomunidade.org
url_scheme = https
url_port = 443
```

Use o nome real escolhido pela comunidade. Não inclua `https://`, caminho ou
porta em `hostname`. O proxy e a configuração do Tainá devem usar o mesmo
nome.

## Opção 1: domínio e proxy HTTPS

Se a caixa tem um endereço IP alcançável pela internet, a opção direta é usar
um domínio e um proxy no mesmo host. Aponte o DNS para a caixa e encaminhe as
portas 80 e 443 até ela. Por exemplo, o Caddy pode obter um certificado
Let's Encrypt e encaminhar as conexões para o endereço local do Tainá:

```caddy
arquivos.suacomunidade.org {
    reverse_proxy 127.0.0.1:4000
}
```

Configure `hostname = arquivos.suacomunidade.org`,
`url_scheme = https` e `url_port = 443` em `taina.conf`. O nome também
precisa ser o que aparece na barra de endereço do navegador. O Nginx pode fazer
o mesmo trabalho, mas precisa de uma configuração própria de proxy e de um
certificado HTTPS válido.

Se a caixa está atrás de um roteador, será preciso configurar o encaminhamento
de portas ou escolher uma rede privada como Tailscale, Headscale ou NetBird.
Não exponha a porta 4000.

## Opção 2: Tailscale hospedado

O Tailscale cria uma rede privada entre a caixa e os aparelhos autorizados. A
pessoa que acessa precisa entrar nessa mesma rede. No host da caixa, o recurso
Tailscale Serve pode terminar HTTPS e encaminhar o nome seguro da rede para
`http://127.0.0.1:4000`. Use esse nome, por exemplo
`taina.exemplo.ts.net`, como `hostname`; mantenha `url_scheme = https` e
`url_port = 443`.

O plano Personal gratuito do Tailscale atualmente permite até 6 usuários. O
limite já foi de 3 usuários e os planos podem mudar; confira a
[página oficial de preços](https://tailscale.com/pricing) antes de contar com
esse limite. O acesso segue dependente da conta e do serviço de coordenação do
Tailscale.

## Opção 3: Headscale

Headscale é uma opção para quem quer hospedar por conta própria o serviço que
coordena uma rede compatível com Tailscale. Isso exige manter um servidor
alcançável pela internet e cuidar da sua operação.

Headscale cria a rede privada, mas não substitui o terminador HTTPS do Tainá.
Configure um proxy HTTPS no host da caixa, encaminhe para
`127.0.0.1:4000` e use em `hostname` o mesmo nome que as pessoas abrem no
navegador. O certificado precisa ser confiável nos aparelhos. O Tainá continua
sem receber conexões diretamente pela porta 4000.

## Opção 4: NetBird

NetBird também cria uma rede privada entre os aparelhos autorizados. A rede
facilita o caminho até a caixa, mas não substitui o HTTPS: configure um
terminador HTTPS que encaminhe para `127.0.0.1:4000`, e use em `hostname` o
mesmo nome presente no navegador.

O plano gratuito hospedado do NetBird atualmente limita a rede a 5 usuários.
Consulte a [página oficial de preços](https://netbird.io/pricing), pois os
limites podem mudar. Ao usar um serviço hospedado, a coordenação da rede passa
pelo provedor.

## O que o HTTPS permite

O HTTPS faz o navegador reconhecer o endereço como uma origem segura. Isso
permite recursos do navegador usados pelo app, como copiar e compartilhar links
com os controles nativos. Também é uma condição para que navegadores ofereçam
a instalação do app quando essa opção é suportada. HTTPS, por si só, não cria
acesso offline.

## Como escolher

- Se a caixa tem IP público e a comunidade tem um domínio, use um proxy HTTPS
  como Caddy ou Nginx.
- Se todas as pessoas podem entrar na mesma rede privada, Tailscale oferece
  acesso simples, com o limite de usuários do plano em mente.
- Se a comunidade quer hospedar o próprio coordenador, Headscale exige um host
  extra ou uma máquina alcançável pela internet.
- NetBird é outra opção de rede privada. Considere o limite do plano gratuito
  hospedado e configure o HTTPS separadamente.

O proxy é uma camada na frente do Tainá. Seja qual for a opção, mantenha a
porta local `127.0.0.1:4000`, o host do navegador e o valor de `hostname`
alinhados. Para o restante da instalação, consulte o
[guia de instalação](instalacao.md).
