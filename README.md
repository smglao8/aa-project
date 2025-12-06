# aa-project
yes
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>AA Group - Home</title>
  <style>
    :root {
      --primary: #23415a;
      --secondary: #1a2f44;
      --light: #e7eff5;
      --text: #333;
    }

    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background-color: #f2f5f8;
      color: var(--text);
    }

    header {
      background: var(--primary);
      color: white;
      padding: 40px 20px;
      text-align: center;
    }

    nav {
      background: var(--secondary);
      display: flex;
      justify-content: center;
      flex-wrap: wrap;
      padding: 15px;
    }

    nav a {
      color: white;
      margin: 8px 12px;
      text-decoration: none;
      font-weight: bold;
      padding: 10px 16px;
      border-radius: 6px;
      transition: background 0.3s;
    }

    nav a:hover {
      background: #314b66;
    }

    .hero {
      padding: 80px 20px;
      text-align: center;
      background: var(--light);
    }

    .container {
      max-width: 1000px;
      margin: 30px auto;
      padding: 25px;
      background: white;
      border-radius: 12px;
      box-shadow: 0 2px 8px rgba(0,0,0,0.1);
    }

    h2 {
      margin-top: 0;
      color: var(--primary);
    }

    ul li {
      margin: 10px 0;
      padding: 10px;
      background: #f7fafc;
      border-radius: 6px;
      border: 1px solid #dce3e9;
    }

    footer {
      text-align: center;
      padding: 25px;
      background: var(--primary);
      color: white;
      margin-top: 50px;
    }

    /* Responsive */
    @media(max-width: 700px) {
      header h1 {
        font-size: 24px;
      }

      .container {
        margin: 20px;
      }
    }
  </style>
</head>
<body>
  <header>
    <h1>Alcoholics Anonymous Group</h1>
    <p>Hope • Strength • Support</p>
  </header>

  <nav>
    <a href="#home">Home</a>
    <a href="#meetings">Meetings</a>
    <a href="#newcomers">Newcomers</a>
    <a href="#resources">Resources</a>
    <a href="#contact">Contact</a>
  </nav>

  <section class="hero" id="home">
    <h2>You Are Not Alone</h2>
    <p>AA is a fellowship of people helping each other find freedom from alcoholism.</p>
  </section>

  <div class="container" id="meetings">
    <h2>Meeting Schedule</h2>
    <ul>
      <li>Monday — 7:00 PM — Community Hall</li>
      <li>Wednesday — 8:00 PM — Serenity Room</li>
      <li>Friday — 7:30 PM — Online (Zoom)</li>
      <li>Saturday — 10:00 AM — Sunrise Group</li>
    </ul>
  </div>

  <div class="container" id="newcomers">
    <h2>For Newcomers</h2>
    <p>Welcome! No fees, no signup, no pressure. Just show up — AA is open to all who want help with alcoholism.</p>
    <p>Meetings include sharing, support, and a safe space to begin recovery.</p>
  </div>

  <div class="container" id="resources">
    <h2>Resources</h2>
    <ul>
      <li>AA Big Book (PDF)</li>
      <li>12 Steps & 12 Traditions</li>
      <li>Local AA District Information</li>
      <li>Beginner pamphlets & guidance</li>
    </ul>
  </div>

  <div class="container" id="contact">
    <h2>Contact Us</h2>
    <p>Email: yourgroup@example.com</p>
    <p>Hotline: (000) 000-0000</p>
    <p>We are here to help — anonymously and without judgment.</p>
  </div>

  <footer>
    <p>© 2025 Alcoholics Anonymous Group</p>
  </footer>
</body>
</html>
