# Padrão do Portal de Estudos ISTQB

Especificação de como montar guia e simulado de uma certificação neste portal.
**Leia este arquivo inteiro antes de criar ou alterar qualquer guia ou simulado.** O objetivo é que toda certificação nova saia idêntica às três existentes.

Fonte da verdade: `index.html` (mesmo arquivo que `Documents\ISTQB\Portal ISTQB.html`). É um arquivo único, autossuficiente — CSS, JavaScript, questões e imagens em base64 embutidos — que funciona offline e sem build. Não há pipeline externo: **edite o `index.html` diretamente.**

---

## 1. Estrutura do arquivo

Na ordem em que aparecem:

1. `<style>` — tokens de cor em `:root`, sobrescritos em `html[data-theme="dark"]`; CSS do guia; CSS do portal; bloco `@media print` que força tema claro
2. Cabeçalho fixo: marca, "Todas as certificações", abas `.top-tab` (Guia / Simulado), botão de tema à direita
3. `<div class="page active" id="page-home">` — home: hero, cards das certificações, tutorial de inscrição, Qualificação CTAL, chamada do LinkedIn, rodapé
4. Uma `<div class="page" id="page-XXX" data-cert="XXX">` por certificação
5. `<div id="sim-host" hidden>` — **uma única** instância do simulado, movida por JS para a aba ativa (nunca duplicar: os ids se repetiriam)
6. `<script>` — bancos de questões, `CERTS`, motor do simulado, navegação

Regras que não podem ser quebradas:

- Nenhum id duplicado no documento inteiro
- Nada de CDN, fonte externa ou `fetch`: tudo embutido
- Toda cor sai de token (`var(--primary)`, `var(--bg)`, `var(--accent)`…), nunca hex solto — senão o modo escuro quebra
- `[hidden]` precisa de `display: none !important` quando o elemento tem `display` próprio

---

## 2. Página da certificação

```html
<div class="page" id="page-ctfl" data-cert="ctfl">
  <div class="pt-wrap">
    <div class="cert-hero">
      <div class="cert-hero-eyebrow">Nível Fundamental · v4.0</div>
      <h1 class="cert-hero-title">CTFL</h1>
      <p class="cert-hero-sub">Certified Tester Foundation Level</p>
      <div class="cert-hero-stats">
        <span><b>40</b> questões</span><span><b>40</b> pontos</span>
        <span><b>26</b> para aprovar</span><span><b>60</b> minutos</span>
      </div>
    </div>
  </div>
  <div class="pane pane-guia"> … guia … </div>
  <div class="pane pane-sim" hidden></div>
</div>
```

Os números do `cert-hero-stats` vêm da **ficha do exame no site do BSTQB**, nunca de estimativa.

---

## 3. Padrão do guia

Ordem fixa das partes:

1. **Sumário** (`.toc`) — "Como é a prova" e "Glossário" com `toc-num` `★`; capítulos com o número
2. **Como é a prova** — formato, pontuação, distribuição por capítulo, o que mais cai
3. **Glossário de siglas e termos** — "leia primeiro"; siglas em `.acronym-item`, termos em `.glossary-group` (`<details>` por grupo)
4. **Capítulos**, na ordem do syllabus
5. **Fechamento** — plano de estudo / o que revisar na véspera

### Capítulo

```html
<div class="chapter">
  <div class="chapter-header">
    <div class="chapter-num">Capítulo 1 · 8 questões / 8 pontos</div>
    <h2 class="chapter-title">Fundamentos de Teste</h2>
    <p class="chapter-intro">Uma frase sobre o que o capítulo cobre.</p>
  </div>
  <div class="context-box">
    <div class="context-box-title">Antes de começar</div> …
  </div>
  <div class="section">
    <h3 class="section-title">1.1 O que é teste?</h3> …
  </div>
</div>
```

Regras de conteúdo:

1. **Numeração como prefixo**, igual ao syllabus: `1.1 Título` — nunca `Título (1.1)`.
   Bloco que não corresponde a nenhuma seção do syllabus (resumo, mnemônico, quadro comparativo)
   usa `<h3 class="section-title complemento">`, fica sem número e ganha a barra neutra
2. **Ordem do syllabus**, inclusive nas subseções: 3.1.1, 3.1.2, 3.1.3…
3. `chapter-num` traz **questões e pontos** do capítulo na prova. **Não** colocar tempo estimado por capítulo
4. **Sem selos K2/K3/K4** no corpo do guia; o nível K fica nas questões e na ficha do exame
5. Comparações com outra certificação: no máximo com o CTFL, e só quando ajudar
7. **Espaçamento padrão**: 28px entre blocos (sumário, páginas de apoio e primeiro capítulo)
   e 56px na troca de capítulo. Sumário e páginas de apoio usam `background: var(--bg)` com
   borda — sem superfície visível o bloco vira uma faixa vazia no modo escuro
6. Blocos disponíveis: `.card` + `.card-title` + `.card-list`, `.key-row`/`.key-label`/`.key-val`, `.tip-box`, `.pros-cons`, `.grid-3`, `.approach-card`, `.layer-row`, `.env-step`. Reaproveite esses — não invente classe nova sem necessidade

---

## 4. Padrão do simulado

### Objeto de questão

```js
{
  id: 1, chapter: 1, chapterName: "Fundamentos de Teste", difficulty: "K2", points: 1,
  question: "Enunciado…",
  options: ["A…", "B…", "C…", "D…"],
  correct: 0,                       // ou correctMulti: [1, 2] quando pede DUAS
  explanations: [
    "CORRETA. Seção 1.1: …",
    "INCORRETA. …", "INCORRETA. …", "INCORRETA. …"
  ],
  reference: "Seção 1.1 · OA FL-1.1.1 · K2"
}
```

