<!DOCTYPE html>
<html lang="ar">
<head>
  <meta charset="UTF-8">
  <title>نافِس - تسجيل الدخول</title>
  <style>
    body { font-family: 'Tahoma'; direction: rtl; background: #f0f0f0; text-align: center; }
    .container { background: white; margin: 50px auto; padding: 30px; border-radius: 10px; width: 80%; box-shadow: 0 0 10px #ccc; }
    input, button { margin: 10px; padding: 10px; width: 60%; border-radius: 5px; border: 1px solid #ccc; }
    button { background: #006400; color: white; border: none; cursor: pointer; }
  </style>
</head>
<body>
  <div class="container">
    <h1>🎯 نافِس - تسجيل الدخول</h1>
    <input type="text" id="studentName" placeholder="الاسم الرباعي">
    <input type="text" id="studentGrade" placeholder="الصف">
    <br>
    <button onclick="login()">دخول</button>
  </div>

  <script>
    function login() {
      const name = document.getElementById('studentName').value;
      const grade = document.getElementById('studentGrade').value;
      if (name && grade) {
        localStorage.setItem('studentName', name);
        localStorage.setItem('studentGrade', grade);
        window.location.href = 'dashboard.html'; // صفحة لوحة الطالب
      } else {
        alert('يرجى إدخال الاسم والصف');
      }
    }
  </script>
</body>
</html>
