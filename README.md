# sadraquemelo-Jo-as-de-Luxo-Premium-
Site Oficcial Sadraque Melo - Joías de Luuxo Premium
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Sadraque Alves · Segunda Pele · Joias Ouro 18k</title>
<meta name="description" content="Joias em ouro 18k certificado. Peças numeradas, peso visível, artesão direto. Desde 2009.">
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;1,300;1,400&family=DM+Mono:wght@300;400;500&display=swap" rel="stylesheet">
<style>
:root{
  /* AZUL LUXO */
  --bg:     #020608;
  --bg2:    #060D12;
  --bg3:    #0A1520;
  --bg4:    #0F1E2C;
  --bg5:    #132436;
  --ln:     #122030;
  --ln2:    #1A3045;

  --g:      #C9A84C;
  --g2:     #F0DFA0;
  --g3:     #7A6520;
  --g4:     rgba(201,168,76,.08);

  --blue:   #1A6FA8;
  --blue2:  #2490D0;
  --blue3:  #0D4A72;
  --blueg:  rgba(26,111,168,.12);

  --t:      #E8F4FF;
  --t2:     #B8D4EE;
  --dim:    #4A7090;
  --wa:     #25D366;
  --white:  #F0F8FF;
}

*{margin:0;padding:0;box-sizing:border-box}
html{scroll-behavior:smooth}
body{
  background:var(--bg);color:var(--t);
  font-family:'DM Mono',monospace;
  overflow-x:hidden;
}

/* GRAIN AZUL */
body::before{
  content:'';position:fixed;inset:0;
  background:
    radial-gradient(ellipse at 20% 20%, rgba(26,111,168,.08) 0%, transparent 50%),
    radial-gradient(ellipse at 80% 80%, rgba(26,111,168,.06) 0%, transparent 50%),
    url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.85' numOctaves='4'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='0.025'/%3E%3C/svg%3E");
  pointer-events:none;z-index:9998;
}

/* ============ NAV ============ */
.topbar{
  position:fixed;top:0;left:0;right:0;z-index:200;
  background:rgba(2,6,8,.96);backdrop-filter:blur(24px);
  border-bottom:1px solid var(--ln2);
  padding:0 52px;
  display:flex;align-items:center;justify-content:space-between;
  height:64px;
}

.tb-brand{
  font-family:'Cormorant Garamond',serif;
  font-size:17px;letter-spacing:2px;color:var(--g);
  text-decoration:none;flex-shrink:0;
}

.tb-nav{display:flex;gap:0;margin:0 32px;}

.tb-nav-item{
  font-size:8px;letter-spacing:3px;color:var(--dim);
  text-transform:uppercase;text-decoration:none;
  padding:0 18px;height:64px;display:flex;align-items:center;
  border-bottom:2px solid transparent;
  transition:all .2s;cursor:pointer;background:none;
  border-top:none;border-left:none;border-right:none;
  font-family:'DM Mono',monospace;
}

.tb-nav-item:hover{color:var(--t2);}
.tb-nav-item.on{color:var(--g);border-bottom-color:var(--g);}

.tb-cta{
  background:var(--g);color:var(--bg);
  font-family:'DM Mono',monospace;
  font-size:8px;letter-spacing:3px;text-transform:uppercase;
  padding:10px 22px;text-decoration:none;
  transition:all .2s;flex-shrink:0;
  display:flex;align-items:center;gap:8px;
}
.tb-cta:hover{background:var(--g2);}

/* ============ PAGES ============ */
.page{display:none;padding-top:64px;}
.page.on{display:block;}

/* ============ HOME ============ */
.hero{
  min-height:calc(100vh - 64px);
  display:grid;grid-template-columns:1fr 1fr;
  position:relative;overflow:hidden;
}

.hero-left{
  padding:80px 64px;
  display:flex;flex-direction:column;justify-content:center;
  position:relative;z-index:1;
}

.hero-left::after{
  content:'';position:absolute;right:0;top:0;bottom:0;width:1px;
  background:linear-gradient(to bottom,transparent,var(--ln2),transparent);
}

