<template>
  <div class="resume">
    <!-- Profile Section -->
    <header class="header">
      <img :src="resume.profile.photo" alt="Profile photo" class="photo" />
      <h1>{{ resume.profile.name }}</h1>
      <h2>{{ resume.profile.role }}</h2>
    </header>

    <!-- Contact Section -->
    <section class="contact">
      <h3>Contact</h3>
      <ul>
        <li v-for="(item, index) in resume.contact" :key="index">{{ item }}</li>
      </ul>
    </section>

    <!-- Skills Section -->
    <section class="skills">
      <h3>Skills</h3>
      <ul>
        <li v-for="(skill, index) in resume.skills" :key="index">{{ skill }}</li>
      </ul>
    </section>

    <!-- Summary Section -->
    <section class="summary">
      <h3>Summary</h3>
      <p>{{ resume.summary }}</p>
    </section>

    <!-- Experience Section -->
    <section class="experience">
      <h3>Experience</h3>
      <div v-for="(job, index) in resume.experience" :key="index" class="job">
        <h4>{{ job.title }} — {{ job.company }}</h4>
        <p><em>{{ job.location }}</em> ({{ job.start }} - {{ job.end }})</p>
        <ul>
          <li v-for="(bullet, i) in job.bullets" :key="i">{{ bullet }}</li>
        </ul>
      </div>
    </section>

    <!-- Education Section -->
    <section class="education">
      <h3>Education</h3>
      <div v-for="(edu, index) in resume.education" :key="index">
        <h4>{{ edu.school }}</h4>
        <p>{{ edu.degree }} — {{ edu.years }}</p>
      </div>
    </section>
  </div>
</template>

<script>
import resume from "../data/resume";

export default {
  name: "ResumePage",
  data() {
    return {
      resume,
    };
  },
};
</script>

<style scoped>
/* Base Styling */
.resume {
  max-width: 800px;
  margin: 2rem auto;
  font-family: "Georgia", "Times New Roman", serif;
  line-height: 1.6;
  background-color: #fdfbf7; /* light cream */
  color: #1a2a44; /* navy text */
  padding: 2rem;
  border-radius: 12px;
  box-shadow: 0 4px 12px rgba(0,0,0,0.1);
}

/* Header */
.header {
  text-align: center;
  margin-bottom: 2rem;
}
.photo {
  width: 150px;
  border-radius: 50%;
  border: 4px solid #1a2a44; /* navy border */
}
h1 {
  margin: 0.5rem 0;
  font-size: 2rem;
}
h2 {
  font-weight: normal;
  color: #3b4a6b; /* lighter navy */
  margin-bottom: 1rem;
}

/* Section Titles */
h3 {
  color: #ffffff;
  background-color: #1a2a44; /* navy bg */
  padding: 0.3rem 0.8rem;
  border-radius: 6px;
  display: inline-block;
  margin-bottom: 0.8rem;
}

/* Lists */
ul {
  padding-left: 1.5rem;
}
li {
  margin-bottom: 0.3rem;
}

/* Job entries */
.job {
  margin-bottom: 1.5rem;
}
.job h4 {
  font-size: 1.1rem;
  color: #1a2a44;
}
</style>
