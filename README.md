:root{
  --orange:#ff6a00;
  --orange-dark:#d95500;
  --orange-soft:#fff1e6;
  --white:#ffffff;
  --ink:#1d1a17;
  --muted:#6b645d;
  --line:#f0e4d9;
  --radius:18px;
}
*{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth}
body{font-family:"DM Sans",system-ui,sans-serif;color:var(--ink);background:var(--white);line-height:1.6}
h1,h2,h3{font-family:"Bricolage Grotesque","DM Sans",sans-serif;line-height:1.1;letter-spacing:-.02em}
a{color:inherit}
:focus-visible{outline:3px solid var(--orange);outline-offset:3px}
.wrap{max-width:1040px;margin:0 auto;padding:0 24px}

/* header */
header{position:sticky;top:0;background:rgba(255,255,255,.92);backdrop-filter:blur(8px);border-bottom:1px solid var(--line);z-index:10}
header .wrap{display:flex;justify-content:space-between;align-items:center;height:64px}
.logo{font-family:"Bricolage Grotesque",sans-serif;font-weight:800;font-size:1.2rem;text-decoration:none}
.logo span{color:var(--orange)}
nav{display:flex;gap:22px}
nav a{text-decoration:none;font-weight:500;color:var(--muted)}
nav a:hover{color:var(--orange)}

/* hero */
.hero{padding:96px 0 80px}
.hero .wrap{display:grid;grid-template-columns:1.3fr .7fr;gap:48px;align-items:center}
.hero h1{font-size:clamp(2.6rem,7vw,5rem);font-weight:800}
.hero h1 em{font-style:normal;background:var(--orange);color:var(--white);padding:0 .15em;border-radius:12px}
.hero p{margin:24px 0 32px;max-width:46ch;color:var(--muted);font-size:1.1rem}
.btns{display:flex;gap:12px;flex-wrap:wrap}
.btn{display:inline-block;padding:14px 26px;border-radius:999px;font-weight:700;text-decoration:none;transition:transform .15s,background .15s}
.btn:hover{transform:translateY(-2px)}
.btn.primary{background:var(--orange);color:var(--white)}
.btn.primary:hover{background:var(--orange-dark)}
.btn.ghost{border:2px solid var(--orange);color:var(--orange)}
.photo{aspect-ratio:4/5;border-radius:var(--radius);background:var(--orange);display:grid;place-items:center;color:var(--white);font-weight:700;overflow:hidden;box-shadow:14px 14px 0 var(--orange-soft)}
.photo img{width:100%;height:100%;object-fit:cover}

/* sections */
section{padding:72px 0}
section.alt{background:var(--orange-soft)}
.head{margin-bottom:36px}
.head h2{font-size:clamp(1.9rem,4vw,2.8rem)}
.head p{color:var(--muted);margin-top:8px;max-width:52ch}
.about{display:grid;grid-template-columns:1fr 1fr;gap:40px}
.facts{display:grid;gap:12px;list-style:none}
.facts li{background:var(--white);border:1px solid var(--line);border-radius:var(--radius);padding:16px 20px}
.facts b{color:var(--orange)}

.chips{display:flex;flex-wrap:wrap;gap:10px}
.chips span{background:var(--white);border:2px solid var(--orange);color:var(--orange-dark);padding:8px 18px;border-radius:999px;font-weight:600}

.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(280px,1fr));gap:20px}
.card{background:var(--white);border:1px solid var(--line);border-radius:var(--radius);overflow:hidden;display:flex;flex-direction:column}
.card .thumb{height:160px;background:linear-gradient(135deg,var(--orange),#ffa45c);display:grid;place-items:center;color:var(--white);font-weight:700}
.card .body{padding:20px;display:grid;gap:8px}
.card p{color:var(--muted)}
.card a{color:var(--orange-dark);font-weight:700;text-decoration:none}
.card a:hover{text-decoration:underline}

.contact{background:var(--orange);color:var(--white);text-align:center;border-radius:var(--radius);padding:64px 24px}
.contact h2{font-size:clamp(1.9rem,4vw,3rem)}
.contact p{margin:12px auto 28px;max-width:44ch;opacity:.95}
.contact .btn{background:var(--white);color:var(--orange-dark)}
.links{margin-top:22px;display:flex;gap:20px;justify-content:center;flex-wrap:wrap}
.links a{color:var(--white);font-weight:600}

footer{padding:32px 0;text-align:center;color:var(--muted);font-size:.9rem}

@media(max-width:760px){
  .hero .wrap,.about{grid-template-columns:1fr}
  .photo{max-width:280px}
  nav{gap:14px;font-size:.92rem}
}
@media(prefers-reduced-motion:reduce){*{transition:none!important;scroll-behavior:auto!important}}
