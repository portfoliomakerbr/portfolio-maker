# Arquitetura

> Documentação técnica. Para o que o app faz e como rodar localmente, veja **[README.md](./README.md)**.

## Estrutura de pastas

```
src/
├── lib/supabase.ts          # instância única do client Supabase
├── lib/icons.ts              # ícones de tecnologia e de link, ambos via skillicons.dev
├── lib/emailjs.ts             # envio do formulário de contato
├── types/portfolio.ts       # Portfolio, Projeto, Experiencia, LinkItem
├── composables/              # ver seção "Composables" abaixo
├── components/
│   ├── layout/                # AppHeader, AppFooter
│   ├── portfolio/              # editores e cards de exibição
│   └── ui/                     # ModalTeleport, ConfirmDialog
├── views/                     # uma por rota
└── router/index.ts

supabase/
├── migrations/                # schema + policies, versionadas
└── functions/
    ├── portfolio-save/         # upsert do portfólio
    └── login/                   # login com bloqueio por tentativas erradas
```

Sem Pinia: o único estado realmente global do app é a sessão de autenticação, e ela já é bem servida por `provide/inject` (ver tabela abaixo) — adicionar uma lib de store pra isso seria peso morto num app deste tamanho, e a proposta aqui é justamente mostrar a Composition API "pura" fazendo esse trabalho.

## Composables — diversidade de hooks do Vue

Vue não tem hooks no sentido do React (funções que só podem rodar dentro de function components) nem services injetáveis como Angular — tem **composables**: funções normais que usam as primitivas de reatividade (`ref`, `reactive`, `computed`, `watch`...) e podem ser chamadas de qualquer `<script setup>`. Cada composable abaixo foi escolhido pra mostrar uma primitiva diferente presa a uma necessidade real da tela, não como exemplo didático solto:

