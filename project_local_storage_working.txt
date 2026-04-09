import { useState, useEffect, useRef } from "react";
import { Scanner } from '@yudiel/react-qr-scanner';

// ═══════════════════════════════════════════════════════
//  SEED DATA
// ═══════════════════════════════════════════════════════
const TEACHERS = [
  { id:"T01", name:"Prof. Anil Sharma", email:"sharma@hitam.org", password:"teacher123" },
  { id:"T02", name:"Prof. Meena Verma", email:"verma@hitam.org",  password:"teacher123" },
];

const SUBJECTS_SEED = [
  { id:"CS301", name:"Data Structures",     code:"CS301", section:"CSM-A" },
  { id:"CS302", name:"Database Management", code:"CS302", section:"CSM-A" },
  { id:"CS303", name:"Computer Networks",   code:"CS303", section:"CSM-B" },
];

const STUDENTS_SEED = [
  { id:"21CS01",  name:"Rahul Sharma",  roll:"21CS01",  section:"CSM-A", subjects:["CS301","CS302"], att:{CS301:{p:18,t:22},CS302:{p:20,t:20},CS303:{p:0,t:0}} },
  { id:"21CS02",  name:"Priya Singh",   roll:"21CS02",  section:"CSM-A", subjects:["CS301","CS302"], att:{CS301:{p:15,t:22},CS302:{p:18,t:20},CS303:{p:0,t:0}} },
  { id:"21CS03",  name:"Amit Verma",    roll:"21CS03",  section:"CSM-A", subjects:["CS301","CS302"], att:{CS301:{p:20,t:22},CS302:{p:19,t:20},CS303:{p:0,t:0}} },
  { id:"21CS04",  name:"Neha Gupta",    roll:"21CS04",  section:"CSM-A", subjects:["CS301","CS302"], att:{CS301:{p:12,t:22},CS302:{p:14,t:20},CS303:{p:0,t:0}} },
  { id:"21CS05",  name:"Rohan Mehta",   roll:"21CS05",  section:"CSM-A", subjects:["CS301","CS302"], att:{CS301:{p:22,t:22},CS302:{p:20,t:20},CS303:{p:0,t:0}} },
  { id:"21CSB01", name:"Arun Kumar",    roll:"21CSB01", section:"CSM-B", subjects:["CS303"],          att:{CS301:{p:0,t:0},CS302:{p:0,t:0},CS303:{p:14,t:18}} },
  { id:"21CSB02", name:"Divya Menon",   roll:"21CSB02", section:"CSM-B", subjects:["CS303"],          att:{CS301:{p:0,t:0},CS302:{p:0,t:0},CS303:{p:10,t:18}} },
];

const INITIAL_DB = {
  students: STUDENTS_SEED,
  sessions: {},
  subjects: SUBJECTS_SEED,
  qrSecs: 30
};

// ═══════════════════════════════════════════════════════
//  HELPERS 
// ═══════════════════════════════════════════════════════
const getElapsedSecs = (start) => Math.floor((Date.now() - start) / 1000);
const getCycle = (start, secs) => Math.floor(getElapsedSecs(start) / secs);
const makeToken  = (sid, start, secs) => `ATT::${sid}::${getCycle(start, secs)}`;

const checkToken = (tok, sid, start, secs) => {
  const cycle = getCycle(start, secs);
  for (let i = -3; i <= 3; i++) {
    if (tok === `ATT::${sid}::${cycle + i}`) return true;
  }
  return false;
};

const getSecsLeft = (start, secs) => secs - (getElapsedSecs(start) % secs);
const todayStr   = () => new Date().toISOString().split("T")[0];
const uid        = () => Math.random().toString(36).slice(2,9);
const pct        = (p,t) => t===0?0:Math.round((p/t)*100);
const attColor   = p => p>=75?"#22c55e":p>=65?"#f59e0b":"#ef4444";

