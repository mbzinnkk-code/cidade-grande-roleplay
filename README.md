<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Cidade Grande Roleplay — Regras & Chat</title>
  <link rel="stylesheet" href="styles.css" />
</head>
<body>
  <header class="site-header">
    <div class="container header-inner">
      <a class="brand" href="#">Cidade Grande Roleplay</a>
      <nav class="main-nav" aria-label="Navegação principal">
        <a href="#gerais">Regras</a>
        <a href="#rp">RP</a>
        <a href="#definicoes">Definições</a>
        <a href="#denuncias">Denúncias</a>
        <a href="#sancoes">Sanções</a>
        <a href="#faq">FAQ</a>
        <a href="#contato">Contato</a>
      </nav>

      <div class="header-actions">
        <button id="open-settings" title="Configurações">⚙</button>
      </div>
      <button class="menu-toggle" aria-label="Abrir menu">☰</button>
    </div>
  </header>

  <main class="container grid-layout">
    <article class="rules">
      <section id="gerais" class="rule-section">
        <h2>Regras Gerais</h2>
        <p>As regras aplicam-se a todos os ambientes oficiais (servidor, Discord, fórum).</p>
        <ol>
          <li>Respeito entre jogadores — sem ofensas, discriminação ou assédio.</li>
          <li>Proibido uso de cheats, mods ou exploits.</li>
          <li>Sem divulgação de dados pessoais (doxxing).</li>
          <li>Spam e publicidade não autorizada são proibidos.</li>
          <li>Siga as orientações da staff; apelos aceitos via canal apropriado.</li>
        </ol>
      </section>

      <section id="rp" class="rule-section">
        <h2>Regras de RP</h2>
        <p>Mantenha a imersão e evite ações que prejudiquem o RP de outros.</p>
        <ul>
          <li>Sem metagaming nem powergaming.</li>
          <li>Não force mortes ou perdas sem contexto RP adequado.</li>
          <li>Use canais privados para conversas OOC.</li>
        </ul>
      </section>

      <section id="definicoes" class="rule-section">
        <h2>Definições</h2>
        <dl>
          <dt>Metagaming</dt><dd>Usar informação que o personagem não possui.</dd>
          <dt>Powergaming</dt><dd>Executar ações que não deixam chance de defesa.</dd>
          <dt>Doxxing</dt><dd>Divulgação de dados pessoais — ban permanente.</dd>
        </dl>
      </section>

      <section id="denuncias" class="rule-section">
        <h2>Denúncias & Apelos</h2>
        <p>Reúna provas (prints, gravações) e abra ticket em canal de suporte.</p>
        <pre class="report-template">
Resumo:
Jogador(s):
Data/hora:
Descrição:
Evidências: (links/prints)
        </pre>
      </section>

      <section id="sancoes" class="rule-section">
        <h2>Penalidades</h2>
        <p>As sanções são aplicadas conforme gravidade e histórico: aviso, suspensão, ban.</p>
      </section>

      <section id="faq" class="rule-section">
        <h2>FAQ</h2>
        <div class="faq-item">
          <button class="faq-toggle" aria-expanded="false">Como apelar?</button>
          <div class="faq-body" hidden>Abra um ticket e anexe evidências claras.</div>
        </div>
      </section>

      <section id="contato" class="rule-section">
        <h2>Contato</h2>
        <p>Canal de suporte: #suporte — Staff: Cidade Grande Roleplay</p>
      </section>
    </article>

    <aside class="chat-panel" aria-label="Chat público">
      <div class="chat-header">
        <div>
          <h3>Chat Público</h3>
          <div class="chat-sub">Use apelido real ou temporário; respeite as regras.</div>
        </div>
        <div class="chat-controls">
          <button id="btn-toggle-chat" title="Minimizar">−</button>
        </div>
      </div>

      <div class="chat-main">
        <div class="chat-left">
          <div class="chat-join">
            <input id="nick" placeholder="Seu apelido" maxlength="24" />
            <input id="admin-token" placeholder="Token admin (opcional)" type="password" />
            <button id="set-nick">Entrar</button>
            <div id="connection-status" class="status offline">Status: offline</div>
          </div>

          <div id="messages" class="messages" aria-live="polite"></div>

          <form id="chat-form" class="chat-form" autocomplete="off">
            <input id="message-input" type="text" placeholder="Digite sua mensagem..." maxlength="800" />
            <button type="submit">Enviar</button>
          </form>

          <div class="chat-footer">
            <small>Sem servidor: chat local (apenas neste navegador). Com servidor configurado: chat em tempo real.</small>
            <div id="typing-indicator" class="typing" hidden></div>
          </div>
        </div>

        <div class="chat-right">
          <div class="users-box">
            <h4>Online (<span id="user-count">0</span>)</h4>
            <ul id="user-list"></ul>
          </div>

          <div class="moderation-box" hidden id="mod-box">
            <h4>Moderação</h4>
            <small>Com token admin ativo</small>
            <div class="mod-actions">
              <input id="target-nick" placeholder="Apelido alvo" />
              <input id="duration-min" placeholder="Minutos (mute)" type="number" min="1" />
              <button id="btn-mute">Mute</button>
              <button id="btn-unmute">Unmute</button>
              <button id="btn-ban">Ban</button>
              <button id="btn-unban">Unban</button>
            </div>
          </div>
        </div>
      </div>
    </aside>
  </main>

  <footer class="site-footer">
    <div class="container">
      <p>&copy; <span id="year"></span> Cidade Grande Roleplay — Todos os direitos reservados.</p>
      <p class="small">Última atualização: <time id="last-updated">2025-11-09</time>.</p>
    </div>
  </footer>

  <script src="https://cdn.socket.io/4.7.2/socket.io.min.js"></script>
  <script src="script.js"></script>
</body>
</html>
