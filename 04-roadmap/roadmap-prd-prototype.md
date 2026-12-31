# Roadmap, PRD & Prototype (Module 4)

> **Module 4 · ★ Deliverable 4.** Repo file `04-roadmap/roadmap-prd-prototype.md`, part of your submission.
> Do the lab in the **Module 4 · Lab 1 Guide** (linked from the Module 4 deck), then click **Copy as Markdown** and paste over this file, or click **Download .md** and upload the file here. Commit it either way.
> It becomes the **Roadmap, PRD & Prototype** slide of your Module 6 final deck. (Your Module 4 · Lab 2 PRD sprint lands in `prd-and-prototype.md`.)

## Your strategic anchors
- **Persona (M2), who are you solving for?:** A former subscriber who wants thoughtful recommendations and has moved to a service that offers hand-picked films.
- **Primary success metric (M3), your leading indicator:** Reduced / improved initial churn between months 0 - 1 for new monthly cohorts.
- **Moment of misery (M2), the specific friction blocking the goal:** Streamline catalogue feels overwhelming to the viewer, and without a meaningful curated discovery feature, they give up and leave.
- **Guardrail metric (M3), what must not drop or break:** Power Users’ (loyal customers) average sessions per week remains at or above 4.8 during the Spotlight test.

## Scan the backlog & set a human baseline
- **My instinctive “quick wins” before touching the AI (2 to 3 feature IDs + why):** The Spotlight curated rail seems easy to implement and immediately provides the opportunity for narrowing down several pics. The mood based entry point also seems of high value at a broader level providing scoping of movie titles based on the users mood narrowing down the focus to one or two parts of the catalogue.

## Audit, override & decide
- **Where did you override the AI? (feature + old vs. new score + why):** The AI set the advanced filter feature as a "cut item". While an advanced filter is a slightly lower priority then an advanced AI feature that narrows choices down based on user input preferences and browsing behavior, it still provides a much more efficient way for customers to locate content, especially by time period and language which may be major issues to an audience looking for content they love.
- **Did the AI over-value a Sales/Eng request your M2 interviews don’t support?:** Yes. AI deemed that badging certain low viewed titles rated as high quality content was of high value. While this feature could be helpful it does not help  the user solve the immediate problem. I needed to override and rate the feature as lower value.
- **Did it underweight something your M3 cohort/funnel data strongly supports?:** Yes, AI underweighted the advanced filter system, setting it as a nice to have low end feature, where in reality having this feature gives the customer greater controls to filter through the catalogue and locate specific films with ease or discover new ones based on a set of criteria they provide.

## Generate your interactive roadmap
- **My “Now” lane (this sprint), the 2 to 3 quick wins I’ll build first:** Spotlight curated rail and mood based entry point.
- **What I cut, and the “no” I’m protecting the scope from:** Watch party and offline downloading as they are not relevant to the current goals.
- **Prototype/roadmap screenshot link (paste into your deliverables):** Done.

<br><br><br>

<img width="939" height="1253" alt="JamesM_SpotlightRoadmap_12302026" src="https://github.com/user-attachments/assets/f06828d6-a93a-44ab-889a-ae3e7cea8cb6" />

