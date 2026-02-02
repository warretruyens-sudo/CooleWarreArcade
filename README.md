# CooleWarreArcade
[warre.games.html](https://github.com/user-attachments/files/25021326/warre.games.html)
<!DOCTYPE html>
<html lang="nl">
<head>
<meta charset="UTF-8">
<title>Coole Warre Arcade Hub</title>
<style>
body {margin:0;font-family:Arial;background:#1e1e2f;color:white;text-align:center;}
h1 {margin:20px;font-size:3em;color:#00ffcc;}
#menu {margin-bottom:10px;}
.button {display:inline-block;margin:5px;padding:10px 20px;background:#ff2d55;color:white;border-radius:8px;font-size:1.2em;cursor:pointer;transition:0.3s;}
.button:hover {background:#ff4d6d;transform:scale(1.05);}
canvas {background:#1e1e2f;border:3px solid #00ffcc;}
#instructions {font-size:1.1em;color:#00ffcc;}
#playersList {margin-top:20px;text-align:center;}
.player {display:inline-block;margin:5px;padding:5px 10px;background:#444;color:white;border-radius:5px;}
.player.kicked {background:#ff4c60;opacity:0.5;}
</style>
</head>
<body>


<h1>🎮 Coole Warre Arcade Hub</h1>


<div id="menu">
  <button class="button" onclick="startGame(1)">Jump Game</button>
  <button class="button" onclick="startGame(2)">Dodge Game</button>
  <button class="button" onclick="startGame(3)">Collect Game</button>
  <button class="button" onclick="startGame(4)">Snake Game</button>
  <button class="button" onclick="startGame(5)">Shoot Game</button>
</div>


<p id="instructions"></p>
<audio id="bgMusic" src="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3" autoplay loop></audio>
<canvas id="game" width="800" height="400" style="display:none;"></canvas>


<h2>Online Players</h2>
<div id="playersList"></div>


<script>
const canvas = document.getElementById("game");
const ctx = canvas.getContext("2d");


let currentGame = 0;
let player, obstacle, score, gameOver, keys, snake, bullets, targets;
let players = [
    {name:"Player1", kicked:false},
    {name:"Player2", kicked:false},
    {name:"Player3", kicked:false},
    {name:"Player4", kicked:false}
];


function reset(){
    player={x:50,y:200,width:30,height:30,dy:0,gravity:0.6,jumpPower:-12,grounded:true};
    obstacle={x:800,y:220,width:20,height:40};
    score=0;
    gameOver=false;
    keys={};
    snake={x:200,y:200,dx:20,dy:0,tail:[],length:5,food:{x:100,y:100}};
    bullets=[];
    targets=[
        {x:200,y:200,width:30,height:30,dx:2,dy:1,active:true},
        {x:400,y:150,width:30,height:30,dx:-1.5,dy:1.2,active:true},
        {x:600,y:250,width:30,height:30,dx:1,dy:-1,active:true}
    ];
}


document.addEventListener("keydown", e=>keys[e.code]=true);
document.addEventListener("keyup", e=>keys[e.code]=false);


canvas.addEventListener("click", e=>{
    if(currentGame===5){ // Shoot Game click
        const rect = canvas.getBoundingClientRect();
        bullets.push({x:player.x+player.width/2,y:player.y+player.height/2,tx:e.clientX-rect.left,ty:e.clientY-rect.top});
    }
});


function startGame(num){
    currentGame=num;
    reset();
    document.getElementById("menu").style.display="none";
    canvas.style.display="block";
    const instructions=document.getElementById("instructions");
    if(num===1) instructions.innerText="Jump Game: SPATIE om te springen!";
    if(num===2) instructions.innerText="Dodge Game: pijltjes LINKS/RECHTS!";
    if(num===3) instructions.innerText="Collect Game: pijltjes om munten te verzamelen!";
    if(num===4) instructions.innerText="Snake Game: pijltjes om te bewegen!";
    if(num===5) instructions.innerText="Shoot Game: pijltjes bewegen, klik om te schieten!";
    renderPlayersList();
    requestAnimationFrame(update);
}


// --- Render players list ---
function renderPlayersList(){
    const container = document.getElementById("playersList");
    container.innerHTML="";
    players.forEach((p,i)=>{
        const div = document.createElement("div");
        div.className="player";
        if(p.kicked) div.classList.add("kicked");
        div.innerHTML=p.name;
        // Alleen jij kan kicken
        if(!p.kicked){
            const btn = document.createElement("button");
            btn.innerText="Kick";
            btn.style.marginLeft="5px";
            btn.onclick=()=>kickPlayer(i);
            div.appendChild(btn);
        }
        container.appendChild(div);
    });
}


// --- Kick player function ---
function kickPlayer(index){
    players[index].kicked=true;
    // Maak ook hun NPC in Shoot Game inactief
    targets[index] && (targets[index].active=false);
    renderPlayersList();
    setTimeout(()=>{
        players[index].kicked=false;
        targets[index] && (targets[index].active=true);
        renderPlayersList();
    },10000); // 10 seconden
}


// --- Update loop ---
function update(){
    ctx.clearRect(0,0,canvas.width,canvas.height);


    // Skip kicked players
    const activePlayers = players.filter(p=>!p.kicked);


    // --- Games ---
    if(currentGame===1){ // Jump
        if(!activePlayers.length){requestAnimationFrame(update);return;}
        player.dy+=player.gravity; player.y+=player.dy;
        if(player.y>200){player.y=200;player.dy=0;player.grounded=true;}
        if(keys["Space"] && player.grounded){player.dy=player.jumpPower;player.grounded=false;}
        obstacle.x-=6;if(obstacle.x<-20){obstacle.x=800;score++;}
        if(player.x<obstacle.x+obstacle.width && player.x+player.width>obstacle.x &&
           player.y<obstacle.y+obstacle.height && player.y+player.height>obstacle.y) gameOver=true;
        ctx.fillStyle="#00ffcc"; ctx.fillRect(player.x,player.y,player.width,player.height);
        ctx.fillStyle="#ff4c60"; ctx.fillRect(obstacle.x,obstacle.y,obstacle.width,obstacle.height);
    } else if(currentGame===2){ // Dodge
        if(keys["ArrowLeft"] && player.x>0) player.x-=8;
        if(keys["ArrowRight"] && player.x<770) player.x+=8;
        obstacle.x-=6;if(obstacle.x<-20){obstacle.x=800;obstacle.y=Math.random()*260;score++;}
        if(player.x<obstacle.x+obstacle.width && player.x+player.width>obstacle.x &&
           player.y<obstacle.y+obstacle.height && player.y+player.height>obstacle.y) gameOver=true;
        ctx.fillStyle="#00ffcc"; ctx.fillRect(player.x,player.y,player.width,player.height);
        ctx.fillStyle="#ff4c60"; ctx.fillRect(obstacle.x,obstacle.y,obstacle.width,obstacle.height);
    } else if(currentGame===3){ // Collect
        if(keys["ArrowLeft"] && player.x>0) player.x-=6;
        if(keys["ArrowRight"] && player.x<770) player.x+=6;
        if(keys["ArrowUp"] && player.y>0) player.y-=6;
        if(keys["ArrowDown"] && player.y<370) player.y+=6;
        if(player.x<obstacle.x+obstacle.width && player.x+player.width>obstacle.x &&
           player.y<obstacle.y+obstacle.height && player.y+player.height>obstacle.y){
            score++; obstacle.x=Math.random()*780; obstacle.y=Math.random()*380;
        }
        ctx.fillStyle="#00ffcc"; ctx.fillRect(player.x,player.y,player.width,player.height);
        ctx.fillStyle="#ff4c60"; ctx.fillRect(obstacle.x,obstacle.y,obstacle.width,obstacle.height);
    } else if(currentGame===4){ // Snake
        if(keys["ArrowLeft"] && snake.dx===0){snake.dx=-20;snake.dy=0;}
        if(keys["ArrowRight"] && snake.dx===0){snake.dx=20;snake.dy=0;}
        if(keys["ArrowUp"] && snake.dy===0){snake.dx=0;snake.dy=-20;}
        if(keys["ArrowDown"] && snake.dy===0){snake.dx=0;snake.dy=20;}
        snake.x+=snake.dx; snake.y+=snake.dy;
        if(snake.x<0) snake.x=780; if(snake.x>780) snake.x=0;
        if(snake.y<0) snake.y=380; if(snake.y>380) snake.y=0;
        snake.tail.push({x:snake.x,y:snake.y}); if(snake.tail.length>snake.length) snake.tail.shift();
        for(let i=0;i<snake.tail.length-1;i++){if(snake.x===snake.tail[i].x && snake.y===snake.tail[i].y) gameOver=true;}
        if(snake.x===snake.food.x && snake.y===snake.food.y){snake.length++;score++;snake.food.x=Math.floor(Math.random()*40)*20;snake.food.y=Math.floor(Math.random()*20)*20;}
        ctx.fillStyle="green"; for(let t of snake.tail) ctx.fillRect(t.x,t.y,20,20);
        ctx.fillStyle="red"; ctx.fillRect(snake.food.x,snake.food.y,20,20);
    } else if(currentGame===5){ // Shoot
        if(keys["ArrowLeft"] && player.x>0) player.x-=6;
        if(keys["ArrowRight"] && player.x<770) player.x+=6;
        if(keys["ArrowUp"] && player.y>0) player.y-=6;
        if(keys["ArrowDown"] && player.y<370) player.y+=6;


        ctx.fillStyle="#00ffcc"; ctx.fillRect(player.x,player.y,player.width,player.height);


        // Update targets
        targets.forEach(t=>{
            if(t.active){
                t.x+=t.dx; t.y+=t.dy;
                if(t.x<0||t.x>770) t.dx*=-1;
                if(t.y<0||t.y>370) t.dy*=-1;
                ctx.fillStyle="#ff4c60"; ctx.fillRect(t.x,t.y,t.width,t.height);
            }
        });


        // Update bullets
        for(let i=bullets.length-1;i>=0;i--){
            let b=bullets[i];
            let dx=b.tx-b.x, dy=b.ty-b.y;
            let dist=Math.sqrt(dx*dx+dy*dy);
            if(dist<5){bullets.splice(i,1);score++;continue;}
            b.x+=dx*0.1; b.y+=dy*0.1;
            ctx.fillStyle="#ffff00"; ctx.fillRect(b.x-5,b.y-5,10,10);
            // Check hit
            targets.forEach(t=>{
                if(t.active && b.x>t.x && b.x<t.x+t.width && b.y>t.y && b.y<t.y+t.height){
                    t.active=false; bullets.splice(i,1); score++;
                }
            });
        }
    }


    ctx.fillStyle="white"; ctx.font="20px Arial"; ctx.fillText("Score: "+score,700,30);


    if(!gameOver) requestAnimationFrame(update);
    else {ctx.fillStyle="white"; ctx.font="30px Arial";ctx.fillText("Game Over! Score: "+score,200,150);ctx.fillText("Klik hier om terug",200,200);canvas.addEventListener("click",()=>location.reload());}
}
</script>


</body>
</html>
