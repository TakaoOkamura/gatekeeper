# gatekeeper
<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0">
<title>THE GATEKEEPER | 回収率の番人</title>
<link rel="icon" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><text y='.9em' font-size='90'>&#127943;</text></svg>">
<script crossorigin src="https://unpkg.com/react@18/umd/react.production.min.js"></script>
<script crossorigin src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js"></script>
<script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
<style>
  html, body { margin: 0; padding: 0; background: #e9e4d6; }
  #root { min-height: 100vh; }
  * { -webkit-tap-highlight-color: transparent; }
</style>
</head>
<body>
<div id="root"></div>
<script type="text/babel" data-presets="react">
const { useState, useEffect, useMemo } = React;

/*
  最強競馬予想アプリ「回収率の番人」 v3 — 5層因子エンジン
  ============================================================
  v3変更点（自分専用ツールとして）:
   ・回収率タブ・資金タブを撤去 → 「予想」のみの単一画面に簡素化
   ・買い目を3スタイルに再編: 堅実 / 中庸 / 夢
       堅実 = 複勝・ワイドで土台（的中率重視）
       中庸 = 馬連・3連複で的中と配当のバランス
       夢   = 3連単マルチで高配当を少点数で（12点上限・配当倍率表示）
   ・買い目の投資額はその場指定（プリセット＋自由入力）
   ・「あなた好み(岡村スタイル)」は撤去

  ── 因子の5層構造（v2から継承） ──────────────────
   L1 絶対能力 / L2 条件適性 / L3 展開 / L4 状態 / L5 市場
*/

const C = {
  ink: "#13140f", paper: "#e9e4d6", sub: "#6f6a5a", line: "#cbc4b0",
  turf: "#2f5d3f", turfLite: "#4a8a5e", gold: "#b8893a", red: "#a8392b",
  dirt: "#8a6a3f", card: "#f3efe3", sky: "#3a6b8a",
};

/* ─── 共通ヘルパー ─── */
const clamp = (v, lo, hi) => Math.max(lo, Math.min(hi, v));
const norm = (v) => (clamp(v, 1, 5) - 3) / 2; // 1..5 → -1..1

/* ─── 距離区分ごとの層別重み（合計1.0） ─── */
const WEIGHT_PRESETS = {
  sprint:  { label: "短距離 ~1400m", L1: 0.30, L2: 0.18, L3: 0.28, L4: 0.14, L5: 0.10 },
  mile:    { label: "マイル/中距離 1600-2200m", L1: 0.28, L2: 0.22, L3: 0.22, L4: 0.18, L5: 0.10 },
  stayer:  { label: "長距離 2400m~", L1: 0.22, L2: 0.25, L3: 0.18, L4: 0.25, L5: 0.10 },
  offgoing:{ label: "道悪（重/不良）", L1: 0.20, L2: 0.30, L3: 0.18, L4: 0.22, L5: 0.10 },
};
const presetFor = (dist, going) => {
  if (going === "重" || going === "不良") return "offgoing";
  const d = +dist || 1600;
  if (d <= 1400) return "sprint";
  if (d >= 2400) return "stayer";
  return "mile";
};

/* ─── 入力する馬の因子 ─── */
const BLANK_HORSE = () => ({
  num: 0, name: "", age: 4, sex: "牡", draw: 0,
  speedIndex: 0, rivalLevel: 3, margin: 3, classFit: 3,
  distFit: 3, courseFit: 3, goingFit: 3,
  style: "先行", position: 3, gateSense: 3,
  jockey: "", jockeyCourse: 3, jockeyChange: "継続",
  training: 3, weight: 0, weightDiff: 0, spacing: 3,
  odds: 0, scratch: false,
  past: [], weeksSinceLast: null, derived: false,
  sireLine: "", bmsLine: "", carriedWeight: 0,
  closingFit: 3, distExp: "あり",
});

/* ─────────────────────────────────────────────
   生データ(近4走)→全因子を機械的に算出
   ───────────────────────────────────────────── */
const KLASS_SCORE = { "G1": 5, "G2": 4.5, "G3": 4, "L": 3.5, "OP": 3, "3勝": 2.5, "2勝": 2, "1勝": 1.5, "未勝利": 1, "新馬": 1 };
const KLASS_SCORE2 = { "G1": 5, "G2": 4.3, "G3": 3.7, "L": 3.2, "OP": 2.8, "3勝": 2.3, "2勝": 1.8, "1勝": 1.3, "未勝利": 0.8, "新馬": 0.8 };
const RECENCY = [0.4, 0.3, 0.2, 0.1];
const wavg = (vals) => {
  let s = 0, w = 0;
  vals.forEach((v, i) => { if (v != null && !isNaN(v) && i < RECENCY.length) { s += v * RECENCY[i]; w += RECENCY[i]; } });
  return w ? s / w : null;
};
const bestRankScore = (rows) => {
  if (!rows.length) return 3;
  const best = Math.min(...rows.map((r) => r.rank || 99));
  if (best === 1) return 5; if (best <= 3) return 4; if (best <= 5) return 3; return 2;
};
function raceLevelPerf(past, todayDist) {
  if (!past.length) return 0;
  const perfs = past.map((r) => {
    const k = KLASS_SCORE2[r.klass] ?? 2;
    // 着順ボーナス: 1着で+、最下位で−
    let posBonus = r.field > 1 ? (1 - 2 * (r.rank - 1) / (r.field - 1)) : 0;
    // ── 条件度外視: 今回と大きく違う条件での凡走は、着順マイナスを減衰 ──
    //   距離乖離±400m以上での負けは「条件が合わなかっただけ」の可能性が高く、
    //   能力評価に響かせすぎない。好走(posBonus>0)はそのまま素直に評価する。
    //   クラス乖離分の度外視は ceilingAdjusted と役割が被るため、ここでは距離のみ扱う。
    if (todayDist && r.dist > 0 && posBonus < 0) {
      const gap = Math.abs(r.dist - todayDist);
      if (gap >= 600) posBonus *= 0.4;      // 大幅な距離違い→マイナスを6割カット
      else if (gap >= 400) posBonus *= 0.65; // 距離乖離→マイナスを35%カット
    }
    return k + posBonus * (k / 2);
  });
  const avg = wavg(perfs);
  if (avg == null) return 0;
  return clamp((avg - 2.5) / 2.5, -1, 1);
}
const KLASS_CEIL = { "G1": 5, "GI": 5, "G2": 4.3, "GII": 4.3, "G3": 3.7, "GIII": 3.7, "L": 3, "OP": 2.6, "3勝": 2, "2勝": 1.5, "1勝": 1, "未勝利": 0.5, "新馬": 0.5 };
function ceilingRaw(past) {
  const sc = past.map((r) => KLASS_CEIL[r.klass]).filter((v) => v != null).sort((a, b) => b - a);
  if (!sc.length) return null;
  return sc[0] * 0.6 + (sc[1] ?? sc[0]) * 0.4;
}
// 掲示板実績で調整した天井: 「格上クラスを経験したが一度も掲示板(5着内)に載れていない」馬は、
//   そのクラスを"地力の証明"とは見なせない。上位クラスの最高着が二桁続きなら天井を割り引く。
//   逆に格上で掲示板内なら天井をそのまま信頼。条件戦上がりの過大評価と、
//   「格上で負け続けた馬」の過大評価の両方を抑える。
function ceilingAdjusted(past) {
  const raw = ceilingRaw(past);
  if (raw == null) return null;
  const valid = past.filter((r) => r.klass && KLASS_CEIL[r.klass] != null && r.rank > 0);
  if (!valid.length) return raw;
  // 最高クラス帯(天井に寄与した上位クラス)での最高着を見る
  const topKlass = Math.max(...valid.map((r) => KLASS_CEIL[r.klass]));
  const inTopKlass = valid.filter((r) => KLASS_CEIL[r.klass] >= topKlass - 0.3);
  const bestInTop = Math.min(...inTopKlass.map((r) => r.rank));
  let mult = 1.0;
  if (topKlass >= 3.7) { // G3以上の格上経験について判定
    if (bestInTop <= 3) mult = 1.0;        // 掲示板上位=信頼
    else if (bestInTop <= 5) mult = 0.95;  // 掲示板内=ほぼ信頼
    else if (bestInTop <= 9) mult = 0.82;  // 二桁手前=やや割引
    else mult = 0.68;                       // 二桁負け続け=大きく割引
  }
  return raw * mult;
}
const ceilingNorm = (past) => { const c = ceilingAdjusted(past); return c == null ? 0 : clamp((c - 2.5) / 2.5, -1, 1); };
const multiplyScore = (c, p) => { const cn = (c + 1) / 2, pn = (p + 1) / 2; return cn * pn * 2 - 1; };

function risingHorse(horse, todayRank, isMixed) {
  const past = (horse.past || []).filter((r) => r && r.klass);
  if (!past.length) return { boost: 0, reasons: [] };
  const reasons = [];
  let boost = 0;
  const prev = past[0];
  const prevRank = KLASS_CEIL[prev.klass];
  if (prevRank != null && todayRank != null && prevRank < todayRank - 0.3) {
    if (prev.rank === 1) { boost += 0.18; reasons.push("昇級初戦・前走勝ち"); }
    else if (prev.rank === 2) { boost += 0.10; reasons.push("昇級初戦・前走2着"); }
  }
  const recent = past.slice(0, 3).map((r) => r.rank).filter((v) => v > 0);
  if (recent.length >= 2 && recent[0] === 1 && recent[1] === 1) { boost += 0.14; reasons.push("連勝中"); }
  else if (recent.filter((r) => r === 1).length >= 2) { boost += 0.07; reasons.push("直近複数勝"); }
  const maxRank = Math.max(...past.map((r) => KLASS_CEIL[r.klass] ?? 0));
  if (todayRank != null && maxRank >= todayRank + 0.6) {
    const goodInUpper = past.some((r) => (KLASS_CEIL[r.klass] ?? 0) >= todayRank + 0.6 && r.rank > 0 && r.rank <= 5);
    if (goodInUpper) { boost += 0.12; reasons.push("格上で掲示板経験"); }
    else { boost += 0.05; reasons.push("格上経験あり"); }
  }
  if (horse.age === 3) { boost += 0.08; reasons.push("3歳・斤量の恩恵"); }
  // ── 牝馬の対牡馬斤量差の恩恵 ──
  //   牝馬が55kg以下で牡馬混合戦(重賞/OP等)に出る場合、2kg前後の斤量差で恵まれる。
  //   牝馬限定戦(全馬同斤量)では発動させない=isMixed のときだけ。
  //   carriedEdge(レース内相対斤量)とは別軸の「性別由来の構造的恩恵」として小さく加点。
  if (isMixed && horse.sex === "牝" && horse.carriedWeight > 0 && horse.carriedWeight <= 55) {
    const fillyBoost = horse.carriedWeight <= 53 ? 0.08 : 0.05;
    boost += fillyBoost; reasons.push("牝馬・対牡馬斤量差の恩恵");
  }
  boost = Math.min(boost, 0.36);
  return { boost, reasons };
}

const BLOOD_LINE = {
  "ディープ系":         { distShort: 3, distMid: 5, distLong: 5, turf: 5, dirt: 2, soft: 3 },
  "サンデー系":         { distShort: 4, distMid: 5, distLong: 4, turf: 5, dirt: 3, soft: 3 },
  "キンカメ系":         { distShort: 4, distMid: 4, distLong: 4, turf: 4, dirt: 4, soft: 4 },
  "ノーザンダンサー系": { distShort: 4, distMid: 4, distLong: 3, turf: 4, dirt: 3, soft: 4 },
  "ロベルト系":         { distShort: 3, distMid: 4, distLong: 5, turf: 4, dirt: 4, soft: 5 },
  "ミスプロ系":         { distShort: 5, distMid: 4, distLong: 3, turf: 4, dirt: 5, soft: 4 },
  "ストームキャット系": { distShort: 5, distMid: 4, distLong: 2, turf: 4, dirt: 5, soft: 4 },
  "ヘイルトゥリーズン系":{ distShort: 4, distMid: 4, distLong: 4, turf: 4, dirt: 4, soft: 4 },
  "その他":             { distShort: 3, distMid: 3, distLong: 3, turf: 3, dirt: 3, soft: 3 },
};
function bloodFitOf(horse, today) {
  const sireLine = BLOOD_LINE[horse.sireLine] || null;
  const bmsLine = BLOOD_LINE[horse.bmsLine] || null;
  if (!sireLine && !bmsLine) return 3;
  const distKey = today.dist <= 1400 ? "distShort" : today.dist <= 2200 ? "distMid" : "distLong";
  const surfKey = today.surface === "ダート" ? "dirt" : "turf";
  const goingBad = today.going === "重" || today.going === "不良";
  const evalLine = (L) => {
    if (!L) return 3;
    let v = (L[distKey] + L[surfKey]) / 2;
    if (goingBad) v = (v + L.soft) / 2;
    return v;
  };
  const sv = evalLine(sireLine), bv = evalLine(bmsLine);
  const combined = sireLine && bmsLine ? sv * 0.7 + bv * 0.3 : (sireLine ? sv : bv);
  return clampInt(Math.round(combined));
}
function deriveFactors(horse, today) {
  const past = (horse.past || []).filter((r) => r && r.rank > 0);
  const rates = past.map((r) => (r.corner4 > 0 && r.field > 0) ? r.corner4 / r.field : null);
  const avgRate = wavg(rates);
  let position = 3;
  if (avgRate != null) position = avgRate <= 0.12 ? 5 : avgRate <= 0.30 ? 4 : avgRate <= 0.55 ? 3 : avgRate <= 0.80 ? 2 : 1;
  const style = { 5: "逃げ", 4: "先行", 3: "好位差し", 2: "差し", 1: "追込" }[position] || "好位差し";
  const validRates = rates.filter((r) => r != null);
  let styleConsistency = 0.5;
  if (validRates.length >= 2) {
    const m = validRates.reduce((a, b) => a + b, 0) / validRates.length;
    const sd = Math.sqrt(validRates.reduce((a, b) => a + (b - m) ** 2, 0) / validRates.length);
    styleConsistency = clamp(1 - (sd - 0.05) / 0.25, 0, 1);
  }
  const rivalAvg = wavg(past.map((r) => KLASS_SCORE[r.klass] ?? null));
  const rivalLevel = rivalAvg == null ? 3 : clampInt(Math.round(rivalAvg));
  const marginAvg = wavg(past.map((r) => { const k = r.rank; if (!k) return null; return k === 1 ? 5 : k <= 3 ? 4 : k <= 5 ? 3 : k <= 9 ? 2 : 1; }));
  const margin = marginAvg == null ? 3 : clampInt(Math.round(marginAvg));
  let classFit = 3;
  if (past.length) {
    const rentai = past.filter((r) => r.rank <= 2).length / past.length;
    const keiji = past.filter((r) => r.rank <= 5).length / past.length;
    classFit = clampInt(Math.round(1 + (rentai * 0.6 + keiji * 0.4) * 4));
  }
  const distFit = bestRankScore(past.filter((r) => r.dist > 0 && Math.abs(r.dist - today.dist) <= 200));
  const courseFit = bestRankScore(past.filter((r) => r.course && r.course === today.course));
  const goingFit = today.going === "良" ? 3 : bestRankScore(past.filter((r) => r.going && r.going !== "良"));
  let spacing = 3;
  const w = horse.weeksSinceLast;
  if (w != null) {
    if (w >= 4 && w < 9) spacing = 5;
    else if (w >= 9 && w <= 12) spacing = 4;
    else if (w >= 13 && w <= 18) spacing = 3;
    else if (w >= 19 && w <= 26) spacing = 2;
    else if (w < 4) spacing = 3;
    else spacing = 1;
  }
  let paceFit = 3;
  const paced = past.filter((r) => r.pace && r.rank > 0);
  if (paced.length) {
    const goodPaces = paced.filter((r) => r.rank <= 3).map((r) => r.pace);
    if (goodPaces.length) {
      const nH = goodPaces.filter((p) => p === "H").length;
      const nS = goodPaces.filter((p) => p === "S").length;
      if (position <= 2) paceFit = nH > nS ? 4 : 3;
      else if (position >= 4) paceFit = nS > nH ? 4 : 3;
      else paceFit = 3;
      if (nH >= 1 && nS >= 1) paceFit = Math.min(5, paceFit + 1);
    }
  }
  const turnOf = (c) => {
    if (!c) return null;
    if (/東京|新潟|福島|中京|盛岡/.test(c)) return "左";
    if (/中山|阪神|京都|札幌|函館|小倉|大井|川崎|船橋|浦和|名古屋|園田|佐賀|金沢|高知|門別/.test(c)) return "右";
    return null;
  };
  const todayTurn = turnOf(today.course);
  let turnFit = 3;
  if (todayTurn) {
    const same = past.filter((r) => turnOf(r.course) === todayTurn);
    turnFit = same.length ? bestRankScore(same) : 3;
  }
  let distMoveFit = 3;
  if (past.length >= 1 && today.dist > 0) {
    const prevDist = past[0].dist;
    if (prevDist > 0) {
      const ext = today.dist > prevDist + 100;
      const sht = today.dist < prevDist - 100;
      if (ext || sht) {
        const rel = past.filter((r, i) => {
          const base = past[i + 1] ? past[i + 1].dist : null;
          if (!base || !r.dist) return false;
          return ext ? r.dist > base + 100 : r.dist < base - 100;
        });
        distMoveFit = rel.length ? bestRankScore(rel) : 3;
      }
    }
  }

  // ── 追加因子⑤: 上がり3F(末脚)評価 ──
  // 各走の上がり3Fを「同レース内で相対的に速かったか」で評価。
  // 出馬表には自馬の上がりしか無いため、レース内比較はできない。代わりに
  // 「絶対値として優秀な上がりを使えているか」を芝/ダート・距離帯の標準値からの差で見る。
  // 速い上がりを反復して使える馬は、渋った馬場や上がり勝負で台頭する。
  let closingFit = 3;
  const l3vals = past.map((r) => r.last3f).filter((v) => v >= 30 && v <= 45); // 妥当範囲
  if (l3vals.length) {
    // 良馬場の標準: 芝で概ね34.5前後、ダートで37前後を基準に。距離が延びるほど上がりは速くなりにくい。
    const isDirtToday = today.surface === "ダート";
    const base3f = isDirtToday ? 37.0 : 34.8;
    // 直近重み付きの平均上がり
    const avg3f = wavg(past.map((r) => (r.last3f >= 30 && r.last3f <= 45) ? r.last3f : null));
    if (avg3f != null) {
      const diff = base3f - avg3f; // 正=基準より速い=優秀な末脚
      closingFit = diff >= 1.0 ? 5 : diff >= 0.4 ? 4 : diff >= -0.4 ? 3 : diff >= -1.0 ? 2 : 1;
    }
  }

  // ── 追加因子⑥: 今回距離の実績有無(短縮/延長の初体験を見抜く) ──
  // distFitは「±200mの近走最高着」だが、今回距離そのものの経験が薄い馬を明示。
  // 経験あり=信頼、初体験(特に大幅な短縮/延長)=未知数として後段で軽く減じる材料に。
  let distExp = "あり"; // あり / 浅い / 初
  if (today.dist > 0 && past.length) {
    const sameRange = past.filter((r) => r.dist > 0 && Math.abs(r.dist - today.dist) <= 100);
    const nearRange = past.filter((r) => r.dist > 0 && Math.abs(r.dist - today.dist) <= 300);
    if (sameRange.length >= 1) distExp = "あり";
    else if (nearRange.length >= 1) distExp = "浅い";
    else distExp = "初";
  }

  let conf = 0, confMax = 0;
  confMax += 4; conf += Math.min(4, past.length);
  confMax += 1; conf += (past.filter((r) => r.corner4 > 0).length >= 2) ? 1 : 0;
  confMax += 1; conf += (past.filter((r) => r.pace).length >= 1) ? 1 : 0;
  confMax += 1; conf += (past.filter((r) => r.last3f >= 30 && r.last3f <= 45).length >= 2) ? 1 : 0;
  confMax += 1; conf += (past.some((r) => r.dist > 0 && Math.abs(r.dist - today.dist) <= 200)) ? 1 : 0;
  confMax += 1; conf += (past.some((r) => r.course === today.course)) ? 1 : 0;
  const confRate = confMax ? conf / confMax : 0;
  const confidence = confRate >= 0.75 ? "高" : confRate >= 0.5 ? "中" : "低";
  const bloodFit = bloodFitOf(horse, today);
  return {
    position, style, styleConsistency, rivalLevel, margin, classFit, distFit, courseFit, goingFit, spacing,
    paceFit, turnFit, distMoveFit, bloodFit, closingFit, distExp,
    confidence, confRate: Math.round(confRate * 100),
    perf: raceLevelPerf(past, today.dist),
    gateSense: 3, jockeyCourse: 3, training: 3,
  };
}

const STYLES = ["逃げ", "先行", "好位差し", "差し", "追込"];

const COURSE_BIAS = {
  "函館": { drawBias: 0.5, styleBias: { 逃げ: 0.5, 先行: 0.6, 好位差し: 0.2, 差し: -0.2, 追込: -0.5 }, note: "洋芝・小回り・スピード/内枠先行有利" },
  "札幌": { drawBias: 0.2, styleBias: { 逃げ: 0.3, 先行: 0.4, 好位差し: 0.2, 差し: 0.0, 追込: -0.3 }, note: "広い洋芝・スタミナ勝負/枠フラット寄り" },
  "福島": { drawBias: 0.6, styleBias: { 逃げ: 0.4, 先行: 0.5, 好位差し: 0.3, 差し: 0.0, 追込: -0.4 }, note: "小回り・起伏・内枠&差しがカギ" },
  "新潟": { drawBias: 0.0, styleBias: { 逃げ: -0.2, 先行: 0.0, 好位差し: 0.3, 差し: 0.5, 追込: 0.4 }, note: "直線が長く末脚勝負/枠フラット" },
  "小倉": { drawBias: 0.6, styleBias: { 逃げ: 0.6, 先行: 0.6, 好位差し: 0.1, 差し: -0.3, 追込: -0.6 }, note: "小回り・坂・先行有利/内枠有利" },
  "中京": { drawBias: 0.1, styleBias: { 逃げ: -0.1, 先行: 0.2, 好位差し: 0.3, 差し: 0.4, 追込: 0.2 }, note: "直線長いバランス型/やや差し" },
  "東京": { drawBias: 0.0, styleBias: { 逃げ: -0.2, 先行: 0.1, 好位差し: 0.3, 差し: 0.5, 追込: 0.3 }, note: "直線長く地力&末脚/枠フラット" },
  "中山": { drawBias: 0.5, styleBias: { 逃げ: 0.5, 先行: 0.5, 好位差し: 0.2, 差し: -0.2, 追込: -0.5 }, note: "小回り・坂・先行内枠有利" },
  "阪神": { drawBias: 0.2, styleBias: { 逃げ: 0.1, 先行: 0.3, 好位差し: 0.3, 差し: 0.2, 追込: -0.1 }, note: "内回り/外回りで差。やや先行" },
  "京都": { drawBias: 0.2, styleBias: { 逃げ: 0.2, 先行: 0.3, 好位差し: 0.3, 差し: 0.2, 追込: -0.1 }, note: "平坦・バランス型/やや先行内枠" },
  // ── 地方競馬場(NAR) ──
  //   ほぼ全レースがダート。中央以上に小回り・直線が短く、先行＆内枠が強い。
  //   local:true を立て、ダート時は dirtStyleBias を競馬場固有の値として使う
  //   (中央場のような一律のDIRT_OVERRIDEでは地方のクセが潰れるため)。
  "大井": { local: true, drawBias: 0.4, dirtDrawBias: 0.4,
    dirtStyleBias: { 逃げ: 0.6, 先行: 0.6, 好位差し: 0.2, 差し: 0.0, 追込: -0.4 },
    styleBias: { 逃げ: 0.5, 先行: 0.5, 好位差し: 0.2, 差し: 0.0, 追込: -0.4 },
    note: "南関最大・外回り2000mは直線長め/内回りは前残り・内枠有利" },
  "川崎": { local: true, drawBias: 0.6, dirtDrawBias: 0.6,
    dirtStyleBias: { 逃げ: 0.7, 先行: 0.7, 好位差し: 0.1, 差し: -0.3, 追込: -0.7 },
    styleBias: { 逃げ: 0.6, 先行: 0.6, 好位差し: 0.1, 差し: -0.3, 追込: -0.6 },
    note: "小回り・直線短い・急角度カーブ/逃げ先行＆内枠が非常に強い" },
  "船橋": { local: true, drawBias: 0.5, dirtDrawBias: 0.5,
    dirtStyleBias: { 逃げ: 0.6, 先行: 0.6, 好位差し: 0.2, 差し: -0.2, 追込: -0.6 },
    styleBias: { 逃げ: 0.6, 先行: 0.6, 好位差し: 0.2, 差し: -0.2, 追込: -0.6 },
    note: "小回りスピード型/先行・内枠有利、長距離は差しも" },
  "浦和": { local: true, drawBias: 0.7, dirtDrawBias: 0.7,
    dirtStyleBias: { 逃げ: 0.8, 先行: 0.7, 好位差し: 0.1, 差し: -0.4, 追込: -0.8 },
    styleBias: { 逃げ: 0.8, 先行: 0.7, 好位差し: 0.1, 差し: -0.4, 追込: -0.8 },
    note: "超小回り・直線最短クラス/極端な逃げ先行＆内枠有利" },
  "名古屋": { local: true, drawBias: 0.6, dirtDrawBias: 0.6,
    dirtStyleBias: { 逃げ: 0.7, 先行: 0.6, 好位差し: 0.1, 差し: -0.3, 追込: -0.7 },
    styleBias: { 逃げ: 0.7, 先行: 0.6, 好位差し: 0.1, 差し: -0.3, 追込: -0.7 },
    note: "小回り・先行有利/内枠有利(新名古屋もスピード型)" },
  "園田": { local: true, drawBias: 0.6, dirtDrawBias: 0.6,
    dirtStyleBias: { 逃げ: 0.7, 先行: 0.6, 好位差し: 0.1, 差し: -0.3, 追込: -0.7 },
    styleBias: { 逃げ: 0.7, 先行: 0.6, 好位差し: 0.1, 差し: -0.3, 追込: -0.7 },
    note: "小回り・直線短い/逃げ先行＆内枠が強い" },
  "佐賀": { local: true, drawBias: 0.5, dirtDrawBias: 0.5,
    dirtStyleBias: { 逃げ: 0.7, 先行: 0.6, 好位差し: 0.2, 差し: -0.3, 追込: -0.6 },
    styleBias: { 逃げ: 0.7, 先行: 0.6, 好位差し: 0.2, 差し: -0.3, 追込: -0.6 },
    note: "小回り・砂深め/先行有利・内枠やや有利" },
  "盛岡": { local: true, drawBias: 0.2, dirtDrawBias: 0.2,
    dirtStyleBias: { 逃げ: 0.3, 先行: 0.4, 好位差し: 0.3, 差し: 0.1, 追込: -0.2 },
    styleBias: { 逃げ: 0.3, 先行: 0.4, 好位差し: 0.3, 差し: 0.1, 追込: -0.2 },
    note: "地方では広く直線長め/比較的フラット、差しも届く" },
  "門別": { local: true, drawBias: 0.4, dirtDrawBias: 0.4,
    dirtStyleBias: { 逃げ: 0.5, 先行: 0.6, 好位差し: 0.2, 差し: -0.1, 追込: -0.5 },
    styleBias: { 逃げ: 0.5, 先行: 0.6, 好位差し: 0.2, 差し: -0.1, 追込: -0.5 },
    note: "右回り・先行有利/内枠やや有利" },
  "高知": { local: true, drawBias: 0.5, dirtDrawBias: 0.5,
    dirtStyleBias: { 逃げ: 0.7, 先行: 0.6, 好位差し: 0.1, 差し: -0.3, 追込: -0.7 },
    styleBias: { 逃げ: 0.7, 先行: 0.6, 好位差し: 0.1, 差し: -0.3, 追込: -0.7 },
    note: "小回り・直線短い/逃げ先行＆内枠有利" },
  "金沢": { local: true, drawBias: 0.5, dirtDrawBias: 0.5,
    dirtStyleBias: { 逃げ: 0.7, 先行: 0.6, 好位差し: 0.1, 差し: -0.3, 追込: -0.6 },
    styleBias: { 逃げ: 0.7, 先行: 0.6, 好位差し: 0.1, 差し: -0.3, 追込: -0.6 },
    note: "小回り・先行有利/内枠有利" },
};
const COURSE_BIAS_DIRT_OVERRIDE = { 逃げ: 0.3, 先行: 0.3, 好位差し: 0.0, 差し: -0.1, 追込: -0.3 };
const courseKeyOf = (course) => {
  const s = String(course || "");
  const hit = Object.keys(COURSE_BIAS).find((k) => s.includes(k));
  return hit || null;
};

const PROMPT_FOR_CHAT = `この出馬表スクショを読み取り、次のJSONだけ返して（前置き不要）。評価値は付けず、画像に書いてある事実だけを入れること。各馬の近4走(直近順)も読み取る:
{"meta":{"course":"会場","surface":"芝/ダート","dist":距離m,"field":頭数,"going":"良/稍重/重/不良","isNew":false},
"horses":[{"num":馬番,"name":"馬名","age":年齢,"sex":"牡/牝/セ","draw":枠,"jockey":"騎手","weight":馬体重,"weightDiff":増減,"carriedWeight":今回の負担重量kg,"odds":単勝オッズ,"weeksSinceLast":前走何週前か,
"sireLine":"父の系統","bmsLine":"母父の系統",
"past":[{"rank":着順,"field":頭数,"klass":"G1/G2/G3/L/OP/3勝/2勝/1勝/未勝利","corner4":4角通過順位,"dist":距離m,"course":"会場+芝orダ","going":"良/稍重/重/不良","pace":"H/M/S","last3f":上がり3Fタイム秒}]}]}
pastは直近4走を新しい順に。corner4は4コーナーの通過順位。paceはレースのペース(H=ハイ/M=ミドル/S=スロー、走破時計の前に表記)。last3fは各走の上がり3Fタイム(例「3F 33.1」なら33.1)。
carriedWeightは今回のレースの斤量(負担重量)。性齢欄の下に「54.0kg」等で表記。
sireLine/bmsLineは系統名を次から選ぶ:ディープ系/サンデー系/キンカメ系/ノーザンダンサー系/ロベルト系/ミスプロ系/ストームキャット系/ヘイルトゥリーズン系/その他。父名・母父名から判断。スクショに無ければ既知の血統知識で補ってよい。
読めない数値は0、文字列は空に。`;
const clampInt = (v) => { const n = Math.round(+v); return n >= 1 && n <= 5 ? n : 3; };
function extractJson(txt) {
  const start = txt.indexOf("{");
  if (start < 0) throw new Error("JSONが見つかりませんでした");
  let depth = 0, inStr = false, esc = false, end = -1;
  for (let i = start; i < txt.length; i++) {
    const ch = txt[i];
    if (inStr) { if (esc) esc = false; else if (ch === "\\") esc = true; else if (ch === '"') inStr = false; continue; }
    if (ch === '"') inStr = true;
    else if (ch === "{") depth++;
    else if (ch === "}") { depth--; if (depth === 0) { end = i; break; } }
  }
  if (end < 0) throw new Error("INCOMPLETE");
  return JSON.parse(txt.slice(start, end + 1));
}

/* ════════════════════ 予想エンジン本体 ════════════════════ */
function runEngine(meta, horses) {
  const live = horses.filter((h) => !h.scratch && h.name.trim());
  const n = live.length;
  if (n < 2) return null;

  const presetKey = presetFor(meta.dist, meta.going);
  const W = WEIGHT_PRESETS[presetKey];
  const isDirt = meta.surface === "ダート";

  const counts = { 逃げ: 0, 先行: 0, 好位差し: 0, 差し: 0, 追込: 0 };
  live.forEach((h) => { counts[h.style] = (counts[h.style] || 0) + 1; });
  const frontPressure = counts.逃げ * 2 + counts.先行 * 1 + counts.好位差し * 0.4;
  const paceScore = frontPressure / n;
  let pace, paceLabel;
  if (counts.逃げ === 0) {
    // 逃げ馬不在でも、実際は先行勢の誰かがハナを主張する。先行が複数なら緩み切らない。
    if (counts.先行 >= 2) { pace = "mid"; paceLabel = "ミドル(逃げ不在も先行多数)"; }
    else { pace = "slow"; paceLabel = "スロー濃厚(逃げ不在)"; }
  }
  else if (paceScore >= 1.1) { pace = "high"; paceLabel = "ハイペース濃厚"; }
  else if (paceScore >= 0.7) { pace = "mid"; paceLabel = "ミドルペース"; }
  else { pace = "slow"; paceLabel = "スロー濃厚"; }

  const courseKey = courseKeyOf(meta.course);
  const courseBias = courseKey ? COURSE_BIAS[courseKey] : null;

  const isLocal = !!(courseBias && courseBias.local);
  const styleEdge = (style) => {
    const base = {
      slow: { 逃げ: 1.0, 先行: 0.7, 好位差し: 0.3, 差し: -0.4, 追込: -0.9 },
      mid:  { 逃げ: 0.3, 先行: 0.5, 好位差し: 0.35, 差し: 0.1, 追込: -0.2 },
      high: { 逃げ: -0.8, 先行: -0.2, 好位差し: 0.3, 差し: 0.6, 追込: 0.9 },
    }[pace][style] ?? 0;
    // 地方場(ほぼ全てダート)は dirtStyleBias に地方ダートの傾向を織り込み済みなので、
    //   中央用の汎用ダート補正(dirtAdj)は二重に乗せない。中央場のダートのみ dirtAdj を加える。
    const dirtAdj = (isDirt && !isLocal) ? ({ 逃げ: 0.3, 先行: 0.2, 好位差し: 0.05, 差し: -0.1, 追込: -0.3 }[style] || 0) : 0;
    let courseAdj = 0;
    if (courseBias) {
      if (isDirt) {
        // ダート時: 地方場は競馬場固有の dirtStyleBias、中央場は共通上書き(従来通り)
        courseAdj = (isLocal && courseBias.dirtStyleBias) ? (courseBias.dirtStyleBias[style] || 0) : (COURSE_BIAS_DIRT_OVERRIDE[style] || 0);
      } else {
        courseAdj = courseBias.styleBias[style] || 0;
      }
    }
    return base + dirtAdj + courseAdj;
  };
  const drawEdge = (draw) => {
    if (!draw || !meta.field) return 0;
    const rel = draw / meta.field;
    const inside = 0.5 - rel;
    if (courseBias) {
      // 地方場は dirtDrawBias をそのまま使う(地方は内枠有利を弱めない)。
      //   中央場のダートは従来通り内枠有利を1段弱める(砂被り回避で外も生きる)。
      let db;
      if (isLocal) db = (courseBias.dirtDrawBias != null ? courseBias.dirtDrawBias : courseBias.drawBias);
      else db = courseBias.drawBias - (isDirt ? 0.4 : 0);
      return inside * 2 * db;
    }
    return isDirt ? -inside * 0.6 : inside * 0.6;
  };

  const goingPowerGain = { 良: 0, 稍重: 0.5, 重: 0.9, 不良: 1.0 }[meta.going] ?? 0;
  const weights = live.map((h) => h.weight).filter((w) => w > 0);
  const wMean = weights.length ? weights.reduce((a, b) => a + b, 0) / weights.length : 0;
  const wSd = weights.length ? (Math.sqrt(weights.reduce((a, b) => a + (b - wMean) ** 2, 0) / weights.length) || 1) : 1;

  const carried = live.map((h) => h.carriedWeight).filter((w) => w > 0);
  const cMean = carried.length ? carried.reduce((a, b) => a + b, 0) / carried.length : 0;
  const cSd = carried.length >= 2 ? (Math.sqrt(carried.reduce((a, b) => a + (b - cMean) ** 2, 0) / carried.length) || 1) : 1;
  const cSpread = carried.length >= 2 ? Math.max(...carried) - Math.min(...carried) : 0;

  const ceilVals = live.map((h) => ceilingRaw(h.past || [])).filter((v) => v != null);
  const ceilMean = ceilVals.length ? ceilVals.reduce((a, b) => a + b, 0) / ceilVals.length : 0;
  const classSpread = ceilVals.length >= 2 ? Math.sqrt(ceilVals.reduce((a, b) => a + (b - ceilMean) ** 2, 0) / ceilVals.length) : 0;
  const useCeiling = classSpread >= 0.5;

  // レース全体でペース(H/M/S)データが取れているか。出馬表からは読めないことが多く、
  // 全馬"M"等で埋まっている場合 paceFit は無意味な中立値になる。その場合L4でpaceFitを切り、
  // 展開は「脚質構成からの推定ペース×脚質」に素直に寄せる(誤った中立値で薄めない)。
  const paceDataAvail = live.some((h) => (h.past || []).some((r) => r.pace === "H" || r.pace === "S"));

  const scored = live.map((h) => {
    const hasPast = (h.past && h.past.filter((r) => r && r.rank > 0).length > 0);
    const perf = hasPast ? raceLevelPerf(h.past, +meta.dist || 0) : null;
    const aux5 = (norm(h.rivalLevel) + norm(h.margin) + norm(h.classFit)) / 3;
    let aux = hasPast ? (perf * 0.85 + aux5 * 0.15) : aux5;
    if (useCeiling && hasPast) aux = multiplyScore(ceilingNorm(h.past), perf);
    const massZ = h.weight > 0 ? clamp((h.weight - wMean) / wSd / 2, -1, 1) : 0;
    const massEdge = massZ * goingPowerGain * 0.4;
    // 斤量補正(強化): レース内で相対的に重い斤量ほど不利、軽いほど有利。
    //   定量戦でも牝馬・3歳の減量や重賞加増で2〜3kg差は出るため、係数を0.03→0.05に増。
    //   斤量差(cSpread)が小さいと自動的にcarriedScaleが小さくなり過剰補正は防げる。
    const carriedZ = (h.carriedWeight > 0 && carried.length >= 2) ? clamp((h.carriedWeight - cMean) / cSd, -2, 2) : 0;
    const carriedScale = clamp(cSpread / 3, 0, 1); // 斤量差3kgで最大(従来4kg→より敏感に)
    const carriedEdge = -carriedZ * carriedScale * 0.05;
    // L2 条件適性: 距離・コース・馬場 + 左右回り・距離増減・血統。
    //   今回距離が初体験/浅い馬は、距離適性の信頼を割り引く(忙しい競馬への未対応リスク)。
    const fitGoing = (meta.going === "良") ? norm(h.goingFit) * 0.5 : norm(h.goingFit);
    const turnN = norm(h.turnFit ?? 3);
    const distMoveN = norm(h.distMoveFit ?? 3);
    const bloodN = norm(h.bloodFit ?? 3);
    const distExpMult = h.distExp === "初" ? 0.6 : h.distExp === "浅い" ? 0.85 : 1.0;
    const L2core = (norm(h.distFit) * distExpMult + norm(h.courseFit) + fitGoing) / 3;
    const L2aux = (turnN + distMoveN + bloodN) / 3;
    const L2 = L2core * 0.7 + L2aux * 0.3;
    // L3 展開: 脚質傾向 + 先行力 + 枠 + ゲート + 末脚(上がり3F)。
    //   末脚は前残り(slow)では効きにくく、差し決着(high)や上がり勝負で効く。
    const posCenter = norm(h.position);
    const posWeight = pace === "high" ? -0.6 : pace === "mid" ? 0.45 : 0.95;
    const closingN = norm(h.closingFit ?? 3);
    const closingWeight = pace === "high" ? 0.5 : pace === "mid" ? 0.3 : 0.15; // 速い展開ほど末脚が活きる
    const L3 = clamp(styleEdge(h.style) + posCenter * posWeight + drawEdge(h.draw) + norm(h.gateSense) * 0.3 + closingN * closingWeight, -1.8, 1.8) / 1.8 + carriedEdge;
    // L4 状態: 騎手・調教・馬体重・ローテ + (ペースデータがある時だけ)ペース適性。
    const jc = h.jockeyChange === "強化" ? 0.3 : h.jockeyChange === "弱化" ? -0.3 : 0;
    const wd = weightDiffScore(h.weightDiff);
    const L4base = (norm(h.jockeyCourse) + jc + norm(h.training) + wd + norm(h.spacing)) / 4;
    // 臨戦補正: 詰め使い(中4〜8週=spacing5、9〜12週=spacing4)の好調期を小さく上乗せ。
    //   spacingは既にL4baseに入っているが薄まるため、詰め使いの上昇度だけ別途加点(最大+0.06)。
    const tightRotaBonus = h.spacing >= 5 ? 0.06 : h.spacing >= 4 ? 0.03 : 0;
    const L4core = L4base + tightRotaBonus;
    const L4 = paceDataAvail
      ? clamp(L4core * 0.85 + norm(h.paceFit ?? 3) * 0.15, -1, 1)
      : clamp(L4core, -1, 1);
    return { h, aux, massEdge, posCenter, L2, L3, L4, carriedEdge };
  });

  const idxVals = scored.map((s) => s.h.speedIndex).filter((v) => v > 0);
  const mean = idxVals.length ? idxVals.reduce((a, b) => a + b, 0) / idxVals.length : 0;
  const sd = idxVals.length ? Math.sqrt(idxVals.reduce((a, b) => a + (b - mean) ** 2, 0) / idxVals.length) || 1 : 1;
  const todayKlassRank = (() => {
    const ks = scored.map((s) => (s.h.past && s.h.past[0] && s.h.past[0].klass) || "").filter(Boolean);
    if (!ks.length) return null;
    const cnt = {}; ks.forEach((k) => { cnt[k] = (cnt[k] || 0) + 1; });
    const mode = Object.keys(cnt).sort((a, b) => cnt[b] - cnt[a])[0];
    return KLASS_CEIL[mode] ?? null;
  })();

  // 混合戦判定: 出走馬に牡/セと牝が混在していれば牡馬混合戦。
  //   牝馬限定戦では牝馬の斤量恩恵は発生しない(全馬同斤量)ため、ここで切り分ける。
  const hasMale = live.some((h) => h.sex === "牡" || h.sex === "セ");
  const hasFilly = live.some((h) => h.sex === "牝");
  const isMixedRace = hasMale && hasFilly;

  scored.forEach((s) => {
    const z = s.h.speedIndex > 0 ? clamp((s.h.speedIndex - mean) / sd / 2, -1, 1) : 0;
    const core = s.h.speedIndex > 0 ? z * 0.7 + s.aux * 0.3 : s.aux;
    let L1 = clamp(core + s.massEdge, -1, 1);
    if (pace === "slow" && s.posCenter < 0 && L1 > 0) L1 = L1 * (1 + s.posCenter * 0.5);
    const rising = risingHorse(s.h, todayKlassRank, isMixedRace);
    if (rising.boost > 0) { L1 = clamp(L1 + rising.boost, -1, 1); s.rising = rising; }
    s.L1 = L1;
  });

  const l1vals = scored.map((s) => s.L1);
  const l1mean = l1vals.reduce((a, b) => a + b, 0) / l1vals.length;
  const l1sd = Math.sqrt(l1vals.reduce((a, b) => a + (b - l1mean) ** 2, 0) / l1vals.length) || 0;
  const abilityClarity = clamp((l1sd - 0.15) / 0.25, -1, 1);
  const oddsVals0 = scored.map((s) => s.h.odds).filter((o) => o > 0);
  const minOdds0 = oddsVals0.length ? Math.min(...oddsVals0) : null;
  const marketConc = minOdds0 == null ? 0
    : minOdds0 < 1.8 ? 1 : minOdds0 < 2.5 ? 0.4 : minOdds0 < 3.5 ? -0.3 : -1;
  const l1Trust = (abilityClarity + marketConc) / 2;
  const l1Shift = W.L1 * 0.35 * l1Trust;
  const wL1 = clamp(W.L1 + l1Shift, W.L1 * 0.6, W.L1 * 1.3);
  const redistrib = (W.L1 - wL1) / 2;
  const wL2 = W.L2 + redistrib;
  const wL3 = W.L3 + redistrib;
  const wL4 = W.L4;

  scored.forEach((s) => {
    const raw = wL1 * s.L1 + wL2 * s.L2 + wL3 * s.L3 + wL4 * s.L4;
    s.total = raw;
    s.score100 = Math.round((raw + 1) * 50);
    s.layers = { L1: s.L1, L2: s.L2, L3: s.L3, L4: s.L4 };
  });
  const oddsSorted = scored.filter((s) => s.h.odds > 0).sort((a, b) => a.h.odds - b.h.odds);
  oddsSorted.forEach((s, i) => { s.popRank = i + 1; });
  const dynW = { wL1, wL2, wL3, wL4, l1Trust, abilityClarity, marketConc, baseL1: W.L1 };

  const temp = 1.6;
  const exps = scored.map((s) => Math.exp(s.total * temp * 3));
  const sum = exps.reduce((a, b) => a + b, 0);
  scored.forEach((s, i) => { s.p = exps[i] / sum; s.pModel = s.p; });

  scored.forEach((s) => {
    if (s.h.odds > 0) {
      const impl = 0.8 / s.h.odds;
      s.ev = s.p * s.h.odds * 0.8;
      const rawEdge = s.p - impl;
      let damped = clamp(rawEdge * 0.45, -0.12, 0.12);
      if (s.h.odds < 1.8 && damped < 0) damped = 0;
      s.edge = damped;
      s.edgeRaw = rawEdge;
    } else { s.ev = null; s.edge = null; s.edgeRaw = null; }
  });

  // ── 市場ブレンド較正 ──
  //   市場(オッズ)は極めて効率的な予測器なので、モデル単独より
  //   「モデル×市場」の加重平均の方が較正(推定勝率と実勝率の一致)が良い。
  //   妙味(edge)は上でブレンド前のモデル確率から計算済みなので死なない。
  //   オッズ未入力の馬はモデル確率のまま。最後に全体を再正規化。
  {
    const BLEND_W = 0.5; // モデルの重み(0.5 = モデルと市場を等分)
    const withOdds = scored.filter((s) => s.h.odds > 0);
    if (withOdds.length >= scored.length * 0.7) { // 大半にオッズがある時だけ発動
      const implSum = withOdds.reduce((a, s) => a + 1 / s.h.odds, 0);
      scored.forEach((s) => {
        if (s.h.odds > 0 && implSum > 1e-9) {
          const pMkt = (1 / s.h.odds) / implSum; // 控除を除いた市場確率
          s.p = BLEND_W * s.pModel + (1 - BLEND_W) * pMkt;
        }
      });
      const pSum = scored.reduce((a, s) => a + s.p, 0);
      if (pSum > 1e-9) scored.forEach((s) => { s.p = s.p / pSum; });
    }
  }

  const ranked = [...scored].sort((a, b) => b.total - a.total);

  const flags = []; let risk = 0;
  if (meta.isNew) { flags.push("新馬戦はデータ不足で高難度"); risk += 2; }
  if (meta.field >= 16) { flags.push(`${meta.field}頭立ては紛れ大`); risk += 1; }
  if (meta.going !== "良") { flags.push(`馬場「${meta.going}」で波乱含み`); risk += 1; }
  const spread = ranked[0].total - ranked[ranked.length - 1].total;
  if (spread < 0.35) { flags.push("能力差が小さい混戦"); risk += 1; }
  if (pace === "high") { flags.push("ハイペースで前崩れの可能性"); }
  const top5 = ranked.slice(0, Math.min(5, ranked.length)).map((s) => s.total);
  const convergence = top5.length >= 2 ? top5[0] - top5[top5.length - 1] : 1;
  const oddsVals = ranked.map((s) => s.h.odds).filter((o) => o > 0);
  const minOdds = oddsVals.length ? Math.min(...oddsVals) : null;
  const oddsTier = minOdds == null ? "gray"
    : minOdds < 2.0 ? "solid"
    : minOdds < 3.5 ? "gray"
    : "chaos";
  if (oddsTier === "chaos") {
    if (convergence < 0.3) { flags.push("混戦＋上位拮抗（荒れ警戒・実データ荒れ率最大）"); risk += 2; }
    else { flags.push("断然人気不在の混戦（波乱含み）"); risk += 1; }
  } else if (oddsTier === "solid") {
    if (convergence < 0.25) flags.push("上位拮抗だが断然人気あり（軸は堅い）");
  } else {
    if (convergence < 0.25) { flags.push("上位拮抗・中間人気（グレー：慎重に）"); risk += 1; }
    else if (convergence < 0.4) { flags.push("上位やや拮抗"); risk += 1; }
  }
  if (!useCeiling && ceilVals.length >= 2) flags.push("同一クラス戦（実力差が出にくい）");
  const verdict = risk >= 3 ? "見送り推奨" : risk === 2 ? "少額・手広く" : "勝負可";

  let axisTrust = "中"; const axisReasons = [];
  if (minOdds != null && minOdds < 1.8) { axisTrust = "高"; axisReasons.push("断然人気(1.8倍未満)＝実データ勝率8割の堅軸"); }
  else if (oddsTier === "chaos") { axisTrust = "低"; axisReasons.push("断然不在の混戦＝軸が崩れやすい"); }
  const distVal = Number(String(meta.dist).replace(/[^0-9]/g, "")) || 0;
  if (distVal >= 2200 && axisTrust !== "低") { axisReasons.push("長距離＝地力勝負で軸が堅い傾向"); if (axisTrust === "中") axisTrust = "高"; }
  const todayKlassGuess = (() => {
    const ks = live.map((h) => (h.past && h.past[0] && h.past[0].klass) || "").filter(Boolean);
    if (!ks.length) return "";
    const cnt = {}; ks.forEach((k) => { cnt[k] = (cnt[k] || 0) + 1; });
    return Object.keys(cnt).sort((a, b) => cnt[b] - cnt[a])[0];
  })();
  if (/G1|G2|G3/.test(todayKlassGuess) && axisTrust === "中") { axisReasons.push("重賞は実力拮抗で軸やや不安（ハンデ戦は特に荒れやすい）"); }
  else if (/3勝|2勝/.test(todayKlassGuess) && axisTrust === "中") { axisReasons.push("上位クラスは力が拮抗し軸が崩れやすい"); }

  let areAxis = null;
  if (oddsTier === "chaos") {
    const styleScoreOf = (st) => ({ "逃げ": 1.0, "先行": 1.0, "好位差し": 0.5, "差し": 0.35, "追込": 0.0 }[st] ?? 0.3);
    const popScoreOf = (odds, allOdds) => {
      const rank = allOdds.filter((o) => o > 0 && o < odds).length + 1;
      return rank === 1 ? 0.85 : rank <= 12 ? 1.0 : 0.7;
    };
    const allOdds = scored.map((s) => s.h.odds).filter((o) => o > 0);
    const cand = scored.map((s) => {
      const st = s.h.style || "好位差し";
      const cons = s.h.styleConsistency ?? 0.5;
      const styleS = styleScoreOf(st);
      const styleWeighted = (st === "逃げ" || st === "先行") ? styleS * (0.5 + 0.5 * cons) : styleS;
      const popS = s.h.odds > 0 ? popScoreOf(s.h.odds, allOdds) : 0.5;
      return { num: s.h.num || s.h.draw, name: s.h.name, style: st, score: styleWeighted * popS, odds: s.h.odds, consistency: cons };
    }).filter((c) => c.score > 0).sort((a, b) => b.score - a.score);
    areAxis = cand.slice(0, 3);
  }

  // データ信頼度: 近走データの充実度(上がり3F・通過順の欠損率と走数)から算出
  const dataTrust = (() => {
    let tot = 0, ok = 0, runs = 0;
    live.forEach((h) => {
      const past = (h.past || []).filter((r) => r && r.rank > 0);
      runs += past.length;
      past.forEach((r) => { tot += 2; if (r.last3f > 0) ok++; if (r.corner4 > 0) ok++; });
    });
    const avgRuns = runs / Math.max(1, live.length);
    const fill = tot > 0 ? ok / tot : 0;
    const score = fill * 0.7 + Math.min(1, avgRuns / 4) * 0.3;
    return score >= 0.75 ? "高" : score >= 0.45 ? "中" : "低";
  })();

  return {
    ranked, pace, paceLabel, counts, presetKey, W, isDirt,
    classSpread, useCeiling, convergence, minOdds, oddsTier,
    axisTrust, axisReasons, dataTrust,
    courseKey, courseBias, dynW, areAxis, carriedSpread: cSpread,
    advisory: { flags, risk, verdict, spread },
  };
}

const weightDiffScore = (d) => {
  if (d === 0) return 0.05;
  if (d > 0) {
    if (d <= 12) return 0.15;
    if (d <= 20) return 0.0;
    return -0.2;
  } else {
    const a = -d;
    if (a <= 6) return 0.05;
    if (a <= 12) return -0.15;
    return -0.45;
  }
};
const round100 = (n) => Math.max(0, Math.round(n / 100) * 100);

/* ════════════════════ アプリ ════════════════════ */
function App() {
  const [loaded, setLoaded] = useState(false);
  const [yosouState, setYosouState] = useState({
    stage: "input", paste: "",
    meta: { course: "", surface: "芝", dist: "", field: 16, going: "良", isNew: false },
    horses: [],
  });

  useEffect(() => {
    (async () => {
      try { const y = localStorage.getItem("yosou_v3"); if (y) setYosouState(JSON.parse(y)); } catch (e) {}
      setLoaded(true);
    })();
  }, []);

  const persist = async (k, v) => { try { localStorage.setItem(k, JSON.stringify(v)); } catch (e) {} };

  return (
    <div style={{ minHeight: "100vh", background: C.paper, color: C.ink, fontFamily: "ui-sans-serif, system-ui, sans-serif" }}>
      <style>{`
        *{box-sizing:border-box;-webkit-tap-highlight-color:transparent;}
        @keyframes rise{from{opacity:0;transform:translateY(8px);}to{opacity:1;transform:none;}}
        .rise{animation:rise .35s ease both;}
        button:focus-visible{outline:2px solid ${C.turf};outline-offset:2px;}
        input:focus-visible,select:focus-visible{outline:2px solid ${C.turf};}
        @media(prefers-reduced-motion:reduce){.rise{animation:none;}}
      `}</style>

      <header style={{ padding: "18px 18px 12px", borderBottom: `2px solid ${C.ink}` }}>
        <div style={{ fontSize: 11, letterSpacing: 4, color: C.turf, fontWeight: 800 }}>回収率の番人 v3 ・ 5層エンジン</div>
        <h1 style={{ margin: "2px 0 0", fontSize: 25, fontWeight: 900, letterSpacing: -0.5, fontFamily: "Georgia, serif" }}>THE GATEKEEPER</h1>
        <p style={{ margin: "4px 0 0", fontSize: 12, color: C.sub }}>能力・適性・展開・状態・市場を因果で束ねる予想。</p>
      </header>

      <main style={{ padding: 16, maxWidth: 600, margin: "0 auto" }}>
        {!loaded ? <div style={{ textAlign: "center", padding: 60, color: C.sub }}>読み込み中…</div> :
          <Yosou yosouState={yosouState} setYosouState={(s) => { setYosouState(s); persist("yosou_v3", s); }} />
        }
      </main>
      <footer style={{ textAlign: "center", padding: "20px 16px 36px", fontSize: 10.5, color: C.sub, lineHeight: 1.6 }}>
        情報提供のみを目的とし、的中・利益を保証しません。<br />馬券は20歳以上。上限を決めて余裕資金で。
      </footer>
    </div>
  );
}

/* ════════════════════ 予想タブ ════════════════════ */
function Yosou({ yosouState, setYosouState }) {
  const [err, setErr] = useState("");
  const stage = yosouState.stage, paste = yosouState.paste, meta = yosouState.meta, horses = yosouState.horses;
  const setStage = (v) => setYosouState({ ...yosouState, stage: v });
  const setPaste = (v) => setYosouState({ ...yosouState, paste: v });
  const setMeta = (v) => setYosouState({ ...yosouState, meta: v });
  const setHorses = (v) => setYosouState({ ...yosouState, horses: v });

  const loadJson = () => {
    if (!paste.trim()) { setErr("JSONを貼り付けてください。"); return; }
    try {
      const obj = extractJson(paste);
      const m = obj.meta || {};
      const newMeta = { course: m.course || "", surface: m.surface === "ダート" ? "ダート" : "芝", dist: m.dist || "", field: m.field || (obj.horses || []).length || 16, going: ["良", "稍重", "重", "不良"].includes(m.going) ? m.going : "良", isNew: !!m.isNew };
      const today = { dist: m.dist || 1600, course: (m.course || "") + (m.surface === "ダート" ? "ダ" : "芝"), going: ["良", "稍重", "重", "不良"].includes(m.going) ? m.going : "良", surface: m.surface === "ダート" ? "ダート" : "芝" };
      const hs = (obj.horses || []).filter((h) => h && (h.name || h.num)).map((h) => {
        const base = {
          ...BLANK_HORSE(), num: h.num || 0, name: h.name || "", age: h.age || 4, sex: h.sex || "牡",
          draw: h.draw || h.num || 0, jockey: h.jockey || "",
          weight: h.weight || 0, weightDiff: h.weightDiff || 0, speedIndex: h.speedIndex || 0, odds: h.odds || 0,
          style: STYLES.includes(h.style) ? h.style : "先行",
          rivalLevel: clampInt(h.rivalLevel), margin: clampInt(h.margin), classFit: clampInt(h.classFit),
          distFit: clampInt(h.distFit), courseFit: clampInt(h.courseFit), goingFit: clampInt(h.goingFit),
          gateSense: clampInt(h.gateSense), jockeyCourse: clampInt(h.jockeyCourse), training: clampInt(h.training), spacing: clampInt(h.spacing),
          position: clampInt(h.position),
          jockeyChange: ["継続", "強化", "弱化"].includes(h.jockeyChange) ? h.jockeyChange : "継続",
          past: Array.isArray(h.past) ? h.past.slice(0, 4).map((r) => ({
            rank: +r.rank || 0, field: +r.field || 0, klass: r.klass || "", corner4: +r.corner4 || 0,
            dist: +r.dist || 0, course: r.course || "", going: r.going || "",
            pace: ["H", "M", "S"].includes(r.pace) ? r.pace : "",
            last3f: +r.last3f || 0,
          })) : [],
          weeksSinceLast: h.weeksSinceLast != null ? +h.weeksSinceLast : null,
          sireLine: h.sireLine || "", bmsLine: h.bmsLine || "",
          carriedWeight: h.carriedWeight || 0,
        };
        if (base.past.filter((r) => r.rank > 0).length > 0) {
          const d = deriveFactors(base, today);
          return { ...base, ...d, derived: true };
        }
        return base;
      });
      if (hs.length < 2) { setErr("馬が2頭以上見つかりません。JSONを確認してください。"); return; }
      setErr("");
      setYosouState({ ...yosouState, meta: newMeta, horses: hs, stage: "edit" });
    } catch (e) {
      setErr(e.message === "INCOMPLETE" ? "JSONが途中で切れています。全文を貼り付けてください。" : "JSONを解釈できませんでした。形式を確認してください。");
    }
  };

  const manual = () => { setErr(""); setYosouState({ ...yosouState, horses: Array.from({ length: 8 }, (_, i) => ({ ...BLANK_HORSE(), num: i + 1, draw: i + 1 })), stage: "edit" }); };

  if (stage === "input") return (
    <div className="rise">
      <Card>
        <SectionTitle n="01" t="出馬表を取り込む" />
        <p style={{ fontSize: 13, color: C.sub, margin: "0 0 12px", lineHeight: 1.8 }}>
          出馬表のスクショは、このアプリの<b style={{ color: C.ink }}>チャット画面に直接貼り付けて</b>ください。Claudeが読み取ってJSONを返します。それを下の欄に貼って「読み込む」を押すと各馬に展開されます。
        </p>
        <div style={{ background: "#eef2ef", border: `1px solid ${C.line}`, borderRadius: 8, padding: 12, marginBottom: 12 }}>
          <div style={{ fontSize: 11, fontWeight: 800, color: C.turf, marginBottom: 4 }}>チャットへの依頼文（コピペ用）</div>
          <code style={{ fontSize: 11.5, color: C.ink, lineHeight: 1.6, display: "block", whiteSpace: "pre-wrap" }}>{PROMPT_FOR_CHAT}</code>
          <button onClick={() => { try { navigator.clipboard?.writeText(PROMPT_FOR_CHAT); } catch (e) {} }} style={{ ...btnOutline(), marginTop: 8, padding: "8px" }}>依頼文をコピー</button>
        </div>
        <Field label="返ってきたJSONを貼り付け">
          <textarea value={paste} onChange={(e) => setPaste(e.target.value)} placeholder='{"meta":{...},"horses":[...]}' style={{ ...inp, minHeight: 110, fontFamily: "monospace", fontSize: 12, resize: "vertical" }} />
        </Field>
        <button onClick={loadJson} style={{ ...btn(C.turf), marginTop: 10 }}>JSONを読み込む →</button>
        {err && <Err msg={err} />}
        <div style={{ textAlign: "center", margin: "16px 0 6px", fontSize: 12, color: C.sub }}>または</div>
        <button onClick={manual} style={btnOutline()}>ゼロから手入力で始める</button>
      </Card>
    </div>
  );

  if (stage === "edit") return (
    <EditHorses meta={meta} setMeta={setMeta} horses={horses} setHorses={setHorses}
      err={err} setErr={setErr} onDone={() => setStage("result")} onBack={() => setStage("input")} />
  );

  return <Result meta={meta} horses={horses} setHorses={setHorses}
    onRestart={() => setYosouState({ ...yosouState, stage: "input", paste: "", horses: [] })} />;
}

/* ════════════════════ 編集 ════════════════════ */
function EditHorses({ meta, setMeta, horses, setHorses, err, setErr, onDone, onBack }) {
  const [open, setOpen] = useState(null);
  const upd = (i, k, v) => setHorses(horses.map((h, idx) => idx === i ? { ...h, [k]: v } : h));
  const presetKey = presetFor(meta.dist, meta.going);

  return (
    <div className="rise">
      <Card>
        <SectionTitle n="02" t="レース条件" />
        <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 8 }}>
          <Field label="会場"><input style={inp} value={meta.course} onChange={(e) => setMeta({ ...meta, course: e.target.value })} placeholder="東京" /></Field>
          <Field label="距離(m)"><input style={inp} type="number" value={meta.dist} onChange={(e) => setMeta({ ...meta, dist: e.target.value })} placeholder="1600" /></Field>
          <Field label="馬場"><select style={inp} value={meta.surface} onChange={(e) => setMeta({ ...meta, surface: e.target.value })}><option>芝</option><option>ダート</option></select></Field>
          <Field label="馬場状態"><select style={inp} value={meta.going} onChange={(e) => setMeta({ ...meta, going: e.target.value })}><option>良</option><option>稍重</option><option>重</option><option>不良</option></select></Field>
          <Field label="頭数"><input style={inp} type="number" value={meta.field} onChange={(e) => setMeta({ ...meta, field: +e.target.value })} /></Field>
          <Field label="新馬戦"><select style={inp} value={meta.isNew ? "y" : "n"} onChange={(e) => setMeta({ ...meta, isNew: e.target.value === "y" })}><option value="n">いいえ</option><option value="y">はい</option></select></Field>
        </div>
        <div style={{ marginTop: 10, padding: "8px 10px", background: "#eef2ef", borderRadius: 7, fontSize: 12, color: C.turf, fontWeight: 700 }}>
          適用プリセット: {WEIGHT_PRESETS[presetKey].label}
          <span style={{ color: C.sub, fontWeight: 400 }}>（能力{pc(WEIGHT_PRESETS[presetKey].L1)}/適性{pc(WEIGHT_PRESETS[presetKey].L2)}/展開{pc(WEIGHT_PRESETS[presetKey].L3)}/状態{pc(WEIGHT_PRESETS[presetKey].L4)}）</span>
        </div>
      </Card>

      <Card>
        <SectionTitle n="03" t="各馬の因子" />
        <p style={{ fontSize: 12, color: C.sub, margin: "0 0 12px", lineHeight: 1.6 }}>
          評価系は1〜5（3が標準）。スクショ読み取り値はそのまま使ってOK。タップで詳細を開閉。
        </p>
        {horses.map((h, i) => (
          <div key={i} style={{ borderTop: i ? `1px solid ${C.line}` : "none", padding: "10px 0" }}>
            <div style={{ display: "flex", alignItems: "center", gap: 8 }}>
              <WakuUmaBadge waku={h.draw} uma={h.num} />
              <input style={{ ...inp, flex: 1 }} value={h.name} onChange={(e) => upd(i, "name", e.target.value)} placeholder="馬名" />
              <select style={{ ...inp, width: 72 }} value={h.style} onChange={(e) => upd(i, "style", e.target.value)}>{STYLES.map((s) => <option key={s}>{s}</option>)}</select>
              <button onClick={() => setOpen(open === i ? null : i)} style={{ border: `1px solid ${C.line}`, background: "#fff", borderRadius: 6, padding: "7px 10px", cursor: "pointer", fontSize: 12, color: C.sub }}>{open === i ? "閉じる" : "詳細"}</button>
            </div>
            {open === i && (
              <div style={{ marginTop: 10, display: "grid", gap: 10 }}>
                <FactorGroup title="L1 絶対能力" color={C.turf}>
                  <NumF label="スピード指数" v={h.speedIndex} on={(v) => upd(i, "speedIndex", v)} ph="0=不明" />
                  <Sel label="相手レベル" v={h.rivalLevel} on={(v) => upd(i, "rivalLevel", v)} />
                  <Sel label="着差/内容" v={h.margin} on={(v) => upd(i, "margin", v)} />
                  <Sel label="クラス通用" v={h.classFit} on={(v) => upd(i, "classFit", v)} />
                </FactorGroup>
                <FactorGroup title="L2 条件適性（血統はここへ）" color={C.sky}>
                  <Sel label="距離適性" v={h.distFit} on={(v) => upd(i, "distFit", v)} />
                  <Sel label="コース適性" v={h.courseFit} on={(v) => upd(i, "courseFit", v)} />
                  <Sel label="馬場/道悪適性" v={h.goingFit} on={(v) => upd(i, "goingFit", v)} />
                  <SelOpt label="今回距離の経験" v={h.distExp} opts={["あり", "浅い", "初"]} on={(v) => upd(i, "distExp", v)} />
                </FactorGroup>
                <FactorGroup title="L3 展開" color={C.gold}>
                  <Sel label="先行力(4角位置)" v={h.position} on={(v) => upd(i, "position", v)} />
                  <Sel label="ゲート/二の脚" v={h.gateSense} on={(v) => upd(i, "gateSense", v)} />
                  <NumF label="枠/馬番" v={h.draw} on={(v) => upd(i, "draw", v)} ph="例:5" />
                  <Sel label="末脚(上がり)" v={h.closingFit} on={(v) => upd(i, "closingFit", v)} />
                </FactorGroup>
                <FactorGroup title="L4 状態" color={C.dirt}>
                  <TxtF label="騎手" v={h.jockey} on={(v) => upd(i, "jockey", v)} />
                  <Sel label="騎手コース実績" v={h.jockeyCourse} on={(v) => upd(i, "jockeyCourse", v)} />
                  <SelOpt label="乗替" v={h.jockeyChange} opts={["継続", "強化", "弱化"]} on={(v) => upd(i, "jockeyChange", v)} />
                  <Sel label="調教" v={h.training} on={(v) => upd(i, "training", v)} />
                  <NumF label="馬体重増減" v={h.weightDiff} on={(v) => upd(i, "weightDiff", v)} ph="例:-4" />
                  <Sel label="ローテ" v={h.spacing} on={(v) => upd(i, "spacing", v)} />
                  <NumF label="斤量(kg)" v={h.carriedWeight} on={(v) => upd(i, "carriedWeight", v)} ph="例:55" />
                </FactorGroup>
                <FactorGroup title="L5 市場" color={C.red}>
                  <NumF label="想定単勝オッズ" v={h.odds} on={(v) => upd(i, "odds", v)} ph="0=不明" />
                </FactorGroup>
                <label style={{ fontSize: 12, color: C.sub, display: "flex", alignItems: "center", gap: 6 }}>
                  <input type="checkbox" checked={h.scratch} onChange={(e) => upd(i, "scratch", e.target.checked)} /> 取消・除外
                </label>
              </div>
            )}
          </div>
        ))}
        <button onClick={() => setHorses([...horses, { ...BLANK_HORSE(), num: horses.length + 1, draw: horses.length + 1 }])} style={{ ...btnOutline(), marginTop: 10 }}>+ 馬を追加</button>
      </Card>

      {err && <Err msg={err} />}
      <div style={{ display: "flex", gap: 8 }}>
        <button onClick={onBack} style={{ ...btnOutline(), flex: 1 }}>戻る</button>
        <button onClick={() => {
          if (horses.filter((h) => !h.scratch && h.name.trim()).length < 2) { setErr("有効な馬を2頭以上入力してください。"); return; }
          setErr(""); onDone();
        }} style={{ ...btn(C.turf), flex: 2 }}>5層エンジンで算出 →</button>
      </div>
    </div>
  );
}
const pc = (x) => `${Math.round(x * 100)}%`;