.h-eyebrow{
  font-size:8px;letter-spacing:6px;color:var(--blue2);
  text-transform:uppercase;margin-bottom:28px;
  display:flex;align-items:center;gap:12px;
}
.h-eyebrow::before{content:'';width:28px;height:1px;background:var(--blue3);}

.hero-h{
  font-family:'Cormorant Garamond',serif;
  font-size:clamp(56px,6vw,92px);
  font-weight:300;line-height:.9;letter-spacing:-2px;
  margin-bottom:32px;
}
.hero-h em{font-style:italic;color:var(--g);}

.hero-sub{
  font-size:12px;color:var(--dim);line-height:1.85;
  max-width:400px;margin-bottom:48px;
}
.hero-sub strong{color:var(--t2);}

.hero-btns{display:flex;gap:12px;flex-wrap:wrap;margin-bottom:56px;}

.btn-gold{
  background:var(--g);color:var(--bg);
  font-family:'DM Mono',monospace;
  font-size:9px;letter-spacing:3px;text-transform:uppercase;
  padding:16px 32px;text-decoration:none;
  border:none;cursor:pointer;transition:all .25s;
  display:inline-flex;align-items:center;gap:10px;
}
.btn-gold:hover{background:var(--g2);transform:translateY(-2px);}

.btn-outline{
  background:transparent;color:var(--t2);
  font-family:'DM Mono',monospace;
  font-size:9px;letter-spacing:3px;text-transform:uppercase;
  padding:16px 32px;text-decoration:none;
  border:1px solid var(--ln2);cursor:pointer;transition:all .25s;
  display:inline-flex;align-items:center;gap:10px;
}
.btn-outline:hover{border-color:var(--blue);color:var(--g);}

.hero-nums{
  display:flex;gap:0;
  border-top:1px solid var(--ln2);padding-top:32px;
}
.hn{padding:0 36px 0 0;margin-right:36px;border-right:1px solid var(--ln2);}
.hn:last-child{border:none;}
.hn-n{
  font-family:'Cormorant Garamond',serif;
  font-size:40px;font-weight:300;color:var(--g);line-height:1;
}
.hn-l{font-size:8px;letter-spacing:2px;color:var(--dim);text-transform:uppercase;margin-top:4px;}

/* HERO RIGHT */
.hero-right{
  position:relative;overflow:hidden;
  background:linear-gradient(135deg,var(--bg2) 0%,var(--bg3) 100%);
  display:flex;align-items:center;justify-content:center;padding:48px;
}

.hero-right::before{
  content:'';position:absolute;
  top:50%;left:50%;transform:translate(-50%,-50%);
  width:400px;height:400px;border-radius:50%;
  background:radial-gradient(circle,rgba(26,111,168,.12) 0%,transparent 70%);
  pointer-events:none;
}

.hero-card{
  background:var(--bg4);border:1px solid var(--ln2);
  width:100%;max-width:360px;position:relative;overflow:hidden;
  animation:float 5s ease-in-out infinite;
  z-index:1;
}

@keyframes float{0%,100%{transform:translateY(0)}50%{transform:translateY(-10px)}}

.hero-card::before{
  content:'';position:absolute;top:0;left:0;right:0;height:2px;
  background:linear-gradient(90deg,transparent,var(--g),transparent);
}

.hc-top{padding:24px 24px 0;}
.hc-tag{font-size:8px;letter-spacing:3px;color:var(--blue2);text-transform:uppercase;margin-bottom:10px;}
.hc-nome{
  font-family:'Cormorant Garamond',serif;
  font-size:22px;font-style:italic;color:var(--t);margin-bottom:16px;
}

.hc-img{
  width:100%;height:180px;
  background:linear-gradient(135deg,var(--bg3),var(--bg5));
  display:flex;align-items:center;justify-content:center;
  font-size:48px;border-top:1px solid var(--ln2);
}

.hc-body{padding:20px 24px;}
.hc-specs{display:flex;flex-direction:column;gap:0;margin-bottom:16px;}
.hc-spec{
  display:flex;justify-content:space-between;
  padding:7px 0;border-bottom:1px solid var(--ln);
  font-size:10px;
}
.hc-spec-k{color:var(--dim);}
.hc-spec-v{color:var(--t);}
.hc-spec-v.gold{color:var(--g);}

