# AutoGo — gestão comercial para revendas e concessionárias de veículos

🇧🇷 Português · [🇺🇸 English](README.en.md)

> Este repositório é uma **vitrine**: descreve o produto, a arquitetura e as decisões técnicas. O código-fonte é privado, porque o AutoGo é um produto comercial. Em entrevista, apresento o código por compartilhamento de tela.

**Site:** https://autogo.com.br · **Autor:** [Helder Dombroski](https://www.linkedin.com/in/helder-dombroski-1b61a237/), fundador e único desenvolvedor · **Em desenvolvimento desde:** março de 2023 · **Situação:** em produção, com usuários reais há cerca de 2 anos, em início de vendas

## O problema

Uma loja de veículos vive de quatro coisas que costumam ficar em lugares separados: os contatos que chegam (quase sempre pelo WhatsApp), o estoque, a avaliação do carro que o cliente quer dar na troca e as metas da equipe. Quando cada uma mora numa planilha ou na cabeça de um vendedor, o gerente não sabe quais contatos estão parados, o vendedor esquece de retornar e a avaliação do usado demora.

Conheço esse problema de dentro: fui gerente geral de concessionária. O AutoGo resolve o que eu via todos os dias no salão de vendas.

## Para quem

Revendas e concessionárias de veículos, com perfis de acesso para administrador, gerente, vendedor, secretaria e SDR (pré-vendas). Cada pessoa só vê o que o seu papel e a sua loja permitem.

## O que o produto faz

| Área | O que entrega |
|---|---|
| CRM em Kanban | Funil de leads; leads sem ação mudam de etapa sozinhos, por tarefa agendada no banco |
| Pontuação de leads | Pontuação automática dos leads, em uso em produção |
| Estoque | Cadastro e acompanhamento dos veículos da loja |
| Avaliação de usados | Consulta à tabela FIPE para precificar o veículo de troca |
| Metas e propostas | Metas da equipe e propostas comerciais |
| Assinaturas | Planos pagos com Stripe: checkout, portal do cliente e webhook |
| IA | Chat, análises, insights de relatório, melhoria de texto e notificações com a API do Gemini; insights por vendedor pré-calculados por tarefa agendada |
| WhatsApp | Extensão de Chrome que liga o WhatsApp Web ao CRM (ver abaixo) |

## Arquitetura

```mermaid
flowchart LR
    subgraph Usuarios["Usuários"]
        NAV["Navegador<br/>(aplicação web)"]
        EXT["Extensão de Chrome<br/>no WhatsApp Web"]
    end

    subgraph Vercel["Vercel (região São Paulo)"]
        MW["Middleware de segurança"]
        APP["Next.js App Router<br/>páginas React"]
        API["API Routes<br/>(TypeScript)"]
    end

    subgraph Supabase["Supabase"]
        AUTH["Auth"]
        PG[("PostgreSQL<br/>Row Level Security")]
        CRON["pg_cron<br/>tarefas agendadas"]
    end

    STRIPE["Stripe"]
    GEMINI["API do Gemini"]
    FIPE["Tabela FIPE"]

    NAV --> MW --> APP
    APP --> API
    API --> AUTH
    API --> PG
    CRON --> PG
    API <--> STRIPE
    API --> GEMINI
    API --> FIPE
    EXT --> AUTH
    EXT --> PG
    EXT --> GEMINI
```

A aplicação web é um único projeto Next.js: as páginas e a API ficam no mesmo repositório. O banco não é só armazenamento. As regras de quem pode ver o quê estão nele, em políticas de Row Level Security, e por isso valem igualmente para a aplicação web e para a extensão de Chrome.

### Extensão de Chrome (AutoGo Workspace)

O vendedor atende pelo WhatsApp Web. A extensão abre um painel lateral ao lado da conversa e permite, sem sair dela, classificar o contato como lead, registrar notas, usar respostas e mídias prontas e pedir um resumo da conversa à IA.

- Manifest V3: service worker, content script e painel lateral (`sidePanel`).
- A sessão do usuário é mantida no service worker; o content script cuida só da página do WhatsApp Web.
- Os seletores de DOM do WhatsApp Web ficam isolados em um arquivo próprio, porque mudam sem aviso e precisam ser trocados sem tocar no resto.