/* ════════════════════ 結果 ════════════════════ */
function Result({ meta, horses, setHorses, onRestart }) {
  const eng = useMemo(() => runEngine(meta, horses), [meta, horses]);
  const [styleMode, setStyleMode] = useState("kenjitsu"); // kenjitsu | chuyo | yume
  const [spreadMode, setSpreadMode] = useState("std"); // honsen | std | wide（夢の広げ方）
  const [chuyoWidth, setChuyoWidth] = useState("std"); // narrow | std | wide（中庸の相手幅）
  const [budget, setBudget] = useState(2000); // このレースに使う額（その場指定）
  const tickets = useMemo(() => {
    if (!eng) return { plan: [], total: 0, note: "" };
    if (styleMode === "kenjitsu") return buildKenjitsu(eng, budget);
    if (styleMode === "chuyo") return buildChuyo(eng, budget, chuyoWidth);
    return buildYume(eng, budget, spreadMode);
  }, [eng, budget, styleMode, spreadMode, chuyoWidth]);
  const [showWhy, setShowWhy] = useState(null);
  const [showWeightPanel, setShowWeightPanel] = useState(false);

  if (!eng) return <Card><p style={{ color: C.sub }}>有効な馬が不足しています。</p><button onClick={onRestart} style={btnOutline()}>最初から</button></Card>;
  const { ranked, advisory, paceLabel, counts } = eng;
  const vColor = advisory.verdict === "見送り推奨" ? C.red : advisory.verdict === "少額・手広く" ? C.gold : C.turf;

  const styleMeta = {
    kenjitsu: { label: "堅実", color: C.turf, desc: "複勝・ワイドで土台。当てて回す。" },
    chuyo:    { label: "中庸", color: C.gold, desc: "馬連・3連複で的中と配当のバランス。" },
    yume:     { label: "夢",   color: C.red,  desc: "3連単マルチで高配当を少点数で。" },
  };

  return (
    <div className="rise">
      {/* ① 結論を最上部に: 買い目 */}
      <Card>
        <SectionTitle n="01" t="買い目" />
        <div style={{ display: "flex", gap: 6, marginBottom: 12 }}>
          {Object.entries(styleMeta).map(([k, m]) => (
            <button key={k} onClick={() => setStyleMode(k)} style={{
              flex: 1, padding: "9px 0", borderRadius: 8,
              border: `1.5px solid ${styleMode === k ? m.color : C.line}`,
              background: styleMode === k ? m.color : "#fff",
              color: styleMode === k ? "#fff" : C.sub, fontWeight: 800, fontSize: 13,
            }}>{m.label}</button>
          ))}
        </div>
        <div style={{ fontSize: 12, color: C.sub, marginBottom: 10, lineHeight: 1.5 }}>{styleMeta[styleMode].desc}<span style={{ color: C.sub }}>（組番は馬番）</span></div>

        {/* 中庸のときだけ: 相手の広さを選択 */}
        {styleMode === "chuyo" && (
          <div style={{ marginBottom: 10 }}>
            <div style={{ fontSize: 11, color: C.sub, marginBottom: 5 }}>相手の広さ（読みに応じて）</div>
            <div style={{ display: "flex", gap: 6 }}>
              {[["narrow", "狭め", "堅い決着想定"], ["std", "標準", "バランス"], ["wide", "広め", "荒れる想定"]].map(([k, lab, sub]) => (
                <button key={k} onClick={() => setChuyoWidth(k)} style={{
                  flex: 1, padding: "7px 0", borderRadius: 7, lineHeight: 1.3,
                  border: `1.5px solid ${chuyoWidth === k ? C.gold : C.line}`,
                  background: chuyoWidth === k ? C.gold : "#fff",
                  color: chuyoWidth === k ? "#fff" : C.sub, fontWeight: 800, fontSize: 12,
                }}>{lab}<br /><span style={{ fontSize: 9, fontWeight: 600, opacity: 0.85 }}>{sub}</span></button>
              ))}
            </div>
          </div>
        )}

        {/* 夢(3連単)のときだけ: 点数の広げ方を選択 */}
        {styleMode === "yume" && (
          <div style={{ marginBottom: 10 }}>
            <div style={{ fontSize: 11, color: C.sub, marginBottom: 5 }}>点数の広げ方（読みに応じて）</div>
            <div style={{ display: "flex", gap: 6 }}>
              {[["honsen", "本線重視", "1強・少点数"], ["std", "標準", "バランス"], ["wide", "広く", "混戦・多点数"]].map(([k, lab, sub]) => (
                <button key={k} onClick={() => setSpreadMode(k)} style={{
                  flex: 1, padding: "7px 0", borderRadius: 7, lineHeight: 1.3,
                  border: `1.5px solid ${spreadMode === k ? C.red : C.line}`,
                  background: spreadMode === k ? C.red : "#fff",
                  color: spreadMode === k ? "#fff" : C.sub, fontWeight: 800, fontSize: 12,
                }}>{lab}<br /><span style={{ fontSize: 9, fontWeight: 600, opacity: 0.85 }}>{sub}</span></button>
              ))}
            </div>
          </div>
        )}

        {/* 金額その場指定 */}
        <div style={{ padding: "10px 11px", background: "#f3f4f6", borderRadius: 8, marginBottom: 12 }}>
          <div style={{ fontSize: 11.5, color: C.sub, marginBottom: 6 }}>このレースに使う額</div>
          <div style={{ display: "flex", alignItems: "center", gap: 8 }}>
            <span style={{ fontWeight: 800, fontSize: 15 }}>¥</span>
            <input style={{ ...inp, flex: 1 }} type="number" step="500" value={budget} onChange={(e) => setBudget(Math.max(0, +e.target.value))} />
          </div>
          <div style={{ display: "flex", gap: 6, marginTop: 8 }}>
            {[1000, 2000, 3000, 5000].map((v) => (
              <button key={v} onClick={() => setBudget(v)} style={{ flex: 1, padding: "6px 0", borderRadius: 6, border: `1px solid ${budget === v ? C.ink : C.line}`, background: budget === v ? C.ink : "#fff", color: budget === v ? "#fff" : C.sub, fontSize: 11, fontWeight: 700 }}>¥{v.toLocaleString()}</button>
            ))}
          </div>
        </div>

        {tickets.plan.length === 0 ? (
          <p style={{ fontSize: 13, color: C.sub, padding: "8px 0", lineHeight: 1.6 }}>{tickets.note || "条件を満たす買い目が組めません。金額か頭数を確認してください。"}</p>
        ) : (<>
          <p style={{ fontSize: 12, color: C.sub, margin: "0 0 10px", lineHeight: 1.6 }}>{tickets.note}</p>
          {aggregateTickets(tickets.plan).map((g, i) => (
            g.single ? (
              <div key={i} style={{ display: "flex", alignItems: "center", justifyContent: "space-between", padding: "11px 0", borderTop: `1px solid ${C.line}` }}>
                <div style={{ flex: 1, minWidth: 0 }}>
                  <span style={{ fontSize: 10, fontWeight: 800, color: "#fff", background: g.single.color, padding: "2px 7px", borderRadius: 4, marginRight: 8 }}>{g.single.kind}</span>
                  <span style={{ fontSize: 14, fontWeight: 700 }}>{g.single.combo}</span>
                  <div style={{ fontSize: 11, color: C.sub, marginTop: 2 }}>
                    的中目安 {g.single.hit}・{g.single.reason}
                    {g.single.payoutHint && <span style={{ color: C.red, fontWeight: 700 }}>　当たれば約{g.single.payoutHint}</span>}
                  </div>
                </div>
                <div style={{ fontWeight: 900, fontSize: 15, marginLeft: 8 }}>¥{g.single.stake.toLocaleString()}</div>
              </div>
            ) : (
              <div key={i} style={{ display: "flex", alignItems: "center", justifyContent: "space-between", padding: "11px 0", borderTop: `1px solid ${C.line}` }}>
                <div style={{ flex: 1, minWidth: 0 }}>
                  <span style={{ fontSize: 10, fontWeight: 800, color: "#fff", background: g.color, padding: "2px 7px", borderRadius: 4, marginRight: 8 }}>{g.kind}</span>
                  <span style={{ fontSize: 14, fontWeight: 700 }}>{g.axis} → {g.tails.join(",")}</span>
                  <span style={{ fontSize: 10, fontWeight: 700, color: C.sub, marginLeft: 6, border: `1px solid ${C.line}`, borderRadius: 4, padding: "1px 5px" }}>{g.flowLabel}</span>
                  <div style={{ fontSize: 11, color: C.sub, marginTop: 2 }}>
                    {g.count}点・{g.reason}
                    {g.perStake != null
                      ? <span>　各¥{g.perStake.toLocaleString()}</span>
                      : <span>　計¥{g.totalStake.toLocaleString()}（内訳: {g.items.map((it) => `${it.tail}:¥${it.stake}`).join(" / ")}）</span>}
                  </div>
                </div>
                <div style={{ fontWeight: 900, fontSize: 15, marginLeft: 8, textAlign: "right" }}>¥{g.totalStake.toLocaleString()}</div>
              </div>
            )
          ))}
          <div style={{ display: "flex", justifyContent: "space-between", padding: "12px 0 2px", borderTop: `2px solid ${C.ink}`, marginTop: 6 }}>
            <span style={{ fontWeight: 800 }}>合計 <span style={{ fontSize: 11, color: C.sub, fontWeight: 600 }}>({tickets.plan.length}点)</span></span>
            <span style={{ fontWeight: 900, fontSize: 17 }}>¥{tickets.total.toLocaleString()}</span>
          </div>
          {tickets.dream && (
            <div style={{ marginTop: 10, padding: "10px 12px", background: "#f6e3df", borderRadius: 8, border: `1px solid ${C.red}` }}>
              <div style={{ fontSize: 11.5, color: C.red, fontWeight: 800 }}>本線が的中したときの目安払戻</div>
              <div style={{ fontSize: 22, fontWeight: 900, color: C.red, fontFamily: "Georgia, serif" }}>約 ¥{tickets.dream.toLocaleString()}</div>
              <div style={{ fontSize: 10.5, color: C.sub, marginTop: 2 }}>※想定オッズからの概算。実配当は確定オッズで変動します。</div>
            </div>
          )}
        </>)}
      </Card>

      {/* ② 想定展開（コンパクト） */}
      <div style={{ background: C.card, border: `1px solid ${C.line}`, borderRadius: 10, padding: 13, marginBottom: 12 }}>
        <div style={{ display: "flex", justifyContent: "space-between", alignItems: "center" }}>
          <div style={{ fontSize: 11, letterSpacing: 2, color: C.sub, fontWeight: 700 }}>想定展開</div>
          {eng.dataTrust && (
            <span style={{ fontSize: 10, fontWeight: 800, padding: "2px 8px", borderRadius: 4,
              color: "#fff", background: eng.dataTrust === "高" ? C.turf : eng.dataTrust === "中" ? C.gold : C.red }}>
              データ信頼度 {eng.dataTrust}{eng.dataTrust === "低" ? "（欠損多め・精度低下注意）" : ""}
            </span>
          )}
        </div>
        <div style={{ fontSize: 17, fontWeight: 900, color: C.gold }}>{paceLabel}</div>
        <div style={{ fontSize: 12, color: C.sub, marginTop: 2 }}>逃{counts.逃げ}・先{counts.先行}・好{counts.好位差し}・差{counts.差し}・追{counts.追込} ／ {WEIGHT_PRESETS[eng.presetKey].label}</div>
      </div>

      {/* 当日馬体重の一括入力（発表後に増減だけ入れて精度を上げる） */}
      {setHorses && (
        <div style={{ background: C.card, border: `1px solid ${C.line}`, borderRadius: 10, padding: 13, marginBottom: 12 }}>
          <button onClick={() => setShowWeightPanel(!showWeightPanel)} style={{ width: "100%", display: "flex", alignItems: "center", justifyContent: "space-between", border: "none", background: "none", cursor: "pointer", padding: 0 }}>
            <span style={{ fontSize: 13, fontWeight: 800, color: C.ink }}>当日の馬体重増減を入れる</span>
            <span style={{ fontSize: 11, color: C.sub }}>{showWeightPanel ? "閉じる ▲" : "開く ▼"}</span>
          </button>
          {showWeightPanel && (
            <div style={{ marginTop: 10 }}>
              <div style={{ fontSize: 11, color: C.sub, marginBottom: 8, lineHeight: 1.5 }}>パドック発表後に各馬の増減(kg)を入れると、状態評価(L4)に反映され序列が更新されます。例: +6 / -4</div>
              <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 8 }}>
                {horses.filter((h) => !h.scratch && h.name.trim()).map((h) => {
                  const idx = horses.indexOf(h);
                  return (
                    <div key={idx} style={{ display: "flex", alignItems: "center", gap: 6 }}>
                      <WakuUmaBadge waku={h.draw} uma={h.num} />
                      <span style={{ fontSize: 11, color: C.sub, flex: 1, whiteSpace: "nowrap", overflow: "hidden", textOverflow: "ellipsis" }}>{h.name}</span>
                      <input style={{ ...inp, width: 64, padding: "6px 8px", textAlign: "center" }} type="number" value={h.weightDiff || ""} placeholder="±0"
                        onChange={(e) => setHorses(horses.map((x, i) => i === idx ? { ...x, weightDiff: e.target.value === "" ? 0 : +e.target.value } : x))} />
                    </div>
                  );
                })}
              </div>
            </div>
          )}
        </div>
      )}

      {/* ③ レース選別（折りたたみ） */}
      <Collapse title="レース選別と根拠" badge={advisory.verdict} badgeColor={vColor}>
        <div style={{ background: advisory.verdict === "見送り推奨" ? "#f6e3df" : advisory.verdict === "少額・手広く" ? "#f6efd9" : "#e3efe5", border: `1px solid ${vColor}`, borderRadius: 10, padding: 14 }}>
          <div style={{ fontSize: 20, fontWeight: 900, color: vColor }}>{advisory.verdict}</div>
          <div style={{ display: "flex", gap: 8, marginTop: 8, flexWrap: "wrap" }}>
            {eng.axisTrust && (() => {
              const tc = eng.axisTrust === "高" ? C.turf : eng.axisTrust === "低" ? C.red : C.gold;
              const bg = eng.axisTrust === "高" ? "#e3efe5" : eng.axisTrust === "低" ? "#f6e3df" : "#f6efd9";
              return <span style={{ background: bg, color: tc, border: `1px solid ${tc}`, borderRadius: 6, padding: "3px 9px", fontSize: 11.5, fontWeight: 800 }}>軸の信頼度: {eng.axisTrust}</span>;
            })()}
            {eng.oddsTier && (() => {
              const map = { solid: ["断然人気あり", C.turf, "#e3efe5"], gray: ["中間（グレー）", C.gold, "#f6efd9"], chaos: ["混戦・荒れ警戒", C.red, "#f6e3df"] };
              const [lbl, tc, bg] = map[eng.oddsTier];
              return <span style={{ background: bg, color: tc, border: `1px solid ${tc}`, borderRadius: 6, padding: "3px 9px", fontSize: 11.5, fontWeight: 800 }}>{lbl}</span>;
            })()}
          </div>
          {eng.axisReasons && eng.axisReasons.length > 0 && <div style={{ margin: "7px 0 0", fontSize: 11.5, color: C.sub, lineHeight: 1.6 }}>{eng.axisReasons.join(" ／ ")}</div>}
          {eng.courseBias && (
            <div style={{ margin: "8px 0 0", padding: "7px 10px", background: "#eef3f0", borderRadius: 7, fontSize: 11.5, color: C.sub, lineHeight: 1.6 }}>
              <span style={{ fontWeight: 800, color: C.turf }}>{eng.courseKey}の個性</span>：{eng.courseBias.note}
            </div>
          )}
          {eng.carriedSpread >= 2 && (
            <div style={{ margin: "8px 0 0", padding: "7px 10px", background: "#f3eeef", borderRadius: 7, fontSize: 11.5, color: C.sub, lineHeight: 1.6 }}>
              <span style={{ fontWeight: 800, color: C.ink }}>斤量差{eng.carriedSpread.toFixed(1)}kg</span>：重い馬は割引・軽い馬は恩恵を展開評価に反映済み。
            </div>
          )}
          {eng.areAxis && eng.areAxis.length > 0 && (
            <div style={{ margin: "8px 0 0", padding: "9px 11px", background: "#f6efd9", borderRadius: 8, border: `1px solid ${C.gold}` }}>
              <div style={{ fontSize: 11.5, fontWeight: 800, color: C.gold, marginBottom: 4 }}>荒れ軸候補（前で運べる馬）</div>
              <div style={{ fontSize: 11.5, color: C.sub, lineHeight: 1.7 }}>
                {eng.areAxis.map((a, i) => (
                  <span key={i}>{i > 0 && "／"}<b style={{ color: C.ink }}>{a.num}番</b> {a.name}（{a.style}{a.consistency >= 0.7 ? "・脚質安定" : ""}）</span>
                ))}
              </div>
            </div>
          )}
          {advisory.flags.length > 0 && <ul style={{ margin: "8px 0 0", paddingLeft: 18, fontSize: 12, color: C.sub, lineHeight: 1.7 }}>{advisory.flags.map((f, i) => <li key={i}>{f}</li>)}</ul>}
          {advisory.verdict === "見送り推奨" && <p style={{ margin: "8px 0 0", fontSize: 12, color: C.red, fontWeight: 600 }}>難しいレースは「買わない」も回収率を守る選択です。</p>}
        </div>
      </Collapse>

      {/* ④ 序列（折りたたみ） */}
      <Collapse title="序列と層別内訳" defaultOpen>
        <Card>
          <div style={{ fontSize: 11, color: C.sub, marginBottom: 8, display: "flex", alignItems: "center", gap: 6 }}>
            <WakuUmaBadge waku={3} uma={5} />
            <span>左が枠番（色）・右が馬番。順位はスコア順。</span>
          </div>
          {ranked.map((s, i) => (
            <div key={s.h.num} style={{ padding: "10px 0", borderTop: i ? `1px solid ${C.line}` : "none" }}>
              <div style={{ display: "flex", alignItems: "center", gap: 10 }}>
                <span style={{ fontSize: 13, fontWeight: 900, width: 20, color: i < 3 ? C.turf : C.sub }}>{i + 1}</span>
                <WakuUmaBadge waku={s.h.draw} uma={s.h.num} />
                <div style={{ flex: 1, minWidth: 0 }}>
                  <div style={{ fontWeight: 700, fontSize: 14, whiteSpace: "nowrap", overflow: "hidden", textOverflow: "ellipsis" }}>
                    {s.h.name}
                    {s.h.confidence && <span style={{ fontSize: 9, fontWeight: 800, marginLeft: 6, padding: "1px 5px", borderRadius: 4, color: "#fff", background: s.h.confidence === "高" ? C.turf : s.h.confidence === "中" ? C.gold : C.sub, verticalAlign: "middle" }}>信頼度{s.h.confidence}</span>}
                  </div>
                  <div style={{ fontSize: 11, color: C.sub }}>
                    {s.h.odds > 0 && <span style={{ fontWeight: 800, color: C.ink }}>{s.h.odds}倍{s.popRank ? `(${s.popRank}人気)` : ""}　</span>}
                    {s.h.style}・{s.h.jockey || "騎手?"}・勝率{(s.p * 100).toFixed(1)}%
                    {s.edge != null && Math.abs(s.edge) >= 0.01 && <span style={{ color: s.edge > 0.015 ? C.turf : s.edge < -0.015 ? C.red : C.sub, fontWeight: 700 }}>　{s.edge > 0 ? "妙味+" : "過剰人気"}{(s.edge * 100).toFixed(0)}</span>}
                    {s.rising && s.rising.reasons.length > 0 && <span style={{ color: C.sky, fontWeight: 700 }}>　↑上がり馬</span>}
                    {s.h.closingFit >= 4 && <span style={{ color: C.turfLite, fontWeight: 700 }}>　鋭い末脚</span>}
                    {s.h.distExp === "初" && <span style={{ color: C.red, fontWeight: 700 }}>　距離初</span>}
                    {s.h.distExp === "浅い" && <span style={{ color: C.gold, fontWeight: 700 }}>　距離経験浅</span>}
                  </div>
                </div>
                <div style={{ textAlign: "right" }}>
                  <div style={{ fontWeight: 900, fontSize: 16 }}>{s.score100}</div>
                  <button onClick={() => setShowWhy(showWhy === i ? null : i)} style={{ border: "none", background: "none", color: C.sky, fontSize: 11, cursor: "pointer", padding: 0 }}>{showWhy === i ? "閉じる" : "内訳"}</button>
                </div>
              </div>
              {showWhy === i && (
                <div style={{ marginTop: 8, paddingLeft: 30 }}>
                  {[["L1能力", s.layers.L1, eng.W.L1, C.turf], ["L2適性", s.layers.L2, eng.W.L2, C.sky], ["L3展開", s.layers.L3, eng.W.L3, C.gold], ["L4状態", s.layers.L4, eng.W.L4, C.dirt]].map(([lab, val, w, col]) => (
                    <div key={lab} style={{ display: "flex", alignItems: "center", gap: 8, marginBottom: 4 }}>
                      <span style={{ fontSize: 10, color: C.sub, width: 52 }}>{lab}</span>
                      <div style={{ flex: 1, height: 8, background: C.line, borderRadius: 4, position: "relative", overflow: "hidden" }}>
                        <div style={{ position: "absolute", left: "50%", top: 0, bottom: 0, width: 1, background: "#999" }} />
                        <div style={{ position: "absolute", left: val >= 0 ? "50%" : `${50 + val * 50}%`, width: `${Math.abs(val) * 50}%`, top: 0, bottom: 0, background: col }} />
                      </div>
                      <span style={{ fontSize: 10, color: C.sub, width: 56, textAlign: "right" }}>寄与{(val * w * 100 >= 0 ? "+" : "")}{(val * w * 100).toFixed(0)}</span>
                    </div>
                  ))}
                  {s.rising && s.rising.reasons.length > 0 && (
                    <div style={{ fontSize: 10, color: C.sky, marginTop: 6, paddingTop: 6, borderTop: `1px solid ${C.line}` }}>
                      ↑上がり馬補正 +{(s.rising.boost * 100).toFixed(0)}（{s.rising.reasons.join("・")}）
                    </div>
                  )}
                </div>
              )}
            </div>
          ))}
        </Card>
      </Collapse>

      <TrackerCard eng={eng} tickets={tickets} styleMode={styleMode} />

      <button onClick={onRestart} style={{ ...btnOutline(), marginTop: 10 }}>別のレースを予想</button>
    </div>
  );
}

