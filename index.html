<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>星际漫游者 · 可观测宇宙探索</title>
<style>
:root{
  --bg:#04070f; --bg2:#0a1224; --panel:#0d1830; --panel2:#122140;
  --gold:#f0c46a; --gold2:#ffdf9e; --cyan:#6fd6ff; --text:#dfe8f5; --muted:#8fa3c4;
  --accent:#5aa9ff; --line:#1e3052; --good:#5fe3a1;
}
*{margin:0;padding:0;box-sizing:border-box;-webkit-tap-highlight-color:transparent}
html,body{height:100%;overflow:hidden;background:var(--bg);color:var(--text);
  font-family:"PingFang SC","Microsoft YaHei","Segoe UI",system-ui,sans-serif;user-select:none;-webkit-user-select:none}
#wrap{position:fixed;inset:0}
canvas{display:block;position:absolute;inset:0;cursor:grab}
canvas.grabbing{cursor:grabbing}

/* top bar */
#topbar{position:absolute;top:0;left:0;right:0;height:56px;display:flex;align-items:center;
  padding:0 14px;gap:10px;background:linear-gradient(180deg,rgba(4,7,15,.9),rgba(4,7,15,0));
  pointer-events:none;z-index:20}
#topbar .brand{display:flex;flex-direction:column;line-height:1.15;pointer-events:auto}
#topbar .brand b{font-size:17px;color:var(--gold);letter-spacing:1px;font-weight:700}
#topbar .brand span{font-size:11px;color:var(--muted)}
#topbar .spacer{flex:1}
.btn{pointer-events:auto;background:rgba(18,33,64,.85);border:1px solid var(--line);color:var(--text);
  padding:8px 13px;border-radius:10px;font-size:13px;cursor:pointer;transition:.18s;backdrop-filter:blur(6px);
  display:inline-flex;align-items:center;gap:6px;white-space:nowrap}
.btn:hover{background:#1a2f5c;border-color:#2d477d}
.btn.gold{background:linear-gradient(135deg,#7a5a1f,#c79a3e);color:#1a1204;border-color:#e4bd6b;font-weight:700}
.btn.gold:hover{background:linear-gradient(135deg,#8f6b25,#d8ab4e)}
.btn:active{transform:scale(.96)}

/* bottom nav */
#botnav{position:absolute;bottom:12px;left:50%;transform:translateX(-50%);display:flex;gap:8px;
  background:rgba(8,14,28,.82);border:1px solid var(--line);padding:8px 10px;border-radius:14px;
  backdrop-filter:blur(8px);z-index:20;max-width:96vw;overflow-x:auto}
#botnav button{background:transparent;border:1px solid transparent;color:var(--muted);padding:7px 12px;
  border-radius:9px;font-size:12.5px;cursor:pointer;transition:.18s;white-space:nowrap;font-family:inherit}
#botnav button .step{font-size:10px;opacity:.7;display:block;margin-top:1px}
#botnav button:hover{color:var(--text)}
#botnav button.on{background:rgba(90,169,255,.16);border-color:var(--accent);color:#fff}
#botnav button.on .step{color:var(--cyan)}

/* hint */
#hint{position:absolute;bottom:78px;left:50%;transform:translateX(-50%);font-size:12px;color:var(--muted);
  background:rgba(8,14,28,.7);padding:6px 12px;border-radius:20px;pointer-events:none;z-index:15;transition:.4s;opacity:1}
#hint.fade{opacity:0}

/* knowledge panel */
#panel{position:absolute;top:0;right:0;bottom:0;width:min(400px,92vw);background:linear-gradient(180deg,#0c1730,#081021);
  border-left:1px solid var(--line);z-index:30;transform:translateX(105%);transition:transform .35s cubic-bezier(.2,.8,.2,1);
  display:flex;flex-direction:column;box-shadow:-10px 0 40px rgba(0,0,0,.5)}
#panel.open{transform:translateX(0)}
#panel .head{padding:16px 16px 10px;display:flex;align-items:flex-start;gap:10px}
#panel .dot{width:42px;height:42px;border-radius:50%;flex:0 0 42px;box-shadow:0 0 18px rgba(255,255,255,.25);margin-top:2px}
#panel .tt{flex:1;min-width:0}
#panel .tt h2{font-size:20px;color:#fff;display:flex;align-items:center;gap:8px;flex-wrap:wrap}
#panel .tt h2 .en{font-size:12px;color:var(--muted);font-weight:400}
#panel .tt .type{font-size:12px;color:var(--cyan);margin-top:3px}
#panel .badge{font-size:10.5px;background:rgba(95,227,161,.15);color:var(--good);border:1px solid rgba(95,227,161,.4);
  padding:2px 8px;border-radius:12px;display:inline-block}
#panel .close{background:transparent;border:none;color:var(--muted);font-size:24px;cursor:pointer;line-height:1;padding:4px}
#panel .close:hover{color:#fff}
#panel .body{flex:1;overflow-y:auto;padding:6px 16px 16px;-webkit-overflow-scrolling:touch}
#panel h4{font-size:12px;color:var(--gold);letter-spacing:2px;margin:14px 0 8px}
#panel table{width:100%;border-collapse:collapse;font-size:13px}
#panel table td{padding:6px 4px;border-bottom:1px solid rgba(30,48,82,.6);vertical-align:top}
#panel table td:first-child{color:var(--muted);width:88px;flex:0 0 88px}
#panel table td:last-child{color:#eaf2ff}
#panel ul{list-style:none}
#panel ul li{position:relative;padding:7px 0 7px 18px;font-size:13.5px;line-height:1.6;color:#d6e2f5}
#panel ul li::before{content:"✦";position:absolute;left:0;top:8px;color:var(--gold);font-size:11px}
#panel .note{font-size:11px;color:var(--muted);margin-top:12px;line-height:1.5}

/* field guide */
#guide{position:absolute;top:0;left:0;bottom:0;width:min(340px,88vw);background:linear-gradient(180deg,#0c1730,#081021);
  border-right:1px solid var(--line);z-index:30;transform:translateX(-105%);transition:transform .35s cubic-bezier(.2,.8,.2,1);
  display:flex;flex-direction:column;box-shadow:10px 0 40px rgba(0,0,0,.5)}
#guide.open{transform:translateX(0)}
#guide .gh{padding:16px;border-bottom:1px solid var(--line);display:flex;justify-content:space-between;align-items:center}
#guide .gh h3{font-size:16px;color:var(--gold)}
#guide .gh .close{background:none;border:none;color:var(--muted);font-size:22px;cursor:pointer}
#guide .prog{padding:12px 16px;font-size:13px;color:var(--muted)}
#guide .prog b{color:var(--good);font-size:16px}
#guide .bar{height:6px;background:#101e3a;border-radius:4px;margin:0 16px 12px;overflow:hidden}
#guide .bar i{display:block;height:100%;background:linear-gradient(90deg,#5aa9ff,#f0c46a);width:0;transition:width .5s}
#guide .list{flex:1;overflow-y:auto;padding:0 10px 16px;-webkit-overflow-scrolling:touch}
#guide .cat{font-size:11px;color:var(--cyan);letter-spacing:2px;margin:14px 6px 6px}
#guide .itm{display:flex;align-items:center;gap:9px;padding:7px 8px;border-radius:9px;font-size:13px;color:#c7d5ea;cursor:pointer}
#guide .itm:hover{background:rgba(90,169,255,.1)}
#guide .itm.found .nm{color:#fff}
#guide .itm.locked{opacity:.45;cursor:default}
#guide .itm .ic{width:11px;height:11px;border-radius:50%;flex:0 0 11px;background:#334}
#guide .itm.locked .ic{background:#1c2436;border:1px solid #2a3650}
#guide .itm .nm{flex:1}

/* share modal */
#modal{position:fixed;inset:0;background:rgba(2,5,12,.7);z-index:40;display:none;align-items:center;justify-content:center;padding:20px;backdrop-filter:blur(4px)}
#modal.show{display:flex}
#modal .box{background:linear-gradient(180deg,#122140,#0a1428);border:1px solid var(--line);border-radius:16px;
  width:min(460px,94vw);padding:22px;box-shadow:0 20px 60px rgba(0,0,0,.6);max-height:88vh;overflow-y:auto}
#modal h3{color:var(--gold);font-size:18px;margin-bottom:6px}
#modal p{font-size:13px;color:var(--muted);line-height:1.6;margin-bottom:12px}
#modal label{display:block;font-size:12px;color:var(--cyan);margin:14px 0 6px}
#modal textarea{width:100%;height:64px;background:#081021;border:1px solid var(--line);color:var(--text);
  border-radius:9px;padding:8px;font-size:11px;resize:vertical;font-family:monospace}
