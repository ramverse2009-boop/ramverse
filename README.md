# ramverse
My Gallery
<!DOCTYPE html>
<html lang="en">
<head>
  <head>
<meta name="google-site-verification" content="fJTPFqjCWFGfGt8P4Jx7wpJVj9ZaiSUDhcrFQH0m-N4" />
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>RAMVERSE | My Gallery</title>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: -apple-system, BlinkMacSystemFont, "SF Pro Display", sans-serif;
  background:
    radial-gradient(circle at 10% 10%, #344c70, transparent 40%),
    radial-gradient(circle at 90% 80%, #583b72, transparent 40%),
    #080a12;
  color: white;
  min-height: 100vh;
  padding: 25px 16px 100px;
}

header {
  text-align: center;
  padding: 35px 10px;
}

header h1 {
  font-size: 38px;
  letter-spacing: 5px;
  font-weight: 750;
}

header p {
  color: #c4c7d5;
  margin-top: 12px;
  font-size: 14px;
}

.glass {
  background: rgba(255,255,255,0.09);
  border: 1px solid rgba(255,255,255,0.18);
  backdrop-filter: blur(25px);
  -webkit-backdrop-filter: blur(25px);
  border-radius: 25px;
  box-shadow: 0 8px 35px rgba(0,0,0,0.25);
}

.welcome {
  max-width: 650px;
  margin: auto;
  padding: 25px;
  text-align: center;
}

.welcome h2 {
  font-size: 23px;
  margin-bottom: 10px;
}

.welcome p {
  color: #c5c9d8;
  line-height: 1.6;
}

.gallery-title {
  text-align: center;
  margin: 40px 0 22px;
  font-size: 24px;
}

.gallery {
  max-width: 950px;
  margin: auto;
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 14px;
}

.photo {
  overflow: hidden;
  padding: 7px;
  transition: transform .3s;
  cursor: pointer;
}

.photo:hover {
  transform: translateY(-5px);
}

.photo img {
  width: 100%;
  height: 220px;
  object-fit: cover;
  border-radius: 19px;
  display: block;
}

.photo p {
  padding: 12px 5px 7px;
  text-align: center;
  color: #e2e5ef;
  font-size: 13px;
}

nav {
  position: fixed;
  bottom: 15px;
  left: 50%;
  transform: translateX(-50%);
  width: min(90%, 420px);
  padding: 16px;
  display: flex;
  justify-content: space-around;
  z-index: 5;
  border-radius: 30px;
}

nav span {
  font-size: 13px;
  color: white;
}

#viewer {
  display: none;
  position: fixed;
  inset: 0;
  background: rgba(0,0,0,.93);
  z-index: 10;
  align-items: center;
  justify-content: center;
  padding: 15px;
}

#viewer img {
  max-width: 100%;
  max-height: 85vh;
  border-radius: 18px;
}

#close {
  position: absolute;
  top: 25px;
  right: 25px;
  font-size: 30px;
  color: white;
  cursor: pointer;
}

footer {
  text-align: center;
  margin-top: 45px;
  color: #9298aa;
  font-size: 12px;
}

@media(min-width:650px) {
  .gallery {
    grid-template-columns: repeat(3, 1fr);
  }
}
</style>
</head>

<body>

<header>
  <h1>RAMVERSE</h1>
  <p>MY WORLD · MY MOMENTS · MY STORY</p>
</header>

<section class="welcome glass">
  <h2>Welcome to my world ✨</h2>
  <p>A personal space for memories, photography and beautiful moments.</p>
</section>

<h2 class="gallery-title">My Gallery 📸</h2>

<div class="gallery" id="gallery">
  <p style="color:white;text-align:center">Loading photos...</p>
</div>

<div id="viewer" onclick="closePhoto()">
  <span id="close">×</span>
  <img id="largePhoto" src="" alt="Gallery photo">
</div>

<nav class="glass">
  <span>⌂ Home</span>
  <span>▦ Gallery</span>
  <span>✧ Memories</span>
</nav>

<footer>
  © 2026 RAMVERSE · Made with creativity
</footer>

<script>
const username = "ramverse2009-boop";
const repository = "ramverse";

async function loadGallery() {
  const gallery = document.getElementById("gallery");

  try {
    const response = await fetch(
      `https://api.github.com/repos/${username}/${repository}/contents`
    );

    if (!response.ok) throw new Error("Could not load photos");

    const files = await response.json();

    const photos = files.filter(file =>
      /\.(jpg|jpeg|png|webp|gif)$/i.test(file.name)
    );

    gallery.innerHTML = "";

    if (photos.length === 0) {
      gallery.innerHTML =
        "<p>No photos found in the repository root.</p>";
      return;
    }

    photos.forEach((photo, index) => {
      const card = document.createElement("div");
      card.className = "photo glass";

      const img = document.createElement("img");
      img.src = photo.download_url;
      img.alt = "RAMVERSE photo " + (index + 1);
      img.loading = "lazy";

      img.onerror = () => card.remove();

      img.onclick = () => openPhoto(photo.download_url);

      const caption = document.createElement("p");
      caption.textContent = "Memory " + (index + 1);

      card.appendChild(img);
      card.appendChild(caption);
      gallery.appendChild(card);
    });

  } catch (error) {
    gallery.innerHTML =
      "<p>Unable to load gallery. Please check your repository.</p>";
  }
}

function openPhoto(src) {
  document.getElementById("largePhoto").src = src;
  document.getElementById("viewer").style.display = "flex";
}

function closePhoto() {
  document.getElementById("viewer").style.display = "none";
}

loadGallery();
</script>

</body>
</html>
