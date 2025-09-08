# trading-plan
<!doctype html>
<html lang="id">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>Trading Plan Helper</title>
  <style>
    body{font-family:system-ui,-apple-system,Segoe UI,Roboto,Arial,sans-serif;margin:16px;line-height:1.35}
    h1{font-size:1.25rem;margin:0 0 12px}
    .card{border:1px solid #ddd;border-radius:12px;padding:14px;margin-bottom:14px}
    label{display:block;font-size:.9rem;margin:.5rem 0 .25rem}
    input,textarea,select,button{width:100%;padding:10px;border:1px solid #ccc;border-radius:10px}
    .row{display:flex;gap:10px}
    .row>div{flex:1}
    .pill{display:inline-block;border:1px solid #ccc;border-radius:999px;padding:6px 10px;margin:4px 6px 0 0;cursor:pointer;user-select:none}
    .chips{margin-top:6px}
    .muted{opacity:.75;font-size:.85rem}
    .grid{display:grid;grid-template-columns:1fr 1fr;gap:10px}
    .btn{cursor:pointer}
    .footer{margin-top:20px;font-size:.8rem;opacity:.7}
  </style>
</head>
<body>
  <h1>📊 Trading Plan Helper (XAUUSD)</h1>

  <div class="card">
    <div class="row">
      <div>
        <label>Modal (USD)</label>
        <input id="balance" type="number" inputmode="decimal" placeholder="contoh: 1000">
      </div>
      <div>
        <label>Risiko per trade (%)</label>
        <input id="riskPct" type="number" inputmode="decimal" placeholder="contoh: 1">
      </div>
    </div>

    <div class="row">
      <div>
        <label>Entry Price</label>
        <input id="entry" type="number" inputmode="decimal" placeholder="mis: 1945.20">
      </div>
      <div>
        <label>Stop Loss Price</label>
        <input id="stop" type="number" inputmode="decimal" placeholder="mis: 1935.20">
      </div>
    </div>

    <div class="row">
      <div>
        <label>Take Profit Price</label>
        <input id="tp" type="number" inputmode="decimal" placeholder="opsional">
      </div>
      <div>
        <label>Ukuran 1 lot (unit)</label>
        <input id="lotUnits" type="number" inputmode="decimal" value="100" />
        <div class="muted">Contoh XAUUSD sering 1 lot ≈ 100 oz (cek broker kamu)</div>
      </div>
    </div>

    <button class="btn" id="calc">Hitung Position Size</button>
    <div id="out" class="muted" style="margin-top:8px"></div>
  </div>

  <div class="card">
    <label>Bias & Skenario Cepat</label>
    <div class="chips">
      <span class="pill" data-plan="SELL di bawah 1950–1960; SL > 1965; TP 1920/1900">SELL di bawah 1950–60</span>
      <span class="pill" data-plan="BUY jika daily/H4 close di atas 1960; SL < 1945; TP 1985–2000">BUY di atas 1960</span>
      <span class="pill" data-plan="Tunggu 15–30 menit pasca news; konfirmasi candle H1/H4">Tunggu pasca news</span>
      <span class="pill" data-plan="Risiko 1%–2% per trade; max 3 posisi; stop wajib">Risk disiplin</span>
    </div>
    <label style="margin-top:.75rem">Catatan Rencana</label>
    <textarea id="notes" rows="5" placeholder="Tulis rencana entry, alasan, level SR, dll."></textarea>
    <div class="grid" style="margin-top:10px">
      <button id="savePlan" class="btn">💾 Simpan Rencana</button>
      <button id="clearPlan" class="btn">🗑️ Hapus</button>
    </div>
  </div>

  <div class="card">
    <label>Tombol Pencatatan (journal cepat)</label>
    <div class="grid">
      <button id="markBuy" class="btn">✅ Tandai rencana BUY</button>
      <button id="markSell" class="btn">✅ Tandai rencana SELL</button>
    </div>
    <div id="journal" class="muted" style="margin-top:8px"></div>
  </div>

  <div class="footer">
    Catatan: kalkulator “unit” bersifat umum = (modal×risiko%) ÷ (|entry−stop|). Konversi ke lot tergantung spesifikasi broker (contoh XAUUSD 1 lot ≈ 100 oz).
  </div>

  <script>
    const $ = id => document.getElementById(id);
    const fmt = n => isFinite(n) ? new Intl.NumberFormat('id-ID', {maximumFractionDigits: 4}).format(n) : '-';

    // Load saved
    (() => {
      const saved = JSON.parse(localStorage.getItem('tp-helper')||'{}');
      ['balance','riskPct','entry','stop','tp','lotUnits','notes'].forEach(k=>{
        if(saved[k]!==undefined) $(k).value = saved[k];
      });
      $('journal').textContent = saved.journal || '';
    })();

    function saveAll(extra={}){
      const data = {
        balance:$('balance').value,
        riskPct:$('riskPct').value,
        entry:$('entry').value,
        stop:$('stop').value,
        tp:$('tp').value,
        lotUnits:$('lotUnits').value,
        notes:$('notes').value,
        journal:$('journal').textContent,
        ...extra
      };
      localStorage.setItem('tp-helper', JSON.stringify(data));
    }

    document.querySelectorAll('.pill').forEach(p=>{
      p.addEventListener('click', ()=>{
        const t = p.getAttribute('data-plan');
        $('notes').value = (($('notes').value||'') + ( $('notes').value?'\n':'') + '• ' + t).trim();
        saveAll();
      });
    });

    $('savePlan').onclick = ()=>{ saveAll(); alert('Rencana disimpan di perangkat ini.'); }
    $('clearPlan').onclick = ()=>{
      if(confirm('Hapus catatan rencana?')){
        $('notes').value=''; saveAll();
      }
    }

    $('markBuy').onclick = ()=>{ mark('BUY')}
    $('markSell').onclick = ()=>{ mark('SELL')}
    function mark(side){
      const now = new Date();
      const line = `${now.toLocaleString()} — ${side} @ ${$('entry').value||'-'} (SL ${$('stop').value||'-'}, TP ${$('tp').value||'-'})`;
      const cur = $('journal').textContent;
      $('journal').textContent = (cur?cur+'\n':'') + line;
      saveAll();
    }

    $('calc').onclick = ()=>{
      const bal = parseFloat($('balance').value);
      const riskPct = parseFloat($('riskPct').value);
      const entry = parseFloat($('entry').value);
      const stop = parseFloat($('stop').value);
      const lotUnits = parseFloat($('lotUnits').value || 100);

      if([bal,riskPct,entry,stop,lotUnits].some(v=>!isFinite(v))){
        $('out').textContent = 'Lengkapi input terlebih dahulu.';
        return;
      }
      const riskMoney = bal * (riskPct/100);
      const perUnitRisk = Math.abs(entry - stop); // USD per unit
      if(perUnitRisk===0){ $('out').textContent='Entry dan Stop tidak boleh sama.'; return; }

      const units = riskMoney / perUnitRisk; // unit (oz untuk XAUUSD bila 1 unit = 1 oz)
      const lots = units / lotUnits;

      let txt = `Risiko uang: $${fmt(riskMoney)} | Per-unit risk: ${fmt(perUnitRisk)}\n`+
                `Ukuran posisi: ${fmt(units)} unit ≈ ${fmt(lots)} lot (dengan 1 lot = ${fmt(lotUnits)} unit)`;
      $('out').textContent = txt;
      saveAll({calcResult:txt});
    }
  </script>
</body>
</html>