#modal .row{display:flex;gap:8px;flex-wrap:wrap;margin-top:8px}
#modal .tip{font-size:11.5px;color:var(--muted);margin-top:14px;padding-top:12px;border-top:1px solid var(--line);line-height:1.7}

/* toast */
#toast{position:fixed;left:50%;bottom:100px;transform:translateX(-50%) translateY(20px);background:#122140;border:1px solid var(--accent);
  color:#fff;padding:10px 18px;border-radius:12px;font-size:13px;opacity:0;pointer-events:none;transition:.3s;z-index:50;box-shadow:0 8px 30px rgba(0,0,0,.5)}
#toast.show{opacity:1;transform:translateX(-50%) translateY(0)}

@media (max-width:640px){
  #topbar .brand b{font-size:15px}
  #topbar .brand span{font-size:10px}
  .btn{padding:7px 10px;font-size:12px}
  #panel{width:100vw}
  #guide{width:88vw}
  #botnav button{padding:6px 9px;font-size:11.5px}
}
</style>
</head>
<body>
<div id="wrap">
  <canvas id="cv"></canvas>

  <div id="topbar">
    <div class="brand">
      <b>✦ 星际漫游者</b>
      <span>可观测宇宙探索 · Cosmos Explorer</span>
    </div>
    <div class="spacer"></div>
    <button class="btn" id="btnGuide">📖 发现手册</button>
    <button class="btn gold" id="btnShare">🚀 分享探索</button>
  </div>

  <div id="hint">🖱️ 滚轮缩放 · 拖拽移动 · 点击天体查看知识</div>

  <div id="botnav"></div>

  <div id="guide">
    <div class="gh"><h3>📖 发现手册</h3><button class="close" data-close="guide">✕</button></div>
    <div class="prog">已发现 <b id="progN">0</b> / <span id="progT">0</span> 个天体</div>
    <div class="bar"><i id="progBar"></i></div>
    <div class="list" id="guideList"></div>
  </div>

  <div id="panel">
    <div class="head">
      <div class="dot" id="pDot"></div>
      <div class="tt">
        <h2><span id="pName"></span><span class="en" id="pEn"></span></h2>
        <div class="type" id="pType"></div>
      </div>
      <button class="close" data-close="panel">✕</button>
    </div>
    <div class="body">
      <span class="badge" id="pBadge">✦ 已收录</span>
      <h4>基本数据</h4>
      <table id="pStats"></table>
      <h4>你要知道的</h4>
      <ul id="pFacts"></ul>
      <p class="note" id="pNote"></p>
    </div>
  </div>

  <div id="modal">
    <div class="box">
      <h3>🚀 分享你的宇宙探索</h3>
      <p>你的探索进度已保存在链接里，把它发给朋友，对方打开就能看到你发现的星球！</p>
      <label>① 分享链接（部署到网页后使用）</label>
      <textarea id="shareLink" readonly></textarea>
      <div class="row">
        <button class="btn gold" id="copyLink">📋 复制链接</button>
        <button class="btn" id="copyCode">📋 复制进度码</button>
      </div>
      <label>② 探索进度码（发给朋友，对方在"分享"里粘贴导入）</label>
      <textarea id="shareCode" readonly></textarea>
      <div class="tip">
        💡 <b>两种分享方式：</b><br>
        · 把这个 HTML 文件直接发给朋友，用浏览器打开即可玩；<br>
        · 或部署到免费平台（GitHub Pages / Netlify / Vercel）后点"复制链接"分享；<br>
        · 朋友拿到"进度码"后，在"分享"弹窗粘贴并点"导入进度"，即可看到你的探索成果。
      </div>
    </div>
  </div>
</div>
<div id="toast"></div>

