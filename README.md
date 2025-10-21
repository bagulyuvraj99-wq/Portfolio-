# Portfolio-<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Edited by Yuvi | Cinematic Video Editor</title>
  <link href="https://fonts.googleapis.com/css2?family=Roboto:wght@400;700&display=swap" rel="stylesheet">
  <style>
    /* Reset & Fonts */
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body { font-family: 'Roboto', sans-serif; background-color: #0d0d0d; color: #fff; line-height: 1.6; }
    a { color: #ff4c4c; text-decoration: none; transition: 0.3s; }
    a:hover { color: #fff; }

    /* Header */
    header { display: flex; flex-direction: column; justify-content: center; align-items: center; height: 100vh; text-align: center; background: linear-gradient(180deg, #0d0d0d, #1a1a1a); }
    header h1 { font-size: 3rem; letter-spacing: 2px; animation: fadeIn 2s ease-in-out forwards; opacity: 0; }
    header p { font-size: 1.2rem; margin-top: 10px; color: #ff4c4c; animation: fadeIn 3s ease-in-out forwards; opacity: 0; }

    @keyframes fadeIn {
      to { opacity: 1; }
    }

    /* Sections */
    section { padding: 80px 20px; max-width: 1000px; margin: auto; }

    h2 { font-size: 2rem; color: #ff4c4c; margin-bottom: 20px; text-align: center; }

    /* About */
    #about p { text-align: center; font-size: 1.1rem; }

    /* Skills */
    #skills ul { display: flex; flex-wrap: wrap; justify-content: center; list-style: none; }
    #skills li { background: #1a1a1a; padding: 10px 20px; margin: 10px; border-radius: 8px; border: 1px solid #ff4c4c; transition: 0.3s; }
    #skills li:hover { background: #ff4c4c; color: #0d0d0d; cursor: default; }

    /* Work */
    #work .project { background: #1a1a1a; padding: 15px; margin: 15px 0; border-radius: 8px; border-left: 4px solid #ff4c4c; transition: 0.3s; }
    #work .project:hover { background: #ff4c4c; color: #0d0d0d; }

    /* Services */
    #services ul { list-style: none; display: flex; flex-wrap: wrap; justify-content: center; }
    #services li { background: #1a1a1a; padding: 15px 25px; margin: 10px; border-radius: 8px; border: 1px solid #ff4c4c; text-align: center; transition: 0.3s; }
    #services li:hover { background: #ff4c4c; color: #0d0d0d; cursor: default; }

    /* Contact */
    #contact p { text-align: center; font-size: 1.1rem; margin: 10px 0; }

    /* Footer */
    footer { text-align: center; padding: 20px; border-top: 1px solid #333; font-size: 0.9rem; color: #aaa; }

    /* Responsive */
    @media(max-width:768px){
      header h1 { font-size: 2.2rem; }
      header p { font-size: 1rem; }
    }
  </style>
</head>
<body>

  <!-- Header -->
  <header>
    <h1>Edited by Yuvi</h1>
    <p>Cinematic Video Editor | High-Energy Reels & Short Films</p>
  </header>

  <!-- About Section -->
  <section id="about">
    <h2>About Me</h2>
    <p>Hey! I’m <strong>Yuvi</strong>, a passionate video editor who turns raw clips into cinematic stories. I specialize in creating fast-paced, energetic edits for <strong>reels, YouTube videos, promotional content, and short films</strong>. With CapCut and a creative eye, I make every frame look professional and impactful.</p>
  </section>

  <!-- Skills Section -->
  <section id="skills">
    <h2>Skills</h2>
    <ul>
      <li>CapCut Pro Editing</li>
      <li>Beat Sync & Transitions</li>
      <li>Color Grading</li>
      <li>Cinematic Cuts & Effects</li>
      <li>Promotional & YouTube Video Edits</li>
      <li>High-Energy Reels</li>
    </ul>
  </section>

  <!-- Work Section -->
  <section id="work">
    <h2>My Work</h2>
    <div class="project"><a href="#">Reel 1 – Cinematic Travel Edit</a></div>
    <div class="project"><a href="#">Reel 2 – High-Energy Transition Reel</a></div>
    <div class="project"><a href="#">Promo Edit – Client Project</a></div>
  </section>

  <!-- Services Section -->
  <section id="services">
    <h2>Services</h2>
    <ul>
      <li>Reel Editing</li>
      <li>YouTube Video Editing</li>
      <li>Cinematic & Short Film Edits</li>
      <li>Promotional Video Editing</li>
      <li>Color Grading & Enhancement</li>
    </ul>
  </section>

  <!-- Contact Section -->
  <section id="contact">
    <h2>Contact Me</h2>
    <p>Email: <a href="mailto:bagulyuvraj99@gmail.com">bagulyuvraj99@gmail.com</a></p>
    <p>WhatsApp: <a href="https://wa.me/919409422632" target="_blank">+91 94094 22632</a></p>
  </section>

  <!-- Footer -->
  <footer>
    &copy; 2025 Edited by Yuvi. All Rights Reserved.
  </footer>

</body>
</html>
