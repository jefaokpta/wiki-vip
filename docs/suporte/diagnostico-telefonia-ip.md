# Manual técnico: comandos SSH e Asterisk para diagnóstico de telefonia IP

*Guia de consulta rápida para técnicos de suporte*

## Finalidade

Reunir comandos de consulta utilizados no diagnóstico diário de ramais, troncos SIP e chamadas de entrada e saída, além de orientar a coleta de evidências para encaminhamento aos setores responsáveis.

## 1. Orientações gerais

Os comandos deste manual são destinados a consultas em servidores Linux com Asterisk. Execute-os somente em servidores aos quais você tenha autorização de acesso e respeite os procedimentos internos de segurança e atendimento.

- Confirme o servidor correto antes de executar qualquer consulta: Júpiter (saída) ou Marte (entrada), conforme o cenário.
- Substitua os textos entre marcadores, como `IP_DO_CLIENTE` ou `NUMERO_DO_RAMAL`, pelos dados reais.
- Os comandos apresentados são de leitura/consulta; não alteram configurações.
- Registre data, horário, número de origem, destino, IP e trecho do log para facilitar a análise.
- Não compartilhe senhas, chaves SSH, tokens ou dados sensíveis em chamados ou canais não autorizados.

## 2. Identificar tentativas de registro pelo IP externo do cliente

Quando o cliente informar o IP público da rede onde estão conectados os ramais, é possível pesquisar o log do Asterisk para localizar tentativas de autenticação e possíveis falhas de registro.

**Comando:**

```bash
sudo cat /var/log/asterisk/full | egrep "IP_DO_CLIENTE"
```

**Exemplo de retorno — falha de autenticação:**

```text
[Dec 8 16:14:55] NOTICE[3237] chan_sip.c: Registration from '"3904" <sip:1063904@sip.seconciaws.vipsolutions.com.br:5060>' failed for '200.229.230.50:50242' - Wrong password
```

**Interpretação:**

- O log indica tentativa de registro do ramal `1063904`.
- A mensagem `Wrong password` aponta falha de autenticação, normalmente relacionada a usuário ou senha incorretos.
- Se houver suspeita de bloqueio por IP, confirme a política de segurança e consulte os registros/regras de bloqueio do ambiente. Este comando, isoladamente, não comprova que o IP está bloqueado.

**Ação recomendada:** validar as credenciais configuradas no equipamento/softphone e, se persistir, encaminhar o IP público, ramal, horário e log para a equipe responsável.

## 3. Verificar o registro e a desconexão de um ramal

Permite acompanhar no console do Asterisk eventos de registro e remoção de registro de um ramal específico.

**Comando:**

```bash
sudo rasterisk | egrep "NUMERO_DO_RAMAL"
```

**Exemplo de ramal registrado:**

```text
-- Registered SIP '1019996' at 179.125.25.244:54509
```

**Exemplo de ramal desconectado:**

```text
-- Unregistered SIP '1019996'
```

**Interpretação:** `Registered` indica que o Asterisk registrou o ramal no endereço IP e porta apresentados. `Unregistered` indica que o registro foi removido. Como o comando acompanha a saída do console em tempo real, pode permanecer aberto até que ocorra um evento; finalize com `Ctrl+C`.

**Ação recomendada:** comparar os horários dos eventos com o relato do usuário e verificar conectividade, estabilidade da rede e configuração do terminal.

## 4. Verificar o registro de um tronco SIP

Consulta o estado de um peer SIP específico e ajuda a identificar se o tronco está respondendo.

**Comando:**

```bash
sudo rasterisk -rx "sip show peers" | grep "NOME_DO_TRONCO"
```

**Exemplo de retorno:**

```text
CONEXAO_SERVIDORES2/CONEX 200.229.230.50 D Yes Yes 5060 OK (12 ms)
```

**Interpretação:**

- O exemplo apresenta o peer/tronco, o endereço IP e a porta SIP.
- O estado `OK (12 ms)` indica resposta ao teste do Asterisk naquele momento, com latência aproximada de 12 ms.
- A saída pode variar conforme a versão e a configuração do Asterisk. O comando `sip show peers` é aplicável a ambientes que utilizam `chan_sip`.