Regras:

1. Uma justificativa **por alternativa**, na mesma ordem das opções
2. A justificativa da correta começa com `CORRETA.`; as demais, com `INCORRETA.` — o motor e a validação dependem disso
3. A justificativa diz **onde no syllabus** está a resposta
4. `difficulty` é o nível K do objetivo de aprendizagem e tem que bater com o K escrito em `reference`
5. `points`: 1 no CTFL; nas provas avançadas, o peso oficial (K2=1, K3=2, K4=3)
6. `chapterName` igual em todas as questões do mesmo capítulo
7. Enunciado com lista, tabela ou casos de teste usa `
` para separar os itens — o `.question-text`
   é renderizado com `white-space: pre-line`. Enunciado corrido de parágrafo único não leva quebra

### Faixas de id (por certificação)

| Faixa | Uso |
|---|---|
| 1 – 999 | questões próprias, escritas a partir do syllabus |
| 1001 – 1999 | exame de amostra oficial, Set A |
| 2001 – 2999 | exame de amostra oficial, Set B |
| 3001 – 3999 | questões adicionais oficiais (apêndice) |

Id é identidade permanente: o progresso do usuário é salvo por id. **Nunca renumere** uma questão já publicada.

### Tamanho do banco

O banco de treino (`banco.own`) deve ter **no mínimo o dobro da distribuição oficial por capítulo** — em todos os capítulos. Assim o Modo Simulado monta pelo menos duas provas completas sem repetir questão.

Exemplo CTFL — prova oficial 8/6/4/11/9/2 → banco próprio 16/12/8/22/18/4 = 80 questões.

Mix de níveis K próximo ao da prova real (CTFL: 20% K1, 60% K2, 20% K3).

### Entrada em `CERTS`

```js
ctfl: {
  nome: 'CTFL', versao: '4.0', label: 'Syllabus CTFL 4.0', prefixo: 'ctfl', banco: BANK_CTFL,
  blueprint: { 1: 8, 2: 6, 3: 4, 4: 11, 5: 9, 6: 2 },
  provas: [
    { id: 'A', nome: 'Set A', questoes: OFFICIAL_CTFL_A },
    { id: 'B', nome: 'Set B', questoes: OFFICIAL_CTFL_B }
  ]
}
```

- `banco`: `{ own: [...], official: [...] }` — `own` é o que alimenta Estudo / Simulado / Por Capítulo; `official` é o que entra em Prova Oficial e no histórico
- `prefixo`: namespace do localStorage (`ctfl:attempts`, `ctfl:sessions`, `ctfl:examUsedIds`). Precisa ser único
- `blueprint`: distribuição oficial por capítulo. `null` faz o Modo Simulado sortear do banco todo
- `provas`: opcional. Com mais de um item, aparece um cartão "Prova Oficial · Set X" para cada

---

## 5. Questões oficiais (exames de amostra do BSTQB)

1. **O gabarito vem sempre da tabela de respostas do PDF.** Nunca deduzir do texto da justificativa — a tradução brasileira abre quase toda justificativa com "está correto", inclusive nas alternativas erradas
2. Validar com **duas fontes independentes**: a tabela de gabarito e o cabeçalho de cada bloco de justificativa precisam concordar na letra e no objetivo de aprendizagem
3. Conferir a distribuição final por capítulo e por nível K contra as **ISTQB Exam Structure Tables**. Se não bater, a extração está errada
4. Extrair com `pdftotext -raw` (o modo `-layout` embaralha as colunas da tabela de respostas)
5. Defeito de tradução no PDF oficial (opção truncada, duplicada, letra trocada) se corrige **documentando a correção em comentário**, com o original em inglês como referência
6. Questão que depende de figura do PDF leva aviso no enunciado: a imagem não é reproduzida

---

## 6. Checklist antes de publicar

1. `node --check` em cada bloco `<script>` extraído
2. Nenhum id de elemento duplicado; nenhum id de questão duplicado
3. Tags HTML balanceadas
4. Toda questão: 4 opções distintas, 4 justificativas, rótulo CORRETA/INCORRETA no lugar certo, `difficulty` == K da `reference`
5. No navegador: abrir as três abas de cada certificação, rodar um simulado inteiro, conferir a distribuição por capítulo no resultado, testar tema claro e escuro

---

## 7. Adicionar uma certificação nova

1. Baixar do BSTQB o **syllabus**, a **ficha do exame** e o **exame de amostra** (perguntas + respostas)
2. Escrever o guia seguindo a seção 3 deste arquivo
3. Extrair o exame oficial seguindo a seção 5
4. Escrever o banco próprio seguindo a seção 4 (dobro da distribuição oficial)
5. Criar a `<div class="page">`, a entrada em `CERTS`, o card na home e os links do sumário.
   O card precisa de `data-goto` (id da certificação) e `data-nivel` (`fundamental`, `avancado`
   ou `especialista`) — é o `data-nivel` que alimenta o filtro por tipo e a contagem dos chips
6. Rodar o checklist da seção 6 e publicar

---

## 8. Créditos obrigatórios

O rodapé precisa continuar dizendo que o material é independente, não oficial e sem vínculo com ISTQB®/BSTQB®, e precisa citar o ISTQB® como detentor dos direitos das questões dos exames de amostra, com link para os PDFs originais. Essa é a condição de uso do próprio aviso de direitos autorais do ISTQB.
