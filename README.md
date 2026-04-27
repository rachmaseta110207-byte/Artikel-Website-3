<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Aesthetic Portfolio</title>

<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@600&family=Inter:wght@300;400;500&display=swap" rel="stylesheet">
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css">

<style>
*{margin:0;padding:0;box-sizing:border-box;}
body{
  font-family:'Inter',sans-serif;
  background:linear-gradient(135deg,#f9f6f3,#f2ebe5);
  color:#444;
}

.container{
  max-width:850px;
  margin:auto;
  padding:50px 20px;
}

.hero{
  text-align:center;
  margin-bottom:70px;
}

/* PREMIUM PROFILE */
.profile-wrap{
  display:inline-block;
  padding:4px;
  border-radius:50%;
  background: conic-gradient(#f09433,#e6683c,#dc2743,#cc2366,#bc1888,#f09433);
  
  box-shadow:0 0 25px rgba(220,39,67,0.25);
}

.profile-wrap img{
  width:130px;
  height:130px;
  object-fit:cover;
  border-radius:50%;
  display:block;
}



 
  100%{transform:rotate(360deg);} 
}

.hero h1{
  font-family:'Playfair Display',serif;
  font-size:34px;
  color:#5c4434;
  margin-top:20px;
}

.hero p{
  margin:10px 0 20px;
  color:#7a6a5d;
  font-size:14px;
}

.socials a{
  margin:0 10px;
  font-size:18px;
  color:#6b4f3f;
  transition:0.3s;
}

.socials a:nth-child(1):hover{
  color:#E1306C;
  text-shadow:0 0 10px rgba(225,48,108,0.6);
}

.socials a:nth-child(2):hover{
  color:#00f2ea;
  text-shadow:0 0 10px rgba(0,242,234,0.6);
}

.section{
  margin-bottom:50px;
}

.title{
  font-family:'Playfair Display',serif;
  font-size:22px;
  margin-bottom:18px;
  color:#5c4434;
}

.card{
  background:#ffffffcc;
  backdrop-filter:blur(8px);
  padding:20px;
  border-radius:14px;
  box-shadow:0 6px 18px rgba(0,0,0,0.05);
  line-height:1.6;
  font-size:14px;
}

.gallery{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(140px,1fr));
  gap:12px;
}

.gallery img{
  width:100%;
  height:140px;
  object-fit:cover;
  border-radius:12px;
  transition:0.3s ease;
}

.gallery img:hover{
  transform:scale(1.05);
  box-shadow:0 10px 25px rgba(0,0,0,0.12);
}

.footer{
  text-align:center;
  font-size:13px;
  color:#888;
  margin-top:50px;
}



/* === Cute floating animation === */
.floating-item{
  position:fixed;
  top:10%;
  left:-50px;
  font-size:24px;
  opacity:0.8;
  animation: floatAcross 12s linear infinite;
}

@keyframes floatAcross{
  0%{ transform: translateX(0) translateY(0); }
  50%{ transform: translateX(50vw) translateY(-20px); }
  100%{ transform: translateX(110vw) translateY(0); }
}

</style>
</head>

<body>

<div class="floating-item">🌸</div>
<div class="floating-item" style="top:30%; animation-delay:4s;">✨</div>
<div class="floating-item" style="top:60%; animation-delay:8s;">🧸</div>

<div class="container">

  <div class="hero">
    <div class="profile-wrap">
      <img src="WhatsApp Image 2026-04-24 at 08.49.35.jpeg">
    </div>
    <h1>hi, i'm your campus girl ✿</h1>
    <p>Mahasiswi • Creative • Aesthetic vibes</p>

    <div class="socials">
      <a href="https://instagram.com/dvarhmnia_" target="_blank"><i class="fab fa-instagram"></i></a>
      <a href="https://www.tiktok.com/@__divvp" target="_blank"><i class="fab fa-tiktok"></i></a>
    </div>
  </div>

  <div class="section">
    <div class="title">about me ♡</div>
    <div class="card">
      Aku adalah seseorang yang suka desain, coding, dan dunia aesthetic. Website ini adalah ruang kecil untuk menampilkan karya dan vibe yang aku suka.
    </div>
  </div>

  <div class="section">
    <div class="title">biodata ✿</div>
    <div class="card">
      <p><b>Nama:</b>Divia Rahmania Putri</p>
      <p><b>Tempat, Tanggal Lahir:</b> Jombang, 16 Januari 2004</p>
      <p><b>Hobi:</b> Traveling/Healing</p>
      <p><b>Motto:</b> Live Must Be Go On"</p>
      <p><b>Pengalaman menarik:</b> Saat Memperjuangkan pendidikan kuliah, dan bekerja part time saat berkuliah.</p>
    </div>
  </div>
  </div>

  <div class="section">
    <div class="title">my gallery ✿</div>
   <div class="gallery">
  <img src="foto1.jpeg.jpeg">
  <img src="foto3.jpeg.jpeg">
  <img src="foto4.jpeg.jpeg" width="454" height="800">
  <img src="foto2.jpeg.jpeg" width="800" height="1421">
</div>

  

  <div class="footer">
    made with ♡ | aesthetic portfolio
  </div>

</div>

<script>
const imgs = document.querySelectorAll('.gallery img');
imgs.forEach(img=>{
  img.addEventListener('mousemove',e=>{
    const rect = img.getBoundingClientRect();
    const x = e.clientX - rect.left;
    const y = e.clientY - rect.top;
    const moveX = (x - rect.width/2)/25;
    const moveY = (y - rect.height/2)/25;
    img.style.transform = `translate(${moveX}px,${moveY}px) scale(1.05)`;
  });
  img.addEventListener('mouseleave',()=>{
    img.style.transform='translate(0,0) scale(1)';
  });
});
</script>

</body>
</html>
