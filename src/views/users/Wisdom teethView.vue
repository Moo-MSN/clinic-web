<script setup>
import UserLayout from "@/components/layouts/UserLayout.vue";
</script>
<template>
  <UserLayout>
    <div class="olumns-1 justify-center items-center w-full p-20">
      <div class="mb-8 text-center px-4">
        <h1 class="text-left text-2xl font-bold">
          การถอนฟันคืออะไร
          <div class="divider m-0 max-w-2xl"></div>
        </h1>
        <p class="text text-justify my-5">
          บริการถอนฟันทางทันตกรรมจะเป็นการรักษาสุขภาพช่องปากชนิดหนึ่งโดยการรักษาหลักคือการนำฟันที่ได้รับความเสียหายหนักมากๆ จนไม่สามารถรักษาได้แล้วนอกจากต้องถอนออกจากกระดูกเบ้าฟัน โดยสาเหตุหลักๆ
          ของคนไข้ที่ต้องถอนฟันมักจะมาจากปัญหาดังนี้
        </p>
        <ul class="list-decimal list text text-justify my-2 mx-8">
          <li>ฟันผุจนถึงชั้นโพรงประสาทฟัน</li>
          <li>เป็นโรคปริทันต์อักเสบรุนแรง (Advanced periodontal disease)</li>
          <li>ฟันน้ำนมไม่หลุดตามระยะเวลา ที่ส่งผลให้ฟันแท้ขึ้นไม่ได้และอาจทำให้ฟันแท้ขึ้นผิดตำแหน่ง</li>
          <li>ฟันที่ได้รับอุบัติเหตุ ฟันแตก ฟันหักแบบที่ไม่สามารถซ่อมแซมได้</li>
          <li>รากฟันหักจนไม่สามารถรักษาได้</li>
          <li>กระดูกขากรรไกรหัก</li>
          <li>ฟันที่มีพยาธิที่รากฟัน</li>
          <li>การถอนฟันตามแผนการรักษาแบบฉายรังสีรักษาและอาจต้องถอนในอนาคต</li>
          <li>มีปัญหาฟันคุด ฟันชน (Embedded or Impacted tooth) ฟันเกิน (Supernumerary tooth)</li>
          <li>ถอนฟันเนื่องจากผู้ป่วยมีภาวะที่ไม่สามารถใช้ฟันได้ และมีปัญหาติดเชื้อจากฟันและเหงือก</li>
          <li>การถอนฟันตามแผนจัดฟัน หรือตามแผนการใส่ฟัน</li>
        </ul>
      </div>

      <div class="mb-8 text-center px-4">
        <h1 class="text-left text-2xl font-bold">
          การผ่าฟันคุด ฟันฝัง คืออะไร?
          <div class="divider m-0 max-w-2xl"></div>
        </h1>
        <p class="text text-justify my-5">
          การผ่าฟันคุด คือการรักษาทางทันตกรรมเพื่อการผ่าตัดฟันที่ขึ้นที่บริเวณใต้เหงือกหรือในบางกรณีอาจจะขึ้นมาแล้วแต่ขึ้นมานิดเดียว โดยส่วยใหญ่ฟันคุดมักจะเป็นฟันกรามซี่ในสุด
          ในบางครั้งฟันคุดอาจฝังตัวอยู่ด้านใต้เงือกลึกมากที่ถึงแม้ว่าจะไม่ได้สร้างความเจ็บปวดให้คนไข้ แต่ก็จำเป็นที่จะต้องผ่าออกเนื่องจากฟันคุดสามารถกระทบต่อสุขภาพช่องปาก เช่น ทำให้เกิดโรคเหงือกอักเสบ
          ส่งผลต่อแนวฟันใกล้เคียง ทำให้ฟันผุ และยังสามารถส่งผลต่อถุงน้ำในบริเวณขากรรไกรได้เป็นต้น
        </p>
      </div>

      <div class="mb-8 text-center px-4">
        <h1 class="text-left text-2xl font-bold">
          ถอนฟันราคาเท่าไหร่ ?
          <div class="divider m-0 max-w-2xl"></div>
        </h1>
        <div class="overflow-x-auto">
          <table class="table table-zebra">
            <!-- head -->
            <thead>
              <tr class="text-center bg-purple-200">
                <th>บริการ</th>
                <th>ราคา</th>
              </tr>
            </thead>
            <tbody class="text-center">
              <!-- row 1 -->
              <tr>
                <td>ถอนฟัน</td>
                <td>500 - 900 บาท</td>
              </tr>
              <!-- row 2 -->
              <tr>
                <td>ถอนฟันยาก (กรอแบ่งฟัน/กรอกระดูก)</td>
                <td>1,200 - 1,500 บาท</td>
              </tr>
              <!-- row 3 -->
              <tr>
                <td>ถอนฟันคุด</td>
                <td>1,200 - 1,500 บาท</td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>

    </div>
  </UserLayout>
</template>