.hc-preco-old{font-size:10px;color:var(--dim);text-decoration:line-through;margin-bottom:4px;}
.hc-preco{
  font-family:'Cormorant Garamond',serif;
  font-size:32px;color:var(--g);font-weight:300;line-height:1;
  margin-bottom:16px;
}

.hc-btn{
  display:block;width:100%;background:var(--g);color:var(--bg);
  font-family:'DM Mono',monospace;font-size:9px;
  letter-spacing:3px;text-transform:uppercase;
  padding:13px;text-align:center;text-decoration:none;
  border:none;cursor:pointer;transition:all .2s;
}
.hc-btn:hover{background:var(--g2);}

.hc-badge{
  margin-top:1px;background:var(--bg5);border:1px solid var(--blue3);
  padding:10px 24px;font-size:9px;color:var(--blue2);
  display:flex;align-items:center;gap:8px;
}
.hc-badge-dot{
  width:6px;height:6px;border-radius:50%;background:var(--blue2);
  box-shadow:0 0 8px var(--blue2);animation:blink 2s infinite;flex-shrink:0;
}
@keyframes blink{0%,100%{opacity:1}50%{opacity:.3}}

/* FAIXA */
.faixa{
  background:linear-gradient(90deg,var(--bg3),var(--bg4),var(--bg3));
  border-top:1px solid var(--ln2);border-bottom:1px solid var(--ln2);
  padding:20px 52px;
  display:flex;align-items:center;gap:0;overflow:hidden;
}
.faixa-item{
  font-family:'Cormorant Garamond',serif;
  font-size:18px;font-weight:300;font-style:italic;
  color:var(--t2);white-space:nowrap;padding:0 40px;
  border-right:1px solid var(--ln2);
}
.faixa-item:last-child{border:none;}
.faixa-item span{color:var(--g);}

/* ============ CATALOGO ============ */
.cat-header{
  padding:48px 52px 32px;
  border-bottom:1px solid var(--ln2);
  display:flex;align-items:flex-end;justify-content:space-between;
  flex-wrap:wrap;gap:24px;
}

.cat-title-area{}
.cat-eyebrow{font-size:8px;letter-spacing:4px;color:var(--blue2);text-transform:uppercase;margin-bottom:10px;}
.cat-title{
  font-family:'Cormorant Garamond',serif;
  font-size:clamp(32px,4vw,56px);font-weight:300;font-style:italic;
  color:var(--t);
}

.cat-upload-btn{
  background:var(--blueg);border:1px solid var(--blue3);
  color:var(--blue2);font-family:'DM Mono',monospace;
  font-size:8px;letter-spacing:3px;text-transform:uppercase;
  padding:12px 24px;cursor:pointer;transition:all .2s;
  display:flex;align-items:center;gap:8px;
}
.cat-upload-btn:hover{background:rgba(26,111,168,.2);border-color:var(--blue2);}

/* GRID DE PRODUTOS */
.prod-grid{
  display:grid;
  grid-template-columns:repeat(auto-fill,minmax(280px,1fr));
  gap:1px;background:var(--ln);
  margin:1px;
}

.prod-card{
  background:var(--bg2);padding:0;
  position:relative;overflow:hidden;
  transition:background .3s;cursor:pointer;
}
.prod-card:hover{background:var(--bg3);}

.prod-img{
  width:100%;aspect-ratio:1;
  background:linear-gradient(135deg,var(--bg3) 0%,var(--bg4) 100%);
  display:flex;align-items:center;justify-content:center;
  position:relative;overflow:hidden;
  border-bottom:1px solid var(--ln);
}

.prod-img img{
  width:100%;height:100%;object-fit:cover;
}

.prod-img-placeholder{
  font-size:48px;opacity:.3;
  display:flex;flex-direction:column;align-items:center;gap:8px;
}
.prod-img-placeholder span{
  font-size:9px;letter-spacing:2px;color:var(--dim);text-transform:uppercase;
  font-family:'DM Mono',monospace;
}

