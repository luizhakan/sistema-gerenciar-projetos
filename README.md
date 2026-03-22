# Documento de Regra de Negócio

## Project Flow & ROI Optimizer

## 1. Visão Geral do Produto

O Project Flow & ROI Optimizer é uma ferramenta de gestão de carga de trabalho desenhada para desenvolvedores e Tech Leads que lidam com múltiplos contextos simultâneos. Diferente de um gerenciador de tarefas comum, ele foca na capacidade cognitiva e no valor financeiro, ajudando o usuário a priorizar o que traz dinheiro e a liquidar rapidamente o que é apenas "obrigação".

## 2. Pilares Estratégicos

### 2.1. Matriz de Prioridade Financeira (ROI)

O sistema não trata todos os projetos como iguais. Eles são classificados em:

- **Projetos de Lucro (Freelas/SaaS):** projetos que geram receita direta.
- **Projetos de Obrigação (Bloqueadores):** projetos sem retorno financeiro imediato, burocracias ou legados que precisam ser finalizados para liberar agenda.

**Métrica de Valor Real da Hora**

O sistema calcula o ROI real de cada projeto através da fórmula:

```text
Valor da Hora Real = Valor Total do Contrato / Soma dos Pesos das Tarefas
```

### 2.2. Sistema de Slots de Energia (Capacity Planning)

Em vez de horas brutas, o sistema utiliza "Slots de Foco" (ex: 6 slots de 1 hora por dia).

- **Alocação Dinâmica:** cada tarefa consome frações ou múltiplos de slots.
- **Trava de Admissão:** o sistema impede (ou alerta fortemente) a adição de novos projetos se os slots semanais já estiverem comprometidos com os projetos atuais.
- **Visualização de Disponibilidade:** exibe claramente quantos slots estão "Livres para Venda" (novos freelas).

## 3. Modelo de Dados e Entidades (Business Objects)

### 3.1. Projeto (Project)

- `id`: Identificador único.
- `nome`: Título do projeto.
- `tipo`: Enum (`LUCRO`, `OBRIGAÇÃO`).
- `valor_total`: Valor monetário (0 para obrigações).
- `deadline`: Data limite para conclusão.
- `status`: Enum (`ATIVO`, `PAUSADO`, `CONCLUÍDO`).

### 3.2. Checklist de Tarefas (Task)

- `id`: Identificador único.
- `titulo`: Descrição da tarefa.
- `peso`: Escala de esforço de 1 (baixo) a 5 (alto).
- `concluida`: Booleano.
- `ordem`: Sequência de execução.

## 4. Regras de Negócio Detalhadas

### RN01: Priorização de Execução

O sistema deve sugerir a ordem do dia baseada em:

- **Pico de Energia:** sugerir tarefas de alto peso/lucro para os primeiros slots do dia.
- **Liquidação de Obrigações:** sugerir pelo menos 1 slot diário para projetos de `OBRIGAÇÃO` até que a barra de "Caminho para a Liberdade" seja preenchida.

### RN02: Custo de Oportunidade

O dashboard deve exibir um cálculo de "Perda de Lucro Teórica".

**Cálculo:**

```text
(Slots gastos em Obrigações) * (Média de Valor/Hora dos Freelas Ativos)
```

**Objetivo:** motivar o encerramento rápido de tarefas não lucrativas.

### RN03: Checklist como Métrica de Progresso

O progresso de um projeto não é baseado na quantidade de tarefas, mas na soma dos pesos.

```text
Progresso % = (Soma dos pesos das tasks concluídas / Soma total dos pesos do projeto) * 100
```

### RN04: Fluxo de Substituição de Projetos

Quando um projeto é marcado como `CONCLUÍDO`:

- os slots ocupados por ele tornam-se "Disponíveis";
- o sistema emite um relatório de "Espaço para Novos Freelas";
- o histórico de ROI desse projeto é salvo para comparação futura com novos orçamentos.

## 5. Interface e Experiência (UX)

- **Dashboard "Barra de Capacidade":** uma barra que enche conforme você aloca tarefas no dia. Se passar de 100%, fica vermelha.
- **Gráfico de Dispersão (Matriz ROI):** visualização de Esforço vs. Lucro para identificar projetos "Dreno de Energia".
- **Checklist Minimalista:** interface focada em marcar o próximo "Check" sem distrações, integrado ao fluxo de slots.

## 6. Stack Tecnológica Sugerida (MVP)

- **Database:** PostgreSQL (relacionamento robusto entre Projetos e Tasks).
- **ORM:** Prisma (tipagem forte para cálculos de ROI).
- **API:** NestJS (estrutura modular para regras de negócio complexas).
- **Frontend:** React Native.