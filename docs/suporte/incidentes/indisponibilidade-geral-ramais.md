# Runbook de incidente

## Diagnóstico de indisponibilidade geral dos ramais

Versão revisada para validação interna • 01/12/2026

## 1. Objetivo e aplicação

Padronizar o diagnóstico quando todos os ramais de um cliente estiverem offline, sem registro SIP ou sem realizar e receber chamadas. Se apenas um ramal estiver afetado, seguir o diagnóstico individual. Se os ramais estiverem registrados e houver falha de chamadas, consultar o runbook de ligações.

## 2. Verificar conectividade

- Confirmar conexão de computadores, telefones IP e demais dispositivos à rede e à internet.
- Se não houver conectividade, orientar a TI do cliente a verificar link, roteadores, switches, cabeamento, pontos de rede, VLANs e firewall; acionar o provedor quando necessário.
- Após normalização, retestar o registro. Se houver conectividade, prosseguir.

## 3. Identificar IP público e analisar servidor

- Identificar o IP público da rede dos ramais e registrar o horário de início da falha. Em ambientes com redundância, confirmar o link utilizado.
- Solicitar ao técnico autorizado a análise dos logs via SSH no servidor Vip correto: requisições SIP, tentativas de registro, erros de autenticação e mecanismos de proteção.
- Consultar Configurações > IPs bloqueados.

## 4. Tratar eventual bloqueio

- Confirmar a origem do IP e avaliar a causa do bloqueio, inclusive configurações incorretas ou tentativas SIP indevidas.
- Somente profissional autorizado poderá remover o bloqueio ou avaliar inclusão em whitelist, conforme política interna. Não liberar IPs indiscriminadamente. Considerar mudanças em IP dinâmico.
- Registrar alterações efetuadas.

## 5. Validar registro e chamadas

- Confirmar retorno dos ramais ao status online/registrado. Se alguns continuarem offline, verificar dispositivo, credenciais, rede e configuração SIP individualmente.
- Testar ligações de entrada e saída, estabelecimento da chamada e áudio bidirecional. Confirmar que não há novos bloqueios ou quedas de registro.

## 6. Escalonamento e encerramento

Se persistir, encaminhar ao setor responsável com cliente, servidor, IP público, ramais afetados, início da falha, testes de conectividade, bloqueios, ações, códigos SIP, logs e resultados das chamadas.

Após normalização, confirmar com o cliente e registrar verificações, ajustes e evidências no chamado do Tiflux. Vincular este runbook ao chamado correspondente.

## 7. Checklist

- [ ] Rede e internet verificadas; IP público confirmado.
- [ ] Logs e bloqueios analisados por técnico autorizado.
- [ ] Registro SIP, entrada, saída e áudio validados.
- [ ] Evidências registradas e runbook vinculado ao chamado.
