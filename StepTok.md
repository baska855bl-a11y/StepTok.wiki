<!DOCTYPE html>
<html lang="sk">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>StepTok</title>
  <style>
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: #0f0f0f;
      color: white;
      text-align: center;
    }

    header {
      padding: 15px;
      font-size: 22px;
      font-weight: bold;
      background: #1c1c1c;
      border-bottom: 1px solid #333;
    }

    .upload-section {
      margin: 20px;
    }

    button {
      padding: 10px 20px;
      margin: 10px;
      border: none;
      border-radius: 8px;
      background: #ff0050;
      color: white;
      font-weight: bold;
      cursor: pointer;
    }

    button:hover {
      background: #ff2a70;
    }

    #feed {
      max-width: 500px;
      margin: auto;
    }

    .post {
      background: #1c1c1c;
      margin: 20px 0;
      padding: 10px;
      border-radius: 10px;
    }

    img, video {
      width: 100%;
      border-radius: 10px;
    }
  </style>
</head>
<body>

<header>🔥 StepTok</header>

<div class="upload-section">
  <button id="uploadPhoto">Pridať fotku</button>
  <button id="uploadVideo">Pridať video</button>
</div>

<div id="feed"></div>

<script type="module">
  import { initializeApp } from "https://www.gstatic.com/firebasejs/10.12.0/firebase-app.js";
  import { getStorage, ref, uploadBytes, getDownloadURL } from "https://www.gstatic.com/firebasejs/10.12.0/firebase-storage.js";

  const firebaseConfig = {
    apiKey: "TVOJ_API_KEY",
    authDomain: "TVOJ_PROJEKT.firebaseapp.com",
    projectId: "TVOJ_PROJEKT_ID",
    storageBucket: "TVOJ_PROJEKT.appspot.com",
    messagingSenderId: "XXXX",
    appId: "XXXX"
  };

  const app = initializeApp(firebaseConfig);
  const storage = getStorage(app);

  const feed = document.getElementById("feed");

  function createPost(url, type) {
    const post = document.createElement("div");
    post.classList.add("post");

    if (type === "image") {
      const img = document.createElement("img");
      img.src = url;
      post.appendChild(img);
    } else {
      const video = document.createElement("video");
      video.src = url;
      video.controls = true;
      post.appendChild(video);
    }

    feed.prepend(post);
  }

  async function uploadFile(file, type) {
    const storageRef = ref(storage, "posts/" + Date.now() + "_" + file.name);
    await uploadBytes(storageRef, file);
    const url = await getDownloadURL(storageRef);
    createPost(url, type);
  }

  document.getElementById("uploadPhoto").addEventListener("click", () => {
    const input = document.createElement("input");
    input.type = "file";
    input.accept = "image/*";
    input.onchange = e => uploadFile(e.target.files[0], "image");
    input.click();
  });

  document.getElementById("uploadVideo").addEventListener("click", () => {
    const input = document.createElement("input");
    input.type = "file";
    input.accept = "video/*";
    input.onchange = e => uploadFile(e.target.files[0], "video");
    input.click();
  });
</script>

</body>
</html>

