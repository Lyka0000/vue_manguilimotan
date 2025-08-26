<template>
  <div>
  <h2>Prelim Exam</h2>

  <Students />
  <Greeting />
  </div>

</template>
<script>
import Students from "./components/Students.vue";
import Greeting from "./components/Greeting.vue";

export default { name: "App", components: { Greeting },
 data() { return { students: ["Ana", "Ben", "Carlo"],
 showList: true, studentScores: [ { name: "Ana", score: 95 },
 { name: "Ben", score: 82 }, { name: "Carlo", score: 65 } ] }; },
 computed: { passingStudents() { return this.studentScores.filter(s => s.score >= 70).length; } },
 methods: { toggleList() { this.showList = !this.showList; } } };
 </script>