// ═══════════════════════════════════════════════════════
//  GLOBAL STYLES
// ═══════════════════════════════════════════════════════
const GS = `
@import url('https://fonts.googleapis.com/css2?family=Merriweather:wght@700;900&family=DM+Mono:wght@400;500&family=Inter:wght@300;400;500;600;700&display=swap');
:root { --green: #2e7d32; --green-light: #388e3c; --green-mid: #1b5e20; --green-dark: #0f3d12; --green-glow: rgba(46,125,50,.35); --accent: #66bb6a; --gold: #fdd835; --white: #ffffff; --off: #e8f5e9; --muted: #a5d6a7; --bg: #071a08; --bg2: #0b2a0d; --surface: rgba(255,255,255,.04); --border: rgba(255,255,255,.08); --text: #e8f5e9; --subtext: #81c784; }
*{box-sizing:border-box;margin:0;padding:0;}
body,#root{font-family:'Inter',sans-serif;background:var(--bg);color:var(--text);min-height:100vh;}
::-webkit-scrollbar{width:4px;}::-webkit-scrollbar-thumb{background:var(--green-mid);border-radius:2px;}
.serif{font-family:'Merriweather',serif;} .mono{font-family:'DM Mono',monospace;}
@keyframes fadeUp{from{opacity:0;transform:translateY(14px);}to{opacity:1;transform:none;}}
@keyframes popIn{from{opacity:0;transform:scale(.9);}to{opacity:1;transform:scale(1);}}
@keyframes glow{0%,100%{box-shadow:0 0 24px var(--green-glow);}50%{box-shadow:0 0 52px rgba(46,125,50,.55);}}
.fade-up{animation:fadeUp .35s ease both;} .pop-in{animation:popIn .28s cubic-bezier(.34,1.56,.64,1) both;}
.card{background:var(--surface);border:1px solid var(--border);border-radius:16px;backdrop-filter:blur(10px);}
.glass{background:rgba(46,125,50,.08);border:1px solid rgba(46,125,50,.25);border-radius:16px;}
.btn{cursor:pointer;border:none;border-radius:10px;font-family:'Inter',sans-serif;font-weight:600;font-size:13px;transition:all .18s;padding:9px 20px;}
.btn-primary{background:var(--green);color:#fff;} .btn-success{background:#22c55e;color:#000;} .btn-red{background:#ef4444;color:#fff;} .btn-ghost{background:rgba(255,255,255,.06);color:var(--text);border:1px solid var(--border);} .btn-danger{background:rgba(239,68,68,.13);color:#ef4444;border:1px solid rgba(239,68,68,.22);} .btn-edit{background:rgba(46,125,50,.15);color:var(--accent);border:1px solid rgba(46,125,50,.3);}
.input{background:rgba(255,255,255,.05);border:1px solid rgba(46,125,50,.25);border-radius:10px;color:var(--text);font-family:'Inter',sans-serif;font-size:14px;padding:11px 14px;width:100%;outline:none;} .input:focus{border-color:var(--accent);box-shadow:0 0 0 3px rgba(46,125,50,.15);} .input option{background:#0b2a0d;}
.badge{display:inline-block;padding:3px 9px;border-radius:20px;font-size:11px;font-weight:600;letter-spacing:.3px;} .badge-green{background:rgba(34,197,94,.15);color:#22c55e;border:1px solid rgba(34,197,94,.3);} .badge-red{background:rgba(239,68,68,.15);color:#ef4444;border:1px solid rgba(239,68,68,.3);} .badge-emerald{background:rgba(46,125,50,.2);color:var(--accent);border:1px solid rgba(46,125,50,.35);} .badge-gold{background:rgba(253,216,53,.15);color:#fdd835;border:1px solid rgba(253,216,53,.3);}
table{width:100%;border-collapse:collapse;} th{text-align:left;padding:10px 14px;font-size:10px;font-weight:700;color:var(--subtext);border-bottom:1px solid rgba(46,125,50,.18);} td{padding:12px 14px;font-size:13px;border-bottom:1px solid rgba(255,255,255,.04);}
.pbar{height:5px;border-radius:3px;background:rgba(255,255,255,.07);overflow:hidden;} .pfill{height:100%;border-radius:3px;transition:width .6s ease;}
.nav-btn{display:flex;align-items:center;gap:9px;padding:9px 13px;border-radius:10px;border:none;cursor:pointer;width:100%;text-align:left;font-family:'Inter',sans-serif;font-size:13px;font-weight:500;transition:all .18s;}
.modal-bg{position:fixed;inset:0;background:rgba(0,0,0,.88);backdrop-filter:blur(14px);display:flex;align-items:center;justify-content:center;z-index:300;} .modal{background:#0a1e0b;border:1px solid rgba(46,125,50,.25);border-radius:20px;padding:28px;width:100%;max-width:480px;} .confirm-modal{background:#0a1e0b;border:1px solid rgba(239,68,68,.3);border-radius:20px;padding:28px;width:100%;max-width:360px;text-align:center;}
.drag-area{border:2px dashed rgba(46,125,50,.3);border-radius:13px;padding:28px;text-align:center;cursor:pointer;} .tab-btn{padding:8px 18px;border-radius:9px;border:none;cursor:pointer;font-family:'Inter',sans-serif;font-size:13px;font-weight:600;}
.range-track{-webkit-appearance:none;width:100%;height:6px;border-radius:3px;background:rgba(255,255,255,.1);outline:none;} .range-track::-webkit-slider-thumb{-webkit-appearance:none;width:18px;height:18px;border-radius:50%;background:var(--green);cursor:pointer;}
.hitam-stripe{background:linear-gradient(135deg,var(--green-dark) 0%,var(--green) 60%,var(--green-light) 100%);border-bottom:2px solid var(--accent);}
`;

// ═══════════════════════════════════════════════════════
//  SHARED COMPONENTS
// ═══════════════════════════════════════════════════════
function HITAMLogo({ size = 40 }) {
  return (
    <div style={{ width: size, height: size, display: 'flex', alignItems: 'center', justifyContent: 'center', overflow: 'hidden', borderRadius: size / 4 }}>
      <img src="/hitam_logo.jpg" alt="HITAM Logo" style={{ width: '100%', height: '100%', objectFit: 'contain' }} />
    </div>
  );
}

function Ring({ secs, total }) {
  const r=32, c=2*Math.PI*r, arc=(secs/total)*c;
  const color = secs<=Math.floor(total*.25)?"#ef4444":secs<=Math.floor(total*.5)?"#f59e0b":"#66bb6a";
  return (
    <svg width="84" height="84" style={{flexShrink:0}}>
      <circle cx="42" cy="42" r={r} fill="none" stroke="rgba(46,125,50,.2)" strokeWidth="5"/>
      <circle cx="42" cy="42" r={r} fill="none" stroke={color} strokeWidth="5"
        strokeDasharray={`${arc} ${c}`} strokeLinecap="round" transform="rotate(-90 42 42)"
        style={{transition:"stroke-dasharray 1s linear,stroke .3s"}}/>
      <text x="42" y="47" textAnchor="middle" fill={color} fontSize="17" fontWeight="700" fontFamily="DM Mono">{secs}</text>
    </svg>
  );
}

function Avatar({ name, size=34 }) {
  const initials = name.split(" ").map(w=>w[0]).join("").slice(0,2).toUpperCase();
  const colors   = ["#2e7d32","#388e3c","#1b5e20","#43a047","#66bb6a","#81c784"];
  const color    = colors[name.charCodeAt(0)%colors.length];
  return (
    <div style={{width:size,height:size,borderRadius:size/3,background:color+"33",border:`1px solid ${color}66`,
      display:"flex",alignItems:"center",justifyContent:"center",fontSize:size*.35,
      fontWeight:700,color,fontFamily:"Merriweather",flexShrink:0}}>{initials}</div>
  );
}

function Modal({ title, onClose, children }) {
  return (
    <div className="modal-bg" onClick={e=>e.target===e.currentTarget&&onClose()}>
      <div className="modal pop-in">
        <div style={{display:"flex",justifyContent:"space-between",alignItems:"center",marginBottom:22}}>
          <h2 className="serif" style={{fontSize:18,fontWeight:700,color:"#e8f5e9"}}>{title}</h2>
          <button onClick={onClose} style={{background:"none",border:"none",color:"#4a6050",cursor:"pointer",fontSize:24,lineHeight:1}}>×</button>
        </div>
        {children}
      </div>
    </div>
  );
}

function ConfirmDialog({ title, msg, confirmLabel="Delete", onConfirm, onCancel }) {
  return (
    <div className="modal-bg">
      <div className="confirm-modal pop-in">
        <div style={{fontSize:44,marginBottom:14}}>⚠️</div>
        <h3 className="serif" style={{fontSize:17,fontWeight:700,marginBottom:8,color:"#e8f5e9"}}>{title}</h3>
        <p style={{fontSize:13,color:"#64748b",lineHeight:1.6,marginBottom:24}}>{msg}</p>
        <div style={{display:"flex",gap:10}}>
          <button className="btn btn-ghost" style={{flex:1,padding:12}} onClick={onCancel}>Cancel</button>
          <button className="btn btn-red"   style={{flex:1,padding:12}} onClick={onConfirm}>{confirmLabel}</button>
        </div>
      </div>
    </div>
  );
}

