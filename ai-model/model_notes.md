<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8"/>
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>CropCare AI - Disease Detection & Remedy System</title>

  <style>
    @import url('https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap');

    :root{
      --bg1:#0b1020;
      --bg2:#0c1b3a;
      --card:rgba(255,255,255,0.08);
      --card2:rgba(255,255,255,0.06);
      --border:rgba(255,255,255,0.14);
      --text:#f3f4f6;
      --muted:#cbd5e1;

      --green:#22c55e;
      --green2:#16a34a;
      --blue:#3b82f6;
      --pink:#ec4899;
      --yellow:#f59e0b;
      --purple:#a855f7;
      --cyan:#06b6d4;

      --radius:22px;
      --shadow: 0 20px 55px rgba(0,0,0,0.55);
    }

    *{margin:0;padding:0;box-sizing:border-box}
    body{
      font-family:'Poppins',sans-serif;
      color:var(--text);
      min-height:100vh;
      background:
        radial-gradient(900px 450px at 15% 15%, rgba(34,197,94,0.22), transparent 60%),
        radial-gradient(800px 400px at 85% 18%, rgba(59,130,246,0.22), transparent 60%),
        radial-gradient(650px 350px at 55% 95%, rgba(236,72,153,0.20), transparent 55%),
        linear-gradient(180deg, var(--bg1), var(--bg2));
    }

    .container{
      width:min(1200px, 92%);
      margin:auto;
      padding:22px 0 40px;
    }

    /* NAV */
    .nav{
      display:flex;
      align-items:center;
      justify-content:space-between;
      padding:14px 16px;
      border:1px solid var(--border);
      border-radius:18px;
      background: rgba(255,255,255,0.06);
      backdrop-filter: blur(12px);
      position: sticky;
      top: 14px;
      z-index: 99;
      box-shadow: 0 18px 40px rgba(0,0,0,0.35);
      gap:10px;
      flex-wrap:wrap;
    }

    .brand{
      display:flex;
      gap:12px;
      align-items:center;
    }
    .logo{
      width:46px;height:46px;
      display:grid;place-items:center;
      border-radius:16px;
      background: linear-gradient(135deg, rgba(34,197,94,0.95), rgba(59,130,246,0.75), rgba(236,72,153,0.55));
      box-shadow: 0 14px 35px rgba(34,197,94,0.25);
      font-weight:800;
      font-size:20px;
    }
    .brand h1{font-size:16px;line-height:1.1}
    .brand p{font-size:12px;color:var(--muted)}

    .navRight{
      display:flex;
      align-items:center;
      gap:10px;
      flex-wrap:wrap;
      justify-content:flex-end;
    }

    .langSelect{
      padding:10px 12px;
      border-radius:14px;
      border:1px solid var(--border);
      background: rgba(255,255,255,0.06);
      color:var(--text);
      outline:none;
      font-weight:700;
      cursor:pointer;
    }

    .navlinks{
      display:flex;
      gap:10px;
      flex-wrap:wrap;
      justify-content:flex-end;
    }
    .chip{
      padding:10px 14px;
      border-radius:999px;
      border:1px solid var(--border);
      color:rgba(255,255,255,0.82);
      transition:0.2s;
      font-size:13px;
      cursor:pointer;
      user-select:none;
      background: rgba(255,255,255,0.04);
    }
    .chip:hover{
      border-color:rgba(34,197,94,0.55);
      transform:translateY(-1px);
    }
    .chip.active{
      background: linear-gradient(135deg, rgba(34,197,94,0.22), rgba(59,130,246,0.18));
      border-color: rgba(34,197,94,0.55);
      color:#d1fae5;
    }

    /* Pages */
    .page{display:none;margin-top:18px}
    .page.active{display:block;animation: fadeIn 0.35s ease}
    @keyframes fadeIn{
      from{opacity:0; transform: translateY(6px);}
      to{opacity:1; transform: translateY(0);}
    }

    /* Card */
    .card{
      background: var(--card);
      border:1px solid var(--border);
      border-radius: var(--radius);
      box-shadow: var(--shadow);
      padding:22px;
    }

    .hero{
      display:grid;
      grid-template-columns: 1.15fr 0.85fr;
      gap:18px;
    }

    .hero-title{
      font-size:34px;
      line-height:1.1;
      margin-bottom:10px;
    }
    .sub{
      color:var(--muted);
      font-size:14px;
      margin-bottom:16px;
      line-height:1.6;
    }

    .badges{
      display:flex;
      gap:10px;
      flex-wrap:wrap;
      margin-bottom:16px;
    }
    .badge{
      padding:8px 12px;
      border-radius:999px;
      background: rgba(255,255,255,0.06);
      border:1px solid rgba(255,255,255,0.12);
      font-size:12px;
      color:#e5e7eb;
    }
    .badge strong{color:#bbf7d0}

    .cta{
      display:flex;
      gap:12px;
      flex-wrap:wrap;
      margin-top:6px;
    }

    .btn{
      padding:12px 16px;
      border-radius:16px;
      border:1px solid var(--border);
      background: rgba(255,255,255,0.05);
      color:var(--text);
      cursor:pointer;
      transition:0.2s;
      font-weight:700;
      display:flex;
      align-items:center;
      gap:8px;
    }
    .btn:hover{transform:translateY(-1px);opacity:0.98}
    .btn.primary{
      border:none;
      background: linear-gradient(135deg, var(--green), var(--green2));
      box-shadow: 0 14px 35px rgba(34,197,94,0.22);
    }
    .btn.blue{
      border:none;
      background: linear-gradient(135deg, var(--blue), rgba(6,182,212,0.65));
      box-shadow: 0 14px 35px rgba(59,130,246,0.18);
    }
    .btn.pink{
      border:none;
      background: linear-gradient(135deg, var(--pink), rgba(168,85,247,0.65));
      box-shadow: 0 14px 35px rgba(236,72,153,0.18);
    }
    .btn.yellow{
      border:none;
      background: linear-gradient(135deg, var(--yellow), rgba(236,72,153,0.35));
      box-shadow: 0 14px 35px rgba(245,158,11,0.18);
    }

    .grid3{
      margin-top:16px;
      display:grid;
      grid-template-columns: repeat(3, 1fr);
      gap:14px;
    }
    .mini{
      padding:16px;
      border-radius:18px;
      border:1px solid rgba(255,255,255,0.14);
      background: var(--card2);
    }
    .mini h4{font-size:14px;margin-bottom:6px}
    .mini p{font-size:12px;color:var(--muted);line-height:1.45}

    /* Upload */
    .drop{
      border:1px dashed rgba(255,255,255,0.28);
      border-radius:18px;
      padding:18px;
      background: rgba(255,255,255,0.05);
    }
    .drop h3{font-size:14px;margin-bottom:4px}
    .drop p{font-size:12px;color:var(--muted)}

    input[type="file"]{
      width:100%;
      margin-top:12px;
      padding:12px;
      border-radius:14px;
      border:1px solid var(--border);
      background: rgba(255,255,255,0.05);
      color:var(--muted);
      outline:none;
    }

    .preview{
      display:none;
      gap:12px;
      align-items:center;
      padding:12px;
      border:1px solid var(--border);
      border-radius:18px;
      background: rgba(255,255,255,0.05);
      margin-top:12px;
    }
    .preview img{
      width:64px;height:64px;
      border-radius:16px;
      object-fit:cover;
      border:1px solid var(--border);
    }
    .preview .meta{display:grid;gap:2px}
    .preview .meta span{font-size:12px;color:var(--muted)}

    /* Result */
    .title{font-size:22px;margin-bottom:8px}
    .row2{
      display:grid;
      grid-template-columns: 1fr 1fr;
      gap:14px;
      margin-top:14px;
    }
    .kpi{
      display:flex;
      align-items:center;
      justify-content:space-between;
      padding:14px 16px;
      border-radius:18px;
      border:1px solid var(--border);
      background: rgba(255,255,255,0.05);
    }
    .kpi h3{font-size:13px;color:var(--muted)}
    .kpi b{font-size:18px}

    .progressBar{
      width:100%;
      height:12px;
      border-radius:999px;
      background: rgba(255,255,255,0.10);
      overflow:hidden;
      border:1px solid var(--border);
      margin-top:10px;
    }
    .progressFill{
      height:100%;
      width:0%;
      border-radius:999px;
      background: linear-gradient(90deg, var(--green), var(--blue), var(--pink));
      transition: width 0.6s ease;
    }

    /* Exam */
    .question{
      padding:14px;
      border:1px solid var(--border);
      border-radius:18px;
      background: rgba(255,255,255,0.05);
      display:grid;
      gap:10px;
      margin-top:12px;
    }
    .question h4{font-size:14px}
    .opts{display:flex;gap:10px;flex-wrap:wrap}
    .opt{
      padding:10px 14px;
      border-radius:999px;
      border:1px solid var(--border);
      background: rgba(255,255,255,0.04);
      cursor:pointer;
      color:rgba(255,255,255,0.85);
      transition:0.2s;
      font-weight:700;
      font-size:13px;
    }
    .opt:hover{border-color:rgba(34,197,94,0.55)}
    .opt.active{
      background: rgba(34,197,94,0.18);
      border-color: rgba(34,197,94,0.55);
      color:#d1fae5;
    }

    /* Dashboard Table */
    .table{
      width:100%;
      border-collapse:collapse;
      overflow:hidden;
      border-radius:18px;
      border:1px solid var(--border);
      margin-top:14px;
      background: rgba(255,255,255,0.04);
    }
    .table th, .table td{
      padding:12px;
      font-size:13px;
      border-bottom:1px solid rgba(255,255,255,0.10);
    }
    .table th{
      color:var(--muted);
      background: rgba(255,255,255,0.04);
      text-align:left;
    }
    .table tr:hover td{background: rgba(34,197,94,0.06)}

    /* Chat Widget */
    .chatWrap{
      display:grid;
      grid-template-columns: 1fr;
      gap:12px;
      margin-top:14px;
    }
    .chatBox{
      border:1px solid var(--border);
      border-radius:18px;
      background: rgba(255,255,255,0.05);
      padding:14px;
      height:340px;
      overflow:auto;
    }
    .msg{
      max-width:85%;
      padding:10px 12px;
      border-radius:16px;
      margin:8px 0;
      font-size:13px;
      line-height:1.45;
      border:1px solid rgba(255,255,255,0.12);
    }
    .msg.user{
      margin-left:auto;
      background: rgba(59,130,246,0.16);
    }
    .msg.bot{
      background: rgba(34,197,94,0.14);
    }
    .chatInputRow{
      display:flex;
      gap:10px;
      flex-wrap:wrap;
    }
    .chatInput{
      flex:1;
      min-width:220px;
      padding:12px 14px;
      border-radius:16px;
      border:1px solid var(--border);
      background: rgba(255,255,255,0.05);
      color:var(--text);
      outline:none;
      font-weight:600;
    }

    /* Floating Voice Button */
    .voiceFab{
      position:fixed;
      right:18px;
      bottom:18px;
      z-index:999;
      border:none;
      cursor:pointer;
      padding:14px 16px;
      border-radius:999px;
      background: linear-gradient(135deg, var(--pink), var(--purple));
      color:white;
      font-weight:800;
      box-shadow: 0 18px 45px rgba(236,72,153,0.25);
      display:flex;
      align-items:center;
      gap:10px;
    }
    .voiceFab small{opacity:0.9;font-weight:700}

    .toast{
      position:fixed;
      left:50%;
      transform:translateX(-50%);
      bottom:92px;
      z-index:999;
      background: rgba(0,0,0,0.55);
      border:1px solid rgba(255,255,255,0.14);
      color: white;
      padding:10px 12px;
      border-radius:14px;
      display:none;
      font-size:13px;
      backdrop-filter: blur(10px);
    }

    .footer{
      margin-top:22px;
      color:rgba(255,255,255,0.75);
      font-size:12px;
      text-align:center;
    }

    @media(max-width:950px){
      .hero{grid-template-columns:1fr}
      .grid3{grid-template-columns:1fr}
      .row2{grid-template-columns:1fr}
      .hero-title{font-size:28px}
      .nav{position:relative; top:0}
    }
  </style>
</head>

<body>
  <div class="container">

    <!-- NAV -->
    <div class="nav">
      <div class="brand">
        <div class="logo">🌿</div>
        <div>
          <h1 id="brandTitle">CropCare AI</h1>
          <p id="brandSub">AI Detection • Remedies • Recovery Score</p>
        </div>
      </div>

      <div class="navRight">
        <select id="languageSelect" class="langSelect" onchange="changeLanguage()">
          <option value="en">English</option>
          <option value="te">తెలుగు</option>
          <option value="hi">हिन्दी</option>
          <option value="ta">தமிழ்</option>
        </select>

        <div class="navlinks">
          <div class="chip active" data-page="homePage" onclick="openPage('homePage', this)" id="navHome">Home</div>
          <div class="chip" data-page="uploadPage" onclick="openPage('uploadPage', this)" id="navUpload">Upload</div>
          <div class="chip" data-page="resultPage" onclick="openPage('resultPage', this)" id="navResult">Result</div>
          <div class="chip" data-page="examPage" onclick="openPage('examPage', this)" id="navExam">Follow-up Exam</div>
          <div class="chip" data-page="researchPage" onclick="openPage('researchPage', this)" id="navResearch">Research</div>
          <div class="chip" data-page="dashboardPage" onclick="openPage('dashboardPage', this)" id="navDashboard">Dashboard</div>
          <div class="chip" data-page="chatPage" onclick="openPage('chatPage', this)" id="navChat">AI Chat</div>
        </div>
      </div>
    </div>

    <!-- HOME -->
    <div id="homePage" class="page active">
      <div class="hero">
        <div class="card">
          <h2 class="hero-title" id="homeTitle">AI-Based Crop Disease Detection & Remedy System</h2>
          <p class="sub" id="homeSub">
            Upload a crop leaf image using your phone camera or file upload.
            Get disease prediction, remedies, adaptive follow-up exam, crop recovery scoring,
            voice assistant, and AI chat support in one colourful website.
          </p>

          <div class="badges">
            <div class="badge">📷 <strong id="b1">File / Camera Upload</strong></div>
            <div class="badge">🩺 <strong id="b2">Adaptive Diagnosis</strong></div>
            <div class="badge">📊 <strong id="b3">Recovery Score</strong></div>
            <div class="badge">🔊 <strong id="b4">Voice Assistant</strong></div>
            <div class="badge">💬 <strong id="b5">AI Remedy Chat</strong></div>
          </div>

          <div class="cta">
            <button class="btn primary" onclick="openPage('uploadPage')" id="btnStart">🚀 Start Upload</button>
            <button class="btn blue" onclick="openPage('chatPage')" id="btnChat">💬 Ask AI Chat</button>
            <button class="btn pink" onclick="speakText(getT('voiceIntro'))" id="btnVoice">🔊 Voice Guide</button>
          </div>

          <div class="grid3">
            <div class="mini">
              <h4 id="homeCard1">Smart Detection</h4>
              <p id="homeCard1Sub">AI prediction + symptom exam improves accuracy.</p>
            </div>
            <div class="mini">
              <h4 id="homeCard2">Remedies</h4>
              <p id="homeCard2Sub">Organic + chemical remedy suggestions with prevention.</p>
            </div>
            <div class="mini">
              <h4 id="homeCard3">Recovery Score</h4>
              <p id="homeCard3Sub">Shows recovery chances and farmer action impact.</p>
            </div>
          </div>
        </div>

        <div class="card">
          <h2 class="title" id="quickTitle">Quick Actions</h2>
          <p class="sub" id="quickSub">Click any option to open that module.</p>

          <div class="grid3" style="grid-template-columns:1fr; margin-top:10px;">
            <div class="mini" style="cursor:pointer" onclick="openPage('uploadPage')">
              <h4 id="qa1">📤 Upload Leaf Image</h4>
              <p id="qa1Sub">Upload crop image using file or camera.</p>
            </div>
            <div class="mini" style="cursor:pointer" onclick="openPage('examPage')">
              <h4 id="qa2">📝 Follow-up Exam</h4>
              <p id="qa2Sub">Answer symptom questions for better accuracy.</p>
            </div>
            <div class="mini" style="cursor:pointer" onclick="openPage('dashboardPage')">
              <h4 id="qa3">📊 Dashboard</h4>
              <p id="qa3Sub">Track previous diagnoses & recovery history.</p>
            </div>
            <div class="mini" style="cursor:pointer" onclick="openPage('chatPage')">
              <h4 id="qa4">💬 AI Chat Support</h4>
              <p id="qa4Sub">Ask remedy doubts in your language.</p>
            </div>
          </div>

          <div class="mini" style="margin-top:14px;">
            <h4 id="uniqueTitle">✨ Unique Feature: Weather Risk Alert (Demo)</h4>
            <p class="sub" id="uniqueSub" style="margin:0">
              Based on humid climate, fungus diseases spread faster. Use ventilation & avoid overwatering.
            </p>
            <button class="btn yellow" style="margin-top:10px;" onclick="toast(getT('weatherToast'))" id="btnWeather">
              🌦 Check Weather Risk
            </button>
          </div>
        </div>
      </div>
    </div>

    <!-- UPLOAD -->
    <div id="uploadPage" class="page">
      <div class="card">
        <h2 class="title" id="uploadTitle">Upload Crop Leaf Image</h2>
        <p class="sub" id="uploadSub">
          Upload from your device gallery OR directly use camera. Camera opens mobile camera app.
        </p>

        <div class="drop">
          <h3 id="uploadOptionsTitle">Upload Options</h3>
          <p id="uploadOptionsSub">Choose file or capture image using camera.</p>

          <label class="sub" style="display:block;margin-top:12px;" id="fileLabel">📁 Upload from Files</label>
          <input type="file" id="fileUpload" accept="image/*"/>

          <label class="sub" style="display:block;margin-top:12px;" id="cameraLabel">📷 Capture using Camera</label>
          <input type="file" id="cameraUpload" accept="image/*" capture="environment"/>
        </div>

        <div class="preview" id="previewBox">
          <img id="previewImg" src="" alt="preview"/>
          <div class="meta">
            <b id="previewName">leaf.jpg</b>
            <span id="previewStatus">Ready for AI diagnosis</span>
          </div>
        </div>

        <div class="cta" style="margin-top:14px;">
          <button class="btn primary" onclick="runDiagnosis()" id="btnAnalyze">🧠 Analyze Image</button>
          <button class="btn blue" onclick="openPage('examPage')" id="btnExamGo">📝 Take Follow-up Exam</button>
          <button class="btn pink" onclick="speakText(getT('uploadVoiceHelp'))" id="btnUploadVoice">🔊 Voice Help</button>
        </div>
      </div>
    </div>

    <!-- RESULT -->
    <div id="resultPage" class="page">
      <div class="card">
        <h2 class="title" id="resultTitle">AI Diagnosis Result</h2>
        <p class="sub" id="resultSub">
          This is a frontend demo result (static dataset). You can connect real AI model later.
        </p>

        <div class="row2">
          <div class="kpi">
            <div>
              <h3 id="detectedDiseaseLabel">Detected Disease</h3>
              <b id="diseaseName">-</b>
            </div>
            <div style="font-size:22px;">🧪</div>
          </div>

          <div class="kpi">
            <div>
              <h3 id="confidenceLabel">Confidence</h3>
              <b id="confidence">-</b>
            </div>
            <div style="font-size:22px;">📌</div>
          </div>
        </div>

        <div class="row2">
          <div class="card" style="background: rgba(255,255,255,0.05);">
            <h3 style="font-size:15px;margin-bottom:8px;" id="symptomsLabel">Symptoms</h3>
            <p class="sub" id="symptoms">Upload & analyze image to see symptoms.</p>

            <h3 style="font-size:15px;margin:10px 0 8px;" id="organicLabel">Organic Remedy</h3>
            <p class="sub" id="organic">-</p>

            <h3 style="font-size:15px;margin:10px 0 8px;" id="chemicalLabel">Chemical Remedy</h3>
            <p class="sub" id="chemical">-</p>

            <div class="cta" style="margin-top:12px;">
              <button class="btn blue" onclick="openPage('chatPage')" id="btnAskChat">💬 Ask AI About Remedy</button>
              <button class="btn pink" onclick="readResultAloud()" id="btnReadResult">🔊 Read Result</button>
            </div>
          </div>

          <div class="card" style="background: rgba(255,255,255,0.05);">
            <h3 style="font-size:15px;margin-bottom:8px;" id="recoveryLabel">Crop Recovery Score</h3>
            <p class="sub" id="recoverySub">Improves after follow-up exam answers.</p>

            <div class="progressBar">
              <div class="progressFill" id="scoreFill"></div>
            </div>

            <p class="sub" style="margin-top:8px;">
              <span id="recoveryScoreLabel">Recovery Score:</span>
              <b id="scoreText">0%</b>
            </p>

            <div class="cta" style="margin-top:12px;">
              <button class="btn primary" onclick="openPage('examPage')" id="btnImprove">🩺 Improve Accuracy</button>
              <button class="btn yellow" onclick="toast(getT('preventionTip'))" id="btnTip">✨ Prevention Tip</button>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- EXAM -->
    <div id="examPage" class="page">
      <div class="card">
        <h2 class="title" id="examTitle">Follow-up Exam (Adaptive Diagnosis)</h2>
        <p class="sub" id="examSub">
          Answer symptom questions. Based on answers, recovery score increases.
        </p>

        <div class="question">
          <h4 id="q1">1) Are there yellow spots on the upper leaf surface?</h4>
          <div class="opts">
            <button class="opt" onclick="choose(this, 10)" id="yes1">Yes</button>
            <button class="opt" onclick="choose(this, 2)" id="no1">No</button>
          </div>
        </div>

        <div class="question">
          <h4 id="q2">2) Do you see fungal/mold growth under the leaves?</h4>
          <div class="opts">
            <button class="opt" onclick="choose(this, 12)" id="yes2">Yes</button>
            <button class="opt" onclick="choose(this, 3)" id="no2">No</button>
          </div>
        </div>

        <div class="question">
          <h4 id="q3">3) How fast is the disease spreading?</h4>
          <div class="opts">
            <button class="opt" onclick="choose(this, 5)" id="slow">Slow</button>
            <button class="opt" onclick="choose(this, 10)" id="medium">Medium</button>
            <button class="opt" onclick="choose(this, 15)" id="fast">Fast</button>
          </div>
        </div>

        <div class="card" style="margin-top:14px;background: rgba(255,255,255,0.05);">
          <h3 style="font-size:15px;margin-bottom:8px;" id="examScoreTitle">Exam Recovery Score</h3>

          <div class="progressBar">
            <div class="progressFill" id="examFill"></div>
          </div>

          <p class="sub" style="margin-top:8px;">
            <span id="examScoreLabel">Score:</span>
            <b id="examScore">0%</b>
          </p>

          <div class="cta" style="margin-top:12px;">
            <button class="btn primary" onclick="applyExamScore()" id="btnApply">✅ Apply Score to Result</button>
            <button class="btn blue" onclick="openPage('resultPage')" id="btnView">👀 View Result</button>
            <button class="btn pink" onclick="speakText(getT('examVoiceHelp'))" id="btnExamVoice">🔊 Voice Help</button>
          </div>
        </div>
      </div>
    </div>

    <!-- RESEARCH -->
    <div id="researchPage" class="page">
      <div class="card">
        <h2 class="title" id="researchTitle">Research Connection</h2>
        <p class="sub" id="researchSub">
          Connect farmers with verified research and expert support.
        </p>

        <div class="grid3">
          <div class="mini">
            <h4 id="r1">📄 Research Papers</h4>
            <p id="r1Sub">CNN, MobileNet, plant disease detection studies, datasets.</p>
            <button class="btn primary" style="margin-top:10px;" onclick="toast(getT('demoOpen'))" id="r1Btn">Open</button>
          </div>

          <div class="mini">
            <h4 id="r2">🏫 Expert Connect</h4>
            <p id="r2Sub">Connect with agriculture universities and crop specialists.</p>
            <button class="btn blue" style="margin-top:10px;" onclick="toast(getT('demoConnect'))" id="r2Btn">Connect</button>
          </div>

          <div class="mini">
            <h4 id="r3">☎️ Help Desk</h4>
            <p id="r3Sub">Guidance for pesticide safety and crop recovery steps.</p>
            <button class="btn yellow" style="margin-top:10px;" onclick="toast(getT('demoHelp'))" id="r3Btn">Contact</button>
          </div>
        </div>

        <div class="mini" style="margin-top:14px;">
          <h4 id="adaptiveTitle">🧠 Adaptive Diagnosis Idea</h4>
          <p class="sub" id="adaptiveSub" style="margin:0">
            AI predicts disease from image. Follow-up exam confirms symptoms.
            Then system updates confidence + recovery score.
          </p>
        </div>
      </div>
    </div>

    <!-- DASHBOARD -->
    <div id="dashboardPage" class="page">
      <div class="card">
        <h2 class="title" id="dashTitle">Dashboard</h2>
        <p class="sub" id="dashSub">Stores diagnosis history after applying exam score.</p>

        <table class="table">
          <thead>
            <tr>
              <th id="th1">Date</th>
              <th id="th2">Crop</th>
              <th id="th3">Disease</th>
              <th id="th4">Confidence</th>
              <th id="th5">Recovery Score</th>
            </tr>
          </thead>
          <tbody id="historyTable">
            <tr>
              <td>2026-01-29</td>
              <td>Tomato</td>
              <td>Leaf Mold</td>
              <td>92%</td>
              <td>78%</td>
            </tr>
          </tbody>
        </table>

        <div class="mini" style="margin-top:14px;">
          <h4 id="noteTitle">📝 Farm Notes (Unique)</h4>
          <p class="sub" id="noteSub">Write quick notes like "sprayed neem today". Saved in browser.</p>
          <div class="chatInputRow" style="margin-top:10px;">
            <input class="chatInput" id="farmNote" placeholder="Type your farm note..."/>
            <button class="btn primary" onclick="saveNote()" id="saveNoteBtn">💾 Save</button>
          </div>
          <p class="sub" style="margin-top:10px;" id="savedNoteText"></p>
        </div>
      </div>
    </div>

    <!-- AI CHAT -->
    <div id="chatPage" class="page">
      <div class="card">
        <h2 class="title" id="chatTitle">AI Chat Support (Remedies)</h2>
        <p class="sub" id="chatSub">
          Ask questions like: "What to do for leaf mold?" or "How to prevent blight?"
        </p>

        <div class="chatWrap">
          <div class="chatBox" id="chatBox">
            <div class="msg bot" id="botHello"></div>
          </div>

          <div class="chatInputRow">
            <input class="chatInput" id="chatInput" placeholder="Type your question..."/>
            <button class="btn blue" onclick="sendChat()" id="sendBtn">📩 Send</button>
            <button class="btn pink" onclick="voiceToText()" id="micBtn">🎤 Speak</button>
            <button class="btn yellow" onclick="quickExplain()" id="explainBtn">✨ Explain Disease</button>
          </div>
        </div>
      </div>
    </div>

    <div class="footer" id="footerText">
      ©️ 2026 CropCare AI | Single Page Frontend Prototype (Multilingual + Voice + Chat)
    </div>
  </div>

  <!-- Toast -->
  <div class="toast" id="toast"></div>

  <!-- Floating Voice Assistant -->
  <button class="voiceFab" onclick="voiceAssistantMenu()">
    🔊 <small id="voiceFabText">Voice</small>
  </button>

  <script>
    // =========================
    // MULTI-LANGUAGE TEXT
    // =========================
    const T = {
      en:{
        navHome:"Home", navUpload:"Upload", navResult:"Result", navExam:"Follow-up Exam", navResearch:"Research", navDashboard:"Dashboard", navChat:"AI Chat",
        brandTitle:"CropCare AI", brandSub:"AI Detection • Remedies • Recovery Score",

        homeTitle:"AI-Based Crop Disease Detection & Remedy System",
        homeSub:"Upload a crop leaf image using your phone camera or file upload. Get disease prediction, remedies, adaptive follow-up exam, crop recovery scoring, voice assistant, and AI chat support in one colourful website.",
        b1:"File / Camera Upload", b2:"Adaptive Diagnosis", b3:"Recovery Score", b4:"Voice Assistant", b5:"AI Remedy Chat",
        btnStart:"🚀 Start Upload", btnChat:"💬 Ask AI Chat", btnVoice:"🔊 Voice Guide",
        homeCard1:"Smart Detection", homeCard1Sub:"AI prediction + symptom exam improves accuracy.",
        homeCard2:"Remedies", homeCard2Sub:"Organic + chemical remedy suggestions with prevention.",
        homeCard3:"Recovery Score", homeCard3Sub:"Shows recovery chances and farmer action impact.",
        quickTitle:"Quick Actions", quickSub:"Click any option to open that module.",
        qa1:"📤 Upload Leaf Image", qa1Sub:"Upload crop image using file or camera.",
        qa2:"📝 Follow-up Exam", qa2Sub:"Answer symptom questions for better accuracy.",
        qa3:"📊 Dashboard", qa3Sub:"Track previous diagnoses & recovery history.",
        qa4:"💬 AI Chat Support", qa4Sub:"Ask remedy doubts in your language.",
        uniqueTitle:"✨ Unique Feature: Weather Risk Alert (Demo)",
        uniqueSub:"Based on humid climate, fungus diseases spread faster. Use ventilation & avoid overwatering.",
        btnWeather:"🌦 Check Weather Risk",

        uploadTitle:"Upload Crop Leaf Image",
        uploadSub:"Upload from your device gallery OR directly use camera. Camera opens mobile camera app.",
        uploadOptionsTitle:"Upload Options", uploadOptionsSub:"Choose file or capture image using camera.",
        fileLabel:"📁 Upload from Files", cameraLabel:"📷 Capture using Camera",
        btnAnalyze:"🧠 Analyze Image", btnExamGo:"📝 Take Follow-up Exam", btnUploadVoice:"🔊 Voice Help",

        resultTitle:"AI Diagnosis Result",
        resultSub:"This is a frontend demo result (static dataset). You can connect real AI model later.",
        detectedDiseaseLabel:"Detected Disease", confidenceLabel:"Confidence",
        symptomsLabel:"Symptoms", organicLabel:"Organic Remedy", chemicalLabel:"Chemical Remedy",
        btnAskChat:"💬 Ask AI About Remedy", btnReadResult:"🔊 Read Result",
        recoveryLabel:"Crop Recovery Score", recoverySub:"Improves after follow-up exam answers.",
        recoveryScoreLabel:"Recovery Score:", btnImprove:"🩺 Improve Accuracy", btnTip:"✨ Prevention Tip",

        examTitle:"Follow-up Exam (Adaptive Diagnosis)",
        examSub:"Answer symptom questions. Based on answers, recovery score increases.",
        q1:"1) Are there yellow spots on the upper leaf surface?",
        q2:"2) Do you see fungal/mold growth under the leaves?",
        q3:"3) How fast is the disease spreading?",
        yes:"Yes", no:"No", slow:"Slow", medium:"Medium", fast:"Fast",
        examScoreTitle:"Exam Recovery Score", examScoreLabel:"Score:",
        btnApply:"✅ Apply Score to Result", btnView:"👀 View Result", btnExamVoice:"🔊 Voice Help",

        researchTitle:"Research Connection",
        researchSub:"Connect farmers with verified research and expert support.",
        r1:"📄 Research Papers", r1Sub:"CNN, MobileNet, plant disease detection studies, datasets.", r1Btn:"Open",
        r2:"🏫 Expert Connect", r2Sub:"Connect with agriculture universities and crop specialists.", r2Btn:"Connect",
        r3:"☎️ Help Desk", r3Sub:"Guidance for pesticide safety and crop recovery steps.", r3Btn:"Contact",
        adaptiveTitle:"🧠 Adaptive Diagnosis Idea",
        adaptiveSub:"AI predicts disease from image. Follow-up exam confirms symptoms. Then system updates confidence + recovery score.",

        dashTitle:"Dashboard", dashSub:"Stores diagnosis history after applying exam score.",
        th1:"Date", th2:"Crop", th3:"Disease", th4:"Confidence", th5:"Recovery Score",
        noteTitle:"📝 Farm Notes (Unique)", noteSub:"Write quick notes like 'sprayed neem today'. Saved in browser.",
        saveNoteBtn:"💾 Save",

        chatTitle:"AI Chat Support (Remedies)",
        chatSub:"Ask questions like: 'What to do for leaf mold?' or 'How to prevent blight?'",
        sendBtn:"📩 Send", micBtn:"🎤 Speak", explainBtn:"✨ Explain Disease",
        footerText:"©️ 2026 CropCare AI | Single Page Frontend Prototype (Multilingual + Voice + Chat)",

        botHello:"Hello farmer 👋 I am CropCare AI Assistant. Ask me about remedies, prevention, or spraying steps!",
        voiceFabText:"Voice",
        voiceIntro:"Welcome! I can guide you. Click Upload, take photo, analyze, then check remedies.",
        uploadVoiceHelp:"Upload leaf photo from gallery or capture using camera, then click Analyze Image.",
        examVoiceHelp:"Answer questions and apply score to improve recovery score.",
        preventionTip:"Tip: Avoid overwatering. Remove infected leaves early. Keep good air flow.",
        weatherToast:"Weather risk is HIGH today (demo). Fungus can spread fast. Avoid wet leaves at night.",
        demoOpen:"Demo: Research papers opened!",
        demoConnect:"Demo: Expert connect opened!",
        demoHelp:"Demo: Help desk opened!",
        noteSaved:"Note saved successfully!",
      },

      te:{
        navHome:"హోమ్", navUpload:"అప్‌లోడ్", navResult:"ఫలితం", navExam:"ఫాలో-అప్ పరీక్ష", navResearch:"రిసెర్చ్", navDashboard:"డ్యాష్‌బోర్డ్", navChat:"AI చాట్",
        brandTitle:"క్రాప్‌కేర్ AI", brandSub:"AI గుర్తింపు • పరిష్కారాలు • రికవరీ స్కోర్",

        homeTitle:"AI ఆధారిత పంట వ్యాధి గుర్తింపు & పరిష్కార వ్యవస్థ",
        homeSub:"మీ ఫోన్ కెమెరా లేదా ఫైల్ ద్వారా ఆకుల చిత్రాన్ని అప్‌లోడ్ చేయండి. వ్యాధి అంచనా, పరిష్కారాలు, అడాప్టివ్ పరీక్ష, రికవరీ స్కోర్, వాయిస్ అసిస్టెంట్ మరియు AI చాట్ సపోర్ట్—all in one.",
        b1:"ఫైల్ / కెమెరా అప్‌లోడ్", b2:"అడాప్టివ్ డయాగ్నోసిస్", b3:"రికవరీ స్కోర్", b4:"వాయిస్ అసిస్టెంట్", b5:"AI చాట్",
        btnStart:"🚀 అప్‌లోడ్ ప్రారంభించండి", btnChat:"💬 AI చాట్ అడగండి", btnVoice:"🔊 వాయిస్ గైడ్",
        homeCard1:"స్మార్ట్ డిటెక్షన్", homeCard1Sub:"AI అంచనా + లక్షణాల పరీక్ష ద్వారా ఖచ్చితత్వం పెరుగుతుంది.",
        homeCard2:"పరిష్కారాలు", homeCard2Sub:"ఆర్గానిక్ + కెమికల్ పరిష్కారాలు & నివారణ సూచనలు.",
        homeCard3:"రికవరీ స్కోర్", homeCard3Sub:"పంట కోలుకునే అవకాశాన్ని చూపిస్తుంది.",
        quickTitle:"త్వరిత ఎంపికలు", quickSub:"ఏదైనా ఆప్షన్ క్లిక్ చేస్తే ఓపెన్ అవుతుంది.",
        qa1:"📤 ఆకుల చిత్రం అప్‌లోడ్", qa1Sub:"ఫైల్ లేదా కెమెరాతో అప్‌లోడ్ చేయండి.",
        qa2:"📝 ఫాలో-అప్ పరీక్ష", qa2Sub:"లక్షణ ప్రశ్నలకు సమాధానం ఇవ్వండి.",
        qa3:"📊 డ్యాష్‌బోర్డ్", qa3Sub:"గత ఫలితాలు & స్కోర్ హిస్టరీ చూడండి.",
        qa4:"💬 AI చాట్ సపోర్ట్", qa4Sub:"మీ భాషలో సందేహాలు అడగండి.",
        uniqueTitle:"✨ ప్రత్యేక ఫీచర్: వాతావరణ ప్రమాద అలర్ట్ (డెమో)",
        uniqueSub:"తేమ ఎక్కువైతే ఫంగస్ వ్యాధులు వేగంగా వ్యాపిస్తాయి. గాలి ప్రవాహం పెంచండి.",
        btnWeather:"🌦 వాతావరణ ప్రమాదం చూడండి",

        uploadTitle:"పంట ఆకుల చిత్రం అప్‌లోడ్",
        uploadSub:"గ్యాలరీ నుండి లేదా కెమెరాతో నేరుగా అప్‌లోడ్ చేయండి. మొబైల్‌లో కెమెరా ఓపెన్ అవుతుంది.",
        uploadOptionsTitle:"అప్‌లోడ్ ఎంపికలు", uploadOptionsSub:"ఫైల్ లేదా కెమెరాతో అప్‌లోడ్ చేయండి.",
        fileLabel:"📁 ఫైల్ నుండి అప్‌లోడ్", cameraLabel:"📷 కెమెరాతో తీసి అప్‌లోడ్",
        btnAnalyze:"🧠 చిత్రాన్ని విశ్లేషించండి", btnExamGo:"📝 ఫాలో-అప్ పరీక్ష", btnUploadVoice:"🔊 వాయిస్ సహాయం",

        resultTitle:"AI ఫలితం",
        resultSub:"ఇది ఫ్రంట్ ఎండ్ డెమో. తర్వాత నిజమైన AI మోడల్ కనెక్ట్ చేయొచ్చు.",
        detectedDiseaseLabel:"గుర్తించిన వ్యాధి", confidenceLabel:"ఖచ్చితత్వం",
        symptomsLabel:"లక్షణాలు", organicLabel:"ఆర్గానిక్ పరిష్కారం", chemicalLabel:"కెమికల్ పరిష్కారం",
        btnAskChat:"💬 పరిష్కారం గురించి AI చాట్", btnReadResult:"🔊 ఫలితం చదవండి",
        recoveryLabel:"పంట రికవరీ స్కోర్", recoverySub:"పరీక్ష తర్వాత స్కోర్ పెరుగుతుంది.",
        recoveryScoreLabel:"రికవరీ స్కోర్:", btnImprove:"🩺 ఖచ్చితత్వం పెంచండి", btnTip:"✨ నివారణ టిప్",

        examTitle:"ఫాలో-అప్ పరీక్ష (అడాప్టివ్ డయాగ్నోసిస్)",
        examSub:"ప్రశ్నలకు సమాధానం ఇవ్వండి. స్కోర్ పెరుగుతుంది.",
        q1:"1) పై భాగంలో పసుపు మచ్చలు ఉన్నాయా?",
        q2:"2) ఆకుల క్రింద ఫంగస్/మోల్డ్ ఉందా?",
        q3:"3) వ్యాధి ఎంత వేగంగా వ్యాపిస్తోంది?",
        yes:"అవును", no:"కాదు", slow:"నెమ్మదిగా", medium:"మధ్యమం", fast:"వేగంగా",
        examScoreTitle:"పరీక్ష రికవరీ స్కోర్", examScoreLabel:"స్కోర్:",
        btnApply:"✅ స్కోర్ అప్లై చేయండి", btnView:"👀 ఫలితం చూడండి", btnExamVoice:"🔊 వాయిస్ సహాయం",

        researchTitle:"రిసెర్చ్ కనెక్షన్",
        researchSub:"నమ్మదగిన రిసెర్చ్ & నిపుణుల సహాయం.",
        r1:"📄 రిసెర్చ్ పేపర్లు", r1Sub:"CNN, MobileNet, డేటాసెట్లు.", r1Btn:"ఓపెన్",
        r2:"🏫 నిపుణులతో కనెక్ట్", r2Sub:"వ్యవసాయ యూనివర్సిటీ నిపుణులు.", r2Btn:"కనెక్ట్",
        r3:"☎️ హెల్ప్ డెస్క్", r3Sub:"సేఫ్టీ & రికవరీ గైడెన్స్.", r3Btn:"సంప్రదించండి",
        adaptiveTitle:"🧠 అడాప్టివ్ డయాగ్నోసిస్ ఐడియా",
        adaptiveSub:"AI చిత్రంతో వ్యాధి అంచనా వేస్తుంది. పరీక్షతో నిర్ధారణ అవుతుంది. స్కోర్ అప్‌డేట్ అవుతుంది.",

        dashTitle:"డ్యాష్‌బోర్డ్", dashSub:"గత ఫలితాల హిస్టరీ.",
        th1:"తేదీ", th2:"పంట", th3:"వ్యాధి", th4:"ఖచ్చితత్వం", th5:"రికవరీ స్కోర్",
        noteTitle:"📝 ఫార్మ్ నోట్స్", noteSub:"ఉదా: 'ఈరోజు నీమ్ స్ప్రే చేశాను'. బ్రౌజర్‌లో సేవ్ అవుతుంది.",
        saveNoteBtn:"💾 సేవ్",

        chatTitle:"AI చాట్ సపోర్ట్ (పరిష్కారాలు)",
        chatSub:"ఉదా: 'లీఫ్ మోల్డ్ కి ఏమి చేయాలి?' అని అడగండి.",
        sendBtn:"📩 పంపండి", micBtn:"🎤 మాట్లాడండి", explainBtn:"✨ వ్యాధి వివరించు",
        footerText:"©️ 2026 CropCare AI | మల్టీ-లాంగ్వేజ్ + వాయిస్ + చాట్",


        botHello:"హలో రైతు గారు 👋 నేను CropCare AI అసిస్టెంట్. పరిష్కారాలు, నివారణ గురించి అడగండి!",
        voiceFabText:"వాయిస్",
        voiceIntro:"స్వాగతం! అప్‌లోడ్ చేసి ఫోటో తీసి విశ్లేషించండి. తర్వాత పరిష్కారాలు చూడండి.",
        uploadVoiceHelp:"గ్యాలరీ లేదా కెమెరా ద్వారా ఫోటో అప్‌లోడ్ చేసి Analyze క్లిక్ చేయండి.",
        examVoiceHelp:"ప్రశ్నలకు సమాధానం ఇచ్చి స్కోర్ అప్లై చేయండి.",
        preventionTip:"టిప్: ఎక్కువ నీరు పెట్టకండి. ఇన్ఫెక్టెడ్ ఆకులు తొలగించండి.",
        weatherToast:"ఈరోజు వాతావరణ ప్రమాదం ఎక్కువ (డెమో). ఆకులు రాత్రి తడి కాకుండా చూడండి.",
        demoOpen:"డెమో: పేపర్లు ఓపెన్ అయ్యాయి!",
        demoConnect:"డెమో: నిపుణులతో కనెక్ట్!",
        demoHelp:"డెమో: హెల్ప్ డెస్క్ ఓపెన్!",
        noteSaved:"నోట్ సేవ్ అయ్యింది!",
      },

      hi:{
        navHome:"होम", navUpload:"अपलोड", navResult:"रिजल्ट", navExam:"फॉलो-अप टेस्ट", navResearch:"रिसर्च", navDashboard:"डैशबोर्ड", navChat:"AI चैट",
        brandTitle:"CropCare AI", brandSub:"AI डिटेक्शन • उपाय • रिकवरी स्कोर",

        homeTitle:"AI आधारित फसल रोग पहचान और उपाय प्रणाली",
        homeSub:"फोन कैमरा या फाइल से पत्ते की फोटो अपलोड करें। रोग पहचान, उपाय, फॉलो-अप टेस्ट, रिकवरी स्कोर, वॉइस असिस्टेंट और AI चैट सपोर्ट एक ही वेबसाइट में।",
        b1:"फाइल / कैमरा अपलोड", b2:"एडाप्टिव डायग्नोसिस", b3:"रिकवरी स्कोर", b4:"वॉइस असिस्टेंट", b5:"AI चैट",
        btnStart:"🚀 अपलोड शुरू करें", btnChat:"💬 AI चैट पूछें", btnVoice:"🔊 वॉइस गाइड",
        homeCard1:"स्मार्ट डिटेक्शन", homeCard1Sub:"AI + लक्षण टेस्ट से सटीकता बढ़ती है।",
        homeCard2:"उपाय", homeCard2Sub:"ऑर्गेनिक + केमिकल उपाय और रोकथाम।",
        homeCard3:"रिकवरी स्कोर", homeCard3Sub:"फसल के ठीक होने की संभावना दिखाता है।",
        quickTitle:"क्विक एक्शन", quickSub:"किसी भी विकल्प पर क्लिक करें।",
        qa1:"📤 पत्ते की फोटो अपलोड", qa1Sub:"फाइल या कैमरा से अपलोड करें।",
        qa2:"📝 फॉलो-अप टेस्ट", qa2Sub:"लक्षण प्रश्नों का उत्तर दें।",
        qa3:"📊 डैशबोर्ड", qa3Sub:"पिछले रिजल्ट और स्कोर देखें।",
        qa4:"💬 AI चैट सपोर्ट", qa4Sub:"अपनी भाषा में सवाल पूछें।",
        uniqueTitle:"✨ यूनिक फीचर: मौसम जोखिम अलर्ट (डेमो)",
        uniqueSub:"नमी ज्यादा होने पर फंगस रोग तेजी से फैलते हैं।",
        btnWeather:"🌦 मौसम जोखिम देखें",

        uploadTitle:"फसल पत्ते की फोटो अपलोड करें",
        uploadSub:"गैलरी से या कैमरा से फोटो लें। मोबाइल में कैमरा खुलेगा।",
        uploadOptionsTitle:"अपलोड विकल्प", uploadOptionsSub:"फाइल चुनें या कैमरा से फोटो लें।",
        fileLabel:"📁 फाइल से अपलोड", cameraLabel:"📷 कैमरा से फोटो लें",
        btnAnalyze:"🧠 फोटो जांचें", btnExamGo:"📝 फॉलो-अप टेस्ट", btnUploadVoice:"🔊 वॉइस मदद",

        resultTitle:"AI रिजल्ट",
        resultSub:"यह फ्रंटएंड डेमो है। बाद में असली AI मॉडल जोड़ सकते हैं।",
        detectedDiseaseLabel:"पहचाना गया रोग", confidenceLabel:"कॉन्फिडेंस",
        symptomsLabel:"लक्षण", organicLabel:"ऑर्गेनिक उपाय", chemicalLabel:"केमिकल उपाय",
        btnAskChat:"💬 उपाय के लिए AI चैट", btnReadResult:"🔊 रिजल्ट सुनें",
        recoveryLabel:"फसल रिकवरी स्कोर", recoverySub:"टेस्ट के बाद स्कोर बढ़ता है।",
        recoveryScoreLabel:"रिकवरी स्कोर:", btnImprove:"🩺 सटीकता बढ़ाएं", btnTip:"✨ रोकथाम टिप",

        examTitle:"फॉलो-अप टेस्ट (एडाप्टिव डायग्नोसिस)",
        examSub:"प्रश्नों का उत्तर दें। स्कोर बढ़ेगा।",
        q1:"1) क्या पत्ते के ऊपर पीले धब्बे हैं?",
        q2:"2) क्या पत्ते के नीचे फंगस/मोल्ड है?",
        q3:"3) रोग कितनी तेजी से फैल रहा है?",
        yes:"हाँ", no:"नहीं", slow:"धीमा", medium:"मध्यम", fast:"तेज",
        examScoreTitle:"टेस्ट रिकवरी स्कोर", examScoreLabel:"स्कोर:",
        btnApply:"✅ स्कोर लागू करें", btnView:"👀 रिजल्ट देखें", btnExamVoice:"🔊 वॉइस मदद",

        researchTitle:"रिसर्च कनेक्शन",
        researchSub:"सत्यापित रिसर्च और विशेषज्ञ सहायता।",
        r1:"📄 रिसर्च पेपर", r1Sub:"CNN, MobileNet, डेटासेट्स।", r1Btn:"खोलें",
        r2:"🏫 एक्सपर्ट कनेक्ट", r2Sub:"कृषि विशेषज्ञों से संपर्क।", r2Btn:"कनेक्ट",
        r3:"☎️ हेल्प डेस्क", r3Sub:"सेफ्टी और रिकवरी गाइड।", r3Btn:"संपर्क करें",
        adaptiveTitle:"🧠 एडाप्टिव डायग्नोसिस आइडिया",
        adaptiveSub:"AI फोटो से रोग बताता है, टेस्ट से पुष्टि होती है, फिर स्कोर अपडेट होता है।",

        dashTitle:"डैशबोर्ड", dashSub:"टेस्ट स्कोर लागू करने के बाद हिस्ट्री सेव होती है।",
        th1:"तारीख", th2:"फसल", th3:"रोग", th4:"कॉन्फिडेंस", th5:"रिकवरी स्कोर",
        noteTitle:"📝 फार्म नोट्स", noteSub:"जैसे 'आज नीम स्प्रे किया'. ब्राउज़र में सेव होगा।",
        saveNoteBtn:"💾 सेव",

        chatTitle:"AI चैट सपोर्ट (उपाय)",
        chatSub:"जैसे: 'लीफ मोल्ड का उपाय?' या 'ब्लाइट रोकथाम?'",
        sendBtn:"📩 भेजें", micBtn:"🎤 बोलें", explainBtn:"✨ रोग समझाएं",
        footerText:"©️ 2026 CropCare AI | मल्टी-लैंग्वेज + वॉइस + चैट",

        botHello:"नमस्ते किसान 👋 मैं CropCare AI असिस्टेंट हूँ। उपाय, रोकथाम, स्प्रे के बारे में पूछें!",
        voiceFabText:"वॉइस",
        voiceIntro:"स्वागत है! अपलोड करें, फोटो लें, जांचें और उपाय देखें।",
        uploadVoiceHelp:"गैलरी या कैमरा से फोटो अपलोड करें और Analyze पर क्लिक करें।",
        examVoiceHelp:"प्रश्नों का उत्तर दें और स्कोर लागू करें।",
        preventionTip:"टिप: ज्यादा पानी न दें। संक्रमित पत्ते हटाएं।",
        weatherToast:"आज मौसम जोखिम ज्यादा है (डेमो). फंगस तेजी से फैल सकता है।",
        demoOpen:"डेमो: पेपर खुल गए!",
        demoConnect:"डेमो: एक्सपर्ट कनेक्ट!",
        demoHelp:"डेमो: हेल्प डेस्क खुला!",
        noteSaved:"नोट सेव हो गया!",
      },

      ta:{
        navHome:"முகப்பு", navUpload:"பதிவேற்றம்", navResult:"முடிவு", navExam:"பின்தொடர் தேர்வு", navResearch:"ஆராய்ச்சி", navDashboard:"டாஷ்போர்டு", navChat:"AI அரட்டை",
        brandTitle:"CropCare AI", brandSub:"AI கண்டறிதல் • தீர்வுகள் • மீட்பு மதிப்பெண்",

        homeTitle:"AI அடிப்படையிலான பயிர் நோய் கண்டறிதல் & தீர்வு அமைப்பு",
        homeSub:"மொபைல் கேமரா அல்லது கோப்பில் இருந்து இலை படத்தை பதிவேற்றுங்கள். நோய் கண்டறிதல், தீர்வுகள், பின்தொடர் தேர்வு, மீட்பு மதிப்பெண், குரல் உதவி மற்றும் AI அரட்டை அனைத்தும் ஒரே தளத்தில்.",
        b1:"கோப்பு / கேமரா பதிவேற்றம்", b2:"அடாப்டிவ் டயக்னோசிஸ்", b3:"மீட்பு மதிப்பெண்", b4:"குரல் உதவி", b5:"AI அரட்டை",
        btnStart:"🚀 பதிவேற்றம் தொடங்கு", btnChat:"💬 AI அரட்டை", btnVoice:"🔊 குரல் வழிகாட்டி",
        homeCard1:"ஸ்மார்ட் கண்டறிதல்", homeCard1Sub:"AI + அறிகுறி தேர்வு துல்லியத்தை உயர்த்தும்.",
        homeCard2:"தீர்வுகள்", homeCard2Sub:"ஆர்கானிக் + கெமிக்கல் தீர்வுகள் & தடுப்பு வழிகள்.",
        homeCard3:"மீட்பு மதிப்பெண்", homeCard3Sub:"பயிர் மீட்பு வாய்ப்பை காட்டும்.",
        quickTitle:"விரைவு தேர்வுகள்", quickSub:"ஏதேனும் கிளிக் செய்தால் திறக்கும்.",
        qa1:"📤 இலை படம் பதிவேற்றம்", qa1Sub:"கோப்பு அல்லது கேமரா மூலம் பதிவேற்றவும்.",
        qa2:"📝 பின்தொடர் தேர்வு", qa2Sub:"அறிகுறி கேள்விகளுக்கு பதிலளிக்கவும்.",
        qa3:"📊 டாஷ்போர்டு", qa3Sub:"முந்தைய முடிவுகள் & மதிப்பெண் வரலாறு.",
        qa4:"💬 AI அரட்டை உதவி", qa4Sub:"உங்கள் மொழியில் கேளுங்கள்.",
        uniqueTitle:"✨ தனிப்பட்ட அம்சம்: வானிலை அபாய எச்சரிக்கை (டெமோ)",
        uniqueSub:"ஈரப்பதம் அதிகமிருந்தால் பூஞ்சை நோய்கள் வேகமாக பரவும்.",
        btnWeather:"🌦 வானிலை அபாயம்",

        uploadTitle:"பயிர் இலை படம் பதிவேற்றம்",
        uploadSub:"கேலரி அல்லது கேமரா மூலம் பதிவேற்றலாம். மொபைலில் கேமரா திறக்கும்.",
        uploadOptionsTitle:"பதிவேற்ற விருப்பங்கள்", uploadOptionsSub:"கோப்பு அல்லது கேமரா தேர்வு செய்யவும்.",
        fileLabel:"📁 கோப்பில் இருந்து", cameraLabel:"📷 கேமரா மூலம்",
        btnAnalyze:"🧠 படம் பகுப்பாய்வு", btnExamGo:"📝 பின்தொடர் தேர்வு", btnUploadVoice:"🔊 குரல் உதவி",

        resultTitle:"AI முடிவு",
        resultSub:"இது முன்பக்கம் டெமோ. பின்னர் உண்மையான AI மாடல் இணைக்கலாம்.",
        detectedDiseaseLabel:"கண்டறியப்பட்ட நோய்", confidenceLabel:"நம்பிக்கை",
        symptomsLabel:"அறிகுறிகள்", organicLabel:"ஆர்கானிக் தீர்வு", chemicalLabel:"கெமிக்கல் தீர்வு",
        btnAskChat:"💬 தீர்வு பற்றி AI அரட்டை", btnReadResult:"🔊 முடிவை வாசி",
        recoveryLabel:"மீட்பு மதிப்பெண்", recoverySub:"தேர்வுக்குப் பிறகு மேம்படும்.",
        recoveryScoreLabel:"மீட்பு மதிப்பெண்:", btnImprove:"🩺 துல்லியம் மேம்படுத்து", btnTip:"✨ தடுப்பு குறிப்புகள்",

        examTitle:"பின்தொடர் தேர்வு (அடாப்டிவ் டயக்னோசிஸ்)",
        examSub:"கேள்விகளுக்கு பதில் அளிக்கவும். மதிப்பெண் உயரும்.",
        q1:"1) இலை மேற்பரப்பில் மஞ்சள் புள்ளிகள் உள்ளதா?",
        q2:"2) இலை கீழே பூஞ்சை/மோல்ட் உள்ளதா?",
        q3:"3) நோய் எவ்வளவு வேகமாக பரவுகிறது?",
        yes:"ஆம்", no:"இல்லை", slow:"மெது", medium:"நடுத்தரம்", fast:"வேகம்",
        examScoreTitle:"தேர்வு மீட்பு மதிப்பெண்", examScoreLabel:"மதிப்பெண்:",
        btnApply:"✅ மதிப்பெண் பயன்படுத்தவும்", btnView:"👀 முடிவு", btnExamVoice:"🔊 குரல் உதவி",

        researchTitle:"ஆராய்ச்சி இணைப்பு",
        researchSub:"நம்பகமான ஆராய்ச்சி மற்றும் நிபுணர் உதவி.",
        r1:"📄 ஆராய்ச்சி கட்டுரைகள்", r1Sub:"CNN, MobileNet, டேட்டாசெட்கள்.", r1Btn:"திற",
        r2:"🏫 நிபுணர் இணைப்பு", r2Sub:"வேளாண் நிபுணர்களுடன் தொடர்பு.", r2Btn:"இணை",
        r3:"☎️ உதவி மையம்", r3Sub:"பாதுகாப்பு & மீட்பு வழிகாட்டி.", r3Btn:"தொடர்பு",
        adaptiveTitle:"🧠 அடாப்டிவ் டயக்னோசிஸ் ஐடியா",
        adaptiveSub:"AI படம் மூலம் நோயை சொல்கிறது, தேர்வு மூலம் உறுதி, பின்னர் மதிப்பெண் புதுப்பிப்பு.",

        dashTitle:"டாஷ்போர்டு", dashSub:"முந்தைய முடிவுகள் சேமிக்கப்படும்.",
        th1:"தேதி", th2:"பயிர்", th3:"நோய்", th4:"நம்பிக்கை", th5:"மீட்பு மதிப்பெண்",
        noteTitle:"📝 பண்ணை குறிப்புகள்", noteSub:"உதா: 'இன்று நீம் ஸ்ப்ரே செய்தேன்'.",
        saveNoteBtn:"💾 சேமி",

        chatTitle:"AI அரட்டை உதவி (தீர்வுகள்)",
        chatSub:"உதா: 'லீஃப் மோல்ட் தீர்வு?' என்று கேளுங்கள்.",
        sendBtn:"📩 அனுப்பு", micBtn:"🎤 பேசு", explainBtn:"✨ நோய் விளக்கம்",
        footerText:"©️ 2026 CropCare AI | பல மொழி + குரல் + அரட்டை",

        botHello:"வணக்கம் விவசாயி 👋 நான் CropCare AI உதவியாளர். தீர்வு/தடுப்பு பற்றி கேளுங்கள்!",
        voiceFabText:"குரல்",
        voiceIntro:"வரவேற்பு! பதிவேற்றம் செய்து படம் எடுத்து பகுப்பாய்வு செய்யுங்கள்.",
        uploadVoiceHelp:"கேலரி அல்லது கேமரா மூலம் படம் பதிவேற்றி Analyze அழுத்தவும்.",
        examVoiceHelp:"கேள்விகளுக்கு பதில் அளித்து மதிப்பெண் பயன்படுத்தவும்.",
        preventionTip:"குறிப்பு: அதிகமாக தண்ணீர் விட வேண்டாம். பாதிக்கப்பட்ட இலைகளை அகற்றவும்.",
        weatherToast:"இன்று வானிலை அபாயம் அதிகம் (டெமோ). பூஞ்சை வேகமாக பரவும்.",
        demoOpen:"டெமோ: கட்டுரைகள் திறந்தது!",
        demoConnect:"டெமோ: நிபுணர் இணைப்பு!",
        demoHelp:"டெமோ: உதவி மையம் திறந்தது!",
        noteSaved:"குறிப்பு சேமிக்கப்பட்டது!",
      }
    };

    let LANG = "en";
    function getT(key){ return (T[LANG] && T[LANG][key]) ? T[LANG][key] : (T.en[key] || key); }

    function changeLanguage(){
      LANG = document.getElementById("languageSelect").value;

      // NAV
      setText("brandTitle","brandTitle"); setText("brandSub","brandSub");
      setText("navHome","navHome"); setText("navUpload","navUpload"); setText("navResult","navResult");
      setText("navExam","navExam"); setText("navResearch","navResearch"); setText("navDashboard","navDashboard"); setText("navChat","navChat");

      // HOME
      setText("homeTitle","homeTitle"); setText("homeSub","homeSub");
      setText("b1","b1"); setText("b2","b2"); setText("b3","b3"); setText("b4","b4"); setText("b5","b5");
      setText("btnStart","btnStart"); setText("btnChat","btnChat"); setText("btnVoice","btnVoice");
      setText("homeCard1","homeCard1"); setText("homeCard1Sub","homeCard1Sub");
      setText("homeCard2","homeCard2"); setText("homeCard2Sub","homeCard2Sub");
      setText("homeCard3","homeCard3"); setText("homeCard3Sub","homeCard3Sub");
      setText("quickTitle","quickTitle"); setText("quickSub","quickSub");
      setText("qa1","qa1"); setText("qa1Sub","qa1Sub");
      setText("qa2","qa2"); setText("qa2Sub","qa2Sub");
      setText("qa3","qa3"); setText("qa3Sub","qa3Sub");
      setText("qa4","qa4"); setText("qa4Sub","qa4Sub");
      setText("uniqueTitle","uniqueTitle"); setText("uniqueSub","uniqueSub"); setText("btnWeather","btnWeather");

      // UPLOAD
      setText("uploadTitle","uploadTitle"); setText("uploadSub","uploadSub");
      setText("uploadOptionsTitle","uploadOptionsTitle"); setText("uploadOptionsSub","uploadOptionsSub");
      setText("fileLabel","fileLabel"); setText("cameraLabel","cameraLabel");
      setText("btnAnalyze","btnAnalyze"); setText("btnExamGo","btnExamGo"); setText("btnUploadVoice","btnUploadVoice");

      // RESULT
      setText("resultTitle","resultTitle"); setText("resultSub","resultSub");
      setText("detectedDiseaseLabel","detectedDiseaseLabel"); setText("confidenceLabel","confidenceLabel");
      setText("symptomsLabel","symptomsLabel"); setText("organicLabel","organicLabel"); setText("chemicalLabel","chemicalLabel");
      setText("btnAskChat","btnAskChat"); setText("btnReadResult","btnReadResult");
      setText("recoveryLabel","recoveryLabel"); setText("recoverySub","recoverySub");
      setText("recoveryScoreLabel","recoveryScoreLabel");
      setText("btnImprove","btnImprove"); setText("btnTip","btnTip");

      // EXAM
      setText("examTitle","examTitle"); setText("examSub","examSub");
      setText("q1","q1"); setText("q2","q2"); setText("q3","q3");
      setText("yes1","yes"); setText("no1","no");
      setText("yes2","yes"); setText("no2","no");
      setText("slow","slow"); setText("medium","medium"); setText("fast","fast");
      setText("examScoreTitle","examScoreTitle"); setText("examScoreLabel","examScoreLabel");
      setText("btnApply","btnApply"); setText("btnView","btnView"); setText("btnExamVoice","btnExamVoice");

      // RESEARCH
      setText("researchTitle","researchTitle"); setText("researchSub","researchSub");
      setText("r1","r1"); setText("r1Sub","r1Sub"); setText("r1Btn","r1Btn");
      setText("r2","r2"); setText("r2Sub","r2Sub"); setText("r2Btn","r2Btn");
      setText("r3","r3"); setText("r3Sub","r3Sub"); setText("r3Btn","r3Btn");
      setText("adaptiveTitle","adaptiveTitle"); setText("adaptiveSub","adaptiveSub");

      // DASHBOARD
      setText("dashTitle","dashTitle"); setText("dashSub","dashSub");
      setText("th1","th1"); setText("th2","th2"); setText("th3","th3"); setText("th4","th4"); setText("th5","th5");
      setText("noteTitle","noteTitle"); setText("noteSub","noteSub"); setText("saveNoteBtn","saveNoteBtn");

      // CHAT
      setText("chatTitle","chatTitle"); setText("chatSub","chatSub");
      setText("sendBtn","sendBtn"); setText("micBtn","micBtn"); setText("explainBtn","explainBtn");
      document.getElementById("chatInput").placeholder = (LANG==="en" ? "Type your question..." :
        LANG==="te" ? "మీ ప్రశ్న టైప్ చేయండి..." :
        LANG==="hi" ? "अपना सवाल लिखें..." : "உங்கள் கேள்வியை எழுதுங்கள்...");
      setText("footerText","footerText");
      setText("voiceFabText","voiceFabText");

      // Bot hello update
      document.getElementById("botHello").innerText = getT("botHello");
    }

    function setText(id, key){
      const el = document.getElementById(id);
      if(el) el.innerText = getT(key);
    }

    // =========================
    // SPA NAVIGATION
    // =========================
    function openPage(pageId, clickedChip){
      document.querySelectorAll(".page").forEach(p => p.classList.remove("active"));
      const page = document.getElementById(pageId);
      if(page) page.classList.add("active");

      document.querySelectorAll(".chip").forEach(c => c.classList.remove("active"));
      if(clickedChip) clickedChip.classList.add("active");
      else {
        const chip = document.querySelector(`.chip[data-page="${pageId}"]`);
        if(chip) chip.classList.add("active");
      }

      window.scrollTo({top:0, behavior:"smooth"});
    }

    // =========================
    // UPLOAD PREVIEW
    // =========================
    const fileUpload = document.getElementById("fileUpload");
    const cameraUpload = document.getElementById("cameraUpload");
    const previewBox = document.getElementById("previewBox");
    const previewImg = document.getElementById("previewImg");
    const previewName = document.getElementById("previewName");
    const previewStatus = document.getElementById("previewStatus");

    function showPreview(file){
      if(!file) return;
      previewBox.style.display = "flex";
      previewName.textContent = file.name;
      previewStatus.textContent = (LANG==="en" ? "Image selected successfully ✔" :
        LANG==="te" ? "చిత్రం విజయవంతంగా ఎంపికైంది ✔" :
        LANG==="hi" ? "इमेज सफलतापूर्वक चुनी गई ✔" : "படம் வெற்றிகரமாக தேர்ந்தெடுக்கப்பட்டது ✔");
      previewImg.src = URL.createObjectURL(file);
    }
    fileUpload.addEventListener("change", () => showPreview(fileUpload.files[0]));
    cameraUpload.addEventListener("change", () => showPreview(cameraUpload.files[0]));

    // =========================
    // DISEASE DATASET (DEMO)
    // =========================
    const DISEASES = [
      {
        name: "Tomato Leaf Mold",
        confidence: 92,
        symptoms: "Yellow spots on upper leaf surface, moldy patches under leaves.",
        organic: "Neem oil spray + remove infected leaves + improve ventilation.",
        chemical: "Chlorothalonil fungicide (follow label instructions).",
        baseScore: 78,
        crop: "Tomato"
      },
      {
        name: "Potato Late Blight",
        confidence: 88,
        symptoms: "Dark brown lesions, rapid leaf decay, white fungal growth.",
        organic: "Remove infected plants + avoid overwatering + crop rotation.",
        chemical: "Mancozeb / Metalaxyl (follow label instructions).",
        baseScore: 62,
        crop: "Potato"
      },
      {
        name: "Rice Blast",
        confidence: 90,
        symptoms: "Diamond-shaped lesions with gray centers and brown edges.",
        organic: "Use resistant varieties + balanced fertilizer + proper spacing.",
        chemical: "Tricyclazole fungicide (follow label instructions).",
        baseScore: 71,
        crop: "Rice"
      },
      {
        name: "Healthy",
        confidence: 96,
        symptoms: "No visible disease symptoms. Leaves look healthy and green.",
        organic: "Maintain good irrigation, balanced nutrients, and crop hygiene.",
        chemical: "No chemical required.",
        baseScore: 95,
        crop: "Any"
      }
    ];

    let selectedDisease = null;
    let currentRecoveryScore = 0;
    let examTotalScore = 0;

    function runDiagnosis(){
      const chosenFile = fileUpload.files[0] || cameraUpload.files[0];
      if(!chosenFile){
        alert(
          LANG==="en" ? "Please upload an image using Files or Camera first!" :
          LANG==="te" ? "ముందుగా ఫైల్ లేదా కెమెరా ద్వారా చిత్రం అప్‌లోడ్ చేయండి!" :
          LANG==="hi" ? "पहले फाइल या कैमरा से इमेज अपलोड करें!" :
          "முதலில் கோப்பு அல்லது கேமரா மூலம் படம் பதிவேற்றவும்!"
        );
        openPage("uploadPage");
        return;
      }

      selectedDisease = DISEASES[Math.floor(Math.random() * DISEASES.length)];

      document.getElementById("diseaseName").innerText = selectedDisease.name;
      document.getElementById("confidence").innerText = selectedDisease.confidence + "%";
      document.getElementById("symptoms").innerText = selectedDisease.symptoms;
      document.getElementById("organic").innerText = selectedDisease.organic;
      document.getElementById("chemical").innerText = selectedDisease.chemical;

      currentRecoveryScore = selectedDisease.baseScore;
      animateScore("scoreFill", "scoreText", currentRecoveryScore);

      toast(LANG==="en" ? "AI Analysis completed!" :
        LANG==="te" ? "AI విశ్లేషణ పూర్తైంది!" :
        LANG==="hi" ? "AI विश्लेषण पूरा हुआ!" : "AI பகுப்பாய்வு முடிந்தது!");
      openPage("resultPage");
    }

    function animateScore(fillId, textId, value){
      const fill = document.getElementById(fillId);
      const text = document.getElementById(textId);

      fill.style.width = "0%";
      text.innerText = "0%";

      setTimeout(() => {
        fill.style.width = value + "%";
        text.innerText = value + "%";
      }, 200);
    }

    // =========================
    // EXAM LOGIC
    // =========================
    function choose(btn, value){
      const parent = btn.parentElement;
      [...parent.children].forEach(b => b.classList.remove("active"));
      btn.classList.add("active");

      const activeButtons = document.querySelectorAll(".opt.active");
      let total = 50;
      activeButtons.forEach(b => {
        const onclickText = b.getAttribute("onclick");
        const number = onclickText.match(/\d+/);
        if(number) total += Number(number[0]);
      });

      if(total > 100) total = 100;
      examTotalScore = total;

      document.getElementById("examFill").style.width = examTotalScore + "%";
      document.getElementById("examScore").innerText = examTotalScore + "%";
    }

    function applyExamScore(){
      if(!selectedDisease){
        alert(
          LANG==="en" ? "Please analyze an image first to get AI result." :
          LANG==="te" ? "ముందుగా చిత్రం విశ్లేషించండి." :
          LANG==="hi" ? "पहले इमेज का विश्लेषण करें." :
          "முதலில் படம் பகுப்பாய்வு செய்யவும்."
        );
        openPage("uploadPage");
        return;
      }

      const improved = Math.max(currentRecoveryScore, examTotalScore);
      currentRecoveryScore = improved;

      animateScore("scoreFill", "scoreText", currentRecoveryScore);

      const today = new Date().toISOString().slice(0,10);
      const row = document.createElement("tr");
      row.innerHTML = `
        <td>${today}</td>
        <td>${selectedDisease.crop}</td>
        <td>${selectedDisease.name}</td>
        <td>${selectedDisease.confidence}%</td>
        <td>${currentRecoveryScore}%</td>
      `;
      document.getElementById("historyTable").prepend(row);

      toast(getT("noteSaved"));
      openPage("dashboardPage");
    }

    // =========================
    // FARM NOTES (LOCAL STORAGE)
    // =========================
    function saveNote(){
      const note = document.getElementById("farmNote").value.trim();
      if(!note){
        toast(LANG==="en" ? "Type a note first!" :
          LANG==="te" ? "ముందుగా నోట్ టైప్ చేయండి!" :
          LANG==="hi" ? "पहले नोट लिखें!" : "முதலில் குறிப்பை எழுதுங்கள்!");
        return;
      }
      localStorage.setItem("farmNote", note);
      document.getElementById("savedNoteText").innerText =
        (LANG==="en" ? "Saved Note: " :
         LANG==="te" ? "సేవ్ చేసిన నోట్: " :
         LANG==="hi" ? "सेव नोट: " : "சேமித்த குறிப்பு: ") + note;

      toast(getT("noteSaved"));
    }

    // Load note
    window.addEventListener("load", () => {
      changeLanguage();
      const saved = localStorage.getItem("farmNote");
      if(saved){
        document.getElementById("savedNoteText").innerText =
          (LANG==="en" ? "Saved Note: " :
           LANG==="te" ? "సేవ్ చేసిన నోట్: " :
           LANG==="hi" ? "सेव नोट: " : "சேமித்த குறிப்பு: ") + saved;
      }
    });

    // =========================
    // TOAST
    // =========================
    function toast(msg){
      const t = document.getElementById("toast");
      t.innerText = msg;
      t.style.display = "block";
      setTimeout(()=> t.style.display="none", 2200);
    }

    // =========================
    // VOICE ASSISTANT (TTS)
    // =========================
    function speakText(text){
      if(!("speechSynthesis" in window)){
        alert("Voice assistant not supported in this browser.");
        return;
      }
      const u = new SpeechSynthesisUtterance(text);

      // Language voice mapping
      u.lang = (LANG==="te") ? "te-IN" : (LANG==="hi") ? "hi-IN" : (LANG==="ta") ? "ta-IN" : "en-IN";
      u.rate = 1;
      u.pitch = 1;
      window.speechSynthesis.cancel();
      window.speechSynthesis.speak(u);
    }

    function readResultAloud(){
      if(!selectedDisease){
        toast(LANG==="en" ? "Analyze image first!" :
          LANG==="te" ? "ముందుగా విశ్లేషించండి!" :
          LANG==="hi" ? "पहले विश्लेषण करें!" : "முதலில் பகுப்பாய்வு செய்யவும்!");
        return;
      }
      const msg =
        (LANG==="en" ? `Detected disease is ${selectedDisease.name}. Confidence ${selectedDisease.confidence} percent. Organic remedy: ${selectedDisease.organic}. Chemical remedy: ${selectedDisease.chemical}.` :
         LANG==="te" ? `గుర్తించిన వ్యాధి ${selectedDisease.name}. ఖచ్చితత్వం ${selectedDisease.confidence} శాతం. ఆర్గానిక్ పరిష్కారం: ${selectedDisease.organic}. కెమికల్ పరిష్కారం: ${selectedDisease.chemical}.` :
         LANG==="hi" ? `पहचाना गया रोग ${selectedDisease.name}. कॉन्फिडेंस ${selectedDisease.confidence} प्रतिशत. ऑर्गेनिक उपाय: ${selectedDisease.organic}. केमिकल उपाय: ${selectedDisease.chemical}.` :
         `கண்டறியப்பட்ட நோய் ${selectedDisease.name}. நம்பிக்கை ${selectedDisease.confidence} சதவீதம். ஆர்கானிக் தீர்வு: ${selectedDisease.organic}. கெமிக்கல் தீர்வு: ${selectedDisease.chemical}.`
        );

      speakText(msg);
    }

    // Floating voice assistant menu (simple)
    function voiceAssistantMenu(){
      const msg =
        LANG==="en" ? "Say: Upload, Result, Exam, Dashboard, or Chat." :
        LANG==="te" ? "అప్‌లోడ్, ఫలితం, పరీక్ష, డ్యాష్‌బోర్డ్ లేదా చాట్ అని చెప్పండి." :
        LANG==="hi" ? "कहिए: अपलोड, रिजल्ट, टेस्ट, डैशबोर्ड या चैट." :
        "சொல்லுங்கள்: பதிவேற்றம், முடிவு, தேர்வு, டாஷ்போர்டு அல்லது அரட்டை.";
      speakText(msg);
      toast(msg);
    }

    // =========================
    // VOICE TO TEXT (STT)
    // =========================
    function voiceToText(){
      const SpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;
      if(!SpeechRecognition){
        toast(LANG==="en" ? "Speech recognition not supported!" :
          LANG==="te" ? "వాయిస్ టైపింగ్ సపోర్ట్ లేదు!" :
          LANG==="hi" ? "स्पीच रिकग्निशन सपोर्ट नहीं है!" : "Speech recognition ஆதரவு இல்லை!");
        return;
      }

      const recog = new SpeechRecognition();
      recog.lang = (LANG==="te") ? "te-IN" : (LANG==="hi") ? "hi-IN" : (LANG==="ta") ? "ta-IN" : "en-IN";
      recog.interimResults = false;

      toast(LANG==="en" ? "Listening..." :
        LANG==="te" ? "వింటున్నాను..." :
        LANG==="hi" ? "सुन रहा हूँ..." : "கேட்கிறேன்...");

      recog.onresult = (e) => {
        const text = e.results[0][0].transcript;
        document.getElementById("chatInput").value = text;
        toast("✔ " + text);
      };

      recog.onerror = () => toast("Voice error!");
      recog.start();
    }

    // =========================
    // AI CHAT (FRONTEND DEMO)
    // =========================
    function addMsg(text, who){
      const box = document.getElementById("chatBox");
      const div = document.createElement("div");
      div.className = "msg " + who;
      div.innerText = text;
      box.appendChild(div);
      box.scrollTop = box.scrollHeight;
    }

    function sendChat(){
      const input = document.getElementById("chatInput");
      const q = input.value.trim();
      if(!q) return;

      addMsg(q, "user");
      input.value = "";

      // Demo AI logic
      const reply = getBotReply(q);
      setTimeout(()=> addMsg(reply, "bot"), 450);
    }

    function getBotReply(q){
      const text = q.toLowerCase();

      if(text.includes("leaf mold") || text.includes("mold") || text.includes("మోల్డ్") || text.includes("मोल्ड") || text.includes("மோல்ட்")){
        return localizedBot(
          "Leaf Mold remedy: Remove infected leaves, improve ventilation, spray neem oil. Avoid wet leaves at night.",
          "లీఫ్ మోల్డ్ పరిష్కారం: ఇన్ఫెక్టెడ్ ఆకులు తొలగించండి, గాలి ప్రవాహం పెంచండి, నీమ్ ఆయిల్ స్ప్రే చేయండి.",
          "लीफ मोल्ड उपाय: संक्रमित पत्ते हटाएं, हवा का प्रवाह बढ़ाएं, नीम तेल स्प्रे करें।",
          "லீஃப் மோல்ட் தீர்வு: பாதிக்கப்பட்ட இலைகளை அகற்றவும், காற்றோட்டம் அதிகரிக்கவும், நீம் எண்ணெய் தெளிக்கவும்."
        );
      }

      if(text.includes("blight") || text.includes("late blight") || text.includes("బ్లైట్") || text.includes("ब्लाइट") || text.includes("பிளைட்")){
        return localizedBot(
          "Blight remedy: Remove infected plants, avoid overwatering, use crop rotation. Spray mancozeb as per label.",
          "బ్లైట్ పరిష్కారం: ఇన్ఫెక్టెడ్ మొక్కలు తొలగించండి, ఎక్కువ నీరు పెట్టకండి, క్రాప్ రొటేషన్ చేయండి.",
          "ब्लाइट उपाय: संक्रमित पौधे हटाएं, ज्यादा पानी न दें, फसल चक्र अपनाएं।",
          "பிளைட் தீர்வு: பாதிக்கப்பட்ட செடிகளை அகற்றவும், அதிகமாக நீர் விட வேண்டாம், பயிர் சுழற்சி செய்யவும்."
        );
      }

      if(text.includes("prevent") || text.includes("prevention") || text.includes("నివారణ") || text.includes("रोकथाम") || text.includes("தடுப்பு")){
        return localizedBot(
          "Prevention: Keep field clean, remove infected leaves early, avoid overwatering, use balanced fertilizer.",
          "నివారణ: పొలం శుభ్రంగా ఉంచండి, ఇన్ఫెక్టెడ్ ఆకులు తొలగించండి, ఎక్కువ నీరు పెట్టకండి.",
          "रोकथाम: खेत साफ रखें, संक्रमित पत्ते हटाएं, ज्यादा पानी न दें, संतुलित खाद दें।",
          "தடுப்பு: வயலை சுத்தமாக வைத்துக் கொள்ளவும், பாதிக்கப்பட்ட இலைகளை அகற்றவும், அதிக நீர் தவிர்க்கவும்."
        );
      }

      if(text.includes("score") || text.includes("recovery") || text.includes("స్కోర్") || text.includes("रिकवरी") || text.includes("மீட்பு")){
        return localizedBot(
          "Recovery score depends on early detection + correct remedy. Take follow-up exam to improve accuracy.",
          "రికవరీ స్కోర్ త్వరగా గుర్తించడం + సరైన పరిష్కారం మీద ఆధారపడుతుంది. పరీక్ష తీసుకోండి.",
          "रिकवरी स्कोर जल्दी पहचान + सही उपाय पर निर्भर है। फॉलो-अप टेस्ट करें।",
          "மீட்பு மதிப்பெண் ஆரம்ப கண்டறிதல் + சரியான தீர்வு மீது சார்ந்தது. தேர்வு செய்யவும்."
        );
      }

      // Default
      return localizedBot(
        "I can help! Ask: remedy, prevention, spraying steps, or upload image and analyze.",
        "నేను సహాయం చేస్తాను! పరిష్కారం, నివారణ, స్ప్రే స్టెప్స్ అడగండి లేదా చిత్రం విశ్లేషించండి.",
        "मैं मदद कर सकता हूँ! उपाय, रोकथाम, स्प्रे स्टेप्स पूछें या इमेज जांचें।",
        "நான் உதவுகிறேன்! தீர்வு, தடுப்பு, ஸ்ப்ரே படிகள் கேளுங்கள் அல்லது படம் பகுப்பாய்வு செய்யுங்கள்."
      );
    }

    function localizedBot(en, te, hi, ta){
      return (LANG==="te") ? te : (LANG==="hi") ? hi : (LANG==="ta") ? ta : en;
    }

    function quickExplain(){
      if(!selectedDisease){
        toast(LANG==="en" ? "Analyze an image first to explain disease!" :
          LANG==="te" ? "ముందుగా చిత్రం విశ్లేషించండి!" :
          LANG==="hi" ? "पहले इमेज जांचें!" : "முதலில் படம் பகுப்பாய்வு செய்யவும்!");
        return;
      }
      const msg = localizedBot(
        `Disease: ${selectedDisease.name}. Symptoms: ${selectedDisease.symptoms}.`,
        `వ్యాధి: ${selectedDisease.name}. లక్షణాలు: ${selectedDisease.symptoms}.`,
        `रोग: ${selectedDisease.name}. लक्षण: ${selectedDisease.symptoms}.`,
        `நோய்: ${selectedDisease.name}. அறிகுறிகள்: ${selectedDisease.symptoms}.`
      );
      addMsg(msg, "bot");
      speakText(msg);
    }
  </script>
</body>
</html>
