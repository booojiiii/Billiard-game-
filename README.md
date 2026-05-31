# Billiard-game-
I've created this sketch game on JS and wanna expand the facilities 
// Mobile Billiards Game with Working Pockets

let balls = [];
let cueBall;

let aiming = false;

const friction = 0.99;

let pockets = [];

function setup() {
  createCanvas(windowWidth, windowHeight);

  // Create pockets
  pockets = [
    { x: 20, y: 20 },
    { x: width / 2, y: 20 },
    { x: width - 20, y: 20 },
    { x: 20, y: height - 20 },
    { x: width / 2, y: height - 20 },
    { x: width - 20, y: height - 20 }
  ];

  // Cue ball
  cueBall = new Ball(
    width * 0.25,
    height / 2,
    color(255)
  );

  balls.push(cueBall);

  // Rack balls
  let startX = width * 0.7;
  let startY = height / 2;

  let spacing = 28;

  let colors = [
    color(255, 0, 0),
    color(0, 0, 255),
    color(255, 255, 0),
    color(255, 100, 0),
    color(180, 0, 255),
    color(0, 255, 255)
  ];

  let count = 0;

  for (let row = 0; row < 4; row++) {

    for (let col = 0; col <= row; col++) {

      let x = startX + row * spacing;
      let y = startY - row * 14 + col * spacing;

      balls.push(
        new Ball(
          x,
          y,
          colors[count % colors.length]
        )
      );

      count++;
    }
  }
}

function draw() {

  drawTable();

  // Update/display balls
  for (let b of balls) {
    b.update();
    b.display();
  }

  // Collisions
  for (let i = 0; i < balls.length; i++) {

    for (let j = i + 1; j < balls.length; j++) {
      collideBalls(balls[i], balls[j]);
    }
  }

  // Pocket checks
  checkPockets();

  // Aim line
  if (aiming) {

    stroke(255);
    strokeWeight(3);

    line(
      cueBall.x,
      cueBall.y,
      mouseX,
      mouseY
    );
  }

  drawUI();
}

function drawTable() {

  background(20, 120, 40);

  // Wooden border
  stroke(90, 50, 20);
  strokeWeight(20);
  noFill();

  rect(
    10,
    10,
    width - 20,
    height - 20
  );

  // Pockets
  fill(0);
  noStroke();

  for (let p of pockets) {
    circle(p.x, p.y, 42);
  }
}

class Ball {

  constructor(x, y, c) {

    this.x = x;
    this.y = y;

    this.vx = 0;
    this.vy = 0;

    this.r = 12;

    this.c = c;

    this.active = true;
  }

  update() {

    if (!this.active) return;

    this.x += this.vx;
    this.y += this.vy;

    this.vx *= friction;
    this.vy *= friction;

    // Stop tiny motion
    if (abs(this.vx) < 0.05) this.vx = 0;
    if (abs(this.vy) < 0.05) this.vy = 0;

    // Wall bounce
    if (
      this.x < this.r + 10 ||
      this.x > width - this.r - 10
    ) {
      this.vx *= -1;
    }

    if (
      this.y < this.r + 10 ||
      this.y > height - this.r - 10
    ) {
      this.vy *= -1;
    }
  }

  display() {

    if (!this.active) return;

    fill(this.c);
    noStroke();

    circle(
      this.x,
      this.y,
      this.r * 2
    );
  }
}

function collideBalls(a, b) {

  if (!a.active || !b.active) return;

  let dx = b.x - a.x;
  let dy = b.y - a.y;

  let distance = sqrt(dx * dx + dy * dy);

  let minDist = a.r + b.r;

  if (distance < minDist) {

    let angle = atan2(dy, dx);

    let targetX =
      a.x + cos(angle) * minDist;

    let targetY =
      a.y + sin(angle) * minDist;

    let ax = (targetX - b.x) * 0.05;
    let ay = (targetY - b.y) * 0.05;

    a.vx -= ax;
    a.vy -= ay;

    b.vx += ax;
    b.vy += ay;
  }
}

function checkPockets() {

  for (let b of balls) {

    if (!b.active) continue;

    for (let p of pockets) {

      let d = dist(
        b.x,
        b.y,
        p.x,
        p.y
      );

      // Ball falls into pocket
      if (d < 22) {

        // Cue ball reset
        if (b === cueBall) {

          b.x = width * 0.25;
          b.y = height / 2;

          b.vx = 0;
          b.vy = 0;

        } else {

          // Remove normal balls
          b.active = false;
        }
      }
    }
  }
}

function mousePressed() {

  let d = dist(
    mouseX,
    mouseY,
    cueBall.x,
    cueBall.y
  );

  if (d < 40 && ballsStopped()) {
    aiming = true;
  }
}

function mouseReleased() {

  if (aiming) {

    let forceX = cueBall.x - mouseX;
    let forceY = cueBall.y - mouseY;

    cueBall.vx = forceX * 0.08;
    cueBall.vy = forceY * 0.08;

    aiming = false;
  }
}

function touchStarted() {
  mousePressed();
  return false;
}

function touchEnded() {
  mouseReleased();
  return false;
}

function ballsStopped() {

  for (let b of balls) {

    if (
      abs(b.vx) > 0.1 ||
      abs(b.vy) > 0.1
    ) {
      return false;
    }
  }

  return true;
}

function drawUI() {

  fill(255);
  textSize(20);
  textAlign(CENTER);

  text(
    "Drag from white ball to shoot",
    width / 2,
    35
  );
}

function windowResized() {
  resizeCanvas(windowWidth, windowHeight);
}