function FormField({ label, hint, children }) {
  return (
    <div>
      <label style={{fontSize:11,color:"#81c784",display:"block",marginBottom:6,fontWeight:600,letterSpacing:.4}}>{label}</label>
      {hint&&<div style={{fontSize:11,color:"#2d5a30",marginBottom:6}}>{hint}</div>}
      {children}
    </div>
  );
}

function LoginPage({ onLogin }) {
  const [role,     setRole]     = useState(null);
  const [creds,   setCreds]   = useState({id:"",pw:""});
  const [loading, setLoading] = useState(false);

  const prefill = r => {
    setRole(r);
    setCreds(r==="teacher"?{id:"sharma@hitam.org",pw:"teacher123"}:{id:"21CS01",pw:"21CS01"});
  };

  const submit = () => {
    setLoading(true);
    setTimeout(()=>{ setLoading(false); onLogin({...creds,role}); },600);
  };

  return (
    <div style={{ minHeight: "100vh", display: "flex", alignItems: "center", justifyContent: "center", background: "var(--bg)", position: "relative", overflow: "hidden" }}>
      <style>{GS}</style>
      <div style={{ position: "absolute", top: "-10%", right: "-5%", width: "500px", height: "500px", background: "radial-gradient(circle, rgba(46,125,50,0.15) 0%, transparent 70%)" }}/>
      
      <div className="fade-up" style={{ width: "100%", maxWidth: "1000px", display: "grid", gridTemplateColumns: "1fr 1.1fr", margin: "20px", minHeight: "600px", zIndex: 1, boxShadow: "0 25px 50px -12px rgba(0, 0, 0, 0.5)" }}>
        <div style={{ background: "linear-gradient(165deg, var(--green-dark) 0%, var(--green-mid) 100%)", padding: "60px", display: "flex", flexDirection: "column", justifyContent: "space-between", borderTopLeftRadius: "24px", borderBottomLeftRadius: "24px", position: "relative" }}>
          <div style={{ position: "relative" }}>
            <HITAMLogo size={70}/>
            <div style={{ marginTop: "40px" }}>
              <h1 className="serif" style={{ fontSize: "42px", lineHeight: "1.1", color: "#fff", marginBottom: "20px" }}>Smart <br/> Attendance.</h1>
              <p style={{ color: "var(--muted)", fontSize: "16px", lineHeight: "1.6" }}>The next generation of campus management for HITAM students and faculty.</p>
            </div>
          </div>
          <div style={{ color: "var(--accent)", fontSize: "11px", letterSpacing: "1px", fontWeight: "700" }}>CODE: HITM | NAAC ACCREDITED</div>
        </div>

        <div style={{ background: "rgba(11, 42, 13, 0.8)", backdropFilter: "blur(20px)", padding: "60px", borderTopRightRadius: "24px", borderBottomRightRadius: "24px", border: "1px solid var(--border)", display: "flex", flexDirection: "column", justifyContent: "center" }}>
          {!role ? (
            <div className="pop-in">
              <h2 className="serif" style={{ fontSize: "28px", color: "#fff", marginBottom: "8px" }}>Welcome Back</h2>
              <p style={{ color: "var(--subtext)", fontSize: "14px", marginBottom: "40px" }}>Select your portal to continue</p>
              
              <div style={{ display: "flex", flexDirection: "column", gap: "16px" }}>
                <button className="btn btn-ghost" onClick={() => prefill("teacher")} style={{ height: "80px", justifyContent: "flex-start", padding: "0 24px", display: "flex", alignItems: "center", gap: "20px", borderRadius: '16px' }}>
                  <span style={{ fontSize: "32px" }}>👨‍🏫</span>
                  <div style={{ textAlign: "left" }}>
                    <div style={{ color: "#fff", fontSize: "16px", fontWeight: "600" }}>Faculty Member</div>
                    <div style={{ color: "var(--subtext)", fontSize: "12px" }}>Management Portal</div>
                  </div>
                </button>
                <button className="btn btn-ghost" onClick={() => prefill("student")} style={{ height: "80px", justifyContent: "flex-start", padding: "0 24px", display: "flex", alignItems: "center", gap: "20px", borderRadius: '16px' }}>
                  <span style={{ fontSize: "32px" }}>👨‍🎓</span>
                  <div style={{ textAlign: "left" }}>
                    <div style={{ color: "#fff", fontSize: "16px", fontWeight: "600" }}>Student Portal</div>
                    <div style={{ color: "var(--subtext)", fontSize: "12px" }}>Attendance History</div>
                  </div>
                </button>
              </div>
            </div>
          ) : (
            <div className="pop-in">
              <button onClick={() => { setRole(null); }} style={{ background: "none", border: "none", color: "var(--accent)", cursor: "pointer", marginBottom: "30px", fontWeight: 600 }}>← Back</button>
              <h2 className="serif" style={{ fontSize: "28px", color: "#fff", marginBottom: "8px" }}>{role === "teacher" ? "Faculty Login" : "Student Login"}</h2>
              <p style={{ color: "var(--subtext)", fontSize: "14px", marginBottom: "35px" }}>Please enter your secure credentials.</p>
              
              <div style={{ display: "flex", flexDirection: "column", gap: "20px" }}>
                <FormField label={role === "teacher" ? "EMAIL ADDRESS" : "ROLL NUMBER"}>
                  <input className="input" value={creds.id} onChange={e => setCreds(c => ({ ...c, id: e.target.value }))} />
                </FormField>
                <FormField label="PASSWORD">
                  <input className="input" type="password" value={creds.pw} onChange={e => setCreds(c => ({ ...c, pw: e.target.value }))} />
                </FormField>
                <button className="btn btn-primary" style={{ height: "50px", borderRadius: '12px' }} onClick={submit} disabled={loading}>{loading ? "Verifying..." : "Sign In"}</button>
              </div>
            </div>
          )}
        </div>
      </div>
    </div>
  );
}