/* ════════════════════ 数学的買い目エンジンの中核 ════════════════════
   方針: エンジンの単勝勝率 p(=s.p) を出発点に、
   ① Harvilleモデルで連勝式(馬連/3連複/3連単)の的中確率を推定
   ② JRA/NAR控除率を考慮した理論配当(オッズ)を確率から逆算
   ③ 期待値 EV = 確率 × 配当 を計算し、EV>閾値 のみ採用
   ④ 賭け金は分数ケリー基準(1/4ケリー)で配分
   これにより「人気でも妙味なし」を外し「過小評価」を拾える。 */

// 連勝式の控除率(払戻率の逆。JRA/NAR共通の概算)。馬連/ワイド/3連複/3連単で異なる。
const TAKEOUT = { tan: 0.20, fuku: 0.20, wide: 0.225, umaren: 0.225, sanrenpuku: 0.25, sanrentan: 0.275 };

// Harville: 単勝勝率 p から「i着→j着→k着」の確率を逐次条件付きで算出
function harvilleExacta(pi, pj) { // i→j (1着i,2着j)
  const denomJ = 1 - pi;
  if (denomJ <= 1e-9) return 0;
  return pi * (pj / denomJ);
}
function harvilleTrifecta(pi, pj, pk) { // i→j→k (1-2-3着固定)
  const dJ = 1 - pi; if (dJ <= 1e-9) return 0;
  const dK = 1 - pi - pj; if (dK <= 1e-9) return 0;
  return pi * (pj / dJ) * (pk / dK);
}
// 馬連(順不同2頭): i-j = P(i→j)+P(j→i)
function probUmaren(pi, pj) { return harvilleExacta(pi, pj) + harvilleExacta(pj, pi); }
// 3連複(順不同3頭): 6通りの3連単の和
function probSanrenpuku(pa, pb, pc) {
  const ps = [pa, pb, pc];
  const idx = [[0,1,2],[0,2,1],[1,0,2],[1,2,0],[2,0,1],[2,1,0]];
  return idx.reduce((s, [x,y,z]) => s + harvilleTrifecta(ps[x], ps[y], ps[z]), 0);
}
// ワイド(順不同2頭が共に3着内)の近似確率: 2頭がトップ3に入る確率。
//   厳密には全3着組合せの周辺化だが、ここでは「3頭目に全体から1頭」を周辺化して近似。
function probWide(pi, pj, allPs) {
  // P(i,jが1-2着) + P(i,jが1-3着で間に他) ... を簡便化:
  //   i,jの順不同2着内 + どちらかが3着のケースを、残り馬の確率で周辺化
  let p = probUmaren(pi, pj); // 1-2着で両方内
  allPs.forEach((pk, idx) => {
    if (pk.p === pi || pk.p === pj) return;
    // i,j,k の3頭が上位3着を占め、kが1〜3着のいずれか → i,jは残り2枠で3着内
    p += probSanrenpuku(pi, pj, pk.p) - 0; // 3連複確率はi,jが必ず3着内のケースを含む
  });
  return Math.min(p, 0.95);
}
// 確率から理論配当(オッズ)を逆算: payout = (1-控除率) / 確率
function fairOdds(prob, takeout) { return prob > 1e-9 ? (1 - takeout) / prob : 0; }
// 分数ケリー: 最適賭け割合 f = edge/(b) , b=オッズ-1, edge=p*b-(1-p)。係数で縮小。
function kellyFraction(p, odds, frac) {
  const b = odds - 1; if (b <= 0) return 0;
  const f = (p * b - (1 - p)) / b; // フルケリー
  return Math.max(0, f) * frac;
}
// 単勝勝率pを正規化して取り出す(scoredのs.pはsoftmax済み)
function normP(ranked) {
  const sum = ranked.reduce((s, x) => s + (x.p || 0), 0);
  return ranked.map((s) => ({ ...s, _p: sum > 0 ? s.p / sum : 1 / ranked.length }));
}