<script>
"use strict";
/* ============================================================
   天文数据 —— 全部采用公开权威数值
   动态数据（如卫星数）标注统计口径；距离/大小等为标准值
============================================================ */
const SCENES = [
{
  id:'solar', name:'太阳系', step:'第 1 层', en:'Solar System',
  hint:'我们的家园：太阳与八大行星、矮行星、小行星带、柯伊伯带与奥尔特云。',
  bodies:[
    {id:'sun', name:'太阳', en:'The Sun', type:'恒星 · G2V 黄矮星', x:0.5,y:0.5,r:34,color:'#ffd166',
     stats:[['直径','139.2万公里（地球的109倍）'],['表面温度','约5500°C；核心约1500万°C'],['质量占比','占太阳系总质量的99.86%'],['距银心','约2.6万光年'],['绕银心周期','约2.3亿年（一个“银河年”）'],['年龄','约46亿年']],
     facts:['太阳每秒通过核聚变把约6亿吨氢转化为氦，释放的能量相当于910亿颗百万吨级氢弹。','太阳光从核心“挤”到表面平均要10万年，但从表面到地球只需8分多钟。','它是一颗黄矮星，总寿命约100亿年，如今正值“中年”。','太阳耀斑与日冕物质抛射会造成极光，也会干扰卫星通信与电网。']},

    {id:'mercury', name:'水星', en:'Mercury', type:'行星 · 岩质', x:0.5,y:0.42,r:7,color:'#b8a898',
     stats:[['直径','4879公里'],['距太阳','0.39天文单位（约5790万公里）'],['公转周期','88天'],['自转周期','58.6天（3:2自旋轨道共振）'],['表面温度','-173°C ~ 427°C'],['卫星','0颗']],
     facts:['太阳系最小、离太阳最近的行星。','几乎没有大气，只有极稀薄的外逸层，昼夜温差高达600°C，是温差最大的行星。','一次“日出到日出”约176个地球日，比它的一年还长。','公转速度最快，约47.9公里/秒。']},

    {id:'venus', name:'金星', en:'Venus', type:'行星 · 岩质', x:0.5,y:0.34,r:10,color:'#e8c46a',
     stats:[['直径','12104公里'],['距太阳','0.72天文单位（约1.08亿公里）'],['公转周期','224.7天'],['自转周期','243天（逆向自转）'],['表面温度','约465°C（最热行星）'],['卫星','0颗']],
     facts:['失控的温室效应使它成为太阳系最热的行星，比离太阳更近的水星还热。','大气96.5%是二氧化碳，表面气压约为地球海平面的92倍，并飘着硫酸云。','它逆向自转且自转比公转还慢：在金星上“一天”比“一年”长，太阳从西方升起。','清晨的“启明星”、黄昏的“长庚星”都是它，是夜空中最亮的行星。']},

    {id:'earth', name:'地球', en:'Earth', type:'行星 · 岩质', x:0.5,y:0.25,r:11,color:'#5aa9ff',
     stats:[['直径','12742公里'],['距太阳','1天文单位（约1.496亿公里）'],['公转周期','365.25天'],['自转周期','23小时56分'],['平均温度','约15°C'],['卫星','1颗（月球）']],
     facts:['目前已知唯一孕育生命的星球，约71%的表面被液态水覆盖。','大气约78%氮、21%氧，磁场像盾牌一样偏转太阳风，保护着生命。','地球自转轴倾斜约23.4°，带来了四季变化。','它是我们目前唯一的家园——至少暂时如此。']},

    {id:'moon', name:'月球', en:'The Moon', type:'卫星', x:0.47,y:0.21,r:5,color:'#cfd4dc',
     stats:[['直径','3474公里'],['距地球','约38.44万公里（平均）'],['公转/自转','27.3天（潮汐锁定）'],['表面温度','-173°C ~ 127°C']],
     facts:['潮汐锁定使它永远以同一面朝向地球，我们只能看到“正面”。','它正以每年约3.8厘米的速度远离地球。','月球的引力造就了地球的潮汐。','它是人类唯一亲身踏足的星球：1969年阿波罗11号首次登月。','主流理论认为它约45亿年前由“忒伊亚”撞击地球后形成的碎片汇聚而成。']},

    {id:'mars', name:'火星', en:'Mars', type:'行星 · 岩质', x:0.5,y:0.16,r:9,color:'#e06c4a',
     stats:[['直径','6779公里'],['距太阳','1.52天文单位（约2.28亿公里）'],['公转周期','687天'],['自转周期','24.6小时'],['平均温度','约-63°C'],['卫星','2颗（火卫一、火卫二）']],
     facts:['红色来自表面大量的氧化铁——本质上是“铁锈”。','拥有太阳系最高火山奥林帕斯山（约21.9公里，是珠峰2.5倍）和最长的水手号峡谷（约4000公里）。','两极有由水冰和干冰组成的极冠，地表留有远古液态水冲刷的痕迹。','它是寻找地外生命和未来人类登陆的首选目标。']},

    {id:'asteroidbelt', name:'小行星带', en:'Asteroid Belt', type:'区域 · 小天体带', x:0.74,y:0.41,r:9,color:'#9a8f80',
     stats:[['位置','火星与木星之间，约2.2–3.2天文单位'],['最大成员','谷神星（直径946公里）'],['总质量','不到月球的4%']],
     facts:['它并非科幻片里“飞船难穿”的密集障碍区——小行星之间的平均距离约100万公里。','含有数十万颗小天体，总质量却不到月球的一半。','它可能是因木星引力干扰而没能聚合成的“行星胚”。','谷神星是其中唯一的矮行星。']},

    {id:'jupiter', name:'木星', en:'Jupiter', type:'行星 · 气态巨行星', x:0.5,y:0.86,r:24,color:'#d9a066',
     stats:[['直径','139820公里（太阳系最大行星）'],['距太阳','5.2天文单位（约7.79亿公里）'],['公转周期','11.86年'],['自转周期','9小时56分（最快）'],['云顶温度','约-108°C'],['卫星','截至2023年已确认95颗']],
     facts:['质量是其他七大行星总和的2.5倍，是名副其实的“行星之王”。','大红斑是一个持续了至少数百年的巨型风暴，比整个地球还大。','伽利略四大卫星中，木卫二“欧罗巴”的冰下海洋被视为寻找地外生命的重要候选。','它的磁场是行星中最强的，约为地球的2万倍。','若木星质量再大70–80倍，内部就能点燃核聚变，成为一颗恒星。']},

    {id:'saturn', name:'土星', en:'Saturn', type:'行星 · 气态巨行星', x:0.5,y:0.14,r:21,color:'#e3c98a',
     stats:[['直径','116460公里（不含环）'],['距太阳','9.5天文单位（约14.3亿公里）'],['公转周期','29.4年'],['自转周期','10小时42分'],['云顶温度','约-139°C'],['卫星','截至2023年已确认146颗（最多）']],
     facts:['平均密度约0.69克/立方厘米，比水还轻——理论上它能“浮”在水面上。','壮观的环主要由水冰构成：宽约28万公里，平均厚度却只有约10米。','土卫六“泰坦”拥有浓密的氮大气和甲烷湖泊；土卫二“恩克拉多斯”喷发出冰下海洋的水冰羽流。','它是太阳系卫星数量最多的行星。']},

    {id:'uranus', name:'天王星', en:'Uranus', type:'行星 · 冰巨行星', x:0.5,y:0.78,r:15,color:'#8fd4dc',
     stats:[['直径','50724公里'],['距太阳','19.2天文单位（约28.7亿公里）'],['公转周期','84年'],['自转周期','17.2小时（逆向）'],['温度','对流层顶约-224°C（大气最冷行星）'],['卫星','已知28颗']],
     facts:['自转轴倾斜约97.8°，几乎“躺着”绕太阳转——两极会轮流经历42年的白昼与黑夜。','蓝绿色来自大气中的甲烷吸收红光。','它是第一颗用望远镜发现的行星（1781年，威廉·赫歇尔）。','由于侧躺，它的环几乎垂直于公转面。']},

    {id:'neptune', name:'海王星', en:'Neptune', type:'行星 · 冰巨行星', x:0.5,y:0.06,r:14,color:'#5a7dff',
     stats:[['直径','49244公里'],['距太阳','30.1天文单位（约45亿公里）'],['公转周期','164.8年'],['自转周期','16.1小时'],['云顶温度','约-218°C'],['卫星','已知16颗']],
     facts:['太阳系风速最快，可达约2100公里/小时，接近超音速。','它是“用笔算出来的行星”：1846年由勒维耶和亚当斯计算、伽勒观测确认。','深蓝色同样来自甲烷吸收红光。','自1846年发现到2011年，它才刚刚绕太阳走完一圈。']},

    {id:'ceres', name:'谷神星', en:'Ceres', type:'矮行星 · 小行星带', x:0.78,y:0.45,r:6,color:'#9aa5ad',
     stats:[['直径','946公里'],['距太阳','约2.77天文单位'],['公转周期','4.6年'],['类型','矮行星（小行星带最大天体）']],
     facts:['1801年发现时曾被当作行星，2006年被归为矮行星。','它是小行星带中最大的天体，NASA“黎明号”2015年抵达。','表面的亮斑被认为是盐类沉积。','它内部可能藏有地下卤水，甚至存在与生命相关的有机物。']},

    {id:'pluto', name:'冥王星', en:'Pluto', type:'矮行星 · 柯伊伯带', x:0.66,y:0.12,r:6,color:'#c9b8a0',
     stats:[['直径','2377公里'],['距太阳','39.5天文单位（平均约59亿公里）'],['公转周期','248年'],['自转周期','6.4天'],['卫星','5颗（最大：卡戎）']],
     facts:['2006年被国际天文学联合会从“行星”重新归类为“矮行星”。','“新视野号”2015年飞掠，拍到著名的心形平原“汤博区”。','它与最大的卫星卡戎互相潮汐锁定，可看作一对“双矮行星”。','表面有氮冰、水冰山脉和冰川般的软冰平原。']},

    {id:'eris', name:'阋神星', en:'Eris', type:'矮行星 · 离散盘', x:0.60,y:0.03,r:6,color:'#b9c2cc',
     stats:[['直径','2326公里（略小于冥王星）'],['距太阳','67.7天文单位（平均）'],['公转周期','557年'],['卫星','1颗（迪丝诺美亚）']],
     facts:['质量比冥王星大约27%，是“压垮”冥王星行星地位的最后一根稻草。','2005年发现后，直接促使国际天文学联合会2006年重新定义“行星”。','表面温度低至约-243°C，覆盖着冻结的甲烷冰。','它位于柯伊伯带之外的“离散盘”，是已知最遥远的矮行星之一。']},

    {id:'kuiperbelt', name:'柯伊伯带', en:'Kuiper Belt', type:'区域 · 冰质小天体带', x:0.32,y:0.08,r:8,color:'#6f7d99',
     stats:[['位置','海王星轨道之外，约30–55天文单位'],['成分','以水冰、甲烷冰、氨冰为主']],
     facts:['它是冥王星、阋神星、鸟神星、妊神星等矮行星的家园。','短周期彗星（如哈雷彗星）发源于此。','“新视野号”2019年飞掠的“天涯海角”（Arrokoth）就位于这里。','据估计，带内有数十万个直径超过100公里的冰质天体。']},

    {id:'oortcloud', name:'奥尔特云', en:'Oort Cloud', type:'理论结构 · 彗星仓库', x:0.12,y:0.2,r:7,color:'#5f6e8a',
     stats:[['位置','约2000–100000天文单位（远达约1–2光年）'],['性质','包围太阳系的球状云团（理论预测）']],
     facts:['长周期彗星（如海尔-波普彗星）的故乡。','它从未被直接观测到，是由彗星轨道反推出来的理论结构。','可能含有数万亿颗冰质天体。','它标志着太阳引力控制的边界，旅行者1号需要数万年才能穿过它。']}
  ]
},
{
  id:'stars', name:'恒星世界', step:'第 2 层', en:'Stellar World',
  hint:'从最近的邻居比邻星，到已知最大、最重的恒星——这里按真实距离（对数尺度）排列。',
  bodies:[
    {id:'sun2', name:'太阳（参照）', en:'The Sun', type:'恒星 · G2V', x:0.13,y:0.5,r:15,color:'#ffd166',
     stats:[['作用','距离参照点：0光年']],
     facts:['把太阳放在这里作为距离起点，向外就是一颗颗恒星邻居。']},
    {id:'proxima', name:'比邻星', en:'Proxima Centauri', type:'红矮星 · M5.5Ve', x:0.27,y:0.32,r:10,color:'#ff7a59',
     stats:[['距离','4.24光年（离太阳最近的恒星）'],['直径','约太阳的1/7'],['质量','约太阳的12%']],
     facts:['它是半人马座α三合星的成员之一，是离我们最近的恒星。','拥有行星“比邻星b”（约1.17倍地球质量），恰好位于宜居带。','红矮星寿命可达万亿年，远超太阳。','它常有强烈的耀斑爆发，可能影响其行星的大气。']},
    {id:'alphacentauri', name:'半人马座α（南门二）', en:'Alpha Centauri', type:'三合星系统', x:0.30,y:0.58,r:13,color:'#ffd9a0',
     stats:[['距离','4.37光年'],['成员','类日恒星A、B + 红矮星比邻星']],
     facts:['除太阳外最近的恒星系统，肉眼可见为南天第三亮星。','A星和B星互相绕转，周期约80年；比邻星可能是它的第三个成员。','科幻名著《三体》的故事就发生在这里。']},
    {id:'barnard', name:'巴纳德星', en:"Barnard's Star", type:'红矮星', x:0.35,y:0.22,r:9,color:'#ff8f6b',
     stats:[['距离','约5.96光年'],['类型','红矮星']],
     facts:['除半人马座α系统外离我们最近的恒星。','拥有已知最大的自行——每年在天空中移动约10.3角秒。','2018年曾宣布发现其行星“巴纳德星b”（后续仍有争议）。','以发现者、天文学家爱德华·巴纳德命名。']},
    {id:'sirius', name:'天狼星', en:'Sirius', type:'主序星A1V + 白矮星伴星', x:0.40,y:0.62,r:13,color:'#cfe8ff',
     stats:[['距离','8.6光年'],['视星等','-1.46（全天最亮恒星）'],['亮度','约太阳的25倍']],
     facts:['它是夜空中最亮的恒星。','这是一个双星系统，天狼星B是历史上第一颗被发现的白矮星（1862年）。','“会挽雕弓如满月，西北望，射天狼”中的“天狼”就是它。','质量约太阳的2倍，表面温度近1万°C。']},
    {id:'vega', name:'织女星', en:'Vega', type:'主序星 A0V', x:0.46,y:0.30,r:11,color:'#bfe0ff',
     stats:[['距离','25光年'],['质量','约太阳的2.1倍'],['亮度','约太阳的40倍']],
     facts:['北天最亮恒星之一，是“夏季大三角”的顶点。','约1.2万年前它曾是北极星，约公元13700年将再次成为北极星。','1850年，它成为第一颗被拍摄下光谱的恒星。','牛郎织女的传说让它在中国家喻户晓。']},
    {id:'polaris', name:'北极星（勾陈一）', en:'Polaris', type:'造父变星 · 三合星', x:0.62,y:0.16,r:12,color:'#f5e7c8',
     stats:[['距离','约433光年'],['距北天极','约0.7°'],['类型','造父变星（亮度周期性脉动）']],
     facts:['地球自转轴目前几乎正对着它，所以它成了“指北星”。','它其实是一颗造父变星，亮度会周期性地变化。','古代航海和导航都离不开它。','由于地球岁差，约1.3万年后织女星将取代它成为北极星。']},
    {id:'betelgeuse', name:'参宿四', en:'Betelgeuse', type:'红超巨星 · M1-2', x:0.72,y:0.50,r:16,color:'#ff7a4d',
     stats:[['距离','约500–600光年'],['直径','约太阳的900–1000倍'],['状态','红超巨星末期']],
     facts:['它是猎户座左肩的红色亮星。','如果把它放在太阳的位置，它的表面会越过木星轨道。','它处于生命末期，预计未来约10万年内可能爆发成超新星。','2019–2020年它曾明显变暗（“大变暗”事件），可能与抛射尘埃有关。']},
    {id:'uyscuti', name:'盾牌座UY', en:'UY Scuti', type:'红超巨星', x:0.86,y:0.34,r:12,color:'#ff6b3d',
     stats:[['距离','约9500光年'],['直径','约太阳的1708倍'],['体积','约太阳的50亿倍']],
     facts:['曾长期被认为是体积最大的已知恒星，后来被史蒂文森2-18等超越。','若置于太阳位置，它的边缘将接近土星轨道。','体积庞大，但质量只有太阳的约7–10倍，密度极低。','因距离遥远，肉眼并不可见。']},
    {id:'stephenson', name:'史蒂文森2-18', en:'Stephenson 2-18', type:'红超巨星', x:0.93,y:0.56,r:13,color:'#ff5e2e',
     stats:[['距离','约2万光年'],['半径','约太阳的2150倍（已知最大恒星之一）'],['体积','约太阳的100亿倍']],
     facts:['目前已知半径最大的恒星之一，半径约15亿公里。','若置于太阳位置，其边缘将接近土星轨道（约10天文单位）。','质量约太阳的12–16倍，而体积可达太阳的100亿倍。']},
    {id:'r136a1', name:'R136a1', en:'R136a1', type:'沃尔夫-拉叶星', x:0.82,y:0.78,r:11,color:'#b3d9ff',
     stats:[['距离','约16.3万光年（大麦哲伦云）'],['质量','约太阳的170–215倍（已知最大质量恒星之一）'],['亮度','太阳的数百万倍']],
     facts:['已知质量最大的恒星之一，位于银河系的卫星星系——大麦哲伦云。','它属于蜘蛛星云中的R136星团。','它的寿命只有数百万年，将以前所未有的超新星爆发终结。','表面温度高达数万度，发出极强的紫外光。']}
  ]
},
{
  id:'galaxy', name:'银河系', step:'第 3 层', en:'Milky Way',
  hint:'我们的“宇宙岛屿”——一个直径约10万光年的棒旋星系，藏着黑洞、星云与星团。',
  bodies:[
    {id:'milkyway', name:'银河系', en:'Milky Way Galaxy', type:'棒旋星系 · SBbc', x:0.5,y:0.5,r:34,color:'#aac7ff',
     stats:[['盘面直径','约10万光年'],['恒星数量','1000亿–4000亿颗'],['太阳位置','距银心约2.6万光年'],['中心','超大质量黑洞 人马座A*']],
     facts:['太阳以约220–250公里/秒绕银心运行，约2.3亿年转一圈，称一个“银河年”。','银心黑洞人马座A*的质量约为太阳的430万倍。','从地球仰望，它是横贯夜空的乳白色光带，故称“银河”。','银河系正不断吞并周围的矮星系。','约45亿年后，它将与仙女座星系相撞合并。']},
    {id:'sgra', name:'人马座A*', en:'Sagittarius A*', type:'超大质量黑洞', x:0.5,y:0.5,r:10,color:'#2b2b3d',
     stats:[['距地球','约2.6万光年'],['质量','约太阳的430万倍'],['首张照片','2022年（EHT）']],
     facts:['2022年事件视界望远镜（EHT）发布了它的首张照片，是人类拍到的第二张黑洞照片。','它相对“安静”，吸积物质的速率很低。','周围恒星（如S2）的高速绕转轨道，有力地证明了它的存在。','2020年诺贝尔物理学奖授予了研究银河系中心黑洞的科学家。']},
    {id:'m42', name:'猎户座大星云', en:'Orion Nebula (M42)', type:'发射星云 · 恒星形成区', x:0.64,y:0.58,r:11,color:'#ff8fb3',
     stats:[['距离','约1344光年'],['直径','约24光年'],['性质','离地球最近的大质量恒星形成区']],
     facts:['肉眼可见的明亮星云，位于猎户座“佩剑”的中间。','它是距离地球最近的大质量恒星诞生地。','中心有著名的“四合星”（猎户座四边形星团）。','哈勃望远镜在这里拍摄到大量正在形成的原行星盘。']},
    {id:'m16', name:'鹰状星云 · 创生之柱', en:'Eagle Nebula (M16)', type:'发射星云 + 疏散星团', x:0.67,y:0.40,r:10,color:'#c7a6ff',
     stats:[['距离','约7000光年'],['著名结构','“创生之柱”']],
     facts:['1995年哈勃拍摄的“创生之柱”，是最著名的天文照片之一。','柱状结构是正在孕育恒星的冷气体与尘埃柱，每根高数光年。','恒星在柱内形成，又用星光和星风侵蚀着孕育它的母体。']},
    {id:'m1', name:'蟹状星云', en:'Crab Nebula (M1)', type:'超新星遗迹', x:0.70,y:0.66,r:9,color:'#7fd8d8',
     stats:[['距离','约6500光年'],['来源','公元1054年超新星爆发'],['中心','每秒自转约30次的中子星']],
     facts:['公元1054年超新星爆发的遗迹，中国宋代史书有“客星”的详细记录。','这是人类第一次把超新星遗迹与古代超新星记录对应起来。','它正以每秒约1500公里的速度膨胀。','中心的脉冲星在X射线和伽马射线波段极为明亮。']},
    {id:'m57', name:'环状星云', en:'Ring Nebula (M57)', type:'行星状星云', x:0.60,y:0.30,r:8,color:'#9be0c0',
     stats:[['距离','约2300光年'],['性质','类太阳恒星的“死亡面纱”']],
     facts:['它是类太阳恒星死亡后抛出的气体壳层，“行星状星云”只是历史误称，与行星无关。','中心残留一颗白矮星。','约50亿年后，太阳也可能走向类似的结局。','小型望远镜中可见烟圈般的美丽外观。']},
    {id:'m45', name:'昴星团（七姐妹）', en:'Pleiades (M45)', type:'疏散星团', x:0.55,y:0.22,r:10,color:'#aad0ff',
     stats:[['距离','约440光年'],['年龄','约1亿年（非常年轻）'],['肉眼可见','通常6–7颗亮星']],
     facts:['北天最著名的疏散星团，肉眼就能看到一团小“北斗”。','成员星被蓝色的反射星云包围，像裹着薄纱。','中国称“昴宿”，《西游记》里还有“昴日星官”。','日本汽车品牌“斯巴鲁”的名字和标志就来自昴星团。']},
    {id:'m13', name:'武仙座球状星团', en:'Hercules Cluster (M13)', type:'球状星团', x:0.34,y:0.26,r:9,color:'#f2d8a0',
     stats:[['距离','约2.2万光年'],['恒星数量','数十万颗'],['年龄','约120亿年']],
     facts:['北天最明亮的球状星团，直径约145光年。','它聚集着宇宙中最古老的一批恒星。','1974年，阿雷西博射电望远镜曾向M13发送“阿雷西博信息”。']},
    {id:'cygnusx1', name:'天鹅座X-1', en:'Cygnus X-1', type:'恒星级黑洞双星', x:0.40,y:0.70,r:8,color:'#4d5b7a',
     stats:[['距离','约6100光年'],['黑洞质量','约太阳的21倍']],
     facts:['历史上第一个被广泛接受的黑洞候选体（1970年代初发现）。','霍金曾就“它是不是黑洞”打赌，1990年认输。','黑洞不断从伴星吸积物质，发出强烈的X射线。','它是X射线天文学最著名的研究对象之一。']},
    {id:'sunpos', name:'太阳在银河中的位置', en:'Sun in the Milky Way', type:'标注 · 猎户臂内侧', x:0.68,y:0.52,r:8,color:'#ffd166',
     stats:[['距银心','约2.6万光年'],['所在旋臂','猎户臂（局域旋臂）内侧'],['绕银心速度','约220–250公里/秒']],
     facts:['太阳位于银河系盘面偏内侧、距银心约2.6万光年的地方。','从这里出发的光，要经过2.6万年才能抵达银心。','太阳和邻近恒星都围绕银心高速运动，每秒数百公里。']}
  ]
},
{
  id:'localgroup', name:'本星系群', step:'第 4 层', en:'Local Group',
  hint:'银河系的“朋友圈”：约80多个星系被引力束缚在一起，直径约1000万光年。',
  bodies:[
    {id:'localgroup', name:'本星系群', en:'Local Group', type:'星系群', x:0.5,y:0.5,r:30,color:'#7ea6e0',
     stats:[['直径','约1000万光年'],['成员','约80多个星系'],['两大主角','银河系 与 仙女座星系']],
     facts:['银河系与仙女座星系是群中两个最大的成员，各自率领一群卫星星系。','大多数成员都是不起眼的矮星系。','本星系群之上还有更大的“室女座超星系团”。']},
    {id:'milkyway', name:'银河系', en:'Milky Way Galaxy', type:'棒旋星系', x:0.28,y:0.52,r:22,color:'#aac7ff',
     stats:[['直径','约10万光年'],['恒星数量','1000亿–4000亿颗'],['卫星星系','大小麦哲伦云等']],
     facts:['本星系群的两大主角之一。','它与仙女座星系正以约110公里/秒相互靠近。']},
    {id:'andromeda', name:'仙女座星系', en:'Andromeda Galaxy (M31)', type:'旋涡星系', x:0.78,y:0.45,r:26,color:'#d9b3ff',
     stats:[['距离','约254万光年'],['直径','约22万光年'],['恒星数量','约1万亿颗']],
     facts:['肉眼可见的最远天体之一，秋季北半球能看到它朦胧的身影。','它是本星系群中最大的星系。','约45亿年后，它将与银河系相撞，合并成“银河仙女星系”。','1924年哈勃通过其中的造父变星证明它在银河系之外，彻底改变了人类的宇宙观。']},
    {id:'triangulum', name:'三角座星系', en:'Triangulum Galaxy (M33)', type:'旋涡星系', x:0.74,y:0.68,r:16,color:'#b3c7ff',
     stats:[['距离','约273万光年'],['直径','约6万光年'],['地位','本星系群第三大星系']],
     facts:['本星系群第三大成员，可能受到仙女座星系的引力影响。','它拥有巨大的恒星形成区NGC 604。','在极佳的暗夜条件下，肉眼勉强可见。']},
    {id:'lmc', name:'大麦哲伦云', en:'Large Magellanic Cloud', type:'不规则矮星系（银河系卫星）', x:0.40,y:0.24,r:13,color:'#c9e0ff',
     stats:[['距离','约16.3万光年'],['性质','银河系的卫星星系']],
     facts:['南半球肉眼可见的云雾状天体。','1987年超新星SN 1987A在此爆发，是400年来最亮的超新星。','它拥有活跃的恒星形成区“蜘蛛星云”。','以葡萄牙航海家麦哲伦命名，其船员在环球航行中记录了这一星云。']},
    {id:'smc', name:'小麦哲伦云', en:'Small Magellanic Cloud', type:'不规则矮星系（银河系卫星）', x:0.46,y:0.16,r:10,color:'#dce8ff',
     stats:[['距离','约20万光年'],['性质','银河系的卫星星系']],
     facts:['1912年，勒维特在这里发现造父变星“周光关系”，成为测量宇宙距离的“标准烛光”。','它与大麦哲伦云之间存在着被潮汐拉扯出的物质流。','它可能正被银河系的引力慢慢撕扯、吞并。']}
  ]
},
{
  id:'universe', name:'可观测宇宙', step:'第 5 层', en:'Observable Universe',
  hint:'光速有限的代价：我们只能看到半径约465亿光年的“可见部分”，里面约2万亿个星系。',
  bodies:[
    {id:'observableuniverse', name:'可观测宇宙', en:'Observable Universe', type:'我们可见的全部时空', x:0.5,y:0.5,r:42,color:'#8fb8ff',
     stats:[['半径','约465亿光年（共动距离）'],['年龄','约138亿年'],['星系数量','估计约2万亿个']],
     facts:['由于光速有限，我们只能看到“光来得及到达我们”的那部分宇宙。','可观测宇宙边缘的光，来自大爆炸后约38万年的微波背景辐射。','宇宙本身可能比可观测范围大得多，甚至可能是无限的。','宇宙正在加速膨胀（1998年发现，获2011年诺贝尔奖）。']},
    {id:'bigbang', name:'大爆炸', en:'The Big Bang', type:'宇宙的开端', x:0.5,y:0.5,r:8,color:'#fff0d0',
     stats:[['时间','约138亿年前'],['性质','时空本身的膨胀']],
     facts:['“大爆炸”不是空间中发生的爆炸，而是空间本身的膨胀。','宇宙诞生于极高温高密的状态，随后膨胀冷却至今。','轻元素（氢、氦、少量锂）的丰度与理论预言高度吻合。','宇宙微波背景辐射和哈勃膨胀，是支持大爆炸理论的两大支柱。']},
    {id:'cmb', name:'宇宙微波背景辐射', en:'Cosmic Microwave Background', type:'大爆炸的“余晖”', x:0.5,y:0.09,r:7,color:'#ffd9a0',
     stats:[['温度','约2.725开尔文（约-270°C）'],['来源','大爆炸后约38万年的“复合”时期']],
     facts:['它是宇宙中最古老的光，弥漫在整个天空。','1964年被彭齐亚斯和威尔逊意外发现，获1978年诺贝尔奖。','它几乎完全均匀，只有十万分之一的微小涨落——这些涨落后来长成了星系和星系团。','它是大爆炸理论最强有力的证据。']},
    {id:'hdf', name:'哈勃深场', en:'Hubble Deep Field', type:'深空观测', x:0.66,y:0.66,r:9,color:'#b3e0ff',
     stats:[['拍摄','1995年（哈勃望远镜）'],['天区','约为满月的1/30'],['结果','约3000个星系']],
     facts:['对着一块“看似空白”的天区曝光10天，竟发现数千个遥远星系。','它是观察星系演化的“时间机器”：看得越远，看到的越是宇宙的早期。','其中许多星系距离超过100亿光年。']},
    {id:'hudf', name:'哈勃超深场', en:'Hubble Ultra Deep Field', type:'深空观测', x:0.72,y:0.36,r:9,color:'#cfe0ff',
     stats:[['拍摄','2003–2004年'],['结果','约1万个星系'],['看到','约130亿光年外的星系']],
     facts:['它的天区面积仅为满月的约1/26，却容纳了约1万个星系。','捕捉到了宇宙早期（大爆炸后仅数亿年）的星系。','后来的红外与韦伯望远镜观测，让我们看到更远、更早的宇宙。']},
    {id:'m87', name:'M87星系 与 M87*黑洞', en:'M87 & M87*', type:'巨椭圆星系 + 超大质量黑洞', x:0.64,y:0.20,r:12,color:'#e6c8ff',
     stats:[['距离','约5350万光年'],['黑洞质量','约太阳的65亿倍'],['首张黑洞照片','2019年（EHT）']],
     facts:['2019年，事件视界望远镜发布的人类首张黑洞照片，拍摄的就是M87*。','照片中的黑洞阴影直径约400亿公里。','它的喷流长达数千光年，以接近光速喷射物质。','M87星系本身拥有数万亿颗恒星，位于室女座星系团。']},
    {id:'ton618', name:'TON 618', en:'TON 618', type:'类星体 · 超大质量黑洞', x:0.30,y:0.28,r:11,color:'#d0b8ff',
     stats:[['距离','约108亿光年（红移约2.22）'],['黑洞质量','约太阳的660亿倍'],['亮度','相当于约140万亿个太阳']],
     facts:['已知质量最大的黑洞之一。','它的吸积盘发出极强光芒，使类星体成为宇宙中最亮的天体之一。','我们看到的，是它约108亿年前的样子。']},
    {id:'virgocluster', name:'室女座星系团', en:'Virgo Cluster', type:'星系团', x:0.62,y:0.78,r:13,color:'#9fd0ff',
     stats:[['距离','约5400万光年'],['成员','约1300–2000个星系'],['中心','巨椭圆星系M87']],
     facts:['离我们最近的富星系团之一。','本星系群所属的“室女座超星系团”得名于此。','星系团中心弥漫着数千万度的高温X射线气体。']},
    {id:'laniakea', name:'拉尼亚凯亚超星系团', en:'Laniakea Supercluster', type:'超星系团', x:0.35,y:0.62,r:15,color:'#a8c8ff',
     stats:[['直径','约5.2亿光年'],['成员','约10万个星系'],['含义','夏威夷语“无尽的天堂”']],
     facts:['银河系所在的超星系团，2014年由夏威夷大学团队定义。','它包含室女座超星系团等许多星系团。','其中心附近有“巨引源”，吸引着周围星系向它流动。']},
    {id:'cosmicweb', name:'宇宙网', en:'Cosmic Web', type:'大尺度纤维状结构', x:0.24,y:0.40,r:10,color:'#7fa8e8',
     stats:[['形态','纤维状结构 + 巨大的空洞'],['最大已知结构','武仙-北冕座长城（跨度约100亿光年）']],
     facts:['宇宙在大尺度上呈海绵状、网状：星系沿纤维和薄片分布，中间是巨大空洞。','这一结构由暗物质的引力骨架决定。','它是宇宙膨胀与引力共同作用的结果。']},
    {id:'darkmatter', name:'暗物质 与 暗能量', en:'Dark Matter & Dark Energy', type:'宇宙的“隐形主角”', x:0.38,y:0.16,r:9,color:'#5a6b8a',
     stats:[['暗物质','约占宇宙的27%'],['暗能量','约占宇宙的68%'],['普通物质','仅约5%']],
     facts:['暗物质不发光、不吸收光，只能通过引力效应（如星系旋转曲线、引力透镜）被察觉。','暗能量推动宇宙加速膨胀。','宇宙中约95%的成分，本质仍是现代物理学最大的谜团之一。','可见的恒星、行星、气体和尘埃，只是宇宙的冰山一角。']}
  ]
}
];