function TeacherApp({ user, sessions, students, subjects, qrSecs, updateCloud, onLogout }) {
  const [page, setPage] = useState("home");

  const startSession = subjectId => {
    const sid=`${subjectId}::${todayStr()}::${uid()}`;
    const newSessions = {
      ...sessions,
      [sid]: {
        id:sid,
        subjectId,
        date:todayStr(),
        startTime:new Date().toLocaleTimeString(),
        timestamp: Date.now(),
        status:"active",
        present:[],
        records:{}
      }
    };
    updateCloud({ sessions: newSessions });
    setPage("session::"+sid);
  };

  const endSession = sid => {
    const sess = sessions[sid]; 
    if(!sess) return;
    
    const newStudents = students.map(s => {
      if(!s.subjects.includes(sess.subjectId) || sess.present.includes(s.id)) return s;
      const cur = s.att[sess.subjectId] || {p:0, t:0};
      return {...s, att:{...s.att, [sess.subjectId]: {p:cur.p, t:cur.t+1}}};
    });

    const newSessions = {
      ...sessions,
      [sid]: { ...sess, status:"closed" }
    };

    updateCloud({ students: newStudents, sessions: newSessions });
    setPage("home");
  };

  const activeSessionId = page.startsWith("session::") ? page.replace("session::","") : null;

  const NAV = [
    {id:"home",     icon:"⊟", label:"Dashboard"},
    {id:"sessions",icon:"⊞", label:"Sessions"},
    {id:"manage",   icon:"⊠", label:"Manage"},
    {id:"reports", icon:"⊡", label:"Reports"},
    {id:"settings",icon:"⚙", label:"Settings"},
  ];

  return (
    <div style={{display:"flex",minHeight:"100vh",background:"var(--bg)"}}>
      <style>{GS}</style>
      <aside style={{width:220,background:"rgba(11,42,13,.95)",borderRight:"1px solid rgba(46,125,50,.18)",display:"flex",flexDirection:"column",position:"sticky",top:0,height:"100vh"}}>
        <div className="hitam-stripe" style={{padding:"14px 16px",flexShrink:0}}>
          <div style={{display:"flex",alignItems:"center",gap:10}}>
            <HITAMLogo size={36}/>
            <div>
              <div className="serif" style={{fontSize:13,fontWeight:900,color:"#fff",lineHeight:1.2}}>HITAM</div>
              <div style={{fontSize:9,color:"#a5d6a7",letterSpacing:.5}}>find your path</div>
            </div>
          </div>
          <div style={{marginTop:8,paddingTop:8,borderTop:"1px solid rgba(255,255,255,.1)"}}>
            <div style={{fontSize:10,color:"#a5d6a7"}}>Faculty Portal</div>
            <div style={{fontSize:11,fontWeight:600,color:"#e8f5e9"}}>{user.name.replace("Prof. ","")}</div>
          </div>
        </div>
        <nav style={{flex:1,padding:"12px 9px",display:"flex",flexDirection:"column",gap:2}}>
          {NAV.map(n=>{
            const active=page===n.id||(n.id==="sessions"&&!!activeSessionId);
            return (
              <button key={n.id} className="nav-btn" onClick={()=>setPage(n.id)}
                style={{background:active?"rgba(46,125,50,.2)":"transparent",color:active?"#66bb6a":"#4a7a4d",borderLeft:active?"3px solid #66bb6a":"3px solid transparent",borderRadius:0,paddingLeft:10}}>
                <span style={{fontSize:16}}>{n.icon}</span>{n.label}
              </button>
            );
          })}
        </nav>
        <div style={{padding:"12px 9px",borderTop:"1px solid rgba(46,125,50,.15)"}}>
          <button className="btn btn-ghost" style={{width:"100%",fontSize:12,color:"#ef4444",padding:"8px 13px",borderColor:"rgba(239,68,68,.2)"}} onClick={onLogout}>Sign Out</button>
        </div>
      </aside>
      <div style={{flex:1,display:"flex",flexDirection:"column",overflow:"hidden"}}>
        <div className="hitam-stripe" style={{padding:"10px 28px",display:"flex",alignItems:"center",justifyContent:"space-between",flexShrink:0}}>
          <div style={{fontSize:12,color:"#a5d6a7"}}>HITAM Attendance Management System (Local Demo Mode)</div>
          <div style={{fontSize:12,color:"#e8f5e9",fontWeight:600}}>{new Date().toLocaleDateString("en-IN",{weekday:"short",day:"numeric",month:"short",year:"numeric"})}</div>
        </div>
        <main style={{flex:1,overflow:"auto",padding:"28px 32px"}}>
          {activeSessionId
            ? <SessionView sid={activeSessionId} sessions={sessions} students={students} subjects={subjects} qrSecs={qrSecs} onEnd={()=>endSession(activeSessionId)}/>
            : page==="home"     ? <TeacherHome user={user} subjects={subjects} sessions={sessions} students={students} onStart={startSession} setPage={setPage} qrSecs={qrSecs}/>
            : page==="sessions" ? <SessionsPage subjects={subjects} sessions={sessions} students={students} onStart={startSession} setPage={setPage}/>
            : page==="manage"   ? <ManagePage subjects={subjects} students={students} updateCloud={updateCloud}/>
            : page==="reports"  ? <ReportsPage students={students} subjects={subjects}/>
            : page==="settings" ? <SettingsPage qrSecs={qrSecs} updateCloud={updateCloud}/>
            : null}
        </main>
      </div>
    </div>
  );
}

function TeacherHome({ user, subjects, sessions, students, onStart, setPage, qrSecs }) {
  const activeSess = Object.values(sessions).filter(s=>s.status==="active");
  return (
    <div className="fade-up">
      <div style={{background:"linear-gradient(135deg,rgba(46,125,50,.25),rgba(27,94,32,.15))",border:"1px solid rgba(46,125,50,.25)",borderRadius:16,padding:"22px 26px",marginBottom:24,display:"flex",alignItems:"center",justifyContent:"space-between"}}>
        <div>
          <div style={{fontSize:12,color:"#66bb6a",letterSpacing:.5,marginBottom:4}}>HITAM ATTENDANCE PORTAL</div>
          <h1 className="serif" style={{fontSize:24,fontWeight:900,color:"#e8f5e9"}}>Welcome, {user.name.replace("Prof. ","")} 👋</h1>
        </div>
        <HITAMLogo size={56}/>
      </div>
      <div style={{display:"grid",gridTemplateColumns:"repeat(4,1fr)",gap:14,marginBottom:24}}>
        {[
          {label:"Subjects", val:subjects.length, icon:"📚",col:"#66bb6a"},
          {label:"Students", val:students.length, icon:"👥",col:"#a5d6a7"},
          {label:"Active Sessions", val:activeSess.length, icon:"🔴",col:"#22c55e"},
          {label:"QR Timer", val:qrSecs+"s", icon:"⏱️",col:"#fdd835"},
        ].map(s=>(
          <div key={s.label} className="card" style={{padding:20}}>
            <div style={{fontSize:22,marginBottom:7}}>{s.icon}</div>
            <div className="serif" style={{fontSize:28,fontWeight:900,color:s.col}}>{s.val}</div>
            <div style={{fontSize:12,color:"#4a7a4d"}}>{s.label}</div>
          </div>
        ))}
      </div>
      <div className="card" style={{padding:22}}>
        <h2 className="serif" style={{fontSize:15,fontWeight:700,color:"#e8f5e9",marginBottom:16}}>Start Attendance Session</h2>
        <div style={{display:"grid",gridTemplateColumns:"repeat(auto-fill,minmax(190px,1fr))",gap:12}}>
          {subjects.map(sub=>{
            const live=Object.values(sessions).find(s=>s.subjectId===sub.id&&s.status==="active");
            const enrolled=students.filter(s=>s.subjects.includes(sub.id)).length;
            return (
              <div key={sub.id} className="glass" style={{padding:16}}>
                <div className="badge badge-emerald" style={{marginBottom:7}}>{sub.code}</div>
                <div style={{fontSize:14,fontWeight:600,color:"#e8f5e9"}}>{sub.name}</div>
                <div style={{fontSize:11,color:"#4a7a4d",marginBottom:12}}>Sec {sub.section} · {enrolled} students</div>
                {live
                  ? <button className="btn btn-success" style={{width:"100%"}} onClick={()=>setPage("session::"+live.id)}>Resume Live →</button>
                  : <button className="btn btn-primary" style={{width:"100%"}} onClick={()=>onStart(sub.id)}>Start Session</button>}
              </div>
            );
          })}
        </div>
      </div>
    </div>
  );
}