/* ════════════════════ 買い目: 堅実 ════════════════════
   複勝・ワイドで土台。的中率を取りにいく安全運転。 */
function buildKenjitsu(eng, budget) {
  const { ranked, advisory } = eng;
  const cap = Math.max(0, budget || 0);
  if (cap < 100 || ranked.length < 2) return { plan: [], total: 0, note: "金額が少ないか頭数が足りません（最低¥100）。" };
  const top = ranked.slice(0, Math.min(5, ranked.length));
  const axisPool = ranked.slice(0, Math.min(3, ranked.length));
  let a = axisPool[0];
  const favored = axisPool.filter((s) => s.h.odds > 0).sort((x, y) => x.h.odds - y.h.odds)[0];
  if (favored && favored.h.odds > 0 && favored.h.odds < 2.0) a = favored;
  const others = top.filter((s) => s.h.num !== a.h.num);
  const b = others[0], c = others[1], d = others[2];
  const plan = []; let note = "";
  const heavyFav = a.h.odds > 0 && a.h.odds < 2.0;
  const ironFav = a.h.odds > 0 && a.h.odds < 1.8;
  const axisWeak = eng.axisTrust === "低";
  const dn = (s) => s.h.num || s.h.draw;

  if (axisWeak && !heavyFav) {
    const targets = [b, c, d].filter(Boolean);
    const unit = round100(cap / (targets.length + 2));
    plan.push({ kind: "複勝", combo: `${dn(a)}`, stake: unit, hit: "中", color: C.turf, reason: "軸不安なので最小限" });
    targets.forEach((t) => plan.push({ kind: "ワイド", combo: `${dn(a)}-${dn(t)}`, stake: round100(unit * 0.8), hit: "中", color: C.turfLite, reason: "軸崩れ対策で手広く" }));
    if (b && c) plan.push({ kind: "ワイド", combo: `${dn(b)}-${dn(c)}`, stake: round100(unit * 0.7), hit: "中", color: C.turfLite, reason: "軸抜き保険" });
    note = "混戦は1頭固定を避け、ワイドを手広く。";
  } else if (heavyFav) {
    const baseRatio = ironFav ? 0.3 : 0.26;
    plan.push({ kind: "複勝", combo: `${dn(a)}`, stake: round100(cap * baseRatio), hit: "高", color: C.turf, reason: ironFav ? "鉄板軸でまず確保(勝率8割)" : "堅軸でまず確保" });
    [b, c, d].filter(Boolean).forEach((t) => {
      const edgeTag = (t.edge != null && t.edge > 0.015) ? `・妙味+${(t.edge * 100).toFixed(0)}` : "";
      plan.push({ kind: "ワイド", combo: `${dn(a)}-${dn(t)}`, stake: round100(cap * 0.23), hit: "中", color: C.turfLite, reason: `堅軸から相手広げ${edgeTag}` });
    });
    note = "堅軸を複勝で確保し、相手にワイドを広げる安全運転。";
  } else {
    const unit = round100(cap * 0.35);
    plan.push({ kind: "複勝", combo: `${dn(a)}`, stake: unit, hit: "高", color: C.turf, reason: "序列トップ" });
    if (b) plan.push({ kind: "ワイド", combo: `${dn(a)}-${dn(b)}`, stake: round100(cap * 0.3), hit: "中", color: C.turfLite, reason: "上位2頭" });
    if (c) plan.push({ kind: "ワイド", combo: `${dn(a)}-${dn(c)}`, stake: round100(cap * 0.22), hit: "中", color: C.turfLite, reason: "3番手保険" });
    note = "複勝で土台、ワイドで的中率を確保。";
  }
  let total = plan.reduce((s, t) => s + t.stake, 0);
  if (total > cap && total > 0) { const k = cap / total; plan.forEach((t) => t.stake = round100(t.stake * k)); total = plan.reduce((s, t) => s + t.stake, 0); }
  return { plan: plan.filter((t) => t.stake >= 100), total, note };
}

