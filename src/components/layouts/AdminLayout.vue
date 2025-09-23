<script setup>
import { RouterLink, useRoute } from "vue-router";
import { onMounted, ref } from "vue";

const route = useRoute();

const pageDatas = [
  {
    name: "Dashboard",
    routeName: "dashboard",
  },
  {
    name: "Appointments",
    routeName: "appointments",
  },
  {
    name: "Logout",
    routeName: "login",
  },
];

const currentPath = ref("");
currentPath.value = route.path;

onMounted ( () =>{
    currentPath.value = route.name;
}
)
</script>

<template>
  <div class="drawer lg:drawer-open">
    <input id="my-drawer-2" type="checkbox" class="drawer-toggle" />
    <div class="drawer-content">
      <!-- Page content here -->
      <slot></slot>
    </div>
    <!-- ส่วนนี้เอาไว้ทำ Responesive -->>
    <!-- <label for="my-drawer-2" class="btn btn-primary drawer-button lg:hidden">
      Open drawer
    </label> -->
    <div class="drawer-side">
      <label for="my-drawer-2" aria-label="close sidebar" class="drawer-overlay"></label>
      <ul class="menu bg-base-200 text-base-content min-h-full w-80 p-4">
        <!-- Sidebar content here -->
        <li class="text text-2xl font-semibold"><a> Admin </a></li>
        <li v-for="pageData in pageDatas">
          <RouterLink :to="{name: pageData.routeName}" :class=" currentPath === route.name? 'active' :' ' ">{{ pageData.name }} </RouterLink>
        </li>
      </ul>
    </div>
  </div>
</template>