function SessionView({ sid, sessions, students, subjects, qrSecs, onEnd }) {
  const session = sessions[sid];
  const startTs = session?.timestamp || Date.now(); 

  const [secs, setSecs] = useState(getSecsLeft(startTs, qrSecs));
  const [token, setToken] = useState(makeToken(sid, startTs, qrSecs));
  
  const subject = subjects.find(s=>s.id===session?.subjectId)||{name:"Session",code:"---",section:"-"};
  const enrolled = session?students.filter(s=>s.subjects.includes(session.subjectId)):[];
  const present = enrolled.filter(s=>session.present.includes(s.id));
  const absent = enrolled.filter(s=>!session.present.includes(s.id));

  useEffect(()=>{
    if (!session) return;
    const iv=setInterval(()=>{
      setSecs(getSecsLeft(startTs, qrSecs));
      const nt=makeToken(sid, startTs, qrSecs);
      setToken(prev=>prev!==nt?nt:prev);
    },1000);
    return ()=>clearInterval(iv);
  },[sid, qrSecs, startTs, session]);

  if(!session) return null;
  const qrImg=`https://api.qrserver.com/v1/create-qr-code/?size=200x200&data=${encodeURIComponent(token)}&bgcolor=071a08&color=66bb6a&qzone=2&format=svg`;

  return (
    <div className="fade-up">
      <div style={{display:"flex",justifyContent:"space-between",alignItems:"flex-start",marginBottom:22}}>
        <div>
          <div style={{display:"flex",gap:8,marginBottom:6}}><span className="badge badge-emerald">{subject.code}</span><span className="badge badge-gold">LIVE SESSION</span></div>
          <h1 className="serif" style={{fontSize:22,fontWeight:900,color:"#e8f5e9"}}>{subject.name}</h1>
        </div>
        <button className="btn btn-red" onClick={onEnd}>End Session</button>
      </div>
      <div style={{display:"grid",gridTemplateColumns:"320px 1fr",gap:18}}>
        <div className="glass" style={{padding:24,textAlign:"center",animation:"glow 3s infinite"}}>
          <div style={{background:"#071a08",padding:12,borderRadius:14,marginBottom:14}}>
            <img src={qrImg} alt="QR" width={172} key={token} className="pop-in"/>
          </div>
          <div style={{display:"flex",alignItems:"center",justifyContent:"center",gap:12}}>
            <Ring secs={secs} total={qrSecs}/>
            <div style={{textAlign:"left"}}><div style={{fontSize:11,color:"#4a7a4d"}}>Refreshes in</div><div className="mono" style={{fontSize:24,color:"#66bb6a"}}>{secs}s</div></div>
          </div>
        </div>
        <div className="card" style={{padding:22}}>
          <h2 className="serif" style={{fontSize:15,marginBottom:16}}>Live Attendance</h2>
          <div style={{marginBottom:16}}>
            <div style={{display:"flex",justifyContent:"space-between",fontSize:11,color:"#4a7a4d",marginBottom:6}}>
              <span>Progress</span><span>{present.length}/{enrolled.length}</span>
            </div>
            <div className="pbar" style={{height:6}}>
              <div className="pfill" style={{width:enrolled.length?`${(present.length/enrolled.length)*100}%`:"0%",background:"linear-gradient(90deg,#2e7d32,#22c55e)"}}/>
            </div>
          </div>
          <div style={{display:"grid",gridTemplateColumns:"1fr 1fr",gap:6,maxHeight:340,overflowY:"auto"}}>
            {present.map(s=>(
              <div key={s.id} style={{display:"flex",alignItems:"center",gap:8,padding:"8px 10px",background:"rgba(34,197,94,.06)",borderRadius:9}}>
                <Avatar name={s.name} size={26}/><div style={{fontSize:12}}>{s.name}</div>
              </div>
            ))}
            {absent.map(s=>(
              <div key={s.id} style={{display:"flex",alignItems:"center",gap:8,padding:"8px 10px",opacity:0.4}}><Avatar name={s.name} size={26}/><div style={{fontSize:12}}>{s.name}</div></div>
            ))}
          </div>
        </div>
      </div>
    </div>
  );
}

function SessionsPage({ subjects, sessions, students, onStart, setPage }) {
  return (
    <div className="fade-up">
      <h1 className="serif" style={{fontSize:22,marginBottom:22}}>History & Sessions</h1>
      <div style={{display:"flex",flexDirection:"column",gap:12}}>
        {subjects.map(sub=>{
          const allSess=Object.values(sessions).filter(s=>s.subjectId===sub.id).sort((a,b)=>b.date.localeCompare(a.date));
          const live=allSess.find(s=>s.status==="active");
          return (
            <div key={sub.id}>
              <div className="card" style={{padding:20,display:"flex",alignItems:"center",gap:16,marginBottom:6}}>
                <Avatar name={sub.name} size={42}/>
                <div style={{flex:1}}>
                  <div className="badge badge-emerald">{sub.code}</div>
                  <div style={{fontSize:14,fontWeight:600}}>{sub.name}</div>
                </div>
                {live 
                  ? <button className="btn btn-success" onClick={()=>setPage("session::"+live.id)}>Open Live →</button>
                  : <button className="btn btn-primary" onClick={()=>onStart(sub.id)}>+ New Session</button>}
              </div>
              {allSess.slice(0,2).map(sess=>(
                <div key={sess.id} style={{marginLeft:20,marginBottom:5,padding:"8px 14px",background:"rgba(46,125,50,.04)",borderRadius:9,fontSize:12,display:"flex",gap:15}}>
                  <span style={{color:"#4a7a4d"}}>{sess.date}</span><span>{sess.startTime}</span><span style={{color:"#22c55e"}}>{sess.present.length} Present</span>
                </div>
              ))}
            </div>
          );
        })}
      </div>
    </div>
  );
}

