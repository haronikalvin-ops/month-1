<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>My Website</title>

<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:Arial;}

body{
  background:black;
  color:white;
  overflow-x:hidden;
}

/* NAV */
nav{
  position:fixed;
  width:100%;
  background:rgba(0,0,0,0.7);
  padding:15px;
  text-align:center;
  z-index:1000;
}
nav a{
  color:gold;
  margin:0 15px;
  text-decoration:none;
  font-weight:bold;
}

/* SECTIONS */
section{
  height:100vh;
  display:flex;
  justify-content:center;
  align-items:center;
  flex-direction:column;
  text-align:center;
  padding:20px;
}

/* IMAGE */
.profile img{
  width:150px;
  height:150px;
  border-radius:50%;
  border:3px solid gold;
  margin-bottom:15px;
}

/* VIDEO AREA */
.upload-box{
  margin-top:20px;
}
video{
  width:300px;
  margin-top:10px;
  border:2px solid gold;
  border-radius:10px;
}

/* BUBBLES */
.bubbles span{
  position:absolute;
  bottom:-100px;
  border-radius:50%;
  animation:rise 10s linear infinite;
  opacity:0.6;
}

@keyframes rise{
  0%{transform:translateY(0);}
  100%{transform:translateY(-110vh);}
}

.bubbles span:nth-child(1){left:10%;width:40px;height:40px;background:red;}
.bubbles span:nth-child(2){left:20%;width:25px;height:25px;background:blue;}
.bubbles span:nth-child(3){left:30%;width:50px;height:50px;background:gold;}
.bubbles span:nth-child(4){left:40%;width:20px;height:20px;background:green;}
.bubbles span:nth-child(5){left:50%;width:35px;height:35px;background:purple;}
.bubbles span:nth-child(6){left:60%;width:45px;height:45px;background:orange;}
.bubbles span:nth-child(7){left:70%;width:30px;height:30px;background:cyan;}
.bubbles span:nth-child(8){left:80%;width:55px;height:55px;background:pink;}
.bubbles span:nth-child(9){left:90%;width:25px;height:25px;background:yellow;}

</style>
</head>

<body>

<nav>
  <a href="#home">Home</a>
  <a href="#videos">Videos</a>
  <a href="#about">About</a>
</nav>

<!-- BUBBLES -->
<div class="bubbles">
  <span></span><span></span><span></span><span></span><span></span>
  <span></span><span></span><span></span><span></span>
</div>

<!-- HOME -->
<section id="home">
  <div class="profile">
    <!-- YOUR IMAGE -->
    <img src="your-image.jpg" alt="My Photo">
    <h1>Welcome</h1>
    <p>This is my personal website</p>
  </div>
</section>

<!-- VIDEO UPLOAD -->
<section id="videos">
  <h1>Upload Video</h1>

  <div class="upload-box">
    <input type="file" id="videoUpload" accept="video/*">
    <br><br>
    <button onclick="uploadVideo()">Post Video</button>

    <div id="videoContainer"></div>
  </div>
</section>

<!-- ABOUT -->
<section id="about">
  <h1>About Me</h1>
  <p>Obedience • Kindness • Maturity</p>
</section>

<script>
function uploadVideo(){
  const input = document.getElementById("videoUpload");
  const container = document.getElementById("videoContainer");

  if(input.files.length > 0){
    const file = input.files[0];
    const videoURL = URL.createObjectURL(file);

    const video = document.createElement("video");
    video.src = videoURL;
    video.controls = true;

    container.appendChild(video);
  }
}
</script>

</body>
</html>
project 
