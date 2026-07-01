<!DOCTYPE html>
<html lang="bn">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For My Raita ❤️</title>

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial,sans-serif;
}

body{
height:100vh;
overflow:hidden;
display:flex;
justify-content:center;
align-items:center;
background:linear-gradient(135deg,#050816,#101935,#1d3557);
color:white;
}

.stars{
position:fixed;
width:100%;
height:100%;
background:
radial-gradient(white 1px,transparent 1px);
background-size:35px 35px;
animation:move 30s linear infinite;
opacity:.4;
}

@keyframes move{
from{transform:translateY(0);}
to{transform:translateY(-300px);}
}

.card{
width:90%;
max-width:650px;
background:rgba(255,255,255,.08);
backdrop-filter:blur(15px);
padding:30px;
border-radius:25px;
text-align:center;
box-shadow:0 0 30px rgba(255,255,255,.15);
z-index:2;
animation:fade 2s;
}

@keyframes fade{
from{opacity:0;transform:translateY(30px);}
to{opacity:1;transform:translateY(0);}
}

button{
padding:15px 35px;
border:none;
border-radius:40px;
font-size:20px;
background:#ff2d75;
color:white;
cursor:pointer;
transition:.4s;
}

button:hover{
transform:scale(1.08);
}

#content{
display:none;
margin-top:20px;
animation:fade 2s;
}

h1{
font-size:42px;
color:#ff7eb3;
margin-bottom:20px;
animation:beat 1s infinite;
}

@keyframes beat{
50%{transform:scale(1.08);}
}

p{
font-size:20px;
line-height:1.8;
}

footer{
margin-top:25px;
font-size:18px;
color:#ffd7e9;
}

.heart{
position:fixed;
color:#ff4d88;
font-size:22px;
animation:fall 6s linear infinite;
}

@keyframes fall{
0%{
transform:translateY(-100px);
opacity:1;
}
100%{
transform:translateY(110vh);
opacity:0;
}
}
</style>

</head>

<body>

<div class="stars"></div>

<div class="card">

<button onclick="openLove()">💖 Open My Heart</button>

<div id="content">

<h1>I Love You<br>My Raita ❤️</h1>

<p id="text"></p>

<footer>
Forever Yours,<br>
<b>Shitol ❤️</b>
</footer>

</div>

</div>

<script>

const message=`প্রিয়তমা রাইতা,

আইসিটি পরীক্ষার সুবাদে HTML কোডিং শিখছিলাম। তখন হঠাৎ একটা ভাবনা মাথায় এলো—অনেকভাবেই তো তোমাকে ভালোবাসার কথা বলেছি; কখনো চিঠিতে, কখনো ফোনে, কখনো মেসেজে। তবে সামনাসামনি বলেছি কি না, সেটা নিয়েই আমার সন্দেহ আছে। কারণ, তোমার সামনে এলেই আমি কেন যেন ভীষণ ভয় পাই।

তাই নতুন কিছু শেখার পর ভাবলাম, এই ছোট্ট ওয়েবসাইটটার মাধ্যমেই তোমার জন্য একটু ভিন্নভাবে আমার মনের কথা জানাই।

জানি, এটা হয়তো খুব বড় কোনো উপহার নয়। কিন্তু এর প্রতিটি লাইন আমি শুধু তোমার কথা ভেবেই তৈরি করেছি। যদি তোমার ভালো লাগে, তাহলেই আমার সব পরিশ্রম সার্থক হবে।

I Love You, My Raita ❤️`;

function openLove(){

document.querySelector("button").style.display="none";
document.getElementById("content").style.display="block";

let i=0;

function type(){
if(i<message.length){
document.getElementById("text").innerHTML+=message.charAt(i);
i++;
setTimeout(type,35);
}
}

type();

setInterval(createHeart,250);

}

function createHeart(){

const heart=document.createElement("div");

heart.className="heart";

heart.innerHTML="❤️";

heart.style.left=Math.random()*100+"vw";

heart.style.fontSize=(18+Math.random()*25)+"px";

document.body.appendChild(heart);

setTimeout(()=>{
heart.remove();
},6000);

}

</script>

</body>
</html>
