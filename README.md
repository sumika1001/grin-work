<工程案卷 · 專案紀錄管理 html>
<html lang="zh-Hant">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>工程案卷 · 專案紀錄管理</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=Barlow+Condensed:wght@600;700&family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500;700&display=swap');

:root{
  --paper:#F6F7F6;
  --paper-2:#ECEDEB;
  --sidebar-bg:#EEF0EF;
  --ink:#1B1F22;
  --ink-soft:#40474C;
  --muted:#868E93;
  --line:#E1E3E1;
  --line-strong:#CBCFCC;
  --green:#1F7A5C;
  --green-soft:#E4F1EB;
  --red:#B3453F;
  --red-strong:#8A2C28;
  --red-soft:#F5E7E5;
  --orange:#B8792A;
  --orange-soft:#F6EBDA;
  --blue:#2E6BA6;
  --blue-soft:#E5EEF6;
  --purple:#5C4FA0;
  --purple-soft:#EAE7F5;
  --danger:#B3453F;
  --ok:#1F7A5C;
  --shadow: 0 1px 2px rgba(20,22,21,0.05), 0 6px 20px rgba(20,22,21,0.06);
}
*{box-sizing:border-box;}
html,body{margin:0;padding:0; min-width:1280px;}
body{
  background:var(--paper);
  color:var(--ink);
  font-family:'Inter',system-ui,-apple-system,sans-serif;
  -webkit-font-smoothing:antialiased;
}
.mono{font-family:'JetBrains Mono',ui-monospace,Menlo,monospace;}
h1,h2,h3,.disp{font-family:'Barlow Condensed',system-ui,sans-serif; font-weight:700; letter-spacing:0.01em;}
button{font-family:inherit; cursor:pointer;}
input,select,textarea{font-family:inherit; font-size:14px;}
svg{display:block;}
.ic{display:inline-flex; align-items:center; justify-content:center; flex:none;}

/* ===== App Shell : sidebar + main (desktop landscape) ===== */
#app{display:flex; align-items:stretch; min-height:100vh; width:100%;}

.sidebar{
  width:264px; flex:none; background:var(--sidebar-bg); border-right:1px solid var(--line);
  position:sticky; top:0; height:100vh; overflow-y:auto;
  display:flex; flex-direction:column; padding:18px 14px 14px;
}
.sidebar .brand{display:flex; align-items:baseline; gap:8px; margin-bottom:18px; padding:0 2px;}
.sidebar .brand .mark{
  width:32px;height:32px;border-radius:8px;background:var(--ink);color:var(--paper);
  display:flex;align-items:center;justify-content:center;font-family:'Barlow Condensed';
  font-weight:700; font-size:16px; flex:none;
}
.sidebar .brand h1{font-size:19px; margin:0; line-height:1;}
.sidebar .brand .sub{font-size:10.5px; color:var(--muted); font-family:'JetBrains Mono';}

