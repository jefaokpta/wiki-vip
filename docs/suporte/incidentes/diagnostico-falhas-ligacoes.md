# Runbook de incidente

## Diagnóstico de falhas em ligações

Versão revisada para validação interna • 01/12/2026

## 1. Objetivo e identificação

Identificar, diagnosticar e escalonar falhas de telefonia com evidências suficientes. Confirmar se a falha afeta entrada, saída ou ambas: chamadas não completadas, mensagens de erro, chamadas que não chegam ou encerramento inesperado.

## 2. Coleta de evidências

**Entrada:** DDR afetado, data, horário, número de origem, mensagem apresentada e abrangência da falha.

**Saída:** preferencialmente três exemplos com destino, data, horário, ramal, comportamento e erro.

Em indisponibilidade crítica, comunicar a equipe responsável imediatamente e complementar evidências em paralelo (ajuste proposto para validação).

## 3. Testes iniciais

- Testar entrada e saída; verificar rota e Bina/CLI.
- Utilizar ramal de homologação e diferentes operadoras, quando disponíveis.
- Comparar comportamento dentro e fora do ambiente do cliente; verificar códigos de retorno.

## 4. Diagnóstico avançado

- Identificar operadora de origem/destino, rota, sinalização SIP e ponto em que a chamada deixa de prosseguir.
- Técnico autorizado: acompanhar a sinalização no Asterisk durante a reprodução. Exemplo do material original: `sudo rasterisk | egrep "NUMERO"` (substituir pelo número da chamada). Para ocorrências anteriores, consultar os logs disponíveis conforme configuração do servidor.
- Utilizar sngrep quando necessário para analisar respostas, ausência de resposta, interrupção e códigos SIP.

## 5. Identificar o ponto provável da falha

Avaliar ambiente do cliente, rede/firewall, servidor, configuração SIP, rota, operadora de origem ou destino e interconexão. Reproduzir quando possível, confirmar exemplos e reunir evidências.

## 6. Escalonamento

Consolidar números envolvidos, data e horário, ramal, rota, códigos SIP, testes e operadora. Encaminhar para Tráfego/Infraestrutura conforme diagnóstico, solicitar BA quando aplicável, acompanhar retorno e atualizar o chamado.

## 7. Registro e conclusão

Registrar origem, destino, DDR, ramal, data, horário, tipo de chamada, rota, operadora, código, erro, testes, logs, diagnóstico, ações e motivo do escalonamento.

Considerar o diagnóstico concluído após identificar o tipo e ponto provável da falha, coletar evidências e solucionar ou escalonar. Escalonamento não equivale ao encerramento do incidente. Vincular este runbook ao chamado no Tiflux.