| Arquivo | Primitiva(s) | Por quê / onde é usado |
|---|---|---|
| [`useAuth.ts`](./src/composables/useAuth.ts) | `provide`/`inject`, `onMounted`/`onUnmounted` | Sessão global. `provideAuth()` roda **uma vez** em `App.vue` e assina `onAuthStateChange` uma única vez; qualquer componente pega a sessão via `inject` (`useAuth()`) sem re-assinar o listener. |
| [`LoginView.vue`](./src/views/LoginView.vue) | `computed`, `setInterval`/`onUnmounted` | Contagem regressiva do bloqueio temporário — `lockedForSeconds` decrementa a cada segundo e `lockedMinutesLabel` (computed) formata `MM:SS`; o timer é limpo em `onUnmounted` pra não vazar entre navegações. |
| [`usePortfolio.ts`](./src/composables/usePortfolio.ts) | `ref`, `computed` | Busca pública por username; `isOwnPortfolio` é `computed` a partir do `user_id` do portfólio carregado vs. o usuário logado (injetado de `useAuth`), pra decidir se mostra o botão "Editar". |
| [`usePortfolioForm.ts`](./src/composables/usePortfolioForm.ts) | `reactive` | O formulário inteiro é um `reactive()` (lido/gravado como unidade) enviado de uma vez pra `portfolio-save`. |
| [`TagInput.vue`](./src/components/ui/TagInput.vue) | `defineModel<string[]>`, evento de teclado | Editor de habilidades/tecnologias: Enter adiciona a tag digitada, Backspace com o campo vazio remove a última. Existia uma versão anterior baseada em texto livre separado por vírgula (uma `computed` com `get`/`set` fazendo o parse) que **quebrava a digitação**: como o `get` reconstruía o texto a partir do array já filtrado, uma vírgula ou espaço recém-digitado no fim era apagado a cada tecla, fazendo o cursor saltar. `TagInput` resolve isso comitando uma tag por vez em vez de reparsear uma string a cada keystroke. |
| [`useOrdenableList.ts`](./src/composables/useOrdenableList.ts) | composable genérico reutilizável | Mover item ↑/↓ e renumerar `ordem` — mesma regra usada por `ProjetosEditor` e `ExperienciasEditor`, extraída uma vez em vez de duplicada. |
| [`useImageUpload.ts`](./src/composables/useImageUpload.ts) | `watch` (dependência **explícita**) | Ao trocar a foto de perfil, o callback precisa do *path anterior* (pra apagar o arquivo velho do Storage) — isso vem naturalmente do parâmetro de `watch(selectedFile, (file) => ...)`. Contraste direto com `useDraft` abaixo. |
| [`useDraft.ts`](./src/composables/useDraft.ts) | `watchEffect` (dependências **implícitas**) | Autosave do formulário de edição em `localStorage`. Aqui não importa *qual* campo mudou, só que *algo* mudou — é o caso de uso onde `watchEffect` (rastreamento automático) é mais direto que `watch` (que exigiria listar cada campo). |
| [`useConfirmDialog.ts`](./src/composables/useConfirmDialog.ts) + [`ModalTeleport.vue`](./src/components/ui/ModalTeleport.vue) | `Teleport` | Diálogo de confirmação ("Remover este projeto?"). Os cards de edição usam `overflow: hidden` pra recortar preview de imagem — um modal renderizado *dentro* deles ficaria cortado, então `Teleport to="body"` tira o modal desse fluxo DOM mantendo a reatividade do componente que o abriu. |
| [`ImageUploader.vue`](./src/components/portfolio/ImageUploader.vue) | template ref + `defineExpose` | `useTemplateRef` no `<input type="file">` escondido, pra disparar o seletor de arquivo a partir de um botão estilizado (`fileInput.value?.click()`). `defineExpose({ reset })` deixa o formulário pai limpar o uploader após salvar, sem precisar de mais um par prop/emit pra um estado puramente imperativo. |
| [`ProjetoCard.vue`](./src/components/portfolio/ProjetoCard.vue), [`ExperienciaCard.vue`](./src/components/portfolio/ExperienciaCard.vue), [`SkillsEditor.vue`](./src/components/portfolio/SkillsEditor.vue) | `defineModel()` | Two-way binding de cada linha editável de volta pro array no componente pai — `defineModel()` (Vue 3.4+) substitui o par manual `props.modelValue` + `emit('update:modelValue')`. |
| [`ContatoEditor.vue`](./src/components/portfolio/ContatoEditor.vue) | **`computed` writable** + `defineModel` nomeado (`'email'`, `'links'`) | LinkedIn e GitHub têm campo próprio na UI, mas continuam sendo um `LinkItem` normal (nome fixo) dentro do mesmo array `links` — sem coluna dedicada no banco. O computed com `get`/`set` faz essa ponte: ler procura o item pelo nome, escrever cria/atualiza/remove o item conforme o campo fica vazio ou não. |
| Guarda de rota em [`EditPortfolioView.vue`](./src/views/EditPortfolioView.vue) | `nextTick()` | Quando o `portfolio-save` rejeita por username inválido/duplicado, o código espera `nextTick()` antes de focar e rolar até o campo — garante que o DOM já reflete a mensagem de erro (que muda o layout) antes de calcular a posição do scroll. |

## Backend (Supabase)

### Schema

Uma tabela `portfolios` (1:1 com `auth.users` via `user_id unique`) e quatro tabelas filhas (`projetos`, `experiencias`, `formacoes_academicas`, `links`) com `ON DELETE CASCADE` e `unique(portfolio_id, ordem)`. Essa constraint é **`deferrable initially deferred`**: sem isso, uma reordenação que grava várias linhas em sequência poderia violar a unicidade num estado intermediário. Na prática, a escrita real das listas acontece via delete-and-reinsert dentro da edge function `portfolio-save` (não via updates sequenciais do client), então a constraint deferrable é uma rede de segurança, não o mecanismo principal.

