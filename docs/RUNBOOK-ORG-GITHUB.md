# Runbook — criar a organização no GitHub

Passo a passo para tirar o código da conta pessoal do Felipe e colocá-lo sob
a **AULUS A NETO SOLUÇÕES EM SAÚDE LTDA** (CNPJ 64.120.480/0001-07).

O objetivo não é estético. É que o ativo principal da empresa — o código —
esteja registrado no lugar certo antes de alguém perguntar de quem ele é.
O contrato social declara enquadramento como startup pela **LC 182/2021**,
que é a lei escrita para receber investimento; código em conta pessoal de
sócio é apontamento clássico de due diligence.

A ordem importa: **segurança antes de conteúdo, conteúdo antes de mudança.**

---

## Fase 0 — Decidir o nome (5 min)

O namespace do GitHub é compartilhado entre usuários e organizações: se
existe `github.com/nome` como pessoa, não existe como org.

- `aulus` — **ocupado** (usuário id 2347069), verificado em 06/08/2026
- `aulusneto` — não apareceu na busca de usuários; confirmar no formulário

Ordem de preferência sugerida:

1. `aulusneto` — casa com o nome fantasia registrado e com o `@aulusneto` do Instagram
2. `aulus-neto`
3. `aulusneto-tech`

Evitar nome com ponto ou maiúscula: aparece em URL de clone, em script de CI
e em caminho de import.

> **Não** use o nome da razão social completa. `aulus-a-neto-solucoes-em-saude`
> é o nome jurídico, não a marca — e vira ruído em toda linha de comando.

---

## Fase 1 — Criar a organização (10 min)

1. Acesse **https://github.com/account/organizations/new**
   (ou: foto do perfil → *Your organizations* → *New organization*)

2. **Plano.** Comece no **Free**. Ele já dá repositório privado ilimitado.
   A limitação que vai incomodar está anotada na Fase 4 — decida lá, com o
   problema na frente, não agora.

3. Preencha:
   - *Organization account name*: o nome da Fase 0
   - *Contact email*: **use um e-mail da empresa**, não o pessoal. Se ainda
     não existe, use o atual e troque na Fase 6 — mas não esqueça de trocar.
   - *This organization belongs to*: **A business or institution**

   Esse último campo não é burocracia de formulário: é a declaração de que
   a titularidade é da pessoa jurídica. É exatamente o ponto que a due
   diligence checa.

4. Convidar membros: **pule**. Você é o único sócio-administrador.

5. Pesquisa de boas-vindas: pule.

---

## Fase 2 — Trancar a segurança ANTES de subir qualquer código (30–60 min)

Esta fase vem antes de mover repo de propósito. Mover primeiro e trancar
depois significa que a janela em que o código está exposto é justamente a
janela em que ninguém está olhando.

### 2.1 — Exigir 2FA na organização

`Settings` → `Authentication security` → **Require two-factor authentication
for everyone in the organization**

Antes de ligar, confirme que a sua própria conta já tem 2FA — quem não tem é
**removido da org automaticamente** quando a exigência entra. Sendo você o
único membro, o risco é você se expulsar da própria empresa.

Prefira **app autenticador ou passkey**, não SMS. SMS cai em SIM swap, e no
Brasil isso não é hipótese remota.

### 2.2 — Rotacionar os segredos que já vazaram

O `CLAUDE.md` do `app_terapia` já lista três pendências. Este é o momento:
você vai reemitir acesso de qualquer forma.

- [ ] **PAT do GitHub** — foi exposto em texto plano. Revogue em
      `Settings` → `Developer settings` → `Personal access tokens`.
      Ao criar o novo, use **fine-grained token**, com escopo só nos repos
      que ele precisa e **com data de expiração**. Token sem validade é
      token que vaza e ninguém percebe.

- [ ] **`VIDAAS_CLIENT_SECRET`** — está commitado em texto plano em
      `aulus-hub/.github/workflows/deploy.yml:139-141`.
      **A ordem aqui é obrigatória: rotacione PRIMEIRO, remova depois.**
      Tirar do YAML não adianta nada — o valor continua no histórico do git,
      e histórico de repo privado que um dia vire público, ou que seja
      clonado por qualquer colaborador, entrega o segredo inteiro.

- [ ] **Service accounts antigas do Google Cloud** — revogue as expostas.

- [ ] **Chave "Maps Servidor"** — a string circulou em chat. Urgência baixa
      (ela já está limitada por API), mas entra na mesma passada.

### 2.3 — Guardar segredo em UM lugar só

`Settings` → `Secrets and variables` → `Actions` → **New organization secret**

Segredo que vale para vários repos mora na org, com acesso liberado repo a
repo. O anti-padrão é o mesmo valor colado em três lugares: na hora de
rotacionar, você troca dois e esquece o terceiro — e o terceiro quebra em
produção numa sexta.