function ManagePage({ subjects, students, updateCloud }) {
  const [tab,setTab]=useState("subjects");
  return (
    <div className="fade-up">
      <div style={{display:"flex",gap:7,marginBottom:22}}>
        {[{id:"subjects",label:"Subjects"},{id:"students",label:"Students"},{id:"import",label:"Excel Import"}].map(t=>(
          <button key={t.id} className="tab-btn" onClick={()=>setTab(t.id)}
            style={{background:tab===t.id?"var(--green)":"rgba(46,125,50,.08)",color:tab===t.id?"#fff":"#4a7a4d"}}>
            {t.label}
          </button>
        ))}
      </div>
      {tab==="subjects" && <SubjectsManager subjects={subjects} students={students} updateCloud={updateCloud}/>}
      {tab==="students" && <StudentsManager students={students} subjects={subjects} updateCloud={updateCloud}/>}
      {tab==="import"   && <ExcelImporter students={students} subjects={subjects} updateCloud={updateCloud}/>}
    </div>
  );
}

function SubjectsManager({ subjects, students, updateCloud }) {
  const [showAdd,setShowAdd]=useState(false);
  const [editing,setEditing]=useState(null);
  const [form,setForm]=useState({name:"",code:"",section:""});
  const [delTarget,setDelTarget]=useState(null);

  const openEdit = sub => { setForm({name:sub.name,code:sub.code,section:sub.section}); setEditing(sub.id); setShowAdd(true); };

  const save = () => {
    if(!form.name||!form.code) return;
    let newSubjects;
    if(editing) {
      newSubjects = subjects.map(s=>s.id===editing?{...s,name:form.name,section:form.section}:s);
    } else {
      newSubjects = [...subjects,{...form, id:form.code}];
    }
    updateCloud({ subjects: newSubjects });
    setShowAdd(false); setEditing(null); setForm({name:"",code:"",section:""});
  };

  const confirmDelete = () => {
    const newStudents = students.map(s=>({...s,subjects:s.subjects.filter(x=>x!==delTarget)}));
    const newSubjects = subjects.filter(s=>s.id!==delTarget);
    updateCloud({ students: newStudents, subjects: newSubjects });
    setDelTarget(null);
  };

  return (
    <div>
      <div style={{display:"flex",justifyContent:"space-between",marginBottom:15}}>
        <p style={{fontSize:13,color:"#4a7a4d"}}>{subjects.length} registered subjects</p>
        <button className="btn btn-primary" onClick={()=>setShowAdd(true)}>+ Add Subject</button>
      </div>
      <div className="card">
        <table>
          <thead><tr><th>Subject Name</th><th>Code</th><th>Sec</th><th>Enrolled</th><th>Actions</th></tr></thead>
          <tbody>
            {subjects.map(s=>(
              <tr key={s.id}>
                <td>{s.name}</td><td><span className="badge badge-emerald">{s.code}</span></td><td>{s.section}</td>
                <td>{students.filter(st=>st.subjects.includes(s.id)).length} students</td>
                <td>
                  <div style={{display:"flex",gap:6}}>
                    <button className="btn btn-edit" style={{fontSize:11}} onClick={()=>openEdit(s)}>✏ Edit</button>
                    <button className="btn btn-danger" style={{fontSize:11}} onClick={()=>setDelTarget(s.id)}>🗑</button>
                  </div>
                </td>
              </tr>
            ))}
          </tbody>
        </table>
      </div>
      {showAdd && (
        <Modal title={editing?"Edit Subject":"Add Subject"} onClose={()=>{setShowAdd(false); setEditing(null);}}>
          <FormField label="Subject Name"><input className="input" value={form.name} onChange={e=>setForm({...form,name:e.target.value})}/></FormField>
          <FormField label="Subject Code"><input className="input" value={form.code} disabled={!!editing} onChange={e=>setForm({...form,code:e.target.value})}/></FormField>
          <FormField label="Section"><input className="input" value={form.section} onChange={e=>setForm({...form,section:e.target.value})}/></FormField>
          <button className="btn btn-primary" style={{width:"100%",marginTop:15}} onClick={save}>{editing?"Save Changes":"Add Subject"}</button>
        </Modal>
      )}
      {delTarget&&<ConfirmDialog title="Delete?" msg="Remove subject and enrolled students." onConfirm={confirmDelete} onCancel={()=>setDelTarget(null)}/>}
    </div>
  );
}

function StudentsManager({ students, subjects, updateCloud }) {
  const [showAdd,setShowAdd]=useState(false);
  const [editing,setEditing]=useState(null);
  const [form,setForm]=useState({name:"",roll:"",section:"",subjectIds:""});
  const [search,setSearch]=useState("");
  const [delTarget,setDelTarget]=useState(null);

  const openEdit = stu => { setForm({name:stu.name,roll:stu.roll,section:stu.section,subjectIds:stu.subjects.join(", ")}); setEditing(stu.id); setShowAdd(true); };

  const save = () => {
    if(!form.name||!form.roll) return;
    const subs = form.subjectIds.split(",").map(x=>x.trim()).filter(Boolean);
    let newStudents;
    if(editing) {
      newStudents = students.map(s=>s.id===editing?{...s,name:form.name,roll:form.roll,section:form.section,subjects:subs}:s);
    } else {
      newStudents = [...students,{...form, id:form.roll, subjects:subs, att:{}}];
    }
    updateCloud({ students: newStudents });
    setShowAdd(false); setEditing(null);
  };

  const filtered = students.filter(s=>s.name.toLowerCase().includes(search.toLowerCase()) || s.roll.includes(search));

  return (
    <div>
      <div style={{display:"flex",gap:10,marginBottom:15}}>
        <input className="input" placeholder="Search students..." onChange={e=>setSearch(e.target.value)}/>
        <button className="btn btn-primary" onClick={()=>setShowAdd(true)}>+ Add Student</button>
      </div>
      <div className="card">
        <table>
          <thead><tr><th>Student</th><th>Roll</th><th>Sec</th><th>Attendance</th><th>Actions</th></tr></thead>
          <tbody>
            {filtered.map(s=>{
              const allP=Object.values(s.att).reduce((a,v)=>a+v.p,0);
              const allT=Object.values(s.att).reduce((a,v)=>a+v.t,0);
              const overall=pct(allP,allT);
              return (
                <tr key={s.id}>
                  <td><div style={{display:"flex",alignItems:"center",gap:8}}><Avatar name={s.name} size={28}/>{s.name}</div></td>
                  <td className="mono">{s.roll}</td><td>{s.section}</td>
                  <td style={{color:attColor(overall),fontWeight:700}}>{allT>0?overall+"%":"—"}</td>
                  <td>
                    <div style={{display:"flex",gap:6}}>
                      <button className="btn btn-edit" style={{fontSize:11}} onClick={()=>openEdit(s)}>✏ Edit</button>
                      <button className="btn btn-danger" style={{fontSize:11}} onClick={()=>setDelTarget(s.id)}>🗑</button>
                    </div>
                  </td>
                </tr>
              );
            })}
          </tbody>
        </table>
      </div>
      {showAdd && (
        <Modal title={editing?"Edit Student":"Add Student"} onClose={()=>{setShowAdd(false); setEditing(null);}}>
          <FormField label="Full Name"><input className="input" value={form.name} onChange={e=>setForm({...form,name:e.target.value})}/></FormField>
          <FormField label="Roll Number"><input className="input" value={form.roll} onChange={e=>setForm({...form,roll:e.target.value})}/></FormField>
          <FormField label="Section"><input className="input" value={form.section} onChange={e=>setForm({...form,section:e.target.value})}/></FormField>
          <FormField label="Subject Codes (csv)"><input className="input" value={form.subjectIds} onChange={e=>setForm({...form,subjectIds:e.target.value})}/></FormField>
          <button className="btn btn-primary" style={{width:"100%",marginTop:15}} onClick={save}>{editing?"Save Changes":"Add Student"}</button>
        </Modal>
      )}
      {delTarget&&<ConfirmDialog title="Remove Student?" msg="This action is permanent." onConfirm={()=>{updateCloud({ students: students.filter(st=>st.id!==delTarget) }); setDelTarget(null)}} onCancel={()=>setDelTarget(null)}/>}
    </div>
  );
}

