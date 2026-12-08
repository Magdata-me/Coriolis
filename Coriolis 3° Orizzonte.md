# 💫 Coriolis: 3° Orizzonte

Campagna di [[Coriolis]] - Ogni lunedì ore 21.00

![[Copertina campagna.jpeg]]

# 🔎 Cerca nella campagna

```dataviewjs
const box = dv.el("input", "", {attr: {type: "search", placeholder: "Scrivi un nome: PNG, luogo, nave, fazione… (es. Zaira)"}});
box.style.cssText = "width:100%;padding:10px 14px;font-size:1.05em;border-radius:10px;border:1px solid var(--background-modifier-border);margin-bottom:10px;";
const out = dv.el("div", "");
const pages = dv.pages('"PNG" or "Luoghi" or "Fazioni" or "Navi" or "Lore" or "Gruppo"');
let timer;
async function render(q) {
  out.empty();
  q = q.trim().toLowerCase();
  if (q.length < 2) return;
  const hits = pages.where(p => p.file.name.toLowerCase().includes(q) ||
      (p.aliases || []).some(a => String(a).toLowerCase().includes(q))).limit(6);
  if (hits.length === 0) { dv.el("p", "Nessuna scheda trovata. Per cercare in tutto il testo premi **Ctrl+Shift+F**.", {container: out}); return; }
  for (const p of hits) {
    const txt = await dv.io.load(p.file.path);
    const chi = (txt.match(/\*\*Chi\/cos'è:\*\*(.*)/) || [,""])[1].trim();
    const app = (txt.split("## Apparizioni")[1] || "").split("\n").filter(l => l.startsWith("- ")).join("\n");
    let md = `> [!ricerca] [[${p.file.name}]] · ${p.tipo || ""}\n`;
    if (chi) md += `> ${chi}\n>\n`;
    md += app ? app.split("\n").map(l => "> " + l).join("\n") : "> *Nessuna apparizione registrata.*";
    dv.el("div", md, {container: out});
  }
}
box.addEventListener("input", () => { clearTimeout(timer); timer = setTimeout(() => render(box.value), 250); });
```

# 🚀 La campagna

> [!arco-roak] [[Cronache dalla Roak III]]
> * Da gennaio 2026 - Arrivo di Lira*
> ![[Copertina campagna 2.jpeg]]
> 5 sessioni · da [[01 Into the Unknown|Into the Unknown]] a [[05 Daisy, Daisy — Addio|Daisy, Daisy — Addio]]
> [!intermezzo] Intermezzo · [[Heroes (Just for One Day)]]
> Sessione ponte tra i due archi (30 marzo)

> [!arco-marfik] [[La legge di Marfik]]
> *Arco narrativo · in corso*
> ![[marfic.png]]
> Esplorando Za'ver · Le Distese di Parrus · Ritorno a Za'Ver · Matrimonio · Alfa 5

# 📅 Calendario

> [!note] Prossima sessione
> **Lunedì 14 dicembre 2026**, ore 21.00
> *(saltata quella del 7: mancavano 2 giocatori)*

# 👥 Gruppo

> [!pg] [[Atash]] — il Capitano
> ![[Ritratto Atash.png|150]]
>
> Porta il comando come un peso scelto, non ereditato. Istintivo e carismatico, sa leggere le persone e usare le parole giuste nel momento giusto, ed è per questo che l’equipaggio lo segue anche quando il piano va in pezzi. Crede che tutto succeda per un motivo, e forse è questa fede a renderlo così sicuro davanti al disastro. Ma sotto il fascino c’è una durezza che emerge quando serve: sa sporcarsi le mani fino in fondo, e sa farlo con calma, senza rimorsi da mostrare. Non è un uomo crudele, però è un uomo che non lascia i conti in sospeso. La [[Tenebra]] lo ha scelto come testimone, qualcuno lo vuole morto, e il passato con la [[Murabe]] potrebbe averlo appena riconosciuto. Lui continua a camminare sul bordo, come se una parte di lui lo cercasse.

> [!pg] [[Yattaran]]
> ![[Ritratto Yattaran.png|150]]
>
> Eccentrico per natura, lucido per necessità. La sua mente funziona su frequenze diverse da quelle degli altri, e forse per questo riesce a toccare cose che nessuno sa nemmeno vedere. Ha un talento raro per i contatti impossibili, con esseri umani o no, e un cuore molto più grande di quanto la sua stranezza lasci intuire. Per lui chi è diverso, chi ha un dono che il mondo non capisce, merita di essere protetto, anche quando sta dall’altra parte. Ha avuto pietà di qualcuno che riconosceva come un fratello, e non è sicuro che quella pietà sia bastata. Si porta dietro questo dubbio senza farne un dramma: prega, torna a dormire, e intanto continua a dare spazio a chi non ne ha. Non è mai chiaro se sia geniale o semplicemente incapace di vedere i limiti che fermano tutti gli altri.

> [!pg] [[Samar]]
> ![[Ritratto Samar.png|150]]
>
> Il più concreto del gruppo, e il più fragile sotto la superficie. Le voci della polizia religiosa di [[Sadaal]] non lo hanno mai lasciato davvero, e la [[Tenebra]] sa dove colpire. Spara per primo e fa le domande dopo, non per istinto violento ma per paura di fermarsi a pensare troppo a lungo. Eppure sa osservare anche quando tutto intorno urla di reagire. Da quando è uscito di casa gli è piovuto addosso di tutto: ormai lo cerca chiunque, tranne i suoi genitori. Ha avuto e ha perso, e quella perdita gli è rimasta dentro come rabbia e come rammarico. È l’ancora pragmatica del gruppo, il contrappeso alle derive mistiche degli altri. Regge. Ma ogni volta un po’ meno.

> [!pg] [[Lira]]
> ![[Ritratto Lira.png|150]]
>
> Non si chiama Lira. Viene dal sistema [[Awadi]] e nasconde il suo vero nome come si nasconde una rotta di fuga. È una mercante, e ne ha il cinismo: guarda all'affare, legge le persone al volo, sceglie quello che conviene. Sotto, però, c'è una fragilità che non mostra e un istinto di protezione più forte di qualsiasi calcolo, soprattutto verso chi non ha la forza di difendersi da solo. Ha portato via [[Zahira]] per salvarla, e non c'è riuscita. Da allora le resta addosso una malinconia costante, la conferma che le persone se ne vanno, ti tradiscono o ti lasciano indietro. Per questo la sua fiducia non la dà quasi a nessuno. Eppure farsi dare fiducia è il suo talento: sa trovare le parole giuste finché chi ha davanti non si affida a lei. Lira ottiene dagli altri proprio quello che non riesce a dare.

> [!pg] [[Quarry]]
> ![[Ritratto Quarry.jpeg|150]]
>
> Parla attraverso uno schermo, perché è lì che i pensieri gli escono interi. Il mondo fuori dalla rete lo mette a disagio: le facce, gli sguardi, le persone che non conosce. Prima di fidarsi annusa, osserva, cataloga — e quando alza i suoi occhi neri su qualcuno, è un regalo che non fa a tutti. Si è scelto da solo il proprio nome, e da solo la vita che fa adesso. A bordo della [[Bacari]] ha trovato l'amicizia più improbabile: [[Yattaran]], eccentrico e mistico quanto lui è metodico e silenzioso, che lo ha accolto senza pretendere che fosse diverso da com'è. Non si guardano quasi mai negli occhi neanche loro due, eppure si capiscono. È in officina, tra gli attrezzi di Yattaran, che [[Quarry]] porta le cose che non riesce a togliersi dalla testa.