A coluna de foto guarda `foto_url` **e** `foto_path` — o `path` é necessário pra apagar/substituir o arquivo antigo no Storage do Supabase (o Cloudinary do backend antigo não precisava disso porque tinha API própria de gestão de assets). Não existe mais imagem de fundo/banner: a primeira versão tinha isso, mas o layout com avatar sobrepondo o banner (`margin-bottom` negativo) fazia o nome do usuário visualmente cortar o banner em nomes mais longos — em vez de ajustar CSS pra um recurso de valor duvidoso, a funcionalidade foi removida (colunas `background_url`/`background_path` derrubadas em `20250101000400_drop_background.sql`) e o cabeçalho do portfólio foi redesenhado sem banner.

Ver [`supabase/migrations/20250101000000_init_schema.sql`](./supabase/migrations/20250101000000_init_schema.sql).

### RLS (Row Level Security)

Leitura pública (`using (true)`) nas 4 tabelas — qualquer visitante pode ver qualquer portfólio, é o comportamento desejado (portfólios são públicos por natureza). Escrita restrita ao dono: `auth.uid() = user_id` em `portfolios`, e nas tabelas filhas via `exists (select 1 from portfolios where ... and user_id = auth.uid())`.

### Storage

Bucket `portfolios`, leitura pública, escrita restrita por prefixo de path: cada usuário só pode gravar/apagar dentro de `{auth.uid()}/...` (`supabase/migrations/20250101000100_storage_policies.sql`). O upload acontece direto do client pro Storage (`useImageUpload.ts`) — não passa por edge function, porque RLS por path-prefix já resolve a autorização sem precisar de lógica de servidor.

### Auth

Supabase Auth nativo (`signUp`, `signInWithPassword` via a function `login`, `signInWithOAuth('google')`, `resetPasswordForEmail`, `updateUser`) — substitui o JWT customizado e os três provedores de e-mail (JavaMail/Brevo/Make) do backend Java antigo. O fluxo de recovery-link (clicar no e-mail e cair em `/reset-password` já autenticado) e o fluxo de OAuth (voltar do Google já autenticado) são tratados automaticamente pelo `supabase-js` via `detectSessionInUrl: true` (padrão).

**Login com Google**: habilitado via config de Auth do projeto (`external_google_enabled`, `external_google_client_id`, `external_google_secret` — configurados fora do repo, via dashboard/Management API, nunca commitados). O Client ID/Secret do Google precisa ter `https://<projeto>.supabase.co/auth/v1/callback` na lista de *Authorized redirect URIs* no Google Cloud Console.

**E-mails via SMTP customizado**: o mailer padrão do Supabase tem um limite baixo de envios/hora (pensado pra evitar abuso da infra compartilhada deles) e pouca garantia de deliverability. Configuramos um provedor de SMTP próprio (ex.: Resend) nas configs de Auth (`smtp_host`, `smtp_user`, `smtp_pass`, etc.) — também fora do repo.

### Por que só 3 edge functions

O design inicial cogitou 4 (`portfolio-save`, `portfolio-get`, `portfolios-list`, `ping`), mas `portfolio-get` e `portfolios-list` foram descartadas (e `ping` foi removida depois — ver "Auto-ping"): uma leitura pública com

```ts
supabase.from('portfolios').select('*, projetos(*), experiencias(*), formacoes_academicas(*), links(*)').eq('username', username)
```

já resolve o join em 1 round-trip sob RLS, sem nenhuma lógica de negócio — criar uma function só pra isso seria um hop de rede a mais sem ganho nenhum, o oposto de "backend enxuto". Ficaram as que genuinamente precisam de servidor:

