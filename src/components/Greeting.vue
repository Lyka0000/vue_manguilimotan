<template>
<div>
  <h2>Hello from Greeting Component</h2>
  <p>Hello, {{ username }}</p>
  <p>Uppercase: {{ toUpper(username) }}</p>
  <p>Lowercase: {{ toLower(username) }}</p>
</div>
</template>

<script>
 import { toUpper, toLower } from "../utils/stringUtils.js";
  export default { name: "Greeting", props: { username: { type: String, required: true } },
   methods: { toUpper, toLower } };
    </script>
