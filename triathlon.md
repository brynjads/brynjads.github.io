---
layout: page
title: Triathlon
permalink: /triathlon/
---

<a href="/ironman-stats/" style="display:block;background:#f4d3da;color:#3a1a20;text-decoration:none;border-radius:20px 60px 20px 20px;padding:1.4rem 1.6rem;margin:0 0 2rem">
  <span style="display:block;font-size:.75rem;font-weight:700;letter-spacing:.08em;text-transform:uppercase;color:#6b1523">Interactive dashboard</span>
  <strong style="display:block;font-size:1.4rem;color:#6b1523;margin:.2rem 0 .4rem">Ironman Race Explorer</strong>
  Compare every full-distance Ironman since 2010 by best or average swim, bike, run and overall times, for men, women or everyone.
  <span style="display:block;margin-top:.8rem;font-weight:700;color:#6b1523">Open the dashboard →</span>
</a>

<a href="/him-stats/" style="display:block;background:#6b1523;color:#f4d3da;text-decoration:none;border-radius:60px 20px 20px 20px;padding:1.4rem 1.6rem;margin:0 0 2rem">
  <span style="display:block;font-size:.75rem;font-weight:700;letter-spacing:.08em;text-transform:uppercase;color:#fae8ec">Interactive dashboard</span>
  <strong style="display:block;font-size:1.4rem;color:#fae8ec;margin:.2rem 0 .4rem">Ironman 70.3 Race Explorer</strong>
  The same comparisons for every half-distance Ironman 70.3 since 2010.
  <span style="display:block;margin-top:.8rem;font-weight:700;color:#fae8ec">Open the dashboard →</span>
</a>

## My Triathlon Database

<div id="triathlon-table">Loading...</div>

<script>
fetch('/data/all_combined.tsv')
  .then(res => res.text())
  .then(tsv => {
    const rows = tsv.trim().split('\n').map(r => r.split('\t'));
    const headers = rows[0];
    const data = rows.slice(1);

    let html = '<table><thead><tr>';
    headers.forEach(h => html += `<th>${h}</th>`);
    html += '</tr></thead><tbody>';
    data.forEach(row => {
      html += '<tr>';
      row.forEach(cell => html += `<td>${cell}</td>`);
      html += '</tr>';
    });
    html += '</tbody></table>';

    document.getElementById('triathlon-table').innerHTML = html;
  });
</script>