.prod-img-overlay{
  position:absolute;inset:0;
  background:rgba(2,6,8,.7);
  display:flex;align-items:center;justify-content:center;
  opacity:0;transition:opacity .2s;
}
.prod-card:hover .prod-img-overlay{opacity:1;}

.prod-img-btn{
  background:var(--g);color:var(--bg);
  font-family:'DM Mono',monospace;font-size:8px;
  letter-spacing:2px;text-transform:uppercase;
  padding:10px 20px;border:none;cursor:pointer;
}

.prod-body{padding:20px;}
.prod-ref{font-size:8px;letter-spacing:2px;color:var(--dim);text-transform:uppercase;margin-bottom:6px;}
.prod-nome{
  font-family:'Cormorant Garamond',serif;
  font-size:19px;font-weight:300;font-style:italic;
  color:var(--t);margin-bottom:12px;
}

.prod-specs{display:flex;flex-direction:column;gap:0;margin-bottom:14px;}
.prod-spec{
  display:flex;justify-content:space-between;
  padding:5px 0;border-bottom:1px solid var(--ln);font-size:9px;
}
.prod-spec-k{color:var(--dim);}
.prod-spec-v{color:var(--t);}

.prod-preco-old{font-size:9px;color:var(--dim);text-decoration:line-through;margin-bottom:3px;}
.prod-preco{
  font-family:'Cormorant Garamond',serif;
  font-size:26px;color:var(--g);font-weight:300;line-height:1;
  margin-bottom:14px;
}

.prod-cta{
  display:block;width:100%;
  background:transparent;border:1px solid var(--g3);
  color:var(--g);font-family:'DM Mono',monospace;
  font-size:8px;letter-spacing:2px;text-transform:uppercase;
  padding:10px;text-align:center;
  text-decoration:none;cursor:pointer;transition:all .2s;
}
.prod-cta:hover{background:var(--g);color:var(--bg);}

/* UPLOAD AREA */
.upload-area{
  border:2px dashed var(--ln2);
  background:var(--bg2);
  padding:40px;margin:24px 52px;
  display:flex;flex-direction:column;align-items:center;gap:12px;
  cursor:pointer;transition:all .2s;
}
.upload-area:hover{border-color:var(--blue3);background:var(--bg3);}
.ua-icon{font-size:32px;opacity:.5;}
.ua-title{font-size:12px;color:var(--t2);}
.ua-sub{font-size:9px;letter-spacing:2px;color:var(--dim);text-transform:uppercase;}
#fileInput{display:none;}

/* EMPTY STATE */
.empty-state{
  padding:80px;text-align:center;
  grid-column:1/-1;background:var(--bg2);
}
.es-icon{font-size:40px;margin-bottom:16px;opacity:.3;}
.es-text{font-size:12px;color:var(--dim);margin-bottom:8px;}
.es-sub{font-size:9px;letter-spacing:2px;color:var(--dim);text-transform:uppercase;}

/* ============ HOME SECOES ============ */
.home-section{padding:80px 52px;border-bottom:1px solid var(--ln2);}
.home-section.alt{background:var(--bg2);}

.hs-head{margin-bottom:48px;}
.hs-eyebrow{font-size:8px;letter-spacing:5px;color:var(--blue2);text-transform:uppercase;margin-bottom:12px;}
.hs-title{
  font-family:'Cormorant Garamond',serif;
  font-size:clamp(32px,3.5vw,52px);font-weight:300;
}
.hs-title em{font-style:italic;color:var(--g);}
.hs-sub{font-size:11px;color:var(--dim);line-height:1.8;max-width:520px;margin-top:12px;}