function ExcelImporter({ students, subjects, updateCloud }) {
  const fileRef=useRef();
  const handleFile=f=>{
    const r=new FileReader();
    r.onload=e=>{
      const rows=e.target.result.split("\n").slice(1);
      const list=[...students];
      rows.forEach(row=>{
        const [name,roll,sec]=row.split(",").map(v=>v.trim());
        if(!roll || list.find(s=>s.roll===roll)) return;
        const att={}; subjects.forEach(s=>{att[s.id]={p:0,t:0}});
        list.push({id:roll,name,roll,section:sec,subjects:subjects.filter(s=>s.section===sec).map(s=>s.id),att});
      });
      updateCloud({ students: list });
    };
    r.readAsText(f);
  };
  return (
    <div className="card" style={{padding:40, textAlign:"center"}}>
      <div className="drag-area" onClick={()=>fileRef.current.click()}>
        <div style={{fontSize:40,marginBottom:10}}>📊</div>
        <div>Drop CSV file or Click to Upload</div>
        <input type="file" ref={fileRef} hidden onChange={e=>handleFile(e.target.files[0])}/>
      </div>
    </div>
  );
}

function ReportsPage({ students, subjects }) {
  const [sel,setSel]=useState(subjects[0]?.id||"");
  const enrolled=students.filter(s=>s.subjects.includes(sel));
  const below75=enrolled.filter(s=>{const a=s.att[sel];return a&&a.t>0&&pct(a.p,a.t)<75;});

  return (
    <div className="fade-up">
      <div style={{display:"flex",justifyContent:"space-between",alignItems:"center",marginBottom:22}}>
        <h1 className="serif">Reports</h1>
        <select className="input" style={{width:"auto"}} value={sel} onChange={e=>setSel(e.target.value)}>
          {subjects.map(s=><option key={s.id} value={s.id}>{s.name} ({s.code})</option>)}
        </select>
      </div>

      <div style={{display:"grid",gridTemplateColumns:"repeat(3,1fr)",gap:12,marginBottom:19}}>
        <div className="card" style={{textAlign:"center", padding:20}}>
          <div className="serif" style={{fontSize:26,fontWeight:900,color:"#66bb6a"}}>{enrolled.length}</div>
          <div style={{fontSize:12,color:"#4a7a4d"}}>Enrolled</div>
        </div>
        <div className="card" style={{textAlign:"center", padding:20}}>
          <div className="serif" style={{fontSize:26,fontWeight:900,color:"#ef4444"}}>{below75.length}</div>
          <div style={{fontSize:12,color:"#4a7a4d"}}>Below 75%</div>
        </div>
        <div className="card" style={{textAlign:"center", padding:20}}>
          <div className="serif" style={{fontSize:26,fontWeight:900,color:"#22c55e"}}>{enrolled.length - below75.length}</div>
          <div style={{fontSize:12,color:"#4a7a4d"}}>Attendance Safe</div>
        </div>
      </div>

      <div className="card">
        <table>
          <thead><tr><th>Student</th><th>Roll</th><th>Present</th><th>Total</th><th>%</th></tr></thead>
          <tbody>
            {enrolled.map(s=>{
              const a=s.att[sel]||{p:0,t:0}; const p=pct(a.p,a.t);
              return <tr key={s.id}><td>{s.name}</td><td>{s.roll}</td><td>{a.p}</td><td>{a.t}</td><td style={{color:attColor(p),fontWeight:700}}>{a.t>0?p+"%":"—"}</td></tr>
            })}
          </tbody>
        </table>
      </div>
    </div>
  );
}

function SettingsPage({ qrSecs, updateCloud }) {
  return (
    <div className="fade-up">
      <h1 className="serif" style={{marginBottom:20}}>Settings</h1>
      <div className="card" style={{padding:30,maxWidth:450}}>
        <h3>⏱️ QR Refresh Rate</h3>
        <div style={{fontSize:48,fontWeight:900,color:"#66bb6a",margin:"15px 0",textAlign:"center"}}>{qrSecs}s</div>
        <input type="range" className="range-track" min={10} max={120} step={5} value={qrSecs} onChange={e=> updateCloud({ qrSecs: Number(e.target.value) }) }/>
      </div>
    </div>
  );
}

