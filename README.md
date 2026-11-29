{
  "rules": {
    "rooms": { "$code": { ".read": "auth != null", ".write": "auth != null" } },
    "chats": { "$code": { ".read": "auth != null", ".write": "auth != null" } },
    "secrets": {
      "$code": {
        "meta": { ".read": "root.child('rooms/'+$code+'/host').val() === auth.uid", ".write": "auth != null" },
        "$uid": { ".read": "auth != null && auth.uid === $uid", ".write": "auth != null" }
      }
    }
  }
}
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>برا السالفة</title>
<link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;700;900&display=swap" rel="stylesheet">
<script src="https://www.gstatic.com/firebasejs/10.12.0/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.12.0/firebase-auth-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.12.0/firebase-database-compat.js"></script>
<style>
:root{--bg:#0b0b1a;--card:#14142b;--neon:#00f5ff;--pink:#ff2e88;--green:#39ff14;--text:#eef;--muted:#8a8ab0}
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:'Cairo',sans-serif;background:radial-gradient(circle at top,#1a1a40,var(--bg));color:var(--text);min-height:100vh;display:flex;justify-content:center;padding:16px;overflow-x:hidden}
.app{width:100%;max-width:480px}
.screen{display:none}
.screen.active{display:block;animation:fade .4s}
@keyframes fade{from{opacity:0;transform:translateY(12px)}to{opacity:1;transform:none}}
h1{text-align:center;font-weight:900;color:var(--neon);text-shadow:0 0 12px var(--neon);margin:10px 0 20px;font-size:2rem}
h2{color:var(--pink);margin-bottom:12px}
.card{background:var(--card);border:1px solid #2a2a55;border-radius:18px;padding:16px;margin-bottom:14px;box-shadow:0 0 18px rgba(0,245,255
