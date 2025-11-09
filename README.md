<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Cidade Grande Roleplay — Regras (cópia editável)</title>
  <style>
    :root{--bg:#0f1724;--card:#0b1220;--accent:#06b6d4;--muted:#94a3b8;color-scheme:dark}
    body{font-family:Inter, system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue', Arial;margin:0;background:linear-gradient(180deg,#071024 0%, #071429 60%);color:#e6eef6}
    header{padding:18px 24px;display:flex;align-items:center;gap:18px;border-bottom:1px solid rgba(255,255,255,0.03)}
    header h1{font-size:20px;margin:0}
    nav{display:flex;gap:10px;flex-wrap:wrap}
    .btn{background:transparent;border:1px solid rgba(255,255,255,0.06);padding:8px 12px;border-radius:8px;cursor:pointer}
    main{max-width:1100px;margin:28px auto;padding:18px}
    .card{background:linear-gradient(180deg,rgba(255,255,255,0.02),rgba(255,255,255,0.01));padding:18px;border-radius:12px;border:1px solid rgba(255,255,255,0.03)}
    .editable{min-height:300px;outline:none}
    .controls{display:flex;gap:8px;margin-bottom:12px}
    footer{max-width:1100px;margin:20px auto;color:var(--muted);font-size:13px}
    pre{white-space:pre-wrap}
  </style>
</head>
<body>
  <header>
    <img src="" alt="logo" style="width:44px;height:44px;border-radius:8px;background:linear-gradient(45deg,#0ea5a0,#7c3aed)">
    <div>
      <h1>CIDADE GRANDE ROLEPLAY — Regras (cópia editável)</h1>
      <nav aria-label="menu">
        <button class="btn" data-scroll="gerais">Regras Gerais</button>
        <button class="btn" data-scroll="faccoes">Facções</button>
        <button class="btn" data-scroll="discord">Regras Discord</button>
      </nav>
    </div>
  </header>
  <main>
    <div class="card">
      <div class="controls">
        <button id="toggleEdit" class="btn">Ativar edição</button>
        <button id="exportHtml" class="btn">Exportar como .html</button>
        <button id="copyMarkdown" class="btn">Copiar Markdown</button>
      </div>

      <div id="content" class="editable" contenteditable="false">
<!-- Conteúdo copiado (edite à vontade) -->
<h2 id="gerais">ROLEPLAY - RP</h2>
<ul>
<li><strong>REPRODUZIR SUA VIDA REAL DENTRO DA CIDADE.</strong></li>
</ul>
<p>Exemplo(s):</p>
<ul>
<li>ENCENAR UM MÉDICO;</li>
<li>ENCENAR UM POLICIAL;</li>
<li>ENCENAR UM BANDIDO;</li>
</ul>

<h3>ANTI-RP</h3>
<p>• NÃO PRATICAR A IMERSÃO NECESSÁRIA PARA DESENVOLVER O RP. TAMBÉM PODE SER CONSIDERADO ANTI-RP DESCUMPRIR QUALQUER DAS REGRAS DO SERVIDOR.</p>

<p>Exemplo(s):</p>
<ul>
<li>SAIR DO RP DO SEU PERSONAGEM;</li>
<li>MATAR ANTES DO TEMPO PERMITIDO EM PERSEGUIÇÃO;</li>
<li>NÃO FAZER O USO DE BINDS ANTES DE INICIAR UMA AÇÃO;</li>
</ul>

<h3>POWER GAMING - PWG</h3>
<p>• ABUSAR DA MECÂNICA DO JOGO EM BENEFÍCIO PRÓPRIO, REALIZANDO AÇÕES QUE NÃO FARIAM SENTIDO NA VIDA REAL.</p>

<p>Exemplo(s):</p>
<ul>
<li>CANCELAR ANIMAÇÃO;</li>
<li>RAMPAR COM QUALQUER VEÍCULO;</li>
<li>BUG DE P2; ETC;</li>
</ul>

<!-- mais conteúdo do site pode ser colado aqui; esta seção é totalmente editável -->

</div>
    </div>
  </main>

  <footer>
    Esta é uma cópia editável feita para você — use o botão "Exportar como .html" para baixar o arquivo com suas edições.
  </footer>

  <script>
    const content = document.getElementById('content');
    const toggle = document.getElementById('toggleEdit');
    const exportBtn = document.getElementById('exportHtml');
    const copyMd = document.getElementById('copyMarkdown');

    toggle.addEventListener('click', ()=>{
      const editable = content.getAttribute('contenteditable') === 'true';
      content.setAttribute('contenteditable', (!editable).toString());
      toggle.textContent = editable ? 'Ativar edição' : 'Desativar edição';
      if(!editable) content.focus();
    });

    exportBtn.addEventListener('click', ()=>{
      const blob = new Blob([`<!doctype html>` + '\n' + document.documentElement.outerHTML], {type:'text/html'});
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = 'cidade-grande-regras-copia-editavel.html';
      a.click();
      URL.revokeObjectURL(url);
    });

    copyMd.addEventListener('click', ()=>{
      const text = content.innerText;
      navigator.clipboard.writeText(text).then(()=>{
        alert('Conteúdo copiado como texto (Markdown simples).');
      }).catch(()=>alert('Não foi possível copiar para a área de transferência.'));
    });

    document.querySelectorAll('button[data-scroll]').forEach(b=>{
      b.addEventListener('click', ()=>{
        const id = b.getAttribute('data-scroll');
        const el = document.getElementById(id);
        if(el) el.scrollIntoView({behavior:'smooth'});
      })
    });
  </script>
</body>
</html>
