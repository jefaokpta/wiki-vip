# Procedimento de diagnóstico: ramais Fanvil X1S / X1SP offline após restabelecimento da internet

## 1. Identificação do cenário

| Item | Descrição |
| --- | --- |
| **Equipamento** | Fanvil X1S / X1SP |
| **Ocorrência** | Parte dos ramais permanece offline mesmo após o restabelecimento da conexão de internet do cliente. |

### Sintoma apresentado

O cliente informa que houve uma instabilidade ou interrupção na conexão de rede. Após o retorno da internet, alguns aparelhos IP voltaram a registrar normalmente no servidor VIP, enquanto outros permaneceram offline.

Mesmo com a conexão com a internet funcionando, determinados aparelhos continuam sem estabelecer o registro SIP.

Nesse cenário, investigue cada equipamento individualmente, verificando primeiro a conectividade de rede e, posteriormente, as configurações de comunicação SIP.

## 2. Etapa 1 — Validar a conectividade da rede

Antes de realizar qualquer alteração nos aparelhos, confirme se a rede do cliente está funcionando corretamente.

### Procedimentos

1. Confirme com o cliente se a conexão com a internet foi restabelecida.
2. Verifique se outros computadores e dispositivos conectados à mesma rede estão navegando normalmente.
3. Identifique se o problema está concentrado apenas nos telefones IP ou se também afeta outros equipamentos.
4. Solicite acesso remoto a uma máquina conectada à mesma rede dos aparelhos.

**Ferramenta utilizada:** AnyDesk.

O objetivo é acessar um computador da mesma infraestrutura de rede dos telefones para realizar os testes de conectividade e identificar os endereços IP atribuídos aos equipamentos.

## 3. Etapa 2 — Identificar os endereços IP dos aparelhos

Após acessar remotamente a máquina do cliente, utilize uma ferramenta de varredura de rede para identificar os dispositivos conectados.

**Ferramenta recomendada:** Advanced IP Scanner (IP Scanner).

### Procedimento

1. Baixe e execute o Advanced IP Scanner na máquina acessada remotamente.
2. Identifique a faixa de endereços IP utilizada pela rede do cliente.
3. Inicie o escaneamento da rede.
4. Verifique quais endereços IP estão respondendo.
5. Identifique os aparelhos Fanvil na lista de dispositivos encontrados.

### Objetivo da análise

Confirme se os telefones estão conectados à rede e se receberam um endereço IP válido:

| Cenário | O que indica / o que fazer |
| --- | --- |
| **Aparelho identificado no scanner** | Existe resposta do dispositivo na rede, indicando conectividade IP. |
| **Aparelho não identificado** | Investigue cabo de rede, alimentação, porta do switch, VLAN e configuração de rede. |
| **Aparelho com IP diferente do esperado** | Verifique se houve alteração na atribuição DHCP ou na configuração de IP estático. |

> **Importante:** o IP Scanner ajuda a identificar dispositivos e sua disponibilidade na rede, mas não confirma, isoladamente, se o registro SIP está funcionando.

## 4. Etapa 3 — Consultar o IP diretamente no aparelho Fanvil

Caso seja necessário confirmar o endereço IP diretamente no telefone, realize o procedimento pelo teclado do equipamento.

### Passo a passo

1. No aparelho Fanvil, pressione a tecla **MENU**.
2. Acesse a opção **STATUS**.
3. Pressione **OK**.
4. Localize a seção **IPv4**.
5. Consulte o endereço IP atribuído ao aparelho.
6. Anote o endereço IP identificado.

Com esse endereço, será possível acessar a interface de gerenciamento do telefone por meio de um navegador, utilizando um computador conectado à mesma rede.

**Exemplo:** `http://192.168.1.100`

*O endereço acima é apenas ilustrativo. Utilize o IP efetivamente apresentado no aparelho.*

## 5. Etapa 4 — Validar as configurações SIP do ramal

Após identificar o endereço IP, acesse a interface de gerenciamento do aparelho Fanvil. Verifique se as informações de registro SIP correspondem às configurações cadastradas no sistema VIP.

### Principais informações a conferir

- Endereço IP ou domínio do servidor SIP.
- Usuário do ramal.
- Usuário de autenticação.
- Senha SIP.
- Porta do servidor SIP.
- Protocolo de transporte configurado.
- Ativação da conta SIP.

Confira se as informações de registro foram alteradas após a instabilidade de rede. Não inclua senhas ou outras credenciais em chamados ou canais não autorizados.

> **Ponto de atenção:** se as informações SIP estiverem corretas, mas o aparelho continuar sem registrar, avance para a próxima etapa.

## 6. Etapa 5 — Avaliar a porta SIP local do aparelho

Nesta ocorrência, um dos procedimentos utilizados para solucionar a falha foi alterar a porta SIP local configurada no aparelho Fanvil. O cenário identificado foi:

- O aparelho possuía conectividade com a rede.
- O endereço IP estava atribuído corretamente.
- As configurações de usuário e senha SIP estavam corretas.
- Mesmo assim, o ramal permanecia sem registro no servidor.

