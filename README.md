# Sistema Central · Nova Esperança

> Portal interno para padronização operacional, gestão de receitas, avaliações de desempenho, reclamações e ferramentas de produção.

![Versão](https://img.shields.io/badge/versão-2.21.0-ff8d2f)
![React](https://img.shields.io/badge/React-18-61dafb)
![Node.js](https://img.shields.io/badge/Node.js-22-339933)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-4169e1)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ed)

## Sobre o sistema

O Sistema Central reúne em um único portal os processos internos da Nova Esperança. A aplicação funciona em computadores e celulares, possui modo claro e escuro e separa os acessos conforme a função de cada usuário.

### Novidades da versão 2.21.0

- **Conversão em pão**: produto do relatório que não está na tabela é cadastrado sozinho; a tela pergunta só o preço e avisa antes de salvar ou imprimir se ainda faltar algum.

### Novidades da versão 2.20.1

- **Conversão em pão**: corrigido o salvamento em "Regras dos clientes" — só a primeira edição ia para o banco e era preciso sair e voltar na página para salvar as outras.

### Novidades da versão 2.20.0

- **Romaneio Santa Branca — Edição em massa:** nova aba para suspender entregas (férias, recesso) ou definir a quantidade de vários clientes de uma vez, por período ("até" vazio = até novo aviso) e dias da semana. As edições ficam listadas e podem ser alteradas ou removidas. Valem sobre a base do dia: dias futuros não entram no financeiro antes de serem editados ou impressos, e dias já salvos só mudam se a opção for marcada.

### Novidades da versão 2.19.5

- **Calculadora Gerdau:** os pedidos anotados em "Pedidos a cobrar" entram sozinhos no cálculo da AF. Enquanto o pedido estiver como "A cobrar", o total dele vira a linha **− Pedidos a cobrar** e sai do valor antes de dividir nos congelados (aparece nos cards, na tabela, na impressão e fica gravado no histórico). Ao marcar o pedido como cobrado, ele deixa de descontar.

### Novidades da versão 2.19.4

- **Calculadora Gerdau:** no lugar do campo "Desconto", agora tem a **quantidade de pão de leite** (e de qualquer outro produto cadastrado em "Outros produtos"). O valor (quantidade × R$ 0,80) sai da AF e só o resto é dividido nos congelados (Vermelho/Amarelo). Ex.: AF R$ 816,10 com 130 pães de leite → R$ 712,10 para os congelados, como na planilha.

### Novidades da versão 2.19.3

- **Mensagem de pendência para o cliente (Igaratá):** quando há pendência na AF, aparece um texto pronto — período, quanto passou de cada produto, quanto foi fornecido e quanto a AF tinha — com botão **Copiar mensagem** para colar no WhatsApp ou e-mail (dá para ajustar o texto antes).

### Novidades da versão 2.19.2

- **Saldo da AF × fornecido (Igaratá):** quando a AF tem mais que o fornecido, aparece **"Saldo positivo AF: +X kg"** (não é pendência). **Pendência** é só quando a AF tem menos que o fornecido ("Pendência: X kg acima da AF").

### Novidades da versão 2.19.1

- **Cancelamento na fila de pedidos:** o botão **Cancelar** agora fica em cada pedido da fila (aba das etiquetas), com quantidade (inteiro ou parte) e motivo; dá para desfazer. Pedido cancelado **não é impresso** (parcial imprime só o que sobrou, já em pacotes) nem entra no romaneio da Paraibuna. O Financeiro continua mostrando os cancelamentos, só para consulta.

### Novidades da versão 2.19.0

- **Etiquetas → Financeiro: cancelamentos.** Na lista "Pedidos do período", clique em **Cancelar** para registrar um cancelamento (o pedido inteiro ou só parte, com o motivo). O pedido continua no histórico marcado como CANCELADO, aparece destacado em vermelho (resumo, bloco "Cancelamentos", tabela de produtos e lista por unidade) e a quantidade cancelada sai do fornecido e da conta do saldo da AF. Dá para alterar ou desfazer; o CSV traz a lista de cancelamentos.

### Novidades da versão 2.18.1

- **Etiquetas → Financeiro:** a consulta agora é por **dias escolhidos** — clique nos dias do mês (quantos quiser, mesmo pulando dias); o botão "Marcar os dias com entrega" marca todos que tiveram pedido. Continua dando para ver o mês inteiro ou um período de/até. As tabelas mostram só os produtos que a unidade/cliente recebeu.

### Novidades da versão 2.18.0

- **Etiquetas → Financeiro:** a consulta por cliente e unidade agora é por **mês, semana, dia ou período (de/até)** e mostra os tipos de produto por dia e o total. Na **Igaratá**, há a tabela "Saldo da AF × fornecido" (como a planilha Calculadora IGARATA): digite o saldo da AF de cada produto em kg e ela calcula a diferença e mostra se há pendência (acima da AF ou faltando entregar). O saldo fica salvo para o período; o CSV leva tudo.
- **Calculadora Gerdau:** o saldo anterior virou um campo na tela (já preenchido, dá para corrigir) e aparece em linha própria no cálculo; pedidos a cobrar agora podem ser **editados**.

### Novidades da versão 2.17.1

- **RH sem Banco de Horas:** o item saiu do menu de todos os perfis (a pasta RH do Gerente ficou só com Folgas) e "Banco de Horas" não é mais categoria de ticket no Atendimento. Tickets antigos mantêm a categoria que tinham.

### Novidades da versão 2.17.0

- **Calculadora Gerdau** (Ferramentas → `/ferramentas/gerdau`, só Administrador): digite o valor da AF (e um desconto, se houver) e ela divide entre os pacotes Vermelho e Amarelo (50% cada, 7 unidades por pacote) só em pacotes inteiros, como a planilha. O que não fecha um pacote **não se perde mais**: fica salvo no banco como saldo e entra sozinho na próxima AF. Histórico de AFs, correção manual do saldo e impressão. Aba **Pedidos a cobrar** para anotar o que a Gerdau pede (pacotes Vermelho/Amarelo e outros produtos, como pão de leite) com total e marcação de "cobrado".

### Novidades da versão 2.15.0

- **Conversão em pão** (Ferramentas → `/ferramentas/conversao`, só Administrador): solte o PDF do "Relatório de Clientes" e a ferramenta lê cliente, período e itens, aplica a tabela de preços do cliente (preços da planilha "Calculadora") e converte o total em pão para faturar (ex.: 50% francês + 50% leite, arredondado para cima). Mostra também "tudo em um pão só", salva no histórico e imprime. Item novo no relatório? Escolha o produto uma vez e ele fica guardado para os próximos.

### Novidades da versão 2.14.3

- **Situação do usuário (Ativo / Afastado / Inativo)**: novo campo no cadastro de usuários; usuários inativos/afastados ficam bloqueados no login e nas requisições autenticadas; badge colorida na listagem.
- **Cadastro em massa da planilha de funcionários**: 35 usuários importados da planilha oficial com login `primeiro.último`, senha padrão `1234`, líderes atribuídos por turno/área (Beatriz/Aline/Guilherme/Michele), status `afastado` para turnos AFAS.
- **José Rogério (Gerente Produção 1º turno)**: cadastrado como exceção para ser responsável de produção 1º turno e motoristas.
- **Regra de líder flexibilizada**: Gerente agora também pode ser responsável de Funcionário (além de Líder), permitindo José Rogério avaliar produção 1º turno.

### Novidades da versão 2.14.2

### Novidades da versão 2.14.1

- **Gerente com menos itens de RH**: na pasta RH ele vê somente Folgas, Comunicados e Banco de Horas. ASO e a fila de Atendimento agora são exclusivos de **RH e Administrador** (bloqueado também na API).
- **Gerente continua abrindo os próprios tickets** (visão "meus tickets") e mantém Receitas, Avaliações, Reclamações e Meu desempenho.

### Novidades da versão 2.14.0

- **RH passa a gerenciar ASO, Comunicados e Banco de Horas** (era só leitura; agora tem permissão total como Administrador e Gerente).
- **Barra lateral com "Pasta RH" para Administrador**: itens de RH ficam dentro de uma pasta recolhível; para o RH continuam direto no menu.
- **Desabafo anônimo com anexo**: upload de arquivo (PDF, imagem, vídeo, áudio, texto até 20MB) na página pública antes do login.
- **Textos do desabafo ajustados**: "Não precisa logar. Sua mensagem será completamente anônima." — sem menção a RH/Administrador. Campo "Setor" removido.
- **Lista de desabafos (RH/ADM)**: cores melhoradas, modal de visualização com preview do anexo (imagem, vídeo, áudio, PDF), botão "Marcar como lido" direto no card.
- **Notificações**: badge de não-lidas permanece no ícone do sino (não na aba).

### Novidades da versão 2.13.0

- **Painel do RH igual ao do Administrador**: cabeçalho, faixa do sistema, quatro cartões de indicadores (tickets, ASO, folgas, desabafos) e pizza de reclamações por tipo.
- **Barra lateral sem a pasta RH**: Atendimento, Banco de Horas, Folgas, Comunicados e ASO ficam direto no menu; o item Atendimento ganhou **balão com a quantidade de tickets esperando resposta**.
- **Tickets com três status**: `Atendendo` (fila do RH), `Pendente` (aguardando o funcionário) e `Concluído` (arquivado no **Histórico**, com filtros de status, categoria, período e busca). Botões **Concluir** e **Reabrir**; resposta do RH reabre ticket concluído.
- **Anexo na abertura do ticket**: o arquivo entra como primeira mensagem da conversa.
- **ASO, Comunicados e Banco de Horas como funcionário para o perfil RH**: a gestão desses módulos fica com Administrador e Gerente; o RH vê o próprio registro como qualquer funcionário.
- **Desabafo anônimo**: botão na tela de login que abre uma página pública (sem login) para enviar uma mensagem ao RH e ao Administrador, sem registro de quem enviou. Os desabafos aparecem em **Desabafos** na barra lateral (RH/Administrador) e no sino de notificações, com marcação de lido.

### Novidades da versão 2.12.0

- **Novo perfil RH**: acesso dedicado a ASO, Banco de Horas, Folgas, Atendimento e Comunicados, com MIPs e Reclamações apenas para consulta. Sem Receitas, Avaliações, Usuários ou Configurações. Pode ser criado em Usuários ou pela planilha de importação (perfil `RH`).
- **Atendimento liberado para o funcionário**: o topo do portal e o Início agora têm o atalho para abrir ticket e conversar com o RH.

### Novidades da versão 2.11.2

- Coluna `setores` do modelo de importação de usuários também com lista suspensa (escolha um setor e complete com `;` para combinar vários).

### Novidades da versão 2.11.1

- Modelo de importação de usuários agora com **listas suspensas automáticas** (perfil, responsável, função, categoria) geradas na hora com os dados atuais — Líderes novos já aparecem; aba de instruções com exemplo de linha.

### Novidades da versão 2.11.0

- **Usuários — cadastro em massa por planilha**: botão "Baixar modelo da planilha" (.xlsx com aba de instruções) e "Importar planilha" na tela Gerenciamento de Usuários; senha padrão **"1234"** para todos os importados, com troca obrigatória no primeiro acesso; relatório de linhas criadas/ignoradas.

### Novidades da versão 2.10.0

- Locais de Exame agora em Central de configurações (aba própria; página separada removida);
- **Banco de Horas**: lote por competência, upload em massa (PDFs + XLSX de mapeamento + ZIP por matrícula), match por matrícula/nome, revisão ✅⚠️❌, publicação com notificação, upload individual, Meu Banco de Horas e histórico; matrícula/CPF no cadastro de usuários;
- **Folgas**: escalas 5x2/6x1/12x36/4x2/Revezamento/Personalizado com ciclo automático, detecção de conflitos, rascunho→publicação, grade visual, folga individual, solicitações com aprovação e Minhas Folgas (PDF/.ics);
- Módulo 8 (Agendamentos Gerais) descartado por decisão do mantenedor.

### Novidades da versão 2.9.0

- ASO enxuto: só 2 registros de teste, agendamentos na mesma página (abas Funcionários/Agendamentos), PDF com ver/alterar, botão verde "Atualizar exame" (último + vencimento + PDF) e "Novo funcionário"; presença virou status (botão só no Meu ASO); notificação imediata ao vencer; concluir agendamento já abre o exame preenchido;
- **Atendimento (chat + tickets)**: número automático TK-AAAA-NNNN, categorias, status, prioridade com SLA, anexos até 50MB + áudio gravado, busca, exportação PDF e notificações;
- **Central de notificações**: pop-up em tempo real (10s + som), página de histórico/filtros/preferências (ASO vencido e oficiais sempre ativos) e **Comunicados** do RH com prioridade, agendamento, relatório de leitura e reenvio.

### Novidades da versão 2.8.0

- Módulo **ASO (Fase 1)**: controle por funcionário com faixas 🔴🟠🟡🟢, job diário de recálculo e painel do RH com contadores, filtros e exportação CSV;
- **Locais de Exame**: CRUD com busca, filtro ativos/inativos e trava de exclusão com agendamento futuro (oferece inativar);
- **Agendamentos de ASO**: data/hora, local, confirmação de presença, reagendamento e exportação `.ics`;
- **Meu ASO** no perfil do funcionário: faixa, % restante, dias a vencer, PDF, histórico e botão de presença;
- Importação em massa da planilha atual (67 funcionários, faixa da planilha preservada) e notificações no sino existente;
- Auditoria de todas as ações do módulo em `logs_auditoria`.

### Novidades da versão 2.7.2

- Nova aba **Pão com margarina** com a base diária da Johnson;
- 60 etiquetas iniciais extraídas do modelo: 28 do 1º turno, 20 do 2º e 12 do 3º;
- Carregamento independente da base de cada turno na data escolhida;
- Atalho para carregar o 2º e o 3º turnos juntos no mesmo arquivo;
- Uma etiqueta por setor, preservando a quantidade integral informada;
- Impressão dos três turnos no mesmo arquivo, com uma linha vazia entre eles;
- Edição, inclusão e remoção de setores, tipos e quantidades pela interface;
- Consolidação dos pães com margarina no cliente Johnson no Financeiro.

### Segurança da versão 2.6.0

- Imagens de compilação atualizadas do Node.js 18 para o Node.js 22;
- Express atualizado para a versão 5;
- React Router atualizado para a versão 7;
- Vite atualizado para a versão 8;
- Editor legado substituído por uma integração mantida com Quill 2;
- Dependências de produção e desenvolvimento auditadas sem vulnerabilidades conhecidas;
- Saída do Docker limpa de avisos informativos do npm durante a instalação.

### Novidades da versão 2.1.0

- Pop-ups de MIP aprovada, reprovada com orientação e aguardando revisão;
- Aba independente **Validades**, removendo esse fluxo da Johnson;
- Regras de validade configuráveis por produto, dias e quantidade de etiquetas;
- Fabricação configurável para o segundo e terceiro turnos;
- Exclusão segura de tipos de pão pela interface;
- Tipos personalizados exibidos com capitalização normal;
- Salvamento de locais recorrentes nas etiquetas genéricas.

### Novidades da versão 2.2.0

- Arquivamento em massa de etiquetas selecionadas;
- Arquivamento de todas as etiquetas de um mês;
- Consulta do arquivo por mês, restauração e exclusão;
- Aba Financeiro preenchida automaticamente pelos clientes das etiquetas;
- Relação automática de cada cliente com suas unidades;
- Consolidação mensal por cliente, unidade e produto;
- Exportação da consulta financeira em CSV.

### Novidades da versão 2.3.0

- Financeiro com subaba própria para Igaratá, Paraibuna, Johnson e Genéricas;
- Unidades agrupadas automaticamente por setor, incluindo Educação, Saúde e Assistência Social;
- Consulta mensal e CSV separados pelo cliente selecionado;
- Arquivo organizado por cliente e dia, seguindo a lógica dos PDFs;
- Restauração e exclusão do arquivo diário completo;
- Validades com 28 etiquetas no primeiro turno;
- Segundo e terceiro turnos reunidos em um único arquivo com 40 etiquetas e fabricação no dia seguinte;
- Regra adicional de 5 etiquetas com validade de três dias;
- Layout visual anterior das etiquetas preservado.

### Novidades da versão 2.4.0

- Quantidade de etiquetas editável para cada dia antes da geração;
- Alteração diária não modifica os valores padrão;
- Edição completa das regras de validade pela interface;
- Quantidade padrão independente para o 1º turno;
- Quantidade padrão conjunta para o 2º e 3º turnos;
- Dias de validade e nome da regra editáveis;
- Prazo de fabricação do arquivo conjunto configurável.

### Correção da versão 2.4.1

- Todos os turnos de validade são impressos no mesmo PDF diário;
- O 1º turno aparece primeiro;
- O lote conjunto do 2º e 3º turnos aparece depois;
- Uma linha completa em branco separa os dois lotes;
- A separação permanece alinhada mesmo com quantidades diárias personalizadas;
- Nome do arquivo unificado em `VALIDADES_DD.MM.pdf`;
- Arquivo histórico de validade novamente agrupado por dia.

### Correção da versão 2.5.4

- Unifica a fabricação das validades da Johnson: todos os turnos usam a data de um dia antes da entrega.
- A validade de todos os turnos é calculada a partir dessa mesma fabricação.

### Correção da versão 2.5.3

- Organiza a impressão da Johnson em blocos completos por turno: lanches, validades correspondentes e uma linha vazia antes do próximo turno.
- Impede que as validades fiquem deslocadas para o final de arquivos maiores.

### Correção da versão 2.5.2

- Regra de datas desta versão substituída pela correção 2.5.4.
- Mantém todos os turnos no mesmo arquivo, com uma linha inteira vazia entre eles nos blocos de lanches e de validades.

### Correção da versão 2.5.1

- Restaura a geração automática das etiquetas de fabricação e validade dos lanches da Johnson.
- A correção também vale para pedidos antigos, copiados ou editados, sem precisar cadastrá-los novamente.

### Novidades da versão 2.5.0

- Filtro de tipo de pão no resumo Financeiro;
- Filtros de cliente, mês, setor, unidade e pão podem ser combinados;
- Cópia de um dia completo para uma nova data;
- Cópia disponível nas etiquetas ativas e no Arquivo;
- Edição de pedidos já cadastrados;
- Alteração de setor/local, tipo de pão e quantidade;
- Recálculo automático dos pacotes após a edição;
- Edição compatível com pedidos fixos, manuais, genéricos e validades;
- Persistência no banco corrigida para regras de validade e arquivo diário.

### Módulos disponíveis

| Módulo | Principais recursos |
|---|---|
| MIPs | Criação, edição, aprovação, reprovação com orientação e histórico detalhado de versões |
| Receitas | Cadastro, cálculo proporcional, arredondamento automático, edição e histórico |
| Avaliações | Modelos por função, perguntas configuráveis, avaliação mensal e histórico de desempenho |
| Reclamações | Clientes, tipos, prioridades, SLA, cronômetro, fotos, conclusão e indicadores |
| Etiquetas | Rotas, pedidos fixos, tipos de pão, impressão Pimaco 6187, PDF e totais por tipo |
| Pacotes e Caixas | Cálculos de produção, configurações e resumos consolidados |
| Usuários | Perfis, vínculos de liderança, senha temporária e categorias adicionais de acesso |
| Personalização | Nome do portal, logo do sistema e logo dos relatórios de avaliação |
| Backup | Geração, download, exclusão e restauração do PostgreSQL pela interface |

## Perfis de acesso

### Funcionário

- Consulta MIPs e receitas publicadas;
- Visualiza suas próprias avaliações e histórico de desempenho;
- Consulta as métricas de reclamações;
- Altera a própria senha;
- Utiliza uma interface simplificada, sem barra lateral.

### Líder

- Possui as permissões operacionais de criação e edição;
- Avalia somente os funcionários vinculados à sua equipe;
- Registra e acompanha reclamações;
- Consulta as próprias avaliações.

### Gerente

- Possui as permissões operacionais de Líder;
- Visualiza avaliações de todos os líderes e funcionários;
- Recebe avaliação exclusivamente do Administrador e utiliza modelo definido no cadastro;
- Registra e acompanha reclamações.

### Administrador

- Possui acesso completo ao portal;
- Aprova ou reprova MIPs;
- Gerencia usuários, modelos, perguntas, clientes e tipos de reclamação;
- Personaliza o portal;
- Acessa Etiquetas e Pacotes/Caixas;
- Gera, baixa, exclui e restaura backups do banco.

## Avaliações de desempenho

- Os modelos iniciais reproduzem os formulários fornecidos para Embalagem, Forneiro, Líderes, Motorista, Padeiro e Auxiliar de Padeiro;
- O Administrador pode criar modelos e adicionar, editar ou remover perguntas;
- Cada avaliação é publicada automaticamente no perfil do usuário avaliado;
- Líderes visualizam somente a própria equipe;
- O histórico apresenta evolução mensal e destaque visual da meta de 80%;
- Avaliações antigas preservam as perguntas e critérios utilizados na época.

## Gestão de reclamações

Cada reclamação contém:

- Cliente;
- Tipo de reclamação;
- Líder responsável;
- Descrição;
- Fotos e anexos;
- Nível de importância;
- Prazo automático e status.

| Prioridade inicial | Cor | Prazo padrão |
|---|---:|---:|
| Não urgente | Verde | 24 horas |
| Média | Amarelo | 3 horas |
| Imediata | Vermelho | 1 hora |

Os três prazos podem ser alterados pelo Administrador em **Central de configurações → Reclamações**. Alterações afetam novas reclamações e não modificam os prazos já iniciados.

O painel apresenta totais, reclamações abertas, atrasadas e concluídas, tempo médio de solução e gráficos por tipo, cliente, líder, prioridade e mês.

## Backup e restauração

O Administrador encontra os backups em:

```text
Central de configurações → Backup do banco
```

O sistema permite:

- Gerar uma cópia completa em formato PostgreSQL `.dump`;
- Baixar o arquivo para outro computador;
- Excluir cópias antigas;
- Restaurar um backup existente;
- Consultar o histórico das operações.

Antes de restaurar, o sistema exige a senha atual do Administrador e gera automaticamente uma cópia do banco vigente. Os arquivos permanecem na pasta `backups` do servidor e não são publicados pelo Nginx.

## Requisitos

- Docker Engine;
- Docker Compose;
- Docker Buildx;
- Git, caso as atualizações sejam feitas pelo GitHub;
- Portas `7070`, `7001` e `7002` disponíveis no servidor.

Se aparecer `buildx Docker CLI plugin not found`, instale o plugin uma única vez:

```bash
chmod +x install-buildx.sh
./install-buildx.sh
```

Depois confirme com `docker buildx version` e execute novamente o Docker Compose.

## Instalação

### 1. Clonar o projeto

```bash
git clone https://github.com/serverlatinhaseca-lgtm/Sistema-MIPs.git
cd Sistema-MIPs
```

### 2. Criar o arquivo de ambiente

```bash
cp .env.example .env
nano .env
```

Exemplo:

```env
POSTGRES_USER=postgres
POSTGRES_PASSWORD=DEFINA_UMA_SENHA_FORTE_PARA_O_BANCO
POSTGRES_DB=mips_db
JWT_SECRET=COLE_AQUI_UMA_CHAVE_ALEATORIA_DE_64_CARACTERES
ADMIN_INITIAL_PASSWORD=DEFINA_UMA_SENHA_INICIAL_FORTE
```

Gere uma chave JWT segura com:

```bash
openssl rand -hex 32
```

### 3. Construir e iniciar

```bash
docker compose up -d --build
docker compose ps
```

### 4. Acessar

```text
Portal: http://IP_DO_SERVIDOR:7070
API:    http://IP_DO_SERVIDOR:7001
```

A conta administrativa inicial utiliza a senha definida em `ADMIN_INITIAL_PASSWORD`. Essa variável não redefine a senha depois que a conta já existe.

## Atualização segura

```bash
cd ~/Sistema-MIPs
git pull --ff-only origin main
docker compose up -d --build
docker compose ps
```

> **Importante:** não execute `docker compose down -v` em produção. A opção `-v` remove o volume do PostgreSQL e apaga o banco.

As migrações necessárias são aplicadas automaticamente pelo backend durante a inicialização.

## Comandos úteis

### Verificar a API

```bash
curl http://localhost:7001/api/health
```

Resultado esperado:

```json
{"ok":true}
```

### Consultar os serviços

```bash
docker compose ps
```

### Consultar logs

```bash
docker compose logs --tail=100 backend
docker compose logs --tail=100 frontend
docker compose logs --tail=100 db
```

### Reiniciar os serviços

```bash
docker compose restart
```

## Testes e validação

### Backend

```bash
cd backend
npm test
```

### Frontend

```bash
cd frontend
npm ci
npm run build
```

Antes da publicação da versão 2.0.0 foram validados:

- Compilação de produção do frontend;
- Sintaxe do backend;
- JavaScript da ferramenta Etiquetas;
- Testes das regras de avaliação;
- Instalação limpa das dependências do backend;
- Integridade do pacote de distribuição;
- Presença do `.env.example` e das configurações Docker.

## Estrutura do projeto

```text
Sistema-MIPs/
├── backend/
│   ├── index.js
│   ├── init.sql
│   ├── modelos-avaliacao.json
│   ├── clientes-iniciais.json
│   └── Dockerfile
├── frontend/
│   ├── public/admin-tools/
│   ├── src/components/
│   ├── src/pages/
│   └── Dockerfile
├── backups/                 # Criada no servidor; não enviada ao GitHub
├── docker-compose.yml
├── .env.example
└── README.md
```

## Solução de problemas

### Porta 7001 já está em uso

```bash
docker ps --filter publish=7001 --format 'table {{.ID}}\t{{.Names}}\t{{.Ports}}'
```

Pare somente o contêiner antigo do próprio Portal - Nova Esperança antes de subir a nova versão.

### Conflito com o nome do contêiner

Isso pode ocorrer após mudar o nome da pasta ou iniciar o mesmo Compose com outro nome de projeto:

```bash
docker ps -a --filter name=portal_mips
```

Confirme os contêineres encontrados antes de removê-los.

### Backend não fica saudável

```bash
docker compose logs --tail=150 backend
docker compose logs --tail=100 db
```

Confira principalmente as variáveis do `.env` e a saúde do PostgreSQL.

### Alteração não apareceu no navegador

```bash
git pull --ff-only origin main
docker compose up -d --build
```

Depois faça uma atualização forçada no navegador com `Ctrl + F5`.

## Segurança

- Nunca envie o arquivo `.env` ao GitHub;
- Nunca envie arquivos `.dump`, uploads ou volumes do PostgreSQL ao repositório;
- Mantenha o repositório privado quando houver código ou informações internas;
- Utilize uma chave JWT longa e senhas exclusivas;
- Baixe periodicamente os backups para outro computador;
- Não exponha diretamente as portas do PostgreSQL na internet.

---

**Sistema Central · Nova Esperança — versão 2.0.0**  
Tecnologia e tradição em produção de pães.
