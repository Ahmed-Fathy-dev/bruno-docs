<div dir="rtl">

# تصور الـ Response

## الـ Visualize Tab

Bruno بيوفر تاب **Visualize** جنب الـ Preview والـ Raw. بتستخدمه لتحويل الـ response لـ chart أو جدول مرئي.

---

## مثال: رسم Chart

```javascript
// post-response script
const body = res.getBody();

// بيانات من API
const users = body.data;

// إعداد الـ chart data
const chartData = users.map(user => ({
  label: user.name,
  value: user.id
}));

// إرسال للـ Visualize tab
bru.setVisualizer(`
  <html>
  <head>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
  </head>
  <body>
    <canvas id="myChart" width="400" height="200"></canvas>
    <script>
      const ctx = document.getElementById('myChart').getContext('2d');
      new Chart(ctx, {
        type: 'bar',
        data: {
          labels: ${JSON.stringify(chartData.map(d => d.label))},
          datasets: [{
            label: 'User IDs',
            data: ${JSON.stringify(chartData.map(d => d.value))},
            backgroundColor: 'rgba(54, 162, 235, 0.2)',
            borderColor: 'rgba(54, 162, 235, 1)',
            borderWidth: 1
          }]
        }
      });
    </script>
  </body>
  </html>
`);
```

---

## مثال: جدول مخصص

```javascript
// post-response script
const body = res.getBody();
const posts = body;

const rows = posts.slice(0, 10).map(post =>
  `<tr>
    <td>${post.id}</td>
    <td>${post.title}</td>
    <td>${post.body.substring(0, 50)}...</td>
  </tr>`
).join('');

bru.setVisualizer(`
  <style>
    table { border-collapse: collapse; width: 100%; font-family: Arial; }
    th, td { border: 1px solid #ddd; padding: 8px; text-align: left; }
    th { background-color: #4CAF50; color: white; }
    tr:nth-child(even) { background-color: #f2f2f2; }
  </style>
  <table>
    <tr><th>ID</th><th>Title</th><th>Preview</th></tr>
    ${rows}
  </table>
`);
```

---

## مثال عملي: JSONPlaceholder Posts

```
get {
  url: https://jsonplaceholder.typicode.com/posts
}

script:post-response {
  const posts = res.getBody();

  const rows = posts.slice(0, 5).map(p =>
    `<tr style="border-bottom:1px solid #eee">
      <td style="padding:8px;color:#666">${p.id}</td>
      <td style="padding:8px;font-weight:bold">${p.title}</td>
      <td style="padding:8px;color:#888">${p.body.substring(0, 60)}...</td>
    </tr>`
  ).join('');

  bru.setVisualizer(`
    <div style="font-family:sans-serif;padding:16px">
      <h2 style="color:#333">📋 Latest Posts (${posts.length} total)</h2>
      <table style="width:100%;border-collapse:collapse">
        <tr style="background:#f0f0f0">
          <th style="padding:8px;text-align:left">ID</th>
          <th style="padding:8px;text-align:left">Title</th>
          <th style="padding:8px;text-align:left">Preview</th>
        </tr>
        ${rows}
      </table>
    </div>
  `);
}
```

---

## فايدته إيه؟

- تقديم demos للـ API بشكل مرئي
- مقارنة responses بين environments مختلفة
- توثيق API responses بشكل واضح

---

← [الفصل 18 - Debugging](../18-debugging/03-troubleshooting.md) | [OpenCollection YAML](02-opencollection-yaml.md) →

</div>
