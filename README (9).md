# Episódio Emocional

> Uma ferramenta interativa de autoconhecimento para mapear, compreender e ressignificar episódios emocionais.

**Criado por [Karina Drvale](https://github.com/karinadrvale-cmd)**

---

## O que é

O **Episódio Emocional** é um guia reflexivo em formato de jornada — um formulário em 6 etapas que conduz a pessoa pelo processo de análise de uma situação emocional vivida. Ao final, gera automaticamente um **mapa visual** das conexões entre gatilho, padrão emocional e comportamento.

A ferramenta é inteiramente **client-side**: roda no navegador, sem servidor, sem banco de dados, sem login.

---

## Como usar

1. Abra `index.html` no navegador — ou acesse via GitHub Pages
2. Clique em **"Começar minha jornada"**
3. Preencha as 6 etapas com calma e honestidade
4. Clique em **"Concluir jornada"** para ver o resumo e o mapa
5. Use o botão **"Imprimir / Salvar PDF"** para guardar o mapa

---

## As 6 etapas

| Etapa | Nome | O que é registrado |
|-------|------|--------------------|
| 1 | **Situação** | Condição anterior + Evento objetivo |
| 2 | **Padrão Automático** | Padrões comportamentais + **Gatilho interno** |
| 3 | **Emoções & Reações** | Emoção primária, nuances, intensidade, mudanças físicas e psicológicas |
| 4 | **Ações** | Como você reagiu e se foi construtiva ou destrutiva |
| 5 | **Reestruturação** | Nova perspectiva + condição posterior |
| 6 | **Insight** | O que você leva dessa experiência |

---

## Sobre Evento × Gatilho

> **Evento** → o fato externo, objetivo, observável. O que qualquer pessoa poderia ver.
>
> **Gatilho** → o que aquele evento *tocou* internamente: o significado imediato que você atribuiu, o medo que ele ativou, a memória que despertou ou a crença que confirmou.

O Gatilho é preenchido na **Etapa 2**, após os padrões automáticos — porque o gatilho só se revela quando confrontado com a sua história emocional. O mesmo evento pode não disparar nada em outra pessoa; o gatilho é completamente pessoal.

---

## Funcionalidades

- Jornada guiada em 6 etapas com transições suaves e barra de progresso
- Chips de emoção primária com ramificações de nuances (Alegria, Medo, Tristeza, Raiva, Nojo, Surpresa)
- Slider de intensidade emocional (0–10)
- Padrões automáticos selecionáveis + campo livre
- **Mapa mental SVG** gerado dinamicamente com 5 colunas de análise:
  - Condição Anterior → Evento / Gatilho → Estado Emocional → Ações → Condição Posterior
  - Período refratário destacado
  - Loop de feedback (ciclo de condicionamento)
- Todos os nós do mapa são **clicáveis** — abrem popup com o texto completo
- Cards de resumo com prévia truncada e **modal de leitura completa**
- **Salvar como PDF** via diálogo de impressão do navegador
- Totalmente responsivo (mobile e desktop)
- Zero dependências externas — apenas Google Fonts

---

## Salvar o mapa como PDF

Ao final da jornada, o botão **"Imprimir / Salvar PDF"** aparece abaixo do mapa.

**Como usar:**
1. Clique no botão
2. No diálogo de impressão do navegador, selecione **"Salvar como PDF"** como impressora
3. Confirme — o arquivo PDF será salvo no seu computador

**O que aparece no PDF:**
- Apenas o mapa visual (o restante da página é ocultado automaticamente)
- Orientação paisagem para melhor legibilidade
- Margens mínimas para aproveitar o espaço
- Fontes e cores exatamente como no site

> Funciona em Chrome, Edge, Firefox e Safari. O PDF gerado é vetorial — pode ser ampliado sem perda de qualidade.

---

## Estrutura do projeto

```
episodio-emocional/
├── index.html      ← aplicação completa (HTML + CSS + JS em arquivo único)
└── README.md
```

Sem dependências de build, npm ou frameworks. Basta o `index.html`.

---

## Tecnologias

- **HTML5** semântico
- **CSS3** — variáveis, animações, backdrop-filter, line-clamp, `@media print`
- **JavaScript** vanilla — sem frameworks
- **SVG** gerado dinamicamente via JS para o mapa mental
- **Google Fonts** — Fraunces (serif) + DM Sans (sans-serif)

---

## Deploy via GitHub Pages

1. Acesse **Settings → Pages** no repositório
2. Em *Source*, selecione `main` e `/ (root)`
3. Salve — disponível em:

```
https://<seu-usuario>.github.io/<nome-do-repositorio>/
```

---

## Changelog

### v4.0
- Campo **Gatilho** movido da Etapa 1 para a Etapa 2 (após padrões automáticos)
- Descrição e placeholder de **Mudanças Psicológicas** atualizados
- Botão PNG removido completamente — apenas **Imprimir / Salvar PDF**

### v3.0
- Campo Gatilho separado do Evento (distinção conceitual Evento × Gatilho)
- Nó Gatilho no mapa exibe o gatilho interno real
- Blocos expansíveis: nós do mapa clicáveis com popup de texto completo

### v2.0
- Modal expansível nos cards de resumo
- `clipPath` SVG — texto nunca ultrapassa a borda dos nós
- Mapa responsivo sem scroll horizontal

### v1.0
- Lançamento inicial com jornada de 6 etapas e mapa SVG dinâmico

---

*Criado com cuidado por Karina Drvale · 2025*
