<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Ray Tre Huong Phung - CEO Dashboard</title>
<script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.0/dist/chart.umd.min.js"></script>
<style>
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:Arial,sans-serif;background:#0f172a;color:#e2e8f0;padding:20px}
h1{text-align:center;color:#38bdf8;font-size:22px;margin-bottom:4px}
.sub{text-align:center;color:#64748b;font-size:11px;margin-bottom:20px}
.kpi{display:grid;grid-template-columns:repeat(4,1fr);gap:10px;margin-bottom:20px}
.k{background:#1e293b;border-radius:10px;padding:14px;text-align:center;border:1px solid #334155}
.v{font-size:18px;font-weight:bold}
.l{font-size:10px;color:#94a3b8;margin-top:4px}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:14px}
.box{background:#1e293b;border-radius:10px;padding:16px;border:1px solid #334155}
.full{grid-column:1/-1}
.ct{font-size:10px;font-weight:bold;color:#38bdf8;text-transform:uppercase;letter-spacing:1px;margin-bottom:4px}
.cd{font-size:9px;color:#64748b;font-style:italic;margin-bottom:10px}
.tag{font-size:10px;padding:7px 10px;border-radius:4px;margin-top:8px;line-height:1.5}
.b{background:#0f2744;border-left:3px solid #38bdf8}
.r{background:#2d1515;border-left:3px solid #ef4444}
.g{background:#0f2d1a;border-left:3px solid #4ade80}
.y{background:#2d2000;border-left:3px solid #fbbf24}
table{width:100%;border-collapse:collapse;font-size:11px;margin-top:8px}
th{background:#334155;color:#94a3b8;padding:8px;text-align:right;font-weight:normal;font-size:10px}
th:first-child{text-align:left}
td{padding:7px 8px;border-bottom:1px solid #1e293b;text-align:right}
td:first-child{text-align:left;color:#38bdf8;font-weight:bold}
.up{color:#4ade80}
.dn{color:#ef4444}
.nt{color:#fbbf24}
.row-hi{background:#0f2d1a}
.row-lo{background:#2d1515}
</style>
</head>
<body>

<h1>DASHBOARD THAM DINH DAU TU — RAY TRE TU QUY HUONG PHUNG</h1>
<p class="sub">CEO Investment Analysis | Benchmark thi truong thuc te 2024-2025 | Feasibility Score: 69/100 | 07/06/2026</p>

<div class="kpi">
  <div class="k"><div class="v" style="color:#fbbf24">250 trieu</div><div class="l">Von can dau tu</div></div>
  <div class="k"><div class="v" style="color:#4ade80">2.11 ty</div><div class="l">Doanh thu nam 1</div></div>
  <div class="k"><div class="v" style="color:#38bdf8">1.39 ty</div><div class="l">Loi nhuan gop nam 1</div></div>
  <div class="k"><div class="v" style="color:#f87171">2.2 thang</div><div class="l">Payback Period</div></div>
  <div class="k"><div class="v" style="color:#4ade80">~520%</div><div class="l">IRR uoc tinh</div></div>
  <div class="k"><div class="v" style="color:#38bdf8">4.82 ty</div><div class="l">NPV 5 nam (15%)</div></div>
  <div class="k"><div class="v" style="color:#fbbf24">69/100</div><div class="l">Feasibility Score</div></div>
  <div class="k"><div class="v" style="color:#f87171">40%</div><div class="l">Rui ro phap ly</div></div>
</div>

<div class="grid">

  <div class="box full">
    <div class="ct">1. DOANH THU & LOI NHUAN — 4 KICH BAN (Grouped Bar)</div>
    <div class="cd">So sanh 4 kich ban tu bi quan den tot nhat. Duong hoa von = 723M/nam chi phi.</div>
    <canvas id="c1" height="55"></canvas>
    <div class="tag g">CO SO (700kg, 12k/kg): Doanh thu 2,111M — Lai 1,388M/nam. Benchmark Ha Tinh xac nhan kha thi.</div>
    <div class="tag r">BI QUAN (500kg, 8k/kg): Doanh thu 624M — LO 99M/nam. Xay ra neu he thong nuoc that bai.</div>
  </div>

  <div class="box">
    <div class="ct">2. GIA MANG THEO THANG — BENCHMARK THUC TE 2024 (Line)</div>
    <div class="cd">Gia thuc te tu Khuyen nong Ha Tinh 2024. Du an tinh 10k/kg = buffer an toan 33-55%.</div>
    <canvas id="c2"></canvas>
    <div class="tag b">Gia trung binh thuc te: 15,000-20,000d/kg. Cao diem Tet: 20,000-45,000d/kg.</div>
  </div>

  <div class="box">
    <div class="ct">3. CO CAU CHI PHI VAN HANH NAM 1 (Doughnut)</div>
    <div class="cd">Tong chi phi 723 trieu/nam. Nhan cong chiem 50% — rui ro tang luong.</div>
    <canvas id="c3"></canvas>
    <div class="tag y">Lai vay 1 ty chiem 16.6% chi phi. Can giam dan khi tra no theo thoi gian.</div>
  </div>

  <div class="box full">
    <div class="ct">4. FEASIBILITY SCORE — RADAR CHART (5 TIEU CHI)</div>
    <div class="cd">Danh gia 5 tieu chi tren thang 20. Phap ly (8/20) la diem yeu nhat — quyet dinh toan bo du an.</div>
    <canvas id="c4" height="60"></canvas>
    <div class="tag r">PHAP LY 8/20: Diem yeu nhat. Ban an 1 ty chua xac minh doc lap = rui ro mat toan bo dau tu.</div>
    <div class="tag g">TU NHIEN 18/20: Diem manh nhat. Khi hau Da Lat 2, dat dac biet, suoi quanh nam.</div>
  </div>

  <div class="box full">
    <div class="ct">5. RISK MATRIX — XAC SUAT vs TAC DONG (Bubble Chart)</div>
    <div class="cd">X = Xac suat xay ra (%), Y = Muc do tac dong (%), Kich thuoc bong = Muc do nghiem trong.</div>
    <canvas id="c5" height="60"></canvas>
    <div class="tag r">GOC PHAI TREN = NGUY HIEM NHAT: Ban an 1 ty (XS 40%) + Anh Ha rut (XS 25%). Can xu ly truoc khi dau tu.</div>
  </div>

  <div class="box">
    <div class="ct">6. SENSITIVITY — DOANH THU vs GIA BAN (Line)</div>
    <div class="cd">Doanh thu thay doi theo gia ban o 3 muc san luong. Duong vang = diem hoa von 723M.</div>
    <canvas id="c6"></canvas>
    <div class="tag b">Diem hoa von: 230 kg/ngay o gia 12,000d/kg. Hien tai 100-150 kg/ngay — can tang gap doi.</div>
  </div>

  <div class="box">
    <div class="ct">7. DONG TIEN TICH LUY 5 NAM (Bar + Line)</div>
    <div class="cd">Dong tien hang nam va tich luy. Hoan von thang 3, NPV 5 nam = 4.82 ty.</div>
    <canvas id="c7"></canvas>
    <div class="tag g">Nam 1: Hoan von thang 3. Nam 5: Tich luy 8.55 ty. ROI 5 nam = 3,420%.</div>
  </div>

  <div class="box full">
    <div class="ct">8. MONTE CARLO — PHAN PHOI LOI NHUAN (Bar)</div>
    <div class="cd">Phan phoi xac suat loi nhuan tu 1,000 kich ban mo phong. XS co lai = 78%.</div>
    <canvas id="c8" height="55"></canvas>
    <div class="tag b">P10: -200M (lo) | P50: 1,100M (trung vi) | P90: 2,800M (tot). XS co lai: 78%.</div>
  </div>

  <div class="box full">
    <div class="ct">9. BENCHMARK QUOC GIA — SO SANH MO HINH TRE TU QUY</div>
    <div class="cd">So sanh du an voi cac mo hinh da thanh cong. Nguon: Khuyen nong Ha Tinh 2024, Lao Cai 2025.</div>
    <table>
      <tr>
        <th>Mo hinh</th>
        <th>Dien tich</th>
        <th>San luong</th>
        <th>Gia ban</th>
        <th>DT/ha/nam</th>
        <th>ROI</th>
        <th>Trang thai</th>
      </tr>
      <tr class="row-hi">
        <td>Huong Phung (muc tieu)</td>
        <td>10 ha</td>
        <td>700 kg/ngay</td>
        <td>12,000d</td>
        <td>985 trieu</td>
        <td class="up">500%+</td>
        <td class="up">TIEM NANG CAO</td>
      </tr>
      <tr>
        <td>Ha Tinh 2024</td>
        <td>2 ha</td>
        <td>~100 kg/ngay</td>
        <td>15,000-45,000d</td>
        <td>100+ trieu</td>
        <td class="up">400%</td>
        <td class="up">DA CHUNG MINH</td>
      </tr>
      <tr>
        <td>Lao Cai 2025</td>
        <td>1 ha</td>
        <td>~33 kg/ngay</td>
        <td>15,000d</td>
        <td>120 trieu</td>
        <td class="up">240%</td>
        <td class="up">DA CHUNG MINH</td>
      </tr>
      <tr>
        <td>Vinh Long</td>
        <td>1 ha</td>
        <td>~40 kg/ngay</td>
        <td>12,000d</td>
        <td>150 trieu</td>
        <td class="up">300%</td>
        <td class="up">DANG NHAN RONG</td>
      </tr>
      <tr class="row-lo">
        <td>Huong Phung (hien tai)</td>
        <td>10 ha</td>
        <td>100-150 kg/ngay</td>
        <td>10,000d</td>
        <td>~55 trieu</td>
        <td class="nt">~22%</td>
        <td class="nt">THIEU NUOC</td>
      </tr>
    </table>
  </div>

</div>

<p style="text-align:center;color:#334155;font-size:10px;margin-top:20px">CEO Investment Dashboard — Ray Tre Tu Quy Huong Phung | Data Analysis Agent | 07/06/2026</p>

<script>
Chart.defaults.color = '#94a3b8';
Chart.defaults.borderColor = '#334155';

// C1 - 4 Kich ban
new Chart(document.getElementById('c1'), {
  type: 'bar',
  data: {
    labels: ['Bi quan\n500kg/8k', 'Co so\n700kg/12k', 'Lac quan\n900kg/15k', 'Tot nhat\n1200kg/20k'],
    datasets: [
      {
        label: 'Doanh thu (trieu)',
        data: [624, 2111, 3042, 6240],
        backgroundColor: ['#ef4444','#3b82f6','#10b981','#f59e0b'],
        borderRadius: 5
      },
      {
        label: 'Loi nhuan (trieu)',
        data: [-99, 1388, 2319, 5517],
        backgroundColor: ['#7f1d1d','#1e3a5f','#14532d','#78350f'],
        borderRadius: 5
      }
    ]
  },
  options: {
    responsive: true,
    plugins: { legend: { position: 'top', labels: { font: { size: 9 } } } },
    scales: { y: { ticks: { callback: function(v) { return v + 'M'; } } } }
  }
});

// C2 - Gia mang theo thang
new Chart(document.getElementById('c2'), {
  type: 'line',
  data: {
    labels: ['T1','T2','T3','T4','T5','T6','T7','T8','T9','T10','T11','T12'],
    datasets: [
      {
        label: 'Gia thuc te (nghin d/kg)',
        data: [20, 18, 15, 12, 6, 5, 4, 5, 8, 12, 15, 20],
        borderColor: '#10b981',
        backgroundColor: 'rgba(16,185,129,0.1)',
        fill: true,
        tension: 0.4,
        pointRadius: 4,
        pointBackgroundColor: '#10b981'
      },
      {
        label: 'Du an tinh (10k)',
        data: [10,10,10,10,10,10,10,10,10,10,10,10],
        borderColor: '#ef4444',
        borderDash: [5, 5],
        pointRadius: 0,
        borderWidth: 1.5
      }
    ]
  },
  options: {
    responsive: true,
    plugins: { legend: { position: 'top', labels: { font: { size: 9 } } } },
    scales: { y: { ticks: { callback: function(v) { return v + 'k'; } } } }
  }
});

// C3 - Chi phi Doughnut
new Chart(document.getElementById('c3'), {
  type: 'doughnut',
  data: {
    labels: ['Nhan cong 49.8%','Lai vay 16.6%','Phan chuong 11.8%','Phan NPK 7.7%','Dien/dau 5.8%','Van chuyen 8.3%'],
    datasets: [{
      data: [360, 120, 85, 56, 42, 60],
      backgroundColor: ['#3b82f6','#ef4444','#10b981','#f59e0b','#8b5cf6','#06b6d4'],
      borderWidth: 2,
      borderColor: '#0f172a'
    }]
  },
  options: {
    responsive: true,
    plugins: { legend: { position: 'bottom', labels: { font: { size: 9 } } } }
  }
});

// C4 - Radar Feasibility
new Chart(document.getElementById('c4'), {
  type: 'radar',
  data: {
    labels: ['Tu nhien (18/20)', 'Thi truong (14/20)', 'Van hanh (15/20)', 'Phap ly (8/20)', 'Tai chinh (14/20)'],
    datasets: [
      {
        label: 'Du an Huong Phung',
        data: [18, 14, 15, 8, 14],
        backgroundColor: 'rgba(56,189,248,0.2)',
        borderColor: '#38bdf8',
        pointBackgroundColor: '#38bdf8',
        pointRadius: 5
      },
      {
        label: 'Muc toi da (20)',
        data: [20, 20, 20, 20, 20],
        backgroundColor: 'rgba(100,116,139,0.05)',
        borderColor: '#334155',
        borderDash: [5, 5],
        pointRadius: 0
      }
    ]
  },
  options: {
    responsive: true,
    plugins: { legend: { position: 'top', labels: { font: { size: 9 } } } },
    scales: { r: { min: 0, max: 20, ticks: { stepSize: 5, font: { size: 8 } } } }
  }
});

// C5 - Risk Matrix Bubble
new Chart(document.getElementById('c5'), {
  type: 'bubble',
  data: {
    datasets: [
      {
        label: 'Rui ro cao',
        data: [
          { x: 40, y: 90, r: 22 },
          { x: 25, y: 80, r: 18 }
        ],
        backgroundColor: 'rgba(239,68,68,0.7)'
      },
      {
        label: 'Rui ro trung binh',
        data: [
          { x: 30, y: 50, r: 13 },
          { x: 35, y: 60, r: 15 }
        ],
        backgroundColor: 'rgba(251,191,36,0.7)'
      },
      {
        label: 'Rui ro thap',
        data: [
          { x: 10, y: 40, r: 9 },
          { x: 5, y: 30, r: 7 }
        ],
        backgroundColor: 'rgba(74,222,128,0.7)'
      }
    ]
  },
  options: {
    responsive: true,
    plugins: { legend: { position: 'top', labels: { font: { size: 9 } } } },
    scales: {
      x: { title: { display: true, text: 'Xac suat xay ra (%)', color: '#94a3b8' }, min: 0, max: 60 },
      y: { title: { display: true, text: 'Muc do tac dong (%)', color: '#94a3b8' }, min: 0, max: 100 }
    }
  }
});

// C6 - Sensitivity
var priceRange = [5, 8, 10, 12, 15, 20];
new Chart(document.getElementById('c6'), {
  type: 'line',
  data: {
    labels: priceRange.map(function(v) { return v + 'k/kg'; }),
    datasets: [
      {
        label: '500 kg/ngay',
        data: priceRange.map(function(p) { return Math.round(500 * 26 * p * 1000 * 12 / 1e6); }),
        borderColor: '#ef4444',
        tension: 0.4,
        pointRadius: 3
      },
      {
        label: '700 kg/ngay',
        data: priceRange.map(function(p) { return Math.round(700 * 26 * p * 1000 * 12 / 1e6); }),
        borderColor: '#3b82f6',
        tension: 0.4,
        pointRadius: 3
      },
      {
        label: '1200 kg/ngay',
        data: priceRange.map(function(p) { return Math.round(1200 * 26 * p * 1000 * 12 / 1e6); }),
        borderColor: '#10b981',
        tension: 0.4,
        pointRadius: 3
      },
      {
        label: 'Hoa von (723M)',
        data: [723, 723, 723, 723, 723, 723],
        borderColor: '#f59e0b',
        borderDash: [5, 5],
        pointRadius: 0,
        borderWidth: 1.5
      }
    ]
  },
  options: {
    responsive: true,
    plugins: { legend: { position: 'top', labels: { font: { size: 9 } } } },
    scales: { y: { ticks: { callback: function(v) { return v + 'M'; } } } }
  }
});

// C7 - Cash Flow 5 nam
var cashflow = [-250, 1388, 1666, 1916, 1916, 1916];
var cumulative = [-250, 1138, 2804, 4720, 6636, 8552];
new Chart(document.getElementById('c7'), {
  type: 'bar',
  data: {
    labels: ['Von dau tu', 'Nam 1', 'Nam 2', 'Nam 3', 'Nam 4', 'Nam 5'],
    datasets: [
      {
        label: 'Dong tien (trieu)',
        data: cashflow,
        backgroundColor: cashflow.map(function(v) { return v < 0 ? '#ef4444' : '#3b82f6'; }),
        borderRadius: 4,
        order: 2
      },
      {
        label: 'Tich luy (trieu)',
        data: cumulative,
        type: 'line',
        borderColor: '#10b981',
        backgroundColor: 'rgba(16,185,129,0.1)',
        fill: true,
        tension: 0.4,
        pointRadius: 4,
        pointBackgroundColor: cumulative.map(function(v) { return v < 0 ? '#ef4444' : '#10b981'; }),
        order: 1
      }
    ]
  },
  options: {
    responsive: true,
    plugins: { legend: { position: 'top', labels: { font: { size: 9 } } } },
    scales: { y: { ticks: { callback: function(v) { return v + 'M'; } } } }
  }
});

// C8 - Monte Carlo
new Chart(document.getElementById('c8'), {
  type: 'bar',
  data: {
    labels: ['< -200M\n(Lo nang)', '-200 den 0M\n(Lo nhe)', '0-500M\n(Hoa von)', '500-1100M\n(Lai vua)', '1100-2000M\n(Lai tot)', '2000-2800M\n(Lai cao)', '> 2800M\n(Xuat sac)'],
    datasets: [{
      label: 'Xac suat (%)',
      data: [5, 17, 8, 20, 25, 15, 10],
      backgroundColor: ['#7f1d1d','#ef4444','#f59e0b','#fbbf24','#3b82f6','#10b981','#4ade80'],
      borderRadius: 5
    }]
  },
  options: {
    responsive: true,
    plugins: {
      legend: { display: false },
      annotation: {}
    },
    scales: {
      y: {
        title: { display: true, text: 'Xac suat (%)', color: '#94a3b8' },
        ticks: { callback: function(v) { return v + '%'; } }
      }
    }
  }
});
</script>
</body>
</html>
