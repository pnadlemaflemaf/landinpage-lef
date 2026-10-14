# Site do LEMAF

Landing page do LEMAF (Laboratório de Estudos e Projetos em Manejo
Florestal — DCF/UFLA): página única em HTML/CSS puro (sem framework,
sem build), com link para o dashboard de indicadores do setor florestal.

**Dashboard:** https://pnadlemaf.shinyapps.io/indicadores-florestal-mg/
(código-fonte em https://github.com/pnadlemaflemaf/dashboard-setor-florestal)

---

## Estrutura

```
.
├── index.html   ← todo o conteúdo e a estrutura da página
└── styles.css   ← todo o visual (cores, fontes, espaçamento) — editar aqui para mudar a aparência
```

Por quê separado em dois arquivos? Para quem for editar só o **texto**
(trocar uma notícia, atualizar um nome na equipe) não precisar nem olhar
para CSS — é só mexer no `index.html`. Quem for mexer no **visual** (cores,
fontes, espaçamentos) edita só o `styles.css`.

---

## Onde colocar fotos (logo e equipe)

Procure por `SUBSTITUIR` dentro do `index.html` — são dois pontos marcados:

1. **Logo do laboratório**, no cabeçalho.
2. **Fotos da equipe**, na seção "Equipe".

Em cada um, troque o bloco `<div class="...-placeholder">...</div>` por
uma tag de imagem, por exemplo:
```html
<img src="fotos/logo-lemaf.png" alt="Logo LEMAF">
```
(Lembre de colocar os arquivos de imagem numa pasta, ex. `fotos/`, dentro
deste mesmo repositório.)

---

## Conteúdo ainda por preencher

Vários textos estão marcados com `[colchetes]` como lembrete de que são
placeholders — projetos, notícias, nomes da equipe, números de
estatísticas. Procure por `[` no `index.html` para achar todos.

---

## Como publicar (deploy) — Netlify, gratuito, sem linha de comando

1. Acesse https://app.netlify.com e crie uma conta (pode ser com o GitHub
   do laboratório).
2. Na tela inicial, arraste a pasta deste projeto (com `index.html` e
   `styles.css` dentro) para a área de upload ("Drag and drop your site
   output folder here").
3. Em segundos, o Netlify gera um link público (algo como
   `nome-aleatorio.netlify.app`).
4. Para deixar o nome mais bonito: **Site settings > Change site name**, e
   escolha algo como `lemaf-ufla` (vira `lemaf-ufla.netlify.app`).

**Para atualizar depois** (nova notícia, foto nova): edite os arquivos
localmente e arraste a pasta de novo na mesma tela do Netlify — ele
substitui a versão publicada, mantendo o mesmo link.

### Alternativa: conectar ao GitHub (deploy automático)

Se preferir que qualquer `git push` neste repositório publique sozinho
(sem precisar arrastar a pasta manualmente), no Netlify: **Add new site >
Import an existing project > GitHub**, autorize o acesso e escolha este
repositório. A partir daí, toda atualização enviada ao GitHub é publicada
automaticamente.

---

## Dúvidas / contato

Criado originalmente por Ana Carolina Cesar Ambrizi (TCC — BICT/UFLA), como
parte do projeto do dashboard de indicadores do setor florestal.
