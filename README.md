
<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>OUR UNIVERSE ❤️</title>
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<style>
*{box-sizing:border-box}
body{
 margin:0;min-height:100vh;background:#090609;color:white;
 font-family:Arial,sans-serif;display:flex;justify-content:center;
 align-items:center;padding:20px;
}
.container{width:100%;max-width:430px;text-align:center}
h1{font-size:38px;letter-spacing:5px;color:#ed315c}
.subtitle{color:#bbaab3;margin-bottom:35px}
.panel{background:#180e17;padding:28px;border:1px solid #492032;border-radius:20px}
input{width:100%;padding:15px;margin:9px 0;background:#100b10;
 border:1px solid #583044;border-radius:10px;color:white;font-size:15px}
button{width:100%;padding:15px;margin-top:12px;border:0;
 border-radius:10px;background:#a91f49;color:white;font-size:16px;
 font-weight:bold;cursor:pointer}
button:hover{background:#d32b5b}
.secondary{background:#30202c}
.hidden{display:none}
#message{font-size:14px;color:#ff9bb5;margin-top:15px}
.heart{font-size:38px;margin-bottom:12px}
.cards{display:grid;grid-template-columns:1fr 1fr;gap:12px;margin-top:25px}
.card{background:#20111d;border:1px solid #593044;padding:23px 10px;
 border-radius:15px;cursor:pointer}
.card span{font-size:27px}
.card h3{font-size:14px}
.email{color:#d99aaf;font-size:13px;overflow-wrap:anywhere}
</style>
</head>
<body>
<div class="container">

<div id="auth">
 <div class="heart">❤️</div>
 <h1>OUR UNIVERSE</h1>
 <p class="subtitle">Two souls. One universe.</p>

 <div class="panel">
  <h2 id="formTitle">Evrenimize hoş geldin</h2>
  <input id="email" type="email" placeholder="E-posta adresin">
  <input id="password" type="password" placeholder="Şifren">
  <button onclick="login()">Giriş Yap</button>
  <button class="secondary" onclick="register()">Hesap Oluştur</button>
  <p id="message"></p>
 </div>
</div>

<div id="home" class="hidden">
 <div class="heart">🌌</div>
 <h1>OUR UNIVERSE</h1>
 <p>Evrenimize hoş geldin ❤️</p>
 <p class="email" id="userEmail"></p>

 <div class="cards">
  <div class="card" onclick="feature('Bizim Evrenimiz')">
   <span>🌍</span><h3>Bizim Evrenimiz</h3>
  </div>
  <div class="card" onclick="feature('Gelecekten Mesaj')">
   <span>💌</span><h3>Gelecekten Mesaj</h3>
  </div>
  <div class="card" onclick="feature('Bizim Sinemamız')">
   <span>🎬</span><h3>Bizim Sinemamız</h3>
  </div>
  <div class="card" onclick="feature('Ortak Alanımız')">
   <span>❤️</span><h3>Ortak Alanımız</h3>
  </div>
 </div>
 <p id="featureMessage"></p>
 <button class="secondary" onclick="logout()">Çıkış Yap</button>
</div>

</div>

<script>
const SUPABASE_URL = "https://omlnhpaalczftvjsruzm.supabase.co";
const SUPABASE_KEY = "sb_publishable_0tTGCcKSlWeOTfA6cFYhIw_Sl4arj_Y";

const db = window.supabase.createClient(SUPABASE_URL, SUPABASE_KEY);

function showMessage(text){
 document.getElementById("message").textContent=text;
}

async function register(){
 const email=document.getElementById("email").value.trim();
 const password=document.getElementById("password").value;

 if(!email || password.length<6){
  showMessage("E-posta gir ve en az 6 karakterli şifre kullan.");
  return;
 }

 showMessage("Hesabın oluşturuluyor...");

 const {data,error}=await db.auth.signUp({email,password});

 if(error){showMessage(error.message);return;}

 if(data.session){
  showHome(data.user);
 }else{
  showMessage("Kayıt başarılı! E-postanı kontrol edip hesabını doğrula.");
 }
}

async function login(){
 const email=document.getElementById("email").value.trim();
 const password=document.getElementById("password").value;

 if(!email || !password){
  showMessage("E-posta ve şifreni gir.");
  return;
 }

 showMessage("Giriş yapılıyor...");

 const {data,error}=await db.auth.signInWithPassword({
  email,password
 });

 if(error){showMessage(error.message);return;}
 showHome(data.user);
}

function showHome(user){
 document.getElementById("auth").classList.add("hidden");
 document.getElementById("home").classList.remove("hidden");
 document.getElementById("userEmail").textContent=user.email;
}

async function logout(){
 await db.auth.signOut();
 document.getElementById("home").classList.add("hidden");
 document.getElementById("auth").classList.remove("hidden");
 document.getElementById("featureMessage").textContent="";
}

function feature(name){
 document.getElementById("featureMessage").textContent=
 name+" bölümünü şimdi birlikte oluşturacağız ❤️";
}

db.auth.getSession().then(({data})=>{
 if(data.session) showHome(data.session.user);
});

db.auth.onAuthStateChange((event,session)=>{
 if(event==="SIGNED_IN" && session) showHome(session.user);
});
</script>
</body>
</html>
