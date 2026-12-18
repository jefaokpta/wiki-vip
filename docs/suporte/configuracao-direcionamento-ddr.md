# Procedimento técnico: configuração de direcionamento de ligações de entrada (DDR)

## 1. Objetivo

O sistema VIP disponibiliza diferentes possibilidades de direcionamento das ligações de entrada, permitindo configurar regras de distribuição conforme a necessidade operacional do cliente. As chamadas podem ser encaminhadas para filas de atendimento, grupos de chamadas, ramais específicos ou números externos, respeitando os dias e horários definidos.

## 2. Acesso à configuração

A configuração deve ser realizada pelo acesso web do servidor VIP em que a empresa está cadastrada.

1. Acesse o servidor VIP pelo ambiente web.
2. Localize o menu **Configurações**.
3. Acesse a opção **DDR**.
4. Cadastre a DDR que receberá as ligações de entrada.
5. Após o cadastro, acesse **Regras de Discagem**.
6. Clique em **Adicionar** para criar uma nova regra.

## 3. Criação da regra de discagem

Durante a criação da regra, defina os parâmetros de recebimento:

- **Expressão regular:** informe a expressão correspondente à DDR cadastrada anteriormente.
- **Dias da semana:** selecione os dias em que a regra deverá funcionar.
- **Horários:** determine os períodos em que as chamadas serão recebidas por essa regra.
- **Ações:** defina os destinos para os quais as ligações serão encaminhadas.

Após preencher os campos, valide a regra e adicione as ações conforme a necessidade do cliente.

## 4. Opções de direcionamento das chamadas

### 4.1. Direcionamento para filas de atendimento

É possível configurar o direcionamento das chamadas para uma ou mais filas de atendimento.

- Selecione a fila desejada.
- Determine o tempo de permanência ou recebimento da chamada, conforme a configuração disponível.
- Adicione a ação de desligar ao final do fluxo, quando aplicável.

> **Observação:** caso o cliente necessite de mais de uma fila para o recebimento, poderão ser adicionadas outras ações seguindo a mesma lógica de configuração.

### 4.2. Direcionamento para grupos de chamadas

As ligações podem ser direcionadas para um grupo de chamadas previamente cadastrado no sistema.

- Crie o grupo de chamadas.
- Adicione os ramais solicitados pelo cliente.
- Configure o tempo de toque do grupo.
- Adicione a ação de desligar ao final do fluxo, quando aplicável.

> **Observação:** caso seja necessário utilizar mais de um grupo, poderão ser adicionados outros direcionamentos na mesma regra.

### 4.3. Direcionamento direto para ramais

Também é possível encaminhar as ligações diretamente para um ou mais ramais específicos.

- Selecione o ramal de destino.
- Defina o tempo de toque, conforme a necessidade.
- Adicione a ação de desligar ao final do fluxo, quando aplicável.

> **Observação:** caso o cliente solicite mais ramais para o recebimento, poderão ser incluídos outros direcionamentos na sequência da regra.

### 4.4. Direcionamento para número externo

O sistema permite direcionar as chamadas para números externos, como telefones fixos ou móveis informados pelo cliente.

- Informe o número externo de destino.
- Valide o formato de discagem conforme o padrão configurado no servidor.
- Adicione a ação de direcionamento correspondente.
- Valide o funcionamento por meio de uma ligação de teste.

> **Observação:** pode ser utilizado em situações como falta de energia, indisponibilidade de equipamentos, problemas de infraestrutura ou necessidade de continuidade do atendimento fora da empresa.

## 5. Inclusão de pesquisa de satisfação

Caso o cliente já possua uma pesquisa de satisfação cadastrada no sistema VIP, ela poderá ser adicionada ao fluxo de atendimento. Nesse cenário, posicione a pesquisa antes da ação de desligamento, permitindo que o usuário participe da avaliação após o atendimento.

## 6. Validação e testes

Após finalizar a configuração, realize testes para validar o comportamento da regra:

- [ ] Confirmar se a DDR está cadastrada corretamente.
- [ ] Validar a expressão regular utilizada.
- [ ] Conferir os dias e horários de funcionamento.
- [ ] Validar os destinos configurados.
- [ ] Testar o direcionamento para filas.
- [ ] Testar o direcionamento para grupos.
- [ ] Testar o direcionamento para ramais.
- [ ] Testar o direcionamento para números externos, quando utilizado.
- [ ] Validar a pesquisa de satisfação, caso esteja configurada.
- [ ] Confirmar o encerramento correto do fluxo.

## 7. Considerações técnicas

A configuração das regras de discagem permite adaptar o recebimento das chamadas à estrutura operacional de cada cliente, oferecendo flexibilidade na distribuição dos atendimentos. Valide previamente com o cliente os destinos, horários, tempos de toque e condições de transbordo, garantindo que o fluxo configurado corresponda à necessidade solicitada.

**Resultado esperado:** proporcionar uma distribuição organizada das ligações de entrada, melhorar a disponibilidade do atendimento e permitir alternativas de direcionamento em situações de indisponibilidade ou emergência.