/* 场景顺序：由内到外 */
const ORDER = ['solar','stars','galaxy','localgroup','universe'];
const SCENE_MAP = {}; SCENES.forEach(s=>SCENE_MAP[s.id]=s);
const ALL_BODIES = [];
SCENES.forEach(sc=>sc.bodies.forEach(b=>{ if(!ALL_BODIES.some(a=>a.id===b.id)) ALL_BODIES.push(b); }));
const TOTAL = ALL_BODIES.length;

/* ============ 运行状态 ============ */
let sceneIdx = 0;           // 当前场景索引
let zoom = 1;               // 场景内缩放
let camX = 0, camY = 0;     // 相机平移（归一化）
let discovered = new Set();
let selected = null;        // 当前选中的 body id
let stars = [];             // 背景星
let fading = 0;             // 场景切换提示
let fadeMsg = '';

const cv = document.getElementById('cv');
const ctx = cv.getContext('2d');
let W = 0, H = 0, DPR = 1;

/* ============ 工具 ============ */
function rand(a,b){ return a + Math.random()*(b-a); }
function buildStars(){
  stars = [];
  for(let i=0;i<170;i++){
    stars.push({x:Math.random(), y:Math.random(), r:rand(.4,1.6), a:rand(.2,.9), tw:rand(0,Math.PI*2)});
  }
}