/* ════════════════════ 買い目: 中庸（数学的） ════════════════════
   馬連・3連複の的中確率をHarvilleで推定し、期待値の高い組を採用。
   軸は確率上位だが、相手選びは「確率×妙味」で過小評価馬を優先的に拾う。 */
function buildChuyo(eng, budget, width) {
  const { ranked } = eng;
  const cap = Math.max(0, budget || 0);
  if (cap < 300 || ranked.length < 4) return { plan: [], total: 0, note: "中庸は最低¥300・4頭以上が必要です。" };
  const dn = (s) => s.h.num || s.h.draw;
  const KELLY_FRAC = 0.25;
  // 相手幅: narrow=絞る(堅い読み) / std=標準 / wide=広げる(荒れる読み)
  const WIDTH = {
    narrow: { pool: 6, uma: 3, tri: 3, wd: 2, label: "狭め" },
    std:    { pool: 8, uma: 5, tri: 4, wd: 3, label: "標準" },
    wide:   { pool: 10, uma: 7, tri: 6, wd: 4, label: "広め" },
  }[width || "std"] || { pool: 8, uma: 5, tri: 4, wd: 3, label: "標準" };
  const pool = normP(ranked).slice(0, Math.min(WIDTH.pool, ranked.length));
  const a1 = pool[0];

  // 馬連候補: a1 と各相手。確率×理論配当でEV算出
  const umaCands = [];
  for (let j = 1; j < pool.length; j++) {
    const b = pool[j];
    const prob = probUmaren(a1._p, b._p);
    if (prob <= 1e-6) continue;
    const odds = fairOdds(prob, TAKEOUT.umaren);
    const edgeSum = (a1.edge || 0) + (b.edge || 0);
    const ev = (1 - TAKEOUT.umaren) * (1 + edgeSum * 2.0);
    umaCands.push({ b, prob, odds, ev, edgeSum, kelly: kellyFraction(prob, odds * (1 + edgeSum * 2), KELLY_FRAC) });
  }
  umaCands.sort((x, y) => y.prob - x.prob);

  // 3連複候補: 「軸1頭(a1)」から相手2頭の組み合わせ(ボックス的)に変更。
  //   従来は軸2頭(a1-a2)固定で、a2が飛ぶと総崩れだった(=今回の敗因)。
  //   軸はa1だけにし、相手は上位馬の総当たりペアにして2・3着の取りこぼしを減らす。
  const partners = pool.filter((s) => s._p !== a1._p); // a1以外の上位馬すべて
  const triCands = [];
  for (let x = 0; x < partners.length; x++)
    for (let y = x + 1; y < partners.length; y++) {
      const p = partners[x], q = partners[y];
      const prob = probSanrenpuku(a1._p, p._p, q._p);
      if (prob <= 1e-7) continue;
      const odds = fairOdds(prob, TAKEOUT.sanrenpuku);
      const edgeSum = (a1.edge || 0) + (p.edge || 0) + (q.edge || 0);
      triCands.push({ p, q, prob, odds, edgeSum });
    }
  triCands.sort((x, y) => y.prob - x.prob);

  const plan = [];
  // 資金配分: 馬連40% / 3連複30% / ワイド20% / 軸消し保険10%。
  //   1番人気が順当に勝つレースは配当が安いので、点数を絞るより的中範囲を広げる方が
  //   回収率に効く。相手を広く取り、ワイドで的中の土台を作る。
  const UMA_SHARE = 0.40, TRI_SHARE = 0.30, WIDE_SHARE = 0.20, HEDGE_SHARE = 0.10;

  // ── 馬連: 軸a1から相手5頭に流す(従来3点→5点に拡大) ──
  const umaPicks = umaCands.slice(0, WIDTH.uma);
  const umaPsum = umaPicks.reduce((s, c) => s + c.prob, 0);
  umaPicks.forEach((c, i) => {
    const w = umaPsum > 1e-12 ? c.prob / umaPsum : 1 / umaPicks.length;
    const stake = round100(cap * UMA_SHARE * w);
    if (stake < 100) return;
    plan.push({
      kind: "馬連", combo: `${dn(a1)}-${dn(c.b)}`, stake, hit: c.prob > 0.06 ? "中" : "低", color: C.gold,
      reason: i === 0 ? "本線(的中確率最大)" : (c.edgeSum > 0.02 ? "妙味狙い" : "相手広げ"),
      payoutHint: `理論${Math.round(c.odds)}倍 / 的中${(c.prob * 100).toFixed(1)}%`,
    });
  });

  // ── 3連複: 軸a1から相手ボックス流し(上位4点) ──
  const triPicks = triCands.slice(0, WIDTH.tri);
  const triPsum = triPicks.reduce((s, c) => s + c.prob, 0);
  triPicks.forEach((c) => {
    const w = triPsum > 1e-12 ? c.prob / triPsum : 1 / triPicks.length;
    const stake = round100(cap * TRI_SHARE * w);
    if (stake < 100) return;
    plan.push({
      kind: "3連複", combo: `${dn(a1)}-${dn(c.p)}-${dn(c.q)}`, stake, hit: "低", color: C.gold,
      reason: c.edgeSum > 0.02 ? "妙味狙い(過小評価絡み)" : "軸1頭ながし",
      payoutHint: `理論${Math.round(c.odds)}倍 / 的中${(c.prob * 100).toFixed(1)}%`,
    });
  });

  // ── ワイド: 軸a1から相手上位3頭。的中率の土台(馬連より当たりやすい) ──
  const widePicks = umaCands.slice(0, WIDTH.wd);
  const widePsum = widePicks.reduce((s, c) => s + c.prob, 0);
  widePicks.forEach((c, i) => {
    const w = widePsum > 1e-12 ? c.prob / widePsum : 1 / widePicks.length;
    const stake = round100(cap * WIDE_SHARE * w);
    if (stake < 100) return;
    plan.push({
      kind: "ワイド", combo: `${dn(a1)}-${dn(c.b)}`, stake, hit: c.prob > 0.06 ? "高" : "中", color: C.turfLite,
      reason: i === 0 ? "ワイド土台(的中率確保)" : "ワイド相手広げ",
      payoutHint: `的中目安 高め`,
    });
  });
  // ── 軸消し保険: 軸a1を含まない上位馬同士の馬連を最大2点 ──
  const others = partners.slice(0, 4);
  const hedgeCands = [];
  for (let x = 0; x < others.length; x++)
    for (let y = x + 1; y < others.length; y++) {
      const prob = probUmaren(others[x]._p, others[y]._p);
      if (prob <= 1e-6) continue;
      const odds = fairOdds(prob, TAKEOUT.umaren);
      hedgeCands.push({ p: others[x], q: others[y], prob, odds });
    }
  hedgeCands.sort((u, v) => v.prob - u.prob);
  const hedgePicks = hedgeCands.slice(0, 2);
  const hSum = hedgePicks.reduce((s, c) => s + c.prob, 0);
  hedgePicks.forEach((c) => {
    const w = hSum > 1e-9 ? c.prob / hSum : 1 / hedgePicks.length;
    const stake = round100(cap * HEDGE_SHARE * w);
    if (stake < 100) return;
    plan.push({
      kind: "馬連", combo: `${dn(c.p)}-${dn(c.q)}`, stake, hit: "低", color: C.sub,
      reason: "軸消し保険(軸が飛んだ時の受け)",
      payoutHint: `理論${Math.round(c.odds)}倍 / 的中${(c.prob * 100).toFixed(1)}%`,
    });
  });
  let total = plan.reduce((s, t) => s + t.stake, 0);
  if (total > cap && total > 0) { const k = cap / total; plan.forEach((t) => t.stake = round100(t.stake * k)); total = plan.reduce((s, t) => s + t.stake, 0); }
  const note = `軸【${dn(a1)}】1頭から相手を流す設計【相手幅:${WIDTH.label}】。馬連40%(相手5頭)・3連複30%(相手ボックス)・ワイド20%(的中率の土台)・軸消し保険10%。軸が合っても相手を外す事故を減らすため、的中範囲を優先。Harvilleで確率推定。`;
  return { plan: plan.filter((t) => t.stake >= 100), total, note };
}

