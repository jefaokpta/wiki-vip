# Tutorial PortSIP - Cliente x Técnico

## Tutorial para orientar o cliente na instalação e configuração do PortSIP

Caso ainda não tenha o aplicativo PortSIP instalado em seu celular, realize o download conforme o sistema operacional do seu aparelho.

- Android: https://play.google.com/store/apps/details?id=com.portgo&hl=pt_BR
- iOS (iPhone): https://apps.apple.com/br/app/portsip-uc/id426903818

Após instalar o aplicativo, abra o PortSIP. Na tela inicial de login, você encontrará o ícone do leitor de QR Code, conforme indicado na imagem. Clique no ícone para abrir a câmera do celular dentro do aplicativo.

![Tela inicial do PortSIP e ícone do leitor de QR Code](../../assets/img/suporte/portsip/acessoleituraqrcode.jpg)

Em seguida, aponte a câmera para o QR Code enviado pelo técnico de suporte da VIP Solutions.

Para facilitar a leitura, recomendamos abrir o QR Code na tela de um computador.

![QR Code aberto na tela do computador](../../assets/img/suporte/portsip/lendoqrcode.jpg)

## Configuração no aplicativo

Após a leitura do QR Code, será exibido o teclado de discagem do aplicativo. Realize uma ligação de teste para verificar o funcionamento do ramal.

![Teclado de discagem do PortSIP](../../assets/img/suporte/portsip/tecladoportsip.jpg)

## Parte técnica

Substitua: dn, wdn, ip, private, ext, pwd.

```json
{
  "dn": "sip.prudentialfranquia.vipsolutions.com.br",
  "wdn": " sip.prudentialfranquia.vipsolutions.com.br ",
  "ts": [
    {
      "pn": "UDP",
      "port": "5060"
    }
  ],
  "ip": " sip.prudentialfranquia.vipsolutions.com.br ",
  "private": " sip.prudentialfranquia.vipsolutions.com.br ",
  "ext": "2881102",
  "pwd": "4gu14rc0rr3v1p16",
  "v": 1
}
```

Insira as informações acima, conforme indicado no print.

![Informações de configuração e geração do QR Code](../../assets/img/suporte/portsip/infoconfigqrcode.jpg)

Assim que os dados forem preenchidos, o QR Code será gerado automaticamente, sem necessidade de realizar o download. (Print o QR code)

Antes de encaminhá-lo ao cliente, realize um teste no seu PortSIP para validar o funcionamento do ramal.

Após a validação, remova o ramal do seu PortSIP e encaminhe o QR Code ao cliente.

## Para REMOVER a conta

![Remoção da conta no PortSIP](../../assets/img/suporte/portsip/removerconta1.jpg)
![Remoção da conta no PortSIP](../../assets/img/suporte/portsip/removerconta2.jpg)

