<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Estoque Natura — Painel da Consultora</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Fraunces:ital,opsz,wght@0,9..144,400;0,9..144,500;0,9..144,600;0,9..144,700;1,9..144,500&family=Public+Sans:wght@400;500;600;700&family=IBM+Plex+Mono:wght@400;500;600&display=swap" rel="stylesheet">
<script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.0/chart.umd.min.js"></script>
<style>
  :root{
    --bg: #F1F4EE;
    --paper: #FFFFFF;
    --forest: #1E3A2F;
    --forest-deep: #142A21;
    --sage: #6B8F71;
    --sage-pale: #DCE7DD;
    --gold: #B4841F;
    --gold-pale: #F3E4C2;
    --terracotta: #B85C38;
    --terracotta-pale: #F3DCD1;
    --ink: #1C2620;
    --ink-soft: #55645B;
    --line: #DDE3D9;
    --radius: 14px;
    --shadow: 0 1px 2px rgba(20,42,33,0.06), 0 8px 24px -12px rgba(20,42,33,0.18);
  }
  *{box-sizing:border-box;}
  html,body{margin:0;padding:0;}
  body{
    background:var(--bg);
    color:var(--ink);
    font-family:'Public Sans', sans-serif;
    min-height:100vh;
    -webkit-font-smoothing:antialiased;
  }
  ::selection{background:var(--gold-pale);}
  a{color:inherit;}
  button{font-family:inherit;}
  :focus-visible{outline:2px solid var(--gold); outline-offset:2px; border-radius:6px;}

  .app{display:flex; min-height:100vh;}

  /* ---------- Sidebar ---------- */
  .sidebar{
    width:236px; flex-shrink:0;
    background: linear-gradient(180deg, var(--forest) 0%, var(--forest-deep) 100%);
    color:#EFF3ED;
    display:flex; flex-direction:column;
    padding:28px 18px;
    position:sticky; top:0; height:100vh;
  }
  .brand{display:flex; align-items:center; gap:10px; padding:0 6px 26px; border-bottom:1px solid rgba(255,255,255,0.12); margin-bottom:22px;}
  .brand-mark{width:34px; height:34px; flex-shrink:0;}
  .brand-text h1{font-family:'Fraunces', serif; font-size:18px; font-weight:600; margin:0; line-height:1.1; letter-spacing:0.2px;}
  .brand-text span{font-size:11px; color:#B9CBBD; letter-spacing:0.4px;}

  nav.navlist{display:flex; flex-direction:column; gap:2px;}
  .navlink{
    display:flex; align-items:center; gap:11px;
    padding:10px 12px; border-radius:10px;
    color:#D7E3D9; font-size:14.5px; font-weight:500;
    cursor:pointer; border:none; background:transparent; text-align:left; width:100%;
    transition:background .15s ease, color .15s ease;
  }
  .navlink svg{width:18px; height:18px; flex-shrink:0; opacity:.85;}
  .navlink:hover{background:rgba(255,255,255,0.07); color:#fff;}
  .navlink.active{background:rgba(180,132,31,0.22); color:#fff;}
  .navlink.active svg{opacity:1;}

  .sidebar-foot{margin-top:auto; padding-top:16px; border-top:1px solid rgba(255,255,255,0.12);}
  .consultora-box{display:flex; align-items:center; gap:10px;}
  .consultora-avatar{
    width:34px;height:34px;border-radius:50%;
    background:var(--sage); display:flex;align-items:center;justify-content:center;
    font-family:'Fraunces',serif; font-weight:600; color:var(--forest-deep); font-size:14px;
  }
  .consultora-name{font-size:13px; font-weight:600; color:#fff;}
  .consultora-role{font-size:11px; color:#B9CBBD;}

  /* ---------- Main ---------- */
  main{flex:1; padding:32px 40px 60px; max-width:1180px;}
  .topbar{display:flex; align-items:baseline; justify-content:space-between; margin-bottom:26px; flex-wrap:wrap; gap:10px;}
  .topbar h2{font-family:'Fraunces', serif; font-size:28px; font-weight:600; margin:0;}
  .topbar p{margin:4px 0 0; color:var(--ink-soft); font-size:14px;}
  .view{display:none;}
  .view.active{display:block; animation:fadein .25s ease;}
  @keyframes fadein{from{opacity:0; transform:translateY(4px);} to{opacity:1; transform:translateY(0);}}

  /* ---------- Cards / grid ---------- */
  .grid-cards{display:grid; grid-template-columns:repeat(4,1fr); gap:16px; margin-bottom:28px;}
  .kpi{
    background:var(--paper); border-radius:var(--radius); box-shadow:var(--shadow);
    padding:18px 20px; border:1px solid var(--line);
  }
  .kpi .label{font-size:12.5px; color:var(--ink-soft); font-weight:600; text-transform:uppercase; letter-spacing:.5px;}
  .kpi .value{font-family:'IBM Plex Mono', monospace; font-size:24px; font-weight:600; margin-top:8px; color:var(--forest);}
  .kpi .value.gold{color:var(--gold);}
  .kpi .value.terracotta{color:var(--terracotta);}
  .kpi .sub{font-size:12px; color:var(--ink-soft); margin-top:4px;}

  .card{
    background:var(--paper); border-radius:var(--radius); box-shadow:var(--shadow);
    border:1px solid var(--line); padding:22px;
  }
  .card + .card{margin-top:18px;}
  .card-head{display:flex; align-items:center; justify-content:space-between; margin-bottom:16px; gap:10px; flex-wrap:wrap;}
  .card-head h3{font-family:'Fraunces', serif; font-size:17px; font-weight:600; margin:0;}
  .card-head p.muted{font-size:12.5px; color:var(--ink-soft); margin:2px 0 0;}

  /* ---------- Buttons ---------- */
  .btn{
    display:inline-flex; align-items:center; gap:7px;
    padding:9px 16px; border-radius:9px; border:1px solid transparent;
    font-size:13.5px; font-weight:600; cursor:pointer; transition:transform .1s ease, background .15s ease, box-shadow .15s ease;
    white-space:nowrap;
  }
  .btn:active{transform:scale(0.97);}
  .btn-primary{background:var(--forest); color:#fff;}
  .btn-primary:hover{background:var(--forest-deep);}
  .btn-gold{background:var(--gold); color:#fff;}
  .btn-gold:hover{background:#9c6f19;}
  .btn-ghost{background:transparent; color:var(--forest); border-color:var(--line);}
  .btn-ghost:hover{background:var(--sage-pale);}
  .btn-danger-ghost{background:transparent; color:var(--terracotta); border-color:var(--terracotta-pale);}
  .btn-danger-ghost:hover{background:var(--terracotta-pale);}
  .btn-sm{padding:6px 11px; font-size:12.5px; border-radius:7px;}
  .btn svg{width:15px; height:15px;}

  /* ---------- Table ---------- */
  table{width:100%; border-collapse:collapse; font-size:13.5px;}
  th{
    text-align:left; font-size:11.5px; text-transform:uppercase; letter-spacing:.4px;
    color:var(--ink-soft); font-weight:600; padding:0 10px 10px; border-bottom:1px solid var(--line);
  }
  td{padding:12px 10px; border-bottom:1px solid var(--line); vertical-align:middle;}
  tr:last-child td{border-bottom:none;}
  td.num, th.num{font-family:'IBM Plex Mono', monospace; text-align:right;}
  .prod-name{font-weight:600; color:var(--forest);}
  .prod-cat{font-size:11.5px; color:var(--ink-soft);}

  .tag{display:inline-flex; align-items:center; gap:5px; padding:3px 9px; border-radius:99px; font-size:11.5px; font-weight:600;}
  .tag-ok{background:var(--sage-pale); color:#2E5137;}
  .tag-low{background:var(--gold-pale); color:#8A5F0E;}
  .tag-out{background:var(--terracotta-pale); color:#93361A;}
  .dot{width:6px;height:6px;border-radius:50%; background:currentColor;}

  /* ---------- Forms ---------- */
  label{display:block; font-size:12.5px; font-weight:600; color:var(--ink-soft); margin-bottom:5px;}
  input, select{
    width:100%; padding:9px 11px; border-radius:8px; border:1px solid var(--line);
    background:#FCFDFB; font-size:14px; font-family:inherit; color:var(--ink);
  }
  input:focus, select:focus{border-color:var(--sage); outline:none; box-shadow:0 0 0 3px rgba(107,143,113,0.18);}
  .field{margin-bottom:14px;}
  .form-row{display:grid; grid-template-columns:1fr 1fr; gap:12px;}
  .form-row3{display:grid; grid-template-columns:2fr 1fr 1fr; gap:12px;}

  /* ---------- Modal ---------- */
  .overlay{
    position:fixed; inset:0; background:rgba(20,42,33,0.45); backdrop-filter:blur(2px);
    display:none; align-items:center; justify-content:center; z-index:50; padding:20px;
  }
  .overlay.active{display:flex;}
  .modal{
    background:var(--paper); border-radius:16px; width:100%; max-width:420px;
    padding:26px; box-shadow:0 20px 60px -20px rgba(20,42,33,0.4);
  }
  .modal h3{font-family:'Fraunces', serif; margin:0 0 4px; font-size:19px;}
  .modal p.hint{font-size:12.5px; color:var(--ink-soft); margin:0 0 18px;}
  .modal-actions{display:flex; justify-content:flex-end; gap:10px; margin-top:18px;}

  /* ---------- Empty state ---------- */
  .empty{
    text-align:center; padding:50px 20px; color:var(--ink-soft);
  }
  .empty svg{width:44px; height:44px; color:var(--sage); margin-bottom:12px;}
  .empty h4{font-family:'Fraunces', serif; color:var(--forest); font-size:17px; margin:0 0 6px;}
  .empty p{font-size:13.5px; max-width:340px; margin:0 auto 16px;}

  /* ---------- Month chips / report ---------- */
  .month-scroll{display:flex; gap:8px; overflow-x:auto; padding-bottom:4px; margin-bottom:18px;}
  .month-chip{
    flex-shrink:0; padding:8px 14px; border-radius:9px; border:1px solid var(--line);
    background:#FCFDFB; font-size:13px; font-weight:600; cursor:pointer; color:var(--ink-soft);
    font-family:'IBM Plex Mono', monospace;
  }
  .month-chip.active{background:var(--forest); color:#fff; border-color:var(--forest);}
  .chart-wrap{height:220px; margin-bottom:8px;}

  .leaf-badge{display:inline-flex; align-items:center; justify-content:center; width:16px; height:16px; color:var(--gold);}

  /* toast */
  #toast{
    position:fixed; bottom:22px; left:50%; transform:translateX(-50%) translateY(20px);
    background:var(--forest-deep); color:#fff; padding:11px 20px; border-radius:10px;
    font-size:13.5px; font-weight:500; opacity:0; pointer-events:none; transition:all .25s ease; z-index:100;
    box-shadow:0 10px 30px -10px rgba(0,0,0,0.4);
  }
  #toast.show{opacity:1; transform:translateX(-50%) translateY(0);}

  /* ---------- Mobile ---------- */
  .mobile-topbar{display:none;}
  @media (max-width: 880px){
    .app{flex-direction:column;}
    .sidebar{
      position:sticky; top:0; height:auto; width:100%; flex-direction:row; align-items:center;
      padding:12px 16px; z-index:40;
    }
    .brand{border:none; margin:0; padding:0;}
    .sidebar .navlist, .sidebar-foot{display:none;}
    .mobile-topbar{display:flex; margin-left:auto; gap:6px;}
    .mobile-nav-btn{
      background:rgba(255,255,255,0.1); border:none; color:#fff; padding:8px; border-radius:8px;
    }
    main{padding:20px 16px 60px;}
    .grid-cards{grid-template-columns:1fr 1fr;}
    .form-row, .form-row3{grid-template-columns:1fr;}
    .drawer{
      position:fixed; inset:0 20% 0 0; background:var(--forest-deep); z-index:60; padding:70px 20px 20px;
      transform:translateX(-100%); transition:transform .25s ease;
    }
    .drawer.open{transform:translateX(0);}
    .drawer .navlink{color:#D7E3D9;}
    .drawer-close{position:absolute; top:18px; right:18px; background:none; border:none; color:#fff;}
    table{font-size:12.5px;}
    th:nth-child(2), td:nth-child(2){display:none;}
  }
</style>
</head>
<body>
<div id="toast"></div>

<div class="app">
  <!-- Sidebar -->
  <aside class="sidebar">
    <div class="brand">
      <svg class="brand-mark" viewBox="0 0 40 40" fill="none">
        <circle cx="20" cy="20" r="19" fill="#2A4A3A" stroke="#B4841F" stroke-width="1"/>
        <path d="M20 30C20 30 12 25.5 12 17.5C12 12.5 15.8 10 20 10C24.2 10 28 12.5 28 17.5C28 25.5 20 30 20 30Z" fill="#7FA184"/>
        <path d="M20 30V13" stroke="#1E3A2F" stroke-width="1.2" stroke-linecap="round"/>
      </svg>
      <div class="brand-text">
        <h1>Estoque Natura</h1>
        <span>painel da consultora</span>
      </div>
    </div>
    <nav class="navlist" id="navlist">
      <button class="navlink active" data-view="dashboard">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><rect x="3" y="3" width="7" height="9" rx="1.5"/><rect x="14" y="3" width="7" height="5" rx="1.5"/><rect x="14" y="12" width="7" height="9" rx="1.5"/><rect x="3" y="16" width="7" height="5" rx="1.5"/></svg>
        Painel
      </button>
      <button class="navlink" data-view="estoque">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M3 7l9-4 9 4-9 4-9-4Z"/><path d="M3 7v10l9 4 9-4V7"/><path d="M12 11v10"/></svg>
        Estoque
      </button>
      <button class="navlink" data-view="vendas">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M3 3h2l2.6 12.6a2 2 0 0 0 2 1.6h8.7a2 2 0 0 0 2-1.6L22 8H6"/><circle cx="9" cy="21" r="1.4"/><circle cx="18" cy="21" r="1.4"/></svg>
        Vendas
      </button>
      <button class="navlink" data-view="relatorio">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M4 20V10M12 20V4M20 20v-7"/></svg>
        Relatório mensal
      </button>
    </nav>
    <div class="sidebar-foot">
      <div class="consultora-box">
        <div class="consultora-avatar">N</div>
        <div>
          <div class="consultora-name">Sua conta</div>
          <div class="consultora-role">Consultora Natura</div>
        </div>
      </div>
    </div>
    <div class="mobile-topbar">
      <button class="mobile-nav-btn" onclick="toggleDrawer(true)">
        <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M4 6h16M4 12h16M4 18h16"/></svg>
      </button>
    </div>
  </aside>

  <!-- Mobile drawer -->
  <div class="drawer" id="drawer">
    <button class="drawer-close" onclick="toggleDrawer(false)">
      <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M6 6l12 12M18 6L6 18"/></svg>
    </button>
    <nav class="navlist">
      <button class="navlink" data-view="dashboard">Painel</button>
      <button class="navlink" data-view="estoque">Estoque</button>
      <button class="navlink" data-view="vendas">Vendas</button>
      <button class="navlink" data-view="relatorio">Relatório mensal</button>
    </nav>
  </div>

  <main>
    <!-- ===================== DASHBOARD ===================== -->
    <section class="view active" id="view-dashboard">
      <div class="topbar">
        <div>
          <h2>Painel geral</h2>
          <p id="dash-date-label">Visão geral do seu negócio</p>
        </div>
        <button class="btn btn-primary" onclick="openSaleModal()">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M12 5v14M5 12h14"/></svg>
          Registrar venda
        </button>
      </div>

      <div class="grid-cards">
        <div class="kpi">
          <div class="label">Faturamento do mês</div>
          <div class="value gold" id="kpi-fat-mes">R$ 0,00</div>
          <div class="sub" id="kpi-fat-mes-sub">—</div>
        </div>
        <div class="kpi">
          <div class="label">Vendas no mês</div>
          <div class="value" id="kpi-qtd-vendas">0</div>
          <div class="sub">unidades vendidas</div>
        </div>
        <div class="kpi">
          <div class="label">Itens em estoque</div>
          <div class="value" id="kpi-itens-estoque">0</div>
          <div class="sub" id="kpi-itens-sub">0 produtos cadastrados</div>
        </div>
        <div class="kpi">
          <div class="label">Valor em estoque</div>
          <div class="value terracotta" id="kpi-valor-estoque">R$ 0,00</div>
          <div class="sub">a preço de venda</div>
        </div>
      </div>

      <div class="card">
        <div class="card-head">
          <div>
            <h3>Estoque baixo</h3>
            <p class="muted">Produtos que merecem atenção na próxima reposição</p>
          </div>
        </div>
        <div id="dash-low-stock"></div>
      </div>

      <div class="card">
        <div class="card-head">
          <div>
            <h3>Últimas vendas</h3>
            <p class="muted">As 5 vendas mais recentes</p>
          </div>
          <button class="btn btn-ghost btn-sm" data-view="vendas">Ver todas</button>
        </div>
        <div id="dash-recent-sales"></div>
      </div>
    </section>

    <!-- ===================== ESTOQUE ===================== -->
    <section class="view" id="view-estoque">
      <div class="topbar">
        <div>
          <h2>Estoque</h2>
          <p>Cadastre produtos e atualize a quantidade a cada reposição</p>
        </div>
        <button class="btn btn-primary" onclick="openProductModal()">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M12 5v14M5 12h14"/></svg>
          Novo produto
        </button>
      </div>
      <div class="card">
        <div id="estoque-table-wrap"></div>
      </div>
    </section>

    <!-- ===================== VENDAS ===================== -->
    <section class="view" id="view-vendas">
      <div class="topbar">
        <div>
          <h2>Vendas</h2>
          <p>Registre uma venda e acompanhe seu histórico</p>
        </div>
        <button class="btn btn-primary" onclick="openSaleModal()">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M12 5v14M5 12h14"/></svg>
          Registrar venda
        </button>
      </div>
      <div class="card">
        <div class="card-head">
          <div>
            <h3>Histórico de vendas</h3>
            <p class="muted">Todas as vendas registradas, da mais recente para a mais antiga</p>
          </div>
        </div>
        <div id="vendas-table-wrap"></div>
      </div>
    </section>

    <!-- ===================== RELATÓRIO ===================== -->
    <section class="view" id="view-relatorio">
      <div class="topbar">
        <div>
          <h2>Relatório mensal</h2>
          <p>Faturamento do mês atual e dos meses anteriores</p>
        </div>
      </div>

      <div class="card">
        <div class="card-head">
          <div>
            <h3>Faturamento por mês</h3>
            <p class="muted">Últimos 12 meses com movimentação</p>
          </div>
        </div>
        <div class="chart-wrap"><canvas id="chart-faturamento"></canvas></div>
      </div>

      <div class="card">
        <div class="card-head">
          <div>
            <h3 id="mes-selecionado-titulo">Detalhe do mês</h3>
            <p class="muted">Selecione um mês para ver as vendas e o total faturado</p>
          </div>
        </div>
        <div class="month-scroll" id="month-chips"></div>
        <div class="grid-cards" style="grid-template-columns:repeat(3,1fr); margin-bottom:20px;">
          <div class="kpi">
            <div class="label">Faturamento</div>
            <div class="value gold" id="mes-total-fat">R$ 0,00</div>
          </div>
          <div class="kpi">
            <div class="label">Vendas realizadas</div>
            <div class="value" id="mes-total-vendas">0</div>
          </div>
          <div class="kpi">
            <div class="label">Ticket médio</div>
            <div class="value" id="mes-ticket-medio">R$ 0,00</div>
          </div>
        </div>
        <div id="mes-table-wrap"></div>
      </div>
    </section>
  </main>
</div>

<!-- ===================== MODAL: PRODUTO ===================== -->
<div class="overlay" id="overlay-product">
  <div class="modal">
    <h3 id="product-modal-title">Novo produto</h3>
    <p class="hint">Cadastre um produto do seu catálogo Natura</p>
    <input type="hidden" id="p-id">
    <div class="field">
      <label for="p-nome">Nome do produto</label>
      <input id="p-nome" placeholder="Ex: Perfume Kaiak Aventura 100ml">
    </div>
    <div class="form-row">
      <div class="field">
        <label for="p-categoria">Categoria</label>
        <input id="p-categoria" placeholder="Ex: Perfumaria">
      </div>
      <div class="field">
        <label for="p-estoque-min">Estoque mínimo</label>
        <input id="p-estoque-min" type="number" min="0" value="2">
      </div>
    </div>
    <div class="form-row">
      <div class="field">
        <label for="p-preco-custo">Preço de custo (R$)</label>
        <input id="p-preco-custo" type="number" min="0" step="0.01" placeholder="0,00">
      </div>
      <div class="field">
        <label for="p-preco-venda">Preço de venda (R$)</label>
        <input id="p-preco-venda" type="number" min="0" step="0.01" placeholder="0,00">
      </div>
    </div>
    <div class="field">
      <label for="p-qtd">Quantidade em estoque</label>
      <input id="p-qtd" type="number" min="0" value="0">
    </div>
    <div class="modal-actions">
      <button class="btn btn-ghost" onclick="closeModal('overlay-product')">Cancelar</button>
      <button class="btn btn-primary" onclick="saveProduct()">Salvar produto</button>
    </div>
  </div>
</div>

<!-- ===================== MODAL: REPOSIÇÃO ===================== -->
<div class="overlay" id="overlay-restock">
  <div class="modal">
    <h3>Reposição de estoque</h3>
    <p class="hint" id="restock-hint">Informe a quantidade que chegou</p>
    <input type="hidden" id="r-id">
    <div class="field">
      <label for="r-qtd">Quantidade recebida</label>
      <input id="r-qtd" type="number" min="1" value="1">
    </div>
    <div class="modal-actions">
      <button class="btn btn-ghost" onclick="closeModal('overlay-restock')">Cancelar</button>
      <button class="btn btn-gold" onclick="confirmRestock()">Atualizar estoque</button>
    </div>
  </div>
</div>

<!-- ===================== MODAL: VENDA ===================== -->
<div class="overlay" id="overlay-sale">
  <div class="modal">
    <h3>Registrar venda</h3>
    <p class="hint">O estoque é atualizado automaticamente</p>
    <div class="field">
      <label for="v-produto">Produto</label>
      <select id="v-produto" onchange="onSaleProductChange()"></select>
    </div>
    <div class="form-row3">
      <div class="field">
        <label for="v-qtd">Quantidade</label>
        <input id="v-qtd" type="number" min="1" value="1" oninput="updateSaleTotal()">
      </div>
      <div class="field">
        <label for="v-preco">Preço unit. (R$)</label>
        <input id="v-preco" type="number" min="0" step="0.01" oninput="updateSaleTotal()">
      </div>
      <div class="field">
        <label for="v-data">Data</label>
        <input id="v-data" type="date">
      </div>
    </div>
    <div class="field">
      <label>Total da venda</label>
      <div style="font-family:'IBM Plex Mono',monospace; font-size:22px; font-weight:600; color:var(--forest);" id="v-total">R$ 0,00</div>
    </div>
    <p class="hint" id="v-estoque-info" style="margin-top:-6px;"></p>
    <div class="modal-actions">
      <button class="btn btn-ghost" onclick="closeModal('overlay-sale')">Cancelar</button>
      <button class="btn btn-primary" id="v-confirm-btn" onclick="confirmSale()">Confirmar venda</button>
    </div>
  </div>
</div>

<script>
/* =========================================================
   ESTADO E PERSISTÊNCIA
========================================================= */
let produtos = [];
let vendas = [];
let ready = false;

const MESES_PT = ['Jan','Fev','Mar','Abr','Mai','Jun','Jul','Ago','Set','Out','Nov','Dez'];
const MESES_PT_FULL = ['Janeiro','Fevereiro','Março','Abril','Maio','Junho','Julho','Agosto','Setembro','Outubro','Novembro','Dezembro'];

function fmtBRL(v){
  return (v||0).toLocaleString('pt-BR', {style:'currency', currency:'BRL'});
}
function fmtDate(iso){
  const [y,m,d] = iso.split('-');
  return `${d}/${m}/${y}`;
}
function monthKey(iso){ return iso.slice(0,7); } // YYYY-MM
function todayISO(){
  const d = new Date();
  return d.toISOString().slice(0,10);
}
function uid(){ return Date.now().toString(36) + Math.random().toString(36).slice(2,7); }

async function loadData(){
  try{
    const p = await window.storage.get('produtos', false);
    produtos = p ? JSON.parse(p.value) : [];
  }catch(e){ produtos = []; }
  try{
    const v = await window.storage.get('vendas', false);
    vendas = v ? JSON.parse(v.value) : [];
  }catch(e){ vendas = []; }
  ready = true;
}
async function saveProdutos(){
  try{ await window.storage.set('produtos', JSON.stringify(produtos), false); }
  catch(e){ showToast('Não foi possível salvar. Tente novamente.'); }
}
async function saveVendas(){
  try{ await window.storage.set('vendas', JSON.stringify(vendas), false); }
  catch(e){ showToast('Não foi possível salvar. Tente novamente.'); }
}

/* =========================================================
   NAVEGAÇÃO
========================================================= */
document.querySelectorAll('[data-view]').forEach(el=>{
  el.addEventListener('click', ()=>{
    const view = el.getAttribute('data-view');
    if(view) switchView(view);
    toggleDrawer(false);
  });
});
function switchView(view){
  document.querySelectorAll('.view').forEach(v=>v.classList.remove('active'));
  document.getElementById('view-'+view).classList.add('active');
  document.querySelectorAll('.navlink').forEach(n=>{
    n.classList.toggle('active', n.getAttribute('data-view')===view);
  });
  if(view==='dashboard') renderDashboard();
  if(view==='estoque') renderEstoque();
  if(view==='vendas') renderVendas();
  if(view==='relatorio') renderRelatorio();
}
function toggleDrawer(open){
  document.getElementById('drawer').classList.toggle('open', open);
}

function showToast(msg){
  const t = document.getElementById('toast');
  t.textContent = msg;
  t.classList.add('show');
  clearTimeout(window.__toastTimer);
  window.__toastTimer = setTimeout(()=>t.classList.remove('show'), 2600);
}
function closeModal(id){ document.getElementById(id).classList.remove('active'); }
function openModal(id){ document.getElementById(id).classList.add('active'); }

/* =========================================================
   PRODUTOS / ESTOQUE
========================================================= */
function stockStatus(p){
  if(p.qtd <= 0) return {tag:'tag-out', label:'Sem estoque'};
  if(p.qtd <= p.estoqueMin) return {tag:'tag-low', label:'Estoque baixo'};
  return {tag:'tag-ok', label:'OK'};
}

function openProductModal(id){
  document.getElementById('product-modal-title').textContent = id ? 'Editar produto' : 'Novo produto';
  document.getElementById('p-id').value = id || '';
  if(id){
    const p = produtos.find(x=>x.id===id);
    document.getElementById('p-nome').value = p.nome;
    document.getElementById('p-categoria').value = p.categoria;
    document.getElementById('p-preco-custo').value = p.precoCusto;
    document.getElementById('p-preco-venda').value = p.precoVenda;
    document.getElementById('p-qtd').value = p.qtd;
    document.getElementById('p-estoque-min').value = p.estoqueMin;
  } else {
    ['p-nome','p-categoria','p-preco-custo','p-preco-venda'].forEach(i=>document.getElementById(i).value='');
    document.getElementById('p-qtd').value = 0;
    document.getElementById('p-estoque-min').value = 2;
  }
  openModal('overlay-product');
}

async function saveProduct(){
  const id = document.getElementById('p-id').value;
  const nome = document.getElementById('p-nome').value.trim();
  if(!nome){ showToast('Digite o nome do produto.'); return; }
  const categoria = document.getElementById('p-categoria').value.trim() || 'Geral';
  const precoCusto = parseFloat(document.getElementById('p-preco-custo').value) || 0;
  const precoVenda = parseFloat(document.getElementById('p-preco-venda').value) || 0;
  const qtd = parseInt(document.getElementById('p-qtd').value) || 0;
  const estoqueMin = parseInt(document.getElementById('p-estoque-min').value) || 0;

  if(id){
    const p = produtos.find(x=>x.id===id);
    Object.assign(p, {nome, categoria, precoCusto, precoVenda, qtd, estoqueMin});
    showToast('Produto atualizado.');
  } else {
    produtos.push({id: uid(), nome, categoria, precoCusto, precoVenda, qtd, estoqueMin});
    showToast('Produto cadastrado.');
  }
  await saveProdutos();
  closeModal('overlay-product');
  renderEstoque(); renderDashboard();
}

async function deleteProduct(id){
  if(!confirm('Remover este produto do catálogo? O histórico de vendas será mantido.')) return;
  produtos = produtos.filter(p=>p.id!==id);
  await saveProdutos();
  renderEstoque(); renderDashboard();
  showToast('Produto removido.');
}

function openRestock(id){
  const p = produtos.find(x=>x.id===id);
  document.getElementById('r-id').value = id;
  document.getElementById('restock-hint').textContent = `Quanto de "${p.nome}" chegou nesta reposição?`;
  document.getElementById('r-qtd').value = 1;
  openModal('overlay-restock');
}
async function confirmRestock(){
  const id = document.getElementById('r-id').value;
  const qtd = parseInt(document.getElementById('r-qtd').value);
  if(!qtd || qtd < 1){ showToast('Informe uma quantidade válida.'); return; }
  const p = produtos.find(x=>x.id===id);
  p.qtd += qtd;
  await saveProdutos();
  closeModal('overlay-restock');
  renderEstoque(); renderDashboard();
  showToast(`Estoque de "${p.nome}" atualizado: +${qtd} unidades.`);
}

function renderEstoque(){
  const wrap = document.getElementById('estoque-table-wrap');
  if(produtos.length===0){
    wrap.innerHTML = emptyState('estoque', 'Nenhum produto cadastrado', 'Cadastre os produtos do seu catálogo Natura para começar a controlar quantidade, preços e reposições.', 'Cadastrar produto', 'openProductModal()');
    return;
  }
  const rows = produtos.slice().sort((a,b)=>a.nome.localeCompare(b.nome)).map(p=>{
    const st = stockStatus(p);
    return `<tr>
      <td>
        <div class="prod-name">${escapeHtml(p.nome)}</div>
      </td>
      <td class="prod-cat">${escapeHtml(p.categoria)}</td>
      <td class="num">${p.qtd}</td>
      <td class="num">${fmtBRL(p.precoVenda)}</td>
      <td><span class="tag ${st.tag}"><span class="dot"></span>${st.label}</span></td>
      <td style="text-align:right;">
        <button class="btn btn-gold btn-sm" onclick="openRestock('${p.id}')">Repor</button>
        <button class="btn btn-ghost btn-sm" onclick="openProductModal('${p.id}')">Editar</button>
        <button class="btn btn-danger-ghost btn-sm" onclick="deleteProduct('${p.id}')">Excluir</button>
      </td>
    </tr>`;
  }).join('');
  wrap.innerHTML = `<table>
    <thead><tr><th>Produto</th><th>Categoria</th><th class="num">Qtd.</th><th class="num">Preço</th><th>Status</th><th></th></tr></thead>
    <tbody>${rows}</tbody>
  </table>`;
}

/* =========================================================
   VENDAS
========================================================= */
function openSaleModal(){
  const sel = document.getElementById('v-produto');
  if(produtos.length===0){
    closeModal('overlay-sale');
    showToast('Cadastre ao menos um produto antes de registrar uma venda.');
    switchView('estoque');
    return;
  }
  sel.innerHTML = produtos.map(p=>`<option value="${p.id}" ${p.qtd<=0?'disabled':''}>${escapeHtml(p.nome)} ${p.qtd<=0?'(sem estoque)':`— ${p.qtd} em estoque`}</option>`).join('');
  document.getElementById('v-data').value = todayISO();
  onSaleProductChange();
  openModal('overlay-sale');
}
function onSaleProductChange(){
  const id = document.getElementById('v-produto').value;
  const p = produtos.find(x=>x.id===id);
  document.getElementById('v-preco').value = p ? p.precoVenda : 0;
  document.getElementById('v-qtd').value = 1;
  document.getElementById('v-estoque-info').textContent = p ? `Disponível em estoque: ${p.qtd} unidades` : '';
  updateSaleTotal();
}
function updateSaleTotal(){
  const qtd = parseFloat(document.getElementById('v-qtd').value) || 0;
  const preco = parseFloat(document.getElementById('v-preco').value) || 0;
  document.getElementById('v-total').textContent = fmtBRL(qtd*preco);
}
async function confirmSale(){
  const id = document.getElementById('v-produto').value;
  const p = produtos.find(x=>x.id===id);
  const qtd = parseInt(document.getElementById('v-qtd').value);
  const preco = parseFloat(document.getElementById('v-preco').value);
  const data = document.getElementById('v-data').value || todayISO();
  if(!p){ showToast('Selecione um produto.'); return; }
  if(!qtd || qtd<1){ showToast('Informe uma quantidade válida.'); return; }
  if(qtd > p.qtd){ showToast(`Estoque insuficiente. Disponível: ${p.qtd}.`); return; }
  if(preco < 0 || isNaN(preco)){ showToast('Informe um preço válido.'); return; }

  p.qtd -= qtd;
  vendas.push({
    id: uid(), produtoId: p.id, produtoNome: p.nome,
    qtd, precoUnit: preco, total: qtd*preco, data
  });
  await Promise.all([saveProdutos(), saveVendas()]);
  closeModal('overlay-sale');
  showToast('Venda registrada com sucesso.');
  renderDashboard(); renderEstoque(); renderVendas(); renderRelatorio();
}

function renderVendas(){
  const wrap = document.getElementById('vendas-table-wrap');
  if(vendas.length===0){
    wrap.innerHTML = emptyState('vendas', 'Nenhuma venda registrada', 'Assim que você registrar uma venda, ela aparece aqui com data, produto e valor.', 'Registrar venda', 'openSaleModal()');
    return;
  }
  const rows = vendas.slice().sort((a,b)=> b.data.localeCompare(a.data) || b.id.localeCompare(a.id)).map(v=>`
    <tr>
      <td>${fmtDate(v.data)}</td>
      <td class="prod-name">${escapeHtml(v.produtoNome)}</td>
      <td class="num">${v.qtd}</td>
      <td class="num">${fmtBRL(v.precoUnit)}</td>
      <td class="num" style="font-weight:600; color:var(--forest);">${fmtBRL(v.total)}</td>
    </tr>`).join('');
  wrap.innerHTML = `<table>
    <thead><tr><th>Data</th><th>Produto</th><th class="num">Qtd.</th><th class="num">Preço unit.</th><th class="num">Total</th></tr></thead>
    <tbody>${rows}</tbody>
  </table>`;
}

/* =========================================================
   DASHBOARD
========================================================= */
function renderDashboard(){
  const now = new Date();
  const curKey = now.toISOString().slice(0,7);
  document.getElementById('dash-date-label').textContent = `${MESES_PT_FULL[now.getMonth()]} de ${now.getFullYear()}`;

  const vendasMes = vendas.filter(v=>monthKey(v.data)===curKey);
  const fatMes = vendasMes.reduce((s,v)=>s+v.total,0);
  const qtdMes = vendasMes.reduce((s,v)=>s+v.qtd,0);

  document.getElementById('kpi-fat-mes').textContent = fmtBRL(fatMes);
  document.getElementById('kpi-fat-mes-sub').textContent = `${vendasMes.length} venda(s) neste mês`;
  document.getElementById('kpi-qtd-vendas').textContent = qtdMes;

  const totalItens = produtos.reduce((s,p)=>s+p.qtd,0);
  document.getElementById('kpi-itens-estoque').textContent = totalItens;
  document.getElementById('kpi-itens-sub').textContent = `${produtos.length} produto(s) cadastrado(s)`;

  const valorEstoque = produtos.reduce((s,p)=>s+p.qtd*p.precoVenda,0);
  document.getElementById('kpi-valor-estoque').textContent = fmtBRL(valorEstoque);

  const low = produtos.filter(p=>p.qtd<=p.estoqueMin);
  const lowWrap = document.getElementById('dash-low-stock');
  if(low.length===0){
    lowWrap.innerHTML = `<p style="color:var(--ink-soft); font-size:13.5px; margin:6px 0 2px;">Nenhum produto com estoque baixo no momento. 🌿</p>`;
  } else {
    lowWrap.innerHTML = low.map(p=>{
      const st = stockStatus(p);
      return `<div style="display:flex; align-items:center; justify-content:space-between; padding:9px 0; border-bottom:1px solid var(--line);">
        <div>
          <div class="prod-name">${escapeHtml(p.nome)}</div>
          <div class="prod-cat">${p.qtd} em estoque · mínimo ${p.estoqueMin}</div>
        </div>
        <button class="btn btn-gold btn-sm" onclick="openRestock('${p.id}')">Repor agora</button>
      </div>`;
    }).join('');
  }

  const recent = vendas.slice().sort((a,b)=> b.data.localeCompare(a.data) || b.id.localeCompare(a.id)).slice(0,5);
  const recentWrap = document.getElementById('dash-recent-sales');
  if(recent.length===0){
    recentWrap.innerHTML = `<p style="color:var(--ink-soft); font-size:13.5px; margin:6px 0 2px;">Você ainda não registrou nenhuma venda.</p>`;
  } else {
    recentWrap.innerHTML = `<table><tbody>` + recent.map(v=>`
      <tr>
        <td>${fmtDate(v.data)}</td>
        <td class="prod-name">${escapeHtml(v.produtoNome)}</td>
        <td class="num">${v.qtd}x</td>
        <td class="num" style="font-weight:600; color:var(--forest);">${fmtBRL(v.total)}</td>
      </tr>`).join('') + `</tbody></table>`;
  }
}

/* =========================================================
   RELATÓRIO MENSAL
========================================================= */
let chartInstance = null;
let selectedMonth = null;

function monthsWithData(){
  const set = new Set(vendas.map(v=>monthKey(v.data)));
  const now = new Date();
  set.add(now.toISOString().slice(0,7)); // sempre inclui o mês atual
  return Array.from(set).sort(); // asc
}

function renderRelatorio(){
  const months = monthsWithData().slice(-12);
  if(!selectedMonth || !months.includes(selectedMonth)){
    selectedMonth = months[months.length-1];
  }

  // chips
  const chipsWrap = document.getElementById('month-chips');
  chipsWrap.innerHTML = months.map(m=>{
    const [y,mm] = m.split('-');
    const label = `${MESES_PT[parseInt(mm)-1]}/${y.slice(2)}`;
    return `<button class="month-chip ${m===selectedMonth?'active':''}" onclick="selectMonth('${m}')">${label}</button>`;
  }).join('');

  // chart data
  const labels = months.map(m=>{
    const [y,mm] = m.split('-');
    return `${MESES_PT[parseInt(mm)-1]}/${y.slice(2)}`;
  });
  const data = months.map(m=> vendas.filter(v=>monthKey(v.data)===m).reduce((s,v)=>s+v.total,0));
  const nowKey = new Date().toISOString().slice(0,7);

  const ctx = document.getElementById('chart-faturamento').getContext('2d');
  if(chartInstance) chartInstance.destroy();
  chartInstance = new Chart(ctx, {
    type:'bar',
    data:{
      labels,
      datasets:[{
        data,
        backgroundColor: months.map(m=> m===nowKey ? '#B4841F' : '#8FA888'),
        borderRadius:6,
        maxBarThickness:34
      }]
    },
    options:{
      responsive:true, maintainAspectRatio:false,
      plugins:{ legend:{display:false}, tooltip:{
        callbacks:{ label: (c)=> fmtBRL(c.parsed.y) }
      }},
      scales:{
        y:{ ticks:{ callback:(v)=> 'R$ '+v }, grid:{ color:'#E4E9E0' } },
        x:{ grid:{ display:false } }
      }
    }
  });

  renderMonthDetail();
}

function selectMonth(m){
  selectedMonth = m;
  renderRelatorio();
}

function renderMonthDetail(){
  const [y,mm] = selectedMonth.split('-');
  document.getElementById('mes-selecionado-titulo').textContent = `Detalhe — ${MESES_PT_FULL[parseInt(mm)-1]} de ${y}`;

  const vendasMes = vendas.filter(v=>monthKey(v.data)===selectedMonth)
    .sort((a,b)=> b.data.localeCompare(a.data));
  const total = vendasMes.reduce((s,v)=>s+v.total,0);
  const qtd = vendasMes.reduce((s,v)=>s+v.qtd,0);

  document.getElementById('mes-total-fat').textContent = fmtBRL(total);
  document.getElementById('mes-total-vendas').textContent = vendasMes.length;
  document.getElementById('mes-ticket-medio').textContent = fmtBRL(vendasMes.length ? total/vendasMes.length : 0);

  const wrap = document.getElementById('mes-table-wrap');
  if(vendasMes.length===0){
    wrap.innerHTML = `<p style="color:var(--ink-soft); font-size:13.5px; margin:6px 0 2px;">Nenhuma venda registrada neste mês.</p>`;
    return;
  }
  wrap.innerHTML = `<table>
    <thead><tr><th>Data</th><th>Produto</th><th class="num">Qtd.</th><th class="num">Total</th></tr></thead>
    <tbody>${vendasMes.map(v=>`
      <tr>
        <td>${fmtDate(v.data)}</td>
        <td class="prod-name">${escapeHtml(v.produtoNome)}</td>
        <td class="num">${v.qtd}</td>
        <td class="num" style="font-weight:600; color:var(--forest);">${fmtBRL(v.total)}</td>
      </tr>`).join('')}</tbody>
  </table>`;
}

/* =========================================================
   HELPERS
========================================================= */
function escapeHtml(str){
  return String(str).replace(/[&<>"']/g, c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
}
function emptyState(icon, title, desc, btnLabel, btnAction){
  return `<div class="empty">
    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6"><path d="M3 7l9-4 9 4-9 4-9-4Z"/><path d="M3 7v10l9 4 9-4V7"/><path d="M12 11v10"/></svg>
    <h4>${title}</h4>
    <p>${desc}</p>
    <button class="btn btn-primary" onclick="${btnAction}">${btnLabel}</button>
  </div>`;
}

/* =========================================================
   INIT
========================================================= */
(async function init(){
  await loadData();
  renderDashboard();
  renderEstoque();
  renderVendas();
  renderRelatorio();
})();
</script>
</body>
</html>
