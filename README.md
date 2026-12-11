# PortfolioMaker · Vue + Supabase

O **PortfolioMaker** é uma aplicação web para criação, gerenciamento e publicação de portfólios profissionais. O frontend é desenvolvido com **Vue 3** e o backend utiliza **Supabase**, aproveitando **Postgres, Auth, Storage e Edge Functions**, sem a necessidade de um servidor próprio.

Veja em produção em: [https://portfolio-maker.netlify.app/](https://portfolio-maker.netlify.app/)

> Documentação técnica sobre estrutura do código, composables do Vue, schema do banco, Edge Functions e auto-ping: veja **[ARCHITECTURE.md](./ARCHITECTURE.md)**.

## Casos de uso

* **Visualizar portfólios públicos** — navegar pela galeria e acessar portfólios através do username.
* **Consultar perfil profissional** — visualizar informações pessoais, skills, links, experiências profissionais e projetos.
* **Baixar o portfólio** — botão "Baixar" na página pública gera um arquivo de verdade em PDF ou Word, pronto pra anexar num currículo.
* **Criar e gerenciar conta** — cadastro, login (com e-mail/senha ou com Google) e recuperação de senha utilizando o Supabase Auth.
* **Proteção contra força bruta no login** — depois de tentativas erradas seguidas, a conta é bloqueada temporariamente; a tela mostra quantas tentativas restam e, se bloqueada, quanto tempo falta.
* **Criar e editar portfólio** — cadastrar nome, descrição, localização e foto de perfil.
* **Ícones automáticos** — habilidades, tecnologias dos projetos e links reconhecidos (java, vue, postgres, linkedin, github...) ganham ícone sozinhos.
* **Entrar em contato** — visitantes podem copiar seu e-mail/links ou mandar uma mensagem direto pra sua caixa de entrada, sem expor seu e-mail publicamente num formulário de terceiros.
* **Gerenciar informações profissionais** — adicionar e reordenar skills, links, formação acadêmica, experiências profissionais e projetos.
* **Publicar portfólio personalizado** — cada usuário possui um único portfólio identificado por um `username` exclusivo, utilizado na URL pública.

## Rodando localmente

### Pré-requisitos

* Node 20+
* Uma conta e um projeto no [Supabase](https://supabase.com)
* [Supabase CLI](https://supabase.com/docs/guides/cli) instalada (`npm install -g supabase`) — necessária para aplicar as migrations e publicar as Edge Functions.

### 1. Variáveis de ambiente

Copie `.env.example` para `.env.local`:

```bash
cp .env.example .env.local
```

Preencha as credenciais do seu projeto Supabase:

```env
VITE_SUPABASE_URL=https://SEU-PROJETO.supabase.co
VITE_SUPABASE_PUBLISHABLE_KEY=sb_publishable_xxxxxxxxxxxxxxxxxxxxxxxx
```

### 2. Banco de dados e Storage

Com a Supabase CLI logada e o projeto linkado:

```bash
supabase link --project-ref SEU-PROJETO-REF
supabase db push
```

Isso configura:

* Tabelas `portfolios`, `projetos`, `experiencias`, `formacoes_academicas` e `links`;
* Políticas de segurança utilizando **Row Level Security (RLS)**;
* Bucket de Storage `portfolios`;
* Policies para gerenciamento dos arquivos.

As configurações ficam em `supabase/migrations/`.

### 3. Edge Functions

Publique as Edge Functions (`login` precisa de `--no-verify-jwt`, porque é chamada sem o usuário estar autenticado):

```bash
supabase functions deploy portfolio-save
supabase functions deploy login --no-verify-jwt
```

### 4. Login com Google (opcional)

1. No [Google Cloud Console](https://console.cloud.google.com/apis/credentials), crie (ou reutilize) um OAuth Client ID do tipo "Web application" e adicione, em **Authorized redirect URIs**:
   ```text
   https://SEU-PROJETO.supabase.co/auth/v1/callback
   ```
2. No dashboard do Supabase: **Authentication → Providers → Google** → cole o Client ID e o Client Secret, e habilite.

### 5. E-mails via SMTP customizado (opcional, recomendado)

O mailer padrão do Supabase é limitado (poucos e-mails por hora, sem garantia de entrega). Para produção, configure um provedor de SMTP próprio (ex.: [Resend](https://resend.com)) em **Authentication → Emails → SMTP Settings**: host, porta, usuário e senha (API key) do provedor, e um remetente verificado no seu domínio.

### 6. Formulário de contato (opcional)

O botão "Entre em contato" da página pública manda a mensagem direto pro e-mail do dono do portfólio via [EmailJS](https://www.emailjs.com) — sem backend próprio pra isso, tudo do navegador do visitante.

1. Crie uma conta gratuita em emailjs.com.
2. **Email Services** → adicione seu provedor (Gmail, Outlook, SMTP próprio...).
3. **Email Templates** → crie um template com as variáveis `{{from_name}}`, `{{from_email}}`, `{{message}}`, `{{portfolio_owner}}`, `{{portfolio_username}}` (o destinatário fica fixo na config do serviço/template — é assim que o EmailJS evita abuso).
4. **Account → General** → copie a Public Key.
5. Preencha em `.env.local`:
   ```
   VITE_EMAILJS_SERVICE_ID=service_xxxxxxx
   VITE_EMAILJS_TEMPLATE_ID=template_xxxxxxx
   VITE_EMAILJS_PUBLIC_KEY=xxxxxxxxxxxxxxxx
   ```

Sem essas variáveis, o formulário aparece na página mas mostra "não configurado" em vez de quebrar.

### 7. Frontend

Instale as dependências e inicie o ambiente de desenvolvimento:

```bash
npm install
npm run dev
```

A aplicação estará disponível em:

```text
http://localhost:5173
```

### 8. Auto-ping (opcional)

O workflow `.github/workflows/keep-alive.yml` pode ser utilizado para evitar que o projeto Supabase gratuito seja pausado por inatividade.

Ele faz uma leitura leve no banco a cada 2 dias. Configure dois secrets no repositório do GitHub:

**Settings → Secrets and variables → Actions → New repository secret**

| Nome | Valor |
| --- | --- |
| `SUPABASE_URL` | `https://SEU-PROJETO.supabase.co` |
| `SUPABASE_PUBLISHABLE_KEY` (ou `SUPABASE_ANON_KEY`) | a mesma chave de `VITE_SUPABASE_PUBLISHABLE_KEY`, ou a anon key legada |

Depois, em **Actions → Keep Supabase alive**, clique em **Run workflow** uma vez para confirmar que está funcionando (o `last-ping.txt` deve ser atualizado). Se o GitHub tiver desativado o agendamento por inatividade, clique em **Enable workflow** antes.

A justificativa e os detalhes dessa estratégia estão documentados em [ARCHITECTURE.md](./ARCHITECTURE.md#auto-ping).

## Testes automatizados

```bash
SUPABASE_URL=https://SEU-PROJETO.supabase.co \
SUPABASE_ANON_KEY=... \
SUPABASE_SERVICE_ROLE_KEY=... \
npm run test:auth
```

Bate direto nas APIs reais do Supabase (nada mockado) e prova o fluxo inteiro de autenticação: cadastro, login certo, login errado descontando tentativa, bloqueio no 5º erro, bloqueio mantido mesmo com a senha certa, e recuperação de senha. Detalhes em [ARCHITECTURE.md](./ARCHITECTURE.md#testes-automatizados-de-autenticação).

## Build de produção

Para gerar o build de produção:

```bash
npm run build
```

## Deploy (Netlify)

O repositório já tem [`netlify.toml`](./netlify.toml) configurado (build command, publish dir `dist`, e o rewrite `/* → /index.html` necessário porque o app usa `vue-router` em modo history — sem isso, recarregar a página em qualquer rota que não seja `/`, tipo `/seu-username` ou `/edit`, retorna 404 do Netlify).

1. No Netlify, **Add new site → Import an existing project** e aponta pro repositório.
2. **Site settings → Environment variables** → adicione as mesmas variáveis do `.env.local`: `VITE_SUPABASE_URL`, `VITE_SUPABASE_PUBLISHABLE_KEY` e, se for usar o formulário de contato, as três `VITE_EMAILJS_*`. Elas não vêm do repositório (só o `.env.example`, sem valores reais, é commitado).
3. Depois do primeiro deploy, com a URL definitiva em mãos (o domínio `*.netlify.app` ou seu domínio próprio), atualize no **Supabase**: Authentication → URL Configuration → `Site URL` (hoje aponta pra `http://localhost:3000`, usado como base pros links de recuperação de senha e pelo login com Google) e adicione a mesma URL em `Additional Redirect URLs`. Sem isso, o e-mail de "esqueci minha senha" e o retorno do login com Google continuam levando pro localhost.

## Arquitetura

Para conhecer a estrutura de pastas, organização dos composables, modelo de dados, políticas de segurança, Edge Functions e estratégia de auto-ping, consulte **[ARCHITECTURE.md](./ARCHITECTURE.md)**.
