

<style>
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body { font-family: var(--font-sans, sans-serif); }
  .wrap { padding: 1rem 0; width: 100%; overflow-x: auto; }
  .controls { display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 1rem; align-items: center; }
  .controls label { font-size: 12px; color: var(--color-text-secondary); }
  .controls select, .controls input[type=text] { font-size: 12px; padding: 4px 8px; border-radius: var(--border-radius-md); border: 0.5px solid var(--color-border-secondary); background: var(--color-background-primary); color: var(--color-text-primary); }
  .legend { display: flex; flex-wrap: wrap; gap: 10px; margin-bottom: 1rem; }
  .leg-item { display: flex; align-items: center; gap: 5px; font-size: 11px; color: var(--color-text-secondary); }
  .leg-swatch { width: 12px; height: 12px; border-radius: 2px; flex-shrink: 0; }
  .gantt-outer { width: 100%; overflow-x: auto; }
  table.gantt { border-collapse: collapse; min-width: 900px; width: 100%; }
  table.gantt th { font-size: 10px; font-weight: 500; color: var(--color-text-secondary); border-bottom: 0.5px solid var(--color-border-tertiary); padding: 2px 4px; text-align: center; white-space: nowrap; }
  table.gantt td { padding: 0; height: 26px; border-right: 0.5px solid var(--color-border-tertiary); border-bottom: 0.5px solid var(--color-border-tertiary); position: relative; min-width: 28px; }
  td.school-label { font-size: 11px; font-weight: 500; color: var(--color-text-primary); white-space: nowrap; padding: 2px 8px 2px 4px; min-width: 100px; position: sticky; left: 0; background: var(--color-background-primary); z-index: 2; border-right: 1px solid var(--color-border-secondary); }
  .cell-inner { position: absolute; inset: 1px 1px 1px 1px; border-radius: 3px; display: flex; align-items: center; justify-content: center; font-size: 9px; font-weight: 500; overflow: hidden; cursor: default; }
  .overlap-flag { position: absolute; top: 1px; right: 2px; width: 5px; height: 5px; background: #E24B4A; border-radius: 50%; z-index: 3; }
  .tooltip { position: fixed; background: var(--color-background-primary); border: 0.5px solid var(--color-border-secondary); border-radius: var(--border-radius-md); padding: 6px 10px; font-size: 11px; color: var(--color-text-primary); max-width: 220px; z-index: 999; pointer-events: none; display: none; line-height: 1.5; box-shadow: 0 2px 8px rgba(0,0,0,0.12); }
  .wknd { background: var(--color-background-secondary); }
  .month-header { font-size: 11px; font-weight: 500; color: var(--color-text-primary); text-align: center; border-bottom: 0.5px solid var(--color-border-secondary); padding: 3px 0; background: var(--color-background-secondary); }
  .edit-panel { margin-top: 1.5rem; border-top: 0.5px solid var(--color-border-tertiary); padding-top: 1rem; }
  .edit-panel h3 { font-size: 13px; font-weight: 500; margin-bottom: 0.75rem; color: var(--color-text-primary); }
  .edit-form { display: flex; flex-wrap: wrap; gap: 8px; align-items: flex-end; }
  .edit-form label { font-size: 11px; color: var(--color-text-secondary); display: flex; flex-direction: column; gap: 3px; }
  .edit-form input, .edit-form select { font-size: 12px; padding: 4px 8px; border-radius: var(--border-radius-md); border: 0.5px solid var(--color-border-secondary); background: var(--color-background-primary); color: var(--color-text-primary); }
  .edit-form button { font-size: 12px; padding: 5px 12px; border-radius: var(--border-radius-md); border: 0.5px solid var(--color-border-secondary); background: var(--color-background-primary); color: var(--color-text-primary); cursor: pointer; }
  .edit-form button:hover { background: var(--color-background-secondary); }
  .events-list { margin-top: 1rem; max-height: 160px; overflow-y: auto; border: 0.5px solid var(--color-border-tertiary); border-radius: var(--border-radius-md); }
  .event-row { display: flex; align-items: center; gap: 8px; padding: 4px 8px; font-size: 11px; border-bottom: 0.5px solid var(--color-border-tertiary); }
  .event-row:last-child { border-bottom: none; }
  .event-row button { margin-left: auto; font-size: 10px; padding: 2px 6px; border-radius: 3px; border: 0.5px solid var(--color-border-tertiary); background: transparent; color: var(--color-text-secondary); cursor: pointer; }
  .event-row button:hover { background: var(--color-background-danger); color: var(--color-text-danger); }
  .filter-row { display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 0.75rem; align-items: center; }
  .filter-row label { font-size: 12px; color: var(--color-text-secondary); }
</style>

<div class="wrap">
  <div class="legend" id="legend"></div>
  <div class="filter-row">
    <label>Filter event type:</label>
    <select id="typeFilter" onchange="renderGantt()">
      <option value="all">All events</option>
      <option value="NO_SCHOOL">No school days</option>
      <option value="PD">PD / Early dismissal</option>
      <option value="FAMILIA">Familia events</option>
      <option value="CONF">Parent / Teacher conferences</option>
      <option value="OUTING">Outings</option>
      <option value="SCHOOL_DAY">School in session</option>
    </select>
    <label style="margin-left:12px;">Highlight overlaps: <input type="checkbox" id="showOverlap" checked onchange="renderGantt()"></label>
    <label style="margin-left:12px;">Search: <input type="text" id="searchBox" placeholder="keyword..." oninput="renderGantt()" style="width:140px;"></label>
  </div>
  <div class="gantt-outer">
    <table class="gantt" id="ganttTable"></table>
  </div>
  <div id="tooltip" class="tooltip"></div>

  <div class="edit-panel">
    <h3>Add or remove events</h3>
    <div class="edit-form">
      <label>School
        <select id="eSchool">
          <option value="ALL">All schools</option>
          <option value="Ardmore/Bebe">Ardmore / Bebe</option>
          <option value="Fairmount">Fairmount</option>
          <option value="Passyunk">Passyunk</option>
          <option value="Poplar">Poplar</option>
          <option value="Spring House">Spring House</option>
          <option value="Fort Worth">Fort Worth</option>
        </select>
      </label>
      <label>Date (YYYY-MM-DD)
        <input type="date" id="eDate" min="2026-09-01" max="2027-08-31">
      </label>
      <label>Type
        <select id="eType">
          <option value="NO_SCHOOL">No school</option>
          <option value="PD">PD / Early dismissal</option>
          <option value="FAMILIA">Familia event</option>
          <option value="CONF">Parent/Teacher conf.</option>
          <option value="OUTING">Outing / Field trip</option>
          <option value="SCHOOL_DAY">School day note</option>
        </select>
      </label>
      <label>Label
        <input type="text" id="eLabel" placeholder="Event description" style="width:180px;">
      </label>
      <button onclick="addEvent()">Add event</button>
    </div>
    <div class="events-list" id="eventsList"></div>
  </div>
</div>

<script>
const COLORS = {
  NO_SCHOOL:   { bg:'#F09595', text:'#791F1F', label:'No school' },
  PD:          { bg:'#FAC775', text:'#633806', label:'PD / Early dismissal' },
  FAMILIA:     { bg:'#B5D4F4', text:'#0C447C', label:'Familia event' },
  CONF:        { bg:'#AFA9EC', text:'#3C3489', label:'Parent / Teacher conf.' },
  OUTING:      { bg:'#9FE1CB', text:'#085041', label:'Outing / Field trip' },
  SCHOOL_DAY:  { bg:'#C0DD97', text:'#27500A', label:'School in session' },
  WEEKEND:     { bg:'transparent', text:'#888', label:'Weekend' },
};

const SCHOOLS = ['Ardmore/Bebe','Fairmount','Passyunk','Poplar','Spring House','Fort Worth'];

function d(y,m,day){ return new Date(y,m-1,day); }
function dateKey(dt){ return dt.toISOString().slice(0,10); }

function range(start,end){
  let out=[], cur=new Date(start);
  const e=new Date(end);
  while(cur<=e){ out.push(dateKey(cur)); cur.setDate(cur.getDate()+1); }
  return out;
}

let events = [];

function mkEvent(schools, dates, type, label){
  (Array.isArray(dates)?dates:[dates]).forEach(dt=>{
    (Array.isArray(schools)?schools:SCHOOLS).forEach(sc=>{
      events.push({school:sc, date:dt, type, label});
    });
  });
}

function mkRange(schools, start, end, type, label){
  range(d(...start), d(...end)).forEach(dt=>{
    (Array.isArray(schools)?schools:SCHOOLS).forEach(sc=>{
      events.push({school:sc, date:dt, type, label});
    });
  });
}

(function initEvents(){
  const ALL = SCHOOLS;
  const AB = ['Ardmore/Bebe'];
  const FM = ['Fairmount'];
  const PA = ['Passyunk'];
  const PO = ['Poplar'];
  const SH = ['Spring House'];
  const FW = ['Fort Worth'];
  const PA_PO = ['Passyunk','Poplar'];

  mkEvent(ALL,'2026-09-07','NO_SCHOOL','No school - Labor Day');
  mkEvent([...ALL.filter(s=>s!=='Fort Worth')],'2026-09-21','NO_SCHOOL','No school - Yom Kippur');
  mkRange(ALL.filter(s=>s!=='Fort Worth'),[2026,9,1],[2026,9,1],'SCHOOL_DAY','First day of school');
  mkRange(FW,[2026,8,10],[2026,8,10],'SCHOOL_DAY','First day of school (Fort Worth)');

  mkEvent(ALL.filter(s=>s!=='Fort Worth'),'2026-09-08','FAMILIA','Familia event - Grandparents Day');
  mkEvent(AB,'2026-09-25','FAMILIA','Fiesta de la Hispanidad');
  mkEvent(SH,'2026-09-25','FAMILIA','Fiesta de la Hispanidad');
  mkEvent(FM,'2026-10-02','FAMILIA','Fiesta de la Hispanidad');
  mkEvent(PO,'2026-10-02','FAMILIA','Fiesta de la Hispanidad');
  mkEvent(PA,'2026-10-16','FAMILIA',"Passyunk's First Birthday");

  mkEvent(ALL,'2026-10-30','FAMILIA','Familia event - Halloween Parade');
  mkEvent(ALL.filter(s=>s!=='Fort Worth'),'2026-11-24','FAMILIA','Familia event - Thanksgiving');
  mkRange(ALL.filter(s=>s!=='Fort Worth'),[2026,11,25],[2026,11,27],'NO_SCHOOL','No school - Thanksgiving');
  mkEvent(FW,[...range(d(2026,11,23),d(2026,11,24))],'FAMILIA','Thanksgiving Familia Event (FW)');
  mkRange(FW,[2026,11,25],[2026,11,27],'NO_SCHOOL','No school - Thanksgiving (FW)');

  mkEvent(AB,'2026-11,6','PD','PD - Early dismissal 12pm');
  mkEvent(AB,'2026-11-06','PD','PD - Early dismissal 12pm');
  mkEvent(SH,'2026-11-06','PD','PD - Early dismissal 3pm');
  mkEvent(FM,'2026-10-23','PD','PD - Early dismissal 12pm');
  mkEvent(PO,'2026-10-23','PD','PD - Early dismissal 12pm');
  mkEvent(PA,'2026-10-23','PD','PD - Early dismissal 12pm');
  mkEvent(FW,'2026-10-23','PD','PD - Early dismissal 12pm');

  mkRange(AB,[2026,11,16],[2026,11,20],'CONF','Parent / Teacher Conferences');
  mkRange(FM,[2026,11,9],[2026,11,13],'CONF','Parent / Teacher Conferences');
  mkRange(PA,[2026,11,16],[2026,11,20],'CONF','Parent / Teacher Conferences');
  mkRange(PO,[2026,11,9],[2026,11,20],'CONF','Parent / Teacher Conferences');
  mkRange(FW,[2026,11,9],[2026,11,13],'CONF','Parent / Teacher Conferences');

  mkRange(ALL.filter(s=>s!=='Fort Worth'),[2026,12,21],[2026,12,31],'NO_SCHOOL','No school - Winter Break');
  mkRange(FW,[2026,12,21],[2026,12,31],'NO_SCHOOL','No school - Winter Break');
  mkRange(ALL.filter(s=>s!=='Fort Worth'),[2027,1,1],[2027,1,3],'NO_SCHOOL','No school - Winter Break');
  mkEvent(ALL.filter(s=>s!=='Fort Worth'),'2026-12-18','SCHOOL_DAY','Last day before Winter Break');
  mkEvent(FW,'2026-12-18','SCHOOL_DAY','Last day - Fall semester (FW)');
  mkRange(FW,[2027,1,1],[2027,1,3],'NO_SCHOOL','No school - Winter Break (FW)');

  mkEvent(ALL,'2027-01-18','NO_SCHOOL','No school - MLK Day');
  mkEvent(ALL,'2027-02-15','NO_SCHOOL','No school - Presidents Day');
  mkEvent(ALL,'2027-05-31','NO_SCHOOL','No school - Memorial Day');

  mkEvent(AB,'2027-02-02','FAMILIA','Renewal forms / deposit due');
  mkEvent(SH,'2027-02-02','FAMILIA','Renewal forms / deposit due');

  mkRange(AB,[2027,3,22],[2027,3,26],'NO_SCHOOL','No school - Spring Break');
  mkRange(FM,[2027,3,22],[2027,3,26],'NO_SCHOOL','No school - Spring Break');
  mkRange(PA,[2027,3,22],[2027,3,26],'NO_SCHOOL','No school - Spring Break');
  mkRange(PO,[2027,3,22],[2027,3,26],'NO_SCHOOL','No school - Spring Break');
  mkRange(SH,[2027,3,22],[2027,3,26],'NO_SCHOOL','No school - Spring Break');
  mkRange(FW,[2027,2,15],[2027,2,19],'NO_SCHOOL','No school - Spring Break (FW)');

  mkRange(AB,[2027,5,10],[2027,5,21],'CONF','Parent / Teacher Conferences');
  mkRange(FM,[2027,5,17],[2027,5,21],'CONF','Parent / Teacher Conferences');
  mkRange(PA,[2027,5,10],[2027,5,14],'CONF','Parent / Teacher Conferences');
  mkRange(PO,[2027,5,17],[2027,5,28],'CONF','Parent / Teacher Conferences');
  mkRange(SH,[2027,5,10],[2027,5,21],'CONF','Parent / Teacher Conferences');
  mkRange(FW,[2027,4,12],[2027,4,16],'CONF','Parent / Teacher Conferences (FW)');

  mkRange(ALL.filter(s=>s!=='Fort Worth'),[2027,7,1],[2027,7,5],'NO_SCHOOL','No school - Summer Break begins');
  mkEvent(ALL.filter(s=>s!=='Fort Worth'),'2027-06-30','SCHOOL_DAY','Last day before Summer Break');
  mkRange(ALL.filter(s=>s!=='Fort Worth'),[2027,8,27],[2027,8,30],'NO_SCHOOL','Teacher PD - No school');
  mkEvent(ALL.filter(s=>s!=='Fort Worth'),'2027-08-31','NO_SCHOOL','No school - Open House');
  mkRange(FW,[2027,6,30],[2027,7,1],'NO_SCHOOL','No school - Summer Break (FW)');

  mkEvent(AB,'2027-01-19','FAMILIA','Familia Activity - Service Day');
  mkEvent(FM,'2027-01-19','FAMILIA','Familia Activity - Service Day');
  mkEvent(PA,'2027-01-15','FAMILIA','Familia Event - MLK Service');
  mkEvent(SH,'2027-01-19','FAMILIA','Familia Activity - Service Day');

  mkEvent(AB,'2027-02-11','FAMILIA','Familia Event - Valentine\'s Day');
  mkEvent(FM,'2027-02-11','FAMILIA','Familia Event - Valentine\'s Day');
  mkEvent(PA,'2027-02-11','FAMILIA','Familia Event - Valentine\'s Day');
  mkEvent(PO,'2027-02-11','FAMILIA','Familia Event - Valentine\'s Day');
  mkEvent(SH,'2027-02-11','FAMILIA','Familia Event - Valentine\'s Day');

  mkEvent(AB,'2027-04-22','FAMILIA','Earth Day Familia Activity');
  mkEvent(FM,'2027-04-22','FAMILIA','Earth Day Familia Activity');
  mkEvent(PA,'2027-04-22','FAMILIA','Familia Event - Earth Day');
  mkEvent(PO,'2027-04-22','FAMILIA','Familia Activity - Earth Day');
  mkEvent(SH,'2027-04-22','FAMILIA','Familia Event - Earth Day');
  mkEvent(FW,'2027-04-21','FAMILIA','Earth Day Familia Activity (FW)');

  mkEvent(PA,'2026-10-10','OUTING','Field Trip');
  mkEvent(PA,'2027-04-10','OUTING','Field Trip');
  mkEvent(AB,'2026-10-03','OUTING','Pumpkin Patch - Family Outing');
  mkEvent(FM,'2026-11-07','OUTING','Familia Outing');
  mkEvent(PO,'2026-11-07','OUTING','Family Outing');
  mkEvent(SH,'2026-11-15','OUTING','Familia Outing');
  mkEvent(AB,'2027-04-17','OUTING','Family Outing');
  mkEvent(SH,'2027-04-10','OUTING','Familia Outing');
  mkEvent(FW,'2027-04-24','OUTING','Spring Carnival (FW)');

  mkEvent(AB,'2026-12-04','FAMILIA','Pajama Day / CHOP Movie Night');
  mkEvent(FM,'2026-12-04','FAMILIA','Pajama Day supporting CHOP');
  mkEvent(PA,'2026-12-04','FAMILIA','Pajama Day supporting CHOP');
  mkEvent(PO,'2026-12-04','FAMILIA','Pajama Day supporting CHOP');
  mkEvent(SH,'2026-12-04','FAMILIA','Pajama Day supporting CHOP');
  mkEvent(FW,'2027-04-28','FAMILIA','Cape Day supporting Children\'s Health (FW)');

  mkEvent(ALL.filter(s=>s!=='Fort Worth'),'2027-06-18','FAMILIA','Juneteenth Familia Event');
  mkEvent(FW,'2027-06-18','FAMILIA','Juneteenth Familia Activity (FW)');
  mkEvent(ALL.filter(s=>s!=='Fort Worth'),'2027-06-25','FAMILIA','Adios Fiesta');
  mkEvent(FW,'2027-05-21','FAMILIA','Pre-K Graduation (FW)');

  mkEvent(FW,'2026-10-30','FAMILIA','Halloween Familia Event (FW)');
  mkEvent(FW,'2026-09-11','FAMILIA','Donuts with Abuelos (FW)');
  mkEvent(FW,'2026-12-15','FAMILIA','Christmas Fiesta (FW)');
  mkEvent(FW,'2026-12-17','FAMILIA','Christmas Fiesta (FW)');
  mkEvent(FW,'2027-01-15','FAMILIA','Rodeo Day (FW)');
  mkEvent(FW,'2027-02-12','FAMILIA','Valentine\'s and Book Giving Day (FW)');
  mkEvent(FW,'2027-05-07','FAMILIA','Muffins with Mama (FW)');
  mkEvent(FW,'2027-06-11','PD','PD - Early dismissal (FW)');

  mkEvent(SH,'2026-11-03','FAMILIA','Mi Casita Spring House Anniversary');
  mkEvent(PO,'2027-03-11','FAMILIA','Mi Casita Birthday Familia Activity');
  mkEvent(FM,'2027-03-19','FAMILIA','Familia Activity - Mi Casita Birthday');

  mkRange(SH,[2026,12,1],[2026,12,11],'CONF','Parent / Teacher Conferences');
  mkRange(FM,[2026,12,14],[2026,12,18],'FAMILIA','Winter Spirit Week');
  mkRange(PO,[2026,12,14],[2026,12,18],'FAMILIA','Winter Spirit Week');
  mkRange(SH,[2026,12,14],[2026,12,18],'FAMILIA','Spirit Week');
})();

let userEvents = [];

function addEvent(){
  const sc = document.getElementById('eSchool').value;
  const dt = document.getElementById('eDate').value;
  const tp = document.getElementById('eType').value;
  const lb = document.getElementById('eLabel').value.trim();
  if(!dt || !lb){ alert('Please fill in date and label.'); return; }
  const schools = sc==='ALL' ? SCHOOLS : [sc];
  schools.forEach(s=>{ userEvents.push({school:s, date:dt, type:tp, label:lb, user:true}); });
  document.getElementById('eLabel').value='';
  renderEventsList();
  renderGantt();
}

function removeUserEvent(idx){
  userEvents.splice(idx,1);
  renderEventsList();
  renderGantt();
}

function renderEventsList(){
  const el=document.getElementById('eventsList');
  if(userEvents.length===0){ el.innerHTML='<div class="event-row" style="color:var(--color-text-secondary);font-style:italic;">No custom events added yet.</div>'; return; }
  el.innerHTML = userEvents.map((ev,i)=>`
    <div class="event-row">
      <span class="leg-swatch" style="background:${COLORS[ev.type].bg};"></span>
      <span>${ev.date}</span>
      <span style="color:var(--color-text-secondary);">${ev.school}</span>
      <span>${ev.label}</span>
      <button onclick="removeUserEvent(${i})">Remove</button>
    </div>
  `).join('');
}

function buildMonths(){
  const months=[];
  for(let m=9;m<=12;m++) months.push({y:2026,m});
  for(let m=1;m<=8;m++) months.push({y:2027,m});
  return months;
}

const MONTH_NAMES=['Jan','Feb','Mar','Apr','May','Jun','Jul','Aug','Sep','Oct','Nov','Dec'];

function getDays(){
  const months=buildMonths();
  const days=[];
  months.forEach(({y,m})=>{
    const daysInMonth=new Date(y,m,0).getDate();
    for(let d2=1;d2<=daysInMonth;d2++){
      days.push({dt:new Date(y,m-1,d2),key:dateKey(new Date(y,m-1,d2)),y,m,d:d2});
    }
  });
  return days;
}

function renderGantt(){
  const typeFilter=document.getElementById('typeFilter').value;
  const showOverlap=document.getElementById('showOverlap').checked;
  const search=document.getElementById('searchBox').value.toLowerCase();

  const allEvents=[...events,...userEvents];
  const days=getDays();

  const eventMap={};
  allEvents.forEach(ev=>{
    const k=ev.school+'|'+ev.date;
    if(!eventMap[k]) eventMap[k]=[];
    eventMap[k].push(ev);
  });

  const overlapMap={};
  days.forEach(({key})=>{
    const types=new Set();
    let count=0;
    SCHOOLS.forEach(sc=>{
      const evs=eventMap[sc+'|'+key]||[];
      evs.forEach(ev=>{ types.add(ev.type); count++; });
    });
    const totalSchoolsWithEvent=SCHOOLS.filter(sc=>(eventMap[sc+'|'+key]||[]).length>0).length;
    overlapMap[key]={ hasOverlap: totalSchoolsWithEvent>=2 && types.size>=1, count: totalSchoolsWithEvent };
  });

  const table=document.getElementById('ganttTable');
  let html='<thead>';

  const months=buildMonths();
  const monthCols={};
  days.forEach(({y,m})=>{ const mk=y+'-'+m; if(!monthCols[mk]) monthCols[mk]=0; monthCols[mk]++; });

  html+='<tr><th style="position:sticky;left:0;background:var(--color-background-primary);z-index:3;min-width:100px;"></th>';
  months.forEach(({y,m})=>{
    const mk=y+'-'+m;
    const cols=monthCols[mk]||0;
    html+=`<th colspan="${cols}" class="month-header">${MONTH_NAMES[m-1]} ${y}</th>`;
  });
  html+='</tr>';

  html+='<tr><th style="position:sticky;left:0;background:var(--color-background-primary);z-index:3;font-size:9px;"></th>';
  days.forEach(({d,dt})=>{
    const dow=dt.getDay();
    const isWknd=dow===0||dow===6;
    html+=`<th style="font-size:9px;${isWknd?'color:#aaa;':''}">${d}</th>`;
  });
  html+='</tr></thead><tbody>';

  SCHOOLS.forEach(school=>{
    html+=`<tr><td class="school-label">${school}</td>`;
    days.forEach(({key,dt})=>{
      const dow=dt.getDay();
      const isWknd=dow===0||dow===6;
      const evs=(eventMap[school+'|'+key]||[]);
      const filteredEvs=typeFilter==='all'?evs:evs.filter(e=>e.type===typeFilter);
      const searchMatch=search?evs.some(e=>e.label.toLowerCase().includes(search)):true;
      const isOverlap=showOverlap&&overlapMap[key]&&overlapMap[key].hasOverlap&&evs.length>0;
      const displayEvs=searchMatch?filteredEvs:[];

      let cellStyle=isWknd?'background:var(--color-background-secondary);':'';
      let inner='';
      let tip='';

      if(displayEvs.length>0){
        const ev=displayEvs[0];
        const c=COLORS[ev.type];
        inner=`<div class="cell-inner" style="background:${c.bg};color:${c.text};" title="">${displayEvs.length>1?displayEvs.length:''}</div>`;
        tip=`<b>${school}</b><br>${key}<br>${displayEvs.map(e=>`<span style="display:inline-block;width:8px;height:8px;border-radius:2px;background:${COLORS[e.type].bg};margin-right:3px;"></span>${e.label}`).join('<br>')}`;
      } else if(!searchMatch && evs.length>0){
        inner='';
      }

      const overlapDot=(showOverlap&&overlapMap[key]&&overlapMap[key].hasOverlap&&evs.length>0&&!isWknd)?
        `<div class="overlap-flag" title="Overlaps with ${overlapMap[key].count} schools"></div>`:'';

      html+=`<td style="${cellStyle}" data-tip="${encodeURIComponent(tip)}">${inner}${overlapDot}</td>`;
    });
    html+='</tr>';
  });

  html+='</tbody>';
  table.innerHTML=html;

  table.querySelectorAll('td[data-tip]').forEach(td=>{
    td.addEventListener('mousemove',e=>{
      const tip=document.getElementById('tooltip');
      const txt=decodeURIComponent(td.getAttribute('data-tip'));
      if(!txt){tip.style.display='none';return;}
      tip.innerHTML=txt;
      tip.style.display='block';
      tip.style.left=(e.clientX+12)+'px';
      tip.style.top=(e.clientY+12)+'px';
    });
    td.addEventListener('mouseleave',()=>{
      document.getElementById('tooltip').style.display='none';
    });
  });

  renderEventsList();
}

function buildLegend(){
  const leg=document.getElementById('legend');
  let html='';
  Object.entries(COLORS).forEach(([k,v])=>{
    if(k==='WEEKEND') return;
    html+=`<div class="leg-item"><div class="leg-swatch" style="background:${v.bg};"></div>${v.label}</div>`;
  });
  html+=`<div class="leg-item"><div class="leg-swatch" style="background:#E24B4A;border-radius:50%;width:8px;height:8px;margin:2px;"></div>Overlap across schools</div>`;
  leg.innerHTML=html;
}

buildLegend();
renderGantt();
renderEventsList();
</script>
