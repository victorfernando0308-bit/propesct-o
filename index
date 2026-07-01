<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Prospecção de Rota — Sorocaba</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@500;600;700&family=Inter:wght@400;500;600;700&display=swap');

  :root{
    --ink:#16202A;
    --paper:#F6F4EF;
    --card:#FFFFFF;
    --accent:#D97D3D;
    --accent-dark:#B8632A;
    --green:#3F6B5C;
    --green-bg:#E7EFEA;
    --red:#B44B3C;
    --red-bg:#F4E4E0;
    --line:#E4E0D6;
    --muted:#8A8378;
    --text:#2A2420;
    --blue-bg:#E7EEF4;
    --blue:#3E6A8C;
    --amber-bg:#F7EBD9;
    --amber:#B37B2C;
    --purple-bg:#EDE7F3;
    --purple:#6B4E9A;
  }
  *{box-sizing:border-box;}
  body{
    margin:0;
    background:var(--paper);
    color:var(--text);
    font-family:'Inter',sans-serif;
    -webkit-font-smoothing:antialiased;
  }
  #app{max-width:1400px;margin:0 auto;padding:20px 20px 90px;}

  /* ---------- Header ---------- */
  header{
    display:flex;
    align-items:center;
    justify-content:space-between;
    flex-wrap:wrap;
    gap:16px;
    margin-bottom:18px;
  }
  .brand{display:flex;align-items:center;gap:10px;}
  .brand svg{flex-shrink:0;}
  .brand h1{
    font-family:'Space Grotesk',sans-serif;
    font-size:22px;
    font-weight:700;
    margin:0;
    color:var(--ink);
    letter-spacing:-0.01em;
  }
  .brand .sub{font-size:12.5px;color:var(--muted);margin-top:1px;}

  .stats{display:flex;gap:10px;flex-wrap:wrap;}
  .stat{
    background:var(--card);
    border:1px solid var(--line);
    border-radius:10px;
    padding:8px 14px;
    min-width:82px;
    text-align:center;
  }
  .stat b{display:block;font-family:'Space Grotesk',sans-serif;font-size:19px;color:var(--ink);}
  .stat span{font-size:10.5px;color:var(--muted);text-transform:uppercase;letter-spacing:.04em;}

  /* ---------- Toolbar ---------- */
  .toolbar{
    display:flex;
    align-items:center;
    gap:10px;
    flex-wrap:wrap;
    background:var(--card);
    border:1px solid var(--line);
    border-radius:12px;
    padding:12px;
    margin-bottom:18px;
  }
  .toolbar input[type=text], .toolbar select{
    font-family:'Inter',sans-serif;
    font-size:13.5px;
    padding:8px 10px;
    border-radius:8px;
    border:1px solid var(--line);
    background:var(--paper);
    color:var(--text);
  }
  .toolbar input[type=text]{flex:1;min-width:160px;}
  .spacer{flex:1;}

  button{font-family:'Inter',sans-serif;cursor:pointer;}
  .btn{
    display:inline-flex;align-items:center;gap:6px;
    font-size:13.5px;font-weight:600;
    padding:8px 14px;border-radius:8px;border:1px solid transparent;
    background:var(--ink);color:#fff;
    transition:transform .08s ease, opacity .15s ease;
  }
  .btn:hover{opacity:.9;}
  .btn:active{transform:scale(.97);}
  .btn.secondary{background:var(--card);color:var(--text);border-color:var(--line);}
  .btn.accent{background:var(--accent);}
  .btn.accent:hover{background:var(--accent-dark);}
  .btn.ghost{background:transparent;color:var(--muted);border-color:var(--line);}
  .btn.danger{background:var(--red);color:#fff;}
  .btn.small{padding:5px 9px;font-size:12px;}
  .btn:disabled{opacity:.4;cursor:not-allowed;}

  .route-toggle.active{background:var(--accent);color:#fff;}

  /* ---------- Board ---------- */
  .board{
    display:flex;
    gap:14px;
    overflow-x:auto;
    padding-bottom:12px;
    scroll-snap-type:x proximity;
  }
  .column{
    flex:0 0 265px;
    scroll-snap-align:start;
    background:rgba(255,255,255,.5);
    border:1px solid var(--line);
    border-radius:12px;
    display:flex;flex-direction:column;
    max-height:calc(100vh - 230px);
    min-height:220px;
  }
  .col-head{
    padding:11px 12px 9px;
    border-bottom:2px solid var(--col-color, var(--line));
    display:flex;align-items:center;justify-content:space-between;
  }
  .col-head .name{font-family:'Space Grotesk',sans-serif;font-weight:600;font-size:13px;color:var(--ink);}
  .col-head .count{
    font-size:11.5px;font-weight:600;color:var(--muted);
    background:var(--paper);border-radius:20px;padding:1px 8px;
  }
  .col-body{padding:10px;display:flex;flex-direction:column;gap:9px;overflow-y:auto;}
  .col-empty{font-size:12px;color:var(--muted);text-align:center;padding:20px 6px;}

  /* ---------- Card ---------- */
  .card{
    background:var(--card);
    border:1px solid var(--line);
    border-radius:10px;
    padding:10px 11px 9px;
    position:relative;
    transition:box-shadow .12s ease;
  }
  .card:hover{box-shadow:0 3px 10px rgba(22,32,42,.08);}
  .card-top{display:flex;align-items:flex-start;justify-content:space-between;gap:6px;margin-bottom:6px;}
  .badge{
    font-size:10px;font-weight:600;text-transform:uppercase;letter-spacing:.03em;
    padding:2.5px 7px;border-radius:20px;
    background:var(--blue-bg);color:var(--blue);white-space:nowrap;
  }
  .card-name{font-family:'Space Grotesk',sans-serif;font-size:14.5px;font-weight:600;margin:0 0 3px;color:var(--ink);}
  .card-meta{font-size:12px;color:var(--muted);display:flex;align-items:center;gap:4px;margin-bottom:5px;}
  .card-signals{font-size:11.5px;color:var(--text);background:var(--paper);border-radius:6px;padding:5px 7px;margin-bottom:7px;line-height:1.35;max-height:52px;overflow:hidden;}
  .card-footer{display:flex;align-items:center;justify-content:space-between;gap:6px;margin-top:4px;}
  .days-badge{font-size:10.5px;font-weight:600;color:var(--muted);}
  .days-badge.warn{color:var(--accent-dark);}
  .card-actions{display:flex;gap:5px;}
  .icon-btn{
    width:26px;height:26px;border-radius:7px;border:1px solid var(--line);
    background:var(--card);display:flex;align-items:center;justify-content:center;
    color:var(--muted);
  }
  .icon-btn:hover{background:var(--paper);color:var(--ink);}
  .icon-btn.wa{color:var(--green);}
  .icon-btn.wa:hover{background:var(--green-bg);}
  .icon-btn.map{color:var(--blue);}
  .icon-btn.map:hover{background:var(--blue-bg);}

  .route-check{
    position:absolute;top:9px;right:9px;width:18px;height:18px;
    accent-color:var(--accent);cursor:pointer;
  }

  /* ---------- Route bar ---------- */
  .route-bar{
    position:fixed;left:0;right:0;bottom:0;
    background:var(--ink);color:#fff;
    display:flex;align-items:center;justify-content:center;gap:14px;
    padding:12px 16px;
    box-shadow:0 -4px 16px rgba(0,0,0,.15);
    z-index:40;
  }
  .route-bar.hidden{display:none;}
  .route-bar span{font-size:13.5px;font-weight:500;}

  /* ---------- Modal ---------- */
  .overlay{
    position:fixed;inset:0;background:rgba(22,32,42,.45);
    display:flex;align-items:center;justify-content:center;padding:16px;
    z-index:60;
  }
  .overlay.hidden{display:none;}
  .modal{
    background:var(--card);border-radius:14px;
    width:100%;max-width:480px;max-height:88vh;overflow-y:auto;
    padding:22px;
  }
  .modal h2{font-family:'Space Grotesk',sans-serif;font-size:18px;margin:0 0 16px;color:var(--ink);}
  .field{margin-bottom:13px;}
  .field label{display:block;font-size:12px;font-weight:600;color:var(--muted);margin-bottom:5px;text-transform:uppercase;letter-spacing:.03em;}
  .field input, .field select, .field textarea{
    width:100%;font-family:'Inter',sans-serif;font-size:14px;
    padding:9px 10px;border-radius:8px;border:1px solid var(--line);
    background:var(--paper);color:var(--text);
  }
  .field textarea{resize:vertical;min-height:56px;}
  .row2{display:grid;grid-template-columns:1fr 1fr;gap:10px;}
  .modal-actions{display:flex;justify-content:space-between;gap:8px;margin-top:18px;}
  .modal-actions .right{display:flex;gap:8px;}

  .tpl-block{margin-bottom:16px;}
  .tpl-block label{display:block;font-size:12.5px;font-weight:600;color:var(--ink);margin-bottom:5px;}
  .tpl-hint{font-size:11px;color:var(--muted);margin-bottom:16px;}

  .empty-state{
    text-align:center;padding:60px 20px;color:var(--muted);
  }
  .empty-state h3{font-family:'Space Grotesk',sans-serif;color:var(--ink);margin-bottom:6px;}

  /* ---------- Histórico / lembrete ---------- */
  .history-list{display:flex;flex-direction:column;gap:7px;max-height:190px;overflow-y:auto;
    background:var(--paper);border-radius:8px;padding:8px;}
  .history-item{background:var(--card);border:1px solid var(--line);border-radius:8px;padding:7px 9px;font-size:12.5px;line-height:1.4;}
  .history-item .h-top{display:flex;align-items:center;gap:6px;margin-bottom:3px;}
  .history-item .h-date{font-size:10.5px;color:var(--muted);font-weight:600;}
  .history-item .h-type{font-size:9.5px;font-weight:700;text-transform:uppercase;letter-spacing:.03em;padding:1.5px 6px;border-radius:20px;}
  .history-item .h-type.contato{background:var(--blue-bg);color:var(--blue);}
  .history-item .h-type.visita{background:var(--amber-bg);color:var(--amber);}
  .history-empty{font-size:12px;color:var(--muted);text-align:center;padding:12px 6px;}

  .reminder-badge{font-size:10px;font-weight:700;padding:2px 7px;border-radius:20px;background:var(--purple-bg);color:var(--purple);white-space:nowrap;}
  .reminder-badge.today{background:var(--amber-bg);color:var(--amber);}
  .reminder-badge.late{background:var(--red-bg);color:var(--red);}
  .card-reminder{margin-bottom:6px;}

  .icon-btn.log{color:var(--purple);}
  .icon-btn.log:hover{background:var(--purple-bg);}

  /* ---------- Simulador ---------- */
  .sim-result{background:var(--green-bg);border-radius:10px;padding:14px;margin-top:8px;}
  .sim-result .sim-row{display:flex;justify-content:space-between;align-items:baseline;font-size:13px;color:var(--text);margin-bottom:7px;}
  .sim-result .sim-row:last-child{margin-bottom:0;}
  .sim-result .sim-row b{font-family:'Space Grotesk',sans-serif;color:var(--green);font-size:16.5px;}

  /* ---------- Relatório ---------- */
  .report-textarea{width:100%;min-height:280px;font-family:'SFMono-Regular',Consolas,monospace;
    font-size:12.5px;line-height:1.55;padding:12px;border-radius:8px;border:1px solid var(--line);
    background:var(--paper);color:var(--text);resize:vertical;}
  .report-empty{font-size:13px;color:var(--muted);text-align:center;padding:30px 10px;}
  .report-hint-ok{font-size:11.5px;color:var(--green);margin-top:8px;display:none;}

  @media (max-width:640px){
    .column{flex:0 0 82vw;}
    .stats{width:100%;justify-content:space-between;}
    .stat{flex:1;min-width:0;padding:8px 6px;}
  }
</style>
</head>
<body>
<div id="app">
  <header>
    <div class="brand">
      <svg width="30" height="30" viewBox="0 0 30 30" fill="none">
        <circle cx="7" cy="22" r="2.6" fill="#D97D3D"/>
        <circle cx="16" cy="10" r="2.6" fill="#D97D3D"/>
        <circle cx="25" cy="20" r="2.6" fill="#16202A"/>
        <path d="M7 22 L16 10 L25 20" stroke="#D97D3D" stroke-width="1.6" stroke-dasharray="3 3" fill="none"/>
      </svg>
      <div>
        <h1>Prospecção de Rota</h1>
        <div class="sub">Máquinas de cartão · Sorocaba</div>
      </div>
    </div>
    <div class="stats" id="statsBar"></div>
  </header>

  <div class="toolbar">
    <input type="text" id="searchInput" placeholder="Buscar loja...">
    <select id="filterSegmento"><option value="">Todos os segmentos</option></select>
    <select id="filterBairro"><option value="">Todos os bairros</option></select>
    <div class="spacer"></div>
    <button class="btn ghost" id="btnTemplates">✎ Mensagens</button>
    <button class="btn ghost" id="btnSimulador">🧮 Simulador</button>
    <button class="btn ghost" id="btnRelatorio">📋 Relatório do dia</button>
    <button class="btn ghost" id="btnExport">⬇ Exportar CSV</button>
    <button class="btn secondary route-toggle" id="btnRouteMode">📍 Modo rota</button>
    <button class="btn accent" id="btnNewLead">+ Novo lead</button>
  </div>

  <div class="board" id="board"></div>
</div>

<div class="route-bar hidden" id="routeBar">
  <span id="routeCount">0 paradas selecionadas</span>
  <button class="btn accent small" id="btnOpenRoute">Abrir rota no Google Maps</button>
  <button class="btn ghost small" id="btnClearRoute" style="color:#fff;border-color:rgba(255,255,255,.3)">Limpar seleção</button>
</div>

<div class="overlay hidden" id="leadOverlay">
  <div class="modal">
    <h2 id="leadModalTitle">Novo lead</h2>
    <form id="leadForm">
      <input type="hidden" id="leadId">
      <div class="field">
        <label>Nome da loja</label>
        <input type="text" id="fNome" required placeholder="Ex: Boutique Elegance">
      </div>
      <div class="row2">
        <div class="field">
          <label>Segmento</label>
          <select id="fSegmento"></select>
        </div>
        <div class="field">
          <label>Bairro</label>
          <input type="text" id="fBairro" list="bairroList" placeholder="Ex: Rua da Penha">
          <datalist id="bairroList"></datalist>
        </div>
      </div>
      <div class="field">
        <label>Endereço completo (p/ rota no Maps)</label>
        <input type="text" id="fEndereco" placeholder="Rua, número, bairro, Sorocaba - SP">
      </div>
      <div class="field">
        <label>WhatsApp</label>
        <input type="text" id="fTelefone" placeholder="(15) 99999-9999">
      </div>
      <div class="field">
        <label>Status</label>
        <select id="fStatus"></select>
      </div>
      <div class="field">
        <label>Sinais de faturamento / observações</label>
        <textarea id="fSinais" placeholder="Ex: loja grande, 3 funcionários, 400+ avaliações no Google..."></textarea>
      </div>
      <div class="field">
        <label>Notas de contato</label>
        <textarea id="fNotas" placeholder="Histórico de conversas, combinados, etc."></textarea>
      </div>
      <div class="field">
        <label>Lembrete de retorno</label>
        <input type="date" id="fLembrete">
      </div>
      <div class="field" id="historyField" style="display:none;">
        <label>Histórico de contatos e visitas</label>
        <div class="history-list" id="historyList"></div>
      </div>
      <div class="modal-actions">
        <button type="button" class="btn danger" id="btnDeleteLead" style="display:none;">Excluir</button>
        <div class="right">
          <button type="button" class="btn secondary" id="btnCancelLead">Cancelar</button>
          <button type="submit" class="btn accent">Salvar</button>
        </div>
      </div>
    </form>
  </div>
</div>

<div class="overlay hidden" id="tplOverlay">
  <div class="modal">
    <h2>Modelos de mensagem</h2>
    <div class="tpl-hint">Use <code>{nome}</code> onde quiser inserir o nome da loja automaticamente.</div>
    <div class="tpl-block">
      <label>Primeiro contato</label>
      <textarea id="tplPrimeiro" rows="3"></textarea>
    </div>
    <div class="tpl-block">
      <label>Follow-up (sem resposta)</label>
      <textarea id="tplFollowup" rows="3"></textarea>
    </div>
    <div class="tpl-block">
      <label>Confirmação de visita</label>
      <textarea id="tplVisita" rows="3"></textarea>
    </div>
    <div class="modal-actions">
      <div></div>
      <div class="right">
        <button type="button" class="btn secondary" id="btnCancelTpl">Cancelar</button>
        <button type="button" class="btn accent" id="btnSaveTpl">Salvar</button>
      </div>
    </div>
  </div>
</div>

<div class="overlay hidden" id="logOverlay">
  <div class="modal">
    <h2 id="logModalTitle">Registrar contato</h2>
    <form id="logForm">
      <input type="hidden" id="logLeadId">
      <div class="field">
        <label>Tipo de registro</label>
        <select id="logTipo">
          <option value="contato">Contato (mensagem/ligação)</option>
          <option value="visita">Visita presencial</option>
        </select>
      </div>
      <div class="field">
        <label>Como foi?</label>
        <textarea id="logNota" required placeholder="Ex: Passei na loja, falei com o gerente. Ficou de decidir até sexta."></textarea>
      </div>
      <div class="field">
        <label>Atualizar status para</label>
        <select id="logStatus"></select>
      </div>
      <div class="field">
        <label>Lembrete de retorno (opcional)</label>
        <input type="date" id="logLembrete">
      </div>
      <div class="modal-actions">
        <div></div>
        <div class="right">
          <button type="button" class="btn secondary" id="btnCancelLog">Cancelar</button>
          <button type="submit" class="btn accent">Salvar registro</button>
        </div>
      </div>
    </form>
  </div>
</div>

<div class="overlay hidden" id="simOverlay">
  <div class="modal">
    <h2>Simulador de economia de taxa</h2>
    <div class="field">
      <label>Loja (opcional)</label>
      <select id="simLead"><option value="">— nenhuma —</option></select>
    </div>
    <div class="row2">
      <div class="field">
        <label>Faturamento mensal no cartão (R$)</label>
        <input type="number" id="simFaturamento" min="0" step="0.01" placeholder="Ex: 15000">
      </div>
      <div class="field">
        <label>Taxa atual (%)</label>
        <input type="number" id="simTaxaAtual" min="0" step="0.01" placeholder="Ex: 4,50">
      </div>
    </div>
    <div class="field">
      <label>Nossa taxa (%)</label>
      <input type="number" id="simTaxaNova" min="0" step="0.01" placeholder="Ex: 2,50">
    </div>
    <div class="sim-result" id="simResult" style="display:none;"></div>
    <div class="modal-actions">
      <div></div>
      <div class="right">
        <button type="button" class="btn secondary" id="btnCloseSim">Fechar</button>
        <button type="button" class="btn accent" id="btnSaveSim" style="display:none;">Salvar no lead</button>
      </div>
    </div>
  </div>
</div>

<div class="overlay hidden" id="reportOverlay">
  <div class="modal" style="max-width:560px;">
    <h2>Relatório do dia</h2>
    <div class="tpl-hint">Gerado a partir dos registros de contato/visita de hoje. Copie e cole na sua ferramenta oficial.</div>
    <textarea class="report-textarea" id="reportText" readonly></textarea>
    <div class="report-hint-ok" id="reportCopiedMsg">✓ Relatório copiado!</div>
    <div class="modal-actions">
      <div></div>
      <div class="right">
        <button type="button" class="btn secondary" id="btnCloseReport">Fechar</button>
        <button type="button" class="btn accent" id="btnCopyReport">📋 Copiar relatório</button>
      </div>
    </div>
  </div>
</div>

<script>
(function(){
  "use strict";

  const SEGMENTOS = ["Moda/Vestuário","Farmácia","Mercado/Supermercado","Pet Shop","Autopeças",
    "Óticas","Material de Construção","Eletrônicos/Celulares","Salão/Estética","Alimentação/Restaurante","Outro"];

  const BAIRROS_SUGERIDOS = ["Centro","Rua da Penha","Zona Norte (Itavuvu)","Campolim","Jardim Santa Cecília",
    "Vila Hortência","Éden","Vila Fiorita","Wanel Ville","Jardim Simus","Alto da Boa Vista","Zona Leste"];

  const STATUSES = [
    {id:"novo", label:"Novo lead", color:"#8A8378"},
    {id:"mensagem", label:"Mensagem enviada", color:"#3E6A8C"},
    {id:"respondeu", label:"Respondeu", color:"#6B4E9A"},
    {id:"visita_agendada", label:"Visita agendada", color:"#B37B2C"},
    {id:"visitado", label:"Visitado", color:"#3E6A8C"},
    {id:"proposta", label:"Proposta enviada", color:"#B37B2C"},
    {id:"fechado", label:"Fechado ✅", color:"#3F6B5C"},
    {id:"perdido", label:"Sem interesse ❌", color:"#B44B3C"}
  ];

  const DEFAULT_TEMPLATES = {
    primeiro: "Oi! Tudo bem? Vi a loja {nome} e queria te apresentar uma condição de taxa bem competitiva pra máquina de cartão, sem aluguel e com recebimento rápido. Posso te mandar os detalhes por aqui mesmo?",
    followup: "Oi! Passando pra saber se você chegou a ver minha mensagem sobre a máquina de cartão pra {nome}. Fico à disposição pra tirar dúvidas ou já agendar uma visita rápida 🙂",
    visita: "Perfeito! Vou passar aí na {nome} pra te mostrar a proposta com calma. Que horário fica melhor pra você hoje/amanhã?"
  };

  let state = {
    leads: [],
    templates: DEFAULT_TEMPLATES,
    routeMode: false,
    selectedRoute: new Set(),
    filters: {search:"", segmento:"", bairro:""}
  };

  const $ = (id) => document.getElementById(id);

  // ---------- Storage ----------
  function ensureLeadDefaults(lead){
    if(!Array.isArray(lead.historico)) lead.historico = [];
    if(lead.proximoContato === undefined) lead.proximoContato = null;
    return lead;
  }

  async function loadData(){
    try{
      const r = await window.storage.get('leads', false);
      state.leads = r && r.value ? JSON.parse(r.value).map(ensureLeadDefaults) : [];
    }catch(e){ state.leads = []; }
    try{
      const r = await window.storage.get('templates', false);
      state.templates = r && r.value ? JSON.parse(r.value) : DEFAULT_TEMPLATES;
    }catch(e){ state.templates = DEFAULT_TEMPLATES; }
  }
  async function saveLeads(){
    try{ await window.storage.set('leads', JSON.stringify(state.leads), false); }
    catch(e){ console.error('Erro ao salvar leads', e); }
  }
  async function saveTemplates(){
    try{ await window.storage.set('templates', JSON.stringify(state.templates), false); }
    catch(e){ console.error('Erro ao salvar modelos', e); }
  }

  // ---------- Utils ----------
  function uid(){ return 'l' + Date.now().toString(36) + Math.random().toString(36).slice(2,7); }
  function escapeHtml(s){
    return (s||"").replace(/[&<>"']/g, c => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
  }
  function daysSince(dateStr){
    if(!dateStr) return null;
    const diff = Date.now() - new Date(dateStr).getTime();
    return Math.floor(diff / 86400000);
  }
  function todayISO(){ return new Date().toISOString(); }
  function isoDateOnly(iso){ return (iso||"").slice(0,10); }
  function formatDateBR(iso){
    if(!iso) return "";
    const d = new Date(iso);
    return d.toLocaleDateString('pt-BR');
  }
  function formatDateTimeBR(iso){
    if(!iso) return "";
    const d = new Date(iso);
    return d.toLocaleDateString('pt-BR') + ' às ' + d.toLocaleTimeString('pt-BR',{hour:'2-digit',minute:'2-digit'});
  }
  function reminderBadgeHtml(lead){
    if(!lead.proximoContato) return '';
    const today = isoDateOnly(todayISO());
    const rem = isoDateOnly(lead.proximoContato);
    if(rem < today) return `<span class="reminder-badge late">🔔 Retorno atrasado</span>`;
    if(rem === today) return `<span class="reminder-badge today">🔔 Retornar hoje</span>`;
    return `<span class="reminder-badge">🔔 Retorno ${formatDateBR(lead.proximoContato)}</span>`;
  }
  function phoneDigits(p){ return (p||"").replace(/\D/g,""); }
  function waLink(lead){
    let digits = phoneDigits(lead.telefone);
    if(digits.length <= 11) digits = "55" + digits;
    return "https://wa.me/" + digits;
  }
  function waLinkWithText(lead, text){
    const msg = text.replace(/\{nome\}/g, lead.nome);
    return waLink(lead) + "?text=" + encodeURIComponent(msg);
  }
  function mapsSearchLink(lead){
    const q = encodeURIComponent((lead.endereco || lead.nome + ", " + (lead.bairro||"")) + ", Sorocaba - SP");
    return "https://www.google.com/maps/search/?api=1&query=" + q;
  }

  // ---------- Populate static selects ----------
  function populateStatics(){
    const segSel = $('fSegmento');
    SEGMENTOS.forEach(s => { const o=document.createElement('option'); o.value=s; o.textContent=s; segSel.appendChild(o); });

    const statusSel = $('fStatus');
    STATUSES.forEach(s => { const o=document.createElement('option'); o.value=s.id; o.textContent=s.label; statusSel.appendChild(o); });

    const filterSeg = $('filterSegmento');
    SEGMENTOS.forEach(s => { const o=document.createElement('option'); o.value=s; o.textContent=s; filterSeg.appendChild(o); });

    const bairroList = $('bairroList');
    BAIRROS_SUGERIDOS.forEach(b => { const o=document.createElement('option'); o.value=b; bairroList.appendChild(o); });
  }

  function refreshBairroFilter(){
    const sel = $('filterBairro');
    const current = sel.value;
    const bairros = Array.from(new Set(state.leads.map(l => l.bairro).filter(Boolean))).sort();
    sel.innerHTML = '<option value="">Todos os bairros</option>' +
      bairros.map(b => `<option value="${escapeHtml(b)}">${escapeHtml(b)}</option>`).join('');
    sel.value = current;
  }

  // ---------- Rendering ----------
  function renderStats(){
    const total = state.leads.length;
    const aguardando = state.leads.filter(l => l.status === 'mensagem').length;
    const visitasHoje = state.leads.filter(l => l.status === 'visita_agendada').length;
    const now = new Date();
    const fechadosMes = state.leads.filter(l => {
      if(l.status !== 'fechado' || !l.ultimoContato) return false;
      const d = new Date(l.ultimoContato);
      return d.getMonth() === now.getMonth() && d.getFullYear() === now.getFullYear();
    }).length;
    const hojeStr = isoDateOnly(todayISO());
    const lembretes = state.leads.filter(l => l.proximoContato && isoDateOnly(l.proximoContato) <= hojeStr).length;

    $('statsBar').innerHTML = `
      <div class="stat"><b>${total}</b><span>Leads</span></div>
      <div class="stat"><b>${aguardando}</b><span>Aguard. resp.</span></div>
      <div class="stat"><b>${visitasHoje}</b><span>Visitas p/ fazer</span></div>
      <div class="stat"><b>${lembretes}</b><span>🔔 Lembretes</span></div>
      <div class="stat"><b>${fechadosMes}</b><span>Fechados/mês</span></div>
    `;
  }

  function filteredLeads(){
    const {search, segmento, bairro} = state.filters;
    return state.leads.filter(l => {
      if(search && !l.nome.toLowerCase().includes(search.toLowerCase())) return false;
      if(segmento && l.segmento !== segmento) return false;
      if(bairro && l.bairro !== bairro) return false;
      return true;
    });
  }

  function cardHtml(lead){
    const d = daysSince(lead.ultimoContato || lead.dataCriacao);
    const warn = (d !== null && d >= 3 && lead.status !== 'fechado' && lead.status !== 'perdido');
    const seg = escapeHtml(lead.segmento || "Outro");
    const checked = state.selectedRoute.has(lead.id) ? 'checked' : '';

    return `
    <div class="card" data-id="${lead.id}">
      ${state.routeMode && lead.endereco ? `<input type="checkbox" class="route-check" data-route="${lead.id}" ${checked}>` : ''}
      <div class="card-top">
        <span class="badge">${seg}</span>
      </div>
      <h4 class="card-name">${escapeHtml(lead.nome)}</h4>
      ${lead.bairro ? `<div class="card-meta">📍 ${escapeHtml(lead.bairro)}</div>` : ''}
      ${reminderBadgeHtml(lead) ? `<div class="card-reminder">${reminderBadgeHtml(lead)}</div>` : ''}
      ${lead.sinais ? `<div class="card-signals">${escapeHtml(lead.sinais)}</div>` : ''}
      <div class="card-footer">
        <span class="days-badge ${warn ? 'warn' : ''}">${d !== null ? 'há '+d+'d' : ''}</span>
        <div class="card-actions">
          ${lead.telefone ? `<button class="icon-btn wa" data-wa="${lead.id}" title="WhatsApp">💬</button>` : ''}
          ${lead.endereco ? `<button class="icon-btn map" data-map="${lead.id}" title="Ver no Maps">🧭</button>` : ''}
          <button class="icon-btn log" data-log="${lead.id}" title="Registrar contato/visita">📝</button>
          <button class="icon-btn" data-edit="${lead.id}" title="Editar">✎</button>
        </div>
      </div>
    </div>`;
  }

  function renderBoard(){
    const list = filteredLeads();
    const board = $('board');

    if(state.leads.length === 0){
      board.innerHTML = `<div class="empty-state" style="width:100%;">
        <h3>Nenhum lead ainda</h3>
        <p>Clique em <b>+ Novo lead</b> para começar a montar sua carteira de prospecção em Sorocaba.</p>
      </div>`;
      return;
    }

    board.innerHTML = STATUSES.map(st => {
      const items = list.filter(l => l.status === st.id);
      return `
      <div class="column" style="--col-color:${st.color}">
        <div class="col-head">
          <span class="name">${st.label}</span>
          <span class="count">${items.length}</span>
        </div>
        <div class="col-body">
          ${items.length ? items.map(cardHtml).join('') : '<div class="col-empty">Sem leads aqui</div>'}
        </div>
      </div>`;
    }).join('');

    attachCardEvents();
  }

  function render(){
    renderStats();
    refreshBairroFilter();
    renderBoard();
    updateRouteBar();
  }

  // ---------- Card events ----------
  function attachCardEvents(){
    document.querySelectorAll('[data-wa]').forEach(btn => {
      btn.addEventListener('click', () => {
        const lead = state.leads.find(l => l.id === btn.dataset.wa);
        if(!lead) return;
        const tpl = lead.status === 'novo' ? state.templates.primeiro : state.templates.followup;
        window.open(waLinkWithText(lead, tpl), '_blank');
        lead.ultimoContato = todayISO();
        if(lead.status === 'novo') lead.status = 'mensagem';
        saveLeads(); render();
      });
    });
    document.querySelectorAll('[data-map]').forEach(btn => {
      btn.addEventListener('click', () => {
        const lead = state.leads.find(l => l.id === btn.dataset.map);
        if(lead) window.open(mapsSearchLink(lead), '_blank');
      });
    });
    document.querySelectorAll('[data-edit]').forEach(btn => {
      btn.addEventListener('click', () => openLeadModal(state.leads.find(l => l.id === btn.dataset.edit)));
    });
    document.querySelectorAll('[data-log]').forEach(btn => {
      btn.addEventListener('click', () => openLogModal(state.leads.find(l => l.id === btn.dataset.log)));
    });
    document.querySelectorAll('[data-route]').forEach(chk => {
      chk.addEventListener('change', () => {
        const id = chk.dataset.route;
        if(chk.checked) state.selectedRoute.add(id); else state.selectedRoute.delete(id);
        updateRouteBar();
      });
    });
  }

  // ---------- Route mode ----------
  function updateRouteBar(){
    const bar = $('routeBar');
    if(!state.routeMode || state.selectedRoute.size === 0){
      bar.classList.add('hidden');
      return;
    }
    bar.classList.remove('hidden');
    $('routeCount').textContent = state.selectedRoute.size + ' parada' + (state.selectedRoute.size>1?'s':'') + ' selecionada' + (state.selectedRoute.size>1?'s':'');
  }

  $('btnRouteMode').addEventListener('click', () => {
    state.routeMode = !state.routeMode;
    $('btnRouteMode').classList.toggle('active', state.routeMode);
    if(!state.routeMode) state.selectedRoute.clear();
    renderBoard(); updateRouteBar();
  });

  $('btnClearRoute').addEventListener('click', () => {
    state.selectedRoute.clear();
    renderBoard(); updateRouteBar();
  });

  $('btnOpenRoute').addEventListener('click', () => {
    const stops = state.leads.filter(l => state.selectedRoute.has(l.id) && l.endereco);
    if(stops.length === 0) return;
    const addr = (l) => encodeURIComponent(l.endereco + ", Sorocaba - SP");
    const destination = addr(stops[stops.length-1]);
    const waypoints = stops.slice(0, -1).map(addr).join('|');
    let url = `https://www.google.com/maps/dir/?api=1&destination=${destination}&travelmode=driving`;
    if(waypoints) url += `&waypoints=${waypoints}`;
    window.open(url, '_blank');
  });

  // ---------- Lead modal ----------
  function openLeadModal(lead){
    $('leadModalTitle').textContent = lead ? 'Editar lead' : 'Novo lead';
    $('leadId').value = lead ? lead.id : '';
    $('fNome').value = lead ? lead.nome : '';
    $('fSegmento').value = lead ? lead.segmento : SEGMENTOS[0];
    $('fBairro').value = lead ? (lead.bairro||'') : '';
    $('fEndereco').value = lead ? (lead.endereco||'') : '';
    $('fTelefone').value = lead ? (lead.telefone||'') : '';
    $('fStatus').value = lead ? lead.status : 'novo';
    $('fSinais').value = lead ? (lead.sinais||'') : '';
    $('fNotas').value = lead ? (lead.notas||'') : '';
    $('fLembrete').value = lead && lead.proximoContato ? isoDateOnly(lead.proximoContato) : '';
    $('btnDeleteLead').style.display = lead ? 'inline-flex' : 'none';
    renderHistoryList(lead);
    $('leadOverlay').classList.remove('hidden');
  }

  function renderHistoryList(lead){
    const field = $('historyField');
    const list = $('historyList');
    if(!lead || !lead.historico || lead.historico.length === 0){
      field.style.display = 'none';
      list.innerHTML = '';
      return;
    }
    field.style.display = 'block';
    const sorted = [...lead.historico].sort((a,b) => new Date(b.data) - new Date(a.data));
    list.innerHTML = sorted.map(h => `
      <div class="history-item">
        <div class="h-top">
          <span class="h-type ${h.tipo}">${h.tipo === 'visita' ? 'Visita' : 'Contato'}</span>
          <span class="h-date">${formatDateTimeBR(h.data)}</span>
        </div>
        <div>${escapeHtml(h.nota)}</div>
      </div>`).join('');
  }
  function closeLeadModal(){ $('leadOverlay').classList.add('hidden'); }

  $('btnNewLead').addEventListener('click', () => openLeadModal(null));
  $('btnCancelLead').addEventListener('click', closeLeadModal);
  $('leadOverlay').addEventListener('click', (e) => { if(e.target.id === 'leadOverlay') closeLeadModal(); });

  $('leadForm').addEventListener('submit', (e) => {
    e.preventDefault();
    const id = $('leadId').value;
    const data = {
      nome: $('fNome').value.trim(),
      segmento: $('fSegmento').value,
      bairro: $('fBairro').value.trim(),
      endereco: $('fEndereco').value.trim(),
      telefone: $('fTelefone').value.trim(),
      status: $('fStatus').value,
      sinais: $('fSinais').value.trim(),
      notas: $('fNotas').value.trim(),
      proximoContato: $('fLembrete').value ? new Date($('fLembrete').value + 'T09:00:00').toISOString() : null
    };
    if(!data.nome) return;

    if(id){
      const lead = state.leads.find(l => l.id === id);
      Object.assign(lead, data);
    } else {
      state.leads.push(ensureLeadDefaults(Object.assign({id: uid(), dataCriacao: todayISO(), ultimoContato: null}, data)));
    }
    saveLeads();
    closeLeadModal();
    render();
  });

  $('btnDeleteLead').addEventListener('click', () => {
    const id = $('leadId').value;
    if(!id) return;
    if(!confirm('Excluir este lead? Essa ação não pode ser desfeita.')) return;
    state.leads = state.leads.filter(l => l.id !== id);
    saveLeads();
    closeLeadModal();
    render();
  });

  // ---------- Registro rápido (histórico + lembrete) ----------
  function openLogModal(lead){
    if(!lead) return;
    $('logModalTitle').textContent = 'Registrar contato — ' + lead.nome;
    $('logLeadId').value = lead.id;
    $('logTipo').value = 'contato';
    $('logNota').value = '';
    $('logLembrete').value = '';
    const statusSel = $('logStatus');
    statusSel.innerHTML = '';
    STATUSES.forEach(s => { const o=document.createElement('option'); o.value=s.id; o.textContent=s.label; statusSel.appendChild(o); });
    statusSel.value = lead.status;
    $('logOverlay').classList.remove('hidden');
  }
  function closeLogModal(){ $('logOverlay').classList.add('hidden'); }

  $('btnCancelLog').addEventListener('click', closeLogModal);
  $('logOverlay').addEventListener('click', (e) => { if(e.target.id === 'logOverlay') closeLogModal(); });

  $('logForm').addEventListener('submit', (e) => {
    e.preventDefault();
    const lead = state.leads.find(l => l.id === $('logLeadId').value);
    if(!lead) return;
    const nota = $('logNota').value.trim();
    if(!nota) return;
    const tipo = $('logTipo').value;
    const now = todayISO();

    lead.historico.push({ id: uid(), data: now, tipo, nota });
    lead.ultimoContato = now;

    const novoStatus = $('logStatus').value;
    if(novoStatus) lead.status = novoStatus;

    const lembrete = $('logLembrete').value;
    lead.proximoContato = lembrete ? new Date(lembrete + 'T09:00:00').toISOString() : lead.proximoContato;

    saveLeads();
    closeLogModal();
    render();
  });

  // ---------- Templates modal ----------
  $('btnTemplates').addEventListener('click', () => {
    $('tplPrimeiro').value = state.templates.primeiro;
    $('tplFollowup').value = state.templates.followup;
    $('tplVisita').value = state.templates.visita;
    $('tplOverlay').classList.remove('hidden');
  });
  $('btnCancelTpl').addEventListener('click', () => $('tplOverlay').classList.add('hidden'));
  $('tplOverlay').addEventListener('click', (e) => { if(e.target.id === 'tplOverlay') $('tplOverlay').classList.add('hidden'); });
  $('btnSaveTpl').addEventListener('click', () => {
    state.templates = {
      primeiro: $('tplPrimeiro').value,
      followup: $('tplFollowup').value,
      visita: $('tplVisita').value
    };
    saveTemplates();
    $('tplOverlay').classList.add('hidden');
  });

  // ---------- Simulador de economia de taxa ----------
  function calcSim(){
    const fat = parseFloat($('simFaturamento').value) || 0;
    const taxaAtual = parseFloat($('simTaxaAtual').value) || 0;
    const taxaNova = parseFloat($('simTaxaNova').value) || 0;
    const box = $('simResult');
    const saveBtn = $('btnSaveSim');

    if(fat <= 0 || (taxaAtual <= 0 && taxaNova <= 0)){
      box.style.display = 'none';
      saveBtn.style.display = 'none';
      return null;
    }

    const custoAtual = fat * taxaAtual / 100;
    const custoNovo = fat * taxaNova / 100;
    const economiaMensal = custoAtual - custoNovo;
    const economiaAnual = economiaMensal * 12;
    const fmt = (v) => v.toLocaleString('pt-BR', {style:'currency', currency:'BRL'});

    box.style.display = 'block';
    box.innerHTML = `
      <div class="sim-row"><span>Custo atual/mês</span><b>${fmt(custoAtual)}</b></div>
      <div class="sim-row"><span>Custo com nossa taxa/mês</span><b>${fmt(custoNovo)}</b></div>
      <div class="sim-row"><span>Economia mensal</span><b>${fmt(economiaMensal)}</b></div>
      <div class="sim-row"><span>Economia em 12 meses</span><b>${fmt(economiaAnual)}</b></div>
    `;
    saveBtn.style.display = $('simLead').value ? 'inline-flex' : 'none';
    return {fat, taxaAtual, taxaNova, economiaMensal, economiaAnual, fmt};
  }

  ['simFaturamento','simTaxaAtual','simTaxaNova'].forEach(id => {
    $(id).addEventListener('input', calcSim);
  });
  $('simLead').addEventListener('change', calcSim);

  $('btnSimulador').addEventListener('click', () => {
    const sel = $('simLead');
    sel.innerHTML = '<option value="">— nenhuma —</option>' +
      state.leads.map(l => `<option value="${l.id}">${escapeHtml(l.nome)}</option>`).join('');
    $('simFaturamento').value = '';
    $('simTaxaAtual').value = '';
    $('simTaxaNova').value = '';
    $('simResult').style.display = 'none';
    $('btnSaveSim').style.display = 'none';
    $('simOverlay').classList.remove('hidden');
  });
  $('btnCloseSim').addEventListener('click', () => $('simOverlay').classList.add('hidden'));
  $('simOverlay').addEventListener('click', (e) => { if(e.target.id === 'simOverlay') $('simOverlay').classList.add('hidden'); });

  $('btnSaveSim').addEventListener('click', () => {
    const leadId = $('simLead').value;
    const lead = state.leads.find(l => l.id === leadId);
    const result = calcSim();
    if(!lead || !result) return;
    const nota = `Simulação de economia: taxa atual ${result.taxaAtual}% → nossa taxa ${result.taxaNova}% sobre ${result.fmt(result.fat)}/mês = economia de ${result.fmt(result.economiaMensal)}/mês (${result.fmt(result.economiaAnual)}/ano).`;
    lead.historico.push({id: uid(), data: todayISO(), tipo: 'contato', nota});
    saveLeads();
    render();
    $('simOverlay').classList.add('hidden');
  });

  // ---------- Relatório do dia ----------
  function buildDailyReport(){
    const hojeStr = isoDateOnly(todayISO());
    const entries = [];
    state.leads.forEach(lead => {
      (lead.historico || []).forEach(h => {
        if(isoDateOnly(h.data) === hojeStr){
          entries.push({lead, ...h});
        }
      });
    });
    entries.sort((a,b) => new Date(a.data) - new Date(b.data));

    if(entries.length === 0){
      return null;
    }

    const visitas = entries.filter(e => e.tipo === 'visita').length;
    const contatos = entries.filter(e => e.tipo === 'contato').length;
    const dataLabel = new Date().toLocaleDateString('pt-BR', {day:'2-digit', month:'2-digit', year:'numeric'});

    let txt = `Relatório de visitas e contatos — ${dataLabel}\n\n`;
    entries.forEach((e, i) => {
      const local = e.lead.endereco || e.lead.bairro || 'endereço não informado';
      txt += `${i+1}. ${e.lead.nome} — ${local}\n`;
      txt += `Tipo: ${e.tipo === 'visita' ? 'Visita presencial' : 'Contato'}\n`;
      txt += `Como foi: ${e.nota}\n\n`;
    });
    txt += `Total do dia: ${entries.length} registro(s) — ${visitas} visita(s), ${contatos} contato(s).`;
    return txt;
  }

  $('btnRelatorio').addEventListener('click', () => {
    const txt = buildDailyReport();
    $('reportCopiedMsg').style.display = 'none';
    $('reportText').value = txt || 'Nenhum registro hoje ainda.\n\nUse o botão 📝 nos cards de cada loja para registrar contatos e visitas ao longo do dia. Quando você registrar algo, o relatório aparece aqui pronto para copiar.';
    $('reportOverlay').classList.remove('hidden');
  });
  $('btnCloseReport').addEventListener('click', () => $('reportOverlay').classList.add('hidden'));
  $('reportOverlay').addEventListener('click', (e) => { if(e.target.id === 'reportOverlay') $('reportOverlay').classList.add('hidden'); });

  $('btnCopyReport').addEventListener('click', async () => {
    const text = $('reportText').value;
    try{
      await navigator.clipboard.writeText(text);
    }catch(e){
      $('reportText').select();
      document.execCommand('copy');
    }
    $('reportCopiedMsg').style.display = 'block';
    setTimeout(() => { $('reportCopiedMsg').style.display = 'none'; }, 2500);
  });

  // ---------- Filters ----------
  $('searchInput').addEventListener('input', (e) => { state.filters.search = e.target.value; renderBoard(); });
  $('filterSegmento').addEventListener('change', (e) => { state.filters.segmento = e.target.value; renderBoard(); });
  $('filterBairro').addEventListener('change', (e) => { state.filters.bairro = e.target.value; renderBoard(); });

  // ---------- Export CSV ----------
  $('btnExport').addEventListener('click', () => {
    if(state.leads.length === 0) return;
    const headers = ['Nome','Segmento','Bairro','Endereço','Telefone','Status','Sinais','Notas','Criado em','Último contato'];
    const rows = state.leads.map(l => [
      l.nome, l.segmento, l.bairro, l.endereco, l.telefone,
      (STATUSES.find(s=>s.id===l.status)||{}).label || l.status,
      l.sinais, l.notas, l.dataCriacao, l.ultimoContato
    ]);
    const csv = [headers, ...rows].map(r =>
      r.map(v => '"' + String(v||'').replace(/"/g,'""') + '"').join(',')
    ).join('\n');
    const blob = new Blob(["\uFEFF" + csv], {type:'text/csv;charset=utf-8;'});
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url; a.download = 'prospeccao-sorocaba.csv';
    a.click();
    URL.revokeObjectURL(url);
  });

  // ---------- Init ----------
  async function init(){
    populateStatics();
    await loadData();
    render();
  }
  init();
})();
</script>
</body>
</html>
