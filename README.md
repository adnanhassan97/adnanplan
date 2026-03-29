[30day_execution_system.html](https://github.com/user-attachments/files/26335704/30day_execution_system.html)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover, user-scalable=no">
<meta name="theme-color" content="#0a0a0a">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="apple-mobile-web-app-title" content="Exec OS">
<meta name="mobile-web-app-capable" content="yes">
<meta name="description" content="30-Day Execution Operating System — Business, Body & Behaviour">
<title>Exec OS</title>

<!-- Inline Manifest via data URI -->
<link rel="manifest" href="data:application/json,{%22name%22:%2230-Day%20Execution%20OS%22,%22short_name%22:%22Exec%20OS%22,%22description%22:%2230-Day%20Execution%20Operating%20System%22,%22start_url%22:%22.%22,%22display%22:%22standalone%22,%22background_color%22:%22%230a0a0a%22,%22theme_color%22:%22%230a0a0a%22,%22orientation%22:%22portrait%22,%22icons%22:[{%22src%22:%22data:image/svg+xml,%3Csvg%20xmlns='http://www.w3.org/2000/svg'%20viewBox='0%200%20512%20512'%3E%3Crect%20width='512'%20height='512'%20rx='100'%20fill='%230a0a0a'/%3E%3Ctext%20x='256'%20y='340'%20font-size='280'%20text-anchor='middle'%20font-family='serif'%20fill='%23ff6520'%3EX%3C/text%3E%3C/svg%3E%22,%22sizes%22:%22any%22,%22type%22:%22image/svg+xml%22}]}">

<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Space+Mono:wght@400;700&family=DM+Sans:ital,wght@0,300;0,400;0,500;0,600;1,400&display=swap" rel="stylesheet">
<script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.1/chart.umd.min.js"></script>

<style>
/* ── TOKENS ── */
:root {
  --bg:#080808; --s1:#111111; --s2:#181818; --s3:#1e1e1e;
  --bd:#252525; --bd2:#303030;
  --or:#ff6520; --or-a:rgba(255,101,32,.14); --or-b:rgba(255,101,32,.06);
  --gr:#2ecc71; --bl:#3b9eff; --yl:#f0c419; --rd:#ff4545; --pu:#9b59b6;
  --tx:#e8e8e8; --tm:#787878; --td:#3a3a3a;
  --nav-h:56px; --bot-h:68px; --safe-bot:env(safe-area-inset-bottom,0px);
}
*{margin:0;padding:0;box-sizing:border-box;-webkit-tap-highlight-color:transparent;}
html,body{height:100%;overflow-x:hidden;}
html{scroll-behavior:smooth;}
body{
  background:var(--bg);color:var(--tx);
  font-family:'DM Sans',sans-serif;font-size:15px;line-height:1.6;
  padding-top:var(--nav-h);
  padding-bottom:calc(var(--bot-h) + var(--safe-bot));
  -webkit-font-smoothing:antialiased;
}

/* ── TOP BAR ── */
.topbar{
  position:fixed;top:0;left:0;right:0;z-index:300;
  height:var(--nav-h);
  background:rgba(8,8,8,.97);
  border-bottom:1px solid var(--bd);
  backdrop-filter:blur(14px);-webkit-backdrop-filter:blur(14px);
  display:flex;align-items:center;justify-content:space-between;
  padding:0 18px;
  padding-top:env(safe-area-inset-top,0);
}
.top-logo{
  font-family:'Bebas Neue',sans-serif;font-size:22px;
  color:var(--or);letter-spacing:3px;
}
.top-day{
  font-family:'Space Mono',monospace;font-size:10px;
  color:var(--tm);letter-spacing:1px;text-transform:uppercase;
}
.top-right{display:flex;align-items:center;gap:10px;}
.install-btn{
  display:none;
  background:var(--or);color:#000;
  font-family:'Space Mono',monospace;font-size:9px;font-weight:700;
  letter-spacing:.5px;text-transform:uppercase;
  padding:5px 10px;border-radius:20px;border:none;cursor:pointer;
}

/* ── BOTTOM NAV ── */
.botnav{
  position:fixed;bottom:0;left:0;right:0;z-index:300;
  height:calc(var(--bot-h) + var(--safe-bot));
  padding-bottom:var(--safe-bot);
  background:rgba(8,8,8,.97);
  border-top:1px solid var(--bd);
  backdrop-filter:blur(14px);-webkit-backdrop-filter:blur(14px);
  display:flex;align-items:flex-start;
  padding-top:6px;
  overflow-x:auto;
  scroll-snap-type:x mandatory;
}
.botnav::-webkit-scrollbar{display:none;}
.bn{
  flex:1;min-width:52px;display:flex;flex-direction:column;
  align-items:center;gap:3px;cursor:pointer;
  padding:4px 4px;border-radius:10px;transition:all .18s;
  background:none;border:none;color:var(--tm);
  scroll-snap-align:start;
}
.bn:active{transform:scale(.92);}
.bn .bi{font-size:22px;line-height:1;}
.bn .bl{font-size:8px;font-family:'Space Mono',monospace;font-weight:700;letter-spacing:.3px;text-transform:uppercase;white-space:nowrap;}
.bn.on{color:var(--or);}
.bn.on .bl{color:var(--or);}
.bn.hi{color:var(--gr);}
.bn.hi .bl{color:var(--gr);}
.bn.hi.on{color:var(--gr);}

/* ── PAGES ── */
.pg{display:none;padding:18px 14px 24px;}
.pg.on{display:block;}
.pg-inner{max-width:600px;margin:0 auto;}

/* ── HERO ── */
.hero{
  background:linear-gradient(145deg,#0e0e0e 0%,#180a00 55%,#0e0e0e 100%);
  border:1px solid var(--bd);border-radius:16px;
  padding:28px 22px;margin-bottom:18px;
  position:relative;overflow:hidden;
}
.hero::after{
  content:'';position:absolute;inset:0;
  background:radial-gradient(ellipse at 10% 50%,rgba(255,101,32,.08) 0%,transparent 65%);
  pointer-events:none;
}
.hero-tag{font-family:'Space Mono',monospace;font-size:9px;letter-spacing:3px;color:var(--or);text-transform:uppercase;margin-bottom:8px;}
.hero h1{font-family:'Bebas Neue',sans-serif;font-size:clamp(38px,9vw,56px);line-height:.92;letter-spacing:2px;color:#fff;margin-bottom:14px;}
.hero h1 em{color:var(--or);font-style:normal;}
.hero-sub{font-size:13px;color:var(--tm);line-height:1.7;margin-bottom:18px;}
.hero-stats{display:grid;grid-template-columns:repeat(4,1fr);gap:8px;}
.hs{text-align:center;background:var(--s2);border-radius:10px;padding:10px 4px;}
.hs .v{font-family:'Bebas Neue',sans-serif;font-size:22px;color:var(--or);line-height:1;}
.hs .l{font-size:8px;color:var(--tm);font-family:'Space Mono',monospace;letter-spacing:.5px;text-transform:uppercase;margin-top:2px;}

/* ── SECTION HEADER ── */
.sh{margin-bottom:16px;}
.sh h2{font-family:'Bebas Neue',sans-serif;font-size:30px;letter-spacing:2px;color:#fff;line-height:1;margin-bottom:4px;}
.sh h2 em{color:var(--or);font-style:normal;}
.sh p{color:var(--tm);font-size:12px;}

/* ── CARDS ── */
.card{background:var(--s1);border:1px solid var(--bd);border-radius:14px;padding:16px;margin-bottom:12px;}
.card.oc{border-color:rgba(255,101,32,.3);}
.card h3{font-family:'Bebas Neue',sans-serif;font-size:18px;letter-spacing:1px;color:var(--or);margin-bottom:12px;}
.card h4{font-family:'Space Mono',monospace;font-size:9px;letter-spacing:2px;color:var(--tm);text-transform:uppercase;margin-bottom:6px;margin-top:12px;}
.card h4:first-child{margin-top:0;}

/* ── ALERT ── */
.al{background:rgba(255,101,32,.07);border:1px solid rgba(255,101,32,.22);border-radius:10px;padding:12px 14px;font-size:13px;color:var(--tx);margin-bottom:14px;line-height:1.6;}
.al strong{color:var(--or);}

/* ── TAGS ── */
.tag{display:inline-block;font-size:8px;font-family:'Space Mono',monospace;letter-spacing:.8px;text-transform:uppercase;padding:2px 7px;border-radius:20px;margin-right:4px;font-weight:700;}
.to{background:rgba(255,101,32,.14);color:var(--or);}
.tb{background:rgba(59,158,255,.12);color:var(--bl);}
.tg{background:rgba(46,204,113,.12);color:var(--gr);}
.tp{background:rgba(155,89,182,.12);color:var(--pu);}
.ty{background:rgba(240,196,25,.12);color:var(--yl);}
.tr{background:rgba(255,69,69,.12);color:var(--rd);}

/* ── SCHEDULE BLOCKS ── */
.sb{display:flex;gap:10px;padding:12px 14px;border-left:3px solid var(--bd);margin-bottom:6px;background:var(--s1);border-radius:0 10px 10px 0;}
.sb.ec{border-left-color:var(--bl);}
.sb.rc{border-left-color:var(--or);}
.sb.hl{border-left-color:var(--gr);}
.sb.sl{border-left-color:var(--pu);}
.sbt{font-family:'Space Mono',monospace;font-size:10px;color:var(--tm);min-width:96px;flex-shrink:0;padding-top:2px;}
.sbtt{font-weight:600;font-size:13px;color:var(--tx);margin-bottom:3px;}
.sbd{font-size:11px;color:var(--tm);line-height:1.5;}

/* ── TABLES ── */
table{width:100%;border-collapse:collapse;font-size:12px;}
th{font-family:'Space Mono',monospace;font-size:8px;letter-spacing:1px;text-transform:uppercase;color:var(--tm);padding:9px 10px;text-align:left;border-bottom:1px solid var(--bd);background:var(--s2);}
td{padding:9px 10px;border-bottom:1px solid var(--bd);vertical-align:top;font-size:12px;}
tr:last-child td{border-bottom:none;}
td strong{color:var(--or);}
.tw{background:var(--s1);border:1px solid var(--bd);border-radius:12px;overflow:hidden;margin-bottom:14px;overflow-x:auto;}

/* ── PROGRESS ── */
.pb{height:4px;background:var(--bd);border-radius:2px;overflow:hidden;margin-top:5px;}
.pf{height:100%;background:var(--or);border-radius:2px;}

/* ── CONTENT DAYS ── */
.cd{background:var(--s1);border:1px solid var(--bd);border-radius:12px;padding:13px;margin-bottom:8px;}
.cdh{display:flex;align-items:flex-start;gap:10px;margin-bottom:6px;}
.dn{font-family:'Bebas Neue',sans-serif;font-size:26px;color:var(--or);line-height:1;min-width:34px;flex-shrink:0;}
.dhk{font-size:13px;font-weight:600;color:var(--tx);line-height:1.4;}
.ddt{font-size:12px;color:var(--tm);line-height:1.6;}

/* ── WORKOUT ── */
.ws{background:var(--s2);border-radius:8px;padding:10px 13px;margin-bottom:6px;}
.ws strong{color:var(--tx);font-size:13px;}
.ws span{color:var(--tm);font-size:11px;margin-left:6px;}
.wsn{font-size:11px;color:var(--td);margin-top:3px;}

/* ── MEAL ── */
.mc h4{font-family:'Bebas Neue',sans-serif;font-size:20px;color:var(--or);letter-spacing:1px;margin-bottom:3px;}
.mt{font-size:10px;font-family:'Space Mono',monospace;color:var(--tm);margin-bottom:10px;}
.mi{display:flex;justify-content:space-between;align-items:center;padding:7px 0;border-bottom:1px solid var(--bd);font-size:13px;}
.mi:last-child{border-bottom:none;}
.mi .mx{color:var(--tm);font-size:10px;font-family:'Space Mono',monospace;text-align:right;}

/* ── SUPPS ── */
.si{display:flex;align-items:flex-start;gap:12px;padding:12px 14px;background:var(--s2);border-radius:10px;margin-bottom:6px;border-left:3px solid var(--bd);}
.si.co2{border-left-color:var(--or);}
.si.op{border-left-color:var(--bl);}
.sn{font-weight:600;font-size:13px;margin-bottom:3px;}
.sdose{font-size:9px;color:var(--or);font-family:'Space Mono',monospace;margin-bottom:3px;letter-spacing:.5px;}
.sw{font-size:12px;color:var(--tm);line-height:1.5;}

/* ── WEEK CARDS ── */
.wk{background:var(--s1);border:1px solid var(--bd);border-radius:14px;padding:16px;margin-bottom:12px;position:relative;overflow:hidden;}
.wk::before{content:attr(data-w);position:absolute;right:-8px;top:-8px;font-family:'Bebas Neue',sans-serif;font-size:72px;color:rgba(255,101,32,.05);line-height:1;pointer-events:none;}
.wk h3{font-family:'Bebas Neue',sans-serif;font-size:20px;letter-spacing:1px;color:var(--or);margin-bottom:2px;}
.wkt{font-size:10px;color:var(--tm);font-family:'Space Mono',monospace;text-transform:uppercase;letter-spacing:1px;margin-bottom:12px;}

/* ── RULES ── */
.ri{padding:12px 16px;border-left:3px solid var(--or);background:var(--s1);border-radius:0 10px 10px 0;margin-bottom:8px;}
.rn{font-family:'Space Mono',monospace;font-size:8px;color:var(--or);letter-spacing:1px;margin-bottom:3px;}
.rt{font-size:14px;font-weight:600;color:var(--tx);margin-bottom:3px;}
.rd{font-size:12px;color:var(--tm);}

/* ── MISC ── */
ul{padding-left:16px;}
li{margin-bottom:5px;font-size:13px;color:var(--tm);}
li strong{color:var(--tx);}
.div{height:1px;background:var(--bd);margin:16px 0;}
.bn2{font-family:'Bebas Neue',sans-serif;font-size:38px;color:var(--or);line-height:1;}
.lsm{font-size:9px;font-family:'Space Mono',monospace;color:var(--tm);text-transform:uppercase;letter-spacing:1px;}
.sec-label{font-family:'Bebas Neue',sans-serif;font-size:16px;letter-spacing:1px;margin:16px 0 8px;color:#fff;}

/* ──────────────── DAILY LOG ──────────────── */
.setup-card{background:var(--s1);border:1px solid rgba(255,101,32,.3);border-radius:16px;padding:24px 20px;margin-bottom:16px;text-align:center;}
.setup-card h3{font-family:'Bebas Neue',sans-serif;font-size:24px;color:var(--or);letter-spacing:1px;margin-bottom:6px;}
.setup-card p{font-size:13px;color:var(--tm);margin-bottom:18px;line-height:1.6;}
.date-inp{
  background:var(--s2);border:1px solid var(--bd2);color:var(--tx);
  padding:12px 16px;border-radius:10px;font-family:'Space Mono',monospace;
  font-size:14px;width:100%;margin-bottom:12px;
}
.date-inp:focus{outline:none;border-color:var(--or);}
.btn{
  display:inline-flex;align-items:center;justify-content:center;gap:6px;
  font-family:'Space Mono',monospace;font-size:10px;font-weight:700;
  letter-spacing:1px;text-transform:uppercase;
  padding:13px 20px;border-radius:12px;border:none;cursor:pointer;
  transition:all .15s;width:100%;
}
.btn:active{transform:scale(.97);}
.btn-or{background:var(--or);color:#000;}
.btn-gh{background:var(--s2);color:var(--tm);border:1px solid var(--bd);}
.btn-gr{background:var(--gr);color:#000;}

/* Day progress strip */
.day-strip-wrap{overflow-x:auto;margin-bottom:16px;padding-bottom:4px;}
.day-strip-wrap::-webkit-scrollbar{display:none;}
.day-strip{display:flex;gap:5px;width:max-content;}
.dc{
  width:52px;flex-shrink:0;
  background:var(--s1);border:1px solid var(--bd);border-radius:10px;
  padding:7px 4px;text-align:center;cursor:pointer;
  transition:all .18s;
}
.dc:active{transform:scale(.94);}
.dc.sel{border-color:var(--or);background:var(--or-a);}
.dc.tod{border-color:var(--bl);}
.dc.lck{opacity:.22;pointer-events:none;}
.dcn{font-family:'Bebas Neue',sans-serif;font-size:20px;color:var(--tx);line-height:1;}
.dcd{font-size:7px;font-family:'Space Mono',monospace;color:var(--tm);margin-top:1px;}
.dc-dot{width:7px;height:7px;border-radius:50%;margin:4px auto 1px;background:var(--bd);}
.dc-dot.p{background:var(--gr);}
.dc-dot.g{background:var(--yl);}
.dc-dot.b{background:var(--rd);}
.dc-pct{font-size:8px;font-family:'Space Mono',monospace;font-weight:700;}
.dc-pct.p{color:var(--gr);}
.dc-pct.g{color:var(--yl);}
.dc-pct.b{color:var(--rd);}

/* Log form */
.log-form{background:var(--s1);border:1px solid var(--bd);border-radius:16px;padding:18px;margin-bottom:14px;}
.lfh{margin-bottom:16px;}
.lfh .day-num-big{font-family:'Bebas Neue',sans-serif;font-size:42px;color:var(--or);line-height:1;letter-spacing:2px;}
.lfh .day-date-str{font-family:'Space Mono',monospace;font-size:11px;color:var(--tm);margin-top:2px;}

.fst{
  font-family:'Space Mono',monospace;font-size:9px;letter-spacing:2px;
  color:var(--tm);text-transform:uppercase;
  margin:16px 0 8px;padding-bottom:6px;border-bottom:1px solid var(--bd);
}
.fst:first-of-type{margin-top:0;}

/* Check items */
.lc{
  display:flex;align-items:flex-start;gap:12px;
  padding:12px 13px;border-radius:10px;background:var(--s2);
  margin-bottom:6px;cursor:pointer;transition:all .15s;
  border:1px solid transparent;user-select:none;
  -webkit-user-select:none;
  min-height:48px;
}
.lc:active{transform:scale(.98);}
.lc.chk{background:rgba(46,204,113,.07);border-color:rgba(46,204,113,.2);}
.lcb{
  width:20px;height:20px;border-radius:5px;
  border:2px solid var(--bd2);flex-shrink:0;margin-top:1px;
  display:flex;align-items:center;justify-content:center;
  transition:all .15s;
}
.lc.chk .lcb{background:var(--gr);border-color:var(--gr);}
.lc.chk .lcb::after{content:'✓';color:#000;font-size:11px;font-weight:700;}
.lc-m{font-weight:600;font-size:13px;display:block;margin-bottom:2px;line-height:1.4;}
.lc.chk .lc-m{text-decoration:line-through;color:var(--tm);}
.lc-s{font-size:11px;color:var(--tm);line-height:1.4;}

/* Inputs */
.inp-row{display:flex;flex-direction:column;gap:10px;margin-top:14px;}
.ig{display:flex;flex-direction:column;gap:5px;}
.ig label{font-size:9px;font-family:'Space Mono',monospace;color:var(--tm);text-transform:uppercase;letter-spacing:1px;}
.inp{
  background:var(--s2);border:1px solid var(--bd2);color:var(--tx);
  padding:12px 14px;border-radius:10px;
  font-family:'DM Sans',sans-serif;font-size:15px;
  transition:border .15s;width:100%;
  -webkit-appearance:none;
}
.inp:focus{outline:none;border-color:var(--or);}
.inp::placeholder{color:var(--td);}
textarea.inp{resize:none;min-height:80px;line-height:1.5;}
.inp-pair{display:grid;grid-template-columns:1fr 1fr;gap:10px;}

/* Energy */
.energy-row{display:flex;gap:8px;margin-top:4px;}
.es{
  flex:1;font-size:28px;cursor:pointer;transition:all .15s;
  filter:grayscale(1);opacity:.25;border:none;background:none;
  padding:6px 0;border-radius:8px;text-align:center;
  min-height:44px;display:flex;align-items:center;justify-content:center;
}
.es.on{filter:none;opacity:1;background:var(--s2);}
.es:active{transform:scale(.9);}

/* Score bar */
.score-bar{
  background:var(--s2);border-radius:12px;padding:14px 16px;
  margin-top:12px;display:flex;align-items:center;gap:14px;
}
.score-ring{
  width:54px;height:54px;border-radius:50%;
  display:flex;align-items:center;justify-content:center;
  font-family:'Bebas Neue',sans-serif;font-size:17px;
  border:3px solid var(--bd);flex-shrink:0;
}
.score-info .score-pct{font-family:'Bebas Neue',sans-serif;font-size:22px;color:var(--tx);line-height:1;}
.score-info .score-lbl{font-size:12px;color:var(--tm);}

/* Save row */
.save-row{display:flex;flex-direction:column;gap:8px;margin-top:14px;}
.save-confirm{text-align:center;font-family:'Space Mono',monospace;font-size:11px;color:var(--gr);display:none;padding:8px;}
.save-confirm.on{display:block;}

/* ──────────────── REPORT ──────────────── */
.stat-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:8px;margin-bottom:16px;}
.stat-grid.four{grid-template-columns:repeat(4,1fr);}
.scard{background:var(--s1);border:1px solid var(--bd);border-radius:14px;padding:14px 10px;text-align:center;}
.scard .sv{font-family:'Bebas Neue',sans-serif;font-size:30px;line-height:1;margin-bottom:3px;}
.scard .sl{font-size:8px;font-family:'Space Mono',monospace;color:var(--tm);text-transform:uppercase;letter-spacing:.5px;line-height:1.3;}
.chart-card{background:var(--s1);border:1px solid var(--bd);border-radius:14px;padding:16px;margin-bottom:12px;}
.chart-card h3{font-family:'Bebas Neue',sans-serif;font-size:16px;letter-spacing:1px;color:var(--or);margin-bottom:12px;}
.chart-wrap{position:relative;height:170px;}
.insight-card{background:var(--s1);border:1px solid var(--bd);border-radius:14px;padding:16px;margin-bottom:12px;}
.insight-card h4{font-family:'Space Mono',monospace;font-size:9px;color:var(--tm);text-transform:uppercase;letter-spacing:1.5px;margin-bottom:12px;}
.bar-row{display:flex;align-items:center;gap:8px;margin-bottom:7px;}
.bar-lbl{font-size:11px;color:var(--tm);flex:1;line-height:1.3;}
.bar-track{width:80px;flex-shrink:0;height:6px;background:var(--bd);border-radius:3px;overflow:hidden;}
.bar-fill{height:100%;border-radius:3px;transition:width .5s;}
.bar-pct{font-size:9px;font-family:'Space Mono',monospace;color:var(--tm);width:26px;text-align:right;flex-shrink:0;}
.complete-banner{
  background:linear-gradient(145deg,#0a160a,#001400,#0a160a);
  border:1px solid rgba(46,204,113,.28);border-radius:16px;
  padding:28px 20px;text-align:center;margin-bottom:16px;
}
.complete-banner h2{font-family:'Bebas Neue',sans-serif;font-size:40px;color:var(--gr);letter-spacing:2px;margin-bottom:8px;}
.complete-banner p{color:var(--tm);font-size:13px;line-height:1.7;}
.no-data{text-align:center;padding:48px 16px;color:var(--tm);}
.no-data .ni{font-size:44px;margin-bottom:14px;}
.no-data h3{font-family:'Bebas Neue',sans-serif;font-size:22px;color:var(--tx);letter-spacing:1px;margin-bottom:8px;}
.insight-row{padding:9px 0;border-bottom:1px solid var(--bd);font-size:13px;display:flex;gap:8px;align-items:flex-start;}
.insight-row:last-child{border-bottom:none;}
.insight-row .ik{font-size:16px;flex-shrink:0;margin-top:1px;}

/* ── SCROLLBAR ── */
::-webkit-scrollbar{width:3px;}
::-webkit-scrollbar-track{background:transparent;}
::-webkit-scrollbar-thumb{background:var(--bd);border-radius:2px;}

/* ── INSTALL BANNER ── */
.install-banner{
  background:linear-gradient(135deg,var(--s1),#180a00);
  border:1px solid rgba(255,101,32,.3);border-radius:16px;
  padding:16px;display:none;align-items:center;gap:12px;
  margin-bottom:16px;
}
.install-banner.show{display:flex;}
.ib-icon{font-size:32px;flex-shrink:0;}
.ib-text{flex:1;}
.ib-text strong{display:block;font-size:14px;margin-bottom:3px;}
.ib-text span{font-size:12px;color:var(--tm);}
.ib-btn{
  background:var(--or);color:#000;
  font-family:'Space Mono',monospace;font-size:9px;font-weight:700;
  letter-spacing:.5px;padding:8px 12px;border-radius:8px;
  border:none;cursor:pointer;white-space:nowrap;flex-shrink:0;
}
</style>
</head>
<body>

<!-- TOP BAR -->
<header class="topbar">
  <div class="top-logo">EXEC OS</div>
  <div class="top-right">
    <div class="top-day" id="top-day-label"></div>
    <button class="install-btn" id="install-btn" onclick="doInstall()">+ Install App</button>
  </div>
</header>

<!-- PAGE CONTAINER -->
<div id="app">

<!-- ═══ OVERVIEW ═══ -->
<div id="pg-home" class="pg on">
<div class="pg-inner">
  <div id="install-banner" class="install-banner">
    <div class="ib-icon">📲</div>
    <div class="ib-text"><strong>Add to Home Screen</strong><span>Install for offline access + native app feel</span></div>
    <button class="ib-btn" onclick="doInstall()">INSTALL</button>
  </div>
  <div class="hero">
    <div class="hero-tag">// 30-Day Execution System</div>
    <h1>YOUR<br><em>OPERATING</em><br>SYSTEM</h1>
    <p class="hero-sub">No fluff. No theory. Business + body + behaviour — all in one app. Log each evening → report builds automatically.</p>
    <div class="hero-stats">
      <div class="hs"><div class="v">-10KG</div><div class="l">Fat</div></div>
      <div class="hs"><div class="v">+5KG</div><div class="l">Muscle</div></div>
      <div class="hs"><div class="v">30</div><div class="l">Days</div></div>
      <div class="hs"><div class="v">2</div><div class="l">Biz</div></div>
    </div>
  </div>
  <div class="al"><strong>PRIME DIRECTIVE:</strong> Every decision is already made. Your only job is to execute and log. Log each night → your 30-day report generates automatically.</div>

  <div class="card oc">
    <h3>Business Split</h3>
    <div style="margin-bottom:10px;"><div class="lsm">Ecom Capital</div><div style="font-family:'Bebas Neue',sans-serif;font-size:24px;color:var(--bl)">60%</div><div class="pb"><div class="pf" style="width:60%;background:var(--bl)"></div></div></div>
    <div><div class="lsm">Remote Closers Blueprint</div><div style="font-family:'Bebas Neue',sans-serif;font-size:24px;color:var(--or)">40%</div><div class="pb"><div class="pf" style="width:40%"></div></div></div>
  </div>

  <div class="card">
    <h3>Health Targets</h3>
    <ul style="padding:0;list-style:none">
      <li style="padding:8px 0;border-bottom:1px solid var(--bd)"><span class="tag tr">LOSE</span> 10kg fat — belly + chest</li>
      <li style="padding:8px 0;border-bottom:1px solid var(--bd)"><span class="tag tg">GAIN</span> 5kg lean muscle</li>
      <li style="padding:8px 0;border-bottom:1px solid var(--bd)"><span class="tag to">STEPS</span> 2k → 10k steps/day</li>
      <li style="padding:8px 0"><span class="tag tp">SLEEP</span> 7–8 hours quality</li>
    </ul>
  </div>

  <div class="card">
    <h3>Fixed Constraints</h3>
    <ul style="padding:0;list-style:none">
      <li style="padding:8px 0;border-bottom:1px solid var(--bd)">⚠️ Radial head recovery — zero elbow load</li>
      <li style="padding:8px 0;border-bottom:1px solid var(--bd)">🏠 No gym — bodyweight only</li>
      <li style="padding:8px 0;border-bottom:1px solid var(--bd)">⏰ Fast until 4:00pm daily (locked)</li>
      <li style="padding:8px 0">🥩 Keto / low-carb (locked)</li>
    </ul>
  </div>

  <div class="card">
    <h3>The 4 Pillars</h3>
    <div style="background:var(--s2);border-radius:10px;padding:12px;margin-bottom:8px"><div style="font-family:'Bebas Neue',sans-serif;font-size:15px;color:var(--or)">01 — STRUCTURE</div><div style="font-size:12px;color:var(--tm)">A repeatable daily schedule. No decisions before execution.</div></div>
    <div style="background:var(--s2);border-radius:10px;padding:12px;margin-bottom:8px"><div style="font-family:'Bebas Neue',sans-serif;font-size:15px;color:var(--bl)">02 — DISCIPLINE</div><div style="font-size:12px;color:var(--tm)">Non-negotiable behaviours. Consistent beats optimal.</div></div>
    <div style="background:var(--s2);border-radius:10px;padding:12px;margin-bottom:8px"><div style="font-family:'Bebas Neue',sans-serif;font-size:15px;color:var(--gr)">03 — MOMENTUM</div><div style="font-size:12px;color:var(--tm)">Week-by-week compounding. Trust the process.</div></div>
    <div style="background:var(--s2);border-radius:10px;padding:12px"><div style="font-family:'Bebas Neue',sans-serif;font-size:15px;color:var(--yl)">04 — EXECUTION</div><div style="font-size:12px;color:var(--tm)">No tweaking. Just do the work. Results follow reps.</div></div>
  </div>
</div></div>

<!-- ═══ SCHEDULE ═══ -->
<div id="pg-schedule" class="pg">
<div class="pg-inner">
  <div class="sh"><h2>DAILY <em>SCHEDULE</em></h2><p>Your repeatable operating template — every day is built from this.</p></div>
  <div class="al"><strong>COLOUR KEY:</strong> <span class="tag tg">HEALTH</span><span class="tag tb">EC</span><span class="tag to">RCB</span><span class="tag tp">SLEEP</span></div>

  <div class="sec-label">MORNING</div>
  <div class="sb hl"><div class="sbt">6:30 – 6:50am</div><div><div class="sbtt">Wake Protocol</div><div class="sbd">Open blinds. Zero phone. 500ml water + electrolytes. 2 min nasal breathing (4-in / 6-out). Sets circadian rhythm.</div></div></div>
  <div class="sb hl"><div class="sbt">6:50 – 7:20am</div><div><div class="sbtt">Morning Walk #1 — Fasted</div><div class="sbd">30-min outdoor walk. No podcast, no music. Nasal breathing only. Cortisol regulation + fasted fat burn. Target: 2,500 steps.</div></div></div>
  <div class="sb hl"><div class="sbt">7:20 – 7:40am</div><div><div class="sbtt">Cold Shower + Prep</div><div class="sbd">Last 60 sec cold — non-negotiable. Cortisol + dopamine reset. Take morning supps. Get dressed. Zero phone still.</div></div></div>
  <div class="sb ec"><div class="sbt">7:40 – 8:00am</div><div><div class="sbtt">Daily Priority Lock-In</div><div class="sbd">Write 3 EC priorities. Write 1 RCB idea. Review SDR scorecard. Take caffeine + L-Theanine. Only planning window of the day.</div></div></div>

  <div class="sec-label">EC DEEP WORK</div>
  <div class="sb ec"><div class="sbt">8:00 – 10:00am</div><div><div class="sbtt">EC Block 1 — Revenue Focus</div><div class="sbd">Phone on DND. Sales calls, follow-ups, SDR performance, pipeline. Revenue-generating activities only.</div></div></div>
  <div class="sb hl"><div class="sbt">10:00 – 10:15am</div><div><div class="sbtt">Movement Break</div><div class="sbd">10-min walk or 5-min bodyweight movement. +500 steps. Break the sitting pattern.</div></div></div>
  <div class="sb ec"><div class="sbt">10:15am – 12:30pm</div><div><div class="sbtt">EC Block 2 — Team + Systems</div><div class="sbd">SDR check-ins, performance tracking, follow-up enforcement. All team comms batched here.</div></div></div>

  <div class="sec-label">AFTERNOON</div>
  <div class="sb hl"><div class="sbt">12:30 – 1:00pm</div><div><div class="sbtt">Midday Walk + Decompression</div><div class="sbd">20-min walk. Nasal breathing. Neurological reset. +1,500–2,000 steps. No screen, no calls.</div></div></div>
  <div class="sb ec"><div class="sbt">1:00 – 4:00pm</div><div><div class="sbtt">EC Block 3 — Operations + Admin</div><div class="sbd">Email, team comms, call reviews, follow-up maintenance. Circadian dip zone — meetings go here.</div></div></div>
  <div class="sb hl"><div class="sbt">4:00 – 4:30pm</div><div><div class="sbtt">🍽️ BREAK FAST — Meal 1</div><div class="sbd">First meal after 20+ hours. Eat slowly. No screens. Take D3, fish oil, creatine, berberine now.</div></div></div>
  <div class="sb ec"><div class="sbt">4:30 – 5:30pm</div><div><div class="sbtt">EC Wrap + Handoff</div><div class="sbd">Final team check. Set tomorrow's follow-ups. HARD STOP at 5:30pm — EC does not bleed into RCB.</div></div></div>

  <div class="sec-label">EVENING</div>
  <div class="sb rc"><div class="sbt">5:30 – 7:00pm</div><div><div class="sbtt">🔒 RCB LOCKED BLOCK</div><div class="sbd">90 mins every day. 30 min write/record → 30 min edit/post → 30 min funnel work. NO EC. NO exceptions.</div></div></div>
  <div class="sb hl"><div class="sbt">7:00 – 7:40pm</div><div><div class="sbtt">Training / Evening Walk</div><div class="sbd">4x/week: 40-min bodyweight workout. Off days: 30-min walk (+2,500 steps). Sunday = full rest only.</div></div></div>
  <div class="sb hl"><div class="sbt">7:40 – 8:10pm</div><div><div class="sbtt">🍽️ Meal 2 + Cooldown</div><div class="sbd">Final meal. High protein keto. Eat slowly. Take magnesium, ashwagandha, zinc. No screens at table.</div></div></div>
  <div class="sb sl"><div class="sbt">8:10 – 9:00pm</div><div><div class="sbtt">Evening Wind-Down</div><div class="sbd">Blue light glasses on from 8:00pm. No social media. Read, journal (3 wins + 1 lesson), stretch. Magnesium + glycine at 8:30pm.</div></div></div>
  <div class="sb sl"><div class="sbt">9:00 – 9:30pm</div><div><div class="sbtt">Sleep — Phone Out, Lights Off</div><div class="sbd">Phone in another room. Room dark + cool (18–20°C). Tomorrow is already planned. Asleep by 9:30pm.</div></div></div>
</div></div>

<!-- ═══ BUSINESS ═══ -->
<div id="pg-biz" class="pg">
<div class="pg-inner">
  <div class="sh"><h2>BUSINESS <em>EXECUTION</em></h2><p>EC + RCB daily systems.</p></div>

  <div class="card oc">
    <h3>EC Daily Ritual (30 min)</h3>
    <div style="padding:10px 0;border-bottom:1px solid var(--bd)"><div style="display:flex;justify-content:space-between;align-items:center"><strong style="font-size:13px">7:40am — Priority Lock</strong><span class="tag tb">5 min</span></div><div style="font-size:12px;color:var(--tm);margin-top:3px">Write 3 priorities only. What moves revenue today?</div></div>
    <div style="padding:10px 0;border-bottom:1px solid var(--bd)"><div style="display:flex;justify-content:space-between;align-items:center"><strong style="font-size:13px">8:00am — Scoreboard Review</strong><span class="tag tb">10 min</span></div><div style="font-size:12px;color:var(--tm);margin-top:3px">Check SDR metrics: dials, connects, pipeline. Who's behind?</div></div>
    <div style="padding:10px 0;border-bottom:1px solid var(--bd)"><div style="display:flex;justify-content:space-between;align-items:center"><strong style="font-size:13px">12:30pm — Follow-Up Audit</strong><span class="tag tb">10 min</span></div><div style="font-size:12px;color:var(--tm);margin-top:3px">Zero leads 48hrs+ untouched. Flag and act immediately.</div></div>
    <div style="padding:10px 0"><div style="display:flex;justify-content:space-between;align-items:center"><strong style="font-size:13px">5:15pm — Wrap + Set Tomorrow</strong><span class="tag tb">5 min</span></div><div style="font-size:12px;color:var(--tm);margin-top:3px">Close the loop. Update scoreboard. Hard stop.</div></div>
  </div>

  <div class="card">
    <h3>5-Touch Follow-Up Sequence</h3>
    <div style="padding:8px 0;border-bottom:1px solid var(--bd);font-size:13px;display:flex;gap:8px;align-items:flex-start"><span class="tag tg" style="flex-shrink:0;margin-top:2px">Touch 1</span>Same day — within 2 hours. Call + text.</div>
    <div style="padding:8px 0;border-bottom:1px solid var(--bd);font-size:13px;display:flex;gap:8px;align-items:flex-start"><span class="tag tg" style="flex-shrink:0;margin-top:2px">Touch 2</span>Day 1 — morning follow-up. New angle.</div>
    <div style="padding:8px 0;border-bottom:1px solid var(--bd);font-size:13px;display:flex;gap:8px;align-items:flex-start"><span class="tag ty" style="flex-shrink:0;margin-top:2px">Touch 3</span>Day 3 — value-add. Send case study or result.</div>
    <div style="padding:8px 0;border-bottom:1px solid var(--bd);font-size:13px;display:flex;gap:8px;align-items:flex-start"><span class="tag ty" style="flex-shrink:0;margin-top:2px">Touch 4</span>Day 7 — last-attempt call. Soft urgency.</div>
    <div style="padding:8px 0;font-size:13px;display:flex;gap:8px;align-items:flex-start"><span class="tag tr" style="flex-shrink:0;margin-top:2px">Touch 5</span>Day 14 — breakup message. Revives ~15% of dead leads.</div>
  </div>

  <div class="card">
    <h3>SDR Daily Targets</h3>
    <div class="tw"><table>
      <thead><tr><th>Metric</th><th>Daily</th><th>Check At</th></tr></thead>
      <tbody>
        <tr><td><strong>Dials</strong></td><td>50+/SDR</td><td>8:00am</td></tr>
        <tr><td><strong>Connects</strong></td><td>10+/SDR</td><td>8:00am</td></tr>
        <tr><td><strong>Opps</strong></td><td>3+/SDR</td><td>8:00am</td></tr>
        <tr><td><strong>Follow-ups</strong></td><td>100%</td><td>12:30pm</td></tr>
        <tr><td><strong>48hr Untouched</strong></td><td>0</td><td>12:30pm</td></tr>
        <tr><td><strong>Calls Booked</strong></td><td>2+/SDR</td><td>5:00pm</td></tr>
      </tbody>
    </table></div>
  </div>

  <div class="sec-label">RCB CONTENT PLAN</div>
  <div class="card oc">
    <h3>Post Formula (Every Day)</h3>
    <div style="padding:8px 0;border-bottom:1px solid var(--bd)"><div class="lsm">Hook (Line 1)</div><div style="font-size:13px;margin-top:3px">Stop the scroll. Bold claim or pattern interrupt.</div></div>
    <div style="padding:8px 0;border-bottom:1px solid var(--bd)"><div class="lsm">Body (2–3 Points)</div><div style="font-size:13px;margin-top:3px">Teach, prove, or challenge. One idea per line.</div></div>
    <div style="padding:8px 0"><div class="lsm">CTA — Every. Single. Post.</div><div style="font-size:13px;margin-top:3px">"Book a call via the link in my bio."</div></div>
  </div>

  <div class="card">
    <h3>Weekly Content Arc</h3>
    <div style="padding:9px 0;border-bottom:1px solid var(--bd)"><div style="font-family:'Bebas Neue',sans-serif;font-size:15px;color:var(--or)">Week 1 — Pain</div><span class="tag tr">Days 1–7</span><div style="font-size:12px;color:var(--tm);margin-top:4px">Show the audience they have a problem. Make them feel it.</div></div>
    <div style="padding:9px 0;border-bottom:1px solid var(--bd)"><div style="font-family:'Bebas Neue',sans-serif;font-size:15px;color:var(--bl)">Week 2 — Authority</div><span class="tag tb">Days 8–14</span><div style="font-size:12px;color:var(--tm);margin-top:4px">Credibility posts. Prove you know this world inside out.</div></div>
    <div style="padding:9px 0;border-bottom:1px solid var(--bd)"><div style="font-family:'Bebas Neue',sans-serif;font-size:15px;color:var(--gr)">Week 3 — Proof + Opportunity</div><span class="tag tg">Days 15–21</span><div style="font-size:12px;color:var(--tm);margin-top:4px">Make the call feel like the obvious next step.</div></div>
    <div style="padding:9px 0"><div style="font-family:'Bebas Neue',sans-serif;font-size:15px;color:var(--yl)">Week 4 — Urgency + Direct CTA</div><span class="tag ty">Days 22–30</span><div style="font-size:12px;color:var(--tm);margin-top:4px">Objection crushers. Direct "book the call" posts.</div></div>
  </div>

  <div class="sec-label">DAILY POST HOOKS (Days 1–30)</div>
  <div id="content-days"></div>
</div></div>

<!-- ═══ HEALTH ═══ -->
<div id="pg-health" class="pg">
<div class="pg-inner">
  <div class="sh"><h2>HEALTH <em>PLAN</em></h2><p>Training + Nutrition + Supplements</p></div>

  <div class="sec-label">TRAINING — 4x/WEEK</div>
  <div class="al"><strong>ELBOW SAFETY:</strong> Zero direct load through the elbow joint. No push-ups, no dips. Safe: squats, lunges, hinges, straight-arm planks, overhead shoulder work, core. Stop if any joint pain (not muscle burn).</div>

  <div class="card">
    <h3>Weekly Split</h3>
    <div style="padding:8px 0;border-bottom:1px solid var(--bd);display:flex;justify-content:space-between;align-items:center"><div><strong>Monday</strong><br><span style="font-size:12px;color:var(--tm)">Lower Body + Glutes</span></div><span class="tag to">TRAIN</span></div>
    <div style="padding:8px 0;border-bottom:1px solid var(--bd);display:flex;justify-content:space-between;align-items:center"><div><strong>Tuesday</strong><br><span style="font-size:12px;color:var(--tm)">Upper Body + Core (elbow-safe)</span></div><span class="tag to">TRAIN</span></div>
    <div style="padding:8px 0;border-bottom:1px solid var(--bd);display:flex;justify-content:space-between;align-items:center"><div><strong>Wednesday</strong><br><span style="font-size:12px;color:var(--tm)">Active Recovery + Walk</span></div><span class="tag tg">WALK</span></div>
    <div style="padding:8px 0;border-bottom:1px solid var(--bd);display:flex;justify-content:space-between;align-items:center"><div><strong>Thursday</strong><br><span style="font-size:12px;color:var(--tm)">Full Body Metabolic Circuit</span></div><span class="tag to">TRAIN</span></div>
    <div style="padding:8px 0;border-bottom:1px solid var(--bd);display:flex;justify-content:space-between;align-items:center"><div><strong>Friday</strong><br><span style="font-size:12px;color:var(--tm)">Core + Lower Body Strength</span></div><span class="tag to">TRAIN</span></div>
    <div style="padding:8px 0;border-bottom:1px solid var(--bd);display:flex;justify-content:space-between;align-items:center"><div><strong>Saturday</strong><br><span style="font-size:12px;color:var(--tm)">Long Walk (60 min)</span></div><span class="tag tg">WALK</span></div>
    <div style="padding:8px 0;display:flex;justify-content:space-between;align-items:center"><div><strong>Sunday</strong><br><span style="font-size:12px;color:var(--tm)">Full Rest + Gentle Stretch</span></div><span class="tag tp">REST</span></div>
  </div>

  <div class="card">
    <h3>Mon + Fri — Lower Body</h3>
    <div class="ws"><strong>A1. Prisoner Squat</strong><span>4 × 15–20 | 60s rest</span><div class="wsn">Arms behind head, deep squat, drive heels. Main fat-burn + quad builder.</div></div>
    <div class="ws"><strong>A2. Single Leg RDL</strong><span>3 × 10 each | 45s rest</span><div class="wsn">Balance on one leg, hinge at hip, feel hamstring stretch. Arms relaxed.</div></div>
    <div class="ws"><strong>B1. Reverse Lunges</strong><span>4 × 12 each leg | 60s rest</span><div class="wsn">Step back, knee hovers above floor. Less knee stress than forward lunges.</div></div>
    <div class="ws"><strong>B2. Glute Bridge Hold</strong><span>4 × 30 sec hold + 10 pulses | 45s rest</span></div>
    <div class="ws"><strong>C1. Wall Sit</strong><span>3 × 45–60 sec | 60s rest</span></div>
    <div class="ws"><strong>C2. Single Leg Calf Raises</strong><span>3 × 20 each | 30s rest</span></div>
    <div style="padding:8px 0;margin-top:6px;border-top:1px solid var(--bd)"><div class="lsm">Core Finisher (5 min)</div><div style="font-size:12px;color:var(--tm);margin-top:3px">Dead bug × 10 | Leg raises × 15 | Plank 30–60 sec | Reverse crunches × 15</div></div>
  </div>

  <div class="card">
    <h3>Tuesday — Upper Body (Elbow-Safe)</h3>
    <div class="ws"><strong>A1. Pike Press (hands elevated)</strong><span>3 × 8–12 | 90s rest</span><div class="wsn">Hips high, press head toward floor. Shoulder-dominant. Stop if elbow pain.</div></div>
    <div class="ws"><strong>A2. Wall Shoulder Taps</strong><span>3 × 20 taps | 45s rest</span></div>
    <div class="ws"><strong>B1. Superman Hold</strong><span>4 × 20 sec | 45s rest</span><div class="wsn">Face down, lift arms + legs simultaneously. Posterior chain + rear delts.</div></div>
    <div class="ws"><strong>B2. Scapular Wall Slide</strong><span>3 × 12 | 45s rest</span><div class="wsn">Back to wall, slide arms overhead. Critical desk worker posture fix.</div></div>
    <div class="ws"><strong>C1. Straight-Arm Plank + Shoulder Taps</strong><span>3 × 20 | 60s rest</span></div>
    <div class="ws"><strong>C2. Towel Pull-Apart</strong><span>3 × 20 | 30s rest</span></div>
  </div>

  <div class="card">
    <h3>Thursday — Full Body Metabolic</h3>
    <div class="al">Circuit: 40 sec work / 20 sec rest × 4 rounds | 90 sec between rounds ≈ 28 mins</div>
    <div class="ws"><strong>Station 1:</strong> Jump Squat (or fast squat)</div>
    <div class="ws"><strong>Station 2:</strong> Reverse Lunge + Knee Drive</div>
    <div class="ws"><strong>Station 3:</strong> Straight-Arm Plank Hold</div>
    <div class="ws"><strong>Station 4:</strong> Glute Bridge March</div>
    <div class="ws"><strong>Station 5:</strong> High Knees (march if needed)</div>
    <div class="ws"><strong>Station 6:</strong> Dead Bug</div>
  </div>

  <div class="card">
    <h3>Step Progression</h3>
    <div style="padding:8px 0;border-bottom:1px solid var(--bd)"><div style="display:flex;justify-content:space-between"><strong>Week 1</strong><span style="color:var(--or);font-family:'Space Mono',monospace;font-size:12px">3–4k/day</span></div><div class="pb" style="margin-top:4px"><div class="pf" style="width:35%"></div></div></div>
    <div style="padding:8px 0;border-bottom:1px solid var(--bd)"><div style="display:flex;justify-content:space-between"><strong>Week 2</strong><span style="color:var(--or);font-family:'Space Mono',monospace;font-size:12px">5–6k/day</span></div><div class="pb" style="margin-top:4px"><div class="pf" style="width:55%"></div></div></div>
    <div style="padding:8px 0;border-bottom:1px solid var(--bd)"><div style="display:flex;justify-content:space-between"><strong>Week 3</strong><span style="color:var(--or);font-family:'Space Mono',monospace;font-size:12px">7–8k/day</span></div><div class="pb" style="margin-top:4px"><div class="pf" style="width:75%"></div></div></div>
    <div style="padding:8px 0"><div style="display:flex;justify-content:space-between"><strong>Week 4</strong><span style="color:var(--or);font-family:'Space Mono',monospace;font-size:12px">8–10k/day</span></div><div class="pb" style="margin-top:4px"><div class="pf" style="width:95%"></div></div></div>
  </div>

  <div class="sec-label">NUTRITION — KETO + FASTING</div>
  <div class="al"><strong>FAST RULES (12am → 4:00pm):</strong> Black coffee, water, electrolytes ONLY. No keto snacks. No protein shakes. The fast is your most powerful fat-loss tool — protect it.</div>

  <div class="card">
    <h4>Fasting Electrolyte Mix (Every Morning)</h4>
    <ul><li>500ml water immediately on waking</li><li>¼ tsp pink Himalayan salt</li><li>Squeeze of lemon</li><li>Max 2 black coffees before 12:00pm</li><li>2–3L total water daily minimum</li></ul>
  </div>

  <div class="card"><h4>MEAL 1 — 4:00pm (Break Fast) | 80–90g protein</h4>
    <div style="margin-bottom:12px"><div class="lsm" style="margin-bottom:6px">Option A — Ground Beef + Eggs (15 min prep)</div>
      <div class="mi"><span>250g lean ground beef (85%+)</span><span class="mx">55g pro | 20g fat</span></div>
      <div class="mi"><span>3 whole eggs in butter</span><span class="mx">18g pro | 15g fat</span></div>
      <div class="mi"><span>Greens + ½ avocado</span><span class="mx">4g carbs</span></div>
    </div>
    <div style="margin-bottom:12px"><div class="lsm" style="margin-bottom:6px">Option B — Chicken Thighs + Salad</div>
      <div class="mi"><span>400g chicken thighs (skin on, baked)</span><span class="mx">80g pro | 28g fat</span></div>
      <div class="mi"><span>Greens + olive oil + sour cream</span><span class="mx">14g fat</span></div>
    </div>
    <div><div class="lsm" style="margin-bottom:6px">Option C — Salmon + Asparagus</div>
      <div class="mi"><span>350g salmon fillet</span><span class="mx">70g pro | 35g fat</span></div>
      <div class="mi"><span>300g asparagus + 2 tbsp olive oil</span><span class="mx">5g carbs</span></div>
    </div>
  </div>

  <div class="card"><h4>MEAL 2 — 7:40pm (Evening) | 80–90g protein</h4>
    <div style="margin-bottom:12px"><div class="lsm" style="margin-bottom:6px">Option A — Steak + Broccoli</div>
      <div class="mi"><span>300g sirloin + 2 tbsp butter</span><span class="mx">65g pro | 20g fat</span></div>
      <div class="mi"><span>2 cups broccoli + 2 boiled eggs</span><span class="mx">12g pro | 6g carbs</span></div>
    </div>
    <div style="margin-bottom:12px"><div class="lsm" style="margin-bottom:6px">Option B — Tuna + Zucchini</div>
      <div class="mi"><span>3 tins tuna in olive oil</span><span class="mx">80g pro | 15g fat</span></div>
      <div class="mi"><span>2 zucchini + 4 boiled eggs</span><span class="mx">24g pro | 6g carbs</span></div>
    </div>
    <div><div class="lsm" style="margin-bottom:6px">Option C — Lamb + Cauliflower Rice</div>
      <div class="mi"><span>300g lamb mince in butter</span><span class="mx">70g pro | 30g fat</span></div>
      <div class="mi"><span>2 cups cauliflower rice + 2 eggs</span><span class="mx">12g pro | 5g carbs</span></div>
    </div>
  </div>

  <div class="sec-label">SUPPLEMENTS</div>
  <div class="al"><strong>CORE — Non-Negotiable</strong></div>
  <div class="si co2"><div style="font-size:22px;width:30px;flex-shrink:0">🧂</div><div><div class="sn">Electrolytes</div><div class="sdose">6:30am — every morning</div><div class="sw">Most critical supplement on keto. Without it: headaches, fog, poor sleep, cramps.</div></div></div>
  <div class="si co2"><div style="font-size:22px;width:30px;flex-shrink:0">💊</div><div><div class="sn">Magnesium Glycinate 400mg</div><div class="sdose">8:30pm — 30 min before bed</div><div class="sw">The #1 sleep supplement. Reduces cortisol, improves sleep depth. Non-negotiable.</div></div></div>
  <div class="si co2"><div style="font-size:22px;width:30px;flex-shrink:0">☀️</div><div><div class="sn">Vitamin D3 5,000IU + K2 100mcg</div><div class="sdose">4:00pm — with Meal 1</div><div class="sw">Testosterone, mood, fat loss signalling, immune function.</div></div></div>
  <div class="si co2"><div style="font-size:22px;width:30px;flex-shrink:0">🐟</div><div><div class="sn">Omega-3 Fish Oil 3g EPA+DHA</div><div class="sdose">4:00pm — with Meal 1</div><div class="sw">Anti-inflammatory (elbow recovery), fat oxidation, cortisol reduction.</div></div></div>
  <div class="si co2"><div style="font-size:22px;width:30px;flex-shrink:0">⚡</div><div><div class="sn">Creatine Monohydrate 5g</div><div class="sdose">4:00pm — with Meal 1</div><div class="sw">Best-studied supplement for muscle + cognitive performance. Essential on bodyweight training.</div></div></div>
  <div class="si co2"><div style="font-size:22px;width:30px;flex-shrink:0">☕</div><div><div class="sn">Caffeine 150mg + L-Theanine 200mg</div><div class="sdose">7:45am — after morning walk</div><div class="sw">Caffeine alone = anxiety. Paired = calm focus. Ideal for high-pressure sales work.</div></div></div>
  <div class="al" style="margin-top:8px"><strong>OPTIONAL — Performance Boosters</strong></div>
  <div class="si op"><div style="font-size:22px;width:30px;flex-shrink:0">🌿</div><div><div class="sn">Ashwagandha KSM-66 600mg</div><div class="sdose">7:45pm — with Meal 2</div><div class="sw">Reduces cortisol 20–30%. Improves sleep. Given your stress load — borderline essential.</div></div></div>
  <div class="si op"><div style="font-size:22px;width:30px;flex-shrink:0">🔥</div><div><div class="sn">Berberine 500mg</div><div class="sdose">4:00pm + 7:45pm — with meals</div><div class="sw">Accelerates visceral/belly fat loss specifically. Your fat-loss accelerator on keto.</div></div></div>
  <div class="si op"><div style="font-size:22px;width:30px;flex-shrink:0">💪</div><div><div class="sn">Zinc Bisglycinate 25–30mg</div><div class="sdose">7:45pm — with Meal 2</div><div class="sw">Testosterone, immune function, fracture recovery. Often depleted in high-stress people.</div></div></div>
  <div class="si op"><div style="font-size:22px;width:30px;flex-shrink:0">🌙</div><div><div class="sn">Glycine 3g</div><div class="sdose">8:30pm — with magnesium</div><div class="sw">Reduces core body temp → better sleep. Supports collagen (elbow). Pairs with magnesium.</div></div></div>

  <div class="sec-label">SLEEP + STRESS</div>
  <div class="card oc">
    <h3>Cortisol Protocol</h3>
    <div class="ri"><div class="rn">6:30am</div><div class="rt">Channel Your Cortisol Spike</div><div class="rd">Cortisol peaks 30–60 min after waking. Use it: walk outside, no doomscrolling, no reactive email.</div></div>
    <div class="ri"><div class="rn">7:20am</div><div class="rt">Cold Shower (last 60 sec)</div><div class="rd">Triggers norepinephrine → dopamine reset. You'll hate it. That's the point.</div></div>
    <div class="ri"><div class="rn">12:30pm</div><div class="rt">Midday Walk — Neurological Reset</div><div class="rd">Prevents the cortisol plateau that makes 2:00pm feel impossible.</div></div>
    <div class="ri"><div class="rn">5:30pm</div><div class="rt">EC Hard Stop</div><div class="rd">EC bleeding into evenings = chronic cortisol elevation. Hard stop trains your nervous system.</div></div>
    <div class="ri"><div class="rn">Any Time</div><div class="rt">Box Breathing</div><div class="rd">4 in → 4 hold → 4 out → 4 hold. Activates parasympathetic system in 90 seconds.</div></div>
  </div>
  <div class="card">
    <h3>Night Routine (Non-Negotiable)</h3>
    <div style="padding:9px 0;border-bottom:1px solid var(--bd)"><strong>8:00pm</strong> — Blue light glasses ON<div style="font-size:12px;color:var(--tm);margin-top:2px">Melatonin suppression from blue light delays sleep by 90+ minutes.</div></div>
    <div style="padding:9px 0;border-bottom:1px solid var(--bd)"><strong>8:30pm</strong> — Magnesium + Glycine<div style="font-size:12px;color:var(--tm);margin-top:2px">Take with water. Works in 30–45 min — don't then scroll for an hour.</div></div>
    <div style="padding:9px 0;border-bottom:1px solid var(--bd)"><strong>8:00–9:00pm</strong> — Low-stim only<div style="font-size:12px;color:var(--tm);margin-top:2px">Read, stretch, journal. Zero social media. Zero news. Zero business thinking.</div></div>
    <div style="padding:9px 0;border-bottom:1px solid var(--bd)"><strong>9:00pm</strong> — Phone in another room<div style="font-size:12px;color:var(--tm);margin-top:2px">Single highest-impact sleep intervention. Creates ambient calm vs ambient anxiety.</div></div>
    <div style="padding:9px 0"><strong>9:30pm</strong> — In bed. Same time. Every night.<div style="font-size:12px;color:var(--tm);margin-top:2px">Room dark + cool (18–20°C). Consistent timing anchors your circadian rhythm.</div></div>
  </div>
</div></div>

<!-- ═══ PROGRESSION ═══ -->
<div id="pg-progress" class="pg">
<div class="pg-inner">
  <div class="sh"><h2>WEEKLY <em>PROGRESSION</em></h2><p>What to expect week by week. Don't judge on Day 7 what's built for Day 30.</p></div>
  <div class="wk" data-w="W1"><h3>WEEK 1 — INSTALLATION</h3><div class="wkt">Build the habit architecture. Feel rough. Keep going.</div>
    <h4>Health</h4><ul><li>Keto flu Days 2–4: headaches, fatigue, brain fog. <strong>Normal + temporary.</strong></li><li>Water weight 2–4kg drops. Not real fat loss yet.</li><li>Steps: 3–4k/day. Training: learn movements, don't push hard.</li></ul>
    <h4>Business</h4><ul><li>EC: Install scoreboard + first follow-up audit.</li><li>RCB: 7 posts live. Zero reach expected. Seeds only.</li></ul>
    <h4>Week 1 Win Targets</h4><ul><li>7 days fasting until 4:00pm ✓</li><li>4 training sessions done ✓</li><li>7 RCB posts published ✓</li><li>EC scoreboard running ✓</li></ul>
  </div>
  <div class="wk" data-w="W2"><h3>WEEK 2 — MOMENTUM</h3><div class="wkt">System begins to feel natural. Energy starts returning.</div>
    <h4>Health</h4><ul><li>Keto adapted: brain fog lifts, energy stabilises</li><li>Real fat loss begins: 0.5–1kg true fat</li><li>Steps: 5–6k/day</li></ul>
    <h4>Business</h4><ul><li>EC: Follow-up system running. SDR behaviour changing.</li><li>RCB: 14 posts live. First cold DMs or comments.</li></ul>
    <h4>Week 2 Win Targets</h4><ul><li>14 total posts live ✓</li><li>EC follow-up audit improving ✓</li><li>First RCB lead or DM ✓</li></ul>
  </div>
  <div class="wk" data-w="W3"><h3>WEEK 3 — ACCELERATION</h3><div class="wkt">Compounding hits. You'll see and feel the shift.</div>
    <h4>Health</h4><ul><li>Visible belly reduction. Clothes fitting differently.</li><li>Fat loss: 1–1.5kg this week</li><li>Steps: 7–8k/day — habit now, not effort</li><li>Energy: highest point yet</li></ul>
    <h4>Business</h4><ul><li>EC: Revenue metrics improving.</li><li>RCB: 21 posts. Target: 1–2 calls booked by end of week.</li></ul>
    <h4>Week 3 Win Targets</h4><ul><li>First RCB call booked ✓</li><li>EC revenue better than Week 1 ✓</li><li>8k steps on 5+ days ✓</li></ul>
  </div>
  <div class="wk" data-w="W4"><h3>WEEK 4 — DOMINATION</h3><div class="wkt">Operating at a level most people never reach.</div>
    <h4>Health</h4><ul><li>Cumulative fat loss: 4–6kg total. Visible physique change.</li><li>Steps: 8–10k — automatic new baseline</li><li>Sleep: deep, consistent, waking refreshed</li></ul>
    <h4>Business</h4><ul><li>EC: Systems locked in. Leading, not reacting.</li><li>RCB: 30 posts. 3–5 calls booked. First client possible.</li></ul>
    <h4>Week 4 Win Targets</h4><ul><li>30 posts in 30 days COMPLETE ✓</li><li>3–5 RCB calls booked ✓</li><li>EC best revenue week ✓</li></ul>
  </div>
  <div class="al"><strong>30-DAY vs 90-DAY:</strong> The full -10kg + +5kg target is a 90-day goal. 30 days installs the foundation. Stay on this system for 90 days and those numbers become your reality.</div>
  <div class="card">
    <h3>30-Day Outcome Table</h3>
    <div class="tw"><table>
      <thead><tr><th>Area</th><th>Wk 1</th><th>Wk 2</th><th>Wk 3</th><th>Wk 4</th></tr></thead>
      <tbody>
        <tr><td><strong>Fat</strong></td><td>2–4kg water</td><td>+0.5–1kg</td><td>+1–1.5kg</td><td>4–6kg total</td></tr>
        <tr><td><strong>Steps</strong></td><td>3–4k</td><td>5–6k</td><td>7–8k</td><td>8–10k</td></tr>
        <tr><td><strong>Sleep</strong></td><td>Rough</td><td>Improving</td><td>Noticeably better</td><td>Consistent</td></tr>
        <tr><td><strong>RCB Posts</strong></td><td>7</td><td>14</td><td>21</td><td>30</td></tr>
        <tr><td><strong>RCB Calls</strong></td><td>0</td><td>0–1</td><td>1–2</td><td>3–5</td></tr>
      </tbody>
    </table></div>
  </div>
</div></div>

<!-- ═══ DAILY LOG ═══ -->
<div id="pg-log" class="pg">
<div class="pg-inner">
  <div class="sh"><h2>📋 DAILY <em>LOG</em></h2><p>Check in every evening. 5 minutes. Data builds your 30-day report.</p></div>
  <div id="setup-box" style="display:none">
    <div class="setup-card">
      <div style="font-size:48px;margin-bottom:8px">📅</div>
      <h3>SET YOUR START DATE</h3>
      <p>When did you begin this system? This anchors all 30 days to real calendar dates so your report is accurate.</p>
      <input type="date" id="start-input" class="date-inp">
      <button class="btn btn-or" onclick="saveStart()">LOCK IN START DATE →</button>
    </div>
  </div>
  <div id="log-main" style="display:none">
    <div style="display:flex;align-items:center;justify-content:space-between;margin-bottom:10px;flex-wrap:wrap;gap:8px">
      <div id="start-label" style="font-size:11px;color:var(--tm);font-family:'Space Mono',monospace"></div>
      <button class="btn btn-gh" style="width:auto;padding:7px 12px;font-size:8px" onclick="resetStart()">Change Date</button>
    </div>
    <div style="display:flex;gap:6px;font-size:10px;color:var(--tm);margin-bottom:8px;flex-wrap:wrap">
      <span><span style="color:var(--gr)">●</span> Perfect</span>
      <span><span style="color:var(--yl)">●</span> Good</span>
      <span><span style="color:var(--rd)">●</span> Partial</span>
      <span><span style="color:var(--bd2)">●</span> Empty</span>
    </div>
    <div class="day-strip-wrap"><div id="day-strip" class="day-strip"></div></div>
    <div class="log-form">
      <div class="lfh">
        <div class="day-num-big" id="form-daynum">DAY 1</div>
        <div class="day-date-str" id="form-datestr"></div>
      </div>
      <div class="fst">🟢 HEALTH CHECKLIST</div>
      <div id="h-checks"></div>
      <div class="fst">🔵 BUSINESS CHECKLIST</div>
      <div id="b-checks"></div>
      <div class="fst">📊 NUMBERS</div>
      <div class="inp-pair" style="margin-top:10px">
        <div class="ig"><label>Steps Today</label><input class="inp" type="number" id="inp-steps" placeholder="e.g. 7500" inputmode="numeric"></div>
        <div class="ig"><label>Weight (kg) optional</label><input class="inp" type="number" id="inp-weight" placeholder="e.g. 103.5" inputmode="decimal" step="0.1"></div>
      </div>
      <div class="ig" style="margin-top:10px">
        <label>Energy / Mood</label>
        <div class="energy-row">
          <button class="es" data-v="1" onclick="setE(1)" type="button">😴</button>
          <button class="es" data-v="2" onclick="setE(2)" type="button">😐</button>
          <button class="es" data-v="3" onclick="setE(3)" type="button">🙂</button>
          <button class="es" data-v="4" onclick="setE(4)" type="button">😊</button>
          <button class="es" data-v="5" onclick="setE(5)" type="button">🔥</button>
        </div>
      </div>
      <div class="ig" style="margin-top:10px">
        <label>Notes — Wins, Struggles, Reflections</label>
        <textarea class="inp" id="inp-notes" placeholder="What went well? What was hard? Any insights?" rows="3"></textarea>
      </div>
      <div class="score-bar" id="score-bar" style="display:none">
        <div class="score-ring" id="score-ring"></div>
        <div class="score-info">
          <div class="score-pct" id="score-pct"></div>
          <div class="score-lbl" id="score-lbl"></div>
        </div>
      </div>
      <div class="save-row">
        <button class="btn btn-gr" onclick="saveDay()">💾 SAVE DAY</button>
        <button class="btn btn-gh" onclick="clearDay()">Clear Day</button>
        <div class="save-confirm" id="save-ok">✓ Saved successfully!</div>
      </div>
    </div>
  </div>
  <div id="log-loading" style="text-align:center;padding:40px;color:var(--tm);font-family:'Space Mono',monospace;font-size:12px">Loading...</div>
</div></div>

<!-- ═══ REPORT ═══ -->
<div id="pg-report" class="pg">
<div class="pg-inner">
  <div class="sh"><h2>📊 30-DAY <em>REPORT</em></h2><p>Auto-generated from your daily logs. Updates every time you save.</p></div>
  <div id="report-content"></div>
</div></div>

</div><!-- end #app -->

<!-- BOTTOM NAV -->
<nav class="botnav">
  <button class="bn on" onclick="go('home',this)"><span class="bi">🏠</span><span class="bl">Home</span></button>
  <button class="bn" onclick="go('schedule',this)"><span class="bi">⏰</span><span class="bl">Schedule</span></button>
  <button class="bn" onclick="go('biz',this)"><span class="bi">💼</span><span class="bl">Business</span></button>
  <button class="bn" onclick="go('health',this)"><span class="bi">💪</span><span class="bl">Health</span></button>
  <button class="bn" onclick="go('progress',this)"><span class="bi">📈</span><span class="bl">Progress</span></button>
  <button class="bn hi" onclick="go('log',this)"><span class="bi">📋</span><span class="bl">Log</span></button>
  <button class="bn hi" onclick="go('report',this)"><span class="bi">📊</span><span class="bl">Report</span></button>
</nav>

<script>
// ─── CONTENT DAYS DATA ───
const POSTS = [
  {d:1,t:'Pain'  ,h:'"You\'re not broke. You\'re in the wrong role."'  ,b:'Most people trade time for money in jobs that cap income. Remote closing breaks that ceiling — paid for outcomes, not hours. CTA: Book a call if you want out.'},
  {d:2,t:'Pain'  ,h:'"Your job is capping your income and you don\'t even know it."',b:'Salary ÷ hours = your real hourly rate. Closing commissions ÷ hours = actual leverage. Run the maths.'},
  {d:3,t:'Pain'  ,h:'"The worst feeling: watching others win while you\'re stuck."',b:'I was generating results for someone else\'s business with no equity, no upside. The shift to high-ticket closing gave me control back.'},
  {d:4,t:'Pain'  ,h:'"3 signs your job is slowly killing your ambition."',b:'1. You stop being excited. 2. You daydream about your own thing. 3. You know more than your manager. Wrong vehicle — not wrong career.'},
  {d:5,t:'Oppty' ,h:'"What is remote closing and why is everyone talking about it?"',b:'Pre-qualified leads. Proven script. You close. 10–15% commission. Average closer: $5k–$15k/month. No cold calling. No boss.'},
  {d:6,t:'Pain'  ,h:'"You\'ve been lied to about what financial freedom takes."',b:'Study → job → ladder → retire at 65. That\'s deferred living. Remote closing lets you build income NOW while building something bigger.'},
  {d:7,t:'Auth'  ,h:'"Here\'s my story — and why I built this programme."',b:'Your origin story. Sales leadership background. Why you know what works. Vulnerability + credibility = most powerful type of post.'},
  {d:8,t:'Auth'  ,h:'"I\'ve reviewed 100s of sales calls. Here\'s what separates $5k from $15k closers."',b:'Not charisma. Pattern recognition. Knowing when someone\'s ready. The 3 real objections behind every fake one.'},
  {d:9,t:'Auth'  ,h:'"Most closing programmes teach scripts. I teach psychology."',b:'Buyers buy emotionally and justify logically. Until you understand that, you\'ll always lose deals you should\'ve won.'},
  {d:10,t:'Auth' ,h:'"The most expensive mistake new closers make every time."',b:'Pitching before diagnosing. Like a doctor prescribing before asking symptoms. Teach the diagnostic close.'},
  {d:11,t:'Auth' ,h:'"5 things I\'d do differently if I started remote closing today."',b:'Tactical and specific. Which niches pay most, how to land your first role in 30 days, which metrics actually matter.'},
  {d:12,t:'Auth' ,h:'"I\'ve hired and fired closers. Here\'s what I spot in 10 seconds."',b:'From the hiring side of sales leadership. What makes a great closer immediately obvious vs a time-waster.'},
  {d:13,t:'Objct',h:'"I don\'t have sales experience." Most common thing before becoming a top closer.',b:'Most great closers never had a traditional sales job. Your life experience is the asset. Reframe it as your edge.'},
  {d:14,t:'Proof',h:'"What week one looked like for someone who came in with zero experience."',b:'Day 1: mindset shift. Day 3: first role application. Day 7: first practice call. Real, grounded, believable.'},
  {d:15,t:'Oppty',h:'"The exact path from zero to $10k/month as a remote closer."',b:'Wk1: Training → Wk2: Applications → Wk3: Trial calls → Wk4: Live role → Month 3: $10k. Roadmap content converts best.'},
  {d:16,t:'Oppty',h:'"Remote closing is one of the few skills you can monetise in 30–60 days."',b:'Dropshipping: 3–6 months. Content: 12+ months. Coding: 6 months training. Remote closing: trained and earning in weeks.'},
  {d:17,t:'Proof',h:'"[Student] made their first $3,000 commission in week 4. Exactly what they did."',b:'Detailed breakdown. Specific tactics, specific results. Real, grounded, believable proof converts followers to calls.'},
  {d:18,t:'Oppty',h:'"Laptop and Wi-Fi. That\'s all you need. Let that sink in."',b:'Paint the lifestyle picture. Then ground it: this isn\'t fantasy — this is what commission-based remote work actually enables.'},
  {d:19,t:'Objct',h:'"I\'m worried about rejection." The mindset shift that changes everything.',b:'Rejection in closing isn\'t personal — it\'s data. Top closers welcome "no" because they\'re getting through enough volume to find "yes."'},
  {d:20,t:'Auth' ,h:'"Why the coaching industry keeps growing and closers will always be paid well."',b:'High-ticket education market is growing. More coaches need closers. Demand outpacing supply. Get in now.'},
  {d:21,t:'Proof',h:'"My results managing closers and what I\'ve learned about top performers."',b:'Draw from your EC role. Patterns in high performers. Pure gold — insider knowledge from someone who actually manages closers.'},
  {d:22,t:'Objct',h:'"I don\'t have time." You need 2 focused hours a day to start.',b:'Break down exactly what those 2 hours look like. Make it undeniably doable for your target audience.'},
  {d:23,t:'Objct',h:'"Sounds too good to be true." Real data, real effort, real timeline.',b:'Show the actual work required. The actual timeline. Honesty here builds more trust than any hype ever could.'},
  {d:24,t:'Objct',h:'"I need to think about it." Run the numbers on the cost of waiting.',b:'Every month delayed = thousands in lost commissions. The cost of inaction is always higher than people think.'},
  {d:25,t:'CTA'  ,h:'"If you\'ve followed for 3 weeks and haven\'t booked — ask yourself why."',b:'Direct but fair. Identify the real hesitation. Position the call as the thing that answers every remaining question.'},
  {d:26,t:'CTA'  ,h:'"I only take X calls per week. Not scarcity tactics — quality requires real time."',b:'Be real about your capacity. Make them feel like a call with you is an earned conversation, not a sales pitch.'},
  {d:27,t:'CTA'  ,h:'"What actually happens on a call with me." Remove fear of the call itself.',b:'Walk them through the exact call structure. No gotchas. No pressure tactics. Demystify it completely.'},
  {d:28,t:'Proof',h:'Month-in-review: what you\'ve shared, what\'s changed, what\'s next.',b:'Builds community around your content. Show the journey. Make followers feel part of something real.'},
  {d:29,t:'Oppty',h:'"Where could you be in 90 days if you started this week?"',b:'Future pacing. Specific + aspirational. Clear CTA to book the call at the end.'},
  {d:30,t:'Pitch',h:'"30 days. 30 posts. Here\'s what I know for certain."',b:'Reflection on building RCB. What you\'ve learned. What you\'re offering. Strongest CTA of the month.'},
];

const TAG_MAP = {'Pain':'tr','Oppty':'to','Auth':'tb','Proof':'tg','Objct':'ty','CTA':'to','Pitch':'to'};
const TAG_NAME = {'Pain':'Pain','Oppty':'Opportunity','Auth':'Authority','Proof':'Proof','Objct':'Objection','CTA':'CTA','Pitch':'Full Pitch'};

// Render content days
(function(){
  const wrap = document.getElementById('content-days');
  POSTS.forEach(p => {
    const tc = TAG_MAP[p.t]||'to';
    const tn = TAG_NAME[p.t]||p.t;
    wrap.innerHTML += `<div class="cd"><div class="cdh"><div class="dn">${String(p.d).padStart(2,'0')}</div><div style="flex:1"><span class="tag ${tc}">${tn}</span><div class="dhk">${p.h}</div></div></div><div class="ddt">${p.b}</div></div>`;
  });
})();

// ─── CHECKLIST CONFIG ───
const CL = [
  {id:'fast'  ,cat:'h',m:'Fast maintained until 4:00pm'          ,s:'Black coffee, water, electrolytes only.'},
  {id:'walk'  ,cat:'h',m:'Morning walk complete (30+ min)'        ,s:'Outside. Nasal breathing. No headphones.'},
  {id:'steps' ,cat:'h',m:'Step target hit for this week'          ,s:'Wk1: 3k+ | Wk2: 5k+ | Wk3: 7k+ | Wk4: 8k+'},
  {id:'train' ,cat:'h',m:'Training session or recovery walk done' ,s:'Never zero. If tired, do 50%.'},
  {id:'meals' ,cat:'h',m:'Both meals on-plan (keto)'              ,s:'170g+ protein. Zero sugar. No off-plan carbs.'},
  {id:'supps' ,cat:'h',m:'Core supplements taken'                 ,s:'Electrolytes, D3, fish oil, creatine, magnesium.'},
  {id:'sleep' ,cat:'h',m:'In bed by 9:30pm, phone out of room'    ,s:'Sleep is the recovery engine for everything.'},
  {id:'prio'  ,cat:'b',m:'EC: 3 priorities set at 7:40am'         ,s:'Write them down. Own the day before it owns you.'},
  {id:'board' ,cat:'b',m:'EC: SDR scoreboard reviewed (8:00am)'   ,s:'Know your numbers before they surprise you.'},
  {id:'fu'    ,cat:'b',m:'EC: Follow-up audit done (12:30pm)'     ,s:'Zero leads 48hrs+ untouched. Non-negotiable.'},
  {id:'post'  ,cat:'b',m:'RCB: 1 post published (5:30pm block)'  ,s:'Use the content calendar. Zero thinking required.'},
  {id:'stop'  ,cat:'b',m:'EC: Hard stop at 5:30pm'               ,s:'Close the laptop. Step away. Protect recovery.'},
];

const LS_START = 'exos_start';
const lk = d => 'exos_d' + d;
const lsGet = k => { try{return localStorage.getItem(k);}catch(e){return null;} };
const lsSet = (k,v) => { try{localStorage.setItem(k,v);}catch(e){} };
const lsDel = k => { try{localStorage.removeItem(k);}catch(e){} };

let curDay = 1, curE = 3, startDate = null, cache = {};

// ─── PWA INSTALL ───
let deferredPrompt = null;
window.addEventListener('beforeinstallprompt', e => {
  e.preventDefault();
  deferredPrompt = e;
  document.getElementById('install-btn').style.display = 'block';
  document.getElementById('install-banner').classList.add('show');
});
window.addEventListener('appinstalled', () => {
  document.getElementById('install-btn').style.display = 'none';
  document.getElementById('install-banner').classList.remove('show');
  deferredPrompt = null;
});
function doInstall() {
  if (!deferredPrompt) return;
  deferredPrompt.prompt();
  deferredPrompt.userChoice.then(() => { deferredPrompt = null; document.getElementById('install-btn').style.display='none'; document.getElementById('install-banner').classList.remove('show'); });
}

// ─── SERVICE WORKER (inline) ───
if ('serviceWorker' in navigator) {
  const sw = `
    const V='exos-v1';
    self.addEventListener('install',e=>e.waitUntil(caches.open(V).then(c=>c.addAll(['.']))));
    self.addEventListener('activate',e=>e.waitUntil(caches.keys().then(ks=>Promise.all(ks.filter(k=>k!==V).map(k=>caches.delete(k))))));
    self.addEventListener('fetch',e=>e.respondWith(caches.match(e.request).then(r=>r||fetch(e.request).then(res=>{const cl=res.clone();caches.open(V).then(c=>c.put(e.request,cl));return res;}).catch(()=>caches.match('.')))));
  `;
  const blob = new Blob([sw], {type:'application/javascript'});
  const url = URL.createObjectURL(blob);
  navigator.serviceWorker.register(url).catch(()=>{});
}

// ─── NAV ───
function go(id, btn) {
  document.querySelectorAll('.pg').forEach(p=>p.classList.remove('on'));
  document.querySelectorAll('.bn').forEach(b=>b.classList.remove('on'));
  document.getElementById('pg-'+id).classList.add('on');
  btn.classList.add('on');
  window.scrollTo({top:0, behavior:'smooth'});
  if (id==='log')    initLog();
  if (id==='report') buildReport();
}

// ─── TOP DAY LABEL ───
function updateTopLabel() {
  const el = document.getElementById('top-day-label');
  if (!startDate) { el.textContent=''; return; }
  const tn = todayNum();
  el.textContent = tn ? 'DAY ' + tn + ' / 30' : '';
}

// ─── DATE HELPERS ───
function dayDate(n) {
  if (!startDate) return null;
  const d = new Date(startDate); d.setDate(d.getDate()+n-1);
  return d.toISOString().split('T')[0];
}
function fmtShort(iso) { return new Date(iso+'T00:00:00').toLocaleDateString('en-AU',{day:'numeric',month:'short'}); }
function fmtFull(iso) { return new Date(iso+'T00:00:00').toLocaleDateString('en-AU',{weekday:'long',day:'numeric',month:'long',year:'numeric'}); }
function todayNum() {
  if (!startDate) return null;
  const now = new Date(); now.setHours(0,0,0,0);
  const d = Math.floor((now-startDate)/86400000)+1;
  return (d>=1&&d<=30)?d:null;
}

// ─── LOAD ALL DATA ───
function loadCache() {
  const sd = lsGet(LS_START);
  startDate = sd ? new Date(sd+'T00:00:00') : null;
  cache = {};
  for (let i=1;i<=30;i++) { const r=lsGet(lk(i)); cache[i]=r?JSON.parse(r):null; }
}

function blankDay(n) {
  const ch = {}; CL.forEach(c=>ch[c.id]=false);
  return {n,date:dayDate(n),ch,steps:null,weight:null,e:3,notes:'',saved:null};
}

// ─── SCORE HELPERS ───
const scoreOf = d => d ? CL.filter(c=>d.ch&&d.ch[c.id]).length : 0;
const scorePct = d => Math.round(scoreOf(d)/CL.length*100);
const dotCls = d => { if(!d) return ''; const p=scorePct(d); return p===100?'p':p>=67?'g':'b'; };

// ─── INIT LOG ───
function initLog() {
  loadCache();
  document.getElementById('log-loading').style.display = 'none';
  if (!startDate) {
    document.getElementById('setup-box').style.display = 'block';
    document.getElementById('log-main').style.display = 'none';
    document.getElementById('start-input').value = new Date().toISOString().split('T')[0];
  } else {
    document.getElementById('setup-box').style.display = 'none';
    document.getElementById('log-main').style.display = 'block';
    document.getElementById('start-label').textContent = 'Started: ' + fmtFull(startDate.toISOString().split('T')[0]);
    renderStrip();
    loadForm(todayNum()||1);
  }
  updateTopLabel();
}

function saveStart() {
  const v = document.getElementById('start-input').value;
  if (!v) return;
  lsSet(LS_START, v);
  startDate = new Date(v+'T00:00:00');
  document.getElementById('setup-box').style.display = 'none';
  document.getElementById('log-main').style.display = 'block';
  document.getElementById('start-label').textContent = 'Started: '+fmtFull(v);
  renderStrip(); loadForm(todayNum()||1); updateTopLabel();
}
function resetStart() {
  if (!confirm('Change start date? Your logged data is safe.')) return;
  lsDel(LS_START); startDate=null;
  document.getElementById('log-main').style.display='none';
  document.getElementById('setup-box').style.display='block';
  document.getElementById('start-input').value=new Date().toISOString().split('T')[0];
  updateTopLabel();
}

// ─── STRIP ───
function renderStrip() {
  const strip = document.getElementById('day-strip');
  strip.innerHTML = '';
  const tn = todayNum();
  for (let i=1;i<=30;i++) {
    const d=cache[i]; const iso=dayDate(i);
    const lbl=iso?fmtShort(iso):'D'+i;
    const dc=dotCls(d); const pct=d?scorePct(d)+'%':'—';
    const cs=d?(scorePct(d)===100?'p':scorePct(d)>=67?'g':'b'):'';
    const fut=tn!==null&&i>tn+1;
    const el=document.createElement('div');
    el.className='dc'+(fut?' lck':'')+(i===tn?' tod':'')+(i===curDay?' sel':'');
    el.innerHTML=`<div class="dcn">${i}</div><div class="dcd">${lbl}</div><div class="dc-dot ${dc}"></div><div class="dc-pct ${cs}">${pct}</div>`;
    if (!fut) el.onclick=()=>loadForm(i);
    strip.appendChild(el);
  }
  // Scroll to active day
  const selEl = strip.children[curDay-1];
  if (selEl) setTimeout(()=>selEl.scrollIntoView({behavior:'smooth',block:'nearest',inline:'center'}),100);
}

// ─── FORM ───
function loadForm(n) {
  curDay = n;
  document.querySelectorAll('.dc').forEach((el,i)=>el.classList.toggle('sel',i+1===n));
  const d = cache[n]||blankDay(n);
  const iso = dayDate(n);
  document.getElementById('form-daynum').textContent = 'DAY '+n;
  document.getElementById('form-datestr').textContent = iso ? fmtShort(iso)+' — Day '+n+' of 30' : 'Day '+n+' of 30';
  const hc=document.getElementById('h-checks'), bc=document.getElementById('b-checks');
  hc.innerHTML=''; bc.innerHTML='';
  CL.filter(c=>c.cat==='h').forEach(c=>(c.cat==='h'?hc:bc).appendChild(mkCheck(c,d.ch[c.id])));
  CL.filter(c=>c.cat==='b').forEach(c=>bc.appendChild(mkCheck(c,d.ch[c.id])));
  document.getElementById('inp-steps').value=d.steps||'';
  document.getElementById('inp-weight').value=d.weight||'';
  document.getElementById('inp-notes').value=d.notes||'';
  curE=d.e||3; renderE(); updateScore();
}

function mkCheck(item, checked) {
  const div=document.createElement('div');
  div.className='lc'+(checked?' chk':'');
  div.dataset.id=item.id;
  div.innerHTML=`<div class="lcb"></div><div class="lc-lbl"><span class="lc-m">${item.m}</span><span class="lc-s">${item.s}</span></div>`;
  div.onclick=()=>{div.classList.toggle('chk');updateScore();};
  return div;
}

function setE(v){curE=v;renderE();}
function renderE(){document.querySelectorAll('.es').forEach(s=>s.classList.toggle('on',parseInt(s.dataset.v)<=curE));}

function updateScore() {
  const done=document.querySelectorAll('.lc.chk').length;
  const total=CL.length, pct=Math.round(done/total*100);
  const bar=document.getElementById('score-bar');
  const ring=document.getElementById('score-ring');
  const ppct=document.getElementById('score-pct');
  const lbl=document.getElementById('score-lbl');
  bar.style.display=done>0?'flex':'none';
  const col=done===total?'var(--gr)':pct>=67?'var(--yl)':'var(--rd)';
  ring.style.borderColor=col; ring.style.color=col; ring.textContent=pct+'%';
  ppct.textContent=pct+'%'; ppct.style.color=col;
  lbl.textContent=done===total?`${done}/${total} — PERFECT DAY 🔥`:pct>=83?`${done}/${total} — Great day 💪`:pct>=67?`${done}/${total} — Solid effort ✅`:`${done}/${total} — Keep pushing 📈`;
}

function saveDay() {
  const ch={};
  CL.forEach(c=>{ch[c.id]=!!document.querySelector(`.lc[data-id="${c.id}"].chk`);});
  const data={n:curDay,date:dayDate(curDay),ch,steps:parseInt(document.getElementById('inp-steps').value)||null,weight:parseFloat(document.getElementById('inp-weight').value)||null,e:curE,notes:document.getElementById('inp-notes').value.trim(),saved:new Date().toISOString()};
  lsSet(lk(curDay),JSON.stringify(data));
  cache[curDay]=data;
  renderStrip();
  const ok=document.getElementById('save-ok');
  ok.classList.add('on'); setTimeout(()=>ok.classList.remove('on'),2500);
}

function clearDay() {
  if(!confirm(`Clear data for Day ${curDay}?`))return;
  lsDel(lk(curDay)); cache[curDay]=null;
  loadForm(curDay); renderStrip();
}

// ─── REPORT ───
function buildReport() {
  loadCache();
  const cont=document.getElementById('report-content');
  const logged=Object.values(cache).filter(d=>d!==null);
  if (!logged.length) {
    cont.innerHTML=`<div class="no-data"><div class="ni">📋</div><h3>No Data Yet</h3><p style="margin-bottom:16px;font-size:13px;color:var(--tm)">Log your days every evening — this report builds automatically from your check-ins.</p><button class="btn btn-or" onclick="document.querySelectorAll('.bn')[5].click()">GO TO DAILY LOG →</button></div>`;
    return;
  }
  const total=logged.length;
  const avgPct=Math.round(logged.reduce((a,d)=>a+scorePct(d),0)/total);
  const perfect=logged.filter(d=>scoreOf(d)===CL.length).length;
  let best=0,cur=0;
  for(let i=1;i<=30;i++){const d=cache[i];if(d&&scorePct(d)>=67){cur++;best=Math.max(best,cur);}else cur=0;}
  const sd=logged.filter(d=>d.steps);
  const avgSteps=sd.length?Math.round(sd.reduce((a,d)=>a+d.steps,0)/sd.length):0;
  const maxSteps=sd.length?Math.max(...sd.map(d=>d.steps)):0;
  const wd=logged.filter(d=>d.weight).sort((a,b)=>a.n-b.n);
  const wtChg=wd.length>=2?(wd[wd.length-1].weight-wd[0].weight).toFixed(1):null;
  const is={};
  CL.forEach(c=>{const done=logged.filter(d=>d.ch&&d.ch[c.id]).length;is[c.id]={done,pct:Math.round(done/total*100)};});
  const rcbPosts=is['post'].done, trainS=is['train'].done, fastD=is['fast'].done;
  const avgE=(logged.filter(d=>d.e).reduce((a,d)=>a+d.e,0)/(logged.filter(d=>d.e).length||1)).toFixed(1);
  const miss=CL.reduce((m,c)=>is[c.id].pct<is[m.id].pct?c:m,CL[0]);
  const bestD=logged.reduce((b,d)=>scoreOf(d)>scoreOf(b)?d:b,logged[0]);

  let html='';
  if (total===30) {
    html+=`<div class="complete-banner"><h2>🏆 MISSION COMPLETE</h2><p>You executed the full 30-day system. The habits are installed. The foundation is built. Now extend to 90 days and watch the compounding accelerate.</p></div>`;
  } else {
    html+=`<div class="al"><strong>📊 LIVE REPORT:</strong> ${total}/30 days logged. Keep going — full summary unlocks at Day 30.</div>`;
  }

  html+=`<div class="stat-grid"><div class="scard"><div class="sv" style="color:var(--or)">${avgPct}%</div><div class="sl">Avg<br>Compliance</div></div><div class="scard"><div class="sv" style="color:var(--gr)">${perfect}</div><div class="sl">Perfect<br>Days</div></div><div class="scard"><div class="sv" style="color:var(--yl)">${best}</div><div class="sl">Best<br>Streak</div></div><div class="scard"><div class="sv" style="color:var(--bl)">${total}</div><div class="sl">Days<br>Logged</div></div></div>`;
  html+=`<div class="stat-grid"><div class="scard"><div class="sv" style="color:var(--or)">${rcbPosts}</div><div class="sl">RCB<br>Posts</div></div><div class="scard"><div class="sv" style="color:var(--gr)">${trainS}</div><div class="sl">Training<br>Sessions</div></div><div class="scard"><div class="sv" style="color:var(--bl)">${avgSteps>0?avgSteps.toLocaleString():'—'}</div><div class="sl">Avg Daily<br>Steps</div></div><div class="scard"><div class="sv" style="color:${wtChg&&wtChg<0?'var(--gr)':'var(--tx)'}">${wtChg!==null?(wtChg>0?'+':'')+wtChg+'kg':'—'}</div><div class="sl">Weight<br>Change</div></div></div>`;

  html+=`<div class="chart-card"><h3>Daily Compliance</h3><div class="chart-wrap"><canvas id="c-comp"></canvas></div></div>`;
  html+=`<div class="chart-card"><h3>Daily Steps</h3><div class="chart-wrap"><canvas id="c-steps"></canvas></div></div>`;
  if(wd.length>1) html+=`<div class="chart-card"><h3>Weight Trend</h3><div class="chart-wrap"><canvas id="c-wt"></canvas></div></div>`;

  html+=`<div class="insight-card"><h4>Health Compliance</h4>`;
  CL.filter(c=>c.cat==='h').forEach(c=>{const p=is[c.id].pct;const col=p>=80?'var(--gr)':p>=50?'var(--yl)':'var(--rd)';html+=`<div class="bar-row"><div class="bar-lbl">${c.m.replace(/\(.*?\)/g,'').trim()}</div><div class="bar-track"><div class="bar-fill" style="width:${p}%;background:${col}"></div></div><div class="bar-pct">${p}%</div></div>`;});
  html+=`</div><div class="insight-card"><h4>Business Compliance</h4>`;
  CL.filter(c=>c.cat==='b').forEach(c=>{const p=is[c.id].pct;const col=p>=80?'var(--bl)':p>=50?'var(--yl)':'var(--rd)';html+=`<div class="bar-row"><div class="bar-lbl">${c.m.replace('EC: ','').replace('RCB: ','').replace(/\(.*?\)/g,'').trim()}</div><div class="bar-track"><div class="bar-fill" style="width:${p}%;background:${col}"></div></div><div class="bar-pct">${p}%</div></div>`;});
  html+=`</div>`;

  html+=`<div class="insight-card"><h4>Key Insights</h4>`;
  html+=`<div class="insight-row"><div class="ik">🏆</div><div><strong>Best Day:</strong> Day ${bestD.n} — ${scoreOf(bestD)}/${CL.length} tasks complete</div></div>`;
  html+=`<div class="insight-row"><div class="ik">📉</div><div><strong>Most Missed:</strong> ${miss.m}</div></div>`;
  html+=`<div class="insight-row"><div class="ik">🔥</div><div><strong>Best Streak:</strong> ${best} days at 67%+ compliance</div></div>`;
  html+=`<div class="insight-row"><div class="ik">⚡</div><div><strong>Avg Energy:</strong> ${avgE}/5</div></div>`;
  html+=`<div class="insight-row"><div class="ik">🚶</div><div><strong>Peak Steps Day:</strong> ${maxSteps>0?maxSteps.toLocaleString():'—'}</div></div>`;
  html+=`<div class="insight-row"><div class="ik">🍽️</div><div><strong>Fasting Days:</strong> ${fastD}/${total} days maintained</div></div>`;
  html+=`</div>`;

  const notes=logged.filter(d=>d.notes&&d.notes.length>10).slice(-4);
  if (notes.length>0) {
    html+=`<div class="insight-card"><h4>Recent Journal Entries</h4>`;
    notes.reverse().forEach(d=>{html+=`<div class="insight-row"><div class="ik" style="font-size:12px;margin-top:3px">${d.n}</div><div><div style="font-size:9px;font-family:'Space Mono',monospace;color:var(--tm);margin-bottom:3px">${d.date?fmtShort(d.date):''}</div><div style="font-size:13px;color:var(--tm)">${d.notes}</div></div></div>`;});
    html+=`</div>`;
  }

  cont.innerHTML=html;

  requestAnimationFrame(()=>{
    const lbls=Array.from({length:30},(_,i)=>'D'+(i+1));
    const opts={responsive:true,maintainAspectRatio:false,plugins:{legend:{display:false}},scales:{y:{ticks:{color:'#555',font:{size:8}},grid:{color:'rgba(255,255,255,0.03)'}},x:{ticks:{color:'#555',font:{size:7}},grid:{display:false}}}};
    const cc=document.getElementById('c-comp');
    if(cc){const v=lbls.map((_,i)=>cache[i+1]?scorePct(cache[i+1]):null);new Chart(cc,{type:'line',data:{labels:lbls,datasets:[{data:v,borderColor:'#ff6520',backgroundColor:'rgba(255,101,32,.07)',borderWidth:2,pointBackgroundColor:'#ff6520',pointRadius:2,fill:true,tension:.3,spanGaps:true}]},options:{...opts,scales:{y:{...opts.scales.y,min:0,max:100,ticks:{...opts.scales.y.ticks,callback:v=>v+'%'}},x:opts.scales.x}}});}
    const cs=document.getElementById('c-steps');
    if(cs){const v=lbls.map((_,i)=>cache[i+1]?.steps||null);const tgt=[3500,3500,3500,3500,3500,3500,3500,5500,5500,5500,5500,5500,5500,5500,7500,7500,7500,7500,7500,7500,7500,9000,9000,9000,9000,9000,9000,9000,9000,9000];new Chart(cs,{type:'bar',data:{labels:lbls,datasets:[{data:v,backgroundColor:'rgba(59,158,255,.5)',borderColor:'#3b9eff',borderWidth:1},{data:tgt,type:'line',borderColor:'rgba(255,101,32,.4)',borderWidth:1.5,pointRadius:0,fill:false,spanGaps:true,tension:.1}]},options:opts});}
    const cw=document.getElementById('c-wt');
    if(cw&&wd.length>1){const v=lbls.map((_,i)=>cache[i+1]?.weight||null);new Chart(cw,{type:'line',data:{labels:lbls,datasets:[{data:v,borderColor:'#2ecc71',backgroundColor:'rgba(46,204,113,.07)',borderWidth:2,pointBackgroundColor:'#2ecc71',pointRadius:2,fill:true,tension:.3,spanGaps:true}]},options:{...opts,scales:{y:{...opts.scales.y,ticks:{...opts.scales.y.ticks,callback:v=>v+'kg'}},x:opts.scales.x}}});}
  });
}

// ─── BOOT ───
document.addEventListener('DOMContentLoaded', () => {
  loadCache(); updateTopLabel();
  document.getElementById('log-loading').style.display='none';
  // Set today's date in start input if empty
  if (!document.getElementById('start-input').value) {
    document.getElementById('start-input').value = new Date().toISOString().split('T')[0];
  }
});
</script>
</body>
</html>
