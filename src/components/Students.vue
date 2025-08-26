<!-- Part 1
step1 node -v
step2 npm -v
step3 npm create vite@latest
      create project_folder_name
      choose framework
      choose variant
step 4 cd project_folder_name
step 5 npm install
 -->

<template>
<div>
<h2>Student Names</h2>
<ul> <li v-for="(student, index) in students" :key="index"> {{ student }} </li> </ul>

<!-- Part 3 Conditional Rendering --> <button @click="toggleList">Toggle List</button>
<ul v-if="showList"> <li v-for="(student, index) in students" :key="index"> {{ student }} </li> </ul>

 <!-- Part 4 Computed Property --> <h3>Passing Students: {{ passingStudents }}</h3> <ul>
<	li v-for="s in studentScores" :key="s.name" :class="{ highlight: s.score >= 90 }"> {{ s.name }} – {{ s.score }}> </li> </ul>

<!-- Part 5 Create Component --> <Greeting :username="'Lykamae'" /> </div> </template>

<script> import Greeting from "./components/Greeting.vue"; export default { name: "App", components: { Greeting }, data() { return { students: ["Ana", "Ben", "Carlo"], showList: true, studentScores: [ { name: "Ana", score: 95 }, { name: "Ben", score: 82 }, { name: "Carlo", score: 65 } ] }; }, computed: { passingStudents() { return this.studentScores.filter(s => s.score >= 70).length; } }, methods: { toggleList() { this.showList = !this.showList; } } }; </script> <style> .highlight { color: green; font-weight: bold; } </style>

  <style>
  .highlight {
    color: green; font-weight: bold;
     }
   </style>





