/* ════════════════════ 買い目: 夢（数学的3連単） ════════════════════
   Harvilleで全3連単の的中確率を推定し、確率上位を採用。
   spread で広げ方を選択: "honsen"=本線重視(数点) / "std"=標準 / "wide"=広く。
   点数は固定せず、予算連動キャップと確率フィルタで動的に決まる。 */
function buildYume(eng, budget, spread) {
  const { ranked } = eng;
  const cap = Math.max(0, budget || 0);
  if (cap < 300 || ranked.length < 4) return { plan: [], total: 0, note: "夢は最低¥300・4頭以上が必要です。" };
  const dn = (s) => s.h.num || s.h.draw;
  const takeout = TAKEOUT.sanrentan;
  const mode = spread || "std";
  // 広げ方の設定: 本線の何%以上の確率を持つ組まで拾うか、点数上限の現実値
  const SPREAD = {
    honsen: { ratio: 0.25, cap: 8,  label: "本線重視" },   // 1強向け・数点に集中
    std:    { ratio: 0.12, cap: 18, label: "標準" },
    wide:   { ratio: 0.05, cap: 36, label: "広く" },       // 混戦・高配当狙い・多点数
  }[mode] || { ratio: 0.12, cap: 18, label: "標準" };

  // 候補は上位8頭(確率の薄い馬まで入れると点数が膨らむため)
  const pool = normP(ranked).slice(0, Math.min(8, ranked.length));
  // 全3連単順列を生成。配当はHarville理論配当(オッズ積はノイズが大きいため不使用、
  //   市場の妙味は確率側の edge で反映済み)。
  const cands = [];
  for (let i = 0; i < pool.length; i++)
    for (let j = 0; j < pool.length; j++)
      for (let k = 0; k < pool.length; k++) {
        if (i === j || j === k || i === k) continue;
        const a = pool[i], b = pool[j], c = pool[k];
        const prob = harvilleTrifecta(a._p, b._p, c._p);
        if (prob <= 1e-7) continue;
        const odds = fairOdds(prob, takeout);
        cands.push({ a, b, c, prob, odds });
      }
  if (!cands.length) return { plan: [], total: 0, note: "3連単の組合せが作れません。" };

  // ── 動的点数: 確率フィルタ(広げ方で可変)× 予算連動キャップ ──
  const byProb = [...cands].sort((a, b) => b.prob - a.prob);
  const budgetCap = Math.floor(cap / 100);          // ¥100×点数 が予算を超えない上限
  const topProb = byProb[0].prob;
  const meaningful = byProb.filter((c) => c.prob >= topProb * SPREAD.ratio);
  const maxPoints = Math.max(1, Math.min(budgetCap, SPREAD.cap, meaningful.length));
  const pool2 = meaningful.slice(0, maxPoints);
  // 配分は的中確率に比例(理論配当ではEVが横並びになるため、確率の高い点に厚く)。
  const pSum = pool2.reduce((s, c) => s + c.prob, 0);
  const plan = [];
  let bestPayout = 0, bestProb = 0;
  pool2.forEach((c, idx) => {
    const w = pSum > 1e-12 ? c.prob / pSum : 1 / pool2.length;
    let stake = round100(cap * w);
    if (stake < 100 && idx === 0) stake = 100; // 本線は最低¥100確保
    if (stake < 100) return;
    const payout = Math.round(stake * c.odds / 100) * 100;
    if (payout > bestPayout) { bestPayout = payout; bestProb = c.prob; }
    const label = idx === 0 ? "本線(的中確率最大)"
      : c.prob >= 0.02 ? "対抗(上位決着)"
      : "押さえ(高配当)";
    plan.push({
      kind: "3連単", combo: `${dn(c.a)}→${dn(c.b)}→${dn(c.c)}`,
      stake, hit: c.prob > 0.02 ? "中" : "低", color: C.red, reason: label,
      payoutHint: `理論${Math.round(c.odds)}倍 / 的中${(c.prob * 100).toFixed(2)}%`,
    });
  });
  let total = plan.reduce((s, t) => s + t.stake, 0);
  if (total > cap && total > 0) { const k = cap / total; plan.forEach((t) => t.stake = round100(t.stake * k)); total = plan.reduce((s, t) => s + t.stake, 0); }
  const finalPlan = plan.filter((t) => t.stake >= 100);
  const hitSum = pool2.reduce((s, c) => s + c.prob, 0);
  const note = `Harvilleで全3連単の的中確率を推定し確率上位を採用【広げ方:${SPREAD.label}】。点数は固定せず「予算÷¥100」と確率フィルタで動的決定。配分は確率比。採用${finalPlan.length}点の合計的中率は約${(hitSum*100).toFixed(0)}%。配当は理論値（実オッズ確定後に差し替えると精度向上）。`;
  return { plan: finalPlan, total, note, dream: bestPayout, dreamProb: bestProb, points: finalPlan.length };
}

