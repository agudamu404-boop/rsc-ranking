<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#0d0d10">
<title>BSC 官方战绩排行榜</title>
<style>
:root{
  --bg-page:#0d0d10;--bg-card:#1b1b20;--bg-placeholder:#2a2a30;
  --line-placeholder:#4a4a52;--text-main:#f2f2f4;--text-sub:#8a8a93;
  --accent-red:#e11d2e;--gold:#c9a24b;--rise-green:#22c55e;--fall-red:#ef4444;
  --medal-gold:#d4af37;--medal-silver:#c4cdd8;--medal-bronze:#b87333;
}
*{box-sizing:border-box}
html{background:#08080a}
body{margin:0;min-height:100vh;color:var(--text-main);
  font-family:"PingFang SC","Microsoft YaHei","Noto Sans SC",sans-serif;
  background:
    radial-gradient(120% 60% at 50% -10%,rgba(225,29,46,.14) 0%,transparent 60%),
    radial-gradient(80% 50% at 50% 0%,rgba(201,162,75,.10) 0%,transparent 70%),
    linear-gradient(180deg,#101015 0%,#0d0d10 55%,#08080a 100%);
}
button,input{font:inherit}
.toolbar{width:min(100% - 24px,720px);margin:18px auto 12px;display:flex;gap:8px;flex-wrap:wrap;justify-content:center}
.toolbar button,.toolbar label{border:1px solid #393941;background:#1b1b20;color:#eee;border-radius:9px;padding:9px 13px;font-size:13px;cursor:pointer}
.toolbar button:hover,.toolbar label:hover{border-color:var(--gold);background:#25232a}
.toolbar .primary{background:#a91624;border-color:#d42b3b}
.toolbar input{display:none}
.hint{width:min(100% - 24px,720px);margin:0 auto 12px;text-align:center;color:#85858e;font-size:12px;line-height:1.6}
.page{width:100%;max-width:480px;margin:0 auto 30px;padding:24px 18px 18px;background:
  radial-gradient(120% 45% at 50% 0%,rgba(225,29,46,.12) 0%,transparent 65%),
  radial-gradient(90% 40% at 50% 0%,rgba(201,162,75,.10) 0%,transparent 70%),
  linear-gradient(180deg,#101015 0%,#0d0d10 60%,#0a0a0d 100%);
  box-shadow:0 18px 70px #0008}
[contenteditable="true"]{outline:none;cursor:text;border-radius:4px}
[contenteditable="true"]:focus{background:rgba(255,255,255,.05);box-shadow:0 0 0 1px #ffffff20}
.header{display:flex;align-items:stretch;gap:14px;margin-bottom:22px}
.header__bar{width:4px;border-radius:2px;background:var(--accent-red);flex-shrink:0}
.header__text{flex:1;min-width:0}
.header__eyebrow{color:var(--accent-red);font-size:11px;letter-spacing:2px;font-weight:700;margin:1px 0 8px}
.header__title{font-size:29px;line-height:1.2;font-weight:900;letter-spacing:1px;margin:0 0 7px}
.header__subtitle{color:var(--text-sub);font-size:10px;letter-spacing:1.2px}
.edition{color:#a4a4ad;font-size:10px;letter-spacing:1px;margin-top:9px}
.section-kicker{display:flex;align-items:center;gap:9px;color:#b9b9c0;font-size:11px;font-weight:700;letter-spacing:2px;margin:0 0 11px}
.section-kicker:after{content:"";height:1px;background:linear-gradient(90deg,#4a3b20,transparent);flex:1}
.champion{display:flex;align-items:center;gap:16px;padding:18px;margin-bottom:23px;border:1px solid rgba(212,175,55,.75);border-radius:17px;position:relative;overflow:hidden;
 background:radial-gradient(90% 120% at 0% 0%,rgba(212,175,55,.18) 0%,transparent 55%),linear-gradient(135deg,#2f2918 0%,#1c1c22 55%,#131316 100%);
 box-shadow:inset 0 1px 0 rgba(255,226,150,.35),inset 0 0 30px rgba(212,175,55,.10),0 0 26px -6px rgba(212,175,55,.55),0 22px 45px -24px rgba(0,0,0,.95);
 animation:championGlow 4s ease-in-out infinite alternate}
@keyframes championGlow{from{box-shadow:inset 0 1px 0 rgba(255,226,150,.30),inset 0 0 26px rgba(212,175,55,.08),0 0 18px -6px rgba(212,175,55,.42),0 22px 45px -24px rgba(0,0,0,.95)}
to{box-shadow:inset 0 1px 0 rgba(255,236,180,.45),inset 0 0 40px rgba(212,175,55,.16),0 0 40px -4px rgba(212,175,55,.75),0 26px 55px -24px rgba(0,0,0,.95)}}
.champion__info{flex:1;min-width:0}
.champion__tag{color:var(--gold);font-size:12px;font-weight:800;letter-spacing:1.5px;margin-bottom:10px}
.champion__name{font-size:25px;font-weight:900;line-height:1.25;margin-bottom:7px;overflow-wrap:anywhere}
.champion__en{color:var(--text-sub);font-size:11px;letter-spacing:1px}
.champion__record{margin-top:12px;color:#d7c89f;font-size:11px}
.photo-box{position:relative;flex-shrink:0;width:108px;height:138px;border:1.5px dashed var(--line-placeholder);border-radius:11px;background:var(--bg-placeholder);overflow:hidden;display:flex;align-items:center;justify-content:center;text-align:center;color:var(--text-sub);font-size:11px;line-height:1.6;cursor:pointer}
.photo-box img{width:100%;height:100%;object-fit:cover;object-position:center 15%;display:block}
.photo-box.has-image{border:0;background:transparent}
.photo-box .placeholder{pointer-events:none}
.photo-box .photo-actions{display:none;position:absolute;inset:auto 4px 4px;gap:4px;justify-content:center}
.photo-box:hover .photo-actions,.photo-box:focus-within .photo-actions{display:flex}
.photo-actions button{border:0;border-radius:5px;padding:4px 6px;background:#09090dcc;color:white;font-size:10px;cursor:pointer}
.rank-head{display:flex;align-items:center;justify-content:space-between;margin-bottom:10px}
.rank-head h2{margin:0;font-size:15px;letter-spacing:1px}
.rank-head span{font-size:10px;color:var(--text-sub);letter-spacing:1px}
.rank-list{display:flex;flex-direction:column;gap:8px}
.rank-item{display:flex;align-items:center;gap:10px;min-height:76px;padding:10px 11px;background:linear-gradient(110deg,#202026,#17171c);border:1px solid #2c2c34;border-radius:12px}
.rank-no{width:25px;flex-shrink:0;text-align:center;font-size:16px;font-weight:900;color:#9b9ba4}
.rank-item:nth-child(1) .rank-no{color:var(--medal-gold)}
.rank-item:nth-child(2) .rank-no{color:var(--medal-silver)}
.rank-item:nth-child(3) .rank-no{color:var(--medal-bronze)}
.rank-avatar{width:52px;height:52px;flex-shrink:0;border-radius:9px;overflow:hidden;background:#2b2b31;border:1px dashed #484850;display:flex;align-items:center;justify-content:center;color:#777;font-size:9px;cursor:pointer}
.rank-avatar img{width:100%;height:100%;object-fit:cover;display:block}
.rank-avatar.has-image{border:0}
.rank-info{flex:1;min-width:0}
.rank-name{font-size:14px;font-weight:800;line-height:1.3;overflow-wrap:anywhere}
.rank-meta{font-size:10px;color:var(--text-sub);margin-top:5px}
.rank-stats{text-align:right;flex-shrink:0;min-width:58px}
.rank-points{font-size:15px;font-weight:900;color:#e6d3a0}
.rank-label{font-size:9px;color:var(--text-sub);margin-top:3px}
.rank-change{font-size:10px;margin-top:4px}
.rank-change.up{color:var(--rise-green)}.rank-change.down{color:var(--fall-red)}.rank-change.same{color:#85858e}
.rank-delete{border:1px solid #5a3036;background:#29191d;color:#e6a0a7;border-radius:6px;padding:5px 7px;font-size:10px;cursor:pointer;margin-left:4px}
.rank-delete:hover{background:#4a2028;border-color:#a94450}
.add-rank-wrap{display:flex;justify-content:center;margin-top:12px}
.add-rank-btn{width:100%;padding:11px;border:1px dashed #66552f;border-radius:10px;background:#17161a;color:#d9bd7a;font-size:12px;letter-spacing:1px;cursor:pointer}
.add-rank-btn:hover{background:#242019;border-color:var(--gold)}
.footer{margin-top:19px;padding-top:12px;border-top:1px solid #303038;display:flex;justify-content:space-between;gap:8px;color:#777781;font-size:10px}
.footer strong{color:#aaaab3;font-weight:600}
[contenteditable="true"]{min-width:1em}
.toolbar-note{color:#85858e;font-size:11px;align-self:center}
.export-mode .champion{animation:none!important;box-shadow:inset 0 1px 0 rgba(255,236,180,.4),inset 0 0 30px rgba(212,175,55,.12),0 0 26px -6px rgba(212,175,55,.55),0 22px 45px -24px rgba(0,0,0,.95)}
.export-mode .photo-actions,.export-mode .edit-only,.export-mode .rank-delete,.export-mode .add-rank-wrap{display:none!important}
@media(max-width:360px){.page{padding:20px 12px 15px}.header__title{font-size:25px}.champion{gap:10px;padding:13px}.champion__photo{width:92px;height:120px}.champion__name{font-size:21px}.rank-item{gap:7px;padding:9px 8px}.rank-avatar{width:46px;height:46px}}
@media(prefers-reduced-motion:reduce){.champion{animation:none}}
@media print{body{background:#0d0d10}.toolbar,.hint{display:none}.page{margin:0 auto;box-shadow:none}.champion{animation:none}}

body.readonly-mode .admin-only, .admin-only[hidden]{display:none!important}
body.readonly-mode [contenteditable="true"]{pointer-events:none;cursor:default}
body.readonly-mode .photo-box,body.readonly-mode .rank-avatar{cursor:default;pointer-events:none}
body.readonly-mode .photo-actions,body.readonly-mode .rank-delete,body.readonly-mode .add-rank-wrap{display:none!important}
body.public-view .toolbar,body.public-view .hint{display:none!important}
body.public-view .page{margin-top:18px}
.modal-backdrop{position:fixed;inset:0;z-index:1000;background:#000b;display:flex;align-items:center;justify-content:center;padding:18px}
.modal-backdrop[hidden]{display:none!important}
.modal-card{width:min(100%,420px);background:#19191f;border:1px solid #4b4140;border-radius:16px;padding:20px;box-shadow:0 20px 70px #000b}
.modal-card h2{margin:0 0 8px;font-size:18px;color:#f4e5bd}
.modal-card p{margin:0 0 14px;color:#aaa;font-size:12px;line-height:1.6}
.modal-card label{display:block;color:#c7c7ce;font-size:12px;margin:10px 0 5px}
.modal-card input{width:100%;padding:11px;border:1px solid #41414a;border-radius:8px;background:#101014;color:#fff;outline:none}
.modal-actions{display:flex;gap:8px;margin-top:15px;flex-wrap:wrap}
.modal-actions button{flex:1;border:1px solid #494952;background:#292930;color:#eee;border-radius:8px;padding:10px;cursor:pointer}
.modal-actions .primary{background:#a91624;border-color:#d42b3b}
.share-url{font-size:11px;overflow-wrap:anywhere;line-height:1.6;background:#101014;border:1px solid #41414a;padding:10px;border-radius:8px;color:#e9d8a8}
#qrCode{display:flex;justify-content:center;align-items:center;min-height:210px;margin:14px auto;background:#fff;padding:10px;border-radius:8px;width:max-content;max-width:100%}
#qrCode img,#qrCode canvas{max-width:100%;height:auto}
#cloudStatus{color:#c9a24b;font-size:11px;margin-top:10px;line-height:1.5}

</style>
</head>
<body>
<div class="toolbar edit-only" aria-label="排行榜工具栏">
  <button class="primary" id="exportBtn">导出高清 PNG</button>
  <button id="loginBtn">管理员登录</button>
  <button id="shareBtn" class="admin-only" hidden>生成 / 更新分享</button>
  <button id="logoutBtn" hidden>退出登录</button>
  <button id="saveBtn" class="admin-only">保存当前内容</button>
  <button id="resetBtn" class="admin-only">恢复示例数据</button>
  <button id="jsonOutBtn" class="admin-only">导出 JSON</button>
  <label for="jsonIn" class="admin-only">导入 JSON<input id="jsonIn" type="file" accept="application/json"></label>
  <span class="toolbar-note" id="status" aria-live="polite">本机编辑模式</span>
</div>
<p class="hint edit-only">点击文字即可编辑；点击照片框可上传图片。导出前会隐藏编辑控件并暂停动画。</p>

<main class="page" id="poster">
  <header class="header">
    <div class="header__bar"></div>
    <div class="header__text">
      <div class="header__eyebrow" contenteditable="true" data-key="eyebrow">BSC OFFICIAL RANKING</div>
      <h1 class="header__title" contenteditable="true" data-key="title">BSC 战绩排行榜</h1>
      <div class="header__subtitle" contenteditable="true" data-key="subtitle">MONGOLIAN WRESTLING · OFFICIAL LEADERBOARD</div>
      <div class="edition" contenteditable="true" data-key="edition">SEASON 2026 · OFFICIAL STANDINGS</div>
    </div>
  </header>

  <div class="section-kicker">CURRENT CHAMPION / 当前冠军</div>
  <section class="champion">
    <div class="champion__info">
      <div class="champion__tag" contenteditable="true" data-key="championTag">♛ 现役榜首 · NO. 01</div>
      <div class="champion__name" contenteditable="true" data-key="championName">冠军选手姓名</div>
      <div class="champion__en" contenteditable="true" data-key="championEn">BSC TOP RANKED WRESTLER</div>
      <div class="champion__record" contenteditable="true" data-key="championRecord">本赛季战绩：12胜 · 2负</div>
    </div>
    <div class="photo-box champion__photo" data-photo="champion" tabindex="0" role="button" aria-label="上传冠军照片">
      <span class="placeholder">＋<br>点击上传<br>冠军照片</span>
      <div class="photo-actions"><button type="button" data-remove="champion">移除</button></div>
    </div>
  </section>

  <div class="rank-head">
    <h2 contenteditable="true" data-key="rankTitle">选手实力排名</h2>
    <span contenteditable="true" data-key="rankSubtitle">TOP ATHLETES · 2026</span>
  </div>
  <section class="rank-list" id="rankList" aria-label="选手排名列表"></section>
  <div class="add-rank-wrap edit-only admin-only">
    <button class="add-rank-btn" id="addRankBtn" type="button">＋ 添加选手</button>
  </div>

  <footer class="footer">
    <span><strong contenteditable="true" data-key="footerBrand">BSC · OFFICIAL</strong> <span contenteditable="true" data-key="footerNote">蒙古搏克赛事排名</span></span>
    <span>数据更新时间：<strong contenteditable="true" data-key="updatedAt">2026.12.03</strong></span>
  </footer>
</main>

<input type="file" id="photoInput" accept="image/*" hidden>
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js" crossorigin="anonymous"></script>

<div class="modal-backdrop" id="loginModal" hidden>
  <section class="modal-card" role="dialog" aria-modal="true" aria-labelledby="loginTitle">
    <h2 id="loginTitle">BSC 管理员登录</h2>
    <p>只有配置的管理员邮箱可以编辑和发布排行榜。访客分享页面始终为只读。</p>
    <label for="adminEmail">管理员邮箱</label>
    <input id="adminEmail" type="email" autocomplete="username" placeholder="你的管理员邮箱">
    <label for="adminPassword">密码</label>
    <input id="adminPassword" type="password" autocomplete="current-password" placeholder="Supabase Auth 密码">
    <div class="modal-actions">
      <button id="loginCancel">取消</button>
      <button class="primary" id="loginSubmit">登录</button>
    </div>
    <div id="cloudStatus"></div>
  </section>
</div>
<div class="modal-backdrop" id="shareModal" hidden>
  <section class="modal-card" role="dialog" aria-modal="true" aria-labelledby="shareTitle">
    <h2 id="shareTitle">排行榜分享</h2>
    <p>此链接打开的是公开只读页面。修改排行榜后，再点一次“生成 / 更新分享”即可同步最新内容。</p>
    <div class="share-url" id="shareUrl"></div>
    <div id="qrCode" aria-label="分享二维码"></div>
    <div class="modal-actions">
      <button id="shareClose">关闭</button>
      <button class="primary" id="copyShare">复制分享链接</button>
    </div>
    <div id="shareStatus" class="cloud-status"></div>
  </section>
</div>
<script>
(() => {
  // 部署前填写 Supabase 项目 URL、Publishable/anon key 和唯一管理员邮箱。
  // 只能使用 Publishable/anon key；绝对不要把 service_role/secret key 放进网页。
  const SUPABASE_URL = "https://xpqyucwrdnjbiehbpsga.supabase.co/rest/v1/";
  const SUPABASE_ANON_KEY = "sb_publishable_v_pgAVCqK1kLlFbb_r9gJQ_D58tF0EA";
  const ADMIN_EMAIL = "agudamu404@gmail.com";
  const CLOUD_ENABLED = !!(window.supabase && SUPABASE_URL.startsWith("https://") &&
    !SUPABASE_URL.includes("YOUR_") && !SUPABASE_ANON_KEY.includes("YOUR_") &&
    !ADMIN_EMAIL.includes("YOUR_"));
  const STORAGE_KEY = "bsc-ranking-poster-v1";
  const SHARE_ID_KEY = "bsc-ranking-share-id-v1";
  const shareParam = new URLSearchParams(location.search).get("share");
  let supabaseClient = null;
  let currentUser = null;
  let canEdit = !CLOUD_ENABLED && !shareParam;
  const defaultData = {
    fields: {
      eyebrow:"BSC OFFICIAL RANKING", title:"BSC 战绩排行榜",
      subtitle:"MONGOLIAN WRESTLING · OFFICIAL LEADERBOARD",
      edition:"SEASON 2026 · OFFICIAL STANDINGS",
      championTag:"♛ 现役榜首 · NO. 01", championName:"冠军选手姓名",
      championEn:"BSC TOP RANKED WRESTLER", championRecord:"本赛季战绩：12胜 · 2负",
      rankTitle:"选手实力排名", rankSubtitle:"TOP ATHLETES · 2026",
      footerBrand:"BSC · OFFICIAL", footerNote:"蒙古搏克赛事排名", updatedAt:"2026.12.03"
    },
    championPhoto:"",
    ranks:[
      {name:"选手姓名二",region:"所属地区 / 俱乐部",record:"10胜 · 3负",points:"920",change:"↑ 2",trend:"up",photo:""},
      {name:"选手姓名三",region:"所属地区 / 俱乐部",record:"9胜 · 3负",points:"860",change:"↓ 1",trend:"down",photo:""},
      {name:"选手姓名四",region:"所属地区 / 俱乐部",record:"8胜 · 4负",points:"810",change:"—",trend:"same",photo:""},
      {name:"选手姓名五",region:"所属地区 / 俱乐部",record:"7胜 · 4负",points:"760",change:"↑ 1",trend:"up",photo:""},
      {name:"选手姓名六",region:"所属地区 / 俱乐部",record:"6胜 · 5负",points:"710",change:"—",trend:"same",photo:""}
    ]
  };
  let data = structuredClone(defaultData);
  let activePhotoTarget = null;

  const $ = (s, root=document) => root.querySelector(s);
  const status = (message) => { if ($("#status")) $("#status").textContent = message; };
  function setReadOnly(readOnly) {
    canEdit = !readOnly;
    document.body.classList.toggle("readonly-mode", readOnly);
    document.querySelectorAll("[data-key],[data-rank-field]").forEach(el => {
      el.setAttribute("contenteditable", readOnly ? "false" : "true");
    });
    $("#loginBtn").hidden = !CLOUD_ENABLED || !!currentUser || !!shareParam;
    $("#logoutBtn").hidden = !CLOUD_ENABLED || !currentUser || !!shareParam;
    $("#shareBtn").hidden = !CLOUD_ENABLED || !currentUser || !!shareParam;
    document.querySelectorAll(".admin-only").forEach(el => {
      el.hidden = readOnly || !!shareParam;
    });
    if ($("#exportBtn")) $("#exportBtn").hidden = !!shareParam;
  }
  function showModal(id) { $(id).hidden = false; }
  function hideModal(id) { $(id).hidden = true; }
  function showCloudMessage(message) {
    const node = $("#cloudStatus");
    if (node) node.textContent = message;
  }
  async function loadPublicShare() {
    document.body.classList.add("public-view");
    setReadOnly(true);
    if (!CLOUD_ENABLED) {
      $("#poster").innerHTML = '<div style="padding:30px 12px;text-align:center;color:#eee">分享服务尚未配置，请联系排行榜管理员</div>';
      return;
    }
    try {
      const { data: payload, error } = await supabaseClient.rpc("get_public_ranking", { p_share_id: shareParam });
      if (error) throw error;
      if (!payload) throw new Error("分享链接无效或已失效");
      applyData(payload);
      setReadOnly(true);
      document.body.classList.add("public-view");
    } catch (err) {
      $("#poster").innerHTML = '<div style="padding:30px 12px;text-align:center;color:#eee">无法加载排行榜：' + escapeText(err.message) + '</div>';
    }
  }
  async function initializeCloud() {
    if (!CLOUD_ENABLED) {
      setReadOnly(!!shareParam);
      if (shareParam) await loadPublicShare();
      else status("本机编辑模式；配置 Supabase 后可发布分享链接");
      return;
    }
    supabaseClient = window.supabase.createClient(SUPABASE_URL, SUPABASE_ANON_KEY);
    if (shareParam) {
      await loadPublicShare();
      return;
    }
    setReadOnly(true);
    try {
      const { data } = await supabaseClient.auth.getSession();
      const user = data && data.session ? data.session.user : null;
      if (user && (user.email || "").toLowerCase() === ADMIN_EMAIL.toLowerCase()) {
        currentUser = user;
        setReadOnly(false);
        status("管理员已登录；编辑内容保存在本机，发布后更新分享页");
      } else {
        if (user) await supabaseClient.auth.signOut();
        status("请先登录管理员账号后编辑和发布");
      }
    } catch (err) {
      status("云端服务连接失败：" + err.message);
    }
  }
  async function publishShare() {
    if (!currentUser || !canEdit) return;
    const button = $("#shareBtn");
    button.disabled = true;
    button.textContent = "正在发布…";
    try {
      const payload = structuredClone(collectData());
      let shareId = localStorage.getItem(SHARE_ID_KEY);
      if (shareId) {
        const { error } = await supabaseClient.from("bsc_rankings")
          .update({ payload, updated_at: new Date().toISOString() })
          .eq("id", shareId).eq("owner_id", currentUser.id);
        if (error) throw error;
      } else {
        shareId = crypto.randomUUID();
        const { error } = await supabaseClient.from("bsc_rankings").insert({
          id: shareId, owner_id: currentUser.id, payload
        });
        if (error) throw error;
        localStorage.setItem(SHARE_ID_KEY, shareId);
      }
      const shareUrl = new URL(location.href);
      shareUrl.search = "";
      shareUrl.searchParams.set("share", shareId);
      shareUrl.hash = "";
      $("#shareUrl").textContent = shareUrl.href;
      $("#qrCode").innerHTML = "";
      if (window.QRCode) {
        new QRCode($("#qrCode"), { text: shareUrl.href, width: 190, height: 190,
          colorDark: "#111111", colorLight: "#ffffff", correctLevel: QRCode.CorrectLevel.M });
      } else {
        $("#qrCode").textContent = "二维码组件加载失败，请直接复制链接";
      }
      showModal("#shareModal");
      status("分享页面已发布 / 更新");
    } catch (err) {
      status("分享失败：" + err.message);
      alert("分享失败：" + err.message + "\n请检查 Supabase 配置和数据库 SQL。");
    } finally {
      button.disabled = false;
      button.textContent = "生成 / 更新分享";
    }
  }

  function escapeText(value) {
    return String(value ?? "").replace(/[&<>"']/g, c => ({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));
  }

  function renderRanks() {
    if (!data.ranks.length) {
      $("#rankList").innerHTML = '<div style="padding:20px;text-align:center;color:#85858e;font-size:12px;border:1px dashed #393941;border-radius:10px">暂时没有其他排名选手，点击下方按钮添加</div>';
      return;
    }
    $("#rankList").innerHTML = data.ranks.map((item, index) => `
      <article class="rank-item" data-index="${index}">
        <div class="rank-no">${String(index + 2).padStart(2,"0")}</div>
        <div class="rank-avatar ${item.photo ? "has-image" : ""}" data-rank-photo="${index}" tabindex="0" role="button" aria-label="上传第${index+2}名选手头像">
          ${item.photo ? `<img src="${item.photo}" alt="${escapeText(item.name)}">` : "PHOTO"}
        </div>
        <div class="rank-info">
          <div class="rank-name" contenteditable="${canEdit ? "true" : "false"}" data-rank-field="name" data-index="${index}">${escapeText(item.name)}</div>
          <div class="rank-meta"><span contenteditable="${canEdit ? "true" : "false"}" data-rank-field="region" data-index="${index}">${escapeText(item.region)}</span> · <span contenteditable="${canEdit ? "true" : "false"}" data-rank-field="record" data-index="${index}">${escapeText(item.record)}</span></div>
        </div>
        <div class="rank-stats">
          <div class="rank-points" contenteditable="${canEdit ? "true" : "false"}" data-rank-field="points" data-index="${index}">${escapeText(item.points)}</div>
          <div class="rank-label">RANK POINTS</div>
          <div class="rank-change ${item.trend}" contenteditable="${canEdit ? "true" : "false"}" data-rank-field="change" data-index="${index}">${escapeText(item.change)}</div>
        </div>
        <button class="rank-delete edit-only admin-only" type="button" data-delete-rank="${index}" aria-label="删除${escapeText(item.name)}">删除</button>
      </article>`).join("");
  }

  function readFields() {
    const fields = {};
    document.querySelectorAll("[data-key]").forEach(el => fields[el.dataset.key] = el.innerHTML);
    return fields;
  }
  function syncRankFields() {
    document.querySelectorAll("[data-rank-field]").forEach(el => {
      const i = Number(el.dataset.index), key = el.dataset.rankField;
      if (data.ranks[i]) data.ranks[i][key] = el.innerText.trim();
    });
  }
  function collectData() {
    data.fields = readFields();
    syncRankFields();
    const championImg = $(".champion__photo img");
    data.championPhoto = championImg ? championImg.src : "";
    document.querySelectorAll(".rank-avatar").forEach(el => {
      const img = $("img", el);
      const i = Number(el.dataset.rankPhoto);
      if (data.ranks[i]) data.ranks[i].photo = img ? img.src : "";
    });
    return data;
  }
  function applyData(saved) {
    data = {
      fields: {...defaultData.fields, ...(saved.fields || {})},
      championPhoto: saved.championPhoto || "",
      ranks: Array.isArray(saved.ranks) ? saved.ranks.slice(0,30) : structuredClone(defaultData.ranks)
    };
    Object.entries(data.fields).forEach(([key,value]) => {
      const el = document.querySelector(`[data-key="${CSS.escape(key)}"]`);
      if (el) el.innerHTML = value;
    });
    renderRanks();
    setPhoto($(".champion__photo"), data.championPhoto);
    data.ranks.forEach((r,i) => {
      if (r.photo) {
        const box = $(`[data-rank-photo="${i}"]`);
        if (box) setPhoto(box, r.photo);
      }
    });
  }
  function save(silent=false) {
    if (!canEdit || shareParam) return;
    try {
      collectData();
      localStorage.setItem(STORAGE_KEY, JSON.stringify(data));
      if (!silent) status("已保存到本机浏览器");
    } catch (error) {
      status("保存失败：图片可能过大，请压缩照片后重试");
    }
  }
  function setPhoto(box, src) {
    if (!box) return;
    const existing = $("img", box);
    if (existing) existing.remove();
    const placeholder = $(".placeholder", box);
    if (src) {
      const img = document.createElement("img");
      img.src = src; img.alt = "选手照片";
      box.prepend(img);
      box.classList.add("has-image");
      if (placeholder) placeholder.hidden = true;
    } else {
      box.classList.remove("has-image");
      if (placeholder) placeholder.hidden = false;
    }
  }
  function openPhoto(box) {
    if (!canEdit || shareParam) return;
    activePhotoTarget = box;
    $("#photoInput").click();
  }
  function handlePhoto(file) {
    if (!file || !activePhotoTarget) return;
    if (!file.type.startsWith("image/")) { status("请选择图片文件"); return; }
    if (file.size > 8 * 1024 * 1024) { status("图片不能超过 8MB，请先压缩"); return; }
    const reader = new FileReader();
    reader.onload = () => {
      const image = new Image();
      image.onload = () => {
        const maxSide = 1000;
        const scale = Math.min(1, maxSide / Math.max(image.width, image.height));
        const canvas = document.createElement("canvas");
        canvas.width = Math.max(1, Math.round(image.width * scale));
        canvas.height = Math.max(1, Math.round(image.height * scale));
        canvas.getContext("2d").drawImage(image, 0, 0, canvas.width, canvas.height);
        const compressed = canvas.toDataURL("image/jpeg", 0.78);
        setPhoto(activePhotoTarget, compressed);
        save(true);
        status("照片已压缩并更新");
        activePhotoTarget = null;
      };
      image.onerror = () => status("图片解码失败，请更换图片");
      image.src = reader.result;
    };
    reader.onerror = () => status("图片读取失败，请重试");
    reader.readAsDataURL(file);
  }
  function downloadBlob(blob, filename) {
    const url = URL.createObjectURL(blob);
    const a = document.createElement("a");
    a.href = url; a.download = filename; a.click();
    setTimeout(() => URL.revokeObjectURL(url), 1000);
  }

  $("#addRankBtn").addEventListener("click", () => {
    if (!canEdit || shareParam) return;
    if (data.ranks.length >= 30) {
      status("最多支持添加 30 位普通排名选手");
      return;
    }
    syncRankFields();
    data.ranks.push({
      name: "新选手姓名",
      region: "所属地区 / 俱乐部",
      record: "0胜 · 0负",
      points: "0",
      change: "新上榜",
      trend: "same",
      photo: ""
    });
    renderRanks();
    save(true);
    status("已添加选手，请编辑姓名和战绩");
    const newName = $('#rankList [data-rank-field="name"]:last-of-type');
    if (newName) {
      newName.focus();
      const range = document.createRange();
      range.selectNodeContents(newName);
      const selection = window.getSelection();
      selection.removeAllRanges();
      selection.addRange(range);
    }
  });

  document.addEventListener("click", e => {
    const deleteButton = e.target.closest("[data-delete-rank]");
    if (deleteButton) {
      if (!canEdit || shareParam) return;
      const index = Number(deleteButton.dataset.deleteRank);
      const athlete = data.ranks[index];
      if (!athlete) return;
      if (!confirm(`确定删除选手「${athlete.name}」吗？`)) return;
      syncRankFields();
      data.ranks.splice(index, 1);
      renderRanks();
      save(true);
      status("选手已删除，排名序号已自动调整");
      return;
    }
    const remove = e.target.closest("[data-remove]");
    if (remove) {
      if (!canEdit || shareParam) return;
      e.stopPropagation();
      const target = remove.dataset.remove;
      if (target === "champion") setPhoto($(".champion__photo"), "");
      save(true); status("照片已移除"); return;
    }
    const rankBox = e.target.closest("[data-rank-photo]");
    if (rankBox) { openPhoto(rankBox); return; }
    const championBox = e.target.closest(".champion__photo");
    if (championBox) openPhoto(championBox);
  });
  document.addEventListener("keydown", e => {
    if ((e.key === "Enter" || e.key === " ") && e.target.matches(".photo-box,.rank-avatar")) {
      e.preventDefault(); openPhoto(e.target);
    }
  });
  $("#photoInput").addEventListener("change", e => {
    handlePhoto(e.target.files[0]); e.target.value = "";
  });
  document.addEventListener("input", e => {
    if (canEdit && e.target.matches("[contenteditable=true]")) save(true);
  });
  document.addEventListener("focusout", e => {
    if (canEdit && e.target.matches("[contenteditable=true]")) save(true);
  });
  $("#saveBtn").addEventListener("click", () => save(false));
  $("#resetBtn").addEventListener("click", () => {
    if (!confirm("确定恢复示例数据？当前编辑内容将被覆盖。")) return;
    localStorage.removeItem(STORAGE_KEY);
    applyData(structuredClone(defaultData));
    save(true); status("已恢复示例数据");
  });
  $("#jsonOutBtn").addEventListener("click", () => {
    const blob = new Blob([JSON.stringify(collectData(),null,2)], {type:"application/json"});
    downloadBlob(blob, "bsc-ranking-data.json");
    status("JSON 数据已导出");
  });
  $("#jsonIn").addEventListener("change", async e => {
    const file = e.target.files[0]; if (!file) return;
    try {
      const imported = JSON.parse(await file.text());
      if (!imported || !Array.isArray(imported.ranks)) throw new Error("格式不正确");
      applyData(imported); save(true); status("JSON 数据导入成功");
    } catch (err) { status("导入失败：" + err.message); }
    e.target.value = "";
  });
  $("#exportBtn").addEventListener("click", async () => {
    if (!window.html2canvas) {
      status("截图组件加载失败，请检查网络后刷新页面");
      return;
    }
    save(true);
    const poster = $("#poster");
    document.body.classList.add("export-mode");
    status("正在生成高清图片…");
    try {
      await Promise.all([...poster.querySelectorAll("img")].map(img =>
        img.complete ? Promise.resolve() : new Promise(resolve => { img.onload=resolve; img.onerror=resolve; })
      ));
      const canvas = await html2canvas(poster, {
        backgroundColor:"#0d0d10", scale:3, useCORS:true,
        logging:false, windowWidth:Math.max(document.documentElement.clientWidth,480)
      });
      canvas.toBlob(blob => {
        if (blob) { downloadBlob(blob,"BSC-战绩排行榜.png"); status("高清 PNG 已生成"); }
        else status("图片生成失败，请重试");
        document.body.classList.remove("export-mode");
      },"image/png");
    } catch (err) {
      document.body.classList.remove("export-mode");
      status("导出失败：" + err.message);
    }
  });

  $("#loginBtn").addEventListener("click", () => {
    if (!CLOUD_ENABLED) {
      alert("请先在 HTML 文件顶部填写 Supabase URL、Publishable/anon key 和管理员邮箱。");
      return;
    }
    $("#adminEmail").value = ADMIN_EMAIL;
    showCloudMessage("");
    showModal("#loginModal");
  });
  $("#loginCancel").addEventListener("click", () => hideModal("#loginModal"));
  $("#loginSubmit").addEventListener("click", async () => {
    if (!supabaseClient) return showCloudMessage("云端服务尚未初始化");
    const email = $("#adminEmail").value.trim();
    const password = $("#adminPassword").value;
    if (!email || !password) return showCloudMessage("请输入邮箱和密码");
    if (email.toLowerCase() !== ADMIN_EMAIL.toLowerCase()) return showCloudMessage("该邮箱不是配置的管理员邮箱");
    $("#loginSubmit").disabled = true;
    showCloudMessage("正在验证账号…");
    try {
      const { data, error } = await supabaseClient.auth.signInWithPassword({ email, password });
      if (error) throw error;
      currentUser = data.user;
      if (!currentUser || (currentUser.email || "").toLowerCase() !== ADMIN_EMAIL.toLowerCase()) {
        await supabaseClient.auth.signOut();
        currentUser = null;
        throw new Error("当前账号没有管理员权限");
      }
      setReadOnly(false);
      hideModal("#loginModal");
      status("管理员登录成功，可以编辑排行榜");
    } catch (err) {
      showCloudMessage("登录失败：" + err.message);
    } finally {
      $("#loginSubmit").disabled = false;
    }
  });
  $("#logoutBtn").addEventListener("click", async () => {
    if (supabaseClient) await supabaseClient.auth.signOut();
    currentUser = null;
    setReadOnly(true);
    status("已退出管理员账号，页面已切换为只读");
  });
  $("#shareBtn").addEventListener("click", publishShare);
  $("#shareClose").addEventListener("click", () => hideModal("#shareModal"));
  $("#copyShare").addEventListener("click", async () => {
    const value = $("#shareUrl").textContent;
    try {
      await navigator.clipboard.writeText(value);
      $("#shareStatus").textContent = "链接已复制，可以发送给社群";
    } catch {
      $("#shareStatus").textContent = "浏览器不允许自动复制，请手动选中上方链接复制";
    }
  });

  renderRanks();
  const saved = shareParam ? null : localStorage.getItem(STORAGE_KEY);
  if (saved) {
    try { applyData(JSON.parse(saved)); } catch { applyData(structuredClone(defaultData)); }
  } else {
    applyData(structuredClone(defaultData));
  }
  initializeCloud();
  // 依赖 CDN 的组件：截图、Supabase 登录/数据库、二维码。编辑和本机保存仍可离线使用。
})();
</script>
</body>
</html>