[jamesm_streamline-roadmap.html](https://github.com/user-attachments/files/37034291/jamesm_streamline-roadmap.html)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>StreamLine Spotlight | Product Roadmap</title>
<style>
*{box-sizing:border-box} :root{color-scheme:dark;--bg:#10131b;--panel:#181d28;--card:#202634;--border:#333c4d;--text:#f2f4fa;--muted:#a9b4c8;--accent:#ad9aff;--cyan:#66d9d0;--green:#80dfae;--amber:#f5c778;--red:#ff969e}
body{margin:0;background:var(--bg);color:var(--text);font:15px/1.55 "Segoe UI",system-ui,sans-serif}main{max-width:1500px;margin:auto;padding:clamp(18px,4vw,60px)}h1,h2,h3,p{margin:0}button,input,select{font:inherit;color:inherit;background:var(--card);border:1px solid var(--border);border-radius:9px;padding:10px 13px}button,select,summary{cursor:pointer}button:hover,select:hover{border-color:var(--accent)}:focus-visible{outline:3px solid var(--cyan);outline-offset:3px}[hidden]{display:none!important}
.hero{padding:clamp(24px,4vw,52px);border:1px solid #414363;border-radius:24px;background:radial-gradient(ellipse at 90% 0%,#59439a55,transparent 50%),linear-gradient(120deg,#202238,#191e2b)}.brand{color:#d8d4ff;font-weight:700;letter-spacing:.06em}.mark{display:inline-grid;place-items:center;background:linear-gradient(135deg,var(--accent),var(--cyan));color:#191e2b;border-radius:10px;width:34px;height:34px;margin-right:10px}h1{font-size:clamp(36px,5vw,68px);line-height:1.1;letter-spacing:-.05em;margin:18px 0 10px}.muted,.subtitle{color:var(--muted)}.subtitle{font-size:18px;max-width:760px}.meta,.toolbar,.legend-items{display:flex;flex-wrap:wrap;gap:9px;align-items:center}.meta{margin-top:22px}.pill,.badge{border:1px solid currentColor;border-radius:999px;padding:4px 10px;font-size:12px;font-weight:600}.pill{color:var(--muted)}
.stats{display:grid;grid-template-columns:repeat(4,1fr);gap:12px;margin:22px 0}.stat,.lane,.toolbar,.legend{background:var(--panel);border:1px solid var(--border);border-radius:16px;padding:16px}.stat strong{display:block;font-size:34px;line-height:1.2}.stat span{color:var(--muted);font-size:13px}.toolbar{gap:8px}.toolbar input{flex:1 1 220px;min-width:0}.tabs{display:flex;flex-wrap:wrap;gap:5px}.active{background:#3a315e;border-color:var(--accent)}#status{font-size:13px;color:var(--muted);margin:13px 0}
.board{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:16px;align-items:start}.lane{border-top:4px solid var(--lane)}.lane header,.card-top,.cut-header{display:flex;justify-content:space-between;align-items:center;gap:8px}.lane h2{color:var(--lane);letter-spacing:.04em}.lane header{margin-bottom:14px}.count{border:1px solid var(--border);border-radius:50%;width:30px;height:30px;display:grid;place-items:center}.cards{display:grid;gap:12px}.feature{background:var(--card);border:1px solid var(--border);border-radius:12px;padding:16px;break-inside:avoid}.feature:hover{border-color:#596781}.card-top{margin-bottom:10px;flex-wrap:wrap}.id{font-size:12px;font-weight:700;color:var(--muted)}.feature h3{font-size:18px;line-height:1.3;margin-bottom:8px}.feature p{color:#c4cddd;font-size:14px}.feature details{margin-top:12px;border-top:1px solid var(--border);padding-top:9px;color:var(--muted);font-size:12px}.feature details p{font-size:12px;margin-top:5px}.quick{color:var(--green)}.strategic{color:var(--accent)}.fill{color:var(--amber)}.avoid{color:var(--red)}.unassessed{color:var(--muted)}.legend{margin-top:20px}.legend h2,.cut-header h2{font-size:20px}.legend-items{margin:12px 0;gap:10px 18px}.legend-item{font-size:13px;color:var(--muted)}.cut{margin-top:20px;background:#211b25;border:1px solid #70444f;border-radius:16px;padding:18px}.cut-header{margin-bottom:14px;color:var(--red)}.cut-grid{grid-template-columns:repeat(2,minmax(0,1fr))}.empty{padding:14px;color:var(--muted);border:1px dashed var(--border);border-radius:10px;font-size:13px}
@media(max-width:900px){.board{grid-template-columns:1fr}.lane .cards{grid-template-columns:repeat(2,minmax(0,1fr))}}@media(max-width:600px){.stats{grid-template-columns:repeat(2,1fr)}.lane .cards,.cut-grid{grid-template-columns:1fr}.toolbar input,.toolbar select{width:100%}.hero{border-radius:16px}}
@media print{:root{color-scheme:light;--bg:white;--panel:white;--card:white;--border:#bbb;--text:#111;--muted:#444;--accent:#5038a0;--cyan:#176e68;--green:#17683e;--amber:#825500;--red:#9b2635}main{padding:0}.hero,.cut{background:white}.toolbar,#status,details{display:none!important}.board{display:grid;grid-template-columns:repeat(3,1fr);gap:8px}.lane .cards{grid-template-columns:1fr}.feature p,.brand,.subtitle{color:#222}.feature,.lane{padding:9px}.feature[hidden],.lane[hidden],.cut[hidden]{display:block!important}.empty{display:none!important}}
</style>
</head>
<body>
<main>
<header class="hero">
<div class="brand"><span class="mark" aria-hidden="true">▶</span>StreamLine Spotlight</div>
<h1>Product Roadmap</h1>
<p class="subtitle">Human-led film discovery, from focused curated selections to a personalized Spotlight experience.</p>
<div class="meta"><span class="pill">Team · 2 engineers + 1 designer</span><span class="pill">NOW / NEXT / LATER</span><span class="pill">10 features evaluated</span></div>
</header>
<section class="stats" aria-label="Roadmap overview">
<div class="stat"><strong style="color:var(--cyan)">2</strong><span>NOW · 3-week sprint</span></div>
<div class="stat"><strong style="color:var(--accent)">3</strong><span>NEXT · 1–2 sprints</span></div>
<div class="stat"><strong style="color:var(--amber)">3</strong><span>LATER · Backlog</span></div>
<div class="stat"><strong style="color:var(--red)">2</strong><span>CUT · Out of scope</span></div>
</section>
<section class="toolbar" aria-label="Roadmap controls">
<input id="search" type="search" placeholder="Search features or rationale…" aria-label="Search features">
<div class="tabs" role="group" aria-label="Filter by lane">
<button class="active" data-lane="all" aria-pressed="true">All</button><button data-lane="now" aria-pressed="false">Now</button><button data-lane="next" aria-pressed="false">Next</button><button data-lane="later" aria-pressed="false">Later</button><button data-lane="cut" aria-pressed="false">Cut</button>
</div>
<select id="quadrant" aria-label="Filter by quadrant"><option value="all">All quadrants</option><option value="quick">Quick win</option><option value="strategic">Strategic investment</option><option value="fill">Nice to have</option><option value="avoid">High effort / low value</option><option value="unassessed">Effort to confirm</option></select>
<button id="detailsButton">Expand details</button><button id="reset">Reset</button><button id="print">Print roadmap</button>
</section>
<p id="status" role="status" aria-live="polite"></p>
<div class="board">
<section class="lane" data-section="now" style="--lane:var(--cyan)"><header><div><h2>NOW</h2><p class="muted">Current 3-week sprint</p></div><span class="count"></span></header><div class="cards"></div></section>
<section class="lane" data-section="next" style="--lane:var(--accent)"><header><div><h2>NEXT</h2><p class="muted">Following 1–2 sprints</p></div><span class="count"></span></header><div class="cards"></div></section>
<section class="lane" data-section="later" style="--lane:var(--amber)"><header><div><h2>LATER</h2><p class="muted">Backlog</p></div><span class="count"></span></header><div class="cards"></div></section>
</div>
<section class="legend"><h2>Quadrant Guide</h2><div class="legend-items">
<span class="legend-item"><span class="badge quick">Quick win</span> High value, low effort</span>
<span class="legend-item"><span class="badge strategic">Strategic investment</span> High value, high effort</span>
<span class="legend-item"><span class="badge fill">Nice to have</span> Lower immediate value, low effort</span>
<span class="legend-item"><span class="badge avoid">High effort / low value</span> Lower immediate value, high effort</span>
<span class="legend-item"><span class="badge unassessed">Effort to confirm</span> Assessment pending</span>
</div><p class="muted">Value reflects the immediate discovery goal. Effort is marked pending where no estimate was provided.</p></section>
<section class="cut" data-section="cut"><header class="cut-header"><div><h2>Cut List</h2><p class="muted">Features excluded from the current roadmap.</p></div><span class="count"></span></header><div class="cards cut-grid"></div></section>
</main>
<script>
const features=[
["A1","now","Spotlight Curated Rail","quick","High","Low","Immediately provides curated films and improves discovery with low effort."],
["A4","now","Mood-Based Entry Point","quick","High","Low","Narrows the selection based on the viewer’s mood and is easy to implement."],
["A2","next","Why You’ll Love This Label","unassessed","Supporting","To confirm","Helps viewers find content they may love using their viewing patterns. It adds value but does not directly drive the primary goal."],
["A5","next","Personalized Spotlight Queue","strategic","High","High","The most important long-term feature. It suggests films using shared preferences, mood, and behavior patterns, but requires substantial effort."],
["A9","next","Advanced Filter Engine","avoid","Lower immediate value","High","Helps viewers narrow films by time period and language. It does not directly address the immediate need and requires greater effort."],
["A3","later","Hidden Gem Badge","unassessed","Supporting","To confirm","Helps viewers discover overlooked films and adds curation, while remaining outside the primary goal."],
["A6","later","Spotlight Digest Email","fill","Lower immediate value","Low","An easy to implement addition that offers a convenient digest. It does not directly resolve the core discovery problem."],
["A7","later","Curator Profiles","fill","Lower immediate value","Low","Adds context about the people behind the selections. It is easy to implement and has limited impact on the immediate discovery goal."],
["A8","cut","Watch Party (Spotlight)","avoid","Lower immediate value","High","A nice to have feature that does not address current product needs and requires a high level of effort."],
["A10","cut","Offline Download (Spotlight)","avoid","Lower immediate value","High","A nice to have feature that does not address current product needs and requires a high level of effort."]
];
const names={quick:"Quick win",strategic:"Strategic investment",fill:"Nice to have",avoid:"High effort / low value",unassessed:"Effort to confirm"};
const cards=[];
for(const [id,lane,name,q,value,effort,rationale] of features){
 const card=document.createElement("article");card.className="feature";card.dataset.lane=lane;card.dataset.q=q;card.dataset.search=[id,name,rationale,names[q],value,effort].join(" ").toLowerCase();
 const top=document.createElement("div");top.className="card-top";
 const label=document.createElement("span");label.className="id";label.textContent=id;
 const badge=document.createElement("span");badge.className="badge "+q;badge.textContent=names[q];top.append(label,badge);
 const title=document.createElement("h3");title.textContent=name;
 const text=document.createElement("p");text.textContent=rationale;
 const details=document.createElement("details");const summary=document.createElement("summary");summary.textContent="Priority assessment";details.append(summary);
 for(const line of ["Value · "+value,"Effort · "+effort]){const p=document.createElement("p");p.textContent=line;details.append(p)}
 card.append(top,title,text,details);document.querySelector('[data-section="'+lane+'"] .cards').append(card);cards.push(card);
}
let lane="all",expanded=false;
const search=document.getElementById("search"),quadrant=document.getElementById("quadrant");
function update(){
 let total=0;
 cards.forEach(c=>{c.hidden=!( (lane==="all"||c.dataset.lane===lane)&&(quadrant.value==="all"||c.dataset.q===quadrant.value)&&c.dataset.search.includes(search.value.trim().toLowerCase()));if(!c.hidden)total++});
 document.querySelectorAll("[data-section]").forEach(s=>{const n=cards.filter(c=>c.dataset.lane===s.dataset.section&&!c.hidden).length;s.hidden=lane!=="all"&&lane!==s.dataset.section;s.querySelector(".count").textContent=n;let empty=s.querySelector(".empty");if(!empty){empty=document.createElement("p");empty.className="empty";empty.textContent="No matching features.";s.querySelector(".cards").append(empty)}empty.hidden=n!==0});
 document.querySelectorAll("[data-lane]").forEach(b=>{const active=b.dataset.lane===lane;b.classList.toggle("active",active);b.setAttribute("aria-pressed",String(active))});
 document.querySelector(".board").hidden=lane==="cut";
 document.querySelector(".board").style.gridTemplateColumns=lane!=="all"?"1fr":"";
 document.getElementById("status").textContent="Showing "+total+" of "+cards.length+" features";
}
function setExpanded(v){expanded=v;cards.forEach(c=>c.querySelector("details").open=v);document.getElementById("detailsButton").textContent=v?"Collapse details":"Expand details"}
document.querySelectorAll("[data-lane]").forEach(b=>b.addEventListener("click",()=>{lane=b.dataset.lane;update()}));
search.addEventListener("input",update);quadrant.addEventListener("change",update);
document.getElementById("detailsButton").onclick=()=>setExpanded(!expanded);
document.getElementById("reset").onclick=()=>{lane="all";search.value="";quadrant.value="all";setExpanded(false);update()};
document.getElementById("print").onclick=()=>window.print();
update();
</script>
</body>
</html>