// 概算払戻ヒント（複勝/ワイド/馬連/3連複の超ざっくり目安）
function payoutOf(horses, stake, kind) {
  if (!stake || stake < 100) return null;
  const odds = horses.map((s) => s.h.odds > 0 ? s.h.odds : 20);
  let est;
  if (kind === "umaren") est = (odds[0] * odds[1]) * 0.28;
  else if (kind === "sanrenpuku") est = (odds[0] * odds[1] * (odds[2] || 20)) * 0.06;
  else est = odds[0] * 0.8;
  const pay = Math.round(stake * est / 100) * 100;
  return pay >= 1000 ? `¥${pay.toLocaleString()}` : `¥${pay}`;
}

/* ════════════════════ 買い目の集約表示 ════════════════════
   個別の点(a-b, a-c…)を、軸流し/ボックスにまとめて買いやすく表示する。
   - 馬連で軸1頭が共通 → 「9 → 13,6,4 (軸流し)」
   - 3連複で軸2頭が共通 → 「9-13 → 6,4,1 (軸2頭流し)」
   - 3連単で軸2頭(1・2着固定)が共通 → 「9→13→6,4 (1・2着固定)」
   金額が全点同額なら「各¥100」、異なれば合計と内訳を出す。集約できない点はそのまま。 */
function aggregateTickets(plan) {
  const groups = [];
  const used = new Array(plan.length).fill(false);
  const numsOf = (combo) => combo.split(/[-→]/).map((s) => s.trim());

  for (let i = 0; i < plan.length; i++) {
    if (used[i]) continue;
    const t = plan[i];
    const sep = t.combo.includes("→") ? "→" : "-";
    const nums = numsOf(t.combo);

    // 軸キー: 3連単/3連複は先頭2頭、馬連/ワイドは先頭1頭を軸とみなす
    let axisCount = 0;
    if (t.kind === "3連単" || t.kind === "3連複") axisCount = 2;
    else if (t.kind === "馬連" || t.kind === "ワイド" || t.kind === "馬単") axisCount = 1;

    if (axisCount === 0 || nums.length <= axisCount) { groups.push({ single: t }); used[i] = true; continue; }

    const axis = nums.slice(0, axisCount).join(sep);
    const members = [{ idx: i, tail: nums.slice(axisCount).join(sep), stake: t.stake }];
    for (let j = i + 1; j < plan.length; j++) {
      if (used[j] || plan[j].kind !== t.kind) continue;
      const nj = numsOf(plan[j].combo);
      const sepj = plan[j].combo.includes("→") ? "→" : "-";
      if (sepj !== sep || nj.length !== nums.length) continue;
      if (nj.slice(0, axisCount).join(sep) === axis) {
        members.push({ idx: j, tail: nj.slice(axisCount).join(sep), stake: plan[j].stake });
        used[j] = true;
      }
    }
    used[i] = true;
    if (members.length === 1) { groups.push({ single: t }); continue; }

    // 流しとして集約
    const tails = members.map((m) => m.tail);
    const stakes = members.map((m) => m.stake);
    const allSame = stakes.every((s) => s === stakes[0]);
    const totalStake = stakes.reduce((s, x) => s + x, 0);
    const flowLabel = t.kind === "3連単" ? "1・2着固定流し" : axisCount === 2 ? "軸2頭流し" : "軸流し";
    groups.push({
      flow: true, kind: t.kind, color: t.color, axis, sep, tails,
      perStake: allSame ? stakes[0] : null, totalStake, count: members.length,
      reason: t.reason, flowLabel,
      items: members.map((m) => ({ tail: m.tail, stake: m.stake })),
    });
  }
  return groups;
}

/* ════════════════════ 収支・検証トラッカー ════════════════════
   レース結果(1〜3着の馬番)を入れると、現在の買い目と自動照合して的中を判定。
   的中した式別の配当(¥100あたり)を入れると払戻・回収率を計算し、記録を保存。
   同時にエンジン精度(勝ち馬の序列順位・1位指名の勝利)を蓄積する。
   記録は端末に永続保存(保存不可の環境ではセッション内のみ)。 */
