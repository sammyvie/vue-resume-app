<template>
  <div id="app">
    <nav>
      <router-link to="/">Home</router-link>
      <router-link to="/resume">Resume</router-link>
      <a href="https://github.com/" target="_blank">GitHub</a>
    </nav>
    <main>
      <router-view />
    </main>
  </div>
</template>

<script>
export default {
  name: "App",
};
</script>

<style>
body {
  margin: 0;
  font-family: "Georgia", "Times New Roman", serif; /* Elegant font */
  background: #fdfcf7; /* Light cream background for the whole app */
  color: #0a2540; /* Navy text */
}

/* Navbar */
nav {
  background: #0a2540; /* Navy navbar */
  padding: 1rem;
  display: flex;
  justify-content: center;
  gap: 1rem;
}

nav a {
  color: #fdfcf7; /* Cream text */
  text-decoration: none;
  padding: 0.5rem 1rem;
  border-radius: 8px;
  transition: background 0.3s;
}

nav a.router-link-active {
  background: #364f6b; /* Lighter navy for active link */
  color: #fdfcf7;
}

main {
  padding: 2rem;
}
</style>