- **`portfolio-save`** (autenticada): identifica o chamador via `supabase.auth.getUser(jwt)`, valida username (formato + lista de rotas reservadas do Vue Router, que o banco não conhece) e unicidade, faz upsert do portfólio e substitui (delete + reinsert) `projetos`/`experiencias`/`formacoes_academicas`/`links`. Usa um client Supabase autenticado com o **JWT do chamador**, não a service-role key — a RLS continua sendo a linha de defesa real; a function só adiciona validação que a RLS não expressa.
- **`login`** (pública, `--no-verify-jwt`): ver seção "Bloqueio de login" abaixo.
`login` precisa do deploy com `--no-verify-jwt` porque é chamada por quem **ainda não tem sessão** — sem essa flag, o gateway do Supabase rejeita a requisição por falta de um JWT válido antes mesmo dela chegar no código da function.

### Bloqueio de login por tentativas erradas

O Supabase Auth não tem "N tentativas erradas → bloqueia por X minutos" nativo — só rate limit genérico de requisições por hora (`rate_limit_email_sent` etc., configurável em Authentication → Rate Limits ou via Management API). Pra dar essa proteção por conta (e mostrar ao usuário quantas tentativas restam / quanto tempo falta), o login passa pela edge function [`login`](./supabase/functions/login/index.ts), apoiada na tabela `public.login_attempts` (sem policies de RLS — só a function, com a service-role key, toca nela; não existe usuário autenticado nesse ponto do fluxo):

- **5 tentativas erradas** → bloqueio de **15 minutos** (`locked_until` na tabela).
- Se a última tentativa foi há mais de **15 minutos**, o contador de erros reseta sozinho antes de processar a nova tentativa (é o "tempo pra resetar a contagem" que a UI menciona).
- A senha em si continua sendo validada pelo Supabase Auth (`auth.signInWithPassword`, com a anon key) — a function só decide *se* deixa tentar, nunca reimplementa verificação de senha.
- Em caso de sucesso, a function devolve `access_token`/`refresh_token` e o frontend aplica a sessão via `supabase.auth.setSession(...)` (`useAuth.ts`).
- E-mail não confirmado (`authError.code === 'email_not_confirmed'`) é tratado à parte e **não conta como tentativa errada** — é um estado diferente de "senha errada" e penalizar isso seria injusto. A function devolve `error: 'email_not_confirmed'` e o `LoginView.vue` oferece "Reenviar e-mail de confirmação" (`supabase.auth.resend`) em vez da mensagem genérica de senha incorreta.

### Confirmação de e-mail desativada de propósito

`mailer_autoconfirm: true` — contas ficam confirmadas e utilizáveis imediatamente no cadastro, sem precisar clicar em link de e-mail nenhum. Isso não é uma configuração provisória por preguiça: **todo cadastro por senha ficava com `email_confirmed_at` nulo pra sempre** (SMTP não entregava o e-mail de confirmação de forma confiável — ver histórico de troubleshooting nesta seção logo abaixo), e o Supabase recusa login de conta não confirmada. Como o objetivo aqui é "qualquer um consegue testar o app rapidamente, sem depender de infraestrutura de e-mail terceirizada funcionar 100% do tempo", desligar a exigência de confirmação é a escolha certa pra esse produto — troca-off consciente: alguém pode cadastrar um e-mail que não é dele (não recebe nada, só não consegue usar "esqueci a senha" depois), mas não há dado sensível em jogo que justifique a fricção extra.

## Ícones de tecnologia e de link

`src/lib/icons.ts` centraliza os dois mapeamentos:

