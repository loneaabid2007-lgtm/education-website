<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>EduFinder - Education Information</title>

<style>
body{
font-family: Arial;
margin:0;
background:#f4f6f9;
}

header{
background:#1e88e5;
color:white;
padding:20px;
text-align:center;
}

.search-box{
text-align:center;
margin:30px;
}

input{
padding:10px;
width:60%;
font-size:16px;
border-radius:5px;
border:1px solid #ccc;
}

button{
padding:10px 20px;
background:#1e88e5;
color:white;
border:none;
border-radius:5px;
cursor:pointer;
}

.container{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(200px,1fr));
gap:20px;
padding:20px;
}

.card{
background:white;
padding:20px;
border-radius:10px;
box-shadow:0 2px 5px rgba(0,0,0,0.1);
}

.card h3{
margin-top:0;
}

footer{
text-align:center;
padding:20px;
background:#222;
color:white;
}
</style>
</head>

<body>

<header>
<h1>EduFinder</h1>
<p>Find All Educational Information in One Place</p>
</header>

<div class="search-box">
<input type="text" id="searchInput" placeholder="Search topic like Physics, History...">
<button onclick="searchTopic()">Search</button>
</div>

<div class="container" id="topics">

<div class="card">
<h3>Mathematics</h3>
<p>Learn Algebra, Geometry, Calculus and more.</p>
</div>

<div class="card">
<h3>Physics</h3>
<p>Understand energy, motion, gravity and universe.</p>
</div>

<div class="card">
<h3>Chemistry</h3>
<p>Explore atoms, reactions and elements.</p>
</div>

<div class="card">
<h3>Biology</h3>
<p>Study life, plants, animals and human body.</p>
</div>

<div class="card">
<h3>History</h3>
<p>Learn about world civilizations and events.</p>
</div>

<div class="card">
<h3>Computer Science</h3>
<p>Programming, AI, and modern technology.</p>
</div>

</div>

<footer>
<p>© 2026 EduFinder | Education for Everyone</p>
</footer>

<script>
function searchTopic(){
let input=document.getElementById("searchInput").value.toLowerCase();
let cards=document.getElementsByClassName("card");

for(let i=0;i<cards.length;i++){
let text=cards[i].innerText.toLowerCase();
if(text.includes(input)){
cards[i].style.display="block";
}else{
cards[i].style.display="none";
}
}
}
</script>

</body>
</html>
