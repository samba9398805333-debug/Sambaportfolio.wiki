
<aside class="sidebar">
  <h2>My Portfolio</h2>
  <p class="name">Naidu Sambasivarao</p>

  <nav>
    <a href="#home">🏠 Home</a>
    <a href="#about">👤 About Me</a>
    <a href="#skills">💻 My Skills</a>
    <a href="#projects">🚀 Projects</a>
    <a href="#contact">📞 Contact</a>
  </nav>
</aside>

<style>
.sidebar {
  position: fixed;
  left: 0;
  top: 0;
  width: 220px;
  height: 100vh;
  background: #111827;
  padding: 25px 15px;
  box-sizing: border-box;
  z-index: 1000;
}

.sidebar h2 {
  color: #38bdf8;
  text-align: center;
}

.name {
  color: white;
  text-align: center;
  margin-bottom: 35px;
}

.sidebar nav a {
  display: block;
  color: white;
  text-decoration: none;
  padding: 14px;
  margin: 8px 0;
  border-radius: 8px;
  transition: 0.3s;
}

.sidebar nav a:hover {
  background: #0284c7;
  transform: translateX(5px);
}

/* Leave room for sidebar */
body {
  margin-left: 220px;
}

@media (max-width: 650px) {
  .sidebar {
    position: relative;
    width: 100%;
    height: auto;
  }

  .sidebar nav {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
  }

  .sidebar nav a {
    padding: 10px;
  }

  body {
    margin-left: 0;
  }
}
</style>
