<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>¿Puedo verte en tu cumpleaños?</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
}

body{
    font-family:'Segoe UI',sans-serif;
    min-height:100vh;
    display:flex;
    justify-content:center;
    align-items:center;
    overflow:hidden;
    background:linear-gradient(to bottom,#060614,#0b1028,#12061e);
    padding:20px;
}

/* Estrellas */
.stars{
    position:fixed;
    inset:0;
    overflow:hidden;
    z-index:0;
}

.star{
    position:absolute;
    width:2px;
    height:2px;
    background:white;
    border-radius:50%;
    animation:twinkle 3s infinite ease-in-out;
}

@keyframes twinkle{
    0%,100%{
        opacity:.2;
        transform:scale(.8);
    }
    50%{
        opacity:1;
        transform:scale(1.8);
        box-shadow:0 0 10px white;
    }
}

/* Tarjeta */

.card{
    position:relative;
    z-index:1;
    width:100%;
    max-width:420px;
    background:rgba(20,20,25,.9);
    backdrop-filter:blur(12px);
    border-radius:25px;
    padding:30px 22px;
    text-align:center;
    border:1px solid rgba(255,255,255,.1);
    box-shadow:0 10px 40px rgba(0,0,0,.5);
}

.doggy{
    width:95px;
    height:auto;
    margin-bottom:15px;
}

h1{
    color:#ff7eb6;
    font-size:clamp(1.4rem,5vw,2rem);
}

.sub{
    margin-top:12px;
    color:#ddd;
    line-height:1.5;
    font-size:clamp(.95rem,4vw,1rem);
}

.buttons{
    margin-top:30px;
    min-height:140px;
    display:flex;
    justify-content:center;
    align-items:center;
    gap:20px;
    flex-wrap:wrap;
    position:relative;
}

button{
    border:none;
    cursor:pointer;
    border-radius:15px;
    padding:14px 26px;
    font-size:1rem;
    font-weight:bold;
    transition:.25s;
}

#yesBtn{
    background:#2fb344;
    color:white;
}

#yesBtn:hover{
    transform:scale(1.05);
}

#noBtn{
    background:#fa5252;
    color:white;
}

#result,
#finalMsg{
    margin-top:25px;
    display:none;
    font-size:1.25rem;
    color:#ffb3d9;
    animation:fade .5s;
}

@keyframes fade{
    from{
        opacity:0;
        transform:translateY(10px);
    }
    to{
        opacity:1;
        transform:translateY(0);
    }
}

@media(max-width:480px){

.card{
    padding:25px 18px;
}

button{
    width:110px;
}

.buttons{
    gap:15px;
}

}

</style>
</head>
<body>

<div class="stars" id="stars"></div>

<div class="card">

<svg class="doggy" viewBox="0 0 200 200">
<ellipse cx="100" cy="130" rx="55" ry="45" fill="#fff" stroke="#222" stroke-width="3"/>
<ellipse cx="70" cy="70" rx="18" ry="35" fill="#222" transform="rotate(-20 70 70)"/>
<ellipse cx="130" cy="70" rx="18" ry="35" fill="#222" transform="rotate(20 130 70)"/>
<circle cx="100" cy="95" r="45" fill="#fff" stroke="#222" stroke-width="3"/>
<circle cx="85" cy="90" r="5"/>
<circle cx="115" cy="90" r="5"/>
<ellipse cx="100" cy="105" rx="9" ry="6"/>
<path d="M90 112 Q100 120 110 112" stroke="#222" stroke-width="2" fill="none"/>
<circle cx="65" cy="102" r="8" fill="#ffb3c6"/>
<circle cx="135" cy="102" r="8" fill="#ffb3c6"/>
</svg>

<h1>🎂 ¿Puedo verte en tu cumpleaños?</h1>

<p class="sub">
Puede ser un día antes, el mismo día o un día después... 💖
</p>

<div class="buttons">

<button id="yesBtn" onclick="respuesta(true)">
Sí ❤️
</button>

<button id="noBtn" onclick="respuesta(false)">
No 😔
</button>

</div>

<div id="result">
🥹 ¡Qué felicidad! Entonces nos vemos ese día. ❤️
</div>

<div id="finalMsg">
😌 Sabía que en el fondo sí querías.
</div>

</div>

<script>

// Fondo de estrellas

const fondo=document.getElementById("stars");

for(let i=0;i<180;i++){

const s=document.createElement("div");

s.className="star";

s.style.left=Math.random()*100+"%";
s.style.top=Math.random()*100+"%";

s.style.animationDelay=Math.random()*3+"s";
s.style.animationDuration=(2+Math.random()*4)+"s";

fondo.appendChild(s);

}

let contador=0;

const no=document.getElementById("noBtn");
const botones=document.querySelector(".buttons");

const si=document.getElementById("yesBtn");

const ok=document.getElementById("result");

const final=document.getElementById("finalMsg");

function respuesta(esSi){

if(esSi){

botones.style.display="none";

ok.style.display="block";

return;

}

contador++;

if(contador>=5){

botones.style.display="none";

final.style.display="block";

return;

}

// Crecimiento controlado

const maxTam=window.innerWidth<500?1.8:2.5;

const tam=Math.min(1+contador*0.22,maxTam);

no.style.fontSize=tam+"rem";

const pad=Math.min(14+contador*4,26);

no.style.padding=pad+"px "+(pad+10)+"px";

// Movimiento pequeño

const x=(Math.random()*40)-20;

const y=(Math.random()*20)-10;

no.style.transform=`translate(${x}px,${y}px)`;

}

</script>

</body>
</html>