### Procedimento de alteração

1. Acesse a interface de gerenciamento do aparelho ou o menu de configuração da conta.
2. Localize a opção **Conta** ou **Linha**.
3. Selecione a conta SIP correspondente ao ramal.
4. Acesse a opção **Avançadas**.
5. Localize o campo referente à porta SIP local. No cenário utilizado como referência, o campo apresentava o valor padrão `5060`.
6. Se houver indícios de conflito de portas, restrições de rede ou necessidade de ajuste específico, confirme com a equipe responsável qual porta utilizar. O intervalo de referência informado para este cenário é `5060` a `5070`, sujeito à disponibilidade e à orientação da equipe.
7. Clique em **APLICAR** para salvar a alteração autorizada.

### Resultado esperado

Após a aplicação da nova configuração, o aparelho deverá realizar uma nova tentativa de registro SIP.

No caso utilizado como referência, após a alteração da porta SIP local, o ramal voltou a registrar imediatamente no servidor VIP.

> **Observação técnica importante**
>
> - A alteração descrita refere-se à porta SIP local utilizada pelo telefone, e não necessariamente à porta do servidor SIP.
> - A porta do servidor deve permanecer conforme a configuração definida pelo ambiente VIP e pela infraestrutura de telefonia.
> - A mudança da porta local não é uma correção universal. Faça o ajuste somente quando houver indícios de conflito de portas, restrições de rede ou necessidade de ajuste específico, e conforme orientação da equipe responsável.

## 7. Etapa 6 — Validar o registro do ramal

Após realizar a alteração, aguarde a atualização do registro e confirme se o aparelho voltou a estabelecer comunicação com o servidor. Verifique:

- Se o status da conta SIP apresenta **Registered**.
- Se o ramal aparece online no sistema VIP.
- Se o aparelho permanece registrado sem oscilações.
- Se consegue realizar chamadas de saída.
- Se consegue receber chamadas de entrada.

Caso o aparelho registre, mas apresente falhas nas ligações, aprofunde a análise da comunicação SIP e do fluxo de áudio RTP.

## 8. Etapa 7 — Caso o problema persista

Se, mesmo após a alteração autorizada da porta SIP local, o aparelho continuar offline, prossiga com os seguintes testes:

- Verifique se existe conflito de endereço IP na rede.
- Confira gateway e máscara de rede.
- Verifique se o equipamento está conectado à VLAN correta.
- Teste outro cabo de rede e outra porta do switch.
- Verifique possíveis bloqueios de firewall.
- Confira se existe SIP ALG habilitado no roteador.
- Valide se a porta e o protocolo de transporte utilizados estão liberados.
- Analise os logs de registro SIP no servidor.

Compare um aparelho que registra normalmente com outro que permanece offline, observando as diferenças de configuração e comunicação.

## 9. Resultado esperado

Ao concluir o procedimento, espera-se:

- Identificar se o aparelho está conectado corretamente à rede.
- Confirmar o endereço IP recebido pelo telefone.
- Validar as configurações de autenticação SIP.
- Identificar possíveis conflitos ou restrições de comunicação.
- Restabelecer o registro do ramal no servidor VIP.
- Confirmar o funcionamento das chamadas de entrada e saída.

## 10. Checklist de atendimento

- [ ] Internet do cliente validada.
- [ ] Acesso remoto realizado pelo AnyDesk.
- [ ] IP Scanner executado.
- [ ] Endereço IP do aparelho identificado.
- [ ] Conectividade do telefone validada.
- [ ] Interface de gerenciamento acessada.
- [ ] Usuário e senha SIP conferidos.
- [ ] Endereço do servidor SIP conferido.
- [ ] Porta SIP local verificada.
- [ ] Alteração da porta realizada, quando aplicável e autorizada.
- [ ] Registro SIP confirmado.
- [ ] Ramal validado no sistema VIP.
- [ ] Chamadas de entrada e saída testadas.

## 11. Conclusão e aprendizado técnico

Em situações nas quais o cliente recupera a conexão com a internet, mas alguns ramais continuam offline, não se deve considerar que a conectividade geral da rede garante automaticamente o funcionamento de todos os telefones IP.

Analise cada equipamento individualmente, verificando o endereço IP, a comunicação com a rede e as informações de autenticação SIP.

O ajuste da porta SIP local é uma alternativa de diagnóstico que pode solucionar situações específicas em que o aparelho não consegue estabelecer o registro, mesmo apresentando as demais configurações aparentemente corretas.

O principal aprendizado deste procedimento é seguir uma sequência lógica de diagnóstico:

**Conectividade de rede → Identificação do IP → Validação SIP → Análise da porta local → Confirmação do registro → Testes de chamadas.**

Essa metodologia permite reduzir tentativas aleatórias de configuração, identificar a origem da falha com mais precisão e aumentar a autonomia técnica durante os atendimentos.

**Referência técnica do fabricante:** manual de usuário Fanvil X1S/X1SP, com orientações sobre consulta de endereço IPv4, configuração de contas SIP e parâmetros de porta.
