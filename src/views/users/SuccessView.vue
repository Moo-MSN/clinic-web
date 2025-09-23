<script setup>
import UserLayout from "@/components/layouts/UserLayout.vue";
import { RouterLink } from "vue-router";
</script>

<template>
  <UserLayout>
    <div class="flex justify-center my-20">
      <fieldset class="fieldset  bg-base-200 border-base-300 rounded-box w-xl border p-4">
        <legend class="fieldset-legend text-2xl">ประวัติของคุณถูกส่งเรียบร้อยแล้ว :</legend>

        <fieldset class="fieldset-legend text-lg">ชื่อของคุณ Name :</fieldset>
        <input type="text" class="input validator w-xl" />

        <fieldset class="fieldset">
          <legend class="fieldset-legend text-lg">เพศ Gender :</legend>
          <input class="input w-xl" type="text" />
        </fieldset>

        <legend class="fieldset-legend text-lg">เบอร์ติดต่อ Tel :</legend>
        <input type="tel" class="input validator tabular-nums w-xl" />

        <legend class="fieldset-legend text-lg">E-mail ติดต่อ :</legend>
        <input class="input validator w-xl" />

        <legend class="fieldset-legend text-lg">เรื่องที่ต้องการปรึกษา optional :</legend>
        <textarea class="textarea w-xl"></textarea>

        <RouterLink :to="{ name: 'home' }" class="btn btn-primary btn-lg my-3 text-lg">กลับไปหน้าหลัก</RouterLink>
      </fieldset>
    </div>
  </UserLayout>
</template>