/* DIFERENCIAIS */
.diff-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:1px;background:var(--ln2);}
.diff-card{
  background:var(--bg);padding:36px 28px;
  position:relative;overflow:hidden;transition:background .2s;
}
.diff-card:hover{background:var(--bg3);}
.diff-card::before{
  content:attr(data-n);position:absolute;
  right:20px;top:12px;
  font-family:'Cormorant Garamond',serif;
  font-size:80px;font-weight:300;
  color:rgba(26,111,168,.06);line-height:1;
}
.dc-icon{font-size:22px;margin-bottom:18px;}
.dc-title{
  font-family:'Cormorant Garamond',serif;
  font-size:20px;font-weight:300;color:var(--t);margin-bottom:10px;
}
.dc-desc{font-size:11px;color:var(--dim);line-height:1.75;}
.dc-quote{
  margin-top:14px;font-style:italic;font-size:11px;
  color:var(--g);border-left:2px solid var(--blue3);
  padding-left:10px;line-height:1.6;
}

/* GARANTIA */
.garantia{
  background:linear-gradient(135deg,rgba(26,111,168,.06),rgba(201,168,76,.04));
  border:1px solid var(--ln2);padding:56px;
  display:grid;grid-template-columns:1fr 1fr;gap:56px;
  margin:0;
}
.ga-num{
  font-family:'Cormorant Garamond',serif;
  font-size:80px;color:var(--g);font-weight:300;line-height:1;
  margin-bottom:8px;
}
.ga-label{font-size:9px;letter-spacing:3px;color:var(--dim);text-transform:uppercase;margin-bottom:20px;}
.ga-title{
  font-family:'Cormorant Garamond',serif;
  font-size:32px;font-weight:300;line-height:1.1;margin-bottom:16px;
}
.ga-title em{font-style:italic;color:var(--g);}
.ga-desc{font-size:11px;color:var(--dim);line-height:1.8;}
.ga-items{display:flex;flex-direction:column;gap:12px;}
.ga-item{
  display:flex;gap:14px;padding:14px;
  background:var(--bg3);border:1px solid var(--ln2);
}
.ga-item-icon{font-size:18px;flex-shrink:0;}
.ga-item-title{font-size:11px;color:var(--t);margin-bottom:3px;}
.ga-item-desc{font-size:10px;color:var(--dim);line-height:1.6;}

/* CTA FINAL */
.cta-section{
  padding:100px 52px;text-align:center;
  position:relative;overflow:hidden;
  background:var(--bg2);
}
.cta-section::before{
  content:'';position:absolute;
  top:50%;left:50%;transform:translate(-50%,-50%);
  width:700px;height:700px;
  background:radial-gradient(circle,rgba(26,111,168,.08) 0%,transparent 65%);
  pointer-events:none;
}
.cta-eyebrow{font-size:8px;letter-spacing:6px;color:var(--blue2);text-transform:uppercase;margin-bottom:24px;}
.cta-title{
  font-family:'Cormorant Garamond',serif;
  font-size:clamp(48px,7vw,96px);font-weight:300;
  line-height:.9;letter-spacing:-2px;margin-bottom:28px;
  position:relative;z-index:1;
}
.cta-title em{font-style:italic;color:var(--g);}
.cta-sub{
  font-size:12px;color:var(--dim);line-height:1.8;
  max-width:460px;margin:0 auto 48px;
  position:relative;z-index:1;
}
.cta-btns{
  display:flex;gap:12px;justify-content:center;flex-wrap:wrap;
  position:relative;z-index:1;margin-bottom:40px;
}
.btn-wa{
  background:var(--wa);color:#fff;
  font-family:'DM Mono',monospace;
  font-size:9px;letter-spacing:3px;text-transform:uppercase;
  padding:18px 36px;text-decoration:none;
  border:none;cursor:pointer;transition:all .3s;
  display:inline-flex;align-items:center;gap:12px;
}
.btn-wa:hover{filter:brightness(1.1);transform:translateY(-2px);}
.cta-note{font-size:9px;color:var(--dim);position:relative;z-index:1;}
.cta-note strong{color:var(--g);}