### 2.4 — Ligar o que é gratuito e ajuda

`Settings` → `Code security`:

- **Dependabot alerts** e **security updates** — funcionam em repo privado
  no plano Free. Ligue para toda a org (*Enable all*).
- **Secret scanning** e **push protection** — gratuitos em repositório
  **público**. Em repositório privado dependem de plano pago
  (*GitHub Secret Protection*), que para um time de uma pessoa não se paga.
  A alternativa gratuita está na Fase 4.

---

## Fase 3 — A cara pública da organização (30 min)

Isto é o que alguém vê ao abrir `github.com/<org>`. Hoje, quem procura a
Aulus encontra uma conta pessoal com repositórios soltos.

### 3.1 — Perfil da org

`Settings` → `Profile`:

- **Logo** — o ícone dourado do app, 500×500 no mínimo
- **Display name** — `Aulus Neto` (com espaço; é o nome de exibição)
- **Description** — uma linha. Ex.: *Tecnologia e ciência da melhoria
  aplicadas à saúde.* Sem "somos uma startup inovadora".
- **URL** — `https://aulusneto.com`
- **Location** — `Itapema, SC — Brasil` (a sede mudou; o site atual ainda
  diz Florianópolis)
- **Email** — `contato@aulusneto.com`

### 3.2 — README da organização

Crie um repositório **público** chamado exatamente **`.github`** e, dentro
dele, o arquivo **`profile/README.md`**. O conteúdo desse arquivo é
renderizado na página pública da org.

É o detalhe que mais separa "conta de dev" de "empresa" no GitHub, e quase
ninguém no Brasil usa. Conteúdo sugerido: o que a empresa faz, os produtos
com link, e como falar com ela. Curto.

### 3.3 — `SECURITY.md`

No mesmo repo `.github`, um `SECURITY.md` na raiz vale como política padrão
para **todos** os repositórios da org.

Ele diz para onde alguém manda uma falha encontrada — `security@aulusneto.com`
— e em quanto tempo você responde. Para uma empresa que processa dado de
saúde, ter canal de divulgação responsável não é enfeite: é o que separa
"pesquisador te avisa em particular" de "pesquisador publica no Twitter
porque não achou para quem falar".

---

## Fase 4 — O padrão que todo repositório segue (20 min)

### 4.1 — Nome de repositório

Minúsculas, hífen, sem ponto, sem o nome da empresa repetido (a org já diz):

| Hoje | Na org |
|---|---|
| `aulustech-website` | `site` |
| `app_terapia` | `app-terapia` |
| `apresentacoes_aulus` | `apresentacoes` |

O underscore em `app_terapia` é herança; não vale a dor de renomear um repo
em produção agora. Vale para os novos.

### 4.2 — Arquivos que todo repo tem

- `README.md` — o que é, como roda, como faz deploy
- `LICENSE` — **atenção, este é de IP, não de open source.** Código fechado
  não leva licença MIT. Leva um arquivo com:
  `Copyright (c) 2026 AULUS A NETO SOLUÇÕES EM SAÚDE LTDA. Todos os direitos reservados.`
  Repo privado **sem** declaração de titularidade é ambíguo justamente na
  hora em que a titularidade importa.
- `CODEOWNERS` (em `.github/`) — quem revisa o quê
- `.github/pull_request_template.md`
- `CLAUDE.md` — vocês já fazem isso, e é o que faz o padrão sobreviver

### 4.3 — Proteger a `main`

`Settings` → `Rules` → `Rulesets` → *New branch ruleset*, aplicado a `main`:

- bloquear push direto
- exigir pull request
- exigir que os checks passem

**Aqui está a limitação do plano Free:** proteção de branch em repositório
**privado** exige **GitHub Team** (~US$ 4/usuário/mês). Sendo você sozinho,
são ~R$ 25/mês.

Vale a pena? Sim, e não pelo motivo óbvio. Não é para impedir que *você*
empurre na `main` — é que sem ruleset não existe check obrigatório, e sem
check obrigatório o `npm run build` que o `CLAUDE.md` manda rodar antes de
commitar depende de disciplina humana. Disciplina humana falha na sexta-feira
às 19h. Foi assim que as rules do Firestore subiram antes do app na auditoria
de julho, invertendo a ordem do runbook.

Se preferir adiar: mantenha Free e ligue a proteção quando o primeiro
contratado entrar. Não é decisão irreversível.

### 4.4 — Substituto gratuito do secret scanning

Como push protection não cobre repo privado no Free, coloque um
**gitleaks** no CI (GitHub Action gratuita, roda em qualquer plano). Ele
falha o PR quando um segredo entra no diff. Não é tão bom quanto bloquear no
push, mas pega antes do merge — e teria pego o `VIDAAS_CLIENT_SECRET`.