function StudentApp({ user, sessions, students, subjects, qrSecs, updateCloud, onLogout }) {
  const [showScan, setScanShow] = useState(false);
  const [scanState, setScanState] = useState("idle"); 
  const [errMsg, setErrMsg] = useState("");
  const me = students.find(s => s.id === user.id) || user;

  const handleRealScan = (decodedText) => {
    if (scanState === "success") return;
    setScanState("scanning");

    if (!decodedText) {
      setScanState("error"); setErrMsg("Camera read an empty code."); return;
    }

    const activeSessions = Object.values(sessions).filter(s => 
      s.status === "active" && me.subjects.includes(s.subjectId)
    );

    if (activeSessions.length === 0) {
      setScanState("error"); setErrMsg("No live classes found. Wait for teacher to start."); return;
    }

    let matchedSession = null;
    for (let sess of activeSessions) {
      const startTs = sess.timestamp || Date.now();
      if (checkToken(decodedText, sess.id, startTs, qrSecs)) {
        matchedSession = sess; break;
      }
    }

    if (!matchedSession) {
      setScanState("error"); setErrMsg("Code Expired or Wrong Class."); return;
    }

    if (matchedSession.present.includes(me.id)) {
      setScanState("error"); setErrMsg("Attendance already marked!"); return;
    }

    const newSessions = {
      ...sessions,
      [matchedSession.id]: {
        ...sessions[matchedSession.id],
        present: [...sessions[matchedSession.id].present, me.id]
      }
    };

    const newStudents = students.map(s => {
      if (s.id !== me.id) return s;
      const cur = s.att[matchedSession.subjectId] || { p: 0, t: 0 };
      return { ...s, att: { ...s.att, [matchedSession.subjectId]: { p: cur.p + 1, t: cur.t + 1 } } };
    });

    updateCloud({ sessions: newSessions, students: newStudents });
    setScanState("success");
  };

  return (
    <div style={{minHeight:"100vh", background:"var(--bg)", display:"flex", flexDirection:"column"}}>
      <style>{GS}</style>
      <div className="hitam-stripe" style={{padding:"0 22px", display:"flex", alignItems:"center", justifyContent:"space-between", height:62}}>
        <HITAMLogo size={36}/>
        <div style={{display:"flex", alignItems:"center", gap:11}}>
          <div style={{textAlign:"right"}}><div style={{fontWeight:600}}>{me.name}</div><div style={{fontSize:12}}>{me.roll}</div></div>
          <button className="btn btn-ghost" onClick={onLogout}>Out</button>
        </div>
      </div>
      
      <div style={{padding:24, maxWidth:580, margin:"0 auto", width:"100%"}}>
        <div className="glass" style={{padding:26, textAlign:"center", marginBottom:20}}>
          <h2 className="serif">Mark Attendance</h2>
          <button className="btn btn-primary" style={{marginTop:20, width:"100%", height:50}} onClick={() => { setScanShow(true); setScanState("idle"); }}>
            📷 Open Camera
          </button>
        </div>

        {me.subjects.map(subId => {
          const sub = subjects.find(s => s.id === subId);
          const a = me.att[subId] || { p: 0, t: 0 };
          const p = pct(a.p, a.t);
          return (
            <div key={subId} className="card" style={{marginBottom:11, padding:15}}>
              <div style={{display:"flex", justifyContent:"space-between"}}><strong>{sub?.name || subId}</strong><strong>{p}%</strong></div>
              <div className="pbar" style={{marginTop:10}}><div className="pfill" style={{width:`${p}%`, background:attColor(p)}}/></div>
            </div>
          );
        })}
      </div>

      {showScan && (
        <div className="modal-bg" style={{ zIndex: 999 }}>
          <div className="card" style={{ width: "100%", maxWidth: 400, padding: 20, textAlign: "center", background: "#071a08" }}>
            
            {(scanState === "idle" || scanState === "scanning") && (
              <div style={{ borderRadius: 16, overflow: "hidden", marginBottom: 15, border: "2px solid var(--accent)", background: "#000" }}>
                <Scanner 
                  onScan={(result) => {
                    if (result && result.length > 0) {
                      handleRealScan(result[0].rawValue || result[0].text);
                    }
                  }}
                  onError={(error) => console.log(error?.message)}
                />
              </div>
            )}

            {scanState === "success" && (
              <div style={{ padding: "40px 0" }}>
                <div style={{ fontSize: 50, marginBottom: 10 }}>✅</div>
                <h2 style={{ color: "#22c55e", marginBottom: 5 }}>Success!</h2>
                <p style={{ fontSize: 13, color: "var(--subtext)" }}>Attendance recorded securely.</p>
              </div>
            )}

            {scanState === "error" && (
              <div style={{ padding: "40px 0" }}>
                <div style={{ fontSize: 50, marginBottom: 10 }}>❌</div>
                <h2 style={{ color: "#ef4444", marginBottom: 5 }}>Scan Failed</h2>
                <p style={{ fontSize: 13, color: "var(--subtext)" }}>{errMsg}</p>
              </div>
            )}

            <button className="btn btn-ghost" style={{ width: "100%", marginTop: 15 }} onClick={() => setScanShow(false)}>
              {scanState === "success" ? "Back to Dashboard" : "Close Camera"}
            </button>
          </div>
        </div>
      )}
    </div>
  );
}

// ═══════════════════════════════════════════════════════
//  THE "SAVE THE DEMO" LOCAL SYNC ENGINE
// ═══════════════════════════════════════════════════════
export default function App() {
  const [user, setUser] = useState(null);
  
  // 1. Initialize from browser memory (or use defaults)
  const [data, setData] = useState(() => {
    const saved = localStorage.getItem("hitamData");
    return saved ? JSON.parse(saved) : INITIAL_DB;
  });

  // 2. Listen for changes from OTHER tabs instantly
  useEffect(() => {
    const handleStorageChange = (e) => {
      if (e.key === "hitamData" && e.newValue) {
        setData(JSON.parse(e.newValue));
      }
    };
    window.addEventListener("storage", handleStorageChange);
    return () => window.removeEventListener("storage", handleStorageChange);
  }, []);

  // 3. Update memory so other tabs hear it instantly
  const updateCloud = (newDataFields) => {
    const updatedData = { ...data, ...newDataFields };
    setData(updatedData);
    localStorage.setItem("hitamData", JSON.stringify(updatedData));
  };

  const handleLogin = ({ id, pw, role }) => {
    if(role==="teacher"){
      const t=TEACHERS.find(t=>t.email===id&&t.password===pw);
      if(t) setUser({...t,type:"teacher"});
    }else{
      const s=data.students.find(s=>s.roll===id&&s.roll===pw);
      if(s) setUser({...s,type:"student"});
    }
  };

  if(!user) return <LoginPage onLogin={handleLogin}/>;

  if(user.type==="teacher") return (
    <TeacherApp 
      user={user} 
      sessions={data.sessions} 
      students={data.students} 
      subjects={data.subjects} 
      qrSecs={data.qrSecs} 
      updateCloud={updateCloud}
      onLogout={()=>setUser(null)}
    />
  );

  return (
    <StudentApp 
      user={user} 
      sessions={data.sessions} 
      students={data.students} 
      subjects={data.subjects} 
      qrSecs={data.qrSecs} 
      updateCloud={updateCloud}
      onLogout={()=>setUser(null)}
    />
  );
}