function TrackerCard({ eng, tickets, styleMode }) {
  const [r1, setR1] = useState(""); const [r2, setR2] = useState(""); const [r3, setR3] = useState("");
  const [hits, setHits] = useState(null);
  const [pay, setPay] = useState({});
  const [records, setRecords] = useState([]);
  const [saved, setSaved] = useState(false);
  const [storeOk, setStoreOk] = useState(false);
  const [ioOpen, setIoOpen] = useState(false);
  const [ioText, setIoText] = useState("");
  const [ioMsg, setIoMsg] = useState("");

  useEffect(() => {
    try {
      const raw = localStorage.getItem("gk:records");
      if (raw) setRecords(JSON.parse(raw));
      setStoreOk(true);
    } catch (e) { setStoreOk(false); }
  }, []);

  if (!tickets || !tickets.plan || !tickets.plan.length) return null;
  const numsOf = (combo) => combo.split(/[-→]/).map((x) => parseInt(x.trim(), 10));

  const check = () => {
    const f = parseInt(r1, 10), s = parseInt(r2, 10), t = parseInt(r3, 10);
    if (!f || !s || !t) { setHits([]); return; }
    const top3 = [f, s, t];
    const out = [];
    tickets.plan.forEach((tk, idx) => {
      const ns = numsOf(tk.combo);
      let ok = false;
      if (tk.kind === "単勝") ok = ns[0] === f;
      else if (tk.kind === "複勝") ok = top3.includes(ns[0]);
      else if (tk.kind === "ワイド") ok = top3.includes(ns[0]) && top3.includes(ns[1]);
      else if (tk.kind === "馬連") ok = (ns[0] === f && ns[1] === s) || (ns[0] === s && ns[1] === f);
      else if (tk.kind === "馬単") ok = ns[0] === f && ns[1] === s;
      else if (tk.kind === "3連複") ok = [...ns].sort((a, b) => a - b).join("-") === [...top3].sort((a, b) => a - b).join("-");
      else if (tk.kind === "3連単") ok = ns[0] === f && ns[1] === s && ns[2] === t;
      if (ok) out.push({ idx, kind: tk.kind, combo: tk.combo, stake: tk.stake });
    });
    setHits(out); setSaved(false);
  };

  const returned = (hits || []).reduce((sum, h) => {
    const p = parseFloat(pay[h.idx]);
    return sum + (p > 0 ? Math.round(h.stake / 100 * p) : 0);
  }, 0);

  const save = async () => {
    const f = parseInt(r1, 10);
    const wIdx = eng.ranked.findIndex((x) => (x.h.num || x.h.draw) === f);
    const rec = {
      d: new Date().toISOString().slice(0, 10), course: eng.courseKey || "",
      style: styleMode, staked: tickets.total, returned,
      winRank: wIdx >= 0 ? wIdx + 1 : null,
      winP: wIdx >= 0 ? Math.round((eng.ranked[wIdx].p || 0) * 1000) / 10 : null,
    };
    const next = [...records, rec];
    setRecords(next); setSaved(true);
    try { localStorage.setItem("gk:records", JSON.stringify(next)); } catch (e) { /* 保存不可 */ }
  };

  const tot = records.reduce((a, r) => ({ s: a.s + (r.staked || 0), r: a.r + (r.returned || 0) }), { s: 0, r: 0 });
  const topWins = records.filter((r) => r.winRank === 1).length;
  const rankAvg = records.filter((r) => r.winRank).reduce((a, r, _, arr) => a + r.winRank / arr.length, 0);
  const inputStyle = { width: 54, padding: "8px 6px", borderRadius: 7, border: `1.5px solid ${C.line}`, fontSize: 15, fontWeight: 800, textAlign: "center" };

  return (
    <Card>
      <SectionTitle n="04" t="収支・検証トラッカー" />
      <div style={{ fontSize: 11, color: C.sub, marginBottom: 8, lineHeight: 1.5 }}>
        結果(1〜3着の馬番)を入れると買い目と自動照合。的中の配当を入れると収支を記録し、エンジン精度(勝ち馬をどの順位に置けたか)も蓄積します。
      </div>
      <div style={{ display: "flex", gap: 8, alignItems: "center", marginBottom: 10 }}>
        {[["1着", r1, setR1], ["2着", r2, setR2], ["3着", r3, setR3]].map(([lab, v, set]) => (
          <div key={lab} style={{ textAlign: "center" }}>
            <div style={{ fontSize: 10, color: C.sub, fontWeight: 700, marginBottom: 3 }}>{lab}</div>
            <input inputMode="numeric" value={v} onChange={(e) => set(e.target.value)} style={inputStyle} placeholder="馬番" />
          </div>
        ))}
        <button onClick={check} style={{ marginLeft: "auto", padding: "10px 16px", borderRadius: 8, border: "none", background: C.ink, color: "#fff", fontWeight: 800, fontSize: 13 }}>照合</button>
      </div>

      {hits !== null && (
        <div style={{ borderTop: `1px solid ${C.line}`, paddingTop: 8 }}>
          {hits.length === 0 ? (
            <div style={{ fontSize: 13, fontWeight: 800, color: C.red, marginBottom: 6 }}>的中なし（払戻¥0）</div>
          ) : (
            <div>
              <div style={{ fontSize: 12, fontWeight: 800, color: C.turf, marginBottom: 6 }}>{hits.length}点 的中！ 各配当(¥100あたり)を入力:</div>
              {hits.map((h) => (
                <div key={h.idx} style={{ display: "flex", alignItems: "center", gap: 8, padding: "5px 0" }}>
                  <span style={{ fontSize: 12, fontWeight: 700, flex: 1 }}>{h.kind} {h.combo}（¥{h.stake}）</span>
                  <input inputMode="numeric" value={pay[h.idx] || ""} onChange={(e) => setPay({ ...pay, [h.idx]: e.target.value })} style={{ ...inputStyle, width: 76 }} placeholder="配当" />
                  <span style={{ fontSize: 11, color: C.sub }}>円</span>
                </div>
              ))}
            </div>
          )}
          <div style={{ display: "flex", justifyContent: "space-between", alignItems: "center", marginTop: 8 }}>
            <div style={{ fontSize: 13 }}>
              投資 <b>¥{tickets.total.toLocaleString()}</b> ／ 払戻 <b style={{ color: returned >= tickets.total ? C.turf : C.red }}>¥{returned.toLocaleString()}</b>
              <span style={{ fontSize: 11, color: C.sub }}>（回収率{tickets.total > 0 ? Math.round(returned / tickets.total * 100) : 0}%）</span>
            </div>
            <button onClick={save} disabled={saved} style={{ padding: "8px 14px", borderRadius: 8, border: "none", background: saved ? C.line : C.gold, color: "#fff", fontWeight: 800, fontSize: 12 }}>{saved ? "保存済み" : "記録を保存"}</button>
          </div>
        </div>
      )}

      {records.length > 0 && (
        <div style={{ borderTop: `1px solid ${C.line}`, marginTop: 10, paddingTop: 8 }}>
          <div style={{ fontSize: 11, letterSpacing: 1.5, color: C.sub, fontWeight: 700, marginBottom: 4 }}>累計成績（{records.length}レース）</div>
          <div style={{ fontSize: 13, lineHeight: 1.7 }}>
            投資 ¥{tot.s.toLocaleString()} ／ 払戻 ¥{tot.r.toLocaleString()} ／ 回収率 <b style={{ color: tot.r >= tot.s ? C.turf : C.red }}>{tot.s > 0 ? Math.round(tot.r / tot.s * 100) : 0}%</b>
            <br />
            <span style={{ fontSize: 12, color: C.sub }}>エンジン精度: 1位指名の勝利 {topWins}/{records.length}回 ／ 勝ち馬の平均序列 {rankAvg > 0 ? rankAvg.toFixed(1) : "-"}位</span>
          </div>
          {!storeOk && <div style={{ fontSize: 10, color: C.sub, marginTop: 4 }}>※このブラウザでは保存が使えないため、記録は書き出しで保管してください。</div>}
        </div>
      )}

      {/* 記録の書き出し/読み込み: アーティファクト環境では保存が消える・
          バージョン更新で引き継がれないため、テキスト経由で確実に積み上げる */}
      <div style={{ borderTop: `1px solid ${C.line}`, marginTop: 10, paddingTop: 8 }}>
        <button onClick={() => { setIoOpen(!ioOpen); setIoText(JSON.stringify(records)); setIoMsg(""); }}
          style={{ padding: "7px 12px", borderRadius: 7, border: `1.5px solid ${C.line}`, background: "#fff", color: C.sub, fontWeight: 800, fontSize: 12 }}>
          {ioOpen ? "閉じる" : "記録の書き出し / 読み込み"}
        </button>
        {ioOpen && (
          <div style={{ marginTop: 8 }}>
            <div style={{ fontSize: 11, color: C.sub, lineHeight: 1.6, marginBottom: 6 }}>
              下のテキストが全記録です。<b>コピーしてメモ等に保管</b>してください。アプリを更新した時は、保管したテキストをここに貼り付けて「読み込む」を押すと記録が引き継がれます。
            </div>
            <textarea value={ioText} onChange={(e) => setIoText(e.target.value)} rows={4}
              style={{ width: "100%", boxSizing: "border-box", padding: 8, borderRadius: 7, border: `1.5px solid ${C.line}`, fontSize: 11, fontFamily: "monospace" }} />
            <div style={{ display: "flex", gap: 8, alignItems: "center", marginTop: 6 }}>
              <button onClick={async () => {
                try {
                  const parsed = JSON.parse(ioText);
                  if (!Array.isArray(parsed)) throw new Error("not array");
                  setRecords(parsed); setIoMsg(`${parsed.length}件を読み込みました`);
                  try { localStorage.setItem("gk:records", JSON.stringify(parsed)); } catch (e2) {}
                } catch (e) { setIoMsg("読み込み失敗: JSONの形式を確認してください"); }
              }} style={{ padding: "8px 14px", borderRadius: 7, border: "none", background: C.ink, color: "#fff", fontWeight: 800, fontSize: 12 }}>この内容を読み込む</button>
              {ioMsg && <span style={{ fontSize: 11, fontWeight: 700, color: ioMsg.includes("失敗") ? C.red : C.turf }}>{ioMsg}</span>}
            </div>
          </div>
        )}
      </div>
    </Card>
  );
}

/* ════════════════════ UI部品 ════════════════════ */
const Card = ({ children }) => <div style={{ background: C.card, border: `1px solid ${C.line}`, borderRadius: 12, padding: 16, marginBottom: 14 }}>{children}</div>;
const SectionTitle = ({ n, t }) => <div style={{ display: "flex", alignItems: "baseline", gap: 8, marginBottom: 12 }}><span style={{ fontFamily: "Georgia, serif", fontSize: 13, fontWeight: 700, color: C.turf }}>{n}</span><h2 style={{ margin: 0, fontSize: 16, fontWeight: 900, letterSpacing: -0.2 }}>{t}</h2></div>;
const Field = ({ label, children }) => <label style={{ display: "block" }}><span style={{ fontSize: 11, color: C.sub, fontWeight: 600 }}>{label}</span><div style={{ marginTop: 3 }}>{children}</div></label>;
const FactorGroup = ({ title, color, children }) => <div style={{ border: `1px solid ${C.line}`, borderRadius: 8, padding: 10, background: "#fff" }}><div style={{ fontSize: 11, fontWeight: 800, color, marginBottom: 8 }}>{title}</div><div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 8 }}>{children}</div></div>;
const Sel = ({ label, v, on }) => <label style={{ fontSize: 10, color: C.sub }}>{label}<select style={{ ...inp, marginTop: 2 }} value={v} onChange={(e) => on(+e.target.value)}>{[1, 2, 3, 4, 5].map((n) => <option key={n} value={n}>{n}</option>)}</select></label>;
const SelOpt = ({ label, v, opts, on }) => <label style={{ fontSize: 10, color: C.sub }}>{label}<select style={{ ...inp, marginTop: 2 }} value={v} onChange={(e) => on(e.target.value)}>{opts.map((o) => <option key={o}>{o}</option>)}</select></label>;
const NumF = ({ label, v, on, ph }) => <label style={{ fontSize: 10, color: C.sub }}>{label}<input style={{ ...inp, marginTop: 2 }} type="number" value={v || ""} placeholder={ph} onChange={(e) => on(e.target.value === "" ? 0 : +e.target.value)} /></label>;
const TxtF = ({ label, v, on }) => <label style={{ fontSize: 10, color: C.sub }}>{label}<input style={{ ...inp, marginTop: 2 }} value={v} onChange={(e) => on(e.target.value)} /></label>;
const Err = ({ msg }) => <div style={{ background: "#f6e3df", border: `1px solid ${C.red}`, color: C.red, borderRadius: 8, padding: "9px 12px", fontSize: 12.5, marginTop: 10, lineHeight: 1.5 }}>{msg}</div>;
const numBadge = (n) => ({ display: "inline-flex", alignItems: "center", justifyContent: "center", width: 26, height: 26, borderRadius: 5, fontWeight: 900, fontSize: 13, background: C.ink, color: "#fff", flexShrink: 0 });
// 枠番の慣習カラー(1枠白〜8枠桃)。文字色は地に応じて黒/白。
const WAKU_COLORS = {
  1: { bg: "#ffffff", fg: "#13140f", bd: "#cbc4b0" },
  2: { bg: "#13140f", fg: "#ffffff", bd: "#13140f" },
  3: { bg: "#a8392b", fg: "#ffffff", bd: "#a8392b" },
  4: { bg: "#3a6b8a", fg: "#ffffff", bd: "#3a6b8a" },
  5: { bg: "#e7c33a", fg: "#13140f", bd: "#c9a72e" },
  6: { bg: "#2f7d3f", fg: "#ffffff", bd: "#2f7d3f" },
  7: { bg: "#d98a3a", fg: "#ffffff", bd: "#d98a3a" },
  8: { bg: "#d98aa8", fg: "#13140f", bd: "#c97a98" },
};
// 枠-馬番を併記するバッジ。枠番は慣習カラーの小チップ、馬番は黒バッジ。
function WakuUmaBadge({ waku, uma }) {
  const w = WAKU_COLORS[waku] || { bg: "#9b958a", fg: "#fff", bd: "#9b958a" };
  return (
    <span style={{ display: "inline-flex", alignItems: "center", gap: 3, flexShrink: 0 }}>
      <span title="枠番" style={{ display: "inline-flex", alignItems: "center", justifyContent: "center", width: 20, height: 26, borderRadius: 4, fontWeight: 900, fontSize: 11, background: w.bg, color: w.fg, border: `1px solid ${w.bd}` }}>{waku || "-"}</span>
      <span title="馬番" style={{ display: "inline-flex", alignItems: "center", justifyContent: "center", width: 26, height: 26, borderRadius: 5, fontWeight: 900, fontSize: 13, background: C.ink, color: "#fff" }}>{uma || "-"}</span>
    </span>
  );
}
const inp = { width: "100%", padding: "8px 10px", border: `1px solid ${C.line}`, borderRadius: 7, fontSize: 14, background: "#fff", color: C.ink };
const btn = (bg) => ({ width: "100%", padding: "13px", border: "none", borderRadius: 9, background: bg, color: "#fff", fontWeight: 800, fontSize: 15, cursor: "pointer" });
const btnOutline = () => ({ width: "100%", padding: "12px", border: `1.5px solid ${C.ink}`, borderRadius: 9, background: "transparent", color: C.ink, fontWeight: 700, fontSize: 14, cursor: "pointer" });

/* 折りたたみセクション（根拠を隠して結論を優先） */
function Collapse({ title, children, defaultOpen = false, badge, badgeColor }) {
  const [open, setOpen] = useState(defaultOpen);
  return (
    <div style={{ marginBottom: 14 }}>
      <button onClick={() => setOpen(!open)} style={{
        width: "100%", display: "flex", alignItems: "center", justifyContent: "space-between",
        padding: "12px 14px", borderRadius: open ? "12px 12px 0 0" : 12, border: `1px solid ${C.line}`,
        background: C.card, cursor: "pointer", borderBottom: open ? "none" : `1px solid ${C.line}`,
      }}>
        <span style={{ display: "flex", alignItems: "center", gap: 8 }}>
          <span style={{ fontSize: 14, fontWeight: 800, color: C.ink }}>{title}</span>
          {badge && <span style={{ fontSize: 11, fontWeight: 800, color: "#fff", background: badgeColor, padding: "2px 8px", borderRadius: 5 }}>{badge}</span>}
        </span>
        <span style={{ fontSize: 12, color: C.sub }}>{open ? "閉じる ▲" : "開く ▼"}</span>
      </button>
      {open && <div style={{ border: `1px solid ${C.line}`, borderTop: "none", borderRadius: "0 0 12px 12px", padding: 12 }}>{children}</div>}
    </div>
  );
}

ReactDOM.createRoot(document.getElementById("root")).render(<App />);
</script>
</body>
</html>
