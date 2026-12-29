[README.md](https://github.com/user-attachments/files/36950909/README.md)
# Começar do Zero

Livro digital gratuito, em português do Brasil, para ensinar pessoas de baixa renda a investir e a usar inteligência artificial de forma simples.

O público é quem ganha por volta de um salário mínimo (R$ 1.743,00 a partir de 1º de janeiro de 2027), usa principalmente o celular e nunca investiu nem usou IA.

Site publicado: **https://SEU-USUARIO.github.io/comecar-do-zero/**

> Troque `SEU-USUARIO` pelo seu nome de usuário do GitHub depois de publicar.

---

## O que tem no site

- **Capa** e **sumário clicável** com os 10 capítulos.
- **10 capítulos**, cada um com palavra-tema, história curta de exemplo (marcada como fictícia), explicação, exercício de 5 minutos e botões "anterior" e "próximo". O leitor pode começar por qualquer capítulo.
- **Simulador** de quanto se pode guardar: valor mensal, prazo e taxa anual editáveis, com total, rendimento e estimativa de imposto.
- **Orçamento simples**: renda, gastos e quanto sobra, com mensagem gentil quando falta dinheiro.
- **8 pedidos prontos para IA**, cada um com botão "copiar".
- **Quiz** de 4 perguntas, sem nota de reprovação, que sugere por qual capítulo começar.
- **Glossário** com 14 termos explicados em palavras simples.
- **Cursos gratuitos** do Banco Central, Escola Virtual de Governo, Fundação Bradesco e Sebrae, com links oficiais.
- **Marcação de capítulos concluídos**, feita na própria tela.

### Os capítulos

| Nº | Palavra-tema | Assunto |
|----|--------------|---------|
| 1 | Começo | Qualquer pessoa pode aprender, no seu ritmo |
| 2 | Clareza | Anotar o que entra e o que sai |
| 3 | Respiro | Lidar com dívidas caras antes de investir |
| 4 | Reserva | Guardar para imprevistos, mesmo que seja R$ 1 |
| 5 | Semente | Poupança, Tesouro Selic, Tesouro Reserva e CDB |
| 6 | Curiosidade | O que é IA e como usar versões gratuitas |
| 7 | Conversa | Como fazer bons pedidos à IA |
| 8 | Oportunidade | Usar IA para currículo, estudos e renda extra |
| 9 | Proteção | Golpes, pirâmides, dados pessoais e erros da IA |
| 10 | Futuro | Um plano simples de 30 dias |

---

## Como publicar (GitHub Pages, de graça)

O site é **um único arquivo**, `index.html`, com HTML, CSS e JavaScript embutidos. Não precisa de servidor, banco de dados ou instalação.

1. Crie uma conta gratuita em [github.com](https://github.com). Não pede cartão.
2. Crie um repositório **público** chamado `comecar-do-zero`. O GitHub Pages gratuito só publica repositório público.
3. Dentro do repositório, clique em **Add file** → **Upload files** e envie o `index.html`.
4. Escreva uma mensagem de commit (ex.: `primeira versão`) e clique em **Commit changes**.
5. Vá em **Settings** → **Pages**. Em *Source*, escolha **Deploy from a branch**. Em *Branch*, escolha **main** e a pasta **/ (root)**. Clique em **Save**.
6. Espere de um a dois minutos e recarregue a página. O endereço do site aparece no topo dessa mesma tela.

O arquivo **precisa** se chamar `index.html`, tudo em minúsculas. Se o navegador acrescentar `(1)` ao nome durante o download, renomeie antes de subir — com outro nome, o site abre em branco.

### Alternativa sem GitHub

Em [app.netlify.com/drop](https://app.netlify.com/drop) você arrasta o arquivo e ele fica no ar na hora. Serve como plano B; o endereço fica menos "seu".

---

## Como editar

Abra o `index.html` em qualquer editor de texto (VS Code, Notepad++, até o Bloco de Notas). Não é preciso instalar nada.

Três lugares concentram quase tudo:

- **`<style>`** no topo — as cores e as fontes. O bloco `:root` tem as variáveis do tema claro e o `@media (prefers-color-scheme: dark)` tem as do tema escuro. Para mudar o verde do site inteiro, altere `--accent` nos dois blocos.
- **O corpo (`<body>`)** — os textos. Cada capítulo é uma `<section class="band" id="capN">`. Editar um capítulo é editar aquela seção.
- **`<script>`** no fim — o simulador, o orçamento, a cópia dos pedidos, o quiz e a marcação de capítulos.

### Acrescentar um capítulo novo

1. Copie uma `<section class="band" id="cap10">` inteira e cole depois dela.
2. Troque o `id` para `cap11`, o número no `eyebrow`, a palavra-tema, a história, a explicação e o exercício.
3. Ajuste os botões de navegação para apontarem para `#cap10` e `#cap12`.
4. Acrescente o item correspondente no sumário.
5. Se o capítulo novo for o último, mude o botão "próximo" do capítulo anterior para apontar para ele.
6. No `<script>`, acrescente `"cap11"` à lista `CHAVES` — sem isso, o botão de concluir não aparece no resumo de progresso.

### Alterar os pedidos prontos para IA

Cada pedido é um `<p class="prompt-text" id="pN">`. O botão ao lado usa `data-copy="pN"`. Se você acrescentar um pedido novo, dê a ele um `id` novo e um botão com o mesmo `data-copy`.

---

## Regras do projeto

Estas regras valem para qualquer alteração futura no conteúdo:

- **Tudo gratuito**, sem cadastro obrigatório e sem pedir CPF, senha ou dados bancários.
- **Não recomendar** bancos, corretoras, títulos ou ações específicas.
- **Informar** que o conteúdo é educativo e não substitui orientação profissional.
- **Não inventar** dados, depoimentos ou estatísticas. Conferir taxas e regras em fontes oficiais e mostrar a data da consulta.
- **Explicar** que a IA pode errar e que decisões sobre dinheiro devem ser conferidas.
- **Tom** acolhedor, paciente e respeitoso: frases curtas, sem termos difíceis, sem cobrança, culpa, pressa ou promessa de dinheiro fácil.

### Onde conferir os números antes de publicar uma mudança

| O que | Onde conferir |
|-------|---------------|
| Salário mínimo | [Planalto](https://www.planalto.gov.br) (decreto do ano) e [Imprensa Nacional](https://www.in.gov.br) |
| Tabela regressiva do IR | [Lei nº 11.033/2004](https://www.planalto.gov.br/ccivil_03/_ato2004-2006/2004/lei/l11033compilado.htm) |
| Tesouro Selic e Tesouro Reserva | [Tesouro Direto](https://www.tesourodireto.com.br/produtos/dados-sobre-titulos/rendimento-dos-titulos) |
| Taxa de custódia da B3 | [Regras do Tesouro Direto](https://tesourodireto.com.br/sobre-o-tesouro/regras-e-regulamento) |
| Garantia do FGC | [fgc.org.br](https://fgc.org.br/sobre-garantia-fgc) |
| Rendimento da poupança | [Portal do Investidor](https://www.gov.br/investidor/pt-br/investir/tipos-de-investimentos/titulos-bancarios) |

Última conferência dos dados do site: **28 de dezembro de 2026**. Ao atualizar qualquer número, atualize também a data no aviso importante e na seção de fontes.

---

## O que o site não guarda

Não há armazenamento entre visitas. Os capítulos marcados como concluídos e os valores digitados nas ferramentas vivem apenas na tela aberta e se perdem ao recarregar a página. Isso é intencional: nada é coletado, nada é enviado para servidor nenhum, não há cookies nem rastreamento.

Se um dia você quiser que a marcação de capítulos sobreviva ao recarregamento, dá para trocar a lista `feitos` por `localStorage` — mas aí o site passa a gravar dados no aparelho do leitor, o que merece uma linha explicando isso na página.

---

## Estrutura do arquivo

```
index.html
├── <style>     tema claro e escuro, tipografia, cartões, botões, formulários, tabelas
├── <body>
│   ├── capa, sumário e os 10 capítulos
│   ├── ferramentas: simulador, orçamento, pedidos para IA, quiz
│   ├── glossário, cursos gratuitos, aviso importante, fontes
│   └── rodapé
└── <script>    capítulos concluídos, simulador, orçamento, copiar, quiz
```

Um arquivo só, sem imagens, sem fontes externas e sem bibliotecas. Funciona offline no celular e carrega rápido em internet lenta.

---

## Licença

Conteúdo educativo e gratuito, feito para ser copiado, impresso e compartilhado. As histórias de exemplo são fictícias. Se você for publicar uma versão alterada, mantenha o aviso importante e a lista de fontes — eles são parte do conteúdo, não enfeite.