/* FOOTER */
footer{
  padding:36px 52px;border-top:1px solid var(--ln2);
  display:flex;align-items:center;justify-content:space-between;flex-wrap:wrap;gap:20px;
}
.ft-brand{
  font-family:'Cormorant Garamond',serif;
  font-size:18px;color:var(--g);letter-spacing:1px;
}
.ft-links{display:flex;gap:24px;flex-wrap:wrap;}
.ft-link{
  font-size:8px;letter-spacing:2px;color:var(--dim);
  text-decoration:none;text-transform:uppercase;transition:color .2s;
}
.ft-link:hover{color:var(--g);}
.ft-copy{font-size:8px;color:var(--dim);}

/* WA FLUTUANTE */
.wa-float{
  position:fixed;bottom:28px;right:28px;z-index:300;
  background:var(--wa);color:#fff;
  width:58px;height:58px;border-radius:50%;
  display:flex;align-items:center;justify-content:center;
  font-size:24px;text-decoration:none;
  box-shadow:0 8px 32px rgba(37,211,102,.3);
  transition:all .3s;animation:wapulse 3s infinite;
}
.wa-float:hover{transform:scale(1.1);}
@keyframes wapulse{
  0%,100%{box-shadow:0 8px 32px rgba(37,211,102,.3)}
  50%{box-shadow:0 8px 48px rgba(37,211,102,.5)}
}

/* MODAL PRODUTO */
.modal{
  display:none;position:fixed;inset:0;z-index:500;
  background:rgba(2,6,8,.95);backdrop-filter:blur(12px);
  padding:24px;overflow-y:auto;
}
.modal.on{display:flex;align-items:center;justify-content:center;}
.modal-inner{
  background:var(--bg2);border:1px solid var(--ln2);
  max-width:600px;width:100%;position:relative;
}
.modal-close{
  position:absolute;top:16px;right:16px;
  background:none;border:none;color:var(--dim);font-size:20px;
  cursor:pointer;transition:color .2s;
}
.modal-close:hover{color:var(--g);}
.modal-img{
  width:100%;height:280px;
  background:linear-gradient(135deg,var(--bg3),var(--bg4));
  display:flex;align-items:center;justify-content:center;
  border-bottom:1px solid var(--ln2);overflow:hidden;
}
.modal-img img{width:100%;height:100%;object-fit:cover;}
.modal-img-ph{font-size:64px;opacity:.3;}
.modal-body{padding:32px;}
.modal-cat{font-size:8px;letter-spacing:3px;color:var(--blue2);text-transform:uppercase;margin-bottom:8px;}
.modal-nome{
  font-family:'Cormorant Garamond',serif;
  font-size:32px;font-weight:300;font-style:italic;
  color:var(--t);margin-bottom:20px;
}
.modal-specs{display:flex;flex-direction:column;gap:0;margin-bottom:20px;}
.modal-spec{
  display:flex;justify-content:space-between;
  padding:10px 0;border-bottom:1px solid var(--ln);font-size:11px;
}
.modal-spec-k{color:var(--dim);}
.modal-spec-v{color:var(--t);}
.modal-preco-old{font-size:11px;color:var(--dim);text-decoration:line-through;margin-bottom:6px;}
.modal-preco{
  font-family:'Cormorant Garamond',serif;
  font-size:40px;color:var(--g);font-weight:300;line-height:1;
  margin-bottom:24px;
}
.modal-cta{
  display:block;width:100%;background:var(--g);color:var(--bg);
  font-family:'DM Mono',monospace;font-size:9px;
  letter-spacing:3px;text-transform:uppercase;
  padding:16px;text-align:center;text-decoration:none;
  border:none;cursor:pointer;transition:all .2s;margin-bottom:12px;
}
.modal-cta:hover{background:var(--g2);}
.modal-cta-wa{
  display:block;width:100%;background:var(--wa);color:#fff;
  font-family:'DM Mono',monospace;font-size:9px;
  letter-spacing:3px;text-transform:uppercase;
  padding:14px;text-align:center;text-decoration:none;
  border:none;cursor:pointer;transition:all .2s;
}
.modal-cta-wa:hover{filter:brightness(1.1);}

/* URGENCIA TOP */
.urgencia-bar{
  background:linear-gradient(90deg,var(--blue3),var(--bg3),var(--blue3));
  padding:8px 52px;text-align:center;
  font-size:8px;letter-spacing:3p