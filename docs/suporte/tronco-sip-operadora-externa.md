# Base de conhecimento • Configuração

## Criação e configuração de tronco SIP com operadora externa

Versão revisada para validação interna • 01/12/2026

## 1. Objetivo

Estabelecer comunicação SIP entre servidor Vip e operadora externa. Confirmar previamente host, porta, transporte, autenticação, IP autorizado, codecs, portas RTP, Bina e formato de numeração.

## 2. Criar o tronco

Acessar o servidor do cliente > Troncos > adicionar tronco > modelo SIP Padrão para Troncos. Definir nome identificável (ex.: TRONCO_NOME_OPERADORA). Manter parâmetros padrão apenas quando compatíveis com a homologação.

## 3. Configurar parâmetros

- Host: IP ou domínio fornecido pela operadora. Porta e transporte conforme homologação (5060 é uma referência do documento original, não uma exigência universal).
- Codecs: Ulaw (G.711u), Alaw (G.711a) ou G.729 conforme compatibilidade entre as pontas.
- Autenticação: usuário e senha quando exigidos, ou IP de origem autorizado quando homologado. Não registrar credenciais em chamados.

## 4. Salvar e validar

- Conferir host, porta, transporte, autenticação, codecs e sinalização SIP.
- Verificar conectividade e liberação de tráfego SIP/RTP conforme política de segurança.
- Validar regras de roteamento e formato da numeração.

## 5. Testar chamadas

Realizar saída pela rota configurada e entrada quando aplicável. Confirmar recebimento da sinalização pela operadora, estabelecimento da chamada e áudio bidirecional. Verificar desconexões, falhas de sinalização ou ausência de áudio.

## 6. Caso haja falha

Revisar registros SIP, parâmetros de autenticação e conexão com a operadora. Para análise de falhas de chamadas, consultar o [runbook de diagnóstico de ligações](/docs/suporte/incidentes/diagnostico-falhas-ligacoes.md). Registrar evidências, alterações e resultados no chamado.

## 7. Critério de conclusão

A criação do tronco não garante operação: validar autenticação, conectividade SIP, RTP e roteamento antes de considerar o procedimento concluído.