- **Tecnologias/habilidades** (`skillIconUrl`): [skillicons.dev](https://skillicons.dev), a mesma API pública usada no PortfolioMaker antigo (Angular) — `https://skillicons.dev/icons?i=<slug>`, sem chave. `SKILL_SLUGS` é a lista de slugs conhecidos (portada de `languages.ts` do projeto Angular), usada tanto pra decidir se um ícone existe (`isKnownSkill`) quanto como sugestões de autocomplete (`<datalist>`) no `TagInput`.
- **Links** (`linkIconUrl`): também via skillicons.dev, com `theme=light` (parâmetro nativo da API) pra inverter ícones que são pretos por padrão — github, x/twitter, tiktok — pra branco, legível no fundo escuro do app. A primeira versão usava [Simple Icons](https://simpleicons.org) (`cdn.simpleicons.org`), mas o slug `linkedin` retorna 404 lá (a LinkedIn pediu a remoção do próprio ícone da biblioteca por questão de marca) — unificar tudo em skillicons.dev resolveu isso e ainda tirou uma dependência de uma segunda API externa.

Tags/links sem correspondência conhecida simplesmente não ganham ícone (só o texto), tanto na edição quanto na exibição pública — nunca é um erro, é texto livre por natureza.

## Formulário de contato (EmailJS)

O botão "Entre em contato" da página pública ([`ContactSection.vue`](./src/components/portfolio/ContactSection.vue)) resolve dois casos de uso que o app antigo não tinha:

1. **Copiar e-mail/links** — cartões com botão de copiar (`navigator.clipboard`), pra quem só quer o contato direto sem abrir um cliente de e-mail.
2. **Mandar mensagem sem expor o e-mail publicamente** — formulário (nome, e-mail, mensagem) enviado via [EmailJS](https://www.emailjs.com) (`src/lib/emailjs.ts`), que despacha o e-mail **direto do navegador do visitante**, sem backend próprio.

O destinatário (`to_email`) é dinâmico — vai o `emailPublico` do portfólio sendo visto, não um endereço fixo — porque o template do EmailJS foi montado com um campo `{{to_email}}` de propósito (isso depende de como o template é configurado no painel; nem todo template permite destinatário dinâmico). `reply_to` é setado com o e-mail do visitante, então o dono consegue responder normalmente. Os nomes dos campos enviados (`title`, `name`, `time`, `message`, `to_email`, `email`) precisam bater exatamente com as variáveis usadas dentro do template — são específicos do template configurado, não um contrato fixo do EmailJS. Sem as variáveis `VITE_EMAILJS_*` configuradas, o formulário aparece mas mostra "não configurado" em vez de quebrar (`isContactFormConfigured`).

## Auto-ping

Projetos gratuitos do Supabase pausam após ~7 dias de inatividade. A estratégia, em [`.github/workflows/keep-alive.yml`](./.github/workflows/keep-alive.yml):

- `cron: '17 12 */2 * *'` — a cada 2 dias. Bem abaixo da janela de 7 dias (margem para um run perdido) e longe de ser um ping diário/horário desnecessário. O minuto `17` evita o pico do minuto `0`, quando o GitHub atrasa (ou descarta) runs agendados.
- `workflow_dispatch` habilitado pra disparo manual/teste.
- O job faz um `SELECT` leve no Postgres via PostgREST (`/rest/v1/portfolios?select=id&limit=1`, chave publishable no header `apikey`, com retry) **e também commita um `last-ping.txt`** a cada execução.

Por que consulta no banco e não uma edge function: a versão anterior chamava uma function `ping` que só devolvia JSON, sem tocar no Postgres. O Supabase mede inatividade pelo uso do projeto/banco, então uma requisição que nunca chega no banco não é garantia de manter o projeto ativo. A leitura em `portfolios` já é pública por RLS, então não precisa de function nem de chave privilegiada.

Esse commit existe por causa de uma pegadinha real do GitHub Actions: **workflows agendados são desabilitados automaticamente depois de 60 dias sem nenhum commit no repositório** (não 60 dias sem o workflow rodar — sem atividade no repo mesmo). Um repositório de portfólio pessoal facilmente fica meses sem push depois de "pronto", o que silenciosamente desligaria o auto-ping e deixaria o Supabase pausar de novo. Commitar um timestamp a cada execução do próprio workflow conta como atividade no repo e fecha esse loop sem depender de lembrar de mexer no código manualmente.

## Fluxo de salvamento

`EditPortfolioView.vue` mantém **um único formulário** (`usePortfolioForm`) cobrindo identidade, skills, foto, links, projetos, formação acadêmica e experiências, com **um botão salvar** (desabilitado quando não há nada para salvar — mesmo `isDirty` usado pelo botão "Cancelar alterações") que chama `portfolio-save` uma vez com o payload inteiro — espelhando a semântica de upsert único que o backend antigo também tinha (`POST /portfolios/save` recebia o documento completo). Evita bugs de salvamento parcial que uma tela dividida em sub-rotas por seção introduziria.

## Testes automatizados de autenticação

[`scripts/test-auth.mjs`](./scripts/test-auth.mjs) — script Node sem dependências extras (só `fetch` nativo) que bate direto nas APIs reais do Supabase (não mocks) pra provar que o fluxo inteiro funciona: cadastro → confirmação automática → login certo → login errado (desconta tentativa) → 5º erro bloqueia → login certo continua bloqueado enquanto o timer não zera → pedido de recuperação de senha é aceito. No fim, apaga o usuário de teste e o registro de tentativas que criou.

Usa a Admin API (`/auth/v1/admin/users`, precisa da `service_role` key) só pra inspecionar/limpar a conta de teste — a validação de login em si passa pelas mesmas rotas públicas que o app usa (`/auth/v1/signup`, a edge function `login`, `/auth/v1/recover`).

```bash
SUPABASE_URL=https://SEU-PROJETO.supabase.co \
SUPABASE_ANON_KEY=... \
SUPABASE_SERVICE_ROLE_KEY=... \
npm run test:auth
```

(ou coloque as três variáveis num `.env.test` na raiz — já está no `.gitignore`, nunca deve ser commitado por causa da `service_role` key).

A conta de teste usa `@resend.dev` (domínio de sandbox do Resend, nosso provedor de SMTP), não `@example.com`. Isso não é cosmético: o Resend **recusa** enviar pra domínios reservados tipo `example.com`/`test.com` (`550 "Invalid to field..."`), e o Supabase só tenta mandar e-mail de verdade quando a conta existe de fato — pra e-mails inexistentes o `/recover` finge sucesso (200) sem tocar no SMTP, pra não vazar quais e-mails têm conta. Ou seja: testar com um e-mail fake faz o teste de recuperação de senha "passar" sem provar nada — foi exatamente isso que aconteceu numa primeira versão desse script durante o debug do bug relatado (login não funcionava, e-mail de recuperação não chegava): o teste com `@example.com` mascarava o problema real em vez de expor.

## Download em PDF/Word

O botão "Baixar" ([`DownloadMenu.vue`](./src/components/portfolio/DownloadMenu.vue)) substitui a abordagem anterior (`window.print()`, que só abre o diálogo de impressão do navegador — o usuário ainda precisava escolher "Salvar como PDF" manualmente). Agora os dois formatos são gerados de verdade a partir dos **dados do portfólio**, não de uma captura da tela:

- **PDF** ([`exportPortfolioPdf`](./src/lib/exportPortfolio.ts)): usa [jsPDF](https://github.com/parallax/jsPDF) desenhando texto diretamente (`doc.text`), não `html2canvas` (captura de tela como imagem) — o resultado é texto selecionável, arquivo pequeno, e sempre em fundo claro/legível independente do tema escuro do site. `jsPDF` é importado dinamicamente (`await import('jspdf')`) dentro da função, não no topo do arquivo: é uma lib pesada usada só nesse botão, então fica num chunk separado carregado sob demanda — isso também contornou um bug real de falta de memória do bundler (Rolldown, usado pelo Vite 8) ao tentar processar o pacote junto com o resto do app num import estático.
- **Word** ([`exportPortfolioWord`](./src/lib/exportPortfolio.ts)): sem biblioteca nenhuma — gera uma string HTML com a declaração de namespace `xmlns:w="urn:schemas-microsoft-com:office:word"` e baixa como Blob com MIME `application/msword` e extensão `.doc`. É o truque padrão pra produzir um arquivo que o Word abre normalmente com formatação básica, sem precisar de uma lib de geração de `.docx` real (que seria bem mais pesada pro ganho).
