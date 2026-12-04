# Base de conhecimento • Runbook operacional

## Configuração do WhatsApp no sistema WIP

Versão revisada para validação interna • 01/12/2026

## 1. Objetivo e pré-requisitos

Orientar a configuração do WhatsApp no WIP, da preparação à validação. Confirmar cliente cadastrado, formulário preenchido, número definido, acesso ao servidor e responsabilidades do cliente.

**Atenção:** o fluxo original prevê validação junto à Meta e sincronização por QR Code. Confirmar internamente a modalidade de integração e aplicar somente as etapas compatíveis; não presumir que toda API oficial utiliza QR Code.

## 2. Configuração no servidor

- Acessar Empresas > cadastro do cliente > ativar WhatsApp > aba WhatsApp; confirmar habilitação.
- Criar departamentos e configurar chatbot conforme formulário, direcionando opções às filas correspondentes.
- Criar filas, cadastrar ou selecionar agentes, vincular agentes às filas e filas aos departamentos. Conferir vínculos.
- Configurar DNS de acesso e validar direcionamento e página de login.

## 3. Cadastro e validação do número

Orientar o cliente a definir o número, realizar cadastro junto à VIP e solicitar a verificação da Meta quando aplicável à modalidade. Se houver URA, disponibilizar direcionamento ao ramal responsável pelo recebimento da chamada de verificação, quando necessário.

## 4. Sincronização quando aplicável

Após validação do número, orientar o cliente a acessar Status da Conexão > Conectar, gerar QR Code e realizar leitura pelo celular autorizado, se esse for o fluxo homologado para a integração. Aguardar sincronização.

## 5. Validação da conexão e do atendimento

- Conferir status da conexão no servidor (esperado no fluxo original: Aplicação ativa e conectada).
- Acessar WIP pelo DNS, realizar login com agente e conferir fila.
- Testar recebimento de conversa, encaminhamento pelo chatbot e atendimento. Como complemento proposto, validar também envio de mensagem conforme modalidade.

## 6. Encerramento e falhas

Não considerar a implantação concluída antes da validação da conexão e dos testes. Se houver falha, registrar no chamado a etapa, comportamento e verificações realizadas e encaminhar ao responsável. Este documento é de configuração; não substitui um runbook específico de incidentes de WhatsApp.
