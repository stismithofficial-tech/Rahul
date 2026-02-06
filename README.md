# Rahul
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My Gallery</title>
  <style>
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: #111;
      color: #fff;
    }

    header {
      text-align: center;
      padding: 20px;
      background: #000;
      font-size: 28px;
      letter-spacing: 2px;
    }

    .gallery {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 15px;
      padding: 20px;
    }

    .gallery img {
      width: 100%;
      height: 250px;
      object-fit: cover;
      border-radius: 10px;
      cursor: pointer;
      transition: transform 0.3s, box-shadow 0.3s;
    }

    .gallery img:hover {
      transform: scale(1.05);
      box-shadow: 0 0 15px rgba(255,255,255,0.4);
    }

    /* Lightbox */
    .lightbox {
      display: none;
      position: fixed;
      inset: 0;
      background: rgba(0,0,0,0.9);
      justify-content: center;
      align-items: center;
      z-index: 1000;
    }

    .lightbox img {
      max-width: 90%;
      max-height: 90%;
      border-radius: 10px;
    }

    footer {
      text-align: center;
      padding: 15px;
      background: #000;
      font-size: 14px;
      color: #aaa;
    }
  </style>
</head>
<body>

<header>
  My Photo Gallery
</header>

<section class="gallery">
  <img src="https://picsum.photos/id/1015/600/400" onclick="openImg(this)">
  <img src="https://picsum.photos/id/1025/600/400" onclick="openImg(this)">
  <img src="https://picsum.photos/id/1035/600/400" onclick="openImg(this)">
  <img src="https://picsum.photos/id/1045/600/400" onclick="openImg(this)">
  <img src="https://picsum.photos/id/1055/600/400" onclick="openImg(this)">
  <img src="https://picsum.photos/id/1065/600/400" onclick="openImg(this)">
</section>

<div class="lightbox" id="lightbox" onclick="closeImg()">
  <img id="lightboxImg">
</div>

<footer>
  © 2026 | My Gallery Website
</footer>

<script>
  function openImg(img) {
    document.getElementById("lightbox").style.display = "flex";
    document.getElementById("lightboxImg").src = img.src;
  }

  function closeImg() {
    document.getElementById("lightbox").style.display = "none";
  }
</script>

</body>
</html>