## Tecnologias e o papel de cada uma

| Tecnologia | Papel no AutoGo |
|---|---|
| TypeScript (modo `strict`) | Linguagem de toda a aplicação web, do componente à rota de API |
| Next.js (App Router) e React | Páginas e API no mesmo projeto |
| Tailwind CSS | Estilo da interface |
| Supabase (Auth e PostgreSQL) | Autenticação e banco de dados |
| PostgreSQL | Modelo de dados, funções, triggers e políticas RLS, em migrações SQL versionadas |
| pg_cron | Tarefas agendadas dentro do banco |
| Stripe | Assinaturas: checkout, portal do cliente e webhook |
| API do Google Gemini | Chat, análises, insights e resumo de conversas, na hora da requisição |
| TensorFlow.js | Pontuação de leads (rede densa) e previsão usada nos insights agendados (LSTM) |
| Jest e Playwright | Testes de integração e de ponta a ponta |
| GitHub Actions e Husky | Integração contínua e ganchos de git |
| Vercel | Hospedagem e implantação da aplicação web |
| Chrome Extensions (Manifest V3) | Integração com o WhatsApp Web |

## Decisões técnicas

**Autorização no banco, não só na aplicação.** O controle de acesso por papel e por loja é aplicado com Row Level Security no PostgreSQL. Uma rota de API com defeito não vaza dados de outra loja, porque a consulta já volta filtrada. O custo é real: são 261 políticas para manter, e cada tabela nova exige pensar nas políticas antes do código.

**Esquema versionado em migrações.** Toda mudança de banco é um arquivo SQL no repositório (124 migrações); o histórico do esquema é o histórico do git.

**Movimento automático de leads dentro do banco.** As regras do funil rodam como função SQL agendada com `pg_cron`, e cada movimento fica registrado em log. A regra não depende de um servidor de aplicação estar acordado.

**Insights fora do caminho da requisição.** Os insights de cada vendedor são pré-calculados por uma tarefa agendada, com um motor de análise próprio, e gravados em cache; o painel lê o resultado pronto em vez de esperar o cálculo.

**Um único ponto de chamada ao LLM, com contingência.** Todas as chamadas ao Gemini passam pelo mesmo serviço. Quando a API falha, a rota devolve uma resposta de contingência, e a tela não fica vazia.

**Segurança na borda.** Um middleware aplica limite de requisições, e os cabeçalhos de segurança são definidos na configuração de implantação.

**Webhooks de saída sem bloquear a venda.** Quando uma venda é concluída, os webhooks de saída são disparados de forma assíncrona.

## Como é testado

- **Jest**: cinco suítes de integração.
- **Playwright**: testes de ponta a ponta em três navegadores, com três papéis de usuário.
- **GitHub Actions**: o pipeline de integração contínua sobe um PostgreSQL de teste e roda as suítes. O pipeline passa na `main`.
- **Ganchos de git** (Husky): lint e checagem de tipos no commit; testes, build e auditoria de dependências no push.

## Como é implantado

- **Produção na Vercel**, na região de São Paulo.
- **Homologação em servidor próprio** (VPS Linux com PM2).
- **Banco no Supabase**, com o esquema em migrações SQL versionadas.

## Números do código

| Métrica | Valor | Como foi medido |
|---|---|---|
| Commits no repositório atual | 437 | `git rev-list --all --count`, novembro de 2026 |
| Migrações SQL versionadas | 124 | `git ls-files` nas pastas de migração |
| Políticas de Row Level Security | 261 | Ocorrências de `CREATE POLICY` nas migrações |
| Arquivos TypeScript | 948 | `.ts` e `.tsx` versionados |

O produto passou por nomes e versões anteriores desde 2023. A versão atual é uma reescrita completa, iniciada em julho de 2025; os números acima são dela.

## Contato

- E-mail: helderd@gmail.com
- LinkedIn: https://www.linkedin.com/in/helder-dombroski-1b61a237/
- GitHub: https://github.com/d0mb
