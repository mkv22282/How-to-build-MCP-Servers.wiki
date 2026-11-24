<!DOCTYPE html><html lang="en"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>Productizing our AI agents</title>
<link rel="preconnect" href="https://fonts.googleapis.com"><link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Open+Sans:wght@400;600;700&display=swap" rel="stylesheet">
<style>
:root{--black:#000;--ink:#1A1A1A;--g11:#53565A;--g9:#75787B;--g7:#97999B;--g4:#BBBCBC;--g2:#D0D0CE;--g1:#E6E6E4;--bg:#F4F4F3;
--green:#86BC25;--red:#DA291C;--redbg:#FCECEA;
--F:#012169;--Fbg:#E8EBF3;--T:#007C8A;--Tbg:#E3F2F4;--O:#C26A00;--Obg:#FBF0E1;
--sans:"Open Sans",Arial,Helvetica,sans-serif}
*{box-sizing:border-box;margin:0;padding:0}
html,body{height:100%;background:#111;overflow:hidden;font-family:var(--sans);-webkit-font-smoothing:antialiased;color:var(--ink)}
#stage{position:fixed;inset:0;display:flex;align-items:center;justify-content:center}
#deck{width:1920px;height:1080px;position:relative;flex:none;transform-origin:center center}
.slide{position:absolute;inset:0;background:#fff;padding:48px 84px 0;display:none;flex-direction:column;overflow:hidden}
.slide.active{display:flex}
b{font-weight:700;color:var(--black)}
/* type scale: 12.5 caps / 15 small / 18 body / 22 sub / 34 title / 60 display */
.cap{font-size:12.5px;font-weight:700;letter-spacing:.1em;text-transform:uppercase;color:var(--g9)}
.sm{font-size:15px;line-height:1.45;color:var(--g11)}
.bd{font-size:18px;line-height:1.5;color:var(--ink)}
.sub{font-size:22px;font-weight:700;line-height:1.3;color:var(--black)}
/* chrome */
.hdr{height:30px;display:flex;justify-content:space-between;align-items:center}
.hdr .sec{display:flex;gap:12px;align-items:center;font-size:12.5px;font-weight:700;letter-spacing:.1em;text-transform:uppercase}
.hdr .sec i{width:12px;height:12px;background:var(--green)}
.trk{display:flex;gap:4px}
.trk span{font-size:12.5px;font-weight:700;padding:5px 12px;color:var(--g7);background:var(--bg)}
.trk span.on{background:var(--black);color:#fff}
h1.t{font-size:34px;line-height:1.22;font-weight:700;letter-spacing:-.01em;margin-top:20px;min-height:83px;max-width:1752px;color:var(--black)}
.body{flex:1;min-height:0;margin-top:22px;padding-bottom:22px;display:flex;flex-direction:column}
.ftr{flex:none;height:50px;display:flex;justify-content:space-between;align-items:center;border-top:1px solid var(--g2);font-size:12.5px;color:var(--g9)}
.ftr .n{font-weight:700;color:var(--black)}
/* atoms */
.lt{display:inline-flex;align-items:center;gap:8px;font-size:12.5px;font-weight:700;letter-spacing:.08em;text-transform:uppercase}
.lt::before{content:"";width:11px;height:11px;background:currentColor}
.lt.F{color:var(--F)}.lt.T{color:var(--T)}.lt.O{color:var(--O)}
.def{font-size:13px;font-weight:700;padding:1px 8px;background:var(--bg);border:1px solid var(--g2);white-space:nowrap}
.crit{font-size:11px;font-weight:700;letter-spacing:.08em;padding:1px 7px;border:1.5px solid var(--black);color:var(--black);white-space:nowrap;vertical-align:2px}
.prop{font-size:11px;font-weight:700;letter-spacing:.08em;padding:1px 7px;border:1px dashed var(--g7);color:var(--g11);white-space:nowrap;vertical-align:2px}
.open{font-size:11px;font-weight:700;letter-spacing:.08em;padding:1px 7px;background:var(--redbg);color:var(--red);white-space:nowrap;vertical-align:2px}
.callout{background:var(--black);color:#fff;padding:16px 24px;display:flex;gap:22px;align-items:baseline;border-left:8px solid var(--green);font-size:18px;line-height:1.45}
.callout .cap{color:var(--green);white-space:nowrap}
.callout b{color:#fff}
.rule{border-top:1px solid var(--g2)}
/* nest */
.nest{display:grid;grid-template-columns:200px repeat(3,1fr);column-gap:16px;flex:1;min-height:0}
.nest .sh{background:var(--black);color:#fff;padding:12px 18px;display:flex;justify-content:space-between;align-items:baseline}
.nest .sh b{color:#fff;font-size:22px}
.nest .sh span{font-size:15px;color:var(--g4)}
.nest .ax{display:flex;flex-direction:column;justify-content:flex-start;padding:14px 0 0}
.nest .ax .nm{font-size:22px;font-weight:700}
.nest .ax .q{font-size:15px;color:var(--g11);margin-top:2px;line-height:1.35}
.nest .ax.F .nm{color:var(--F)}.nest .ax.T .nm{color:var(--T)}.nest .ax.O .nm{color:var(--O)}
.nest .c{padding:14px 18px;border-left:6px solid;margin-top:10px;display:flex;flex-direction:column}
.nest .c.F{background:var(--Fbg);border-color:var(--F)}.nest .c.T{background:var(--Tbg);border-color:var(--T)}.nest .c.O{background:var(--Obg);border-color:var(--O)}
.nest .col{background:var(--bg);padding:0 12px 12px;display:flex;flex-direction:column}
/* cover/divider */
.dark{background:var(--black)!important;color:#fff;padding:0!important}
.dark .wrap{position:absolute;inset:0;padding:96px 100px 76px;display:flex;flex-direction:column}
.gbar{width:96px;height:8px;background:var(--green)}
/* table */
.tb{display:grid;column-gap:0}
.tb>div{padding:12px 14px;border-top:1px solid var(--g2);font-size:16px;line-height:1.45;color:var(--ink)}
.tb>div.h{background:var(--black);color:#fff;font-size:12.5px;font-weight:700;letter-spacing:.1em;text-transform:uppercase;border:none}
.tb>div.k{font-weight:700;color:var(--black)}
@media print{@page{size:1920px 1080px;margin:0}html,body{overflow:visible;height:auto;background:#fff}#stage{position:static;display:block}#deck{transform:none!important;height:auto}.slide{display:flex!important;position:relative;width:1920px;height:1080px;break-after:page}*{-webkit-print-color-adjust:exact;print-color-adjust:exact}}

.es{display:flex;gap:20px;padding:18px 0;border-top:1px solid var(--g2);flex:1}
.es.last{border-bottom:1px solid var(--g2)}
.es>span{flex:none;width:40px;height:40px;background:var(--black);color:#fff;font-weight:700;font-size:20px;display:flex;align-items:center;justify-content:center}
.es .bd{margin-top:4px;color:var(--g11);font-size:17px}
.team{display:flex;flex-direction:column;border-top:6px solid var(--black);padding-top:16px}
.tx{margin-top:18px;padding-top:14px;border-top:1px solid var(--g2)}
.tx .sm{font-size:16px}
.tx .cap{margin-bottom:5px}
.lb{display:flex;justify-content:space-between;gap:12px;padding:12px 16px;border-left:5px solid;font-size:16px}
.lb b{font-size:16px}.lb span{color:var(--g11)}
.lb.F{background:var(--Fbg);border-color:var(--F)}.lb.F b{color:var(--F)}.lb.T{background:var(--Tbg);border-color:var(--T)}.lb.T b{color:var(--T)}.lb.O{background:var(--Obg);border-color:var(--O)}.lb.O b{color:var(--O)}
.dp{display:flex;gap:14px;background:var(--bg);padding:14px 16px}.dp>span{flex:none;width:32px;height:32px;background:var(--black);color:#fff;font-weight:700;display:flex;align-items:center;justify-content:center}.dp b{font-size:17px}
.loop{background:var(--bg);padding:12px 18px;font-size:16px;color:var(--g11);line-height:1.45}
.home{background:var(--bg);padding:24px 26px;border-top:6px solid var(--black);display:flex;flex-direction:column}
.hk{margin-top:18px;padding-top:12px;border-top:1px solid var(--g2)}
.hk .cap{margin-bottom:6px}
.hl{display:flex;gap:6px}.hl span{flex:1;text-align:center;background:var(--black);color:#fff;font-size:14px;font-weight:700;padding:6px 0}.hl.dk span{background:#fff;color:var(--black)}
.home.dk{background:var(--black);color:#fff;border-top-color:var(--green)}
.home .hk.first{margin-top:auto}
.pg{display:flex;flex-direction:column;align-items:center;padding:24px 22px 0;text-align:center}
.dia{width:34px;height:34px;background:var(--black);transform:rotate(45deg)}
.pgi{padding:8px 0;border-top:1px solid var(--g2)}
.cl{margin-top:auto;padding-top:12px;font-size:15px;line-height:1.5;color:var(--g11)}.cl .cap{margin-bottom:4px}
.qq{font-size:21px;font-weight:600;line-height:1.35;color:var(--ink)}
.num{flex:none;width:30px;height:30px;border-radius:50%;background:var(--black);color:#fff;font-weight:700;font-size:15px;display:flex;align-items:center;justify-content:center}
.gs{display:flex;gap:20px;padding:18px 0;border-top:1px solid var(--g2);flex:1}
.gs.last{border-bottom:1px solid var(--g2)}
.gs>span{flex:none;width:40px;height:40px;background:var(--black);color:#fff;font-weight:700;font-size:20px;display:flex;align-items:center;justify-content:center}
.gs .bd{margin-top:4px;font-size:18px}
.gs .sub{font-size:24px}
.lo{padding:12px 14px;border-top:5px solid}
.lo.F{background:var(--Fbg);border-color:var(--F)}.lo.T{background:var(--Tbg);border-color:var(--T)}.lo.O{background:var(--Obg);border-color:var(--O)}
.scol{display:flex;flex-direction:column;background:var(--bg);padding:22px 24px;gap:14px}
.oc{display:flex;flex-direction:column;gap:6px}
.oc>span{align-self:flex-start;color:#fff;font-size:15px;font-weight:700;padding:5px 12px}
.exb{margin-top:auto;background:#fff;padding:14px 16px}
.exr{display:flex;justify-content:space-between;gap:12px;font-size:15px;padding:6px 0;border-top:1px solid var(--g1)}
.exr span{color:var(--g11)}
.arrw{display:flex;align-items:center;justify-content:center;font-size:30px;font-weight:700;color:var(--g9)}
.fl{padding:12px 30px 12px 18px;background:var(--bg);margin-right:8px;clip-path:polygon(0 0,94% 0,100% 50%,94% 100%,0 100%);font-size:17px}
.fl .cap{margin-bottom:3px}
.gt>div{font-size:17.5px;padding:16px 14px}
.gt>div.h{font-size:12.5px;padding:12px 14px}
.tier{background:var(--bg);padding:12px 16px}
.tier.dk{background:var(--black)}
.tier.dk b{color:#fff}
.tier b{display:block;font-size:18px;margin-bottom:4px}
.tier .sm{font-size:16px}
.cg{display:grid;grid-template-columns:230px 1fr;grid-template-rows:repeat(3,1fr);row-gap:14px;column-gap:16px;flex:1}
.cax{display:flex;flex-direction:column;padding:14px 16px;color:#fff}
.cax.F{background:var(--F)}.cax.T{background:var(--T)}.cax.O{background:var(--O)}
.cax .nm{font-size:22px;font-weight:700}
.cax .q{font-size:15px;line-height:1.35;margin-top:6px;opacity:.95}
.cax .sm{color:#fff;opacity:.85;font-size:13.5px}
.crow{display:grid;gap:12px}
.cc{padding:12px 14px;display:flex;flex-direction:column;border-top:4px solid}
.crow.F .cc{background:var(--Fbg);border-color:var(--F)}.crow.T .cc{background:var(--Tbg);border-color:var(--T)}.crow.O .cc{background:var(--Obg);border-color:var(--O)}
.cn{font-size:17px;font-weight:700;line-height:1.25}
.ct{font-size:15px;line-height:1.42;color:var(--g11);margin-top:6px}
.ce{margin-top:auto;padding-top:8px;display:flex;flex-wrap:wrap;gap:6px}
.rh{display:flex;gap:4px}
.rh span{width:40px;text-align:center;font-size:12.5px;font-weight:700;color:var(--g4)}
.rw{display:flex;justify-content:space-between;align-items:center;gap:12px;height:100%}
.rc{display:flex;gap:4px;flex:none}
.rc span{width:40px;height:30px;display:flex;align-items:center;justify-content:center;font-size:14px;font-weight:700}
.rc .xa{background:var(--black);color:#fff}.rc .xar{background:var(--black);color:#fff;font-size:12.5px}.rc .xr{background:var(--g11);color:#fff}
.rc .xs{border:2px solid var(--black);color:var(--black);background:#fff}.rc .xc{border:1px solid var(--g7);color:var(--g11);background:#fff}.rc .xi{color:var(--g7);font-weight:600;background:rgba(255,255,255,.55)}
.gr{background:var(--g1);border-left:6px solid var(--black);padding:14px 18px;margin-top:10px}
.mc{display:flex;flex-direction:column;border-top:6px solid var(--black);padding-top:14px}
.gst{display:flex;align-items:center;gap:26px;margin-top:auto;padding:18px 0;border-top:1px solid var(--g2)}
.gd{display:flex;align-items:center;gap:10px;font-size:18px;font-weight:700}.gd i{width:14px;height:14px;background:var(--black);transform:rotate(45deg)}
.mi{font-size:19px;line-height:1.45;padding:16px 0;border-bottom:1px solid var(--g1);color:var(--ink)}
.who{display:block;font-size:13px;font-weight:700;color:var(--g9);margin-top:2px}
.oqt>div{font-size:16.5px;padding:12px 12px}
.nx{display:flex;gap:16px;padding:13px 0;border-top:1px solid var(--g2);flex:1}
.nx.last{border-bottom:1px solid var(--g2)}
.nx .sm{font-size:16px}
.nx>span{flex:none;width:36px;height:36px;background:var(--black);color:#fff;font-weight:700;font-size:18px;display:flex;align-items:center;justify-content:center}
.apx{border-top:4px solid var(--green);padding-top:14px}

.lead{font-size:24px;line-height:1.45;font-weight:600;color:var(--ink);margin-top:10px}
.cmp{display:grid;grid-template-columns:220px 1fr 1fr;grid-template-rows:auto repeat(6,1fr)}
.cmp .ch{padding:12px 18px;font-size:13px;font-weight:700;letter-spacing:.1em;text-transform:uppercase}
.cmp .ch.a{background:var(--g1);color:var(--g11)}.cmp .ch.b{background:var(--black);color:#fff}
.cmp .ck,.cmp .ca,.cmp .cb{border-top:1px solid var(--g2);padding:16px 18px;font-size:19px;line-height:1.4;display:flex;align-items:center}
.cmp .ck{font-weight:700;padding-left:0}.cmp .ca{color:var(--g9);background:var(--bg)}
/* lifecycle */
.lcrow{display:grid;grid-template-columns:1fr 70px 1fr 70px 1fr;flex:1}
.st{border-top:8px solid var(--black);background:var(--bg);padding:20px 28px 14px;display:flex;flex-direction:column}
.stn{font-size:36px;font-weight:700;letter-spacing:-.01em}
.str{font-size:16px;font-weight:700;color:var(--g9);text-transform:uppercase;letter-spacing:.08em;margin-top:2px}
.std{font-size:20px;line-height:1.42;margin-top:10px;margin-bottom:14px}
.wh{color:var(--black)!important;margin-bottom:6px}
ol.stp{list-style:none;counter-reset:s;margin-bottom:12px}
ol.stp li{counter-increment:s;font-size:18px;line-height:1.35;padding:5px 0 5px 36px;position:relative;border-top:1px solid var(--g2)}
ol.stp li::before{content:counter(s);position:absolute;left:0;top:6px;width:22px;height:22px;background:var(--black);color:#fff;font-size:12.5px;font-weight:700;display:flex;align-items:center;justify-content:center}
.ste{font-size:18px!important;padding:8px 0!important}
.ste{display:flex;gap:14px;font-size:17px;padding:10px 0;border-top:1px solid var(--g2)}
.ste.first{margin-top:auto}
.ste span{width:70px;flex:none;font-size:12.5px;font-weight:700;letter-spacing:.1em;text-transform:uppercase;color:var(--g9);padding-top:3px}
.ar{display:flex;align-items:center;justify-content:center;font-size:40px;color:var(--black)}
.homes2{margin-top:20px;padding-top:16px;border-top:2px solid var(--black)}
.hrow{display:grid;grid-template-columns:1fr 360px 1fr;margin-top:10px}
.hrow .hb{padding:16px 26px}
.hb .cap{margin-bottom:6px}
.ptx{font-size:17px;line-height:1.4;color:var(--g11);margin-top:6px}
.homes{display:grid;grid-template-columns:200px 1.55fr 300px 1.15fr;align-items:stretch;margin-top:26px}
.hlab{font-size:12.5px;font-weight:700;letter-spacing:.1em;text-transform:uppercase;display:flex;align-items:center}
.hb{padding:24px 28px;display:flex;flex-direction:column;gap:6px}
.hb b{font-size:26px}.hb span{font-size:19px;line-height:1.45}
.hb.h1{border:2px solid var(--black)}
.hb.h2{background:var(--black);color:#fff}.hb.h2 b{color:#fff}.hb.h2 span{color:var(--g4)}
.hpro{padding:10px 30px;display:flex;flex-direction:column;justify-content:center;position:relative}
.harr{height:2px;background:var(--black);margin-top:10px;position:relative}
.harr::after{content:"";position:absolute;right:-2px;top:-6px;border-left:12px solid var(--black);border-top:7px solid transparent;border-bottom:7px solid transparent}
/* 3x3 grid */
.g9{display:grid;grid-template-columns:230px repeat(3,1fr);gap:12px 16px;flex:1}
.g9h{background:var(--black);color:#fff;padding:14px 20px;display:flex;justify-content:space-between;align-items:baseline}
.g9h b{color:#fff;font-size:24px}.g9h span{font-size:15px;color:var(--g4)}
.g9l{display:flex;flex-direction:column;justify-content:center;padding-left:18px;border-left:8px solid}
.g9l b{font-size:24px}.g9l span{font-size:16px;color:var(--g11);margin-top:4px}
.g9l.F{border-color:var(--F)}.g9l.F b{color:var(--F)}.g9l.T{border-color:var(--T)}.g9l.T b{color:var(--T)}.g9l.O{border-color:var(--O)}.g9l.O b{color:var(--O)}
.g9c{padding:18px 22px;display:flex;flex-direction:column;justify-content:center}
.g9c.F{background:var(--Fbg)}.g9c.T{background:var(--Tbg)}.g9c.O{background:var(--Obg)}
.g9c .q{font-size:22px;line-height:1.38;font-weight:600}
.foot2{margin-top:18px;font-size:18px;color:var(--g11);display:flex;align-items:center;gap:10px}
ul.cr{list-style:none}
ul.cr li{font-size:16.5px;line-height:1.35;padding:4px 0 4px 18px;position:relative;color:var(--ink)}
ul.cr li::before{content:"";position:absolute;left:2px;top:12px;width:6px;height:6px;border:1.5px solid var(--g9);border-radius:50%}
ul.cr li.k{font-weight:700}
ul.cr li.k::before{background:var(--black);border-color:var(--black)}
.kd{display:inline-block;width:10px;height:10px;border-radius:50%;background:var(--black)}
/* scoring */
.sflow{display:grid;grid-template-columns:1fr 60px 1fr 60px 1fr;flex:1}
.gl2{margin-top:28px}
.gbar2{display:grid;grid-template-columns:1fr 1fr 2fr 1fr 1fr;gap:6px;margin-top:12px}
.gseg{background:var(--black);color:#fff;font-size:17px;font-weight:700;padding:10px 16px}
.gseg.pre{background:var(--g1);color:var(--g11)}
.gcols{display:grid;grid-template-columns:1fr 1fr 2fr 1fr 1fr;gap:6px;margin-top:16px}
.gc{display:flex;flex-direction:column;gap:3px;padding:0 16px}
.gc.two{flex-direction:row;padding:0}.gc.two>div{flex:1;display:flex;flex-direction:column;gap:3px;padding:0 16px}
.gc i{width:18px;height:18px;background:var(--black);transform:rotate(45deg);margin:2px 0 10px 2px}
.gc b{font-size:20px}.gc span{font-size:16px;color:var(--ink)}.gc em{font-style:normal;font-size:15px;color:var(--g9)}
.sbox{background:var(--bg);padding:24px 26px;display:flex;flex-direction:column;gap:12px}
.sbox .opt{font-size:19px;line-height:1.4}.sbox{padding:32px 34px!important;gap:16px!important}
.opt span{font-size:16px!important;min-width:170px!important;padding:6px 12px!important}
.sfoot{margin-top:auto;padding-top:14px;border-top:1px solid var(--g2);font-size:17px;color:var(--g11);line-height:1.45}
.cag{margin-top:auto;display:grid;grid-template-columns:repeat(4,1fr);gap:28px 24px}
.cag>div{border-top:2px solid #333;padding-top:14px;display:flex;flex-direction:column;gap:4px}
.cag span{color:var(--green);font-size:14px;font-weight:700;letter-spacing:.1em}
.cag b{color:#fff;font-size:24px}.cag em{font-style:normal;color:var(--g4);font-size:16px;line-height:1.4}
.jfl{margin-top:56px}
.mc .mi{font-size:20px!important;padding:20px 0!important}
.jrow{display:flex;align-items:stretch}
.jb{flex:1;background:var(--bg);border-top:4px solid var(--black);padding:22px 20px;min-height:190px;display:flex;flex-direction:column;gap:6px}
.jb b{font-size:21px}.jb span{font-size:17px;color:var(--g11);line-height:1.4}
.jar{width:34px;display:flex;align-items:center;justify-content:center;font-size:24px}
.iex{margin-top:36px;background:var(--bg);padding:22px 26px}
.itb{display:grid;grid-template-columns:1fr 80px 90px 90px;margin-top:10px}
.itb>div{padding:9px 0;border-top:1px solid var(--g2);font-size:18px}
.itb .h{font-size:12.5px;font-weight:700;letter-spacing:.1em;text-transform:uppercase;color:var(--g9);border-top:none}
.itb .r{text-align:right}.itb .k{font-weight:700}
.itb .t{font-weight:700;border-top:2px solid var(--black);font-size:20px}
.ires{margin-top:14px;display:flex;gap:16px;align-items:center;font-size:18px}
.ires span{background:var(--black);color:#fff;font-weight:700;padding:8px 18px;font-size:18px}
.sex{margin-top:auto;background:#fff;border-left:4px solid var(--black);padding:14px 18px;font-size:17px;line-height:1.45}
.sex span{display:block;font-size:12.5px;font-weight:700;letter-spacing:.1em;text-transform:uppercase;color:var(--g9);margin-bottom:4px}
.sex+.sfoot{margin-top:16px}
.sq{font-size:28px;font-weight:700;line-height:1.3;margin-bottom:6px}
.opt{display:flex;gap:12px;align-items:baseline;font-size:16px;color:var(--g11)}
.opt span{flex:none;font-size:15px;font-weight:700;padding:4px 12px;min-width:90px;text-align:center}
.opt em{font-style:normal}
.o1{background:var(--black);color:#fff}.o2{background:var(--g9);color:#fff}.o3{border:2px solid var(--black);color:var(--black)}
.sar{display:flex;align-items:center;justify-content:center;font-size:34px;color:var(--g9)}
.gline{margin-top:auto;display:grid;grid-template-columns:200px 1fr;padding-top:28px;border-top:2px solid var(--black)}
.glab{font-size:12.5px;font-weight:700;letter-spacing:.1em;text-transform:uppercase;padding-top:6px}
.gl{display:grid;grid-template-columns:repeat(6,1fr);gap:20px}
.gi{display:flex;flex-direction:column;gap:4px}
.gi i{width:20px;height:20px;background:var(--black);transform:rotate(45deg);margin:2px 0 10px 2px}
.gi b{font-size:20px}.gi span{font-size:15px;color:var(--g9);font-weight:700}.gi em{font-style:normal;font-size:16px;color:var(--g11)}
/* teams */
.tm{display:grid;grid-template-columns:150px repeat(5,1fr);column-gap:20px;flex:1;grid-template-rows:auto 1fr 1fr 1fr auto auto}
.tmh{border-top:8px solid var(--black);padding:14px 0 16px}
.tn{font-size:26px;font-weight:700;margin:4px 0 2px}
.tmr{font-size:13px;font-weight:700;letter-spacing:.1em;text-transform:uppercase;border-top:1px solid var(--g2);padding:16px 0;display:flex;align-items:flex-start}
.tmc{font-size:21px;line-height:1.42;border-top:1px solid var(--g2);padding:16px 0}
.tmr.so,.tmc.so{border-top:2px solid var(--black);font-weight:700}
.tmc.so{font-size:18px}
.tmr.wk,.tmc.wk{color:var(--g9);font-size:15px}
.tmr.wk{font-size:13px}
/* example */
.exg{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));grid-template-rows:auto 1fr;gap:0 24px;flex:1}
.exh{background:var(--black);color:#fff;font-size:24px;font-weight:700;padding:12px 20px}
.exc{display:flex;flex-direction:column;gap:0;background:var(--bg);padding:6px 20px 20px}
.ex{display:flex;gap:14px;padding:16px 0;border-bottom:1px solid var(--g2)}
.exm{display:flex;gap:12px;align-items:center}
.who2{font-size:14px;font-weight:700;color:var(--g9)}
.ext{font-size:21px;line-height:1.45;margin-top:6px}
.ex{padding:26px 0!important}
.gres{margin-top:auto;padding:14px 16px;display:flex;flex-direction:column;gap:6px}
.gres>div:first-child{display:flex;justify-content:space-between;align-items:baseline}
.gres b{font-size:21px}
.gres{padding:18px 20px!important}
.lsc{display:grid;grid-template-columns:44px minmax(0,1fr) minmax(0,1fr) minmax(0,1.2fr);gap:5px;margin:6px 0 4px;align-items:center}
.lsl{font-size:12.5px;font-weight:700;letter-spacing:.08em;text-transform:uppercase;opacity:.75}
.lsv{font-size:13.5px;padding:6px 9px;display:flex;align-items:center;gap:6px;white-space:nowrap}
.lsv i{width:9px;height:9px;flex:none}.lsv i.F{background:var(--F)}.lsv i.T{background:var(--T)}.lsv i.O{background:var(--O)}
.lsv b{font-size:14px!important;margin-left:auto}
.gres.ok .lsv{background:#262626}.gres.ok .lsv i.F{background:#7f9cd6}
.gres.no .lsv{background:var(--g1)}
.lsv.f b{color:#DA291C!important}
.gres.ok .lsv.f b{color:#ff6b5e!important}
.gres.ok{background:var(--black);color:#fff}.gres.ok b{color:#fff}
.gres.no{border:2px solid var(--black);background:#fff}
.gtx{font-size:17px;line-height:1.4;opacity:.9}
/* next */
.oq2{display:grid;grid-template-columns:60px 1fr 230px;flex:1;grid-template-rows:auto repeat(6,1fr)}
.oq2>div{border-top:1px solid var(--g2);padding:14px 10px;font-size:18.5px;line-height:1.42;display:flex;align-items:center}
.oq2>div>span{display:block}
.oq2 .oqh{border:none;background:var(--black);color:#fff;font-size:12.5px;font-weight:700;letter-spacing:.1em;text-transform:uppercase;padding:10px}
.oqn{font-weight:700;color:var(--red)}
.oqp{color:var(--g11)}
.ns2{display:flex;flex-direction:column;flex:1}
.nsi{display:flex;gap:18px;border-top:1px solid var(--g2);padding:18px 0;flex:1}
.nsi:last-child{border-bottom:1px solid var(--g2)}
.nsi>span{flex:none;width:42px;height:42px;background:var(--black);color:#fff;font-weight:700;font-size:20px;display:flex;align-items:center;justify-content:center}
.nsi b{font-size:23px;display:block;margin:2px 0 4px}
.nsi .sm{font-size:18px}
.nsi{align-items:flex-start}
.cg{grid-template-columns:220px 1fr!important}
.cax .nm{font-size:24px!important}.cax .q{font-size:16.5px!important;margin-top:8px!important}.cax .sm{font-size:14px!important}
.cn{font-size:19px!important}.ct{font-size:16px!important;margin-top:8px!important}
.ev{margin-top:14px;padding-top:10px;border-top:1px solid rgba(0,0,0,.1);font-size:15px;line-height:1.4;color:var(--ink)}
.ev span{display:block;font-size:11.5px;font-weight:700;letter-spacing:.1em;text-transform:uppercase;color:var(--g9);margin-bottom:3px}
.cc{padding:14px 16px!important}

/* ===== v7: green accents ===== */
:root{--dg:#26890D;--gl:#EEF6E2;--gm:#C7E39A}
.trk span.on{background:var(--green);color:#000}
.ftr .n{color:var(--dg)}
ol.stp li::before{background:var(--green)!important;color:#000!important}
.st{border-top-color:var(--green)!important}
.ar{color:var(--green)!important;font-weight:700}
.wh{color:var(--dg)!important}
.hb.h2{border-left:8px solid var(--green)}
.harr{background:var(--green)}.harr::after{border-left-color:var(--green)}
.homes2{border-top-color:var(--green)!important}
.g9h{border-top:6px solid var(--green)}
.o1{background:var(--green)!important;color:#000!important}
.o3{border:2px solid var(--red)!important;color:var(--red)!important;background:#fff}
.sar{color:var(--green)!important;font-weight:700}
.gc i{background:var(--green)!important}
.gseg{border-top:4px solid var(--green)}
.gseg.pre{border-top-color:var(--g4)}
.sex{border-left-color:var(--green)!important}
.nsi>span{background:var(--green)!important;color:#000!important}
.oqn{color:var(--dg)!important}
.oq2 .oqh{border-top:4px solid var(--green)!important}
.callout{border-left-color:var(--green)}

/* ===== cover agenda ===== */
.cag3{margin-top:auto;display:grid;grid-template-columns:repeat(3,1fr);gap:22px 40px}
.cag3>div{border-top:2px solid #333;padding-top:12px;display:grid;grid-template-columns:48px 1fr;row-gap:2px}
.cag3 span{grid-row:1/3;color:var(--green);font-size:20px;font-weight:700;padding-top:2px}
.cag3 b{color:#fff;font-size:24px}.cag3 em{font-style:normal;color:var(--g4);font-size:16px}

/* ===== why ===== */
.wyl{background:#000;color:#fff;padding:36px 38px;display:flex;flex-direction:column;border-top:8px solid var(--green)}
.wyt{font-size:26px;line-height:1.42;font-weight:600;color:#fff;margin-top:12px}
.wyd{margin-top:auto;border-left:6px solid var(--green);padding:6px 0 6px 20px;font-size:18px;line-height:1.45;color:#e6e6e6;display:flex;flex-direction:column;gap:6px}
.wy{display:grid;grid-template-columns:200px 1fr 1.3fr;grid-template-rows:48px repeat(3,50px 1fr 1fr);column-gap:8px}
.wyh{display:flex;align-items:center;padding:0 22px;font-size:13px;font-weight:700;letter-spacing:.1em;text-transform:uppercase}
.wyh.a{background:var(--g1);color:var(--g11)}.wyh.b{background:var(--green);color:#000}
.wyg{grid-column:1/-1;display:flex;align-items:flex-end;gap:14px;font-size:21px;font-weight:700;padding-bottom:8px;border-bottom:3px solid var(--black)}
.wyg span{color:var(--dg);font-size:21px}
.wyk{display:flex;align-items:center;font-size:19px;font-weight:700;border-bottom:1px solid var(--g2)}
.wya,.wyb{display:flex;align-items:center;gap:16px;padding:0 22px;font-size:19px;line-height:1.38;border-bottom:1px solid var(--g2)}
.wya{background:var(--bg);color:var(--g9)}
.wya i,.wyb i{flex:none;width:26px;height:26px;display:flex;align-items:center;justify-content:center;font-style:normal;font-weight:700;font-size:15px}
.wya i{color:var(--g7);border:1.5px solid var(--g4)}
.wyb{background:var(--gl);color:var(--ink)}
.wyb i{background:var(--green);color:#000}

/* ===== teams ===== */
.tmx{display:grid;grid-template-columns:190px repeat(5,minmax(0,1fr));grid-template-rows:auto repeat(3,1fr) auto auto;gap:8px;flex:1}
.tmx0{display:flex;flex-direction:column;justify-content:flex-end;padding-bottom:16px}
.tmx0 span{font-size:13px;font-weight:700;letter-spacing:.1em;text-transform:uppercase;color:var(--dg)}
.tmx0 b{font-size:22px;line-height:1.2;margin-top:4px}
.tmxh{background:#000;border-top:8px solid var(--green);padding:16px 20px 18px;display:flex;flex-direction:column}
.tmxh .rv{font-size:13px;font-weight:700;letter-spacing:.12em;text-transform:uppercase;color:var(--green)}
.tmxh .nm{font-size:28px;font-weight:700;color:#fff;margin-top:4px;line-height:1.15}
.tmxh .ds{font-size:14.5px;color:var(--g4);margin-top:6px;line-height:1.4}
.tmxs{border-left:6px solid var(--green);padding:14px 16px;display:flex;flex-direction:column;justify-content:center;background:#fff}
.tmxs b{font-size:23px}.tmxs span{font-size:12.5px;font-weight:700;letter-spacing:.08em;text-transform:uppercase;color:var(--g9);margin-top:4px}
.tmxs.so,.tmxs.wk{border-left-color:#000}
.tmxs.wk{padding:10px 16px}.tmxs.wk b{font-size:18px}
.tmxc{background:var(--bg);padding:16px 20px;font-size:20px;line-height:1.42;color:var(--ink);display:flex;align-items:center}
.tmxo{padding:14px 18px;border-top:5px solid;display:flex;flex-direction:column;gap:4px;min-height:84px;justify-content:center}
.tmxo b{font-size:19px;display:flex;align-items:center;gap:10px}
.tmxo b i{width:13px;height:13px;flex:none}
.tmxo span{font-size:13.5px;color:var(--g11);line-height:1.35}
.tmxo.F{background:var(--Fbg);border-color:var(--F)}.tmxo.F b{color:var(--F)}.tmxo.F i{background:var(--F)}
.tmxo.T{background:var(--Tbg);border-color:var(--T)}.tmxo.T b{color:var(--T)}.tmxo.T i{background:var(--T)}
.tmxo.O{background:var(--Obg);border-color:var(--O)}.tmxo.O b{color:var(--O)}.tmxo.O i{background:var(--O)}
.tmxo.N{background:#fff;border:1.5px dashed var(--g4);border-top:5px solid var(--g4)}.tmxo.N b{color:var(--g11)}
.tmxo.G{background:var(--green);border-color:#000}.tmxo.G b{color:#000}.tmxo.G span{color:#1d2b05}
.tmxw{display:flex;flex-wrap:wrap;gap:6px;align-content:center;padding:6px 0}
.tmxw span{font-size:14px;padding:4px 11px;border:1px solid var(--g4);background:#fff;color:var(--ink);white-space:nowrap}

/* ===== criteria per stage ===== */
.cg7{display:grid;grid-template-columns:230px minmax(0,1fr);grid-template-rows:repeat(3,1fr);gap:12px 14px;flex:1}
.cl7{color:#fff;padding:18px 20px;display:flex;flex-direction:column}
.cl7.F{background:var(--F)}.cl7.T{background:var(--T)}.cl7.O{background:var(--O)}
.cl7 .nm{font-size:26px;font-weight:700}
.cl7 .q{font-size:16px;line-height:1.38;margin-top:8px;opacity:.95}
.cl7 .sg{margin-top:auto;font-size:15px;font-weight:700;display:flex;flex-direction:column;gap:2px}
.cl7 .sg span{font-size:11.5px;letter-spacing:.1em;text-transform:uppercase;opacity:.75}
.cr7{display:grid;gap:10px}
.cc7{border-top:5px solid;padding:12px 14px 12px;display:flex;flex-direction:column;min-width:0}
.cc7.F{background:var(--Fbg);border-color:var(--F)}.cc7.T{background:var(--Tbg);border-color:var(--T)}.cc7.O{background:var(--Obg);border-color:var(--O)}
.cc7 .h{font-size:18px;font-weight:700;line-height:1.25;display:flex;justify-content:space-between;gap:8px;align-items:flex-start}
.cad{flex:none;font-size:10.5px;font-weight:700;letter-spacing:.06em;text-transform:uppercase;background:#fff;border:1px solid var(--g4);padding:2px 6px;color:var(--g11);margin-top:2px}
.cc7 .tx{font-size:15px;line-height:1.42;color:var(--g11);margin-top:6px}
.ev7{margin-top:10px;padding-top:8px;border-top:1px solid rgba(0,0,0,.1);font-size:14.5px;line-height:1.38;color:var(--ink)}
.ev7 span{display:block;font-size:10.5px;font-weight:700;letter-spacing:.1em;text-transform:uppercase;color:var(--g9);margin-bottom:2px}
.tg{margin-top:auto;padding-top:8px;display:flex;flex-wrap:wrap;gap:5px}
.ck,.thr,.opn{font-style:normal;font-size:11.5px;font-weight:700;padding:2px 7px;white-space:nowrap;letter-spacing:.04em}
.ck{background:#000;color:#fff;text-transform:uppercase;letter-spacing:.08em}
.thr{background:#fff;border:1.5px solid var(--green);color:#000}
.opn{background:var(--redbg);color:var(--red);text-transform:uppercase;letter-spacing:.08em}
.lg7{display:flex;gap:30px;align-items:center;margin-top:12px;font-size:15px;color:var(--g11)}
.lg7 i{margin-right:6px}
.lg7 .gt{margin-left:auto;background:var(--gl);border-left:5px solid var(--green);padding:6px 14px;color:var(--ink)}

/* ===== scored example ===== */
.exw{display:grid;grid-template-columns:540px minmax(0,1fr);gap:36px;flex:1;min-height:0}
.sty{display:flex;flex-direction:column}
.sti{display:flex;gap:14px;padding:11px 0;border-top:1px solid var(--g2)}
.n7{flex:none;width:30px;height:30px;border-radius:50%;background:#000;color:#fff;font-weight:700;font-size:14px;display:flex;align-items:center;justify-content:center;margin-top:2px}
.sti.bad .n7{background:var(--red)}.sti.good .n7{background:var(--green);color:#000}
.stt{font-size:17px;line-height:1.42;margin-top:4px}
.sti.bad .stt b{color:var(--red)}.sti.good .stt b{color:var(--dg)}
.lt.gx{color:var(--black)}
.lsq{display:inline-block;width:11px;height:11px}.lsq.F{background:var(--F)}.lsq.T{background:var(--T)}.lsq.O{background:var(--O)}
.pro7{background:#000;color:#fff;border-left:8px solid var(--green);padding:14px 18px;font-size:16px;line-height:1.45}
.pro7 b{color:var(--green)}
.sc7{display:grid;grid-template-rows:auto;grid-auto-rows:minmax(0,1fr);min-height:0}
.sch{background:#000;color:#fff;font-size:12.5px;font-weight:700;letter-spacing:.1em;text-transform:uppercase;padding:10px 12px;border-top:4px solid var(--green)}
.sch.c{padding-left:12px}
.scl{display:flex;align-items:center;gap:8px;padding:0 12px;font-size:15.5px;font-weight:700;margin-top:6px}
.scl span{font-size:12px;font-weight:600;color:var(--g11);margin-left:8px}
.scl.F{background:var(--Fbg);color:var(--F)}.scl.T{background:var(--Tbg);color:var(--T)}.scl.O{background:var(--Obg);color:var(--O)}

.scn{display:flex;align-items:center;gap:8px;padding:0 12px;font-size:15.5px;border-bottom:1px solid var(--g1);min-width:0}
.scn.k{font-weight:700}
.ckd{font-size:9.5px;font-weight:700;letter-spacing:.08em;text-transform:uppercase;border:1.2px solid #000;padding:0 5px;line-height:15px}
.rs{display:flex;align-items:center;gap:8px;padding:0 10px;border-bottom:1px solid var(--g1);min-width:0}
.rk{flex:none;font-size:12px;font-weight:700;padding:3px 0;width:96px;text-align:center}
.rk.m{background:var(--green);color:#000}.rk.c{background:var(--g4);color:#000}.rk.n{background:var(--red);color:#fff}.rk.x{background:#fff;color:var(--g9);border:1.2px dashed var(--g4);padding:2px 0}
.rs em{font-style:normal;font-size:12.5px;line-height:1.2;color:var(--g11)}
.vd{font-size:13px;font-weight:700;letter-spacing:.08em;text-transform:uppercase;padding:3px 0;width:96px;text-align:center;display:inline-block}
.vd.p{background:var(--green);color:#000}.vd.f{background:var(--red);color:#fff}
.scl.v{padding:0 10px}
.scg{background:#000;color:#fff;font-size:16px;font-weight:700;display:flex;align-items:center;gap:10px;padding:0 12px;margin-top:8px}
.scg.v{padding:0 10px}
.scg em{font-style:normal;font-size:13px;font-weight:600;color:var(--g4)}

/* ===== jira ===== */
.jp3{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:28px;flex:1}
.jpc{background:var(--bg);display:flex;flex-direction:column}
.jph{background:#000;border-top:8px solid var(--green);padding:20px 22px;display:flex;gap:16px;align-items:flex-start}
.jn{flex:none;width:44px;height:44px;background:var(--green);color:#000;font-weight:700;font-size:22px;display:flex;align-items:center;justify-content:center}
.jph b{display:block;font-size:28px;color:#fff;margin-top:4px}
.jph em{font-style:normal;display:block;font-size:15.5px;color:var(--g4);margin-top:4px}
.jpr{display:grid;grid-template-columns:150px 1fr;gap:12px;padding:20px 22px;border-bottom:1px solid var(--g2)}
.jpr span{font-size:12px;font-weight:700;letter-spacing:.1em;text-transform:uppercase;color:var(--dg);padding-top:3px}
.jpr div{font-size:18.5px;line-height:1.45;color:var(--ink)}
.jhr{margin-top:auto;padding:18px 22px;font-size:18px;font-weight:700}
.jhr.no{background:#fff;border:1.5px dashed var(--g4);color:var(--g11)}
.jhr.yes{background:var(--green);color:#000}
.jhr.mid{background:#000;color:#fff}
.sw{position:relative;width:1752px;height:560px;flex:none}
.swh{position:absolute;top:0;height:36px;background:#000;color:#fff;font-size:13px;font-weight:700;letter-spacing:.1em;text-transform:uppercase;display:flex;align-items:center;padding-left:14px;border-top:4px solid var(--green)}
.swl{position:absolute;left:0;width:218px;background:var(--bg);border-left:6px solid var(--green);padding:0 16px;display:flex;flex-direction:column;justify-content:center;box-sizing:border-box}
.swl b{font-size:19px}.swl span{font-size:13.5px;color:var(--g11);margin-top:2px}
.swb{position:absolute;left:230px;right:0;border-bottom:1px solid var(--g2)}
.swt{position:absolute;background:#fff;border:2px solid #000;padding:10px 14px;display:flex;flex-direction:column;justify-content:center;box-sizing:border-box;z-index:2}
.swt.g{border-color:var(--green);border-width:3px;background:var(--gl)}
.swt b{font-size:17px}.swt span{font-size:13.5px;color:var(--g11);margin-top:2px}
.swa{position:absolute;left:0;top:0;z-index:3;pointer-events:none}
.jb3{margin-top:auto;display:grid;grid-template-columns:1fr 1fr 1fr;gap:24px}
.jbx{background:var(--bg);padding:18px 22px;border-top:5px solid var(--green)}
.jbx.dk{background:#000;color:#fff}
.chips{display:flex;flex-wrap:wrap;gap:7px;margin-top:12px}
.chips span{font-size:15px;padding:5px 11px;background:#fff;border:1px solid var(--g2)}
.jno{margin-top:10px;font-size:15px;font-weight:700;color:var(--dg)}
.jnv{margin-top:10px;font-size:17px;line-height:1.45;color:#fff}
.jop{margin-top:12px;font-size:14.5px;color:var(--g4);border-top:1px solid #333;padding-top:10px}
.why7{margin-top:auto;background:var(--gl);border-left:6px solid var(--green);padding:16px 20px;font-size:16.5px;line-height:1.5;color:var(--ink)}
.why7 .cap{margin-bottom:6px}
.tmxs span{white-space:nowrap}
.wyt{font-size:27px}

.sti{padding:9px 0!important}.stt{font-size:16.5px!important}
.scl.v{padding:0 10px!important;margin-left:0}
.scl.v .vd{margin:0}
.jpr{padding:16px 22px!important}.jpr div{font-size:17.5px!important}
.jpr{flex:1;align-items:center}.jpr span{padding-top:0!important}
.o2{background:var(--g4)!important;color:#000!important}
/* ===== lifecycle: per-client band ===== */
.cl1w{margin-top:20px;display:grid;grid-template-columns:330px repeat(3,1fr);gap:14px;border-top:3px solid var(--green);padding-top:16px}
.cl1l{display:flex;flex-direction:column;justify-content:center;gap:6px}
.cl1l b{font-size:22px;line-height:1.25}
.cl1{border:2px solid #000;padding:12px 16px;display:flex;flex-direction:column;gap:8px}
.cl1h{display:flex;align-items:baseline;gap:10px}.cl1h b{font-size:19px}.cl1h span{font-size:14px;color:var(--g11)}
.cl1r{display:flex;align-items:center;gap:6px}
.cl1r span{flex:1;text-align:center;background:var(--green);color:#000;font-size:14px;font-weight:700;padding:5px 0}
.cl1r i{font-style:normal;font-weight:700;color:var(--dg)}
.cl1g{font-size:13.5px;color:var(--g11)}
/* ===== across clients ===== */
.acd{position:relative;width:1752px;height:430px;flex:none}
.aph{position:absolute;top:0;height:40px;display:flex;align-items:center;gap:12px;font-size:15px;font-weight:700;letter-spacing:.06em;text-transform:uppercase;border-bottom:3px solid #000}
.aph b{width:28px;height:28px;background:#000;color:#fff;display:flex;align-items:center;justify-content:center;font-size:15px}
.aph.g{border-bottom-color:var(--green)}.aph.g b{background:var(--green);color:#000}
.abx{position:absolute;border:2px solid #000;background:#fff;padding:18px 22px;display:flex;flex-direction:column;gap:6px;box-sizing:border-box}
.abx.dk{background:#000;border:none;border-top:8px solid var(--green)}
.abt{font-size:28px;font-weight:700;line-height:1.15}.abt.sm2{font-size:22px}
.abd{font-size:17px;line-height:1.45;color:var(--g11)}
.acy{margin-top:auto;display:flex;align-items:center;gap:6px}
.acy span{flex:1;text-align:center;background:var(--green);color:#000;font-weight:700;font-size:15px;padding:7px 4px;white-space:nowrap}
.acy i{font-style:normal;font-weight:700;color:var(--dg);font-size:18px}
.agt{position:absolute;display:flex;justify-content:center}
.agt span{font-size:12px;font-weight:700;letter-spacing:.08em;text-transform:uppercase;color:#000;background:var(--gl);border:1.5px solid var(--green);padding:4px 6px;text-align:center;line-height:1.25}
.acore{margin-top:auto;display:flex;flex-wrap:wrap;gap:6px}
.acore span{font-size:13.5px;color:#fff;border:1px solid #555;padding:4px 9px}
.acs{position:absolute;left:0;top:0;pointer-events:none;z-index:3}
.alg{display:flex;gap:40px;margin-top:14px;font-size:16px;color:var(--ink)}
.alg span{display:block;line-height:1.4}
.alg .ls{margin-right:10px;vertical-align:middle}
.ls{display:inline-block;width:34px;height:0;border-top:3px solid #000;flex:none}.ls.d{border-top:3px dashed var(--dg)}
.acl{margin-top:auto;display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:20px}
.acc{background:var(--bg);padding:14px 20px;border-top:5px solid var(--green)}
.acc.re{border-top-color:#000}
.acc ul{list-style:none;margin-top:8px}
.acc li{font-size:17px;line-height:1.38;padding:6px 0 6px 26px;position:relative;border-top:1px solid var(--g2)}
.acc li:first-child{border-top:none}
.acc li::before{content:"✓";position:absolute;left:0;top:8px;width:17px;height:17px;background:var(--green);color:#000;font-size:11px;font-weight:700;display:flex;align-items:center;justify-content:center}
.acc.re li::before{content:"↻";background:#000;color:#fff}
.cag3{grid-template-columns:repeat(5,1fr)!important;gap:22px 28px!important}
.cag3>div{grid-template-columns:40px 1fr!important}
.cag3 b{font-size:21px!important}.cag3 em{font-size:14.5px!important}
.abg{display:flex;flex-wrap:wrap;gap:6px;margin-top:8px}.abg span{font-size:13px;font-weight:700;border:1.5px solid var(--green);padding:3px 9px;background:var(--gl)}
.abg::before{content:"Gates run here";width:100%;font-size:11.5px;font-weight:700;letter-spacing:.1em;text-transform:uppercase;color:var(--g9)}
.wip{font-style:normal;margin-left:14px;background:#fff;border:1.5px dashed var(--dg);color:var(--dg);padding:3px 10px;font-size:11.5px;letter-spacing:.1em}
.nsw{margin-top:8px;font-size:14.5px;font-weight:700;color:var(--dg)}
.trk span{padding:5px 10px!important}
</style></head><body><div id="stage"><div id="deck">
<section class="slide dark"><div class="wrap">
<div class="gbar"></div>
<div class="cap" style="color:var(--green);margin-top:28px;font-size:15px">Internal · Draft for discussion · November 2026</div>
<div style="font-size:72px;line-height:1.05;font-weight:700;letter-spacing:-.02em;margin-top:22px">Productizing our AI agents<span style="color:var(--green)">.</span></div>
<div style="font-size:28px;line-height:1.45;color:var(--g4);margin-top:22px;max-width:1150px">One standard for how every agent is created, operated and changed: the lifecycle, the criteria, how we score them, and who does what</div>
<div class="cag3"><div><span>01</span><b>Why</b><em>What productization means</em></div><div><span>02</span><b>Lifecycle</b><em>Create, Operate, Iterate at each client</em></div><div><span>03</span><b>Across clients</b><em>Specific, then generic, then specific again</em></div><div><span>04</span><b>Model</b><em>Three lenses inside every stage</em></div><div><span>05</span><b>Scoring</b><em>How a gate is decided</em></div><div><span>06</span><b>Teams</b><em>Who does what, and who signs</em></div><div><span>07</span><b>Create</b><em>Criteria, then one skill scored</em></div><div><span>08</span><b>Operate</b><em>Criteria, then one skill scored</em></div><div><span>09</span><b>Iterate</b><em>Criteria, then one skill scored</em></div><div><span>10</span><b>Next steps</b><em>Open questions, next steps, work in progress</em></div></div><div style="margin-top:30px;font-size:18px;color:var(--g4)">Prepared by the Productization Pod</div>
</div></section><section class="slide"><div class="hdr"><span class="sec"><i></i>Why</span><div class="trk"><span class="on">Why</span><span class="">Lifecycle</span><span class="">Across clients</span><span class="">Model</span><span class="">Scoring</span><span class="">Teams</span><span class="">Create</span><span class="">Operate</span><span class="">Iterate</span><span class="">Next steps</span><span class="">In progress</span></div></div>
<h1 class="t">Productization turns an agent that works in a build into one we can trust, run at margin, and reuse at the next client</h1><div class="body"><div style="display:grid;grid-template-columns:560px 1fr;gap:48px;flex:1">
<div class="wyl">
 <div class="cap" style="color:var(--green)">The problem</div>
 <div class="wyt">Our agents work in builds. But each one is built, run and changed differently, so we can't yet trust them in live delivery, run them at margin, or reuse them.</div>
 <div class="cap" style="color:var(--green);margin-top:40px">What "productized" means</div>
 <div class="wyt" style="font-weight:400;color:#e6e6e6">An agent that meets one agreed standard at every stage of its life, so it can be trusted, runs at margin and is reused at the next client.</div>
 <div class="wyd"><div class="cap" style="color:var(--green)">Any domain</div><span>We start in RCM. Nothing in the standard is RCM-specific: it applies equally to finance, life sciences or any other domain.</span></div>
</div><div class="wy"><div></div><div class="wyh a">A working build today</div><div class="wyh b">A productized agent</div><div class="wyg"><span>01</span>Trusted in live delivery</div><div class="wyk">Accuracy</div><div class="wya"><i>✕</i>Shown on the cases used to build it</div><div class="wyb"><i>✓</i>Proven on real past cases it has never seen, at or above our human operators</div><div class="wyk">When it goes wrong</div><div class="wya"><i>✕</i>Found when someone notices</div><div class="wyb"><i>✓</i>Caught by daily checks and weekly expert review; contained within minutes</div><div class="wyg"><span>02</span>Run at margin</div><div class="wyk">Human workload</div><div class="wya"><i>✕</i>Unknown until it goes live</div><div class="wyb"><i>✓</i>The share of cases handed to a person is capped, so the savings are real</div><div class="wyk">Running it</div><div class="wya"><i>✕</i>Depends on whoever built it</div><div class="wyb"><i>✓</i>Run by a dedicated ops team with owners, runbooks and routine checks</div><div class="wyg"><span>03</span>Reused at the next client</div><div class="wyk">Changing it</div><div class="wya"><i>✕</i>Edited in place</div><div class="wyb"><i>✓</i>Tested, versioned, re-approved and reversible</div><div class="wyk">The next client</div><div class="wya"><i>✕</i>Rebuilt from scratch</div><div class="wyb"><i>✓</i>Starts from a certified core; only local rules, data and tests are rebuilt</div></div></div></div>
<div class="ftr"><span>Agent Productization · Internal draft for discussion · November 2026</span><span class="n"></span></div></section><section class="slide"><div class="hdr"><span class="sec"><i></i>Lifecycle</span><div class="trk"><span class="">Why</span><span class="on">Lifecycle</span><span class="">Across clients</span><span class="">Model</span><span class="">Scoring</span><span class="">Teams</span><span class="">Create</span><span class="">Operate</span><span class="">Iterate</span><span class="">Next steps</span><span class="">In progress</span></div></div>
<h1 class="t">At each client, every agent is created once, operated every day and iterated whenever something changes; each client runs this full cycle on its own</h1><div class="body"><div class="lcrow">
 <div class="st"><div class="stn">Create</div><div class="str">Once per use case</div><div class="std">From an approved idea to an agent proven on real past cases, before it touches live work.</div><div class="cap wh">What happens</div><ol class="stp"><li>Decide it is worth building</li><li>Map the procedure: rules, judgment, human calls</li><li>Build it as skills and tools</li><li>Test on held-back past cases</li><li>Roll out in stages: replay, shadow, small slice, full</li></ol><div class="ste first"><span>Starts</span>A use case is approved</div><div class="ste"><span>Ends</span>Go-live</div></div>
 <div class="ar">→</div>
 <div class="st"><div class="stn">Operate</div><div class="str">Every day</div><div class="std">Live work, every day, measured against the human baseline it replaced.</div><div class="cap wh">What happens</div><ol class="stp"><li>Automated checks run daily</li><li>Experts review a weekly sample</li><li>Human workload and cost tracked against the cap</li><li>Problems contained within minutes</li><li>Monthly health review: keep, pause or retire</li></ol><div class="ste first"><span>Starts</span>Go-live</div><div class="ste"><span>Ends</span>Retirement</div></div>
 <div class="ar">⇄</div>
 <div class="st"><div class="stn">Iterate</div><div class="str">Whenever something changes</div><div class="std">Triggered by a miss, a rule change, a new skill or a model upgrade. Operate keeps running.</div><div class="cap wh">What happens</div><ol class="stp"><li>Every miss becomes a new test case</li><li>Changes go through one queue</li><li>Re-tested against all past cases</li><li>Rolled out one client at a time</li><li>Every version can be rolled back</li></ol><div class="ste first"><span>Starts</span>A trigger</div><div class="ste"><span>Ends</span>The change is live</div></div>
</div>
<div class="cl1w"><div class="cl1l"><div class="cap" style="color:var(--dg)">Runs independently</div><b>The whole cycle runs separately at every client</b></div><div class="cl1"><div class="cl1h"><b>Client 1</b><span>Domain product</span></div><div class="cl1r"><span>Create</span><i>→</i><span>Operate</span><i>⇄</i><span>Iterate</span></div><div class="cl1g">Its own gates, its own test set, its own sign-offs</div></div><div class="cl1"><div class="cl1h"><b>Client 2</b><span>Domain product</span></div><div class="cl1r"><span>Create</span><i>→</i><span>Operate</span><i>⇄</i><span>Iterate</span></div><div class="cl1g">Its own gates, its own test set, its own sign-offs</div></div><div class="cl1"><div class="cl1h"><b>Client 3</b><span>Domain product</span></div><div class="cl1r"><span>Create</span><i>→</i><span>Operate</span><i>⇄</i><span>Iterate</span></div><div class="cl1g">Its own gates, its own test set, its own sign-offs</div></div></div></div>
<div class="ftr"><span>Agent Productization · Internal draft for discussion · November 2026</span><span class="n"></span></div></section><section class="slide"><div class="hdr"><span class="sec"><i></i>Across clients</span><div class="trk"><span class="">Why</span><span class="">Lifecycle</span><span class="on">Across clients</span><span class="">Model</span><span class="">Scoring</span><span class="">Teams</span><span class="">Create</span><span class="">Operate</span><span class="">Iterate</span><span class="">Next steps</span><span class="">In progress</span></div></div>
<h1 class="t">Every client runs the full cycle: an agent starts specific to one client, is promoted to a generic core, and becomes specific again at each next client</h1><div class="body"><div class="acd"><div class="aph" style="left:0;width:520px"><b>1</b>Specific · one client</div><div class="aph g" style="left:640px;width:470px"><b>2</b>Generic · the domain platform</div><div class="aph" style="left:1230px;width:522px"><b>3</b>Specific again · every next client</div><div class="abx" style="left:0;top:58px;width:520px;height:362px"><div class="cap">Client 1</div><div class="abt">Domain product</div><div class="abd">A local use case, built for Client 1's rules, procedures and data. It goes through the full cycle there, with every gate.</div><div class="abg"><span>Intake</span><span>Go-live</span><span>Hand-off</span><span>Monthly health</span><span>Release</span></div><div class="acy"><span>Create</span><i>→</i><span>Operate</span><i>⇄</i><span>Iterate</span></div></div><div class="agt" style="left:520px;top:180px;width:120px"><span>Promotion gate</span></div><div class="abx dk" style="left:640px;top:58px;width:470px;height:362px"><div class="cap" style="color:var(--green)">Agent Foundry</div><div class="abt" style="color:#fff">Domain platform</div><div class="abd" style="color:#d9d9d9">The certified, reusable core. Generic: no single client's rules left in code. It does not run live work on its own.</div><div class="acore"><span>Skill workflows</span><span>Data objects and ontology</span><span>Tool contracts</span><span>Screen templates</span><span>Test harness</span><span>Off-switch wiring</span></div></div><div class="abx" style="left:1230px;top:58px;width:522px;height:172px"><div class="cap">Client 2</div><div class="abt sm2">Domain product</div><div class="abd" style="font-size:15.5px">Starts from the core; rebuilds only its own rules, data and tests</div><div class="acy"><span>Create from the core</span><i>→</i><span>Operate</span><i>⇄</i><span>Iterate</span></div></div><div class="abx" style="left:1230px;top:248px;width:522px;height:172px"><div class="cap">Client 3 and on</div><div class="abt sm2">Domain product</div><div class="abd" style="font-size:15.5px">Same again: its own full cycle, its own gates</div><div class="acy"><span>Create from the core</span><i>→</i><span>Operate</span><i>⇄</i><span>Iterate</span></div></div><svg class="acs" width="1752" height="430"><defs><marker id="ag" markerWidth="10" markerHeight="10" refX="8" refY="5" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#000"/></marker><marker id="agg" markerWidth="10" markerHeight="10" refX="8" refY="5" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#26890D"/></marker></defs>
<path d="M520,239 H636" stroke="#000" stroke-width="3" fill="none" marker-end="url(#ag)"/>
<path d="M1110,118 H1226" stroke="#000" stroke-width="3" fill="none" marker-end="url(#ag)"/>
<path d="M1110,308 H1226" stroke="#000" stroke-width="3" fill="none" marker-end="url(#ag)"/>
<path d="M1230,196 H1114" stroke="#26890D" stroke-width="3" stroke-dasharray="7 5" fill="none" marker-end="url(#agg)"/>
<path d="M1230,386 H1114" stroke="#26890D" stroke-width="3" stroke-dasharray="7 5" fill="none" marker-end="url(#agg)"/>
</svg></div><div class="alg"><span><i class="ls"></i><b>Out to clients:</b> each new client starts its own Create from the core; core updates roll out one client at a time</span><span><i class="ls d"></i><b>Back to the core:</b> a change needed by 2 or more clients moves into the core, through Iterate and a release gate</span></div><div class="acl"><div class="acc okc"><div class="cap">Promotion gate · specific to generic</div><ul><li>Proven live at Client 1 for 30+ days, passing all three lenses</li><li>No client-specific rules left in code; they live in configuration</li><li>Client isolation tested and certified in Agent Foundry (who hardens it: Q1)</li></ul></div><div class="acc okc"><div class="cap">Reused from the core</div><ul><li>Skill workflow skeleton</li><li>Common data objects and base domain ontology</li><li>Standard tool contracts; sensitive-data stripping</li><li>Agent Desk screen templates</li><li>Test harness, tracing schema, off-switch wiring</li></ul></div><div class="acc re"><div class="cap">Always rebuilt at each new client · re-enters Create</div><ul><li>Connectors and data mappings to its systems</li><li>Its own procedures, thresholds and human-review rules</li><li>Its contract and rule specifics, as configuration</li><li>A fresh real-case test set (100–200 cases) and accuracy sign-off</li><li>Operator training, escalation set-up, staged rollout</li></ul></div></div></div>
<div class="ftr"><span>Agent Productization · Internal draft for discussion · November 2026</span><span class="n"></span></div></section><section class="slide"><div class="hdr"><span class="sec"><i></i>Model</span><div class="trk"><span class="">Why</span><span class="">Lifecycle</span><span class="">Across clients</span><span class="on">Model</span><span class="">Scoring</span><span class="">Teams</span><span class="">Create</span><span class="">Operate</span><span class="">Iterate</span><span class="">Next steps</span><span class="">In progress</span></div></div>
<h1 class="t">Inside every stage the agent is judged through the same three lenses: Functional, Technical and Operational</h1><div class="body"><div class="g9" style="grid-template-rows:auto repeat(3,1fr)"><div></div><div class="g9h"><b>Create</b><span>Before go-live</span></div><div class="g9h"><b>Operate</b><span>Every day while live</span></div><div class="g9h"><b>Iterate</b><span>Every time something changes</span></div><div class="g9l F"><b>Functional</b><span>Does it do the job right?</span></div><div class="g9c F"><div class="q">Is it accurate enough on real cases to be trusted with live work?</div></div><div class="g9c F"><div class="q">Is it still accurate as rules and procedures change?</div></div><div class="g9c F"><div class="q">Does each change fix the problem without breaking anything else?</div></div><div class="g9l T"><b>Technical</b><span>Is it built right?</span></div><div class="g9c T"><div class="q">Is it designed, tested and secured well enough to go live?</div></div><div class="g9c T"><div class="q">Is it healthy, traceable and within cost every day?</div></div><div class="g9c T"><div class="q">Is each change versioned, checked to the right depth and reversible?</div></div><div class="g9l O"><b>Operational</b><span>Can we run it right?</span></div><div class="g9c O"><div class="q">Can we run it from day one within the human-review cap?</div></div><div class="g9c O"><div class="q">Is it under control and paying for itself?</div></div><div class="g9c O"><div class="q">Do changes reach live work safely, with people briefed first?</div></div></div><div class="foot2">The same three lenses sit inside every stage, but each asks a different question there. Passing one lens never means passing another. Each cell holds a short list of criteria, walked through stage by stage later in this deck.</div></div>
<div class="ftr"><span>Agent Productization · Internal draft for discussion · November 2026</span><span class="n"></span></div></section><section class="slide"><div class="hdr"><span class="sec"><i></i>Scoring</span><div class="trk"><span class="">Why</span><span class="">Lifecycle</span><span class="">Across clients</span><span class="">Model</span><span class="on">Scoring</span><span class="">Teams</span><span class="">Create</span><span class="">Operate</span><span class="">Iterate</span><span class="">Next steps</span><span class="">In progress</span></div></div>
<h1 class="t">An agent passes a gate only when all three lenses pass on their own; a strong lens never makes up for a weak one</h1><div class="body"><div class="sflow">
 <div class="sbox"><div class="cap">1 · Each criterion</div><div class="sq">Is its threshold met, on the required evidence?</div>
  <div class="opt"><span class="o1">Met</span><em>the evidence meets the threshold</em></div><div class="opt"><span class="o2">Met with condition</span><em>a small gap with an owner and fix date; never for critical criteria</em></div><div class="opt"><span class="o3">Not met</span><em>below threshold, or no evidence</em></div><div class="sex"><span>For example</span>Accuracy on held-back cases: <b>1.8%</b> critical errors against a <b>2%</b> ceiling → <b>Met</b></div><div class="sfoot">Evidence: tests, traces, drills, review samples. Criteria a change doesn't touch are <b>out of scope</b>.</div></div>
 <div class="sar">→</div>
 <div class="sbox"><div class="cap">2 · Each lens</div><div class="sq">Does the lens pass on its own?</div>
  <div class="opt"><span class="o1">Pass</span><em>every critical criterion met, at most two conditions</em></div><div class="opt"><span class="o3">Fail</span><em>any critical criterion not met, or more than two conditions</em></div><div class="sex"><span>For example</span>Operational: four criteria met, but the critical human-review share is above the cap → <b>Fail</b></div><div class="sfoot">No averaging: one weak criterion can't hide behind strong ones. Signed by the lens owner.</div></div>
 <div class="sar">→</div>
 <div class="sbox"><div class="cap">3 · The gate</div><div class="sq">Do all three lenses pass?</div>
  <div class="opt"><span class="o1">Go</span><em>Functional, Technical and Operational all pass</em></div><div class="opt"><span class="o3">No-go</span><em>any one lens fails, however strong the others are</em></div><div class="sex"><span>For example</span>Functional <b>Pass</b> · Technical <b>Pass</b> · Operational <b>Fail</b> → <b>No-go</b></div><div class="sfoot">Certified at each gate; every result is recorded against the agent.</div></div>
</div>
<div class="gl2">
 <div class="cap" style="color:var(--black)">Where the gates sit</div>
 <div class="gbar2"><div class="gseg pre">Before</div><div class="gseg">Create</div><div class="gseg">Operate</div><div class="gseg">Iterate</div><div class="gseg pre">Promotion</div></div>
 <div class="gcols">
  <div class="gc"><i></i><b>Intake</b><span>Is it worth building?</span><em>If not: park or kill</em></div>
  <div class="gc"><i></i><b>Go-live</b><span>Every Create criterion</span><em>If not: back to build</em></div>
  <div class="gc two"><div><i></i><b>Hand-off</b><span>After ~2 weeks live</span><em>If not: hypercare continues</em></div><div><i></i><b>Monthly health</b><span>Every Operate criterion</span><em>Critical miss: automatic pause</em></div></div>
  <div class="gc"><i></i><b>Release</b><span>Every change, checked to its size</span><em>If not: current version stays</em></div>
  <div class="gc"><i></i><b>Promotion</b><span>To Agent Foundry</span><em>If not: stays a domain product</em></div>
 </div>
</div></div>
<div class="ftr"><span>Agent Productization · Internal draft for discussion · November 2026 · proposed method</span><span class="n"></span></div></section><section class="slide"><div class="hdr"><span class="sec"><i></i>Teams</span><div class="trk"><span class="">Why</span><span class="">Lifecycle</span><span class="">Across clients</span><span class="">Model</span><span class="">Scoring</span><span class="on">Teams</span><span class="">Create</span><span class="">Operate</span><span class="">Iterate</span><span class="">Next steps</span><span class="">In progress</span></div></div>
<h1 class="t">Five teams, one job each, across every stage; the team that does the work never signs it off</h1><div class="body"><div class="tmx"><div class="tmx0"><span>Five teams</span><b>One job each</b></div><div class="tmxh"><div class="rv">Decide & accept</div><div class="nm">Client Team</div><div class="ds">Our domain SMEs</div></div><div class="tmxh"><div class="rv">Build</div><div class="nm">FDE Pod</div><div class="ds">Forward-deployed engineers</div></div><div class="tmxh"><div class="rv">Host</div><div class="nm">Platform team</div><div class="ds">Owns our platforms</div></div><div class="tmxh"><div class="rv">Run</div><div class="nm">X-Ops</div><div class="ds">Agent, Data, Knowledge and CS Ops, with our USI RCM Operators</div></div><div class="tmxh"><div class="rv">Certify</div><div class="nm">Productization Pod</div><div class="ds">Owns the standard and the gates</div></div><div class="tmxs"><b>Create</b><span>Before go-live</span></div><div class="tmxc">Approve the use case, map the procedure, label test cases, accept accuracy</div><div class="tmxc">Design and build the agent, its tools, tests and screens</div><div class="tmxc">Provide the platforms, access and tracing</div><div class="tmxc">Set up runbooks, feeds and the off-switch; train Operators</div><div class="tmxc">Own the criteria; run intake; certify go-live</div><div class="tmxs"><b>Operate</b><span>While live</span></div><div class="tmxc">Review a weekly sample of live work; flag rule changes</div><div class="tmxc">Stay on through hypercare; fix technical issues</div><div class="tmxc">Keep it up, traced, alerted and within cost</div><div class="tmxc">Run it daily; handle handed-over cases; contain incidents</div><div class="tmxc">Run the monthly health review; pause or retire</div><div class="tmxs"><b>Iterate</b><span>On every change</span></div><div class="tmxc">Turn misses into tests; re-approve logic changes</div><div class="tmxc">Build and ship changes; propose the release tier</div><div class="tmxc">Run upgrades and migrations; host the shared core</div><div class="tmxc">Own the change queue; brief Operators; roll out</div><div class="tmxc">Confirm release tiers; certify major releases and promotion</div><div class="tmxs so"><b>Signs off</b><span>Never their own work</span></div><div class="tmxo F"><b><i></i>Functional lens</b></div><div class="tmxo N"><b>Nothing</b><span>Submits the evidence; never signs its own work</span></div><div class="tmxo T"><b><i></i>Technical lens</b><span>Proposed</span></div><div class="tmxo O"><b><i></i>Operational lens</b></div><div class="tmxo G"><b>Every gate</b><span>Intake · go-live · hand-off · health · release · promotion</span></div><div class="tmxs wk"><b>Works in</b></div><div class="tmxw"><span>Agent Desk</span><span>Test sets</span></div><div class="tmxw"><span>Agent Foundry</span></div><div class="tmxw"><span>Agent Foundry</span><span>Agent Desk</span><span>RCM OS</span><span>Observability</span></div><div class="tmxw"><span>Agent Desk</span><span>Runtime Ops Dashboard</span></div><div class="tmxw"><span>Agent registry</span></div></div></div>
<div class="ftr"><span>Agent Productization · Internal draft for discussion · November 2026</span><span class="n"></span></div></section><section class="slide"><div class="hdr"><span class="sec"><i></i>Create</span><div class="trk"><span class="">Why</span><span class="">Lifecycle</span><span class="">Across clients</span><span class="">Model</span><span class="">Scoring</span><span class="">Teams</span><span class="on">Create</span><span class="">Operate</span><span class="">Iterate</span><span class="">Next steps</span><span class="">In progress</span></div></div>
<h1 class="t">Create: before go-live, the agent is checked against every criterion below, in all three lenses</h1><div class="body"><div class="cg7"><div class="cl7 F"><div class="nm">Functional</div><div class="q">Is it accurate enough on real cases to be trusted with live work?</div><div class="sg"><span>Signed by</span>Client Team</div></div><div class="cr7" style="grid-template-columns:repeat(5,minmax(0,1fr))"><div class="cc7 F"><div class="h">Procedure mapped</div><div class="tx">Every step mapped to fixed rule, AI judgment, or mandatory human call</div><div class="ev7"><span>Evidence</span>Signed procedure map</div><div class="tg"></div></div><div class="cc7 F"><div class="h">Real-case test set</div><div class="tx">Past cases labeled by the Client Team, incl. edge and out-of-scope cases; a share held back</div><div class="ev7"><span>Evidence</span>Labeled test set; held-back share locked</div><div class="tg"><span class="thr">100–200 per skill</span><span class="thr">20% held back</span></div></div><div class="cc7 F k"><div class="h">Accuracy vs baseline</div><div class="tx">Critical-error rate on held-back cases at or below our human operators</div><div class="ev7"><span>Evidence</span>Held-back test run vs the human error rate</div><div class="tg"><span class="ck">Critical</span><span class="thr">≤2% ceiling</span></div></div><div class="cc7 F k"><div class="h">Declines out-of-scope</div><div class="tx">Out-of-scope cases handed to a person, never guessed</div><div class="ev7"><span>Evidence</span>Test run on out-of-scope cases</div><div class="tg"><span class="ck">Critical</span></div></div><div class="cc7 F"><div class="h">Business acceptance</div><div class="tx">The Client Team accepts outputs and human-review rules</div><div class="ev7"><span>Evidence</span>Signed acceptance record</div><div class="tg"></div></div></div><div class="cl7 T"><div class="nm">Technical</div><div class="q">Is it designed, tested and secured well enough to go live?</div><div class="sg"><span>Signed by</span>Platform team (proposed)</div></div><div class="cr7" style="grid-template-columns:repeat(5,minmax(0,1fr))"><div class="cc7 T"><div class="h">Skill-first design</div><div class="tx">New capability is a skill in an existing domain agent unless agreed otherwise</div><div class="ev7"><span>Evidence</span>Design review record</div><div class="tg"><span class="opn">Open · Q3</span></div></div><div class="cc7 T k"><div class="h">Safe tools</div><div class="tx">Every tool tagged Read, Reversible or Irreversible; write tools can't act twice</div><div class="ev7"><span>Evidence</span>Tool register; duplicate-action test</div><div class="tg"><span class="ck">Critical</span></div></div><div class="cc7 T"><div class="h">Consistent results</div><div class="tx">Same outcome across repeat runs; auto-grader agrees with the Client Team</div><div class="ev7"><span>Evidence</span>Repeat-run report; grader agreement</div><div class="tg"><span class="thr">5 runs</span><span class="thr">≥95% agree</span></div></div><div class="cc7 T k"><div class="h">Data protection</div><div class="tx">Least-privilege access; sensitive data minimized, never logged; clients isolated</div><div class="ev7"><span>Evidence</span>Access review; isolation test</div><div class="tg"><span class="ck">Critical</span></div></div><div class="cc7 T"><div class="h">Cost, speed, versioning</div><div class="tx">Cost-per-case cap, load tested, model pinned, tracing wired, first version locked</div><div class="ev7"><span>Evidence</span>Load test, cost estimate, version record</div><div class="tg"><span class="opn">Open · Q2</span></div></div></div><div class="cl7 O"><div class="nm">Operational</div><div class="q">Can we run it from day one within the human-review cap?</div><div class="sg"><span>Signed by</span>X-Ops</div></div><div class="cr7" style="grid-template-columns:repeat(5,minmax(0,1fr))"><div class="cc7 O k"><div class="h">Human-review cap</div><div class="tx">Projected share handed to Operators at or below the cap set by the business case</div><div class="ev7"><span>Evidence</span>Replay projection vs the business case</div><div class="tg"><span class="ck">Critical</span><span class="thr">≤25–30%</span></div></div><div class="cc7 O"><div class="h">Screens and training</div><div class="tx">Agent Desk screens built; Operators trained before launch</div><div class="ev7"><span>Evidence</span>Screen walkthrough; training records</div><div class="tg"></div></div><div class="cc7 O k"><div class="h">Owners and runbooks</div><div class="tx">Named owners and runbooks for running, data, rules and client requests</div><div class="ev7"><span>Evidence</span>Named owners; published runbooks</div><div class="tg"><span class="ck">Critical</span><span class="opn">Open · Q5</span></div></div><div class="cc7 O k"><div class="h">Tested off-switch</div><div class="tx">Each level works when drilled: disable a tool, send all to Operators, pause, full stop</div><div class="ev7"><span>Evidence</span>Timed drill record</div><div class="tg"><span class="ck">Critical</span><span class="thr">each <15 min</span></div></div><div class="cc7 O"><div class="h">Staged rollout</div><div class="tx">Replay past cases, then shadow Operators, then a small live slice, then full live</div><div class="ev7"><span>Evidence</span>Results from each rollout stage</div><div class="tg"></div></div></div></div><div class="lg7"><span><i class="ck">Critical</i> must be met; can't carry a condition</span><span><i class="thr">≤2%</i> starting default, tuned on one agent</span><span><i class="opn">Open · Q3</i> depends on an open question</span><span class="gt"><b>Go-live gate</b> checks every Create criterion</span></div></div>
<div class="ftr"><span>Agent Productization · Internal draft for discussion · November 2026 · draft; every number is a starting default</span><span class="n"></span></div></section><section class="slide"><div class="hdr"><span class="sec"><i></i>Create</span><div class="trk"><span class="">Why</span><span class="">Lifecycle</span><span class="">Across clients</span><span class="">Model</span><span class="">Scoring</span><span class="">Teams</span><span class="on">Create</span><span class="">Operate</span><span class="">Iterate</span><span class="">Next steps</span><span class="">In progress</span></div></div>
<h1 class="t">Create, scored: the skill fails go-live on one Operational criterion, is fixed, and passes on the second review</h1><div class="body"><div class="exw"><div class="sty"><div class="cap" style="color:var(--black);margin-bottom:6px">What happens · one prior-authorization skill</div><div class="sti"><span class="n7">1</span><div><div class="exm"><span class="lt gx">Intake gate</span><span class="who2">Productization Pod</span></div><div class="stt">Scores the use case on the intake rubric: <b>3.9 → Build</b>.</div></div></div><div class="sti"><span class="n7">2</span><div><div class="exm"><span class="lt F">Functional</span><span class="who2">Client Team</span></div><div class="stt">Maps the procedure and labels 150 past cases; 30 are held back for testing.</div></div></div><div class="sti"><span class="n7">3</span><div><div class="exm"><span class="lt T">Technical</span><span class="who2">FDE Pod</span></div><div class="stt">Builds the skill: fixed rules in code, judgment to the model; tools tagged, tracing wired.</div></div></div><div class="sti bad"><span class="n7">4</span><div><div class="exm"><span class="lt O">Operational</span><span class="who2">X-Ops</span></div><div class="stt">Replays past cases: <b>45%</b> would go to Operators. The cap is <b>25%</b>.</div></div></div><div class="sti bad"><span class="n7">5</span><div><div class="exm"><span class="lt gx">Go-live gate</span><span class="who2">Productization Pod</span></div><div class="stt">First review: Operational fails on a critical criterion → <b>No-go</b>.</div></div></div><div class="sti good"><span class="n7">6</span><div><div class="exm"><span class="lt gx">Fix</span><span class="who2">FDE Pod · Client Team</span></div><div class="stt">Six more rules move into code; the share drops to <b>22%</b>. Second review → <b>Go</b>; staged rollout begins.</div></div></div><div class="why7"><div class="cap" style="color:var(--dg)">How the score rolls up</div><div>Functional and Technical each carry one condition, within the limit of two, so both pass. Operational misses one <b>critical</b> criterion, so the lens fails, and one failed lens makes the gate a <b>No-go</b>, however strong the other two are.</div></div></div><div class="sc7" style="grid-template-columns:minmax(0,1fr) repeat(2,285px)"><div class="sch">Criterion</div><div class="sch c">1st review</div><div class="sch c">2nd review</div><div class="scl F"><i class="lsq F"></i>Functional<span>Signed by Client Team</span></div><div class="scl F v"><span class="vd p">Pass</span></div><div class="scl F v"><span class="vd p">Pass</span></div><div class="scn">Procedure mapped</div><div class="rs"><span class="rk m">Met</span></div><div class="rs"><span class="rk m">Met</span></div><div class="scn">Real-case test set</div><div class="rs"><span class="rk m">Met</span><em>150 cases, 30 held</em></div><div class="rs"><span class="rk m">Met</span></div><div class="scn k">Accuracy vs baseline <b class=ckd>Critical</b></div><div class="rs"><span class="rk m">Met</span><em>1.8% vs 2%</em></div><div class="rs"><span class="rk m">Met</span><em>1.8%</em></div><div class="scn k">Declines out-of-scope <b class=ckd>Critical</b></div><div class="rs"><span class="rk m">Met</span></div><div class="rs"><span class="rk m">Met</span></div><div class="scn">Business acceptance</div><div class="rs"><span class="rk c">Condition</span><em>1 rule awaiting sign-off</em></div><div class="rs"><span class="rk m">Met</span></div><div class="scl T"><i class="lsq T"></i>Technical<span>Signed by Platform team (proposed)</span></div><div class="scl T v"><span class="vd p">Pass</span></div><div class="scl T v"><span class="vd p">Pass</span></div><div class="scn">Skill-first design</div><div class="rs"><span class="rk m">Met</span></div><div class="rs"><span class="rk m">Met</span></div><div class="scn k">Safe tools <b class=ckd>Critical</b></div><div class="rs"><span class="rk m">Met</span></div><div class="rs"><span class="rk m">Met</span></div><div class="scn">Consistent results</div><div class="rs"><span class="rk m">Met</span><em>97% agree</em></div><div class="rs"><span class="rk m">Met</span></div><div class="scn k">Data protection <b class=ckd>Critical</b></div><div class="rs"><span class="rk m">Met</span></div><div class="rs"><span class="rk m">Met</span></div><div class="scn">Cost, speed, versioning</div><div class="rs"><span class="rk c">Condition</span><em>load test at 80% of peak</em></div><div class="rs"><span class="rk m">Met</span></div><div class="scl O"><i class="lsq O"></i>Operational<span>Signed by X-Ops</span></div><div class="scl O v"><span class="vd f">Fail</span></div><div class="scl O v"><span class="vd p">Pass</span></div><div class="scn k">Human-review cap <b class=ckd>Critical</b></div><div class="rs"><span class="rk n">Not met</span><em>45% vs 25% cap</em></div><div class="rs"><span class="rk m">Met</span><em>22%</em></div><div class="scn">Screens and training</div><div class="rs"><span class="rk m">Met</span></div><div class="rs"><span class="rk m">Met</span></div><div class="scn k">Owners and runbooks <b class=ckd>Critical</b></div><div class="rs"><span class="rk m">Met</span></div><div class="rs"><span class="rk m">Met</span></div><div class="scn k">Tested off-switch <b class=ckd>Critical</b></div><div class="rs"><span class="rk m">Met</span><em>slowest level 6 min</em></div><div class="rs"><span class="rk m">Met</span></div><div class="scn">Staged rollout</div><div class="rs"><span class="rk m">Met</span><em>replay, shadow done</em></div><div class="rs"><span class="rk m">Met</span></div><div class="scg">Go-live gate</div><div class="scg v"><span class="vd f">No-go</span><em>Back to build</em></div><div class="scg v"><span class="vd p">Go</span><em>Goes live</em></div></div></div></div>
<div class="ftr"><span>Agent Productization · Internal draft for discussion · November 2026 · illustrative example; numbers are made up to show the method</span><span class="n"></span></div></section><section class="slide"><div class="hdr"><span class="sec"><i></i>Operate</span><div class="trk"><span class="">Why</span><span class="">Lifecycle</span><span class="">Across clients</span><span class="">Model</span><span class="">Scoring</span><span class="">Teams</span><span class="">Create</span><span class="on">Operate</span><span class="">Iterate</span><span class="">Next steps</span><span class="">In progress</span></div></div>
<h1 class="t">Operate: while the agent is live, these criteria are checked daily, weekly and monthly, and on every incident</h1><div class="body"><div class="cg7"><div class="cl7 F"><div class="nm">Functional</div><div class="q">Is it still accurate as rules and procedures change?</div><div class="sg"><span>Signed by</span>Client Team</div></div><div class="cr7" style="grid-template-columns:repeat(4,minmax(0,1fr))"><div class="cc7 F k"><div class="h">Live accuracy<span class="cad">Weekly</span></div><div class="tx">Critical-error rate on the weekly expert sample within the go-live threshold</div><div class="ev7"><span>Evidence</span>Weekly expert sample results</div><div class="tg"><span class="ck">Critical</span><span class="thr">30–50 / week / skill</span></div></div><div class="cc7 F"><div class="h">Resolution rate<span class="cad">Weekly</span></div><div class="tx">Cases resolved without rework against the client's human baseline</div><div class="ev7"><span>Evidence</span>Rework report</div><div class="tg"></div></div><div class="cc7 F"><div class="h">Drift watch<span class="cad">Weekly + event</span></div><div class="tx">Shifts in outcomes, procedures or case mix flagged and reviewed</div><div class="ev7"><span>Evidence</span>Drift alerts and review notes</div><div class="tg"><span class="thr">>10% week on week</span></div></div><div class="cc7 F"><div class="h">Rules and tests current<span class="cad">Weekly + event</span></div><div class="tx">Domain rules updated within the agreed SLA; affected test cases relabeled</div><div class="ev7"><span>Evidence</span>Rule change and relabel log</div><div class="tg"></div></div></div><div class="cl7 T"><div class="nm">Technical</div><div class="q">Is it healthy, traceable and within cost every day?</div><div class="sg"><span>Signed by</span>Platform team (proposed)</div></div><div class="cr7" style="grid-template-columns:repeat(5,minmax(0,1fr))"><div class="cc7 T k"><div class="h">Tracing and audit log<span class="cad">Continuous</span></div><div class="tx">Every step logged in a log the build team can't edit</div><div class="ev7"><span>Evidence</span>Trace sample; log access settings</div><div class="tg"><span class="ck">Critical</span></div></div><div class="cc7 T"><div class="h">Daily automated checks<span class="cad">Daily</span></div><div class="tx">Core test cases re-run daily; failures alert the same day</div><div class="ev7"><span>Evidence</span>Daily check history</div><div class="tg"></div></div><div class="cc7 T"><div class="h">Health and cost alerts<span class="cad">Real time</span></div><div class="tx">Alerts on tool failures, retry loops, latency, cost per case</div><div class="ev7"><span>Evidence</span>Alert history; cost-per-case trend</div><div class="tg"></div></div><div class="cc7 T"><div class="h">Data feeds<span class="cad">Daily + event</span></div><div class="tx">Source-system feeds watched for delays or format changes</div><div class="ev7"><span>Evidence</span>Feed monitor history</div><div class="tg"></div></div><div class="cc7 T"><div class="h">Model end-of-life<span class="cad">Monthly</span></div><div class="tx">Retirement dates tracked months ahead; migrations planned</div><div class="ev7"><span>Evidence</span>Model register with retirement dates</div><div class="tg"></div></div></div><div class="cl7 O"><div class="nm">Operational</div><div class="q">Is it under control and paying for itself?</div><div class="sg"><span>Signed by</span>X-Ops</div></div><div class="cr7" style="grid-template-columns:repeat(5,minmax(0,1fr))"><div class="cc7 O"><div class="h">Hypercare and hand-off<span class="cad">Once</span></div><div class="tx">FDE Pod on hand until the hand-off gate passes</div><div class="ev7"><span>Evidence</span>Hand-off gate record</div><div class="tg"><span class="thr">~2 weeks</span></div></div><div class="cc7 O k"><div class="h">Human workload<span class="cad">Daily</span></div><div class="tx">Share sent to Operators, queue age and review time within the cap</div><div class="ev7"><span>Evidence</span>Workload report vs the cap</div><div class="tg"><span class="ck">Critical</span></div></div><div class="cc7 O"><div class="h">Real human checks<span class="cad">Weekly</span></div><div class="tx">Review speed, override rates and seeded test cases show genuine review</div><div class="ev7"><span>Evidence</span>Review-quality report, incl. seeded cases</div><div class="tg"></div></div><div class="cc7 O k"><div class="h">Containment<span class="cad">Event</span></div><div class="tx">Incidents contained fast; off-switch re-drilled quarterly; incidents reviewed</div><div class="ev7"><span>Evidence</span>Incident log with times; drill record</div><div class="tg"><span class="ck">Critical</span><span class="thr"><15 min</span></div></div><div class="cc7 O"><div class="h">Margin, pause, retire<span class="cad">Monthly</span></div><div class="tx">Hours saved vs run cost; agreed triggers pause or retire it</div><div class="ev7"><span>Evidence</span>Monthly margin report</div><div class="tg"></div></div></div></div><div class="lg7"><span><i class="ck">Critical</i> must be met; can't carry a condition</span><span><i class="thr">≤2%</i> starting default, tuned on one agent</span><span><i class="opn">Open · Q3</i> depends on an open question</span><span class="gt"><b>Hand-off</b> after ~2 weeks · <b>monthly health</b> checks every Operate criterion</span></div></div>
<div class="ftr"><span>Agent Productization · Internal draft for discussion · November 2026 · draft; every number is a starting default</span><span class="n"></span></div></section><section class="slide"><div class="hdr"><span class="sec"><i></i>Operate</span><div class="trk"><span class="">Why</span><span class="">Lifecycle</span><span class="">Across clients</span><span class="">Model</span><span class="">Scoring</span><span class="">Teams</span><span class="">Create</span><span class="on">Operate</span><span class="">Iterate</span><span class="">Next steps</span><span class="">In progress</span></div></div>
<h1 class="t">Operate, scored: month one passes; in month two a payer rule change fails Functional, and only that payer is paused</h1><div class="body"><div class="exw"><div class="sty"><div class="cap" style="color:var(--black);margin-bottom:6px">What happens · one prior-authorization skill</div><div class="sti"><span class="n7">1</span><div><div class="exm"><span class="lt gx">Hand-off gate</span><span class="who2">FDE Pod</span></div><div class="stt">Two clean weeks of hypercare; the hand-off gate passes and X-Ops takes over.</div></div></div><div class="sti"><span class="n7">2</span><div><div class="exm"><span class="lt O">Operational</span><span class="who2">X-Ops</span></div><div class="stt">Runs it daily: <b>22%</b> of cases go to Operators, inside the 25% cap.</div></div></div><div class="sti good"><span class="n7">3</span><div><div class="exm"><span class="lt gx">Monthly health</span><span class="who2">Productization Pod</span></div><div class="stt">Month 1: all three lenses pass → <b>keep running</b>.</div></div></div><div class="sti bad"><span class="n7">4</span><div><div class="exm"><span class="lt F">Functional</span><span class="who2">Client Team</span></div><div class="stt">Week 6: a payer changes a rule. The weekly sample shows <b>4.1%</b> critical errors on that payer, against 2%.</div></div></div><div class="sti"><span class="n7">5</span><div><div class="exm"><span class="lt T">Technical</span><span class="who2">Platform team</span></div><div class="stt">Step-by-step traces show the agent applied the outdated rule; nothing else is wrong.</div></div></div><div class="sti bad"><span class="n7">6</span><div><div class="exm"><span class="lt O">Operational</span><span class="who2">X-Ops</span></div><div class="stt">Sends that payer's cases to Operators in <b>9 minutes</b> and opens a change. Month 2 → <b>paused for that payer</b>.</div></div></div><div class="why7"><div class="cap" style="color:var(--dg)">How the score rolls up</div><div>In month 2 only one Functional criterion fails, but it is <b>critical</b>, so the lens fails and the gate is a <b>No-go</b>. The miss is confined to one payer, so the pause is too: everything else keeps running.</div></div></div><div class="sc7" style="grid-template-columns:minmax(0,1fr) repeat(2,285px)"><div class="sch">Criterion</div><div class="sch c">Month 1</div><div class="sch c">Month 2</div><div class="scl F"><i class="lsq F"></i>Functional<span>Signed by Client Team</span></div><div class="scl F v"><span class="vd p">Pass</span></div><div class="scl F v"><span class="vd f">Fail</span></div><div class="scn k">Live accuracy <b class=ckd>Critical</b></div><div class="rs"><span class="rk m">Met</span><em>1.6%</em></div><div class="rs"><span class="rk n">Not met</span><em>4.1% on one payer</em></div><div class="scn">Resolution rate</div><div class="rs"><span class="rk m">Met</span></div><div class="rs"><span class="rk m">Met</span></div><div class="scn">Drift watch</div><div class="rs"><span class="rk m">Met</span></div><div class="rs"><span class="rk m">Met</span><em>flagged in week 6</em></div><div class="scn">Rules and tests current</div><div class="rs"><span class="rk m">Met</span></div><div class="rs"><span class="rk c">Condition</span><em>payer rule update due</em></div><div class="scl T"><i class="lsq T"></i>Technical<span>Signed by Platform team (proposed)</span></div><div class="scl T v"><span class="vd p">Pass</span></div><div class="scl T v"><span class="vd p">Pass</span></div><div class="scn k">Tracing and audit log <b class=ckd>Critical</b></div><div class="rs"><span class="rk m">Met</span></div><div class="rs"><span class="rk m">Met</span><em>pinpointed the rule</em></div><div class="scn">Daily automated checks</div><div class="rs"><span class="rk m">Met</span></div><div class="rs"><span class="rk m">Met</span></div><div class="scn">Health and cost alerts</div><div class="rs"><span class="rk m">Met</span></div><div class="rs"><span class="rk m">Met</span></div><div class="scn">Data feeds</div><div class="rs"><span class="rk m">Met</span></div><div class="rs"><span class="rk m">Met</span></div><div class="scn">Model end-of-life</div><div class="rs"><span class="rk m">Met</span></div><div class="rs"><span class="rk m">Met</span></div><div class="scl O"><i class="lsq O"></i>Operational<span>Signed by X-Ops</span></div><div class="scl O v"><span class="vd p">Pass</span></div><div class="scl O v"><span class="vd p">Pass</span></div><div class="scn">Hypercare and hand-off</div><div class="rs"><span class="rk m">Met</span><em>after 2 weeks</em></div><div class="rs"><span class="rk m">Met</span></div><div class="scn k">Human workload <b class=ckd>Critical</b></div><div class="rs"><span class="rk m">Met</span><em>22%</em></div><div class="rs"><span class="rk m">Met</span><em>24%</em></div><div class="scn">Real human checks</div><div class="rs"><span class="rk m">Met</span></div><div class="rs"><span class="rk m">Met</span></div><div class="scn k">Containment <b class=ckd>Critical</b></div><div class="rs"><span class="rk m">Met</span></div><div class="rs"><span class="rk m">Met</span><em>contained in 9 min</em></div><div class="scn">Margin, pause, retire</div><div class="rs"><span class="rk m">Met</span></div><div class="rs"><span class="rk m">Met</span></div><div class="scg">Monthly health</div><div class="scg v"><span class="vd p">Go</span><em>Keep running</em></div><div class="scg v"><span class="vd f">No-go</span><em>Paused for that payer only</em></div></div></div></div>
<div class="ftr"><span>Agent Productization · Internal draft for discussion · November 2026 · illustrative example; numbers are made up to show the method</span><span class="n"></span></div></section><section class="slide"><div class="hdr"><span class="sec"><i></i>Iterate</span><div class="trk"><span class="">Why</span><span class="">Lifecycle</span><span class="">Across clients</span><span class="">Model</span><span class="">Scoring</span><span class="">Teams</span><span class="">Create</span><span class="">Operate</span><span class="on">Iterate</span><span class="">Next steps</span><span class="">In progress</span></div></div>
<h1 class="t">Iterate: every change is checked against these criteria, to the depth its release tier sets, before it reaches live work</h1><div class="body"><div class="cg7"><div class="cl7 F"><div class="nm">Functional</div><div class="q">Does each change fix the problem without breaking anything else?</div><div class="sg"><span>Signed by</span>Client Team</div></div><div class="cr7" style="grid-template-columns:repeat(3,minmax(0,1fr))"><div class="cc7 F k"><div class="h">Every miss becomes a test</div><div class="tx">Each live miss added to the test set before the fix ships</div><div class="ev7"><span>Evidence</span>Test set change linked to each miss</div><div class="tg"><span class="ck">Critical</span></div></div><div class="cc7 F k"><div class="h">No regressions</div><div class="tx">Accuracy on held-back cases no worse than before the change</div><div class="ev7"><span>Evidence</span>Before-and-after test run</div><div class="tg"><span class="ck">Critical</span></div></div><div class="cc7 F"><div class="h">Logic re-approved</div><div class="tx">The Client Team re-approves any logic change; no silent prompt tweaks</div><div class="ev7"><span>Evidence</span>Signed re-approval</div><div class="tg"></div></div></div><div class="cl7 T"><div class="nm">Technical</div><div class="q">Is each change versioned, checked to the right depth and reversible?</div><div class="sg"><span>Signed by</span>Platform team (proposed)</div></div><div class="cr7" style="grid-template-columns:repeat(4,minmax(0,1fr))"><div class="cc7 T"><div class="h">Tier set independently</div><div class="tx">FDE Pod proposes the tier (content, patch, minor, major); the Pod confirms</div><div class="ev7"><span>Evidence</span>Release ticket: proposed and confirmed tier</div><div class="tg"></div></div><div class="cc7 T k"><div class="h">Versioned and reversible</div><div class="tx">Prompt, model, tools and rules ship as one version; rollback tested</div><div class="ev7"><span>Evidence</span>Version record; rollback test</div><div class="tg"><span class="ck">Critical</span></div></div><div class="cc7 T"><div class="h">Safe migrations</div><div class="tx">Model or platform upgrades run in replay and shadow first; prior version kept warm</div><div class="ev7"><span>Evidence</span>Replay and shadow results</div><div class="tg"></div></div><div class="cc7 T"><div class="h">Shared-core checks</div><div class="tx">Changes to a shared core re-verify client isolation and tool contracts</div><div class="ev7"><span>Evidence</span>Isolation re-test</div><div class="tg"></div></div></div><div class="cl7 O"><div class="nm">Operational</div><div class="q">Do changes reach live work safely, with people briefed first?</div><div class="sg"><span>Signed by</span>X-Ops</div></div><div class="cr7" style="grid-template-columns:repeat(4,minmax(0,1fr))"><div class="cc7 O"><div class="h">One change queue</div><div class="tx">Drift alerts, client requests, rule edits and upgrades all enter one queue</div><div class="ev7"><span>Evidence</span>Queue history</div><div class="tg"></div></div><div class="cc7 O"><div class="h">People briefed first</div><div class="tx">Operators, client and runbooks updated before behavior changes</div><div class="ev7"><span>Evidence</span>Briefing record; updated runbook</div><div class="tg"></div></div><div class="cc7 O"><div class="h">One client at a time</div><div class="tx">Shared changes never pushed to every client at once</div><div class="ev7"><span>Evidence</span>Rollout log by client</div><div class="tg"></div></div><div class="cc7 O"><div class="h">Urgent-fix path</div><div class="tx">Security or regulatory fixes ship first; tests follow within 2 working days</div><div class="ev7"><span>Evidence</span>Urgent-fix log</div><div class="tg"></div></div></div></div><div class="lg7"><span><i class="ck">Critical</i> must be met; can't carry a condition</span><span><i class="thr">≤2%</i> starting default, tuned on one agent</span><span><i class="opn">Open · Q3</i> depends on an open question</span><span class="gt"><b>Release gate</b> on every change · <b>promotion</b> to Agent Foundry</span></div></div>
<div class="ftr"><span>Agent Productization · Internal draft for discussion · November 2026 · draft; every number is a starting default</span><span class="n"></span></div></section><section class="slide"><div class="hdr"><span class="sec"><i></i>Iterate</span><div class="trk"><span class="">Why</span><span class="">Lifecycle</span><span class="">Across clients</span><span class="">Model</span><span class="">Scoring</span><span class="">Teams</span><span class="">Create</span><span class="">Operate</span><span class="on">Iterate</span><span class="">Next steps</span><span class="">In progress</span></div></div>
<h1 class="t">Iterate, scored: the first fix breaks another payer and is stopped at the release gate; the second ships safely</h1><div class="body"><div class="exw"><div class="sty"><div class="cap" style="color:var(--black);margin-bottom:6px">What happens · one prior-authorization skill</div><div class="sti"><span class="n7">1</span><div><div class="exm"><span class="lt O">Operational</span><span class="who2">X-Ops</span></div><div class="stt">The paused payer becomes one ticket in the change queue.</div></div></div><div class="sti"><span class="n7">2</span><div><div class="exm"><span class="lt F">Functional</span><span class="who2">Client Team</span></div><div class="stt">Adds the <b>23</b> missed cases as permanent tests and re-approves the updated rule.</div></div></div><div class="sti"><span class="n7">3</span><div><div class="exm"><span class="lt T">Technical</span><span class="who2">FDE Pod</span></div><div class="stt">Updates the rule and proposes a <b>patch</b>; the Pod confirms the tier.</div></div></div><div class="sti bad"><span class="n7">4</span><div><div class="exm"><span class="lt gx">Release gate</span><span class="who2">Productization Pod</span></div><div class="stt">Release 1 breaks <b>3</b> held-back cases on another payer → <b>No-go</b>; the current version stays.</div></div></div><div class="sti good"><span class="n7">5</span><div><div class="exm"><span class="lt gx">Fix</span><span class="who2">FDE Pod</span></div><div class="stt">Fixes the clash. Release 2: no regressions, rollback tested → <b>Go</b>.</div></div></div><div class="sti"><span class="n7">6</span><div><div class="exm"><span class="lt O">Operational</span><span class="who2">X-Ops</span></div><div class="stt">Briefs Operators, updates the runbook, rolls out and lifts the pause.</div></div></div><div class="why7" style="margin-top:auto"><div class="cap" style="color:var(--dg)">How the score rolls up</div><div>A patch is checked only on what it touches; the rest is <b>out of scope</b>. Release 1 misses a critical criterion, so it never reaches live work.</div></div><div class="pro7" style="margin-top:14px"><div class="cap" style="color:var(--green)">Then · promotion</div><div>After 30 more days passing all three lenses, with client-specific rules moved into configuration, the skill can be promoted to <b>Agent Foundry</b>.</div></div></div><div class="sc7" style="grid-template-columns:minmax(0,1fr) repeat(2,285px)"><div class="sch">Criterion</div><div class="sch c">Release 1</div><div class="sch c">Release 2</div><div class="scl F"><i class="lsq F"></i>Functional<span>Signed by Client Team</span></div><div class="scl F v"><span class="vd f">Fail</span></div><div class="scl F v"><span class="vd p">Pass</span></div><div class="scn k">Every miss becomes a test <b class=ckd>Critical</b></div><div class="rs"><span class="rk m">Met</span><em>23 cases added</em></div><div class="rs"><span class="rk m">Met</span></div><div class="scn k">No regressions <b class=ckd>Critical</b></div><div class="rs"><span class="rk n">Not met</span><em>3 cases, another payer</em></div><div class="rs"><span class="rk m">Met</span></div><div class="scn">Logic re-approved</div><div class="rs"><span class="rk m">Met</span></div><div class="rs"><span class="rk m">Met</span></div><div class="scl T"><i class="lsq T"></i>Technical<span>Signed by Platform team (proposed)</span></div><div class="scl T v"><span class="vd p">Pass</span></div><div class="scl T v"><span class="vd p">Pass</span></div><div class="scn">Tier set independently</div><div class="rs"><span class="rk m">Met</span><em>patch</em></div><div class="rs"><span class="rk m">Met</span><em>patch</em></div><div class="scn k">Versioned and reversible <b class=ckd>Critical</b></div><div class="rs"><span class="rk m">Met</span></div><div class="rs"><span class="rk m">Met</span><em>rollback tested</em></div><div class="scn">Safe migrations</div><div class="rs"><span class="rk x">Out of scope</span><em>no model change</em></div><div class="rs"><span class="rk x">Out of scope</span></div><div class="scn">Shared-core checks</div><div class="rs"><span class="rk x">Out of scope</span><em>not on Foundry yet</em></div><div class="rs"><span class="rk x">Out of scope</span></div><div class="scl O"><i class="lsq O"></i>Operational<span>Signed by X-Ops</span></div><div class="scl O v"><span class="vd p">Pass</span></div><div class="scl O v"><span class="vd p">Pass</span></div><div class="scn">One change queue</div><div class="rs"><span class="rk m">Met</span></div><div class="rs"><span class="rk m">Met</span></div><div class="scn">People briefed first</div><div class="rs"><span class="rk m">Met</span></div><div class="rs"><span class="rk m">Met</span></div><div class="scn">One client at a time</div><div class="rs"><span class="rk m">Met</span><em>one client</em></div><div class="rs"><span class="rk m">Met</span></div><div class="scn">Urgent-fix path</div><div class="rs"><span class="rk x">Out of scope</span><em>not urgent</em></div><div class="rs"><span class="rk x">Out of scope</span></div><div class="scg">Release gate</div><div class="scg v"><span class="vd f">No-go</span><em>Current version stays</em></div><div class="scg v"><span class="vd p">Go</span><em>Ships; pause lifted</em></div></div></div></div>
<div class="ftr"><span>Agent Productization · Internal draft for discussion · November 2026 · illustrative example; numbers are made up to show the method</span><span class="n"></span></div></section><section class="slide"><div class="hdr"><span class="sec"><i></i>Next steps</span><div class="trk"><span class="">Why</span><span class="">Lifecycle</span><span class="">Across clients</span><span class="">Model</span><span class="">Scoring</span><span class="">Teams</span><span class="">Create</span><span class="">Operate</span><span class="">Iterate</span><span class="on">Next steps</span><span class="">In progress</span></div></div>
<h1 class="t">Next: settle six open questions, then deepen the criteria, perfect the scoring, make it efficient, refine Jira and pick the first agent</h1><div class="body"><div style="display:grid;grid-template-columns:1.45fr 1fr;gap:56px;flex:1"><div style="display:flex;flex-direction:column"><div class="cap" style="margin-bottom:12px">Six open questions</div><div class="oq2"><div class="oqh"></div><div class="oqh">Open question</div><div class="oqh">Starting position</div><div class="oqn">Q1</div><div><span><b>Pod scope:</b> Criteria and gates only, or also hands-on hardening of the reusable core?</span></div><div class="oqp">Criteria and gates only</div><div class="oqn">Q2</div><div><span><b>MEC scope:</b> Which skills, tools or releases need their own MEC?</span></div><div class="oqp">Platform team proposes</div><div class="oqn">Q3</div><div><span><b>Unit of certification:</b> Certify at skill level or domain-agent level?</span></div><div class="oqp">Skill level</div><div class="oqn">Q4</div><div><span><b>Agent Foundry vs RCM OS:</b> Where does the reusable core end and client configuration begin?</span></div><div class="oqp">Platform team proposes</div><div class="oqn">Q5</div><div><span><b>X-Ops leads and tooling:</b> Named leads for each ops team; Jira or ServiceNow for client requests?</span></div><div class="oqp">Name leads now</div><div class="oqn">Q6</div><div><span><b>Exceptions and live agents:</b> Who can override a failed gate, and when are existing agents brought up to standard?</span></div><div class="oqp">The approver decides</div></div></div><div style="display:flex;flex-direction:column"><div class="cap" style="margin-bottom:12px">Next steps</div><div class="ns2"><div class="nsi"><span>1</span><div><div class="cap">Step 1</div><b>Deepen the criteria</b><div class="sm">Define the Functional, Technical and Operational criteria in more depth across Create, Operate and Iterate, grounded in existing research and firm-level guidance.</div></div></div><div class="nsi"><span>2</span><div><div class="cap">Step 2</div><b>Perfect the scoring</b><div class="sm">Test and tune the scoring method: thresholds, conditions, critical criteria and the rules for each gate, including intake.</div><div class="nsw">Intake rubric draft on the next pages →</div></div></div><div class="nsi"><span>3</span><div><div class="cap">Step 3</div><b>Make it efficient</b><div class="sm">Find what can be automated, combined or simplified so the standard adds rigor without slowing delivery.</div></div></div><div class="nsi"><span>4</span><div><div class="cap">Step 4</div><b>Refine Jira, then pick the first agent</b><div class="sm">Iterate on the Jira design, then choose the agent we run through the standard first.</div><div class="nsw">Jira draft on the next pages →</div></div></div></div></div></div></div>
<div class="ftr"><span>Agent Productization · Internal draft for discussion · November 2026</span><span class="n"></span></div></section><section class="slide"><div class="hdr"><span class="sec"><i></i>In progress · Intake rubric<em class="wip">Work in progress</em></span><div class="trk"><span class="">Why</span><span class="">Lifecycle</span><span class="">Across clients</span><span class="">Model</span><span class="">Scoring</span><span class="">Teams</span><span class="">Create</span><span class="">Operate</span><span class="">Iterate</span><span class="">Next steps</span><span class="on">In progress</span></div></div>
<h1 class="t">Intake rubric: how we are thinking about scoring a proposed use case on four weighted pillars, then routing it to Build, Park or Kill</h1><div class="body"><div style="display:grid;grid-template-columns:1.4fr 1fr;gap:56px;flex:1"><div><div class="cap" style="margin-bottom:10px">Four pillars, each scored 1–5</div><div class="tb" style="grid-template-columns:110px 250px 1fr"><div style="font-size:34px;font-weight:700;padding:34px 14px">35%</div><div class="k" style="font-size:21px;padding:38px 14px">Margin and volume</div><div style="font-size:20px;padding:38px 14px;line-height:1.45">Case volume × hours saved, net of human-review and run cost; reuse at other clients</div><div style="font-size:34px;font-weight:700;padding:34px 14px">25%</div><div class="k" style="font-size:21px;padding:38px 14px">Procedure maturity</div><div style="font-size:20px;padding:38px 14px;line-height:1.45">Documented procedure, clean rules-vs-judgment split, rule stability, Client Team time</div><div style="font-size:34px;font-weight:700;padding:34px 14px">25%</div><div class="k" style="font-size:21px;padding:38px 14px">Data and knowledge</div><div style="font-size:20px;padding:38px 14px;line-height:1.45">Reliable feeds, structured domain rules, 100–200 past cases available</div><div style="font-size:34px;font-weight:700;padding:34px 14px">15%</div><div class="k" style="font-size:21px;padding:38px 14px">Action risk</div><div style="font-size:20px;padding:38px 14px;line-height:1.45">Reversibility of actions, expected human-review share (5 = lowest risk)</div></div></div><div><div class="cap">Cutoffs</div><div class="tb" style="grid-template-columns:170px 1fr;margin-top:10px"><div class="k" style="font-size:20px;padding:18px 14px">3.8 and above</div><div style="font-size:20px;padding:18px 14px">Build, unless a red line is crossed</div><div class="k" style="font-size:20px;padding:18px 14px">2.8 to 3.79</div><div style="font-size:20px;padding:18px 14px">Park: fix the procedure or data, re-score</div><div class="k" style="font-size:20px;padding:18px 14px">Below 2.8</div><div style="font-size:20px;padding:18px 14px">Kill</div></div><div class="iex"><div class="cap" style="color:var(--black)">Worked example</div><div class="itb"><div class="h">Pillar</div><div class="h r">Score</div><div class="h r">Weight</div><div class="h r">Points</div><div>Margin and volume</div><div class="r">4</div><div class="r">35%</div><div class="r k">1.40</div><div>Procedure maturity</div><div class="r">4</div><div class="r">25%</div><div class="r k">1.00</div><div>Data and knowledge</div><div class="r">3</div><div class="r">25%</div><div class="r k">0.75</div><div>Action risk</div><div class="r">3</div><div class="r">15%</div><div class="r k">0.45</div><div class="t">Weighted score</div><div class="t"></div><div class="t"></div><div class="r t">3.60</div></div><div class="ires"><span>Park</span>Between 2.8 and 3.79: fix the procedure or data, then re-score.</div></div><div class="sm" style="margin-top:16px;font-size:17px">Red lines (for example, an irreversible action with no human check) are written when the criteria are defined.</div></div></div></div>
<div class="ftr"><span>Agent Productization · Internal draft for discussion · November 2026 · work in progress; refined in next step 2; every number is a starting default</span><span class="n"></span></div></section><section class="slide"><div class="hdr"><span class="sec"><i></i>In progress · Jira design 1 of 2<em class="wip">Work in progress</em></span><div class="trk"><span class="">Why</span><span class="">Lifecycle</span><span class="">Across clients</span><span class="">Model</span><span class="">Scoring</span><span class="">Teams</span><span class="">Create</span><span class="">Operate</span><span class="">Iterate</span><span class="">Next steps</span><span class="on">In progress</span></div></div>
<h1 class="t">Jira design: how we are thinking about three connected projects for one-time builds, recurring routines and triggered releases, without board sprawl or double-logged hours</h1><div class="body"><div class="jp3"><div class="jpc"><div class="jph"><span class="jn">1</span><div><div class="cap" style="color:var(--green)">Run by Productization Pod</div><b>Agent Portfolio</b><em>1 global project · Governance spine</em></div></div><div class="jpr"><span>Structure</span><div>Domain agent › Skill › Client deployment</div></div><div class="jpr"><span>Holds</span><div>Intake tickets · go-live gate tickets · release tickets (REL) · promotions to Agent Foundry</div></div><div class="jpr"><span>Rule</span><div>A gate ticket blocks <b>Live</b> until the three lens signers and the Pod have signed</div></div><div class="jpr"><span>Linked from</span><div>Track B events in the X-Ops Queue, which spawn REL tickets here</div></div><div class="jpr"><span>Views</span><div>Portfolio view · Pod gate queue · Release calendar</div></div><div class="jhr no">No hours logged here</div></div><div class="jpc"><div class="jph"><span class="jn">2</span><div><div class="cap" style="color:var(--green)">Run by FDE Pod</div><b>Client Delivery</b><em>1 project per client · Where the work and hours sit</em></div></div><div class="jpr"><span>Holds</span><div>All Create build tasks</div></div><div class="jpr"><span>Also</span><div>Adaptations for the next client, and billable Iterate work on REL tickets</div></div><div class="jpr"><span>Rule</span><div>Tied 1:1 to the client's billing code</div></div><div class="jpr"><span>Linked to</span><div>Each build task to its gate ticket; each piece of change work to its REL ticket</div></div><div class="jpr"><span>Views</span><div>Per-client build board</div></div><div class="jhr yes">Every delivery hour logged once, here</div></div><div class="jpc"><div class="jph"><span class="jn">3</span><div><div class="cap" style="color:var(--green)">Run by X-Ops</div><b>X-Ops Queue</b><em>1 shared project, all agents and clients · Routines and live events</em></div></div><div class="jpr"><span>Track A · scheduled</span><div>Auto-created routines: daily checks and human workload; weekly expert sample, review-quality audit and rule refresh; monthly margin and model end-of-life review</div></div><div class="jpr"><span>Track B · events</span><div>Incidents and off-switch use, drift alerts, client requests</div></div><div class="jpr"><span>Rule</span><div>When a change is needed, a Track B ticket spawns a linked <b>REL</b> ticket in Agent Portfolio</div></div><div class="jpr"><span>Views</span><div>X-Ops command board</div></div><div class="jhr mid">Linked to Agent Portfolio through REL tickets</div></div></div></div>
<div class="ftr"><span>Agent Productization · Internal draft for discussion · November 2026 · work in progress; refined in next step 4</span><span class="n"></span></div></section><section class="slide"><div class="hdr"><span class="sec"><i></i>In progress · Jira design 2 of 2<em class="wip">Work in progress</em></span><div class="trk"><span class="">Why</span><span class="">Lifecycle</span><span class="">Across clients</span><span class="">Model</span><span class="">Scoring</span><span class="">Teams</span><span class="">Create</span><span class="">Operate</span><span class="">Iterate</span><span class="">Next steps</span><span class="on">In progress</span></div></div>
<h1 class="t">Jira design: tickets link across the projects; a live event spawns a release ticket, every hour is logged once, and boards are only filtered views</h1><div class="body"><div class="cap" style="color:var(--black);margin-bottom:10px">How one agent's tickets link across the three projects</div><div class="sw"><div class="swh" style="left:230px;width:510px">Create</div><div class="swh" style="left:744px;width:476px">Operate</div><div class="swh" style="left:1224px;width:528px">Iterate</div><div class="swl" style="top:44px;height:170px"><b>Agent Portfolio</b><span>Productization Pod</span></div><div class="swb" style="top:44px;height:170px"></div><div class="swl" style="top:214px;height:170px"><b>Client Delivery</b><span>FDE Pod</span></div><div class="swb" style="top:214px;height:170px"></div><div class="swl" style="top:384px;height:170px"><b>X-Ops Queue</b><span>X-Ops</span></div><div class="swb" style="top:384px;height:170px"></div><div class="swt" style="left:250px;top:81px;width:210px;height:96px"><b>Intake</b><span>Build, Park or Kill</span></div><div class="swt g" style="left:520px;top:81px;width:220px;height:96px"><b>Go-live gate</b><span>Blocks Live until signed</span></div><div class="swt g" style="left:1240px;top:81px;width:220px;height:96px"><b>REL ticket</b><span>Tier proposed + confirmed</span></div><div class="swt g" style="left:1515px;top:81px;width:220px;height:96px"><b>Promotion</b><span>To Agent Foundry</span></div><div class="swt" style="left:370px;top:251px;width:220px;height:96px"><b>Build tasks</b><span>Hours logged here</span></div><div class="swt" style="left:1240px;top:251px;width:220px;height:96px"><b>Change work</b><span>Hours logged here</span></div><div class="swt" style="left:770px;top:421px;width:210px;height:96px"><b>Track A routines</b><span>Daily · weekly · monthly</span></div><div class="swt" style="left:1000px;top:421px;width:210px;height:96px"><b>Track B event</b><span>Incident · drift · request</span></div><svg class="swa" width="1752" height="560"><defs><marker id="ah" markerWidth="10" markerHeight="10" refX="8" refY="5" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#000"/></marker></defs><path d="M355,177 V299 H366" fill="none" stroke="#000" stroke-width="2" marker-end="url(#ah)"/><path d="M590,299 H630 V181" fill="none" stroke="#000" stroke-width="2" marker-end="url(#ah)"/><path d="M740,129 H875 V417" fill="none" stroke="#000" stroke-width="2" marker-end="url(#ah)"/><text x="865" y="275" text-anchor="end" font-size="15" font-weight="700" fill="#26890D" font-family="Open Sans">Live: routines start</text><path d="M1105,421 V129 H1236" fill="none" stroke="#000" stroke-width="2" marker-end="url(#ah)"/><text x="1095" y="275" text-anchor="end" font-size="15" font-weight="700" fill="#26890D" font-family="Open Sans">Spawns linked REL</text><path d="M1350,177 V247" fill="none" stroke="#000" stroke-width="2" marker-end="url(#ah)"/><path d="M1460,129 H1511" fill="none" stroke="#000" stroke-width="2" marker-end="url(#ah)"/></svg></div>
<div class="jb3">
 <div class="jbx"><div class="cap" style="color:var(--green)">Every ticket carries</div><div class="chips"><span>Domain agent</span><span>Skill</span><span>Client</span><span>Stage</span><span>Lens</span><span>Version / release tier</span><span>Sensitive data: must be No</span></div></div>
 <div class="jbx"><div class="cap" style="color:var(--green)">Boards are filtered views</div><div class="chips"><span>Portfolio view</span><span>Pod gate queue</span><span>Per-client build board</span><span>X-Ops command board</span><span>Release calendar</span></div><div class="jno">Never one board per agent</div></div>
 <div class="jbx dk"><div class="cap" style="color:var(--green)">Never stored in Jira</div><div class="jnv">Sensitive data (e.g. PHI), case data, raw traces, test sets. Link securely to Agent Foundry and Observability instead.</div><div class="jop">Open (Q5): Jira or ServiceNow for client requests that carry SLAs or billing</div></div>
</div></div>
<div class="ftr"><span>Agent Productization · Internal draft for discussion · November 2026 · work in progress; refined in next step 4</span><span class="n"></span></div></section><section class="slide"><div class="hdr"><span class="sec"><i></i>Reference · Glossary</span><div class="trk"><span class="">Why</span><span class="">Lifecycle</span><span class="">Across clients</span><span class="">Model</span><span class="">Scoring</span><span class="">Teams</span><span class="">Create</span><span class="">Operate</span><span class="">Iterate</span><span class="">Next steps</span><span class="">In progress</span></div></div>
<h1 class="t">Glossary: the terms used in this deck</h1><div class="body"><div style="display:grid;grid-template-columns:1fr 1fr;gap:48px"><div class="tb" style="grid-template-columns:240px 1fr"><div class="k" style="font-size:18px;padding:13px 14px">Stage</div><div style="font-size:18px;padding:13px 14px">Create, Operate or Iterate</div><div class="k" style="font-size:18px;padding:13px 14px">Lens</div><div style="font-size:18px;padding:13px 14px">Functional, Technical or Operational</div><div class="k" style="font-size:18px;padding:13px 14px">Criterion</div><div style="font-size:18px;padding:13px 14px">One check in a stage and lens, with a threshold and evidence</div><div class="k" style="font-size:18px;padding:13px 14px">Critical criterion</div><div style="font-size:18px;padding:13px 14px">Must be met; can't carry a condition</div><div class="k" style="font-size:18px;padding:13px 14px">Out of scope</div><div style="font-size:18px;padding:13px 14px">A criterion a change doesn't touch, given its release tier</div><div class="k" style="font-size:18px;padding:13px 14px">Gate</div><div style="font-size:18px;padding:13px 14px">A go / no-go decision: intake, go-live, hand-off, monthly health, release, promotion</div><div class="k" style="font-size:18px;padding:13px 14px">Domain product</div><div style="font-size:18px;padding:13px 14px">An agent built for and running at one client</div><div class="k" style="font-size:18px;padding:13px 14px">Domain platform</div><div style="font-size:18px;padding:13px 14px">Agent Foundry: the certified, reusable core new clients build from</div><div class="k" style="font-size:18px;padding:13px 14px">Skill</div><div style="font-size:18px;padding:13px 14px">A capability inside a domain agent</div><div class="k" style="font-size:18px;padding:13px 14px">Human review (HITL)</div><div style="font-size:18px;padding:13px 14px">Cases an agent hands to an Operator</div></div><div class="tb" style="grid-template-columns:240px 1fr"><div class="k" style="font-size:18px;padding:13px 14px">Hypercare</div><div style="font-size:18px;padding:13px 14px">The first ~2 weeks live, with the FDE Pod on hand</div><div class="k" style="font-size:18px;padding:13px 14px">Release tier</div><div style="font-size:18px;padding:13px 14px">Content, patch, minor or major: how deeply a change is re-checked</div><div class="k" style="font-size:18px;padding:13px 14px">REL ticket</div><div style="font-size:18px;padding:13px 14px">A release ticket in Agent Portfolio, linked to its cause</div><div class="k" style="font-size:18px;padding:13px 14px">Off-switch</div><div style="font-size:18px;padding:13px 14px">Disable a tool, send all to Operators, pause, full stop</div><div class="k" style="font-size:18px;padding:13px 14px">RCM</div><div style="font-size:18px;padding:13px 14px">Revenue cycle management, our first domain</div><div class="k" style="font-size:18px;padding:13px 14px">FDE</div><div style="font-size:18px;padding:13px 14px">Forward-deployed engineer</div><div class="k" style="font-size:18px;padding:13px 14px">X-Ops</div><div style="font-size:18px;padding:13px 14px">Agent, Data, Knowledge and CS Ops, with our USI RCM Operators</div><div class="k" style="font-size:18px;padding:13px 14px">MEC</div><div style="font-size:18px;padding:13px 14px">Our governance review; its scope is open question 2</div><div class="k" style="font-size:18px;padding:13px 14px">PHI</div><div style="font-size:18px;padding:13px 14px">Protected health information</div><div class="k" style="font-size:18px;padding:13px 14px">SLA</div><div style="font-size:18px;padding:13px 14px">Agreed service level</div></div></div></div>
<div class="ftr"><span>Agent Productization · Internal draft for discussion · November 2026</span><span class="n"></span></div></section>
</div></div><script>
const deck=document.getElementById('deck');const slides=[...document.querySelectorAll('.slide')];let cur=0;
slides.forEach((s,k)=>{const n=s.querySelector('.ftr .n');if(n)n.textContent=(k+1)+' / '+slides.length;});
function fit(){const s=Math.min(innerWidth/1920,innerHeight/1080);deck.style.transform='scale('+s+')';}
function go(n){cur=Math.max(0,Math.min(slides.length-1,n));slides.forEach((s,k)=>s.classList.toggle('active',k===cur));history.replaceState(null,'','#'+(cur+1));}
addEventListener('resize',fit);
addEventListener('keydown',e=>{if(['ArrowRight','PageDown',' ','Enter'].includes(e.key)){e.preventDefault();go(cur+1);}else if(['ArrowLeft','PageUp','Backspace'].includes(e.key)){e.preventDefault();go(cur-1);}else if(e.key==='Home')go(0);else if(e.key==='End')go(slides.length-1);else if(e.key==='f'||e.key==='F'){document.fullscreenElement?document.exitFullscreen():document.documentElement.requestFullscreen();}});
document.addEventListener('click',e=>{if(e.clientX>innerWidth*0.8)go(cur+1);else if(e.clientX<innerWidth*0.2)go(cur-1);});
fit();go((parseInt(location.hash.slice(1))||1)-1);
</script></body></html>