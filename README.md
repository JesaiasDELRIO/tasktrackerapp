# ⚔️ tasktrackerapp
    Gerenciador de tarefas pessoal que combina produtividade prática
    (inspirado no **TickTick**) com elementos de gamificação e RPG (inspirado
    no **Habitica**) para transformar sua rotina em progresso visível.

    ---

    ## 🎯 Sobre o Projeto

    Organizar tarefas do dia a dia nem sempre é motivador, enquanto apps
    focados apenas em gamificação às vezes deixam a desejar em recursos
    avançados de gestão.

    O **tasktrakerapp** une o melhor dos dois mundos em um só lugar:
    - **Gestão flexível:** visualize e organize suas tarefas do jeito que
    fizer mais sentido no momento (Lista, Kanban, Calendário ou Projetos);
    - **Foco integrado:** execute suas tarefas usando o temporizador Pomodoro
    nativo;
    - **Motivação contínua:** ganhe XP, suba de nível, mantenha sequências
    (*streaks*) e desbloqueie recompensas ao concluir tarefas e sessões de
    foco.

    ---

    ## ✨ Funcionalidades

    ### 📋 Gestão de Tarefas e Visualizações
    - [ ] **Visualização em Lista:** ideal para o dia a dia, com prioridades,
    tags, subtarefas e datas de vencimento.
    - [ ] **Visualização em Kanban:** organize tarefas em colunas
    personalizáveis (ex: `A Fazer`, `Em Progresso`, `Concluído`) com *drag and
    drop*.
    - [ ] **Visualização em Calendário:** acompanhe compromissos e prazos em
    visão diária, semanal ou mensal.
    - [ ] **Visualização por Projetos:** agrupe tarefas relacionadas sob
    projetos com barra de progresso e metas específicas.

    ### 🍅 Foco e Produtividade
    - [ ] **Timer Pomodoro Integrado:** inicie ciclos de foco vinculados
    diretamente a uma tarefa específica.
    - [ ] **Personalização de Ciclos:** ajuste o tempo de foco, pausa curta e
    pausa longa.
    - [ ] **Registro de Tempo:** histórico de quantos pomodoros/minutos foram
    dedicados a cada tarefa ou projeto.

    ### 🎮 Gamificação (Estilo Habitica)
    - [ ] **Sistema de XP e Níveis:** cada tarefa concluída (e cada ciclo
    Pomodoro finalizado) gera pontos de experiência conforme a
    dificuldade/prioridade.
    - [ ] **Hábitos e Tarefas Diárias:** controle de recorrência com contagem
    de *streaks* (sequências).
    - [ ] **Moedas e Recompensas:** ganhe moedas ao completar tarefas e gaste
    em recompensas personalizadas definidas por você (ex: "1h de jogo", "pedir
    um lanche").
    - [ ] **Perfil / Personagem:** evolução visual de nível, estatísticas e
    conquistas (*badges*).

    ---

    ## 🗺️ Roadmap

    - [ ] **Fase 1 (MVP):** CRUD de tarefas, visualizações em Lista e Kanban,
    e sistema básico de XP/Nível.
    - [ ] **Fase 2:** Visualização em Calendário, organização por Projetos e
    Timer Pomodoro vinculado às tarefas.
    - [ ] **Fase 3:** Hábitos recorrentes, loja de recompensas personalizadas,
    conquistas e estatísticas de produtividade.
    - [ ] **Fase 4:** Tema claro/escuro, notificações, sincronização
    mobile/PWA e integração com Google Calendar.

    ---

    ## 🛠️ Tecnologias Utilizadas

    > *(Preencha com a stack que escolher)*

    - **Front-end:** [Ex: React, Next.js, Vue, Svelte, Tailwind CSS]
    - **Back-end:** [Ex: Node.js, Python/FastAPI, Go, Supabase]
    - **Banco de Dados:** [Ex: PostgreSQL, SQLite, Prisma/Drizzle]
    - **Estado / Drag & Drop:** [Ex: Zustand, dnd-kit]

    ---

    ## 🚀 Como Executar Localmente

    ### Pré-requisitos
    - [Ex: Node.js 20+]
    - [Ex: Git]

    ### Passo a passo

    ```bash
    # 1. Clone o repositório
    git clone https://github.com/[seu-usuario]/[nome-do-repositorio].git

    # 2. Acesse a pasta do projeto
    cd [nome-do-repositorio]

    # 3. Instale as dependências
    [Ex: npm install]

    # 4. Configure as variáveis de ambiente

Resume with -c (or command below):
agy --conversation=58ae7c76-65df-417d-b011-c345d4df866a

    cp .env.example .env

    # 5. Inicie a aplicação
    [Ex: npm run dev]
  ──────
  📂 Estrutura do Projeto

    ├── src/
    │   ├── features/
    │   │   ├── tasks/          # Lista, Kanban, Calendário e Projetos
    │   │   ├── pomodoro/       # Timer, ciclos e histórico de foco
    │   │   └── gamification/   # XP, níveis, hábitos, moedas e recompensas
    │   ├── components/         # Componentes de interface compartilhados
    │   └── lib/                # Configurações e utilitários
    └── README.md
  ──────
  📄 Licença

  Distribuído sob a licença [MIT / Privada]. Veja LICENSE para mais
  informações.
  ──────
  👤 Autor

  Desenvolvido por [Seu Nome] — GitHub https://github.com/seu-usuario |
  LinkedIn https://linkedin.com/in/seu-perfil
