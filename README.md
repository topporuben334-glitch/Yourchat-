<!DOCTYPE html>
<html>
<head>

<title>YourChat</title>

<style>

body{
background:#111;
color:white;
text-align:center;
font-family:Arial;
margin-top:40px;
}

h1{
font-size:32px;
}

video{
width:300px;
height:220px;
background:black;
margin:10px;
border-radius:10px;
}

button{
padding:12px 25px;
font-size:16px;
margin:10px;
cursor:pointer;
border:none;
background:#00ff88;
color:black;
border-radius:6px;
}

input{
padding:10px;
width:200px;
margin-top:10px;
}

#chatBox{
margin-top:20px;
}

</style>

</head>

<body>

<h1>YourChat</h1>

<p>Simple Video Chat Demo</p>

<video id="myVideo" autoplay muted></video>

<br>

<button onclick="startCamera()">Start Camera</button>

<div id="chatBox">

<br>

<input id="msg" placeholder="Type message">

<button onclick="sendMsg()">Send</button>

<p id="chat"></p>

</div>

<script>

function startCamera(){

navigator.mediaDevices.getUserMedia({
video:true,
audio:true
})

.then(stream=>{
document.getElementById("myVideo").srcObject=stream
})

}

function sendMsg(){

let msg=document.getElementById("msg").value

let chat=document.getElementById("chat")

chat.innerHTML+="<br>You: "+msg

document.getElementById("msg").value=""

}

</script>

</body>

</html>
