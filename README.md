# index.html
<!DOCTYPE html>
<html>
<head>
<title>Secure Key Panel</title>

<style>
body {
    background-color: #111;
    color: white;
    font-family: Arial;
    text-align: center;
    padding-top: 100px;
}

input {
    padding: 10px;
    margin: 5px;
    font-size: 16px;
}

button {
    padding: 10px 20px;
    font-size: 16px;
    cursor: pointer;
    border: none;
    border-radius: 5px;
}

.loginBtn { background-color: orange; }
.googleBtn { background-color: #4285F4; color: white; }

#panel {
    display: none;
    margin-top: 40px;
}

#keyBox {
    margin-top: 20px;
    font-size: 20px;
    background: #222;
    padding: 15px;
    display: inline-block;
    border-radius: 8px;
}
</style>
</head>

<body>

<div id="login">

<h2>Giriş Paneli</h2>

<input type="text" id="username" placeholder="Kullanıcı Adı"><br>
<input type="password" id="password" placeholder="Şifre"><br>

<button class="loginBtn" onclick="login()">Giriş Yap</button>
<br><br>
<button class="googleBtn" onclick="fakeGoogle()">Google ile Giriş</button>

<p id="error"></p>

</div>

<div id="panel">
<h2>🔐 Key Panel</h2>
<button onclick="generateKey()">Key Oluştur</button>
<div id="keyBox">Key burada görünecek</div>
</div>

<script>
function login() {
    var user = document.getElementById("username").value;
    var pass = document.getElementById("password").value;

    if(user === "Ahmetmsdy" && pass === "mesudiye5261") {
        document.getElementById("login").style.display = "none";
        document.getElementById("panel").style.display = "block";
    } else {
        document.getElementById("error").innerHTML = "Hatalı giriş!";
    }
}

function fakeGoogle() {
    alert("Google giriş sistemi için backend gerekir. Bu demo versiyondur.");
}

function generateKey() {
    var chars = "ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789";
    var key = "";
    for (var i = 0; i < 20; i++) {
        key += chars.charAt(Math.floor(Math.random() * chars.length));
    }
    document.getElementById("keyBox").innerHTML = key;
}
</script>

</body>
</html>