.sidenav{display:flex; flex-direction:column; gap:3px; flex:1;}
.sidenav-item{
  text-align:left; border:none; background:transparent; border-radius:8px; padding:10px 12px;
  font-size:14px; font-weight:700; color:var(--ink-soft); display:flex; align-items:center; gap:9px;
}
.sidenav-item .ic{color:var(--ink-soft);}
.sidenav-item.active{background:var(--ink); color:var(--paper);}
.sidenav-item.active .ic{color:var(--paper);}
.sidenav-item .cnt-badge{margin-left:auto; background:var(--red); color:#fff; font-size:10.5px; border-radius:999px; padding:1px 7px; font-weight:700;}
.sidenav-company-group{margin:2px 0;}
.sidenav-company{
  width:100%; text-align:left; border:none; background:transparent; border-radius:7px; padding:8px 10px 8px 20px;
  font-size:13.5px; font-weight:600; color:var(--ink-soft); display:flex; align-items:center; gap:8px;
}
.sidenav-company:hover{background:#fff;}
.sidenav-company.active{background:#fff; box-shadow:var(--shadow);}
.sidenav-company .dot{width:8px;height:8px;border-radius:50%; flex:none;}
.sidenav-company .cnt{font-size:11px; color:var(--muted); font-family:'JetBrains Mono';}
.sidenav-company .chev{margin-left:auto; transition:transform .15s ease; color:var(--muted);}
.sidenav-company .chev.open{transform:rotate(90deg);}
.sidenav-caselist{display:none; flex-direction:column; gap:1px; padding-left:30px; margin:2px 0 6px;}
.sidenav-caselist.open{display:flex;}
.sidenav-case{
  text-align:left; border:none; background:transparent; border-radius:6px; padding:6px 8px;
  font-size:12.5px; color:var(--ink-soft); white-space:nowrap; overflow:hidden; text-overflow:ellipsis;
}
.sidenav-case:hover{background:#fff;}
.sidenav-case.active{background:var(--ink); color:var(--paper); font-weight:600;}
.sidenav-empty{font-size:11.5px; color:var(--muted); padding:4px 8px;}
.sidenav-bottom{display:flex; flex-direction:column; gap:8px; margin-top:14px; padding-top:14px; border-top:1px solid var(--line);}

.reminder-chip{display:flex; align-items:center; gap:8px; background:#fff; border:1px solid var(--line); border-radius:9px; padding:8px 10px; font-size:11.5px; color:var(--ink-soft); margin:8px 2px 4px;}
.reminder-chip .ic{color:var(--red);}
.reminder-chip b{color:var(--ink); font-family:'JetBrains Mono';}

.main{flex:1; min-width:0; padding:24px 34px 70px;}
.main-header{margin-bottom:6px; display:flex; align-items:flex-start; justify-content:space-between; gap:12px;}
.main-header h2{margin:0 0 2px; font-size:24px; display:flex; align-items:center; gap:10px;}
.main-header .sub{font-size:12.5px; color:var(--muted);}

.icon-btn{
  border:1px solid var(--line-strong); background:#fff; border-radius:8px; padding:7px 12px;
  font-size:13px; color:var(--ink-soft); display:inline-flex; align-items:center; gap:7px;
}
.icon-btn:hover{border-color:var(--ink); color:var(--ink);}
.btn-primary{
  background:var(--ink); color:var(--paper); border:none; border-radius:8px;
  padding:9px 16px; font-size:13.5px; font-weight:600; display:inline-flex; align-items:center; gap:8px;
}
.btn-primary:hover{background:#000;}
.btn-ghost{background:transparent;border:1px dashed var(--line-strong); border-radius:8px; padding:8px 12px; font-size:13px; color:var(--ink-soft); display:inline-flex; align-items:center; gap:7px; justify-content:center;}
.btn-ghost:hover{border-color:var(--ink); color:var(--ink);}
.btn-danger{background:none;border:1px solid var(--red);color:var(--red);border-radius:8px;padding:6px 11px;font-size:12.5px; display:inline-flex; align-items:center; gap:6px;}
.btn-danger:hover{background:var(--red-soft);}
.btn-small{padding:5px 10px; font-size:12px; border-radius:6px; border:1px solid var(--line-strong); background:#fff; display:inline-flex; align-items:center; gap:5px;}
.btn-small:hover{border-color:var(--ink);}
.btn-rq{background:var(--blue-soft); color:var(--blue); border:1px solid var(--blue); border-radius:8px; padding:8px 15px; font-size:13px; font-weight:700; display:inline-flex; align-items:center; gap:7px;}
.btn-rq:hover{background:var(--blue); color:#fff;}
.btn-pay{background:var(--green-soft); color:var(--green); border:1px solid var(--green); border-radius:8px; padding:8px 15px; font-size:13px; font-weight:700; display:inline-flex; align-items:center; gap:7px;}
.btn-pay:hover{background:var(--green); color:#fff;}

/* company landing cards */
.grid{display:grid; grid-template-columns:repeat(auto-fill,minmax(260px,1fr)); gap:14px; margin-top:14px;}
.card{
  position:relative; background:#fff; border:1px solid var(--line); border-radius:12px;
  padding:16px 16px 14px 20px; box-shadow:var(--shadow); overflow:hidden;
  transition:transform .12s ease, box-shadow .12s ease;
}
.card:hover{transform:translateY(-2px); box-shadow:0 10px 26px rgba(20,22,21,0.10);}
.card .tab{position:absolute; left:0; top:0; bottom:0; width:5px;}
.card .code{font-family:'JetBrains Mono'; font-size:11px; color:var(--muted); letter-spacing:0.03em;}
.card .name{font-size:17px; font-weight:600; margin:4px 0 10px; line-height:1.3;}
.card .metrics{display:flex; justify-content:space-between; font-size:12px; color:var(--muted); border-top:1px dashed var(--line); padding-top:9px; margin-top:2px;}
.card .metrics b{color:var(--ink); font-family:'JetBrains Mono'; font-weight:600;}
.card .badges{position:absolute; top:12px; right:12px; display:flex; gap:5px;}
.badge{font-size:10.5px; padding:2px 7px; border-radius:999px; font-weight:600;}
.badge.pending{background:var(--orange-soft); color:var(--orange);}
.badge.owe{background:var(--red-soft); color:var(--red);}
.company-chip{display:inline-flex; align-items:center; gap:6px; font-size:11.5px; color:var(--ink-soft); background:var(--paper-2); padding:4px 10px; border-radius:999px;}
.company-chip .dot{width:7px;height:7px;border-radius:50%;}
.empty{text-align:center; padding:60px 20px; color:var(--muted);}
.empty .big{font-size:15px; color:var(--ink-soft); margin-bottom:6px;}

/* welcome company summary cards */
.welcome-cards{display:grid; grid-template-columns:repeat(3,1fr); gap:16px; margin-top:20px;}
.welcome-card{background:#fff; border:1px solid var(--line); border-radius:14px; padding:22px; box-shadow:var(--shadow); text-align:left; transition:transform .12s ease, box-shadow .12s ease;}
.welcome-card:hover{transform:translateY(-3px); box-shadow:0 12px 28px rgba(20,22,21,0.10);}
.welcome-card .wc-name{font-size:18px; font-weight:700; display:flex; align-items:center; gap:9px; margin-bottom:12px;}
.welcome-card .wc-stat{font-size:12.5px; color:var(--muted); padding:3px 0;}
.welcome-card .wc-stat b{color:var(--ink); font-family:'JetBrains Mono';}

/* reminder banner (代辦總覽) */
.reminder-banner{display:flex; gap:14px; margin:16px 0 22px;}
.reminder-card{flex:1; background:#fff; border:1px solid var(--line); border-radius:14px; padding:16px 20px; display:flex; align-items:center; gap:14px; box-shadow:var(--shadow);}
.reminder-card .ric-icon{width:42px;height:42px;border-radius:11px; background:var(--paper-2); display:flex; align-items:center; justify-content:center; color:var(--ink-soft); flex:none;}
.reminder-card.urgent .ric-icon{background:var(--red-soft); color:var(--red-strong);}
.reminder-card .ric-num{font-size:24px; font-weight:700; font-family:'JetBrains Mono'; line-height:1;}
.reminder-card .ric-label{font-size:12px; color:var(--muted); margin-top:3px;}

/* detail header */
.detail-head{margin-top:0; display:flex; justify-content:space-between; align-items:flex-start; gap:10px; flex-wrap:wrap;}
.back-link{font-size:13px; color:var(--muted); background:none; border:none; padding:0; margin-bottom:10px; display:flex; align-items:center; gap:5px;}
.back-link:hover{color:var(--ink);}
.dtitle{display:flex; align-items:center; gap:10px; flex-wrap:wrap;}
.dtitle .code-badge{font-family:'JetBrains Mono'; font-size:12px; background:var(--ink); color:#fff; padding:3px 10px; border-radius:6px;}
.dtitle h2{margin:0; font-size:26px;}

.tabs{display:flex; gap:4px; margin-top:16px; border-bottom:1px solid var(--line); overflow-x:auto;}
.tabbtn{
  padding:9px 16px; font-size:14px; background:none; border:none; color:var(--muted);
  border-bottom:2px solid transparent; white-space:nowrap; font-weight:500;
}
.tabbtn.active{color:var(--ink); border-bottom-color:var(--ink); font-weight:700;}

.panel{margin-top:18px;}
.section{background:#fff; border:1px solid var(--line); border-radius:12px; padding:18px 20px; margin-bottom:16px;}
.section h3{margin:0 0 12px; font-size:17px; display:flex; align-items:center; justify-content:space-between; font-family:'Inter'; font-weight:700;}
.section h3 .cnt{font-size:12px; color:var(--muted); font-weight:400; font-family:'JetBrains Mono';}

.field-row{display:grid; grid-template-columns:1fr 1fr; gap:10px; margin-bottom:10px;}
.field{display:flex; flex-direction:column; gap:4px;}
.field label{font-size:11.5px; color:var(--muted); font-weight:600; letter-spacing:0.02em;}
.field label.blue-label{color:var(--blue);}
.field input,.field select,.field textarea{
  border:1px solid var(--line-strong); border-radius:7px; padding:8px 10px; background:#fff; color:var(--ink);
}
.field input:focus,.field select:focus,.field textarea:focus{outline:2px solid var(--ink); outline-offset:0; border-color:var(--ink);}
.field.num input{font-family:'JetBrains Mono'; text-align:right;}
input.roc-date{font-family:'JetBrains Mono'; }
input.roc-date[readonly]{cursor:pointer; background:#fff;}
input.roc-date[readonly]:hover{border-color:var(--ink);}
input.roc-date.blue-input{border-color:var(--blue); color:var(--blue); font-weight:700;}

/* ===== ROC calendar date-picker popup ===== */
.dp-backdrop{position:fixed; inset:0; background:rgba(20,22,21,0.5); z-index:150; display:flex; align-items:center; justify-content:center; padding:20px;}
.dp-panel{background:#fff; border-radius:14px; padding:16px 18px; width:100%; max-width:300px; box-shadow:var(--shadow);}
.dp-head{display:flex; align-items:center; justify-content:space-between; margin-bottom:10px;}
.dp-title{font-size:14px; font-weight:700; font-family:'Barlow Condensed';}
.dp-nav{border:1px solid var(--line-strong); background:#fff; border-radius:7px; width:28px; height:28px; display:flex; align-items:center; justify-content:center; color:var(--ink-soft); transform:rotate(180deg);}
.dp-nav.dp-nav-next{transform:none;}
.dp-nav:hover{background:var(--paper-2);}
.dp-weekdays{display:grid; grid-template-columns:repeat(7,1fr); text-align:center; font-size:10.5px; color:var(--muted); margin-bottom:4px;}
.dp-grid{display:grid; grid-template-columns:repeat(7,1fr); gap:3px;}
.dp-cell{aspect-ratio:1; display:flex; align-items:center; justify-content:center; font-size:12.5px;}
.dp-day{border:none; background:none; border-radius:8px; color:var(--ink);}
.dp-day:hover{background:var(--paper-2);}
.dp-day.dp-today{font-weight:700; color:var(--blue);}
.dp-day.dp-sel{background:var(--ink); color:#fff; font-weight:700;}
.dp-foot{display:flex; justify-content:space-between; gap:6px; margin-top:12px; border-top:1px solid var(--line); padding-top:10px;}
.dp-foot button{font-size:11.5px; padding:6px 8px;}

.money-grid{display:grid; grid-template-columns:repeat(3,1fr); gap:8px;}
.money-grid .field label{font-size:10.5px;}
.readout{font-family:'JetBrains Mono'; font-weight:600; font-size:14px;}

.summary-cards{display:grid; grid-template-columns:repeat(auto-fit,minmax(150px,1fr)); gap:10px; margin-bottom:16px;}
.stat{background:#fff; border:1px solid var(--line); border-radius:12px; padding:13px 15px;}
.stat .lbl{font-size:11px; color:var(--muted); margin-bottom:4px;}
.stat .val{font-family:'JetBrains Mono'; font-size:19px; font-weight:700;}
.stat.neg .val{color:var(--red);}
.stat.pos .val{color:var(--green);}
.stat.accent{background:var(--ink); color:var(--paper);}
.stat.accent .lbl{color:#c9cdcb;}

.list-item{border:1px solid var(--line); border-radius:10px; padding:11px 13px; margin-bottom:8px; background:var(--paper);}
.list-item .top{display:flex; justify-content:space-between; align-items:center; gap:8px;}
.list-item .top .t1{font-size:13.5px; font-weight:600;}
.list-item .top .t2{font-size:11.5px; color:var(--muted); font-family:'JetBrains Mono';}

.vendor-block{border:1px solid var(--line); border-radius:12px; margin-bottom:14px; overflow:hidden;}
.vendor-header{
  display:flex; justify-content:space-between; align-items:center; padding:13px 16px;
  background:var(--paper-2); cursor:pointer;
}
.vendor-header .vname{font-size:15.5px; font-weight:700;}
.vendor-header .vsub{font-size:11.5px; color:var(--muted); font-family:'JetBrains Mono'; margin-top:2px;}
.vendor-body{padding:16px; display:none;}
.vendor-body.open{display:block;}
.chev{transition:transform .15s ease; color:var(--muted); display:inline-flex;}
.chev.open{transform:rotate(90deg);}

.rq-toolbar{display:flex; gap:10px; margin-bottom:14px;}

/* 請購 (item) card - collapsible, with nested 支付 */
.rq-card{border:1px solid var(--line-strong); border-radius:10px; margin-bottom:10px; background:#fff; overflow:hidden;}
.rq-head{display:flex; justify-content:space-between; align-items:center; padding:11px 13px; background:var(--paper); cursor:pointer; gap:10px;}
.rq-head .rq-title{font-weight:700; font-size:14px; display:flex; align-items:center; gap:8px;}
.rq-head .rq-amt{font-size:12px; color:var(--muted); font-family:'JetBrains Mono'; white-space:nowrap;}
.rq-body{padding:13px; display:none;}
.rq-body.open{display:block;}
.rq-pay-list{margin-top:12px; padding-left:16px; border-left:3px solid var(--blue-soft);}
.rq-pay-list-label{font-size:11.5px; font-weight:700; color:var(--blue); margin-bottom:8px; display:flex; align-items:center; justify-content:space-between;}

.billing-card{border:1px solid var(--line-strong); border-radius:10px; padding:13px; margin-bottom:10px; background:#fff;}
.billing-card .bhead{display:flex; justify-content:space-between; align-items:center; margin-bottom:9px;}
.billing-card .bhead .item-name{font-weight:600; font-size:14px;}
.billing-row{display:grid; grid-template-columns:repeat(5,1fr); gap:8px; margin-bottom:9px;}
.billing-row.row2{grid-template-columns:repeat(4,1fr);}
.billing-row.row3{grid-template-columns:1fr 1fr 1fr 2fr; align-items:end; margin-bottom:0;}
.billing-row .field label{font-size:10px;}
.billing-row .field input,.billing-row .field select{padding:6px 8px; font-size:12.5px;}
.progress-pill{font-size:10.5px; padding:2px 8px; border-radius:999px; font-weight:600;}
.pp-未申請{background:#ECECE8; color:var(--muted);}
.pp-已申請{background:var(--orange-soft); color:var(--orange);}
.pp-審核中{background:var(--blue-soft); color:var(--blue);}
.pp-已核准{background:var(--purple-soft); color:var(--purple);}
.pp-已付款{background:var(--green-soft); color:var(--green);}

.mini-grid{display:grid; grid-template-columns:repeat(auto-fill,minmax(130px,1fr)); gap:8px;}
.mini-grid .field label{font-size:10px;}
.mini-grid .field input,.mini-grid .field select{padding:6px 8px; font-size:12.5px;}

.task-cols{display:grid; grid-template-columns:1fr 1fr; gap:14px;}
.task-col h4{font-size:14px; display:flex; align-items:center; gap:7px; margin-bottom:10px;}
.task-item{border:1px solid var(--line); border-left:4px solid var(--line-strong); border-radius:10px; padding:11px 13px; margin-bottom:8px; background:#fff;}
.task-item.tp-待處理{border-left-color:var(--blue);}
.task-item.tp-進行中{border-left-color:var(--red);}
.task-item.tp-已完成{border-left-color:var(--green); opacity:0.75;}
.task-item.tp-overdue{border-left-color:var(--red-strong); background:var(--red-soft);}
.task-item .content{font-size:13.5px; margin-bottom:4px;}
.task-item .meta{display:flex; justify-content:space-between; align-items:center; font-size:11px; color:var(--muted);}
.progress-select{border:1px solid var(--line-strong); background:#fff; border-radius:6px; padding:3px 8px; font-size:11px; font-weight:600;}
.progress-select.tp-待處理{color:var(--blue); border-color:var(--blue);}
.progress-select.tp-進行中{color:var(--red); border-color:var(--red);}
.progress-select.tp-已完成{color:var(--green); border-color:var(--green);}

/* inbox overview - single-line editable row list */
.inbox-company-section{margin-bottom:26px;}
.inbox-company-title{display:flex; align-items:center; gap:9px; font-size:17px; font-weight:700; margin-bottom:10px;}
.inbox-head-row{display:grid; grid-template-columns:20% 1fr 118px 104px 28px; gap:12px; padding:0 16px; font-size:10.5px; font-weight:700; color:var(--muted); text-transform:uppercase; letter-spacing:.04em; margin-bottom:6px;}
.inbox-list{display:flex; flex-direction:column; gap:8px;}
.inbox-row{display:grid; grid-template-columns:20% 1fr 118px 104px 28px; gap:12px; align-items:center; background:#fff; border:1px solid var(--line); border-left:4px solid var(--line-strong); border-radius:11px; padding:10px 16px; transition:box-shadow .12s ease, transform .12s ease;}
.inbox-row:hover{box-shadow:0 6px 18px rgba(20,22,21,0.08); transform:translateY(-1px);}
.inbox-row.tp-待處理{border-left-color:var(--blue);}
.inbox-row.tp-進行中{border-left-color:var(--red);}
.inbox-row.tp-已完成{border-left-color:var(--green);}
.inbox-row.tp-overdue{border-left-color:var(--red-strong); background:var(--red-soft);}
.inbox-row .ib-case-col select, .inbox-row .ib-case-col input,
.inbox-row .ib-content-col input, .inbox-row .ib-date-col input{
  border:1px solid var(--line-strong); border-radius:6px; padding:7px 9px; font-size:12.5px; width:100%; background:#fff; color:var(--ink);
}
.inbox-row .ib-date-col input.roc-date{font-family:'JetBrains Mono';}
.inbox-row .ib-overdue-tag{font-size:9.5px; color:var(--red-strong); font-weight:700; margin-top:2px;}
.inbox-row .ib-progress-col select{width:100%;}
.inbox-row .ib-del-col{display:flex; align-items:center; justify-content:center;}
.btn-icon-del{border:none; background:none; color:var(--muted); padding:5px; border-radius:6px; display:flex; align-items:center; justify-content:center;}
.btn-icon-del:hover{background:var(--red-soft); color:var(--red-strong);}
.inbox-empty{color:var(--muted); font-size:12.5px; padding:14px 16px; background:#fff; border:1px dashed var(--line-strong); border-radius:11px;}

.modal-backdrop{position:fixed; inset:0; background:rgba(20,22,21,0.5); z-index:100; display:flex; align-items:center; justify-content:center; padding:20px;}
.modal{background:#fff; border-radius:14px; padding:22px; width:100%; max-width:440px; max-height:85vh; overflow-y:auto;}
.modal h3{margin-top:0;}
.modal-actions{display:flex; justify-content:flex-end; gap:8px; margin-top:16px;}

.toast{position:fixed; bottom:22px; left:50%; transform:translateX(-50%); background:var(--ink); color:#fff; padding:10px 18px; border-radius:999px; font-size:13px; z-index:200; box-shadow:var(--shadow);}

.report-panel{margin-top:6px;}
.report-type-tabs{display:flex; gap:6px; flex-wrap:wrap; margin-bottom:14px;}
.ctab{
  border:1px solid var(--line-strong); background:#fff; border-radius:999px; padding:6px 14px;
  font-size:13px; display:flex; align-items:center; gap:6px; color:var(--ink-soft);
}
.ctab.active{background:var(--ink); color:var(--paper); border-color:var(--ink);}

#printArea{display:none;}
.pr-page{background:#fff; border:1px solid var(--line); padding:26px; font-size:12.5px;}
.pr-head{display:flex; justify-content:space-between; align-items:flex-start; border-bottom:2px solid var(--ink); padding-bottom:12px; margin-bottom:16px;}
.pr-head .lh-text .t1{font-size:20px; font-weight:700; font-family:'Barlow Condensed';}
.pr-head .lh-text .t2{font-size:11px; color:var(--muted);}
.pr-head .meta{text-align:right; font-size:11px; color:var(--muted);}
.pr-table{width:100%; border-collapse:collapse; font-size:11px; margin-bottom:16px;}
.pr-table th,.pr-table td{border:1px solid #999; padding:5px 6px; text-align:left;}
.pr-table th{background:#EFEFEC; font-weight:700;}
.pr-table td.num{text-align:right; font-family:'JetBrains Mono';}
.pr-section-title{font-weight:700; font-size:13.5px; margin:16px 0 8px; border-left:4px solid var(--ink); padding-left:8px;}

@media print{
  body *{visibility:hidden;}
  #printArea, #printArea *{visibility:visible;}
  #printArea{display:block !important; position:absolute; top:0; left:0; width:100%;}
  .pr-page{border:none; padding:0;}
  @page{margin:14mm;}
}
.loading{text-align:center; padding:80px 20px; color:var(--muted); font-size:14px;}
</style>
</head>
<body>
<div id="app"></div>
<div id="printArea"></div>

<script>
/* ============================================================
   工程案卷 · 專案紀錄管理系統
   ============================================================ */

const COMPANIES = [
  {id:'green', name:'綠林興業', color:'#1F7A5C', soft:'#E4F1EB'},
  {id:'red', name:'紅林建設', color:'#B3453F', soft:'#F5E7E5'},
  {id:'orange', name:'成豐營造', color:'#B8792A', soft:'#F6EBDA'},
];
const PROGRESS_OPTS = ['未申請','已申請','審核中','已核准','已付款']; // 請款進度
const TASK_PROGRESS = ['待處理','進行中','已完成']; // 代辦事項進度

/* ---------- icon set (line-style svg, currentColor) ---------- */
const ICONS = {
  folder: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" width="16" height="16"><path d="M3 7a2 2 0 0 1 2-2h4l2 2h8a2 2 0 0 1 2 2v8a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V7z"/></svg>`,
  listCheck: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" width="16" height="16"><path d="M9 6h11M9 12h11M9 18h11"/><path d="M3.5 6l1 1 2-2"/><path d="M3.5 12l1 1 2-2"/><path d="M3.5 18l1 1 2-2"/></svg>`,
  plus: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" width="14" height="14"><path d="M12 5v14M5 12h14"/></svg>`,
  printer: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" width="15" height="15"><path d="M6 9V3h12v6"/><rect x="4" y="9" width="16" height="8" rx="1.5"/><path d="M6 17h12v4H6z"/></svg>`,
  chevron: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" width="12" height="12"><path d="M9 6l6 6-6 6"/></svg>`,
  bell: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" width="16" height="16"><path d="M18 8a6 6 0 1 0-12 0c0 7-3 9-3 9h18s-3-2-3-9"/><path d="M13.7 21a2 2 0 0 1-3.4 0"/></svg>`,
  calendarDay: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" width="19" height="19"><rect x="3" y="4" width="18" height="18" rx="3"/><path d="M16 2v4M8 2v4M3 10h18"/><circle cx="12" cy="15" r="1.6" fill="currentColor" stroke="none"/></svg>`,
  calendarWeek: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" width="19" height="19"><rect x="3" y="4" width="18" height="18" rx="3"/><path d="M16 2v4M8 2v4M3 10h18"/><path d="M8 15h8"/></svg>`,
  trash: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" width="13" height="13"><path d="M4 7h16M9 7V4h6v3M6 7l1 13h10l1-13"/></svg>`,
  arrowDownRight: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" width="12" height="12"><path d="M7 7l10 10M17 8v9h-9"/></svg>`,
  arrowUpRight: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" width="12" height="12"><path d="M7 17L17 7M8 7h9v9"/></svg>`,
  note: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" width="16" height="16"><path d="M14 3H6a2 2 0 0 0-2 2v14a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V9z"/><path d="M14 3v6h6"/><path d="M8 13h8M8 17h5"/></svg>`,
};
function icon(name, extraStyle){ return `<span class="ic" style="${extraStyle||''}">${ICONS[name]||''}</span>`; }

let state = {
  projectIndex: [],   // [{id, code, name, companyId}]
  projects: {},        // id -> full project object
  tasks: {},            // projectId -> [task,...]
  misc: [],              // 其他交辦(不分案件) -> [{id, content, source, date, progress, note}]
  loaded:false,
};

let view = {
  section:'cases',        // 'cases' | 'inbox'
  selectedCompany:null,
  expandedCompanies:{},
  projectId:null,
  tab:'overview',         // 'overview'(總表) | 'budget'(請款詳細表) | 'tasks'(代辦事項)
  expandedVendor:null,
  expandedItems:{},
  reportType:'budget',
};

function uid(){ return 'id_' + Date.now().toString(36) + Math.random().toString(36).slice(2,8); }
function num(v){ const n = parseFloat(v); return isNaN(n) ? 0 : n; }
function fmt(n){ n = num(n); return n.toLocaleString('zh-TW', {maximumFractionDigits:0}); }
function companyOf(id){ return COMPANIES.find(c=>c.id===id) || COMPANIES[0]; }
function todayISO(){ return new Date().toISOString().slice(0,10); }
function esc(s){
  return String(s==null?'':s).replace(/[&<>"']/g, m=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[m]));
}

/* ===================== 民國日期 helpers ===================== */
function fmtRoc(iso){
  if(!iso) return '';
  const parts = String(iso).split('-');
  if(parts.length!==3) return '';
  const gy = parseInt(parts[0],10);
  if(isNaN(gy)) return '';
  return `${gy-1911}/${parseInt(parts[1],10)}/${parseInt(parts[2],10)}`;
}
function fmtRocToday(){ return fmtRoc(todayISO()); }
function parseRocInput(str){
  if(str==null) return null;
  const s = String(str).trim();
  if(s==='') return '';
  const m = s.match(/^(\d{1,3})[\/\-\.](\d{1,2})[\/\-\.](\d{1,2})$/);
  if(!m) return null;
  const ry = parseInt(m[1],10), mo = parseInt(m[2],10), da = parseInt(m[3],10);
  if(mo<1||mo>12||da<1||da>31) return null;
  const gy = ry + 1911;
  return `${gy}-${String(mo).padStart(2,'0')}-${String(da).padStart(2,'0')}`;
}
function rocField(label, attrHtml, iso, blue){
  return `<div class="field"><label${blue?' class="blue-label"':''}>${label}</label><input type="text" class="roc-date${blue?' blue-input':''}" placeholder="點選日期" data-roc="1" ${attrHtml} value="${esc(fmtRoc(iso))}"></div>`;
}
function readRocFromInput(inp){
  const raw = inp.value;
  if(!inp.classList.contains('roc-date')) return {ok:true, value:raw};
  const parsed = parseRocInput(raw);
  if(parsed===null){
    showToast('日期格式錯誤,請輸入民國年/月/日,例如 113/7/30');
    return {ok:false};
  }
  return {ok:true, value:parsed};
}

/* ===================== 民國年曆日期選取器(取代手動輸入) ===================== */
function openDatePicker(inputEl){
  const old = document.getElementById('dp-root');
  if(old) old.remove();

  const rawIso = parseRocInput(inputEl.value);
  const base = rawIso ? new Date(rawIso+'T00:00:00') : new Date();
  let viewYear = base.getFullYear();
  let viewMonth = base.getMonth();
  const selectedIso = rawIso || null;

  const wrap = document.createElement('div');
  wrap.id = 'dp-root';
  document.body.appendChild(wrap);

  function pad(n){ return String(n).padStart(2,'0'); }

  function draw(){
    const first = new Date(viewYear, viewMonth, 1);
    const startWeekday = first.getDay();
    const daysInMonth = new Date(viewYear, viewMonth+1, 0).getDate();
    const rocYear = viewYear - 1911;
    const todayIso = todayISO();

    let cells = '';
    for(let i=0;i<startWeekday;i++){ cells += `<span class="dp-cell dp-empty"></span>`; }
    for(let day=1; day<=daysInMonth; day++){
      const iso = `${viewYear}-${pad(viewMonth+1)}-${pad(day)}`;
      const isSel = iso===selectedIso;
      const isToday = iso===todayIso;
      cells += `<button type="button" class="dp-cell dp-day ${isSel?'dp-sel':''} ${isToday?'dp-today':''}" data-iso="${iso}">${day}</button>`;
    }

    wrap.innerHTML = `
    <div class="dp-backdrop">
      <div class="dp-panel" onclick="event.stopPropagation()">
        <div class="dp-head">
          <button type="button" class="dp-nav" data-nav="-1">${ICONS.chevron}</button>
          <div class="dp-title">民國 ${rocYear} 年 ${viewMonth+1} 月</div>
          <button type="button" class="dp-nav dp-nav-next" data-nav="1">${ICONS.chevron}</button>
        </div>
        <div class="dp-weekdays"><span>日</span><span>一</span><span>二</span><span>三</span><span>四</span><span>五</span><span>六</span></div>
        <div class="dp-grid">${cells}</div>
        <div class="dp-foot">
          <button type="button" class="btn-ghost" data-dp="today">今天</button>
          <button type="button" class="btn-ghost" data-dp="clear">清除日期</button>
          <button type="button" class="btn-ghost" data-dp="cancel">取消</button>
        </div>
      </div>
    </div>`;

    function commit(iso){
      inputEl.value = fmtRoc(iso);
      wrap.remove();
      inputEl.dispatchEvent(new Event('change', {bubbles:true}));
    }

    wrap.querySelector('.dp-backdrop').addEventListener('click', ()=> wrap.remove());
    wrap.querySelectorAll('[data-nav]').forEach(b=>{
      b.addEventListener('click', ()=>{
        viewMonth += parseInt(b.getAttribute('data-nav'),10);
        if(viewMonth<0){ viewMonth=11; viewYear--; }
        if(viewMonth>11){ viewMonth=0; viewYear++; }
        draw();
      });
    });
    wrap.querySelectorAll('.dp-day').forEach(b=>{
      b.addEventListener('click', ()=> commit(b.getAttribute('data-iso')));
    });
    wrap.querySelector('[data-dp="today"]').addEventListener('click', ()=> commit(todayISO()));
    wrap.querySelector('[data-dp="clear"]').addEventListener('click', ()=>{
      inputEl.value = '';
      wrap.remove();
      inputEl.dispatchEvent(new Event('change', {bubbles:true}));
    });
    wrap.querySelector('[data-dp="cancel"]').addEventListener('click', ()=> wrap.remove());
  }
  draw();
}

function showToast(msg){
  const el = document.createElement('div');
  el.className = 'toast';
  el.textContent = msg;
  document.body.appendChild(el);
  setTimeout(()=>el.remove(), 2200);
}

/* 自訂確認彈窗(取代 window.confirm,因為在部分預覽環境中原生 confirm() 會被封鎖直接視為取消) */
function askConfirm(message){
  return new Promise((resolve)=>{
    const wrap = document.createElement('div');
    wrap.innerHTML = `
      <div class="modal-backdrop">
        <div class="modal" style="max-width:360px;" onclick="event.stopPropagation()">
          <h3 style="margin-top:0;">確認</h3>
          <div style="font-size:13.5px; color:var(--ink-soft); margin-bottom:16px;">${esc(message)}</div>
          <div class="modal-actions">
            <button class="btn-ghost" data-ac="cancel">取消</button>
            <button class="btn-primary" data-ac="ok" style="background:var(--red-strong); border-color:var(--red-strong);">確定</button>
          </div>
        </div>
      </div>`;
    document.body.appendChild(wrap);
    const cleanup = (result)=>{ wrap.remove(); resolve(result); };
    wrap.querySelector('.modal-backdrop').addEventListener('click', ()=>cleanup(false));
    wrap.querySelector('[data-ac="cancel"]').addEventListener('click', ()=>cleanup(false));
    wrap.querySelector('[data-ac="ok"]').addEventListener('click', ()=>cleanup(true));
  });
}

/* ===================== week range helpers (for reminders) ===================== */
function startOfWeekISO(){
  const d = new Date();
  const day = d.getDay();
  const diffToMon = (day===0?-6:1-day);
  d.setDate(d.getDate()+diffToMon);
  return d.toISOString().slice(0,10);
}
function endOfWeekISO(){
  const s = startOfWeekISO();
  const d = new Date(s);
  d.setDate(d.getDate()+6);
  return d.toISOString().slice(0,10);
}
function reminderStats(){
  const rows = allPendingTasks();
  const today = todayISO();
  const wkStart = startOfWeekISO(), wkEnd = endOfWeekISO();
  const todayCount = rows.filter(t=>t.date===today).length;
  const weekCount = rows.filter(t=>t.date && t.date>=wkStart && t.date<=wkEnd).length;
  return {todayCount, weekCount, total: rows.length};
}

/* ===================== storage layer ===================== */
async function loadAll(){
  try{
    const idxRes = await window.storage.get('project-index', true).catch(()=>null);
    state.projectIndex = idxRes ? JSON.parse(idxRes.value) : [];
  }catch(e){ state.projectIndex = []; }

  for(const p of state.projectIndex){
    try{
      const r = await window.storage.get('project:'+p.id, true).catch(()=>null);
      if(r) state.projects[p.id] = JSON.parse(r.value);
    }catch(e){}
    try{
      const r2 = await window.storage.get('tasks:'+p.id, true).catch(()=>null);
      if(r2) state.tasks[p.id] = JSON.parse(r2.value);
      else state.tasks[p.id] = [];
    }catch(e){ state.tasks[p.id] = []; }
    (state.tasks[p.id]||[]).forEach(t=>{
      if(!t.progress){
        t.progress = t.status==='done' ? '已完成' : '待處理';
      }
    });
  }

  try{
    const mr = await window.storage.get('misc-tasks', true).catch(()=>null);
    state.misc = mr ? JSON.parse(mr.value) : [];
  }catch(e){ state.misc = []; }
  state.misc.forEach(t=>{ if(!t.progress) t.progress = '待處理'; });

  state.loaded = true;
}
async function persistMisc(){
  try{ await window.storage.set('misc-tasks', JSON.stringify(state.misc||[]), true); }
  catch(e){ showToast('儲存其他交辦失敗'); }
}

async function persistIndex(){
  try{ await window.storage.set('project-index', JSON.stringify(state.projectIndex), true); }
  catch(e){ showToast('儲存索引失敗,請檢查網路'); }
}
async function persistProject(id){
  try{ await window.storage.set('project:'+id, JSON.stringify(state.projects[id]), true); }
  catch(e){ showToast('儲存專案失敗'); }
}
async function persistTasks(id){
  try{ await window.storage.set('tasks:'+id, JSON.stringify(state.tasks[id]||[]), true); }
  catch(e){ showToast('儲存交代事項失敗'); }
}

/* ===================== data model helpers ===================== */
function newProject(companyId, code, name){
  return {
    id: uid(), companyId, code, name, createdAt: todayISO(),
    estimate:{untaxed:0, tax:0},
    contract:{untaxed:0, tax:0},
    changeOrders:[],
    gprManual:null,
    vendors:[],
  };
}
function taxed(o){ return num(o.untaxed) + num(o.tax); }
function contractTotal(p){
  let untaxed = num(p.contract.untaxed), tax = num(p.contract.tax);
  (p.changeOrders||[]).forEach(c=>{ untaxed += num(c.untaxed); tax += num(c.tax); });
  return {untaxed, tax, taxed: untaxed+tax};
}
function vendorQuote(v){
  let untaxed=0, tax=0;
  (v.items||[]).forEach(it=>{ untaxed += num(it.untaxed); tax += num(it.tax); });
  return {untaxed, tax, taxed: untaxed+tax};
}
function vendorActual(v){
  let untaxed=0, tax=0;
  (v.billings||[]).forEach(b=>{ untaxed += num(b.untaxed); tax += num(b.tax); });
  return {untaxed, tax, taxed: untaxed+tax};
}
function vendorPayable(v){
  const a = vendorActual(v), q = vendorQuote(v);
  return {untaxed:a.untaxed-q.untaxed, tax:a.tax-q.tax, taxed:a.taxed-q.taxed};
}
function projectQuoteTotal(p){
  let untaxed=0,tax=0;
  (p.vendors||[]).forEach(v=>{ const q=vendorQuote(v); untaxed+=q.untaxed; tax+=q.tax; });
  return {untaxed,tax,taxed:untaxed+tax};
}
function projectActualTotal(p){
  let untaxed=0,tax=0;
  (p.vendors||[]).forEach(v=>{ const a=vendorActual(v); untaxed+=a.untaxed; tax+=a.tax; });
  return {untaxed,tax,taxed:untaxed+tax};
}
function projectPayable(p){
  const a=projectActualTotal(p), q=projectQuoteTotal(p);
  return {untaxed:a.untaxed-q.untaxed, tax:a.tax-q.tax, taxed:a.taxed-q.taxed};
}
function projectGP(p){ return contractTotal(p).taxed - projectQuoteTotal(p).taxed; }
function projectGPR(p){
  if(p.gprManual !== null && p.gprManual !== undefined && p.gprManual !== '') return num(p.gprManual);
  const ct = contractTotal(p).taxed;
  const at = projectActualTotal(p).taxed;
  if(!at) return 0;
  return ct / at * 100;
}
function isOverdue(t){
  if(t.progress==='已完成' || !t.date) return false;
  return t.date < todayISO();
}
function allPendingTasks(){
  const rows = [];
  state.projectIndex.forEach(idx=>{
    const list = state.tasks[idx.id] || [];
    list.filter(t=>t.progress!=='已完成').forEach(t=> rows.push({...t, projectId:idx.id, projectCode:idx.code, projectName:idx.name, companyId:idx.companyId}));
  });
  (state.misc||[]).filter(t=>t.progress!=='已完成').forEach(t=> rows.push({...t, projectId:null, projectCode:'', projectName:'其他交辦', companyId:null}));
  rows.sort((a,b)=> (a.date||'').localeCompare(b.date||''));
  return rows;
}
function pendingTaskCount(p){
  const list = state.tasks[p.id] || [];
  return list.filter(t=>t.direction==='to_me' && t.progress!=='已完成').length;
}

/* ===================== render root ===================== */
function render(){
  const app = document.getElementById('app');
  if(!state.loaded){ app.innerHTML = '<div class="loading">載入資料中…</div>'; return; }
  app.innerHTML = `
    <div class="sidebar">${renderSidebar()}</div>
    <div class="main">${renderMainContent()}</div>
  `;
  bindEvents();
}

function renderSidebar(){
  const pendingTotal = allPendingTasks().length;
  const rs = reminderStats();
  const companiesHtml = COMPANIES.map(c=>{
    const cases = state.projectIndex.filter(pi=>pi.companyId===c.id);
    const isOpen = !!view.expandedCompanies[c.id];
    return `
    <div class="sidenav-company-group">
      <button class="sidenav-company ${view.selectedCompany===c.id?'active':''}" data-action="select-company" data-company="${c.id}">
        <span class="dot" style="background:${c.color}"></span>${c.name}
        <span class="cnt">${cases.length}</span>
        <span class="chev ${isOpen?'open':''}">${ICONS.chevron}</span>
      </button>
      <div class="sidenav-caselist ${isOpen?'open':''}">
        ${cases.map(ci=>`<button class="sidenav-case ${view.projectId===ci.id?'active':''}" data-action="open-project" data-id="${ci.id}" title="${esc(ci.name||'')}">${esc(ci.code||'—')} ${esc(ci.name||'')}</button>`).join('') || '<div class="sidenav-empty">尚無案件</div>'}
      </div>
    </div>`;
  }).join('');

  return `
  <div class="brand">
    <div class="mark">薄</div>
    <div>
      <h1>工程案卷</h1>
      <div class="sub">薄膜工程 · 專案文書紀錄</div>
    </div>
  </div>
  <div class="sidenav">
    <button class="sidenav-item ${view.section==='cases'?'active':''}" data-action="nav-section" data-section="cases">${icon('folder')}案件總覽</button>
    ${companiesHtml}
    <button class="sidenav-item ${view.section==='inbox'?'active':''}" data-action="nav-section" data-section="inbox">${icon('listCheck')}代辦總覽${pendingTotal>0?`<span class="cnt-badge">${pendingTotal}</span>`:''}</button>
  </div>
  ${(rs.todayCount>0||rs.weekCount>0) ? `
  <div class="reminder-chip">
    ${icon('bell')}
    <div>今日 <b>${rs.todayCount}</b> 項 · 本週 <b>${rs.weekCount}</b> 項待辦</div>
  </div>` : ''}
  <div class="sidenav-bottom">
    <button class="btn-primary" data-action="new-project">${icon('plus')}新增案件</button>
  </div>`;
}

function renderMainContent(){
  if(view.section==='inbox') return renderInboxOverview();
  if(view.projectId && state.projects[view.projectId]) return renderProjectDetail(state.projects[view.projectId]);
  if(view.selectedCompany) return renderCompanyLanding(view.selectedCompany);
  return renderWelcome();
}

/* ===================== welcome screen (案件總覽) ===================== */
function renderWelcome(){
  return `
  <div class="main-header"><div><h2>${icon('folder')}案件總覽</h2><div class="sub">請選擇公司,查看該公司所有案件</div></div></div>
  <div class="welcome-cards">
    ${COMPANIES.map(c=>{
      const cases = state.projectIndex.filter(pi=>pi.companyId===c.id);
      let owe=0, pendingCnt=0;
      cases.forEach(ci=>{ const p=state.projects[ci.id]; if(p){ if(projectPayable(p).taxed!==0) owe++; pendingCnt += pendingTaskCount(p); } });
      return `
      <button class="welcome-card" data-action="select-company" data-company="${c.id}">
        <div class="wc-name"><span class="dot" style="width:11px;height:11px;border-radius:50%;background:${c.color};display:inline-block;"></span>${c.name}</div>
        <div class="wc-stat">案件數：<b>${cases.length}</b></div>
        <div class="wc-stat">應付未付案件：<b>${owe}</b></div>
        <div class="wc-stat">待辦事項：<b>${pendingCnt}</b></div>
      </button>`;
    }).join('')}
  </div>`;
}

/* ===================== company landing (案件列表) ===================== */
function renderCompanyLanding(companyId){
  const c = companyOf(companyId);
  const filtered = state.projectIndex.filter(p=>p.companyId===companyId);
  const header = `<div class="main-header"><div><h2><span class="dot" style="width:13px;height:13px;border-radius:50%;background:${c.color};display:inline-block;"></span>${c.name} · 案件列表</h2><div class="sub">共 ${filtered.length} 筆案件</div></div></div>`;

  if(filtered.length===0){
    return header + `<div class="empty"><div class="big">此公司還沒有案件</div>點左側「新增案件」建立第一筆紀錄</div>`;
  }

  const cards = filtered.map(idx=>{
    const p = state.projects[idx.id];
    if(!p) return '';
    const payable = projectPayable(p);
    const pending = pendingTaskCount(p);
    const owe = payable.taxed !== 0;
    return `
    <div class="card" data-action="open-project" data-id="${p.id}">
      <div class="tab" style="background:${c.color}"></div>
      <div class="badges">
        ${pending>0 ? `<span class="badge pending">待辦 ${pending}</span>` : ''}
        ${owe ? `<span class="badge owe">${payable.taxed>0?'超支':'未付'}</span>` : ''}
      </div>
      <div class="code">${esc(p.code||'—')}</div>
      <div class="name">${esc(p.name||'未命名案件')}</div>
      <div class="metrics">
        <span>合約含稅 <b>${fmt(contractTotal(p).taxed)}</b></span>
        <span>GP <b>${fmt(projectGP(p))}</b></span>
      </div>
    </div>`;
  }).join('');

  return header + `<div class="grid">${cards}</div>`;
}

/* ===================== inbox (代辦總覽) screen ===================== */
function inboxCaseSelect(companyId, currentPid, taskId){
  const cases = state.projectIndex.filter(pi=>pi.companyId===companyId);
  if(!cases.length) return `<div style="font-size:11.5px; color:var(--muted);">此公司尚無案件</div>`;
  return `<select class="ib-case" data-ibcase="${currentPid}|${taskId}">
    ${cases.map(ci=>`<option value="${ci.id}" ${ci.id===currentPid?'selected':''}>${esc(ci.code||'—')} ${esc(ci.name||'')}</option>`).join('')}
  </select>`;
}
function renderInboxRow(t, origin, companyId){
  const overdue = isOverdue(t);
  const cls = overdue ? 'tp-overdue' : ('tp-'+(t.progress||'待處理'));
  const isMisc = origin==='m';
  const firstCol = isMisc
    ? `<input data-ibfield="m|${t.id}|source" value="${esc(t.source||'')}" placeholder="案件/對象(選填)">`
    : inboxCaseSelect(companyId, origin, t.id);
  return `
  <div class="inbox-row ${cls}">
    <div class="ib-case-col">${firstCol}</div>
    <div class="ib-content-col">
      <input data-ibfield="${origin}|${t.id}|content" value="${esc(t.content||'')}" placeholder="輸入代辦內容">
    </div>
    <div class="ib-date-col">
      <input type="text" class="roc-date" placeholder="點選日期" data-roc="1" data-ibfield="${origin}|${t.id}|date" value="${esc(fmtRoc(t.date))}">
      ${overdue ? `<div class="ib-overdue-tag">⚠ 已逾期</div>` : ''}
    </div>
    <div class="ib-progress-col">
      <select class="progress-select ${cls}" data-ibfield="${origin}|${t.id}|progress">
        ${TASK_PROGRESS.map(o=>`<option value="${o}" ${t.progress===o?'selected':''}>${o}</option>`).join('')}
      </select>
    </div>
    <div class="ib-del-col">
      <button class="btn-icon-del" data-action="del-ibtask" data-origin="${origin}" data-tid="${t.id}" title="刪除">${icon('trash')}</button>
    </div>
  </div>`;
}
function renderInboxOverview(){
  const rs = reminderStats();
  const header = `<div class="main-header"><div><h2>${icon('listCheck')}代辦總覽</h2><div class="sub">一次檢視三家公司所有進行中的代辦事項(不含已完成),可直接在此新增、編輯與指派案件</div></div></div>`;
  const addBtn = `<button class="btn-ghost" data-action="new-inbox-task" style="margin:10px 0 16px;">${icon('plus')}新增代辦</button>`;

  const banner = `
  <div class="reminder-banner">
    <div class="reminder-card ${rs.todayCount>0?'urgent':''}">
      <div class="ric-icon">${ICONS.calendarDay}</div>
      <div><div class="ric-num">${rs.todayCount}</div><div class="ric-label">今日須完成代辦</div></div>
    </div>
    <div class="reminder-card">
      <div class="ric-icon">${ICONS.calendarWeek}</div>
      <div><div class="ric-num">${rs.weekCount}</div><div class="ric-label">本週共有代辦事項</div></div>
    </div>
    <div class="reminder-card">
      <div class="ric-icon">${ICONS.bell}</div>
      <div><div class="ric-num">${rs.total}</div><div class="ric-label">全部未完成代辦</div></div>
    </div>
  </div>`;

  const sections = COMPANIES.map(c=>{
    const caseIds = state.projectIndex.filter(pi=>pi.companyId===c.id).map(pi=>pi.id);
    const rows = [];
    caseIds.forEach(pid=>{
      (state.tasks[pid]||[]).filter(t=>t.progress!=='已完成').forEach(t=>rows.push({t, pid}));
    });
    rows.sort((a,b)=>(a.t.date||'').localeCompare(b.t.date||''));
    const body = rows.length ? rows.map(r=>renderInboxRow(r.t, r.pid, c.id)).join('') : `<div class="inbox-empty">目前沒有待處理事項</div>`;

    return `
    <div class="inbox-company-section">
      <div class="inbox-company-title"><span class="dot" style="width:10px;height:10px;border-radius:50%;background:${c.color};display:inline-block;"></span>${c.name}</div>
      <div class="inbox-head-row"><span>案件</span><span>內容(備註)</span><span>日期</span><span>進度</span><span></span></div>
      <div class="inbox-list">${body}</div>
    </div>`;
  }).join('');

  const miscRows = (state.misc||[]).filter(t=>t.progress!=='已完成').slice().sort((a,b)=>(a.date||'').localeCompare(b.date||''));
  const miscBody = miscRows.length ? miscRows.map(t=>renderInboxRow(t,'m',null)).join('') : `<div class="inbox-empty">目前沒有其他交辦事項</div>`;

  const miscSection = `
    <div class="inbox-company-section">
      <div class="inbox-company-title">${icon('note')}其他交辦(不分案件)</div>
      <div class="inbox-head-row"><span>案件/對象</span><span>內容(備註)</span><span>日期</span><span>進度</span><span></span></div>
      <div class="inbox-list">${miscBody}</div>
    </div>`;

  return header + addBtn + banner + sections + miscSection;
}

/* ===================== 新增代辦(選擇歸屬)彈窗 ===================== */
function renderNewInboxTaskModal(){
  return `
  <div class="modal-backdrop" data-action="close-modal">
    <div class="modal" onclick="event.stopPropagation()">
      <h3>新增代辦</h3>
      <div class="field" style="margin-bottom:10px;">
        <label>歸屬</label>
        <select id="it-scope">
          ${COMPANIES.map(c=>`<option value="${c.id}">${c.name}</option>`).join('')}
          <option value="misc">其他交辦</option>
        </select>
      </div>
      <div class="field" id="it-case-wrap" style="margin-bottom:10px;">
        <label>案件</label>
        <select id="it-case"></select>
      </div>
      <div class="field" id="it-source-wrap" style="margin-bottom:10px; display:none;">
        <label>案件/對象(選填)</label>
        <input id="it-source" placeholder="例如：老闆、業主、行政">
      </div>
      <div class="modal-actions">
        <button class="btn-ghost" data-action="close-modal">取消</button>
        <button class="btn-primary" data-action="confirm-new-inbox-task">新增</button>
      </div>
    </div>
  </div>`;
}
function setupInboxTaskModal(root){
  const scopeSel = root.querySelector('#it-scope');
  const caseWrap = root.querySelector('#it-case-wrap');
  const caseSel = root.querySelector('#it-case');
  const sourceWrap = root.querySelector('#it-source-wrap');
  function sync(){
    const v = scopeSel.value;
    if(v==='misc'){
      caseWrap.style.display='none';
      sourceWrap.style.display='';
    } else {
      caseWrap.style.display='';
      sourceWrap.style.display='none';
      const cases = state.projectIndex.filter(pi=>pi.companyId===v);
      caseSel.innerHTML = cases.length
        ? cases.map(ci=>`<option value="${ci.id}">${esc(ci.code||'—')} ${esc(ci.name||'')}</option>`).join('')
        : `<option value="">(此公司尚無案件)</option>`;
    }
  }
  scopeSel.addEventListener('change', sync);
  sync();
}


/* ===================== project detail ===================== */
function renderProjectDetail(p){
  const c = companyOf(p.companyId);
  const tabs = [
    ['overview','總表'],
    ['budget','請款詳細表'],
    ['tasks','代辦事項' + (pendingTaskCount(p)>0 ? ` (${pendingTaskCount(p)})` : '')],
  ];
  return `
  <button class="back-link" data-action="back-to-company">${ICONS.chevron.replace('M9 6l6 6-6 6','M15 6l-6 6 6 6')} 返回 ${c.name} 案件列表</button>
  <div class="detail-head">
    <div>
      <div class="dtitle">
        <span class="code-badge">${esc(p.code||'—')}</span>
        <h2>${esc(p.name||'未命名案件')}</h2>
      </div>
      <div class="company-chip" style="margin-top:8px;"><span class="dot" style="background:${c.color}"></span>${c.name}</div>
    </div>
    <button class="btn-danger" data-action="delete-project" data-id="${p.id}">${icon('trash')}刪除此案件</button>
  </div>
  <div class="tabs">
    ${tabs.map(([k,l])=>`<button class="tabbtn ${view.tab===k?'active':''}" data-action="switch-tab" data-tab="${k}">${l}</button>`).join('')}
  </div>
  <div class="panel">
    ${view.tab==='overview' ? renderOverview(p) : ''}
    ${view.tab==='budget' ? renderBudget(p) : ''}
    ${view.tab==='tasks' ? renderTasks(p) : ''}
  </div>`;
}

function moneyFields(kind, path, obj, label){
  return `
  <div class="section" style="padding:14px 16px;">
    <div style="font-size:12.5px; font-weight:700; color:var(--ink-soft); margin-bottom:8px;">${label}</div>
    <div class="money-grid">
      <div class="field num"><label>未稅</label><input type="number" data-amt="${kind}::${path}::untaxed" value="${obj.untaxed||0}"></div>
      <div class="field num"><label>稅金(自動5%)</label><div class="readout" style="padding:8px 0;">${fmt(obj.tax||0)}</div></div>
      <div class="field num"><label>含稅</label><input type="number" data-amt="${kind}::${path}::taxed" value="${taxed(obj)}"></div>
    </div>
  </div>`;
}
function moneyMiniFields(kind, path, obj){
  return `
    <div class="field num"><label>未稅</label><input type="number" data-amt="${kind}::${path}::untaxed" value="${obj.untaxed||0}"></div>
    <div class="field num"><label>稅金(自動)</label><div class="readout" style="padding:6px 0; font-size:13px;">${fmt(obj.tax||0)}</div></div>
    <div class="field num"><label>含稅</label><input type="number" data-amt="${kind}::${path}::taxed" value="${taxed(obj)}"></div>`;
}
function applyAutoTax(obj, field, rawVal){
  const v = num(rawVal);
  if(field==='untaxed'){
    obj.untaxed = v;
    obj.tax = Math.round(v*0.05);
  } else {
    const untaxedVal = Math.round(v/1.05);
    obj.untaxed = untaxedVal;
    obj.tax = Math.round(v - untaxedVal);
  }
}
function resolveAmtObj(kind, path){
  const p = state.projects[view.projectId];
  if(!p) return null;
  if(kind==='top') return p[path];
  if(kind==='co') return (p.changeOrders||[]).find(c=>c.id===path);
  if(kind==='item'){ const [vid,iid]=path.split('|'); const v=(p.vendors||[]).find(v=>v.id===vid); return v ? (v.items||[]).find(i=>i.id===iid) : null; }
  if(kind==='billing'){ const [vid,bid]=path.split('|'); const v=(p.vendors||[]).find(v=>v.id===vid); return v ? (v.billings||[]).find(b=>b.id===bid) : null; }
  return null;
}

/* ===================== 總表 (overview) ===================== */
function renderOverview(p){
  const ct = contractTotal(p);
  const qt = projectQuoteTotal(p);
  const at = projectActualTotal(p);
  const pay = projectPayable(p);
  const gp = projectGP(p);
  const gpr = projectGPR(p);

  return `
  <div class="section">
    <h3>基本資料</h3>
    <div class="field-row">
      <div class="field"><label>工程代號</label><input data-field="code" value="${esc(p.code||'')}"></div>
      <div class="field"><label>工程名稱</label><input data-field="name" value="${esc(p.name||'')}"></div>
    </div>
    <div class="field">
      <label>所屬公司</label>
      <select data-field="companyId">
        ${COMPANIES.map(c=>`<option value="${c.id}" ${p.companyId===c.id?'selected':''}>${c.name}</option>`).join('')}
      </select>
    </div>
  </div>

  <div class="summary-cards">
    <div class="stat"><div class="lbl">預估成本(含稅)</div><div class="val">${fmt(taxed(p.estimate))}</div></div>
    <div class="stat"><div class="lbl">合約金額(含稅)</div><div class="val">${fmt(ct.taxed)}</div></div>
    <div class="stat"><div class="lbl">發包成本(含稅)</div><div class="val">${fmt(qt.taxed)}</div></div>
    <div class="stat"><div class="lbl">實際支出(含稅)</div><div class="val">${fmt(at.taxed)}</div></div>
    <div class="stat ${pay.taxed>0?'neg':pay.taxed<0?'pos':''}"><div class="lbl">應付未付</div><div class="val">${fmt(pay.taxed)}</div></div>
    <div class="stat accent"><div class="lbl">GP 毛利(含稅)</div><div class="val">${fmt(gp)}</div></div>
  </div>

  ${moneyFields('top', 'estimate', p.estimate, '預估成本')}
  ${moneyFields('top', 'contract', p.contract, '合約金額(原始)')}

  <div class="section">
    <h3>合約追加減 <span class="cnt">${(p.changeOrders||[]).length} 筆</span></h3>
    ${(p.changeOrders||[]).map(co=>`
      <div class="list-item">
        <div class="top">
          <span class="t1">${esc(co.reason||'未填寫原因')}</span>
          <button class="btn-small" data-action="del-change-order" data-cid="${co.id}">${icon('trash')}刪除</button>
        </div>
        <div class="mini-grid" style="margin-top:8px;">
          ${rocField('日期', `data-co="${co.id}.date"`, co.date)}
          <div class="field"><label>原因</label><input data-co="${co.id}.reason" value="${esc(co.reason||'')}"></div>
          ${moneyMiniFields('co', co.id, co)}
        </div>
      </div>`).join('') || '<div style="color:var(--muted); font-size:13px;">尚無追加減紀錄</div>'}
    <button class="btn-ghost" data-action="add-change-order" style="margin-top:6px;">${icon('plus')}新增追加減</button>
    <div style="margin-top:10px; font-size:13px; color:var(--muted);">合約金額總計(含追加減,含稅)：<b class="readout">${fmt(ct.taxed)}</b></div>
  </div>

  <div class="section">
    <h3>GP / GPR</h3>
    <div class="field-row">
      <div class="field"><label>GP 毛利(含稅,自動計算＝合約含稅－發包含稅)</label><div class="readout" style="padding:8px 0;">${fmt(gp)}</div></div>
      <div class="field num"><label>GPR 毛利率 %(可手動覆寫,預設＝合約含稅÷實際支出含稅)</label><input type="number" step="0.01" data-field="gprManual" placeholder="${gpr.toFixed(2)}" value="${p.gprManual!==null && p.gprManual!==undefined && p.gprManual!=='' ? p.gprManual : ''}"></div>
    </div>
    ${p.gprManual!==null && p.gprManual!==undefined && p.gprManual!=='' ? '<button class="btn-small" data-action="reset-gpr">還原自動計算</button>' : ''}
  </div>

  <div class="section report-panel">
    <h3>報表輸出</h3>
    <div class="report-type-tabs">
      ${[['budget','預算與請款總表'],['vendor','廠商請款明細'],['tasks','代辦事項紀錄']].map(([k,l])=>`<button class="ctab ${view.reportType===k?'active':''}" data-action="set-report-type" data-rt="${k}">${l}</button>`).join('')}
    </div>
    <button class="btn-primary" data-action="do-print" data-id="${p.id}">${icon('printer')}列印 / 另存為 PDF</button>
    <div style="font-size:12px; color:var(--muted); margin-top:8px;">按下後會開啟系統列印視窗,選擇「另存為 PDF」即可產出 PDF 檔。</div>
  </div>`;
}

/* ===================== 請款詳細表 (budget / billing) ===================== */
function renderBudget(p){
  const at = projectActualTotal(p), qt = projectQuoteTotal(p), pay = projectPayable(p);
  return `
  <div class="summary-cards">
    <div class="stat"><div class="lbl">發包成本合計(含稅)</div><div class="val">${fmt(qt.taxed)}</div></div>
    <div class="stat"><div class="lbl">實際支出合計(含稅)</div><div class="val">${fmt(at.taxed)}</div></div>
    <div class="stat ${pay.taxed>0?'neg':pay.taxed<0?'pos':''}"><div class="lbl">應付未付合計</div><div class="val">${fmt(pay.taxed)}</div></div>
  </div>
  ${renderTagSummary(p)}

  <div class="section">
    <h3>廠商 <span class="cnt">${(p.vendors||[]).length} 家</span></h3>
    ${(p.vendors||[]).map(v=>renderVendorBlock(p, v)).join('') || '<div style="color:var(--muted); font-size:13px;">尚無廠商,請新增</div>'}
    <button class="btn-ghost" data-action="add-vendor" style="margin-top:4px;">${icon('plus')}新增廠商</button>
  </div>`;
}

function renderTagSummary(p){
  const tagged = (p.vendors||[]).filter(v=>v.tag && v.tag.trim());
  if(tagged.length===0) return '';
  const groups = {};
  tagged.forEach(v=>{
    const key = v.tag.trim();
    groups[key] = groups[key] || {quote:{untaxed:0,tax:0,taxed:0}, actual:{untaxed:0,tax:0,taxed:0}, count:0};
    const q = vendorQuote(v), a = vendorActual(v);
    groups[key].quote.untaxed += q.untaxed; groups[key].quote.tax += q.tax; groups[key].quote.taxed += q.taxed;
    groups[key].actual.untaxed += a.untaxed; groups[key].actual.tax += a.tax; groups[key].actual.taxed += a.taxed;
    groups[key].count++;
  });
  return `
  <div class="section">
    <h3>標籤彙總</h3>
    <div class="mini-grid" style="grid-template-columns:1fr; gap:8px;">
    ${Object.keys(groups).map(key=>{
      const g = groups[key];
      const payable = g.actual.taxed - g.quote.taxed;
      return `<div class="list-item">
        <div class="top"><span class="t1">${esc(key)}</span><span class="t2">共 ${g.count} 家廠商</span></div>
        <div class="metrics" style="border-top:none; padding-top:6px;">
          <span>發包含稅 <b>${fmt(g.quote.taxed)}</b></span>
          <span>實支含稅 <b>${fmt(g.actual.taxed)}</b></span>
          <span>應付未付 <b>${fmt(payable)}</b></span>
        </div>
      </div>`;
    }).join('')}
    </div>
  </div>`;
}

function renderVendorBlock(p, v){
  const q = vendorQuote(v), a = vendorActual(v), pay = vendorPayable(v);
  const isOpen = view.expandedVendor === v.id;
  const unpaired = (v.billings||[]).filter(b=>!b.itemRef || !(v.items||[]).find(i=>i.id===b.itemRef));
  return `
  <div class="vendor-block">
    <div class="vendor-header" data-action="toggle-vendor" data-vid="${v.id}">
      <div>
        <div class="vname">${esc(v.name||'未命名廠商')} ${v.tag ? `<span class="badge pending" style="position:static; margin-left:4px;">${esc(v.tag)}</span>` : ''}</div>
        <div class="vsub">發包 ${fmt(q.taxed)} ・ 實支 ${fmt(a.taxed)} ・ 應付未付 <span style="color:${pay.taxed>0?'#B3453F':pay.taxed<0?'#1F7A5C':'inherit'}">${fmt(pay.taxed)}</span></div>
      </div>
      <span class="chev ${isOpen?'open':''}">${ICONS.chevron}</span>
    </div>
    <div class="vendor-body ${isOpen?'open':''}">
      <div class="field-row">
        <div class="field"><label>廠商名稱</label><input data-vendor="${v.id}.name" value="${esc(v.name||'')}"></div>
        <div class="field"><label>歸戶標籤(選填,例如「測試單位」可合併統計)</label><input data-vendor="${v.id}.tag" value="${esc(v.tag||'')}" placeholder="例如：測試單位"></div>
      </div>
      <div class="money-grid" style="margin-bottom:6px;">
        <div class="field num"><label>發包成本-未稅</label><div class="readout" style="padding:8px 0;">${fmt(q.untaxed)}</div></div>
        <div class="field num"><label>稅金</label><div class="readout" style="padding:8px 0;">${fmt(q.tax)}</div></div>
        <div class="field num"><label>含稅</label><div class="readout" style="padding:8px 0;">${fmt(q.taxed)}</div></div>
      </div>
      <div style="font-size:11px; color:var(--muted); margin-bottom:14px;">發包成本＝下方「請購」清單金額自動加總,不用手動輸入</div>

      <div class="rq-toolbar">
        <button class="btn-rq" data-action="add-item" data-vid="${v.id}">${icon('plus')}新增請購</button>
        <button class="btn-pay" data-action="add-billing" data-vid="${v.id}">${icon('plus')}新增支付</button>
      </div>

      ${(v.items||[]).map(it=>renderItemCard(v,it)).join('') || '<div style="color:var(--muted); font-size:12.5px; margin-bottom:10px;">尚無請購紀錄</div>'}

      ${unpaired.length ? `
      <div style="margin-top:14px; padding-top:10px; border-top:1px dashed var(--line);">
        <div style="font-size:13px; font-weight:700; margin-bottom:8px; color:var(--muted);">尚未配對請購之支付 <span class="cnt">${unpaired.length} 筆</span></div>
        ${unpaired.map(b=>renderBillingCard(v,b)).join('')}
      </div>` : ''}

      <div style="margin-top:10px; text-align:right;">
        <button class="btn-danger" data-action="del-vendor" data-vid="${v.id}">${icon('trash')}刪除此廠商</button>
      </div>
    </div>
  </div>`;
}

function renderItemCard(v, it){
  const paired = (v.billings||[]).filter(b=>b.itemRef===it.id);
  const isOpen = !!view.expandedItems[it.id];
  const itAmt = taxed(it);
  return `
  <div class="rq-card">
    <div class="rq-head" data-action="toggle-item" data-iid="${it.id}">
      <div class="rq-title">
        <span class="chev ${isOpen?'open':''}">${ICONS.chevron}</span>
        ${esc(it.name||'未命名請購')}
        <span class="progress-pill pp-未申請">${esc(it.type||'原始工項')}</span>
      </div>
      <div class="rq-amt">請購含稅 ${fmt(itAmt)} ・ 支付 ${paired.length} 筆</div>
    </div>
    <div class="rq-body ${isOpen?'open':''}">
      <div class="mini-grid">
        <div class="field"><label>項目名稱</label><input data-item="${v.id}|${it.id}|name" value="${esc(it.name||'')}"></div>
        <div class="field"><label>類型</label>
          <select data-item="${v.id}|${it.id}|type">
            ${['原始工項','追加','減作','實作實算'].map(o=>`<option value="${o}" ${(it.type||'原始工項')===o?'selected':''}>${o}</option>`).join('')}
          </select>
        </div>
        ${moneyMiniFields('item', v.id+'|'+it.id, it)}
      </div>
      <div class="field" style="margin-top:6px;"><label>備註</label><input data-item="${v.id}|${it.id}|note" value="${esc(it.note||'')}"></div>
      <div style="text-align:right; margin-top:8px;"><button class="btn-small" data-action="del-item" data-vid="${v.id}" data-iid="${it.id}">${icon('trash')}刪除此請購</button></div>

      <div class="rq-pay-list">
        <div class="rq-pay-list-label">
          <span>對應支付 (${paired.length} 筆,累積含稅 ${fmt(paired.reduce((s,b)=>s+taxed(b),0))})</span>
          <button class="btn-small" data-action="add-billing-for-item" data-vid="${v.id}" data-iid="${it.id}">${icon('plus')}新增支付</button>
        </div>
        ${paired.map(b=>renderBillingCard(v,b)).join('') || '<div style="color:var(--muted); font-size:12px;">尚無對應支付</div>'}
      </div>
    </div>
  </div>`;
}

function renderBillingCard(v, b){
  return `
  <div class="billing-card">
    <div class="bhead">
      <span class="item-name">${b.installment ? esc(b.installment) : '支付紀錄'}</span>
      <div style="display:flex; gap:6px; align-items:center;">
        <span class="progress-pill pp-${b.payProgress||'未申請'}">${b.payProgress||'未申請'}</span>
        <button class="btn-small" data-action="del-billing" data-vid="${v.id}" data-bid="${b.id}">${icon('trash')}刪除</button>
      </div>
    </div>
    <div class="billing-row">
      <div class="field"><label>對應工相</label>
        <select data-b="${v.id}|${b.id}|itemRef">
          <option value="">未指定</option>
          ${(v.items||[]).map(i=>`<option value="${i.id}" ${b.itemRef===i.id?'selected':''}>${esc(i.name||'未命名請購')}</option>`).join('')}
        </select>
      </div>
      ${rocField('申請日期', `data-b="${v.id}|${b.id}|applyDate"`, b.applyDate)}
      ${rocField('預付日期', `data-b="${v.id}|${b.id}|prepayDate"`, b.prepayDate)}
      ${rocField('支付日期', `data-b="${v.id}|${b.id}|payDate"`, b.payDate, true)}
      <div class="field"><label>請款進度</label>
        <select data-b="${v.id}|${b.id}|payProgress">
          ${PROGRESS_OPTS.map(o=>`<option value="${o}" ${b.payProgress===o?'selected':''}>${o}</option>`).join('')}
        </select>
      </div>
    </div>
    <div class="billing-row row2">
      ${rocField('發票日期', `data-b="${v.id}|${b.id}|invoiceDate"`, b.invoiceDate)}
      <div class="field"><label>發票號碼</label><input data-b="${v.id}|${b.id}|invoiceNo" value="${esc(b.invoiceNo||'')}"></div>
      <div class="field"><label>支付別</label>
        <select data-b="${v.id}|${b.id}|paymentType">
          <option value="全額支付" ${(!b.paymentType || b.paymentType==='全額支付')?'selected':''}>全額支付</option>
          <option value="分期支付" ${b.paymentType==='分期支付'?'selected':''}>分期支付</option>
        </select>
      </div>
      <div class="field"><label>期數</label><input data-b="${v.id}|${b.id}|installment" value="${esc(b.installment||'')}" placeholder="例如：第1期"></div>
    </div>
    <div class="billing-row row3">
      ${moneyMiniFields('billing', v.id+'|'+b.id, b)}
      <div class="field"><label>備註</label><input data-b="${v.id}|${b.id}|remark" value="${esc(b.remark||'')}"></div>
    </div>
  </div>`;
}

/* ===================== 代辦事項 (tasks tab) ===================== */
function renderTasks(p){
  const list = state.tasks[p.id] || [];
  const toMe = list.filter(t=>t.direction==='to_me').sort((a,b)=>(b.date||'').localeCompare(a.date||''));
  const toGw = list.filter(t=>t.direction==='to_gongwu').sort((a,b)=>(b.date||'').localeCompare(a.date||''));

  function col(items, dir, title, emptyMsg){
    return `
    <div class="task-col">
      <h4>${title} <span class="cnt" style="font-size:11px; color:var(--muted);">(${items.filter(t=>t.progress!=='已完成').length} 待處理)</span></h4>
      <button class="btn-ghost" data-action="add-task" data-dir="${dir}" style="margin-bottom:10px; width:100%;">${icon('plus')}新增紀錄</button>
      ${items.map(t=>{
        const overdue = isOverdue(t);
        const cls = overdue ? 'tp-overdue' : ('tp-'+(t.progress||'待處理'));
        return `
        <div class="task-item ${cls}">
          <div class="field" style="margin-bottom:6px;"><input data-tfield="${t.id}|content" value="${esc(t.content||'')}" placeholder="輸入交代 / 回報內容"></div>
          <div class="meta">
            <input type="text" class="roc-date" placeholder="點選日期" data-roc="1" data-tfield="${t.id}|date" value="${esc(fmtRoc(t.date))}" style="border:1px solid var(--line-strong); border-radius:6px; padding:3px 6px; font-size:11px; width:90px;">
            <select class="progress-select ${cls}" data-tfield="${t.id}|progress">
              ${TASK_PROGRESS.map(o=>`<option value="${o}" ${t.progress===o?'selected':''}>${o}</option>`).join('')}
            </select>
          </div>
          ${overdue ? `<div style="font-size:10.5px; color:var(--red-strong); margin-top:4px; font-weight:700;">⚠ 已逾期</div>` : ''}
          <input data-tfield="${t.id}|note" value="${esc(t.note||'')}" placeholder="備註" style="margin-top:6px; width:100%; border:1px solid var(--line-strong); border-radius:6px; padding:5px 8px; font-size:12px;">
          <div style="text-align:right; margin-top:6px;"><button class="btn-small" data-action="del-task" data-tid="${t.id}">${icon('trash')}刪除</button></div>
        </div>`;
      }).join('') || `<div style="color:var(--muted); font-size:12.5px;">${emptyMsg}</div>`}
    </div>`;
  }

  return `<div class="task-cols">
    ${col(toMe, 'to_me', icon('arrowDownRight')+' 工務交代給我', '目前沒有工務交代事項')}
    ${col(toGw, 'to_gongwu', icon('arrowUpRight')+' 我交代給工務', '目前沒有回報紀錄')}
  </div>`;
}

/* ===================== small modals ===================== */
function renderNewProjectModal(){
  return `
  <div class="modal-backdrop" data-action="close-modal">
    <div class="modal" onclick="event.stopPropagation()">
      <h3>新增案件</h3>
      <div class="field" style="margin-bottom:10px;">
        <label>所屬公司</label>
        <select id="np-company">${COMPANIES.map(c=>`<option value="${c.id}">${c.name}</option>`).join('')}</select>
      </div>
      <div class="field" style="margin-bottom:10px;"><label>工程代號</label><input id="np-code" placeholder="例如 113-017"></div>
      <div class="field"><label>工程名稱</label><input id="np-name" placeholder="例如 綠林-公共配水池改建工程"></div>
      <div class="modal-actions">
        <button class="btn-ghost" data-action="close-modal">取消</button>
        <button class="btn-primary" data-action="confirm-new-project">建立</button>
      </div>
    </div>
  </div>`;
}

/* ===================== event binding ===================== */
function openModal(html){
  const wrap = document.createElement('div');
  wrap.id = 'modal-root';
  wrap.innerHTML = html;
  document.body.appendChild(wrap);
  bindModalEvents(wrap);
}
function closeModal(){
  const el = document.getElementById('modal-root');
  if(el) el.remove();
}

function bindModalEvents(root){
  root.querySelectorAll('[data-action]').forEach(el=>{
    el.addEventListener('click', async (e)=>{
      const action = el.getAttribute('data-action');
      if(action==='close-modal'){ closeModal(); render(); }
      if(action==='confirm-new-project'){
        const companyId = document.getElementById('np-company').value;
        const code = document.getElementById('np-code').value.trim();
        const name = document.getElementById('np-name').value.trim();
        if(!name){ showToast('請輸入工程名稱'); return; }
        const p = newProject(companyId, code, name);
        state.projects[p.id] = p;
        state.tasks[p.id] = [];
        state.projectIndex.push({id:p.id, code:p.code, name:p.name, companyId:p.companyId});
        await persistIndex(); await persistProject(p.id); await persistTasks(p.id);
        closeModal();
        view.section='cases'; view.selectedCompany=companyId; view.expandedCompanies[companyId]=true;
        view.projectId=p.id; view.tab='overview';
        render();
        showToast('已建立案件');
      }
      if(action==='confirm-new-inbox-task'){
        const scope = document.getElementById('it-scope').value;
        if(scope==='misc'){
          const source = document.getElementById('it-source').value.trim();
          state.misc = state.misc||[];
          state.misc.push({id:uid(), content:'', source, date:todayISO(), progress:'待處理', note:''});
          await persistMisc();
        } else {
          const pid = document.getElementById('it-case').value;
          if(!pid){ showToast('此公司尚無案件,請先建立案件'); return; }
          state.tasks[pid] = state.tasks[pid]||[];
          state.tasks[pid].push({id:uid(), direction:'to_me', content:'', date:todayISO(), progress:'待處理', doneDate:'', note:''});
          await persistTasks(pid);
        }
        closeModal();
        view.section='inbox'; view.projectId=null;
        render();
        showToast('已新增代辦');
      }
    });
  });
}

function bindEvents(){
  const app = document.getElementById('app');

  // all ROC date fields: make read-only and open the calendar picker on click (no manual typing)
  app.querySelectorAll('input.roc-date').forEach(inp=>{
    inp.setAttribute('readonly','readonly');
    inp.addEventListener('click', ()=> openDatePicker(inp));
  });


  app.querySelectorAll('[data-action]').forEach(el=>{
    el.addEventListener('click', async (e)=>{
      const action = el.getAttribute('data-action');

      if(action==='nav-section'){
        view.section = el.getAttribute('data-section');
        if(view.section==='inbox'){ view.projectId=null; }
        if(view.section==='cases'){ view.projectId=null; view.selectedCompany=null; }
        render(); return;
      }
      if(action==='select-company'){
        const cid = el.getAttribute('data-company');
        view.section='cases';
        view.selectedCompany = cid;
        view.expandedCompanies[cid] = true;
        view.projectId = null;
        render(); return;
      }
      if(action==='new-project'){ openModal(renderNewProjectModal()); return; }
      if(action==='open-project'){
        const id = el.getAttribute('data-id');
        view.projectId = id; view.tab='overview'; view.section='cases';
        const idx = state.projectIndex.find(p=>p.id===id);
        if(idx){ view.selectedCompany = idx.companyId; view.expandedCompanies[idx.companyId] = true; }
        render(); return;
      }
      if(action==='back-to-company'){ view.projectId=null; render(); return; }
      if(action==='switch-tab'){ view.tab = el.getAttribute('data-tab'); render(); return; }

      if(action==='delete-project'){
        if(!(await askConfirm('確定要刪除此案件?此動作無法復原。'))) return;
        const id = el.getAttribute('data-id');
        state.projectIndex = state.projectIndex.filter(p=>p.id!==id);
        delete state.projects[id]; delete state.tasks[id];
        await persistIndex();
        try{ await window.storage.delete('project:'+id, true); }catch(e){}
        try{ await window.storage.delete('tasks:'+id, true); }catch(e){}
        view.projectId=null; render(); showToast('已刪除');
        return;
      }

      const p = state.projects[view.projectId];

      if(action==='add-change-order'){
        p.changeOrders = p.changeOrders||[];
        p.changeOrders.push({id:uid(), date:todayISO(), reason:'', untaxed:0, tax:0});
        await persistProject(p.id); render(); return;
      }
      if(action==='del-change-order'){
        p.changeOrders = (p.changeOrders||[]).filter(c=>c.id!==el.getAttribute('data-cid'));
        await persistProject(p.id); render(); return;
      }
      if(action==='reset-gpr'){ p.gprManual = null; await persistProject(p.id); render(); return; }

      if(action==='add-vendor'){
        p.vendors = p.vendors||[];
        const v = {id:uid(), name:'', tag:'', items:[], billings:[]};
        p.vendors.push(v);
        view.expandedVendor = v.id;
        await persistProject(p.id); render(); return;
      }
      if(action==='del-vendor'){
        if(!(await askConfirm('確定要刪除此廠商及其所有請購/支付紀錄?'))) return;
        p.vendors = (p.vendors||[]).filter(v=>v.id!==el.getAttribute('data-vid'));
        await persistProject(p.id); render(); return;
      }
      if(action==='toggle-vendor'){
        const vid = el.getAttribute('data-vid');
        view.expandedVendor = view.expandedVendor===vid ? null : vid;
        render(); return;
      }
      if(action==='toggle-item'){
        const iid = el.getAttribute('data-iid');
        view.expandedItems[iid] = !view.expandedItems[iid];
        render(); return;
      }
      if(action==='add-item'){
        const v = p.vendors.find(v=>v.id===el.getAttribute('data-vid'));
        v.items = v.items||[];
        const newIt = {id:uid(), name:'', type:'原始工項', untaxed:0, tax:0, note:''};
        v.items.push(newIt);
        view.expandedItems[newIt.id] = true;
        await persistProject(p.id); render(); return;
      }
      if(action==='del-item'){
        const v = p.vendors.find(v=>v.id===el.getAttribute('data-vid'));
        const iid = el.getAttribute('data-iid');
        v.items = (v.items||[]).filter(i=>i.id!==iid);
        (v.billings||[]).forEach(b=>{ if(b.itemRef===iid) b.itemRef=''; });
        await persistProject(p.id); render(); return;
      }
      if(action==='add-billing'){
        const v = p.vendors.find(v=>v.id===el.getAttribute('data-vid'));
        v.billings = v.billings||[];
        v.billings.push({id:uid(), itemRef:'', paymentType:'全額支付', applyDate:'', prepayDate:'', payDate:'', invoiceDate:'', invoiceNo:'', installment:'', untaxed:0, tax:0, payProgress:'未申請', remark:''});
        await persistProject(p.id); render(); return;
      }
      if(action==='add-billing-for-item'){
        const v = p.vendors.find(v=>v.id===el.getAttribute('data-vid'));
        const iid = el.getAttribute('data-iid');
        v.billings = v.billings||[];
        v.billings.push({id:uid(), itemRef:iid, paymentType:'全額支付', applyDate:'', prepayDate:'', payDate:'', invoiceDate:'', invoiceNo:'', installment:'', untaxed:0, tax:0, payProgress:'未申請', remark:''});
        view.expandedItems[iid] = true;
        await persistProject(p.id); render(); return;
      }
      if(action==='del-billing'){
        const v = p.vendors.find(v=>v.id===el.getAttribute('data-vid'));
        v.billings = v.billings.filter(b=>b.id!==el.getAttribute('data-bid'));
        await persistProject(p.id); render(); return;
      }

      if(action==='add-task'){
        const dir = el.getAttribute('data-dir');
        state.tasks[p.id] = state.tasks[p.id]||[];
        state.tasks[p.id].push({id:uid(), direction:dir, content:'', date:todayISO(), progress:'待處理', doneDate:'', note:''});
        await persistTasks(p.id); render();
        return;
      }
      if(action==='del-task'){
        if(!(await askConfirm('確定刪除此紀錄?'))) return;
        state.tasks[p.id] = state.tasks[p.id].filter(t=>t.id!==el.getAttribute('data-tid'));
        await persistTasks(p.id); render(); return;
      }

      if(action==='set-report-type'){ view.reportType = el.getAttribute('data-rt'); render(); return; }
      if(action==='do-print'){ buildPrintReport(p); return; }

      if(action==='new-inbox-task'){
        openModal(renderNewInboxTaskModal());
        setupInboxTaskModal(document.getElementById('modal-root'));
        return;
      }
      if(action==='del-ibtask'){
        if(!(await askConfirm('確定刪除此筆代辦?'))) return;
        const origin = el.getAttribute('data-origin');
        const tid = el.getAttribute('data-tid');
        if(origin==='m'){
          state.misc = (state.misc||[]).filter(t=>t.id!==tid);
          await persistMisc();
        } else {
          state.tasks[origin] = (state.tasks[origin]||[]).filter(t=>t.id!==tid);
          await persistTasks(origin);
        }
        render(); return;
      }
    });
  });

  // direct field bindings (project fields)
  app.querySelectorAll('[data-field]').forEach(inp=>{
    inp.addEventListener('change', async ()=>{
      const p = state.projects[view.projectId];
      const field = inp.getAttribute('data-field');
      p[field] = field==='gprManual' ? (inp.value===''? null : num(inp.value)) : inp.value;
      await persistProject(p.id); render();
    });
  });
  app.querySelectorAll('[data-amt]').forEach(inp=>{
    inp.addEventListener('change', async ()=>{
      const [kind, path, field] = inp.getAttribute('data-amt').split('::');
      const obj = resolveAmtObj(kind, path);
      if(!obj) return;
      applyAutoTax(obj, field, inp.value);
      await persistProject(view.projectId); render();
    });
  });
  app.querySelectorAll('[data-co]').forEach(inp=>{
    inp.addEventListener('change', async ()=>{
      const r = readRocFromInput(inp);
      if(!r.ok){ render(); return; }
      const p = state.projects[view.projectId];
      const [cid, field] = inp.getAttribute('data-co').split('.');
      const co = p.changeOrders.find(c=>c.id===cid);
      co[field] = r.value;
      await persistProject(p.id); render();
    });
  });
  app.querySelectorAll('[data-vendor]').forEach(inp=>{
    inp.addEventListener('change', async ()=>{
      const p = state.projects[view.projectId];
      const [vid, field] = inp.getAttribute('data-vendor').split('.');
      const v = p.vendors.find(v=>v.id===vid);
      v[field] = inp.value;
      await persistProject(p.id); render();
    });
  });
  app.querySelectorAll('[data-item]').forEach(inp=>{
    inp.addEventListener('change', async ()=>{
      const p = state.projects[view.projectId];
      const [vid, iid, field] = inp.getAttribute('data-item').split('|');
      const v = p.vendors.find(v=>v.id===vid);
      const it = v.items.find(i=>i.id===iid);
      it[field] = inp.value;
      await persistProject(p.id); render();
    });
  });
  app.querySelectorAll('[data-b]').forEach(inp=>{
    inp.addEventListener('change', async ()=>{
      const r = readRocFromInput(inp);
      if(!r.ok){ render(); return; }
      const p = state.projects[view.projectId];
      const [vid, bid, field] = inp.getAttribute('data-b').split('|');
      const v = p.vendors.find(v=>v.id===vid);
      const b = v.billings.find(b=>b.id===bid);
      b[field] = r.value;
      await persistProject(p.id); render();
    });
  });

  // inbox overview: unified field editing across projects + 其他交辦
  app.querySelectorAll('[data-ibfield]').forEach(inp=>{
    inp.addEventListener('change', async ()=>{
      const r = readRocFromInput(inp);
      if(!r.ok){ render(); return; }
      const [origin, tid, field] = inp.getAttribute('data-ibfield').split('|');
      const arr = origin==='m' ? (state.misc||[]) : (state.tasks[origin]||[]);
      const t = arr.find(t=>t.id===tid);
      if(!t) return;
      t[field] = r.value;
      if(field==='progress' && r.value==='已完成' && !t.doneDate) t.doneDate = todayISO();
      if(origin==='m'){ await persistMisc(); } else { await persistTasks(origin); }
      render();
    });
  });

  // inbox overview: move a task to a different case within the same company
  app.querySelectorAll('[data-ibcase]').forEach(sel=>{
    sel.addEventListener('change', async ()=>{
      const [oldPid, tid] = sel.getAttribute('data-ibcase').split('|');
      const newPid = sel.value;
      if(newPid===oldPid) return;
      const oldArr = state.tasks[oldPid]||[];
      const idx = oldArr.findIndex(t=>t.id===tid);
      if(idx<0) return;
      const t = oldArr[idx];
      oldArr.splice(idx,1);
      await persistTasks(oldPid);
      state.tasks[newPid] = state.tasks[newPid]||[];
      state.tasks[newPid].push(t);
      await persistTasks(newPid);
      showToast('已更新代辦所屬案件');
      render();
    });
  });

  // task content / note / date / progress editing
  app.querySelectorAll('[data-tfield]').forEach(inp=>{
    inp.addEventListener('change', async ()=>{
      const r = readRocFromInput(inp);
      if(!r.ok){ render(); return; }
      const p = state.projects[view.projectId];
      const [tid, field] = inp.getAttribute('data-tfield').split('|');
      const t = state.tasks[p.id].find(t=>t.id===tid);
      t[field] = r.value;
      if(field==='progress' && r.value==='已完成' && !t.doneDate) t.doneDate = todayISO();
      await persistTasks(p.id); render();
    });
  });
}

/* ===================== print report builder ===================== */
function buildPrintReport(p){
  const c = companyOf(p.companyId);
  const printArea = document.getElementById('printArea');
  const dateStr = fmtRocToday();
  let bodyHtml = '';

  const head = `
    <div class="pr-head">
      <div class="lh-text">
        <div class="t1">${esc(c.name)}</div>
        <div class="t2">工程請款 / 案件報表</div>
      </div>
      <div class="meta">列印日期：${dateStr}<br>工程代號：${esc(p.code||'')}<br>工程名稱：${esc(p.name||'')}</div>
    </div>`;

  if(view.reportType==='budget'){
    const ct = contractTotal(p), qt = projectQuoteTotal(p), at = projectActualTotal(p), pay = projectPayable(p);
    bodyHtml = `
    ${head}
    <table class="pr-table">
      <tr><th>項目</th><th>未稅</th><th>稅金</th><th>含稅</th></tr>
      <tr><td>預估成本</td><td class="num">${fmt(p.estimate.untaxed)}</td><td class="num">${fmt(p.estimate.tax)}</td><td class="num">${fmt(taxed(p.estimate))}</td></tr>
      <tr><td>合約金額(含追加減)</td><td class="num">${fmt(ct.untaxed)}</td><td class="num">${fmt(ct.tax)}</td><td class="num">${fmt(ct.taxed)}</td></tr>
      <tr><td>發包成本</td><td class="num">${fmt(qt.untaxed)}</td><td class="num">${fmt(qt.tax)}</td><td class="num">${fmt(qt.taxed)}</td></tr>
      <tr><td>實際支出</td><td class="num">${fmt(at.untaxed)}</td><td class="num">${fmt(at.tax)}</td><td class="num">${fmt(at.taxed)}</td></tr>
      <tr><td>應付未付</td><td class="num">${fmt(pay.untaxed)}</td><td class="num">${fmt(pay.tax)}</td><td class="num">${fmt(pay.taxed)}</td></tr>
      <tr><td>GP 毛利</td><td colspan="2"></td><td class="num">${fmt(projectGP(p))}</td></tr>
      <tr><td>GPR 毛利率</td><td colspan="2"></td><td class="num">${projectGPR(p).toFixed(2)}%</td></tr>
    </table>
    <div class="pr-section-title">廠商發包／實支彙總</div>
    <table class="pr-table">
      <tr><th>廠商</th><th>發包-未稅</th><th>發包-含稅</th><th>實支-未稅</th><th>實支-含稅</th><th>應付未付</th></tr>
      ${(p.vendors||[]).map(v=>{
        const q=vendorQuote(v), a=vendorActual(v), pay=vendorPayable(v);
        return `<tr><td>${esc(v.name||'')}</td><td class="num">${fmt(q.untaxed)}</td><td class="num">${fmt(q.taxed)}</td><td class="num">${fmt(a.untaxed)}</td><td class="num">${fmt(a.taxed)}</td><td class="num">${fmt(pay.taxed)}</td></tr>`;
      }).join('')}
    </table>`;
  } else if(view.reportType==='vendor'){
    bodyHtml = head + (p.vendors||[]).map(v=>{
      const q=vendorQuote(v), a=vendorActual(v);
      const itemRows = (v.items||[]).map(it=>`<tr><td>${esc(it.name||'')}</td><td>${esc(it.type||'')}</td><td class="num">${fmt(it.untaxed)}</td><td class="num">${fmt(it.tax)}</td><td class="num">${fmt(taxed(it))}</td></tr>`).join('') || '<tr><td colspan="5" style="color:#999">無請購紀錄</td></tr>';
      const billingRows = (v.billings||[]).map(b=>{
        const linked = (v.items||[]).find(i=>i.id===b.itemRef);
        return `<tr>
          <td>${linked?esc(linked.name):'—'}</td><td>${fmtRoc(b.applyDate)}</td><td>${fmtRoc(b.invoiceDate)}</td>
          <td>${esc(b.invoiceNo||'')}</td><td>${esc(b.paymentType||'')}${b.installment?' / '+esc(b.installment):''}</td>
          <td class="num">${fmt(b.untaxed)}</td><td class="num">${fmt(b.tax)}</td><td class="num">${fmt(taxed(b))}</td>
          <td>${fmtRoc(b.payDate)}</td><td>${b.payProgress||''}</td><td>${esc(b.remark||'')}</td>
        </tr>`;
      }).join('') || '<tr><td colspan="11" style="color:#999">無支付紀錄</td></tr>';
      return `
      <div class="pr-section-title">${esc(v.name||'未命名廠商')}　(發包含稅 ${fmt(q.taxed)}　實支含稅 ${fmt(a.taxed)})</div>
      <table class="pr-table">
        <tr><th>請購項目</th><th>類型</th><th>未稅</th><th>稅金</th><th>含稅</th></tr>
        ${itemRows}
      </table>
      <table class="pr-table">
        <tr><th>對應工相</th><th>申請日期</th><th>發票日期</th><th>發票號碼</th><th>支付別/期數</th><th>未稅</th><th>稅金</th><th>含稅</th><th>支付日期</th><th>進度</th><th>備註</th></tr>
        ${billingRows}
      </table>`;
    }).join('');
  } else if(view.reportType==='tasks'){
    const list = state.tasks[p.id] || [];
    const toMe = list.filter(t=>t.direction==='to_me');
    const toGw = list.filter(t=>t.direction==='to_gongwu');
    function tbl(items, title){
      return `<div class="pr-section-title">${title}</div>
      <table class="pr-table">
        <tr><th>日期</th><th>內容</th><th>進度</th><th>完成日期</th><th>備註</th></tr>
        ${items.map(t=>`<tr><td>${fmtRoc(t.date)}</td><td>${esc(t.content||'')}</td><td>${t.progress||'待處理'}</td><td>${fmtRoc(t.doneDate)}</td><td>${esc(t.note||'')}</td></tr>`).join('') || '<tr><td colspan="5" style="color:#999">無紀錄</td></tr>'}
      </table>`;
    }
    bodyHtml = head + tbl(toMe,'工務交代給我') + tbl(toGw,'我交代給工務');
  }

  printArea.innerHTML = `<div class="pr-page">${bodyHtml}</div>`;
  setTimeout(()=>window.print(), 80);
}

/* ===================== init ===================== */
(async function init(){
  render();
  await loadAll();
  render();
})();
</script>
</body>
</html>