/* ============ 场景切换 ============ */
function currentScene(){ return SCENES[sceneIdx]; }
function goToScene(i, fromWheel){
  if(i<0||i>=SCENES.length) return;
  if(i===sceneIdx){ zoom = Math.min(2.6, Math.max(0.75, zoom)); return; }
  sceneIdx = i;
  zoom = 1; camX = 0; camY = 0;
  selected = null;
  closePanel();
  buildStars();
  showSceneToast();
  updateNav();
  saveProgress();
}
function showSceneToast(){
  const s = currentScene();
  fading = 1; fadeMsg = s.step + ' · ' + s.name + '　' + s.en;
}

/* ============ 发现 / 选择 ============ */
function markDiscovered(id){
  if(!discovered.has(id)){
    discovered.add(id);
    updateGuide();
    saveProgress();
  }
}
function selectBody(b){
  selected = b.id;
  markDiscovered(b.id);
  openPanel(b);
}
function bodyByIdInScene(id, sc){ return sc.bodies.find(b=>b.id===id); }

/* ============ 面板 ============ */
const panel = document.getElementById('panel');
const guide = document.getElementById('guide');
function openPanel(b){
  document.getElementById('pDot').style.background = `radial-gradient(circle at 35% 35%, #fff, ${b.color})`;
  document.getElementById('pDot').style.boxShadow = `0 0 22px ${b.color}`;
  document.getElementById('pName').textContent = b.name;
  document.getElementById('pEn').textContent = b.en;
  document.getElementById('pType').textContent = b.type;
  const sc = currentScene();
  document.getElementById('pBadge').textContent = sc.name + ' · 已收录';
  const t = document.getElementById('pStats'); t.innerHTML='';
  (b.stats||[]).forEach(kv=>{
    const tr=document.createElement('tr');
    const k=document.createElement('td'); k.textContent=kv[0];
    const v=document.createElement('td'); v.textContent=kv[1];
    tr.appendChild(k); tr.appendChild(v); t.appendChild(tr);
  });
  const ul=document.getElementById('pFacts'); ul.innerHTML='';
  (b.facts||[]).forEach(f=>{ const li=document.createElement('li'); li.textContent=f; ul.appendChild(li); });
  document.getElementById('pNote').textContent = '💡 知识来源：国际天文学联合会（IAU）、NASA 等公开权威数据；数值为标准公认值，卫星数等动态数据已标注统计口径。';
  panel.classList.add('open');
  guide.classList.remove('open');
}
function closePanel(){ panel.classList.remove('open'); }

