const canvas = document.getElementById("game");
canvas.setAttribute("tabindex", "0");
canvas.style.outline = "none";
canvas.focus();
canvas.addEventListener("click", () => canvas.focus());


const ctx = canvas.getContext("2d");


let player, bullets, enemyBullets, targets, score, highScore, stars;
let paused = false;


highScore = 0;


function resetGame() {
  if (score > highScore) highScore = score;


  player = { x: 230, y: 550, w: 40, h: 20 };
  bullets = [];
  enemyBullets = [];
  targets = [];
  score = 0;


  for (let i = 0; i < 5; i++) {
    targets.push({ x: 30 + i * 90, y: 50, w: 40, h: 20, s: 2 });
  }


  stars = [];
  for (let i = 0; i < 80; i++) {
    stars.push({
      x: Math.random() * canvas.width,
      y: Math.random() * canvas.height,
      s: Math.random() * 2 + 1
    });
  }
}


resetGame();


// PLAYER CONTROLS
canvas.addEventListener("keydown", e => {
  if (paused) return;
  if (e.key === "ArrowLeft") player.x -= 20;
  if (e.key === "ArrowRight") player.x += 20;
  if (e.key === " ") bullets.push({ x: player.x + 18, y: player.y, w: 4, h: 10 });
});


// PAUSE BUTTON CLICK
canvas.addEventListener("click", e => {
  // BIGGER BUTTON, HIGHER UP
  if (e.offsetX < 120 && e.offsetY > canvas.height - 80) {
    paused = !paused;
  }
});


// ENEMY FIRE
setInterval(() => {
  if (paused) return;
  targets.forEach(t => {
    enemyBullets.push({
      x: t.x + t.w / 2 - 2,
      y: t.y + t.h,
      w: 4,
      h: 10
    });
  });
}, 3000);


function update() {
  if (paused) return;


  stars.forEach(s => {
    s.y += s.s * 0.5;
    if (s.y > canvas.height) {
      s.y = 0;
      s.x = Math.random() * canvas.width;
    }
  });


  bullets.forEach(b => b.y -= 5);
  enemyBullets.forEach(b => b.y += 4);


  targets.forEach(t => {
    t.x += t.s;
    if (t.x <= 0 || t.x + t.w >= canvas.width) t.s *= -1;
  });


  // PLAYER HIT
  enemyBullets.forEach(b => {
    if (
      b.x < player.x + player.w &&
      b.x + b.w > player.x &&
      b.y < player.y + player.h &&
      b.y + b.h > player.y
    ) resetGame();
  });


  // PLAYER BULLET HITS TARGET
  bullets.forEach((b, bi) => {
    targets.forEach((t, ti) => {
      if (
        b.x < t.x + t.w &&
        b.x + b.w > t.x &&
        b.y < t.y + t.h &&
        b.y + b.h > t.y
      ) {
        bullets.splice(bi, 1);
        targets.splice(ti, 1);
        score++;


        targets.push({
          x: Math.random() * (canvas.width - 40),
          y: 50,
          w: 40,
          h: 20,
          s: 2 * (Math.random() < 0.5 ? 1 : -1)
        });
      }
    });
  });


  bullets = bullets.filter(b => b.y > 0);
  enemyBullets = enemyBullets.filter(b => b.y < canvas.height);
}


function draw() {
  ctx.clearRect(0, 0, canvas.width, canvas.height);


  // SPACE BACKGROUND
  ctx.fillStyle = "white";
  stars.forEach(s => ctx.fillRect(s.x, s.y, s.s, s.s));


  // PLAYER
  ctx.fillStyle = "lime";
  ctx.fillRect(player.x, player.y, player.w, player.h);


  // PLAYER BULLETS
  ctx.fillStyle = "red";
  bullets.forEach(b => ctx.fillRect(b.x, b.y, b.w, b.h));


  // ENEMY BULLETS
  ctx.fillStyle = "yellow";
  enemyBullets.forEach(b => ctx.fillRect(b.x, b.y, b.w, b.h));


  // TARGETS
  ctx.fillStyle = "white";
  targets.forEach(t => ctx.fillRect(t.x, t.y, t.w, t.h));


  // SCORE
  ctx.fillStyle = "lime";
  ctx.font = "20px Arial";
  ctx.fillText("Score: " + score, 10, 20);
  ctx.fillText("High Score: " + highScore, canvas.width - 160, 20);


  // PAUSE BUTTON (BIG + VISIBLE)
  ctx.fillStyle = paused ? "orange" : "gray";
  ctx.fillRect(10, canvas.height - 70, 110, 50);
  ctx.fillStyle = "black";
  ctx.font = "22px Arial";
  ctx.fillText(paused ? "PLAY" : "PAUSE", 20, canvas.height - 38);
}


function loop() {
  update();
  draw();
  requestAnimationFrame(loop);
}


loop();
