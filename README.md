[index (1).html](https://github.com/user-attachments/files/36950139/index.1.html)
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Começar do Zero — dinheiro e inteligência artificial para o dia a dia</title>
<meta name="description" content="Livro digital gratuito, em português simples, para quem nunca investiu e nunca usou inteligência artificial. Sem cadastro, sem CPF, sem senha.">
<style>
:root{
  color-scheme: light;
  --bg:#FBF6E9;
  --surface:#FFFDF6;
  --text:#23241C;
  --muted:#5C5B4C;
  --border:#E3D9BE;
  --accent:#1E4B36;
  --accent-soft:#F1E7C6;
  --accent-contrast:#FBF6E9;
  --good:#2C6E4E;
  --warn:#8A5A0B;
  --bad:#9C2B2B;
  --radius:14px;
  --font-sans:-apple-system,BlinkMacSystemFont,"Segoe UI",Roboto,"Helvetica Neue",Arial,sans-serif;
  --font-display:Georgia,"Times New Roman",serif;
  --font-mono:ui-monospace,SFMono-Regular,Menlo,Consolas,monospace;
}
@media (prefers-color-scheme: dark){
  :root{
    color-scheme: dark;
    --bg:#14170F;
    --surface:#1C2016;
    --text:#F2EEE0;
    --muted:#B9B6A2;
    --border:#39402F;
    --accent:#8FC9A6;
    --accent-soft:#243024;
    --accent-contrast:#14170F;
    --good:#7FD0A2;
    --warn:#E0B15C;
    --bad:#EE9A9A;
  }
}
*{box-sizing:border-box}
html{scroll-behavior:smooth}
body{
  margin:0;
  background:var(--bg);
  color:var(--text);
  font-family:var(--font-sans);
  font-size:18px;
  line-height:1.65;
  -webkit-text-size-adjust:100%;
}
img{max-width:100%}
a{color:var(--accent);text-underline-offset:3px}
a:focus-visible,button:focus-visible,input:focus-visible{outline:3px solid var(--accent);outline-offset:2px;border-radius:6px}
.band{padding-block:2.6rem;padding-inline:1.15rem;max-width:60rem;margin-inline:auto}
.band.alt{background:var(--accent-soft);max-width:none;padding-inline:0}
.band.alt > *{max-width:60rem;margin-inline:auto;padding-inline:1.15rem}
.band.alt > p:first-child{padding-top:0}
h1,h2,h3,h4{font-family:var(--font-display);line-height:1.22;letter-spacing:normal}
h1{font-size:clamp(2rem,8vw,3.1rem);margin:.1rem 0 .6rem}
h2{font-size:clamp(1.5rem,5.5vw,2.1rem);margin:0 0 .7rem}
h3{font-size:clamp(1.2rem,4.5vw,1.5rem);margin:1.9rem 0 .5rem}
h3:first-child{margin-top:0}
h4{font-size:1.1rem;margin:0 0 .4rem}
p{margin:0 0 1rem}
.eyebrow{
  font-size:.8rem;text-transform:uppercase;letter-spacing:.1em;
  color:var(--muted);margin:0 0 .4rem;font-weight:600;
}
.lede{font-size:1.15rem;color:var(--muted);margin-bottom:1.2rem}
.leaf{font-size:1.18rem}
.muted,.fine{color:var(--muted)}
.fine{font-size:.95rem}
.hero h1{color:var(--accent)}
.actions{display:flex;flex-wrap:wrap;gap:.7rem;margin:1.4rem 0 1.2rem}
.btn{
  display:inline-block;font:inherit;font-size:1.02rem;font-weight:600;
  padding:.75rem 1.1rem;border-radius:999px;cursor:pointer;
  border:1.5px solid var(--accent);background:var(--surface);color:var(--accent);
  text-decoration:none;min-height:48px;line-height:1.5;
}
.btn:hover{background:var(--accent-soft)}
.btn.primary{background:var(--accent);color:var(--accent-contrast)}
.btn.primary:hover{opacity:.9}
.band.alt .btn{background:var(--surface)}
.band.alt .btn.primary{background:var(--accent);color:var(--accent-contrast)}
.stack{display:flex;flex-direction:column;gap:.75rem}
.grid{display:grid;gap:1rem}
@media(min-width:44rem){.grid.cols-2{grid-template-columns:1fr 1fr}.grid.cols-3{grid-template-columns:repeat(3,1fr)}}
.card,.word{
  background:var(--surface);border:1px solid var(--border);
  border-radius:var(--radius);padding:1.05rem 1.15rem;
}
.card{margin-bottom:1rem}
.word{margin-bottom:.75rem}
.card p:last-child,.word p:last-child{margin-bottom:0}
.story{
  background:var(--surface);border-left:6px solid var(--accent);
  border-radius:var(--radius);padding:1.05rem 1.15rem;margin:0 0 1.4rem;
}
.story .tag{
  display:block;font-size:.76rem;text-transform:uppercase;letter-spacing:.09em;
  color:var(--muted);font-weight:700;margin-bottom:.4rem;
}
.story p:last-child{margin-bottom:0}
.theme{font-family:var(--font-display);color:var(--accent);font-size:clamp(1.9rem,7vw,2.7rem);margin:0 0 .2rem}
.callout{
  border-radius:var(--radius);padding:1rem 1.15rem;margin:1.2rem 0;
  border:1px solid var(--border);background:var(--surface);
  border-left:6px solid var(--accent);
}
.callout p:last-child{margin-bottom:0}
.callout.warn{border-left-color:var(--warn)}
.callout.success{border-left-color:var(--good)}
.callout.danger{border-left-color:var(--bad)}
.toc-item{
  display:flex;gap:.9rem;align-items:flex-start;text-decoration:none;color:inherit;
  background:var(--surface);border:1px solid var(--border);
  border-radius:var(--radius);padding:.9rem 1.05rem;min-height:56px;
}
.toc-item:hover{border-color:var(--accent)}
.toc-num{font-family:var(--font-display);font-size:1.35rem;color:var(--accent);min-width:1.5rem;line-height:1.3}
.toc-theme{font-weight:700}
.navbtns{display:flex;flex-wrap:wrap;gap:.7rem;margin-top:1.6rem}
.navbtns .btn{flex:1 1 12rem;text-align:center}
ul,ol{padding-left:1.3rem}
li{margin-bottom:.4rem}
ul.tight li,ol.tight li{margin-bottom:.55rem}
ol.steps li{margin-bottom:1rem}
ol.sources li{margin-bottom:.7rem;font-size:.98rem}
.table-wrap{overflow-x:auto;margin:0 0 1.2rem;border:1px solid var(--border);border-radius:var(--radius)}
table{border-collapse:collapse;width:100%;min-width:32rem;background:var(--surface);font-size:1rem}
th,td{text-align:left;padding:.7rem .85rem;border-bottom:1px solid var(--border);vertical-align:top}
th{background:var(--accent-soft);font-family:var(--font-sans);font-weight:700}
tr:last-child td{border-bottom:0}
.num{white-space:nowrap;font-variant-numeric:tabular-nums}
.field{display:block;margin-bottom:1.1rem;font-weight:600}
.field input{
  display:block;width:100%;margin-top:.4rem;font:inherit;font-size:1.15rem;
  padding:.7rem .8rem;border-radius:10px;min-height:52px;
  border:1.5px solid var(--border);background:var(--surface);color:var(--text);
}
.hint{display:block;font-weight:400;font-size:.9rem;color:var(--muted);margin-top:.3rem}
.band.alt .field input{background:var(--surface)}
.chips{display:flex;flex-wrap:wrap;gap:.55rem;margin:0 0 1.3rem}
.chip{
  font:inherit;font-size:.98rem;font-weight:600;padding:.6rem 1rem;cursor:pointer;
  border-radius:999px;border:1.5px solid var(--border);background:var(--surface);
  color:var(--text);min-height:46px;
}
.chip:hover{border-color:var(--accent)}
.chip[aria-pressed="true"]{background:var(--accent);color:var(--accent-contrast);border-color:var(--accent)}
.result{
  font-family:var(--font-display);font-size:clamp(1.8rem,7vw,2.5rem);
  color:var(--accent);margin:.4rem 0 .3rem;line-height:1.2;
}
.result small{display:block;font-family:var(--font-sans);font-size:.95rem;color:var(--muted);font-weight:400}
.prompt-text{
  background:var(--accent-soft);border:1px dashed var(--border);border-radius:10px;
  padding:.85rem 1rem;white-space:pre-wrap;font-size:1rem;line-height:1.55;margin:0 0 .8rem;
}
.band:not(.alt) .prompt-text{background:var(--surface)}
.meter{height:14px;border-radius:999px;background:var(--border);overflow:hidden;margin:.6rem 0 1rem}
.meter span{display:block;height:100%;background:var(--accent);transition:width .2s}
.meter.danger span{background:var(--bad)}
.status{font-size:.98rem;color:var(--muted)}
.done-btn[aria-pressed="true"]{background:var(--accent);color:var(--accent-contrast);border-color:var(--accent)}
.strip{display:flex;flex-wrap:wrap;gap:.7rem;align-items:center;margin-top:1.2rem}
.big{font-size:1.15rem}
.quiz-q{margin-bottom:1.4rem}
.quiz-q p{margin-bottom:.6rem}
footer{background:var(--accent-soft);padding:2rem 1.15rem;text-align:center;color:var(--muted);font-size:.95rem}
.mini{font-size:.9rem;color:var(--muted);margin-top:.4rem}
</style>
</head>
<body>

<header class="band hero" id="capa">
  <p class="eyebrow">Educação financeira e inteligência artificial, de graça</p>
  <h1>Começar do Zero</h1>
  <p class="lede">Um livro curto, em português simples, para quem nunca investiu e nunca usou inteligência artificial. Sem cadastro, sem CPF, sem senha.</p>
  <div class="actions">
    <a class="btn primary" href="#sumario">Ver o sumário</a>
    <a class="btn" href="#cap1">Começar pelo capítulo 1</a>
  </div>
  <p class="fine">Escrito para quem ganha por volta de um salário mínimo — <strong>R$ 1.743,00</strong> a partir de 1º de janeiro de 2027 (Decreto nº 13.219, de 23 de dezembro de 2026). Leia tudo pelo celular, no seu ritmo.</p>
</header>

<section class="band alt" id="sumario">
  <h2>Sumário</h2>
  <p>Você pode começar por qualquer capítulo. Cada um tem cerca de dez minutos de leitura e um exercício de cinco minutos. Se preferir, faça o <a href="#quiz">teste rápido</a> no fim da página e ele diz por onde começar.</p>
  <div class="stack">
    <a class="toc-item" href="#cap1"><span class="toc-num">1</span><span><span class="toc-theme">Começo</span><br><span class="muted">Qualquer pessoa pode aprender, no seu ritmo</span></span></a>
    <a class="toc-item" href="#cap2"><span class="toc-num">2</span><span><span class="toc-theme">Clareza</span><br><span class="muted">Anotar o que entra e o que sai</span></span></a>
    <a class="toc-item" href="#cap3"><span class="toc-num">3</span><span><span class="toc-theme">Respiro</span><br><span class="muted">Lidar com dívidas caras antes de investir</span></span></a>
    <a class="toc-item" href="#cap4"><span class="toc-num">4</span><span><span class="toc-theme">Reserva</span><br><span class="muted">Guardar para imprevistos, mesmo que seja R$ 1</span></span></a>
    <a class="toc-item" href="#cap5"><span class="toc-num">5</span><span><span class="toc-theme">Semente</span><br><span class="muted">Poupança, Tesouro Selic, Tesouro Reserva e CDB</span></span></a>
    <a class="toc-item" href="#cap6"><span class="toc-num">6</span><span><span class="toc-theme">Curiosidade</span><br><span class="muted">O que é inteligência artificial</span></span></a>
    <a class="toc-item" href="#cap7"><span class="toc-num">7</span><span><span class="toc-theme">Conversa</span><br><span class="muted">Como fazer bons pedidos à inteligência artificial</span></span></a>
    <a class="toc-item" href="#cap8"><span class="toc-num">8</span><span><span class="toc-theme">Oportunidade</span><br><span class="muted">Currículo, estudos e renda extra</span></span></a>
    <a class="toc-item" href="#cap9"><span class="toc-num">9</span><span><span class="toc-theme">Proteção</span><br><span class="muted">Golpes, pirâmides, dados pessoais e erros da IA</span></span></a>
    <a class="toc-item" href="#cap10"><span class="toc-num">10</span><span><span class="toc-theme">Futuro</span><br><span class="muted">Um plano simples de 30 dias</span></span></a>
  </div>
  <p class="status" id="progress-status" role="status">Você marcou 0 de 10 capítulos.</p>
</section>

<section class="band" id="cap1">
  <p class="eyebrow">Capítulo 1</p>
  <h2 class="theme">Começo</h2>
  <p class="lede">Qualquer pessoa pode aprender, no seu ritmo.</p>

  <div class="story">
    <span class="tag">História de exemplo — personagem fictícia</span>
    <p><strong>Dona Neide</strong>, 54 anos, trabalha como auxiliar de limpeza e ganha um salário mínimo. Ela dizia: “isso de investir é para quem tem dinheiro”. Um dia, no ponto de ônibus, ouviu uma colega falar que guardava R$ 20 por mês. Dona Neide achou pouco. Mesmo assim, tentou. No primeiro mês, guardou R$ 20. No segundo, R$ 20. Não ficou rica. Mas, quando a geladeira quebrou, ela tinha R$ 180 guardados — e não precisou pedir emprestado. Foi ali que ela entendeu o que era aprender no próprio ritmo.</p>
  </div>

  <h3>A explicação</h3>
  <p class="leaf">Ninguém nasce sabendo cuidar de dinheiro. A gente aprende: escola, casa, erro, tentativa. Não existe idade certa nem valor certo para começar. O que existe é o primeiro passo, por menor que seja.</p>
  <p>Três ideias para guardar deste capítulo:</p>
  <ul class="tight">
    <li><strong>Você não precisa entender tudo.</strong> Entenda uma coisa de cada vez. Este livro foi feito assim.</li>
    <li><strong>Pouco ainda é alguma coisa.</strong> R$ 5 guardados são R$ 5 que você tem e não devia.</li>
    <li><strong>Errar não significa que você não serve.</strong> Significa que você tentou. Na próxima, ajusta.</li>
  </ul>
  <div class="callout leaf"><p><strong>No seu dia a dia:</strong> uma receita de bolo não se aprende lendo de uma vez. Você faz a primeira vez meio torta, na segunda acerta. Com dinheiro é igual.</p></div>

  <h3>Exercício de 5 minutos</h3>
  <p>Pegue um papel ou o bloco de notas do celular e responda estas três frases:</p>
  <ol class="tight">
    <li>“Eu quero aprender isso porque ________________.”</li>
    <li>“Uma coisa que eu já faço bem com dinheiro é ________________.”</li>
    <li>“Meu primeiro passo vai ser pequeno: ________________.”</li>
  </ol>
  <p class="fine">Não precisa mostrar para ninguém. É só para você.</p>

  <div class="strip">
    <button class="btn done-btn" data-chapter="cap1" aria-pressed="false">Marcar capítulo como concluído</button>
  </div>
  <div class="navbtns">
    <a class="btn" href="#sumario">← Voltar ao sumário</a>
    <a class="btn primary" href="#cap2">Próximo: Clareza →</a>
  </div>
</section>

<section class="band alt" id="cap2">
  <p class="eyebrow">Capítulo 2</p>
  <h2 class="theme">Clareza</h2>
  <p class="lede">Anotar o que entra e o que sai.</p>

  <div class="story">
    <span class="tag">História de exemplo — personagem fictício</span>
    <p><strong>Seu Aroldo</strong>, 41 anos, é motoboy. Ele ganha bem em alguns dias e quase nada em outros. Dizia que não conseguia anotar nada porque “a renda é bagunçada”. Um dia, anotou só uma coisa: cada vez que recebia, escrevia o valor no celular. Depois de dois meses, viu o que não tinha visto antes: os dias de chuva rendiam mais, e ele gastava muito em lanche na rua. Não mudou tudo de uma vez. Só passou a levar marmita três dias por semana. Sobrou dinheiro no fim do mês, e ele nem sentiu falta.</p>
  </div>

  <h3>A explicação</h3>
  <p class="leaf">Anotar é enxergar. Sem anotação, o dinheiro parece que some sem explicação. Com anotação, você descobre coisas simples: onde pesa, onde dá para ajustar sem sofrimento.</p>
  <p>Você não precisa de planilha complicada. Precisamos de três colunas apenas: <strong>o que entrou</strong>, <strong>o que saiu</strong> e <strong>quando</strong>.</p>
  <div class="table-wrap">
    <table>
      <thead><tr><th>O que entrou</th><th>O que saiu</th><th>Quando</th></tr></thead>
      <tbody>
        <tr><td class="num">R$ 1.743,00</td><td>Salário caiu</td><td>Dia 5</td></tr>
        <tr><td class="num">R$ 120,00</td><td>Faxina extra</td><td>Dia 12</td></tr>
        <tr><td>—</td><td class="num">R$ 90,00</td><td>Mercado, dia 13</td></tr>
      </tbody>
    </table>
  </div>
  <p class="fine">A tabela acima é só um modelo de como escrever. Os valores são exemplos.</p>
  <div class="callout warn leaf"><p><strong>Muito importante:</strong> anotar não é se julgar. Não é para você levar bronca de si mesmo. É só para saber onde o dinheiro anda.</p></div>

  <h3>Exercício de 5 minutos</h3>
  <p>Abra o bloco de notas do celular e crie uma nota chamada “Dinheiro”. Escreva três linhas, uma para cada gasto que você lembra de hoje. Não precisa lembrar de tudo. Só de hoje.</p>
  <p class="fine">Dica: se preferir, use a <a href="#orcamento">ferramenta de orçamento</a> desta mesma página. Ela faz a conta de quanto sobra para você.</p>

  <div class="strip">
    <button class="btn done-btn" data-chapter="cap2" aria-pressed="false">Marcar capítulo como concluído</button>
  </div>
  <div class="navbtns">
    <a class="btn" href="#cap1">← Anterior: Começo</a>
    <a class="btn primary" href="#cap3">Próximo: Respiro →</a>
  </div>
</section>

<section class="band" id="cap3">
  <p class="eyebrow">Capítulo 3</p>
  <h2 class="theme">Respiro</h2>
  <p class="lede">Lidar com dívidas caras antes de investir.</p>

  <div class="story">
    <span class="tag">História de exemplo — personagem fictícia</span>
    <p><strong>Rita</strong>, 29 anos, é atendente de loja. Tinha R$ 2.000 no cartão de crédito e, ao mesmo tempo, começou a guardar R$ 100 por mês numa aplicação que rendia pouco. Um dia fez a conta: o cartão cobrava muito mais do que a aplicação rendia. Ela parou de guardar por três meses e usou esse dinheiro para abater o cartão. Depois negociou o restante e ficou com uma parcela que cabia. Só então voltou a guardar. No fim, sobrou mais dinheiro por mês do que antes.</p>
  </div>

  <h3>A explicação</h3>
  <p class="leaf">Antes de guardar dinheiro para render, olhe se existe uma dívida cobrando juros muito altos. Se existir, quitar essa dívida vale mais do que qualquer aplicação, porque os juros dela costumam ser bem maiores do que o rendimento de um investimento seguro.</p>
  <p>Como saber se a dívida é “cara”? Compare os números:</p>
  <div class="table-wrap">
    <table>
      <thead><tr><th>Tipo de dívida</th><th>Juros por mês</th><th>Vale quitar primeiro?</th></tr></thead>
      <tbody>
        <tr><td>Conta atrasada de água ou luz</td><td>Varia, com multa e juros</td><td>Sim, evite multa</td></tr>
        <tr><td>Cartão de crédito e cheque especial</td><td>Costumam ser os mais altos</td><td>Sim, quase sempre</td></tr>
        <tr><td>Empréstimo consignado</td><td>Cobrado direto do salário</td><td>Sim, evita o aperto mensal</td></tr>
      </tbody>
    </table>
  </div>
  <p class="fine">Os juros de cada dívida mudam de banco para banco e de mês para mês. Antes de decidir, pergunte a taxa exata a quem cobra — ou confira no contrato e no aplicativo do banco.</p>
  <p>Quatro passos práticos:</p>
  <ol class="steps">
    <li><strong>Liste</strong> todas as dívidas com o valor e os juros de cada uma.</li>
    <li><strong>Pergunte</strong> se existe desconto para pagamento à vista ou em poucas parcelas. Muitas empresas têm.</li>
    <li><strong>Não faça dívida nova para pagar dívida velha</strong>, a não ser que a nova cobre muito menos juros e seja de lugar confiável.</li>
    <li><strong>Depois de quitar</strong>, comece a guardar. Aí sim o dinheiro guardado trabalha a seu favor.</li>
  </ol>
  <div class="callout"><p><strong>Cuidado:</strong> se alguém oferecer “quitar sua dívida” e pedir uma senha, um PIX antecipado ou seus dados bancários, é golpe. Veja o <a href="#cap9">capítulo 9</a>.</p></div>

  <h3>Exercício de 5 minutos</h3>
  <p>Escreva o nome de cada dívida que você tem, o que paga por mês e quanto falta. Só a lista, sem contar a ninguém. No fim, circule a que tem os juros mais altos. Ela é a sua primeira meta.</p>
  <p class="fine">Você pode registrar isso no <a href="#orcamento">orçamento simples</a> desta página.</p>

  <div class="strip">
    <button class="btn done-btn" data-chapter="cap3" aria-pressed="false">Marcar capítulo como concluído</button>
  </div>
  <div class="navbtns">
    <a class="btn" href="#cap2">← Anterior: Clareza</a>
    <a class="btn primary" href="#cap4">Próximo: Reserva →</a>
  </div>
</section>

<section class="band alt" id="cap4">
  <p class="eyebrow">Capítulo 4</p>
  <h2 class="theme">Reserva</h2>
  <p class="lede">Guardar para imprevistos, mesmo que seja R$ 1.</p>

  <div class="story">
    <span class="tag">História de exemplo — personagem fictício</span>
    <p><strong>Jonas</strong>, 22 anos, é entregador de aplicativo. Começou guardando R$ 1 por dia. Colocava o valor numa conta separada e não olhava. Depois de dez meses, tinha cerca de R$ 300. Não era muito, mas era dele. Quando a bicicleta precisou de conserto, ele pagou na hora. Seu colega, que não guardava nada, teve que parcelar e acabou pagando mais caro.</p>
  </div>

  <h3>A explicação</h3>
  <p class="leaf">A reserva de emergência é o dinheiro do “se acontecer”. Se ficar doente, se perder o trabalho, se um aparelho quebrar. Ela não serve para comprar o que você quer, serve para não te derrubar quando algo dá errado.</p>
  <p>Onde guardar: em algo <strong>seguro</strong> e que você consiga <strong>tirar rápido</strong>, a qualquer momento. Três exemplos aparecem no próximo capítulo.</p>
  <p>Quanto guardar? O ideal costuma ser o suficiente para alguns meses de gastos básicos. Para muita gente, isso é difícil. Então faça assim:</p>
  <ul class="tight">
    <li>Meta 1: <strong>R$ 100</strong> guardados. Já é uma reserva.</li>
    <li>Meta 2: <strong>um mês</strong> dos seus gastos básicos.</li>
    <li>Meta 3: <strong>três meses</strong> ou mais, com calma, no seu tempo.</li>
  </ul>
  <div class="callout"><p><strong>Segredo que funciona:</strong> separe o dinheiro. Se estiver na mesma conta em que você paga as contas, ele acaba sumindo. Uma conta separada, mesmo no mesmo banco, já ajuda. E comece no dia do recebimento: separe a reserva antes de gastar, não depois.</p></div>

  <h3>Exercício de 5 minutos</h3>
  <p>Escolha um valor que você consegue guardar sem sofrer: R$ 1, R$ 5, R$ 10 por semana. Escreva esse valor no papel e cole perto da cama. Depois, veja quanto isso vira em seis meses com o <a href="#simulador">simulador</a> desta página.</p>

  <div class="strip">
    <button class="btn done-btn" data-chapter="cap4" aria-pressed="false">Marcar capítulo como concluído</button>
  </div>
  <div class="navbtns">
    <a class="btn" href="#cap3">← Anterior: Respiro</a>
    <a class="btn primary" href="#cap5">Próximo: Semente →</a>
  </div>
</section>

<section class="band" id="cap5">
  <p class="eyebrow">Capítulo 5</p>
  <h2 class="theme">Semente</h2>
  <p class="lede">Poupança, Tesouro Selic, Tesouro Reserva e CDB.</p>

  <div class="story">
    <span class="tag">História de exemplo — personagem fictícia</span>
    <p><strong>Marcela</strong>, 35 anos, é costureira. Guardou R$ 600 na poupança durante um ano e percebeu que o valor quase não mudou. Curiosa, perguntou a uma amiga e descobriu que existiam opções que rendiam mais, pelo mesmo nível de segurança. Começou com R$ 30 por mês num título do Tesouro Direto, aplicando pelo próprio aplicativo do banco. Não ficou rica, mas o dinheiro passou a render um pouco mais todo dia útil — e ela entendia cada passo.</p>
  </div>

  <h3>A explicação</h3>
  <p class="leaf">Investir é emprestar o seu dinheiro para alguém confiável e receber um pouco de volta por isso, chamado de <strong>rendimento</strong>. Existem várias formas. Você não precisa escolher todas: comece por uma, a mais simples.</p>
  <p class="fine">As informações abaixo foram conferidas em 28 de dezembro de 2026 nas páginas oficiais do Tesouro Direto, do Banco Central e do FGC. Taxas mudam todo dia útil — confira os valores atuais antes de decidir.</p>
  <div class="table-wrap">
    <table>
      <thead><tr><th>Onde guardar</th><th>Como rende</th><th>Imposto e garantia</th></tr></thead>
      <tbody>
        <tr>
          <td><strong>Poupança</strong><br><span class="fine">O mais fácil: seu próprio banco. Investimento mínimo: R$ 1.</span></td>
          <td>Rende conforme a lei. Quando a taxa Selic está acima de 8,5% ao ano, rende 0,5% ao mês mais a TR. Rende menos que as outras opções da lista.</td>
          <td>Isento de imposto de renda para pessoa física. Conta de poupança tem garantia do FGC até R$ 250 mil.</td>
        </tr>
        <tr>
          <td><strong>Tesouro Selic</strong><br><span class="fine">Título do governo. Compra pelo Tesouro Direto, geralmente dentro do seu banco ou corretora.</span></td>
          <td>Acompanha a taxa Selic. Em 28/12/2026, o Tesouro Selic 2031 rendia SELIC + 0,1077% ao ano, com investimento mínimo de R$ 205,13 e vencimento em 01/03/2031.</td>
          <td>Imposto de renda pela tabela regressiva, de 22,5% até 15% sobre o rendimento. Taxa de custódia da B3 de 0,2% ao ano, isenta para posições de até R$ 10.000. Não tem garantia do FGC — quem paga é o Tesouro Nacional.</td>
        </tr>
        <tr>
          <td><strong>Tesouro Reserva</strong><br><span class="fine">Título novo, feito para reserva de emergência. Lançado em 11/05/2026.</span></td>
          <td>Rende 100% da Selic, com investimento mínimo de R$ 1,00, liquidez imediata e resgate a qualquer hora, todos os dias. Foi estruturado para não oscilar para baixo no preço.</td>
          <td>Imposto de renda pela tabela regressiva, igual às outras opções. Garantia do Tesouro Nacional. Em 28/12/2026, a aplicação estava disponível para correntistas do Banco do Brasil, com outras instituições em testes.</td>
        </tr>
        <tr>
          <td><strong>CDB</strong><br><span class="fine">Empréstimo que você faz a um banco. Compra no aplicativo do banco.</span></td>
          <td>O banco informa a taxa antes de você aplicar. Costuma ser um percentual do CDI. Qualquer que seja a taxa, confirme se o dinheiro tem liquidez diária (se pode ser retirado quando quiser).</td>
          <td>Imposto de renda pela tabela regressiva, de 22,5% até 15% sobre o rendimento. Rende depois do 1º dia. Garantia do FGC até R$ 250 mil por CPF e por instituição, com limite global de R$ 1 milhão a cada quatro anos.</td>
        </tr>
      </tbody>
    </table>
  </div>

  <h3>A tabela regressiva do imposto, em palavras simples</h3>
  <p>Nas opções com imposto (Tesouro Selic, Tesouro Reserva e CDB), o governo cobra um percentual <strong>sobre o rendimento</strong>, não sobre o valor que você aplicou. Quanto mais tempo o dinheiro fica, menor o percentual. A regra vale desde 2005, na Lei nº 11.033/2004:</p>
  <div class="table-wrap">
    <table>
      <thead><tr><th>Tempo que o dinheiro fica aplicado</th><th>Imposto sobre o rendimento</th></tr></thead>
      <tbody>
        <tr><td>até 180 dias</td><td class="num">22,5%</td></tr>
        <tr><td>de 181 a 360 dias</td><td class="num">20%</td></tr>
        <tr><td>de 361 a 720 dias</td><td class="num">17,5%</td></tr>
        <tr><td>acima de 720 dias</td><td class="num">15%</td></tr>
      </tbody>
    </table>
  </div>
  <p class="fine">Cada aporte tem o seu próprio prazo. Se você aplicou R$ 50 em janeiro e R$ 50 em junho, cada valor é contado separadamente. O imposto é descontado pela própria instituição quando você resgata. Também existe IOF nos primeiros 30 dias em alguns casos — por isso, para reserva de emergência, prefira opções com liquidez diária e deixe o dinheiro render mais de um mês.</p>
  <div class="callout warn"><p><strong>Não é recomendação.</strong> Este livro não indica banco, corretora ou título específico. Os dados acima são informativos, com a data da consulta, e servem para você comparar e perguntar. Decida com calma e, se puder, com orientação profissional.</p></div>

  <h3>Exercício de 5 minutos</h3>
  <p>Responda no papel:</p>
  <ol class="tight">
    <li>Qual dessas quatro opções existe hoje no aplicativo do meu banco?</li>
    <li>O dinheiro dela pode ser retirado em qualquer dia?</li>
    <li>Qual é a menor quantia que eu consigo aplicar no próximo mês?</li>
  </ol>
  <p class="fine">Use o <a href="#simulador">simulador</a> para ver quanto isso pode virar.</p>

  <div class="strip">
    <button class="btn done-btn" data-chapter="cap5" aria-pressed="false">Marcar capítulo como concluído</button>
  </div>
  <div class="navbtns">
    <a class="btn" href="#cap4">← Anterior: Reserva</a>
    <a class="btn primary" href="#cap6">Próximo: Curiosidade →</a>
  </div>
</section>

<section class="band alt" id="cap6">
  <p class="eyebrow">Capítulo 6</p>
  <h2 class="theme">Curiosidade</h2>
  <p class="lede">O que é inteligência artificial e como usar versões gratuitas.</p>

  <div class="story">
    <span class="tag">História de exemplo — personagem fictícia</span>
    <p><strong>Cíntia</strong>, 45 anos, é merendeira escolar. Ouviu falar em inteligência artificial e ficou com medo: “isso vai tirar meu emprego”. Um dia, tentou usar uma versão gratuita para escrever um pedido de aumento de carga horária. A resposta saiu pronta, educada, com o português certo. Ela corrigiu duas frases e entregou. Depois passou a usar também para explicar as tarefas de matemática do filho. Continuou com o mesmo emprego. Só ficou com mais tempo livre.</p>
  </div>

  <h3>A explicação</h3>
  <p class="leaf">Inteligência artificial, ou <strong>IA</strong>, é um programa de computador que aprendeu, a partir de muito texto e exemplo, a conversar com você e produzir respostas. É como um assistente muito lido, que nunca fica cansado — mas também nunca tem certeza absoluta.</p>
  <p>O tipo que você vai usar se chama <strong>chat</strong>: você escreve uma pergunta em português comum, de qualquer jeito, e ele responde em segundos.</p>
  <div class="callout"><p><strong>No seu dia a dia:</strong> é parecido com um estagiário novo, educado e rápido. Ele escreve bem, mas ainda não conhece a sua vida. Por isso você precisa explicar bem e conferir depois.</p></div>
  <p>Três coisas que a IA pode fazer por você de graça:</p>
  <ul class="tight">
    <li>Escrever e melhorar textos: carta, currículo, mensagem, legenda de foto.</li>
    <li>Explicar assuntos difíceis com palavras simples: “me explique isso como se eu tivesse 12 anos”.</li>
    <li>Criar ideias e resolver contas do dia a dia: lista de compras, planilha simples, ideias de renda extra.</li>
  </ul>
  <p>Três coisas que ela <strong>não</strong> faz bem:</p>
  <ul class="tight">
    <li>Não sabe o que aconteceu há poucos minutos, se não tiver uma busca na internet ligada.</li>
    <li>Não conhece a sua situação pessoal se você não contar.</li>
    <li>Às vezes inventa com confiança. Isso se chama “alucinação” e é tratado no <a href="#cap9">capítulo 9</a>.</li>
  </ul>
  <p class="fine">Nesta página não citamos nomes de aplicativos de inteligência artificial. As versões gratuitas mudam de regras com frequência, e várias delas passaram a pedir cadastro ou a limitar o uso diário. Procure um chat de IA gratuito de uma empresa conhecida, leia o que ele pede antes de criar conta e não informe dados pessoais.</p>

  <h3>Exercício de 5 minutos</h3>
  <p>Abra um chat de IA gratuito (veja as dicas de segurança no <a href="#cap9">capítulo 9</a>) e escreva exatamente isto:</p>
  <p class="prompt-text">Me explique, em palavras bem simples, o que é taxa de juros. Use um exemplo com dinheiro do dia a dia. No máximo cinco linhas.</p>
  <p class="fine">Se você não quiser usar nenhum aplicativo agora, escreva a resposta que você esperaria receber. Isso também é aprender.</p>

  <div class="strip">
    <button class="btn done-btn" data-chapter="cap6" aria-pressed="false">Marcar capítulo como concluído</button>
  </div>
  <div class="navbtns">
    <a class="btn" href="#cap5">← Anterior: Semente</a>
    <a class="btn primary" href="#cap7">Próximo: Conversa →</a>
  </div>
</section>

<section class="band" id="cap7">
  <p class="eyebrow">Capítulo 7</p>
  <h2 class="theme">Conversa</h2>
  <p class="lede">Como fazer bons pedidos à inteligência artificial.</p>

  <div class="story">
    <span class="tag">História de exemplo — personagem fictício</span>
    <p><strong>Vando</strong>, 31 anos, é pintor de parede. Pediu à IA: “currículo”. A resposta veio genérica, com palavras que não eram dele. Ele tentou de novo, explicando melhor: “faço pintura residencial há 8 anos, tenho curso de segurança do trabalho, quero trabalho em construtora, escreva simples e curto”. A resposta ficou boa na primeira leitura. Vando entendeu: o problema não era a IA, era o pedido curto demais.</p>
  </div>

  <h3>A explicação</h3>
  <p class="leaf">Quanto melhor o pedido, melhor a resposta. Isso é tudo. Não existe palavra mágica: existe informação. Quanto mais você conta, melhor fica.</p>
  <p>Um bom pedido tem cinco partes. Guarde esta lista, ela vale para quase tudo:</p>
  <ol class="steps">
    <li><strong>O que você quer.</strong> “Escreva um currículo”.</li>
    <li><strong>Para quem ou para quê.</strong> “Vou entregar numa construtora”.</li>
    <li><strong>O que você já tem.</strong> “8 anos pintando casas, curso de segurança do trabalho”.</li>
    <li><strong>Como você quer a resposta.</strong> “Em uma página, frases curtas, sem palavras difíceis”.</li>
    <li><strong>O que evitar.</strong> “Não invente experiência que eu não tenho”.</li>
  </ol>
  <p>E o passo mais importante, que quase ninguém faz: <strong>converse</strong>. Depois da resposta, diga “deixa mais curto”, “troca essa palavra”, “ficou bom, mas muda o começo”. A IA aceita ajustes, quantas vezes você quiser.</p>
  <div class="callout"><p><strong>Se você não sabe como pedir</strong>, escreva assim: “Não sei explicar direito, mas eu quero ________”. Isso já basta para começar.</p></div>

  <h3>Exercício de 5 minutos</h3>
  <p>Escreva no papel cinco informações sobre você (o que faz, quanto tempo, o que sabe, o que quer). Guarde essa lista: ela vai servir no próximo capítulo, quando você pedir um currículo de verdade.</p>
  <p class="fine">Tem <a href="#pedidos">8 pedidos prontos</a> nesta página para você copiar.</p>

  <div class="strip">
    <button class="btn done-btn" data-chapter="cap7" aria-pressed="false">Marcar capítulo como concluído</button>
  </div>
  <div class="navbtns">
    <a class="btn" href="#cap6">← Anterior: Curiosidade</a>
    <a class="btn primary" href="#cap8">Próximo: Oportunidade →</a>
  </div>
</section>

<section class="band alt" id="cap8">
  <p class="eyebrow">Capítulo 8</p>
  <h2 class="theme">Oportunidade</h2>
  <p class="lede">Usar IA para currículo, estudos e renda extra.</p>

  <div class="story">
    <span class="tag">História de exemplo — personagem fictícia</span>
    <p><strong>Léa</strong>, 38 anos, vende bolos por encomenda. Ela não sabia fazer conta de lucro. Usando a IA, organizou tudo em três passos: listou os ingredientes, calculou o custo de cada bolo e definiu um preço. Também pediu ideias de mensagem de venda para WhatsApp. As vendas não triplicaram, mas ela parou de vender no prejuízo — e isso mudou o mês dela.</p>
  </div>

  <h3>A explicação</h3>
  <p class="leaf">A IA não entrega dinheiro. Ela devolve tempo e organiza o pensamento. Com tempo e organização, dá para procurar emprego melhor, estudar uma coisa nova ou melhorar um trabalho que já existe.</p>
  <p>Três usos que funcionam de verdade, para quem tem pouco tempo:</p>
  <ul class="tight">
    <li><strong>Currículo e entrevista.</strong> Peça para escrever seu currículo em linguagem simples e depois peça para você treinar as perguntas mais comuns de entrevista.</li>
    <li><strong>Estudos.</strong> Peça explicações mais fáceis, resumos, perguntas de treino e correção das suas respostas. Serve até para você terminar a escola.</li>
    <li><strong>Renda extra.</strong> Peça conta de custo e preço, ideias de serviço na sua região, textos de anúncio e uma lista de passos para começar. Lembre-se: ideia só vale quando você executa.</li>
  </ul>
  <div class="callout warn"><p><strong>Confira sempre.</strong> Peça contas duas vezes, de jeitos diferentes, e compare os resultados. IA errada em conta de preço faz você vender no prejuízo sem perceber.</p></div>
  <p class="fine">Quem quiser aprender mais sobre IA para o trabalho tem cursos gratuitos e com certificado — veja a lista de <a href="#cursos">cursos gratuitos</a> no fim desta página.</p>

  <h3>Exercício de 5 minutos</h3>
  <p>Copie um dos <a href="#pedidos">pedidos prontos</a> desta página, troque as informações pelas suas e envie. Se não puder usar a IA agora, escreva o pedido no papel. Escrever já é metade do caminho.</p>

  <div class="strip">
    <button class="btn done-btn" data-chapter="cap8" aria-pressed="false">Marcar capítulo como concluído</button>
  </div>
  <div class="navbtns">
    <a class="btn" href="#cap7">← Anterior: Conversa</a>
    <a class="btn primary" href="#cap9">Próximo: Proteção →</a>
  </div>
</section>

<section class="band" id="cap9">
  <p class="eyebrow">Capítulo 9</p>
  <h2 class="theme">Proteção</h2>
  <p class="lede">Golpes, pirâmides, dados pessoais e erros da IA.</p>

  <div class="story">
    <span class="tag">História de exemplo — personagem fictício</span>
    <p><strong>Seu Nelson</strong>, 62 anos, é porteiro. Recebeu uma mensagem de uma “plataforma de investimentos” que prometia <strong>10% ao mês</strong>. Ele quase depositou R$ 500. Antes, mostrou a mensagem para a filha. Ela reparou em dois sinais: pediam PIX para uma conta de pessoa física e havia pressa, “só hoje”. Era golpe. Seu Nelson guardou o dinheiro. Três meses depois, a tal plataforma não existia mais.</p>
  </div>

  <h3>A explicação — quatro armadilhas comuns</h3>
  <div class="card">
    <h4>1. Promessa de dinheiro fácil</h4>
    <p>Rendimento alto todo mês, garantido, sem risco, não existe. Se alguém garante, desconfie. Compare: as opções seguras deste livro rendem por volta da taxa básica de juros ao ano, não 10% ao mês.</p>
  </div>
  <div class="card">
    <h4>2. Pirâmide financeira</h4>
    <p>Funciona assim: quem entra depois paga quem entrou antes. No começo, alguns recebem. Quando param de entrar pessoas novas, tudo desaba e quem ficou por último perde. Sinais comuns: convite de amigo, “renda passiva”, urgência, exigência de trazer mais gente e pressão para não fazer perguntas.</p>
  </div>
  <div class="card">
    <h4>3. Coleta de dados pessoais</h4>
    <p>Nunca informe a ninguém: <strong>senha do banco</strong>, <strong>código recebido por SMS</strong>, <strong>número do cartão com o código de segurança</strong>, <strong>foto de documento</strong> e <strong>chave PIX de terceiros</strong>. Bancos não pedem senha por telefone, WhatsApp ou mensagem. Se pedirem, é golpe — desligue e ligue você mesmo para o número que está atrás do seu cartão.</p>
  </div>
  <div class="card">
    <h4>4. Erros da inteligência artificial</h4>
    <p>A IA pode inventar dados, leis, taxas e até citações. Pode também errar contas e usar uma informação desatualizada. Regra prática: <strong>tudo que envolve dinheiro, saúde, documento ou prazo, confira em um site oficial</strong> antes de decidir. A IA ajuda a entender; a conferência é sua.</p>
  </div>
  <p>Para saber se um site é oficial, procure o endereço terminado em <strong>.gov.br</strong> e desconfie de páginas com muitos anúncios e promessas grandes.</p>

  <h3>Exercício de 5 minutos</h3>
  <p>Escolha uma mensagem suspeita que você recebeu (ou que já viu alguém receber) e escreva ao lado quais sinais de golpe ela tem. Se ela tiver dois ou mais sinais, apague e bloqueie o contato.</p>

  <div class="strip">
    <button class="btn done-btn" data-chapter="cap9" aria-pressed="false">Marcar capítulo como concluído</button>
  </div>
  <div class="navbtns">
    <a class="btn" href="#cap8">← Anterior: Oportunidade</a>
    <a class="btn primary" href="#cap10">Próximo: Futuro →</a>
  </div>
</section>

<section class="band alt" id="cap10">
  <p class="eyebrow">Capítulo 10</p>
  <h2 class="theme">Futuro</h2>
  <p class="lede">Um plano simples de 30 dias.</p>

  <div class="story">
    <span class="tag">História de exemplo — personagem fictícia</span>
    <p><strong>Tainá</strong>, 26 anos, é recepcionista. Fez este plano de 30 dias e começou com R$ 5 por semana. No dia 30, olhou para trás e viu três coisas: sabia quanto gastava, tinha R$ 20 guardados e havia usado a IA para melhorar o currículo. Nada espetacular. Mas ela continuou, e continuar é o que faz diferença.</p>
  </div>

  <h3>A explicação</h3>
  <p class="leaf">Plano pequeno que você cumpre vale mais que plano grande que você abandona. Um passo por dia, do tamanho da sua vida.</p>
  <div class="table-wrap">
    <table>
      <thead><tr><th>Quando</th><th>O que fazer</th></tr></thead>
      <tbody>
        <tr><td><strong>Dias 1 a 5</strong></td><td>Anote tudo que entra e sai, todos os dias. Nada mais. Só anotar.</td></tr>
        <tr><td><strong>Dias 6 a 10</strong></td><td>Liste as dívidas e marque a que cobra mais juros. Ligue ou vá ao banco e pergunte sobre desconto.</td></tr>
        <tr><td><strong>Dias 11 a 15</strong></td><td>Escolha um valor para guardar, por menor que seja, e separe uma conta só para isso.</td></tr>
        <tr><td><strong>Dias 16 a 20</strong></td><td>Escolha onde guardar entre <a href="#cap5">as opções do capítulo 5</a> e faça a primeira aplicação — pode ser pequena.</td></tr>
        <tr><td><strong>Dias 21 a 25</strong></td><td>Use um dos <a href="#pedidos">pedidos prontos</a> para melhorar o currículo ou aprender algo que você quer.</td></tr>
        <tr><td><strong>Dias 26 a 30</strong></td><td>Revise: o que funcionou, o que foi difícil, o que você quer manter. Marque aqui os capítulos que você terminou.</td></tr>
      </tbody>
    </table>
  </div>
  <div class="callout success"><p><strong>Uma coisa por vez.</strong> Se você atrasar, continue de onde parou. Este plano não tem prazo para terminar, tem começo.</p></div>

  <h3>Exercício de 5 minutos</h3>
  <p>Escreva hoje no calendário do celular uma marca para cada cinco dias, começando amanhã. Nomeie assim: “Dia 5 — anotei tudo”. Isso é o seu plano começando.</p>

  <div class="strip">
    <button class="btn done-btn" data-chapter="cap10" aria-pressed="false">Marcar capítulo como concluído</button>
  </div>
  <div class="navbtns">
    <a class="btn" href="#cap9">← Anterior: Proteção</a>
    <a class="btn primary" href="#ferramentas">Ir para as ferramentas →</a>
  </div>
</section>

<section class="band" id="ferramentas">
  <h2>Ferramentas</h2>
  <p>Quatro coisas simples para usar agora, no celular. Nada é enviado para lugar nenhum: tudo é calculado aqui mesmo, na sua tela.</p>
</section>

<section class="band alt" id="simulador">
  <h3>Simulador de quanto você pode guardar</h3>
  <p>Coloque um valor mensal, um prazo e uma taxa ao ano. A conta aparece na hora.</p>
  <div class="grid cols-3">
    <label class="field">Quanto por mês (R$)<input type="number" id="sim-mensal" value="50" min="0" step="1" inputmode="numeric"></label>
    <label class="field">Por quantos meses<input type="number" id="sim-meses" value="12" min="1" max="600" step="1" inputmode="numeric"></label>
    <label class="field">Taxa ao ano (%)<input type="number" id="sim-taxa" value="11" min="0" max="100" step="0.1" inputmode="decimal">
      <span class="hint">Nenhum investimento é indicado aqui: é só o número que você digita.</span></label>
  </div>
  <div class="chips" role="group" aria-label="Atalhos de prazo">
    <button class="chip" data-meses="6">6 meses</button>
    <button class="chip" data-meses="12">1 ano</button>
    <button class="chip" data-meses="24">2 anos</button>
    <button class="chip" data-meses="60">5 anos</button>
  </div>
  <p class="result" id="sim-total" aria-live="polite">R$ 0,00<small> total ao fim do período</small></p>
  <p class="big" id="sim-detalhe">—</p>
  <div class="callout warn">
    <p><strong>É só uma simulação, sem garantia nenhuma.</strong> O valor mostrado é <strong>antes do imposto</strong> e antes de qualquer taxa. A taxa ao ano é apenas um número que você digita — nenhum investimento é indicado aqui. Rendimentos reais mudam todos os dias e podem ser menores. Use a <a href="#cap5">tabela regressiva</a> para estimar o imposto.</p>
  </div>
</section>

<section class="band" id="orcamento">
  <h3>Orçamento simples</h3>
  <p>Escreva a sua renda do mês e os gastos que você conhece. O que sobrar aparece embaixo.</p>
  <div class="grid cols-2">
    <label class="field">O que entra no mês (R$)<input type="number" id="orc-renda" value="1743" min="0" step="1" inputmode="numeric">
      <span class="hint">Se a renda muda, use uma média dos últimos meses.</span></label>
    <label class="field">O que sai no mês (R$)<input type="number" id="orc-gastos" value="1500" min="0" step="1" inputmode="numeric"></label>
  </div>
  <p class="result" id="orc-sobra" aria-live="polite">R$ 0,00<small> sobrando no mês</small></p>
  <p id="orc-mensagem" role="status">—</p>
  <div class="meter" aria-hidden="true"><span id="orc-barra" style="width:0%"></span></div>
  <p class="fine">A barra mostra quanto da sua renda está comprometida. Ela não é nota nem julgamento — é só um retrato do mês.</p>
</section>

<section class="band alt" id="pedidos">
  <h3>8 pedidos prontos para a IA</h3>
  <p>Toque em “Copiar” e cole no seu chat de inteligência artificial. Depois troque o que estiver entre colchetes pelas suas informações.</p>
  <div class="stack">
    <div class="word">
      <p class="prompt-text" id="p1">Escreva um currículo simples e curto para mim. Meu nome é [nome], moro em [cidade], trabalho como [profissão] há [tempo] e sei fazer [três coisas que você sabe]. Quero entregar em [tipo de empresa]. Use frases curtas, uma página, sem palavras difíceis e sem inventar experiências que eu não tenho.</p>
      <button class="btn" data-copy="p1">Copiar</button>
    </div>
    <div class="word">
      <p class="prompt-text" id="p2">Vou fazer uma entrevista de emprego para [vaga]. Me faça as 8 perguntas mais comuns, uma por vez. Espere a minha resposta antes de passar para a próxima e depois me diga o que eu poderia melhorar, de forma educada e direta.</p>
      <button class="btn" data-copy="p2">Copiar</button>
    </div>
    <div class="word">
      <p class="prompt-text" id="p3">Explique [assunto] como se eu tivesse 12 anos. Use um exemplo com dinheiro do dia a dia e, no fim, me faça 3 perguntas para ver se eu entendi.</p>
      <button class="btn" data-copy="p3">Copiar</button>
    </div>
    <div class="word">
      <p class="prompt-text" id="p4">Me ajude a montar uma planilha simples de gastos do mês. Liste as categorias mais comuns para alguém que ganha [valor] por mês e me mostre como preencher cada uma no celular.</p>
      <button class="btn" data-copy="p4">Copiar</button>
    </div>
    <div class="word">
      <p class="prompt-text" id="p5">Quero vender [produto ou serviço]. Meu gasto para produzir cada um é [valor]. Quero ganhar [valor] por unidade. Calcule o preço de venda considerando uma comissão de [x]% e me explique a conta passo a passo, mostrando onde pode haver erro.</p>
      <button class="btn" data-copy="p5">Copiar</button>
    </div>
    <div class="word">
      <p class="prompt-text" id="p6">Escreva uma mensagem curta e educada para o WhatsApp divulgando [produto ou serviço]. Meu público é [quem] e o preço é [valor]. Tom simples, sem exagero e sem promessa de resultado. Escreva três versões diferentes.</p>
      <button class="btn" data-copy="p6">Copiar</button>
    </div>
    <div class="word">
      <p class="prompt-text" id="p7">Recebi esta mensagem: “[cole a mensagem aqui]”. Me diga se ela tem sinais de golpe. Aponte cada sinal que encontrar e explique com palavras simples. Se não houver sinal claro, diga também.</p>
      <button class="btn" data-copy="p7">Copiar</button>
    </div>
    <div class="word">
      <p class="prompt-text" id="p8">Me ajude a montar um plano de 30 dias para [objetivo]. Divida em passos de 5 dias, com uma tarefa pequena por vez, que caiba em quem trabalha fora e tem pouco tempo e pouco dinheiro. No fim, me diga o primeiro passo de hoje.</p>
      <button class="btn" data-copy="p8">Copiar</button>
    </div>
  </div>
  <p class="status" id="copy-status" role="status">Toque em “Copiar” para levar o pedido para o seu chat de IA.</p>
  <div class="callout"><p><strong>Antes de enviar:</strong> não coloque senha, CPF, número de cartão nem dados de outras pessoas nesses pedidos. Não precisa.</p></div>
</section>

<section class="band" id="quiz">
  <h3>Teste rápido: por qual capítulo começar?</h3>
  <p>Quatro perguntas, sem nota e sem resposta errada. O resultado sugere um capítulo.</p>
  <div id="quiz-form">
    <div class="quiz-q">
      <p><strong>1. Você já anotou, alguma vez, quanto ganha e quanto gasta em um mês?</strong></p>
      <div class="chips" role="group" aria-label="Pergunta 1">
        <button class="chip" data-q="1" data-v="a" aria-pressed="false">Nunca</button>
        <button class="chip" data-q="1" data-v="b" aria-pressed="false">Às vezes</button>
        <button class="chip" data-q="1" data-v="c" aria-pressed="false">Sim, todo mês</button>
      </div>
    </div>
    <div class="quiz-q">
      <p><strong>2. Você tem dívida atrasada ou com juros altos hoje?</strong></p>
      <div class="chips" role="group" aria-label="Pergunta 2">
        <button class="chip" data-q="2" data-v="a" aria-pressed="false">Sim, e me aperta</button>
        <button class="chip" data-q="2" data-v="b" aria-pressed="false">Tenho parcelas, mas em dia</button>
        <button class="chip" data-q="2" data-v="c" aria-pressed="false">Não tenho</button>
      </div>
    </div>
    <div class="quiz-q">
      <p><strong>3. Você tem algum dinheiro guardado para imprevistos?</strong></p>
      <div class="chips" role="group" aria-label="Pergunta 3">
        <button class="chip" data-q="3" data-v="a" aria-pressed="false">Nada</button>
        <button class="chip" data-q="3" data-v="b" aria-pressed="false">Um pouco</button>
        <button class="chip" data-q="3" data-v="c" aria-pressed="false">Sim, alguns meses de gastos</button>
      </div>
    </div>
    <div class="quiz-q">
      <p><strong>4. Você já usou inteligência artificial alguma vez?</strong></p>
      <div class="chips" role="group" aria-label="Pergunta 4">
        <button class="chip" data-q="4" data-v="a" aria-pressed="false">Nunca</button>
        <button class="chip" data-q="4" data-v="b" aria-pressed="false">Uma ou duas vezes</button>
        <button class="chip" data-q="4" data-v="c" aria-pressed="false">Uso com frequência</button>
      </div>
    </div>
  </div>
  <p class="result" id="quiz-resultado" aria-live="polite">Responda as quatro perguntas<small> sem pressa</small></p>
  <p id="quiz-sugestao">A sugestão aparece aqui.</p>
  <div class="strip"><button class="btn" id="quiz-limpar">Começar de novo</button></div>
</section>

<section class="band alt" id="glossario">
  <h3>Glossário em palavras simples</h3>
  <div class="stack">
    <div class="word"><p><strong>Rendimento</strong> — o dinheiro extra que o seu dinheiro ganha com o tempo. Se você guardou R$ 100 e virou R$ 105, o rendimento foi R$ 5.</p></div>
    <div class="word"><p><strong>Juros</strong> — o preço do dinheiro emprestado. Funciona dos dois lados: você paga quando atrasa uma conta e recebe quando empresta seu dinheiro a um banco ou ao governo.</p></div>
    <div class="word"><p><strong>Taxa Selic</strong> — a taxa básica de juros do Brasil, definida pelo Banco Central. Ela serve de referência para quase tudo: quando ela sobe, os rendimentos sobem e as dívidas ficam mais caras.</p></div>
    <div class="word"><p><strong>Liquidez</strong> — a rapidez para tirar o dinheiro. Liquidez diária significa que você pode resgatar em qualquer dia útil. “Liquidez imediata” significa a qualquer hora.</p></div>
    <div class="word"><p><strong>Reserva de emergência</strong> — o dinheiro guardado só para imprevisto, em lugar seguro e de resgate rápido.</p></div>
    <div class="word"><p><strong>Imposto de renda na renda fixa</strong> — um percentual que o governo cobra sobre o rendimento. Quanto mais tempo o dinheiro fica aplicado, menor o percentual.</p></div>
    <div class="word"><p><strong>FGC</strong> — Fundo Garantidor de Créditos. Uma proteção que devolve o dinheiro se o banco de um CDB ou de uma poupança quebrar, até R$ 250 mil por CPF e por instituição, com limite global de R$ 1 milhão a cada quatro anos. Títulos do Tesouro não têm FGC: têm a garantia do Tesouro Nacional.</p></div>
    <div class="word"><p><strong>CDB</strong> — Certificado de Depósito Bancário. Você empresta dinheiro a um banco e ele devolve com juros.</p></div>
    <div class="word"><p><strong>Taxa de custódia</strong> — uma taxa pequena que a B3 cobra para guardar os seus títulos do Tesouro. É de 0,2% ao ano e não é cobrada em posições do Tesouro Selic de até R$ 10.000.</p></div>
    <div class="word"><p><strong>Inteligência artificial (IA)</strong> — programa de computador que aprendeu com muitos textos e exemplos e conversa com você, respondendo pedidos em português comum.</p></div>
    <div class="word"><p><strong>Pedido (ou prompt)</strong> — o texto que você escreve para a IA. Quanto mais claro, melhor a resposta.</p></div>
    <div class="word"><p><strong>Alucinação</strong> — quando a IA inventa uma informação e apresenta como se fosse verdade. Por isso, confira sempre em fonte oficial.</p></div>
    <div class="word"><p><strong>Pirâmide financeira</strong> — esquema em que o dinheiro de quem entra depois é usado para pagar quem entrou antes. Ele sempre acaba, e quem ficou por último perde.</p></div>
    <div class="word"><p><strong>PIX</strong> — transferência instantânea de dinheiro do Banco Central, feita pelo aplicativo do banco. Nunca envie PIX para pessoas que você não conhece, mesmo que a promessa seja boa.</p></div>
  </div>
</section>

<section class="band" id="cursos">
  <h3>Cursos gratuitos e oficiais</h3>
  <p>Se você quiser aprender mais, de graça, com certificado e sem conversa de vendedor, estes lugares são públicos ou de instituições conhecidas. Links conferidos em 28 de dezembro de 2026.</p>
  <div class="grid cols-2">
    <div class="card">
      <h4>Banco Central do Brasil</h4>
      <p>Cursos de educação financeira, incluindo “Gestão de Finanças Pessoais” (20 horas) e “Educação Financeira Pessoal” (40 horas), abertos a qualquer pessoa e com certificado.</p>
      <p><a href="https://www.bcb.gov.br/cidadaniafinanceira/cursos">Página de cursos do Banco Central</a></p>
    </div>
    <div class="card">
      <h4>Escola Virtual de Governo (EV.G)</h4>
      <p>Plataforma de cursos gratuitos do governo federal, aberta a cidadãos. Vale procurar o curso “Educação Financeira Pessoal”, feito em parceria com o Banco Central.</p>
      <p><a href="https://www.escolavirtual.gov.br/">Escola Virtual de Governo</a></p>
    </div>
    <div class="card">
      <h4>Fundação Bradesco — Escola Virtual</h4>
      <p>Cursos gratuitos de finanças pessoais e de informática. A plataforma costuma oferecer cursos de inteligência artificial aplicada ao trabalho; a oferta muda com o tempo, então veja a lista atual no site.</p>
      <p><a href="https://www.ev.org.br/">Escola Virtual da Fundação Bradesco</a></p>
    </div>
    <div class="card">
      <h4>Sebrae</h4>
      <p>Cursos online gratuitos de finanças, precificação e vendas — úteis para quem tem ou quer começar um trabalho por conta própria. Alguns são feitos pelo WhatsApp.</p>
      <p><a href="https://loja.sebrae.com.br/cursos/cursos-online">Cursos online do Sebrae</a></p>
    </div>
  </div>
  <div class="callout"><p><strong>Duas dicas:</strong> desconfie de qualquer curso que peça pagamento, CPF ou senha no primeiro contato. E confira se o endereço termina em <strong>.gov.br</strong> ou é o site oficial da instituição.</p></div>
</section>

<section class="band alt" id="aviso">
  <h3>Aviso importante</h3>
  <div class="callout warn">
    <p>Todo o conteúdo desta página é <strong>educativo e informativo</strong>. Ele não é recomendação de investimento, não indica banco, corretora, título ou ação específica e <strong>não substitui a orientação de um profissional habilitado</strong>. Procure um profissional de confiança antes de tomar decisões que envolvam quantias importantes.</p>
  </div>
  <p>Nada aqui pede cadastro, CPF, senha, cartão ou dados bancários. Esta página não envia os seus números para nenhum lugar: os cálculos rodam no seu próprio aparelho. Os capítulos marcados como concluídos ficam salvos neste aparelho enquanto a página estiver aberta e são apagados quando ela é recarregada ou fechada.</p>
  <p>As taxas, regras e endereços citados foram consultados em <strong>28 de dezembro de 2026</strong>. Taxas mudam todos os dias e regras mudam por lei: confira os valores atuais nas fontes oficiais antes de decidir.</p>
  <p>Todos os personagens das histórias são <strong>fictícios</strong>, criados para exemplificar. Este livro não usa depoimentos reais, estatísticas inventadas nem promessas de resultado.</p>
</section>

<section class="band" id="fontes">
  <h3>Fontes oficiais consultadas</h3>
  <ol class="sources">
    <li><a href="https://www.in.gov.br/web/dou/-/decreto-n-13.219-de-23-de-dezembro-de-2026-752400372">Decreto nº 13.219, de 23 de dezembro de 2026</a> — salário mínimo de R$ 1.743,00 a partir de 1º de janeiro de 2027.</li>
    <li><a href="https://www.planalto.gov.br/ccivil_03/_ato2004-2006/2004/lei/l11033compilado.htm">Lei nº 11.033, de 21 de dezembro de 2004</a> — tabela regressiva do imposto de renda em aplicações financeiras.</li>
    <li><a href="https://www.tesourodireto.com.br/produtos/dados-sobre-titulos/rendimento-dos-titulos">Tesouro Direto — rendimento dos títulos</a> — taxas e valores mínimos consultados em 28/12/2026.</li>
    <li><a href="https://www.tesourodireto.com.br/tesouro-reserva">Tesouro Direto — Tesouro Reserva</a> — regras, liquidez e valor mínimo do título.</li>
    <li><a href="https://www.gov.br/tesouronacional/pt-br/noticias/tesouro-nacional-b3-e-bb-lancam-tesouro-reserva-com-operacao-24h-nos-7-dias-da-semana">Tesouro Nacional — lançamento do Tesouro Reserva</a>, 11 de maio de 2026.</li>
    <li><a href="https://tesourodireto.com.br/sobre-o-tesouro/regras-e-regulamento">Tesouro Direto — regras e regulamento</a> — taxa de custódia da B3 de 0,2% ao ano.</li>
    <li><a href="https://www.gov.br/investidor/pt-br/investir/tipos-de-investimentos/titulos-bancarios">Portal do Investidor — títulos bancários e poupança</a> — regras de rendimento da poupança.</li>
    <li><a href="https://fgc.org.br/sobre-garantia-fgc">FGC — sobre a garantia</a> — produtos cobertos e limite de R$ 250 mil.</li>
    <li><a href="https://www.bcb.gov.br/cidadaniafinanceira/cursos">Banco Central — cursos online</a> — cursos gratuitos de educação financeira.</li>
    <li><a href="https://www.escolavirtual.gov.br/">Escola Virtual de Governo</a> — cursos gratuitos abertos a qualquer cidadão.</li>
    <li><a href="https://www.ev.org.br/">Fundação Bradesco — Escola Virtual</a> — cursos gratuitos.</li>
    <li><a href="https://loja.sebrae.com.br/cursos/cursos-online">Sebrae — cursos online gratuitos</a>.</li>
  </ol>
</section>

<footer>
  <p><strong>Começar do Zero</strong> — material educativo, gratuito e sem cadastro.</p>
  <p>Não é recomendação de investimento e não substitui orientação profissional. Taxas e regras conferidas em 28/12/2026.</p>
</footer>

<script>
(function () {
  "use strict";

  /* ---------- capítulos concluídos ---------- */
  var CHAVES = ["cap1","cap2","cap3","cap4","cap5","cap6","cap7","cap8","cap9","cap10"];
  var feitos = [];
  var botoes = Array.prototype.slice.call(document.querySelectorAll(".done-btn"));
  var statusProgresso = document.getElementById("progress-status");

  function atualizarProgresso() {
    botoes.forEach(function (b) {
      var on = feitos.indexOf(b.dataset.chapter) !== -1;
      b.setAttribute("aria-pressed", on ? "true" : "false");
      b.textContent = on ? "Concluído ✓ (toque para desmarcar)" : "Marcar capítulo como concluído";
    });
    var n = feitos.length;
    var frase = n === 0
      ? "Você marcou 0 de 10 capítulos."
      : (n === CHAVES.length
          ? "Parabéns: você marcou os 10 capítulos como concluídos."
          : "Você marcou " + n + " de 10 capítulos como concluídos.");
    statusProgresso.textContent = frase;
  }

  botoes.forEach(function (b) {
    b.addEventListener("click", function () {
      var id = b.dataset.chapter;
      var i = feitos.indexOf(id);
      if (i === -1) { feitos.push(id); } else { feitos.splice(i, 1); }
      atualizarProgresso();
    });
  });

  /* ---------- ajuda: concluir capítulo pelo teclado ---------- */
  botoes.forEach(function (b) {
    b.addEventListener("keydown", function (ev) {
      if (ev.key === " " || ev.key === "Enter") {
        ev.preventDefault();
        b.click();
      }
    });
  });
  atualizarProgresso();

  /* ---------- formato de dinheiro ---------- */
  function real(v) {
    var s = Math.abs(v).toLocaleString("pt-BR", { minimumFractionDigits: 2, maximumFractionDigits: 2 });
    return (v < 0 ? "-R$ " : "R$ ") + s;
  }

  /* ---------- simulador ---------- */
  var elMensal = document.getElementById("sim-mensal");
  var elMeses = document.getElementById("sim-meses");
  var elTaxa = document.getElementById("sim-taxa");
  var elTotal = document.getElementById("sim-total");
  var elDetalhe = document.getElementById("sim-detalhe");
  var chipsMeses = Array.prototype.slice.call(document.querySelectorAll(".chip[data-meses]"));

  function simular() {
    var mensal = Math.max(0, parseFloat(elMensal.value) || 0);
    var meses = Math.max(0, Math.min(600, Math.round(parseFloat(elMeses.value) || 0)));
    var taxa = Math.max(0, parseFloat(elTaxa.value) || 0);

    var jurosMes = Math.pow(1 + taxa / 100, 1 / 12) - 1;
    var total = 0;
    var aplicado = mensal * meses;
    for (var i = 0; i < meses; i++) {
      total = (total + mensal) * (1 + jurosMes);
    }
    var rendimento = total - aplicado;

    var aliquota = 0;
    if (meses > 0) {
      var dias = meses * 30;
      aliquota = dias <= 180 ? 0.225 : (dias <= 360 ? 0.20 : (dias <= 720 ? 0.175 : 0.15));
    }
    var ir = rendimento > 0 ? rendimento * aliquota : 0;

    elTotal.innerHTML = real(total) + "<small> total ao fim do período, antes do imposto</small>";

    if (meses === 0) {
      elDetalhe.textContent = "Coloque um prazo em meses para ver a conta.";
      return;
    }
    elDetalhe.textContent =
      "Você teria colocado " + real(aplicado) + ". O rendimento estimado seria de " + real(rendimento) +
      ". Com o imposto estimado de " + real(ir) + " (" + (aliquota * 100).toFixed(1).replace(".", ",") + "% sobre o rendimento, pelo prazo de " +
      meses + " meses), sobraria cerca de " + real(total - ir) + ". Lembre: é uma simulação, sem garantia, e não inclui taxas.";
  }

  [elMensal, elMeses, elTaxa].forEach(function (el) {
    el.addEventListener("input", simular);
    el.addEventListener("change", simular);
  });
  chipsMeses.forEach(function (c) {
    c.addEventListener("click", function () {
      elMeses.value = c.dataset.meses;
      chipsMeses.forEach(function (o) { o.setAttribute("aria-pressed", o === c ? "true" : "false"); });
      simular();
    });
  });
  (function () {
    var padrao = "12";
    chipsMeses.forEach(function (o) { o.setAttribute("aria-pressed", o.dataset.meses === padrao ? "true" : "false"); });
  })();
  simular();

  /* ---------- orçamento ---------- */
  var elRenda = document.getElementById("orc-renda");
  var elGastos = document.getElementById("orc-gastos");
  var elSobra = document.getElementById("orc-sobra");
  var elMsg = document.getElementById("orc-mensagem");
  var elBarra = document.getElementById("orc-barra");
  var elMeter = elBarra.parentElement;

  function orcamento() {
    var renda = Math.max(0, parseFloat(elRenda.value) || 0);
    var gastos = Math.max(0, parseFloat(elGastos.value) || 0);
    var sobra = renda - gastos;
    elSobra.innerHTML = real(sobra) + "<small> sobrando no mês</small>";

    var uso = renda > 0 ? Math.min(100, (gastos / renda) * 100) : 100;
    elBarra.style.width = uso.toFixed(0) + "%";
    if (uso >= 100) { elMeter.classList.add("danger"); } else { elMeter.classList.remove("danger"); }

    var msg;
    if (renda <= 0) {
      msg = "Coloque primeiro o valor que entra por mês para ver a conta.";
    } else if (sobra < 0) {
      msg = "Faltaram " + real(-sobra) + " neste mês. Isso acontece com muita gente e não é vergonha nenhuma. Vale olhar as dívidas mais caras primeiro (capítulo 3) e escolher uma única despesa pequena para rever. Comece pequeno: uma conta por vez já muda o mês.";
    } else if (sobra === 0) {
      msg = "Você fechou o mês no zero, sem dívida nova. Já é uma vitória. Se quiser guardar um pouco, escolha um valor bem pequeno, como R$ 5 por semana (capítulo 4).";
    } else if (sobra < renda * 0.1) {
      msg = "Sobraram " + real(sobra) + ". Que bom que sobrou alguma coisa. Guarde uma parte disso, mesmo que seja R$ 1, antes que o mês consuma (capítulo 4).";
    } else {
      msg = "Sobraram " + real(sobra) + " neste mês. Você tem espaço para guardar uma parte todos os meses. Combine uma quantia fixa no dia do recebimento (capítulo 4) e veja no simulador quanto isso pode virar.";
    }
    elMsg.textContent = msg;
  }

  [elRenda, elGastos].forEach(function (el) {
    el.addEventListener("input", orcamento);
    el.addEventListener("change", orcamento);
  });
  orcamento();

  /* ---------- copiar pedidos ---------- */
  var copyStatus = document.getElementById("copy-status");

  function textoDe(id) {
    var el = document.getElementById(id);
    return el ? el.textContent.replace(/\s+/g, " ").trim() : "";
  }
  function avisoCopia(msg) { copyStatus.textContent = msg; }

  function copiar(id) {
    var texto = textoDe(id);
    function ok() { avisoCopia("Pedido copiado. Agora é só colar no seu chat de inteligência artificial."); }
    function falhou() { avisoCopia("Não foi possível copiar automaticamente. Selecione o texto do pedido com o dedo e escolha “copiar”."); }

    if (navigator.clipboard && navigator.clipboard.writeText) {
      navigator.clipboard.writeText(texto).then(ok, function () { copiaAntiga(texto, ok, falhou); });
    } else {
      copiaAntiga(texto, ok, falhou);
    }
  }
  function copiaAntiga(texto, ok, falhou) {
    try {
      var area = document.createElement("textarea");
      area.value = texto;
      area.setAttribute("readonly", "");
      area.style.position = "fixed";
      area.style.top = "-1000px";
      document.body.appendChild(area);
      area.select();
      area.setSelectionRange(0, texto.length);
      var deu = document.execCommand("copy");
      document.body.removeChild(area);
      if (deu) { ok(); } else { falhou(); }
    } catch (e) { falhou(); }
  }

  Array.prototype.slice.call(document.querySelectorAll("[data-copy]")).forEach(function (b) {
    b.addEventListener("click", function () { copiar(b.dataset.copy); });
  });

  /* ---------- quiz ---------- */
  var respostas = {};
  var resultado = document.getElementById("quiz-resultado");
  var sugestao = document.getElementById("quiz-sugestao");
  var chipsQuiz = Array.prototype.slice.call(document.querySelectorAll(".chip[data-q]"));

  var SUGESTOES = {
    "1a": ["cap2", "Clareza", "Você ainda não anota o que entra e o que sai. O capítulo 2 mostra como começar em cinco minutos, sem planilha."],
    "1b": ["cap2", "Clareza", "Anotar às vezes já é um bom começo. O capítulo 2 ajuda a transformar isso em hábito simples."],
    "1c": ["cap3", "Respiro", "Você já anota com constância. O próximo passo útil é olhar as dívidas caras, no capítulo 3."],
    "2a": ["cap3", "Respiro", "Dívida de juros altos aperta o mês. Comece pelo capítulo 3, que trata disso antes de qualquer investimento."],
    "2b": ["cap4", "Reserva", "Suas parcelas estão em dia. Agora vale montar a reserva de imprevistos, no capítulo 4."],
    "2c": ["cap4", "Reserva", "Sem dívidas, o caminho é guardar. O capítulo 4 começa com o menor valor possível."],
    "3a": ["cap4", "Reserva", "Sem dinheiro guardado, qualquer imprevisto vira dívida. Comece pelo capítulo 4 — mesmo que seja R$ 1."],
    "3b": ["cap5", "Semente", "Você já tem um pé de reserva. O capítulo 5 compara onde guardar, com imposto e garantia."],
    "3c": ["cap5", "Semente", "Sua reserva já está formada. O capítulo 5 ajuda a entender rendimento, imposto e garantia."],
    "4a": ["cap6", "Curiosidade", "Você nunca usou IA. O capítulo 6 explica o que é, com exemplos do dia a dia e sem termos difíceis."],
    "4b": ["cap7", "Conversa", "Você já experimentou a IA. O capítulo 7 ensina a pedir melhor e conseguir respostas úteis."],
    "4c": ["cap8", "Oportunidade", "Você já usa IA no dia a dia. O capítulo 8 mostra como aplicar isso em currículo, estudo e renda extra."]
  };

  function escolherChave(rs) {
    if (rs["2"] === "a") return "2a";
    if (rs["3"] === "a") return "3a";
    if (rs["1"] === "a" || rs["1"] === "b") return "1a";
    if (rs["1"] === "c" && rs["2"] !== "a" && rs["3"] !== "c") return "3b";
    if (rs["4"] === "a") return "4a";
    if (rs["4"] === "b") return "4b";
    return "4c";
  }

  function atualizarQuiz() {
    chipsQuiz.forEach(function (c) {
      c.setAttribute("aria-pressed", respostas[c.dataset.q] === c.dataset.v ? "true" : "false");
    });
    var total = Object.keys(respostas).length;
    if (total < 4) {
      resultado.innerHTML = "Responda as quatro perguntas<small> faltam " + (4 - total) + "</small>";
      sugestao.textContent = total === 0 ? "A sugestão aparece aqui." : "Falta pouco: responda as que restam.";
      return;
    }
    var s = SUGESTOES[escolherChave(respostas)];
    resultado.innerHTML = "Comece pelo capítulo " + s[0].replace("cap", "") + "<small> " + s[1] + "</small>";
    sugestao.innerHTML = s[2] + ' <a href="#' + s[0] + '">Ir para o capítulo agora</a>.';
  }

  chipsQuiz.forEach(function (c) {
    c.addEventListener("click", function () {
      respostas[c.dataset.q] = c.dataset.v;
      atualizarQuiz();
    });
  });
  document.getElementById("quiz-limpar").addEventListener("click", function () {
    respostas = {};
    atualizarQuiz();
  });
  atualizarQuiz();
})();
</script>
</body>
</html>