/* ============ 手册 ============ */
function updateGuide(){
  document.getElementById('progN').textContent = discovered.size;
  document.getElementById('progT').textContent = TOTAL;
  document.getElementById('progBar').style.width = (discovered.size/TOTAL*100) + '%';
  const list = document.getElementById('guideList'); list.innerHTML='';
  SCENES.forEach(sc=>{
    const cat = document.createElement('div'); cat.className='cat'; cat.textContent = sc.step + ' ' + sc.name;
    list.appendChild(cat);
    sc.bodies.forEach(b=>{
      // 跳过重复出现的银河系（只展示一次）
      if(sc.id==='localgroup' && b.id==='milkyway') return;
      const found = discovered.has(b.id);
      const d = document.createElement('div');
      d.className = 'itm ' + (found?'found':'locked');
      const ic = document.createElement('span'); ic.className='ic'; ic.style.background = found?b.color:'';
      const nm = document.createElement('span'); nm.className='nm';
      nm.textContent = found ? (b.name + ' · ' + b.en) : '？？？';
      d.appendChild(ic); d.appendChild(nm);
      if(found){
        d.addEventListener('click', ()=>{ guide.classList.remove('open'); goToScene(ORDER.indexOf(sc.id)); openPanel(b); selectBody(b); });
      }
      list.appendChild(d);
    });
  });
}

/* ============ 底部导航 ============ */
function updateNav(){
  const nav = document.getElementById('botnav'); nav.innerHTML='';
  SCENES.forEach((sc,i)=>{
    const b = document.createElement('button');
    b.className = i===sceneIdx?'on':'';
    b.innerHTML = sc.name + `<span class="step">${sc.step} · ${sc.en}</span>`;
    b.addEventListener('click',()=>goToScene(i));
    nav.appendChild(b);
  });
}