---

## Fase 5 — Criar o novo e mover o que existe (30 min)

### 5.1 — O site novo nasce limpo

Crie **`<org>/site`**, privado, vazio.

Ele **não** é o `aulustech-website` transferido. Motivo medido: aquele repo
tem 100 MB, e **98,7 MB são sete imagens de OG de 12 a 17 MB cada**, todas
dentro do commit inicial. Blob que entrou em commit não sai sem reescrever
histórico — reaproveitar significa que todo `git clone`, inclusive o da
Vercel a cada build, puxa 100 MB para servir 470 KB de HTML. Para sempre.

E não há histórico a perder: o repo tem **um único commit**.

O que se leva para o novo é cópia de arquivo, não herança de histórico:
o texto dos 7 artigos, os logos e o mockup da casca.

### 5.2 — Transferir os antigos

`Settings` → `General` → *Danger Zone* → **Transfer ownership**

O GitHub cria redirecionamento automático da URL antiga — link, clone e
remote continuam funcionando.

**Três armadilhas da transferência**, todas do mesmo tipo (o repo vai, as
integrações não):

1. **GitHub App não segue o repo.** Vercel, e o próprio Claude Code,
   estão instalados na conta pessoal. Depois de transferir, é preciso
   instalar o app **na org** e reautorizar o acesso — senão o deploy
   automático simplesmente para de disparar, e sem erro visível.
2. **Segredo de Actions não vai junto.** Recadastre na org antes de mover.
3. **O `app-terapia` fica por último.** Ele está em produção, com Vercel e
   Firebase amarrados. Mover no meio do redesign do site é empilhar dois
   riscos sem necessidade. Ordem: `site` (novo) → `apresentacoes` →
   `aulustech-website` (arquivado) → `app-terapia`, num dia calmo.

### 5.3 — Arquivar, não apagar

`aulustech-website` vira **archived** (`Settings` → *Archive this repository*).
Ele é a fonte do site que está no ar hoje e o registro do que foi
substituído. Fica em leitura, não aceita push, não some.

---

## Fase 6 — Domínio, e-mail e hospedagem (1–2 h)

### 6.1 — Domínio

- **`aulusneto.com`** — registrar. Cloudflare Registrar cobra o preço de
  custo (~US$ 10/ano) e não faz o pulo de preço na renovação que Registro
  tradicional faz.
- **`aulusneto.com.br`** — registrar também, defensivamente, no
  **registro.br** (~R$ 40/ano). Não é para usar: é para ninguém usar.
- **`aulustech.com.br`** — **manter pago e vivo por 12+ meses**, apontando
  301 para o novo. É o único SEO acumulado que existe (os 7 artigos).
  Domínio que expira leva o ranking junto e não volta.

### 6.2 — E-mail

Google Workspace no domínio novo. Endereços que precisam existir desde o
primeiro dia:

- `contato@aulusneto.com` — público
- `security@aulusneto.com` — o canal do `SECURITY.md`
- `felipe@aulusneto.com` — pessoal na empresa

E corrigir o WhatsApp: o site aponta para DDD **54**; o telefone registrado
no CNPJ é **(48) 99930-8550**.

### 6.3 — Vercel — verificar o plano

**Ponto que costuma passar batido e é contratual:** o plano **Hobby** da
Vercel proíbe uso comercial. Site de empresa, com CNPJ e produto pago, em
conta Hobby está fora dos termos — e o risco não é multa, é a conta ser
suspensa sem aviso, com o site fora do ar.

Confirme em qual plano o `app_terapia` está hoje. Se for Hobby, o caminho é
**Vercel Pro** (US$ 20/mês) com um **Team** conectado à org do GitHub — e
aí o projeto passa a ser da empresa, não da pessoa, que é o mesmo princípio
da Fase 1.

---

## Fase 7 — O que fica para depois (não fazer agora)

- Mover `app-terapia` (Fase 5.2, item 3)
- GitHub Secret Protection (só se o time crescer)
- Teams e permissão por time (só faz sentido com mais de uma pessoa)
- Projects/roadmap público

---

## Ordem de execução, resumida

```
1. Escolher o nome                         Fase 0     5 min
2. Criar a org como "business"             Fase 1    10 min
3. 2FA obrigatório                         Fase 2.1   5 min
4. Rotacionar os 3 segredos vazados        Fase 2.2  30 min   ← o mais importante
5. Perfil + README + SECURITY.md           Fase 3    30 min
6. Criar <org>/site vazio                  Fase 5.1   2 min
7. Domínio e e-mail                        Fase 6     1 h
8. Transferir apresentacoes + arquivar      Fase 5.2  15 min
9. app-terapia, num dia calmo              depois
```

O passo 4 é o único que, se ficar para depois, fica para sempre.