**Ação recomendada:** se o tronco não estiver `OK`, coletar a saída completa, horário da consulta e identificação do servidor para análise da equipe responsável.

## 5. Diagnóstico de chamadas de saída — servidor Júpiter

Com acesso autorizado ao servidor de saída da VIP (Júpiter), o técnico pode pesquisar o número de destino nos logs para identificar a rota utilizada na tentativa de ligação.

**Comando:**

```bash
sudo cat /var/log/asterisk/full | egrep "NUMERO_DE_DESTINO"
```

**Exemplo de retorno:**

```text
[Dec 8 16:39:06] VERBOSE[3894137][C-003ff5ef] app_dial.c: Called SIP/STFC_SUMMIT/11958206656
```

**Interpretação:**

- O trecho `Called SIP/STFC_SUMMIT/11958206656` indica que a tentativa foi direcionada pelo canal/rota SIP `STFC_SUMMIT` para o destino informado.
- Esse registro identifica a rota tentada, mas não confirma, sozinho, que a chamada foi completada ou atendida.

**Ação recomendada:** encaminhar ao setor de tráfego de ligações o número de destino, número de origem (se disponível), data e horário, servidor, rota identificada e linhas relevantes do log.

## 6. Diagnóstico de chamadas de entrada — servidor Marte

Com acesso autorizado ao servidor de entrada da VIP (Marte), o técnico pode pesquisar a DDR para verificar se a chamada chegou ao Asterisk e identificar o número originador e o número de destino.

**Comando:**

```bash
sudo rasterisk | egrep "NUMERO_DE_ENTRADA"
```

**Exemplo de retorno:**

```text
-- Executing [1142103247@Vip-Trunks:14] NoOp("SIP/SUMMIT_Entradas-012c7117", "::::::: LIGACAO DO TRONCO SUMMIT_Entradas DE "" <11958206656> PARA 1142103247 NO CANAL SIP/SUMMIT_Entradas-012c7117 :::::::") in new stack
```

**Interpretação:**

- O exemplo mostra uma chamada recebida pelo tronco `SUMMIT_Entradas`.
- Número originador apresentado: `11958206656`.
- DDR de destino apresentada: `1142103247`.
- O registro indica que a chamada chegou ao fluxo de processamento do Asterisk; é necessário acompanhar as linhas seguintes para confirmar o encaminhamento.

**Exemplo de encaminhamento para o servidor do cliente:**

```text
Called SIP/VIPIPBCENTER_MARTE/1142103247
```

**Interpretação:** a linha indica uma tentativa de encaminhamento pelo canal SIP `VIPIPBCENTER_MARTE` para o destino `1142103247`. A confirmação de conclusão exige analisar a sequência do log e o resultado da chamada.

**Ação recomendada:** se a chamada não aparecer no servidor de entrada, ou se não houver evidência de entrega da DDR, coletar os dados da chamada e solicitar análise ao setor de tráfego de ligações. Se aparecer no Marte, mas não chegar ao destino final, encaminhar também o trecho do fluxo de roteamento.

## 7. Checklist para abertura de chamado técnico

- **Servidor consultado (Júpiter, Marte ou outro):**
- **Data e horário aproximado da ocorrência:**
- **Número de origem:**
- **Número de destino / DDR:**
- **Ramal ou tronco envolvido:**
- **IP público informado pelo cliente (quando aplicável):**
- **Comando executado:**
- **Trecho completo do log / resultado:**
- **Comportamento esperado e comportamento observado:**
- **Testes já realizados:**

## 8. Observações e cuidados

- Os exemplos de log são ilustrativos e podem apresentar diferenças de formato conforme a versão do Asterisk e a configuração do ambiente.
- O comando `rasterisk` abre o console interativo. Para consultas pontuais, prefira `rasterisk -rx` quando o comando suportar a operação.
- O uso de `egrep` realiza filtragem textual; confirme o contexto e as linhas próximas antes de concluir o diagnóstico.
- Não execute comandos de alteração, reinicialização ou desbloqueio sem autorização e procedimento aprovado.
- Em falhas de telefonia, preserve evidências com data e horário. A ausência de uma linha na busca não prova, por si só, a causa da falha.

---

*Fim do manual.*