/* ============ 分享 / 存档 ============ */
function serialize(){
  const st = {v:1, d:[...discovered], s:sceneIdx};
  try{ return btoa(JSON.stringify(st)); }catch(e){ return ''; }
}
function deserialize(code){
  try{
    let c = code.trim().replace(/-/g,'+').replace(/_/g,'/');
    while(c.length%4) c+='=';
    const st = JSON.parse(atob(c));
    if(!st || !Array.isArray(st.d)) return null;
    return st;
  }catch(e){ return null; }
}
function saveProgress(){
  try{
    const c = serialize();
    if(history.replaceState) history.replaceState(null,'','#'+c);
  }catch(e){}
}
function loadFromHash(){
  if(location.hash && location.hash.length>1){
    const st = deserialize(location.hash.slice(1));
    if(st){
      discovered = new Set(st.d);
      if(typeof st.s==='number' && st.s>=0 && st.s<SCENES.length) sceneIdx = st.s;
      return true;
    }
  }
  return false;
}
function shareLinkText(){
  const c = serialize();
  if(location.protocol==='file:'){
    return '（本地文件模式）部署到网页后即可生成可访问链接；当前进度码见下方。';
  }
  return location.origin + location.pathname + '#' + c;
}
function toast(msg){
  const t=document.getElementById('toast'); t.textContent=msg; t.classList.add('show');
  clearTimeout(t._tm); t._tm=setTimeout(()=>t.classList.remove('show'),2200);
}

/* ============ 坐标转换 ============ */
function worldToScreen(wx, wy){
  return [ (wx - 0.5 - camX) * zoom * W + W/2,
           (wy - 0.5 - camY) * zoom * H + H/2 ];
}
function screenToWorld(sx, sy){
  return [ (sx - W/2)/(zoom*W) + 0.5 + camX,
           (sy - H/2)/(zoom*H) + 0.5 + camY ];
}

/* ============ 渲染 ============ */
function drawBackground(){
  ctx.fillStyle = '#04070f';
  ctx.fillRect(0,0,W,H);
  // 深空渐变
  let g = ctx.createRadialGradient(W/2,H/2,0,W/2,H/2,Math.max(W,H)*0.75);
  g.addColorStop(0,'#0a1224'); g.addColorStop(1,'#04070f');
  ctx.fillStyle=g; ctx.fillRect(0,0,W,H);
  // 星星（视差）
  const t = performance.now()/1000;
  stars.forEach(s=>{
    const sx = ((s.x - 0.5 - camX*0.25) * W + W/2 + W)%W;
    const sy = ((s.y - 0.5 - camY*0.25) * H + H/2 + H)%H;
    const tw = 0.55 + 0.45*Math.sin(t*1.5 + s.tw);
    ctx.globalAlpha = s.a * tw;
    ctx.fillStyle = '#cdd9ff';
    ctx.beginPath(); ctx.arc(sx,sy,s.r,0,Math.PI*2); ctx.fill();
  });
  ctx.globalAlpha = 1;
}

function drawOrbits(){
  const sc = currentScene();
  if(sc.id==='solar'){
    ctx.strokeStyle = 'rgba(90,169,255,.18)';
    ctx.lineWidth = 1;
    const radii = [0.42-0.5,0.34-0.5,0.25-0.5,0.16-0.5,0.86-0.5,0.14-0.5,0.78-0.5,0.06-0.5].map(v=>Math.abs(v)); // 行星轨道近似
    [0.08,0.115,0.155,0.20,0.255,0.345,0.465,0.585].forEach(r=>{
      const [cx,cy]=worldToScreen(0.5,0.5);
      ctx.beginPath(); ctx.arc(cx,cy,r*zoom*W,0,Math.PI*2); ctx.stroke();
    });
    // 柯伊伯带与奥尔特云虚线
    ctx.setLineDash([6,8]);
    ctx.strokeStyle='rgba(111,125,153,.3)';
    [0.72,0.88].forEach(r=>{
      const [cx,cy]=worldToScreen(0.5,0.5);
      ctx.beginPath(); ctx.arc(cx,cy,r*zoom*W,0,Math.PI*2); ctx.stroke();
    });
    ctx.setLineDash([]);
  }
}

function drawGalaxyBackdrop(){
  const sc = currentScene();
  const [cx,cy] = worldToScreen(0.5,0.5);
  if(sc.id==='galaxy'){
    // 银盘椭圆
    ctx.save();
    ctx.translate(cx,cy); ctx.rotate(-0.35);
    let g = ctx.createRadialGradient(0,0,0,0,0,0.42*zoom*W);
    g.addColorStop(0,'rgba(255,230,180,.5)');
    g.addColorStop(.25,'rgba(170,199,255,.22)');
    g.addColorStop(1,'rgba(120,160,240,0)');
    ctx.fillStyle=g;
    ctx.beginPath(); ctx.ellipse(0,0,0.46*zoom*W,0.20*zoom*W,0,0,Math.PI*2); ctx.fill();
    // 旋臂示意
    ctx.strokeStyle='rgba(170,199,255,.28)'; ctx.lineWidth=2;
    for(let arm=0; arm<2; arm++){
      ctx.beginPath();
      for(let th=-0.6; th<4.2; th+=0.08){
        const r = (0.04 + th*0.075) * zoom * W * 0.9;
        const a = th + arm*Math.PI;
        const px = Math.cos(a)*r, py = Math.sin(a)*r*0.45;
        if(th===-0.6) ctx.moveTo(px,py); else ctx.lineTo(px,py);
      }
      ctx.stroke();
    }
    ctx.restore();
  } else if(sc.id==='localgroup'){
    // 本星系群淡背景
    let g = ctx.createRadialGradient(cx,cy,0,cx,cy,0.5*zoom*W);
    g.addColorStop(0,'rgba(126,166,224,.12)'); g.addColorStop(1,'rgba(126,166,224,0)');
    ctx.fillStyle=g; ctx.fillRect(0,0,W,H);
  } else if(sc.id==='universe'){
    // 可观测宇宙大圆
    ctx.strokeStyle='rgba(143,184,255,.25)'; ctx.lineWidth=1.5;
    ctx.beginPath(); ctx.arc(cx,cy,0.46*zoom*W,0,Math.PI*2); ctx.stroke();
    ctx.strokeStyle='rgba(255,217,160,.18)';
    ctx.beginPath(); ctx.arc(cx,cy,0.485*zoom*W,0,Math.PI*2); ctx.stroke();
  }
}

function drawBodies(){
  const sc = currentScene();
  const bodies = sc.bodies;
  const mx = mouse.x, my = mouse.y;
  bodies.forEach(b=>{
    if(sc.id==='localgroup' && b.id==='milkyway' && b._dup) {}
    const [sx,sy] = worldToScreen(b.x,b.y);
    const rr = b.r * zoom;
    // 光晕
    const glow = ctx.createRadialGradient(sx,sy,rr*0.2,sx,sy,rr*2.6);
    glow.addColorStop(0,b.color+'55'); glow.addColorStop(1,b.color+'00');
    ctx.fillStyle=glow;
    ctx.beginPath(); ctx.arc(sx,sy,rr*2.6,0,Math.PI*2); ctx.fill();
    // 主体
    const grd = ctx.createRadialGradient(sx-rr*.3,sy-rr*.3,rr*.1,sx,sy,rr);
    grd.addColorStop(0,'#ffffff'); grd.addColorStop(.35,b.color); grd.addColorStop(1, shade(b.color));
    ctx.fillStyle=grd;
    ctx.beginPath(); ctx.arc(sx,sy,rr,0,Math.PI*2); ctx.fill();
    // 选中高亮
    if(b.id===selected){
      ctx.strokeStyle='#f0c46a'; ctx.lineWidth=2;
      ctx.beginPath(); ctx.arc(sx,sy,rr+5,0,Math.PI*2); ctx.stroke();
    }
    // 悬停
    const hit = hitTest(b, mx, my);
    if(hit){
      ctx.strokeStyle='rgba(255,255,255,.5)'; ctx.lineWidth=1;
      ctx.beginPath(); ctx.arc(sx,sy,rr+3,0,Math.PI*2); ctx.stroke();
      cv.style.cursor='pointer';
    }
    // 标签
    const showLabel = zoom > 0.9 || b.r > 12;
    if(showLabel){
      ctx.font = (b.r>=24?13:b.r>=14?12:11) + 'px "PingFang SC","Microsoft YaHei",sans-serif';
      ctx.textAlign='center';
      const ly = sy + rr + 15;
      ctx.fillStyle='rgba(0,0,0,.55)';
      const tw = ctx.measureText(b.name).width;
      ctx.fillRect(sx-tw/2-5, ly-12, tw+10, 16);
      ctx.fillStyle = hit?'#ffdf9e':'#dfe8f5';
      ctx.fillText(b.name, sx, ly);
    }
  });
}

function shade(hex){
  // 简单变暗
  const n=parseInt(hex.slice(1),16);
  let r=(n>>16)&255, g=(n>>8)&255, b=n&255;
  r=Math.floor(r*.55); g=Math.floor(g*.55); b=Math.floor(b*.55);
  return `rgb(${r},${g},${b})`;
}

