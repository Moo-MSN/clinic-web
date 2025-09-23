<script setup>

import { RouterLink } from 'vue-router';


</script>

<template>
  <div class="mockup-window border border-base-300 w-full"> 
    <div class="flex flex-col items-center place-content-center border-t border-base-300 h-80 w-full mx-auto ">
    <fieldset class="fieldset bg-base-200 border-base-300 rounded-box w-xs border p-4">
  <legend class="fieldset-legend">Admin Login</legend>

  <label class="label">Email</label>
  <input type="email" class="input" placeholder="Email" />

  <label class="label">Password</label>
  <input type="password" class="input" placeholder="Password" />

  <RouterLink :to="{name : 'dashboard'}" class="btn btn-neutral mt-4">Login</RouterLink>
</fieldset>
    </div>
  </div>
</template>