function hitTest(b, mx, my){
  if(mx==null||my==null) return false;
  const [sx,sy]=worldToScreen(b.x,b.y);
  const dx=mx-sx, dy=my-sy;
  return Math.sqrt(dx*dx+dy*dy) <= b.r*zoom + 10;
}

function drawSceneLabel(){
  const s=currentScene();
  ctx.textAlign='center';
  ctx.fillStyle='rgba(223,232,245,.85)';
  ctx.font='600 15px "PingFang SC","Microsoft YaHei",sans-serif';
  ctx.fillText('✦ '+s.step+' · '+s.name+'　('+s.en+')', W/2, 78);
  ctx.font='12px "PingFang SC","Microsoft YaHei",sans-serif';
  ctx.fillStyle='rgba(143,163,196,.75)';
  ctx.fillText(s.hint, W/2, 98);
}

function drawFade(){
  if(fading>0.02){
    ctx.fillStyle = 'rgba(240,196,106,'+(fading*.9)+')';
    ctx.font='600 22px "PingFang SC","Microsoft YaHei",sans-serif';
    ctx.textAlign='center';
    ctx.fillText(fadeMsg, W/2, H/2);
    fading -= 0.02;
  }
}

function render(){
  ctx.clearRect(0,0,W,H);
  drawBackground();
  drawGalaxyBackdrop();
  drawOrbits();
  drawBodies();
  drawSceneLabel();
  drawFade();
}

/* ============ 事件 ============ */
const mouse = {x:null,y:null,down:false,sx:0,sy:0,scx:0,scy:0, moved:false};
const touches = {dist:0, zoom0:0};

function resize(){
  DPR = window.devicePixelRatio || 1;
  W = window.innerWidth; H = window.innerHeight;
  cv.width = W*DPR; cv.height = H*DPR;
  cv.style.width = W+'px'; cv.style.height=H+'px';
  ctx.setTransform(DPR,0,0,DPR,0,0);
}
window.addEventListener('resize', resize);

cv.addEventListener('mousedown', e=>{
  mouse.down=true; mouse.sx=e.clientX; mouse.sy=e.clientY; mouse.moved=false;
  mouse.scx=camX; mouse.scy=camY;
  cv.classList.add('grabbing');
});
window.addEventListener('mousemove', e=>{
  const r=cv.getBoundingClientRect();
  mouse.x=e.clientX-r.left; mouse.y=e.clientY-r.top;
  if(mouse.down){
    const dx=e.clientX-mouse.sx, dy=e.clientY-mouse.sy;
    if(Math.abs(dx)+Math.abs(dy)>3) mouse.moved=true;
    camX = mouse.scx - dx/(zoom*W);
    camY = mouse.scy - dy/(zoom*H);
  }
});
window.addEventListener('mouseup', e=>{
  const wasDown=mouse.down;
  mouse.down=false; cv.classList.remove('grabbing');
  if(wasDown && !mouse.moved){
    const sc=currentScene();
    for(let i=sc.bodies.length-1;i>=0;i--){
      if(hitTest(sc.bodies[i], mouse.x, mouse.y)){ selectBody(sc.bodies[i]); return; }
    }
    // 点击空白关闭面板
    closePanel();
  }
});

cv.addEventListener('wheel', e=>{
  e.preventDefault();
  const sc=currentScene();
  if(e.deltaY<0){
    if(zoom>=2.6){ goToScene(sceneIdx-1,true); return; }
    zoom=Math.min(2.6, zoom*1.16);
  } else {
    if(zoom<=0.75){ goToScene(sceneIdx+1,true); return; }
    zoom=Math.max(0.75, zoom/1.16);
  }
},{passive:false});

/* 触摸 */
cv.addEventListener('touchstart', e=>{
  e.preventDefault();
  if(e.touches.length===1){
    const t=e.touches[0];
    mouse.down=true; mouse.sx=t.clientX; mouse.sy=t.clientY; mouse.moved=false;
    mouse.scx=camX; mouse.scy=camY;
    mouse.x=t.clientX; mouse.y=t.clientY;
  } else if(e.touches.length===2){
    const a=e.touches[0], b=e.touches[1];
    touches.dist=Math.hypot(a.clientX-b.clientX, a.clientY-b.clientY);
    touches.zoom0=zoom;
    mouse.down=false;
  }
},{passive:false});
cv.addEventListener('touchmove', e=>{
  e.preventDefault();
  if(e.touches.length===1){
    const t=e.touches[0];
    mouse.x=t.clientX; mouse.y=t.clientY;
    if(mouse.down){
      const dx=t.clientX-mouse.sx, dy=t.clientY-mouse.sy;
      if(Math.abs(dx)+Math.abs(dy)>3) mouse.moved=true;
      camX=mouse.scx-dx/(zoom*W);
      camY=mouse.scy-dy/(zoom*H);
    }
  } else if(e.touches.length===2){
    const a=e.touches[0], b=e.touches[1];
    const d=Math.hypot(a.clientX-b.clientX, a.clientY-b.clientY);
    const nz=Math.min(2.6, Math.max(0.75, touches.zoom0*(d/touches.dist)));
    zoom=nz;
  }
},{passive:false});
cv.addEventListener('touchend', e=>{
  if(e.touches.length===0){
    if(mouse.down && !mouse.moved){
      const sc=currentScene();
      for(let i=sc.bodies.length-1;i>=0;i--){
        if(hitTest(sc.bodies[i], mouse.x, mouse.y)){ selectBody(sc.bodies[i]); mouse.down=false; return; }
      }
    }
    mouse.down=false;
  }
});

/* 按钮 */
document.getElementById('btnGuide').addEventListener('click', ()=>{
  panel.classList.remove('open');
  guide.classList.toggle('open');
});
document.getElementById('btnShare').addEventListener('click', ()=>{
  document.getElementById('shareLink').value = shareLinkText();
  document.getElementById('shareCode').value = serialize();
  document.getElementById('modal').classList.add('show');
});
document.querySelectorAll('[data-close="panel"]').forEach(el=>el.addEventListener('click', closePanel));
document.querySelectorAll('[data-close="guide"]').forEach(el=>el.addEventListener('click', ()=>guide.classList.remove('open')));
document.getElementById('modal').addEventListener('click', e=>{ if(e.target.id==='modal') e.target.classList.remove('show'); });

document.getElementById('copyLink').addEventListener('click', async ()=>{
  const v=document.getElementById('shareLink').value;
  if(v.startsWith('（本地')){ toast('请先把文件部署到网页平台，再复制链接'); return; }
  try{ await navigator.clipboard.writeText(v); toast('✅ 链接已复制，发给朋友吧！'); }
  catch(e){ document.getElementById('shareLink').select(); document.execCommand('copy'); toast('✅ 链接已复制'); }
});
document.getElementById('copyCode').addEventListener('click', async ()=>{
  const v=document.getElementById('shareCode').value;
  try{ await navigator.clipboard.writeText(v); toast('✅ 进度码已复制'); }
  catch(e){ document.getElementById('shareCode').select(); document.execCommand('copy'); toast('✅ 进度码已复制'); }
});

/* 导入进度码（右键/粘贴场景）：分享框内长按或全选后由好友粘贴 */
document.getElementById('shareCode').addEventListener('input', ()=>{
  const st = deserialize(document.getElementById('shareCode').value);
  if(st){
    discovered=new Set(st.d);
    if(typeof st.s==='number') sceneIdx=st.s;
    zoom=1;camX=0;camY=0; buildStars(); updateGuide(); updateNav(); closePanel();
    toast('📥 已导入朋友的探索进度！');
  }
});

/* 键盘 */
window.addEventListener('keydown', e=>{
  if(e.key==='Escape'){ closePanel(); guide.classList.remove('open'); document.getElementById('modal').classList.remove('show'); }
  if(e.key==='ArrowLeft'||e.key==='ArrowRight'){
    goToScene(sceneIdx + (e.key==='ArrowLeft'?-1:1));
  }
});

/* 提示自动消失 */
setTimeout(()=>document.getElementById('hint').classList.add('fade'), 8000);

/* ============ 启动 ============ */
function init(){
  resize();
  buildStars();
  const restored = loadFromHash();
  if(!restored){
    // 新玩家：标记太阳为已发现，引导上手
    discovered.add('sun'); selected='sun';
  }
  updateGuide();
  updateNav();
  showSceneToast();
  // 打开太阳的知识卡作为欢迎
  const sun = bodyByIdInScene('sun', SCENES[0]);
  if(sun && !restored) openPanel(sun);
  function loop(){
    render();
    requestAnimationFrame(loop);
  }
  loop();
}
init();
</script>
</body>
</html>
