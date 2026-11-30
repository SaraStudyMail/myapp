<script setup>
import { ref, onMounted } from 'vue'

// [เพิ่มใหม่] ใช้ ref() สร้างตัวแปรเก็บชื่อจังหวัดที่กำลังเลือกอยู่ (ตั้งค่าเริ่มต้นเป็น 'น่าน')
const selectedProvince = ref('น่าน')

const weather = ref([])
const loading = ref(true)
const error = ref('')

// [เปลี่ยนจาก districts เดิม] เปลี่ยนจากตัวแปรเก็บอำเภอแค่จังหวัดน่าน มาเป็นอ็อบเจกต์ provinces
// เพื่อเก็บรายชื่ออำเภอและพิกัด (lat, lon) ของภาคเหนือทั้ง 9 จังหวัด แยกตามชื่อจังหวัด
const provinces = {
  เชียงราย: [
    { name: 'เมืองเชียงราย', lat: 19.92, lon: 99.79 },
    { name: 'เวียงชัย', lat: 19.87, lon: 100.00 },
    { name: 'เชียงของ', lat: 20.14, lon: 100.34 },
    { name: 'เทิง', lat: 19.69, lon: 100.20 },
    { name: 'พาน', lat: 19.57, lon: 99.76 },
    { name: 'ป่าแดด', lat: 19.51, lon: 99.98 },
    { name: 'แม่จัน', lat: 20.18, lon: 99.86 },
    { name: 'เชียงแสน', lat: 20.26, lon: 100.16 },
    { name: 'แม่สาย', lat: 20.36, lon: 99.92 },
    { name: 'แม่สรวย', lat: 19.69, lon: 99.48 },
    { name: 'เวียงป่าเป้า', lat: 19.29, lon: 99.44 },
    { name: 'พญาเม็งราย', lat: 19.87, lon: 100.16 },
    { name: 'เวียงแก่น', lat: 20.00, lon: 100.47 },
    { name: 'ขุนตาล', lat: 19.86, lon: 100.28 },
    { name: 'แม่ฟ้าหลวง', lat: 20.23, lon: 99.64 },
    { name: 'แม่ลาว', lat: 19.77, lon: 99.71 },
    { name: 'เวียงเชียงรุ้ง', lat: 20.02, lon: 100.07 },
    { name: 'ดอยหลวง', lat: 20.14, lon: 100.12 }
  ],
  เชียงใหม่: [
    { name: 'เมืองเชียงใหม่', lat: 18.79, lon: 98.97 },
    { name: 'จอมทอง', lat: 18.37, lon: 98.61 },
    { name: 'แม่แจ่ม', lat: 18.67, lon: 98.31 },
    { name: 'เชียงดาว', lat: 19.51, lon: 98.91 },
    { name: 'ดอยสะเก็ด', lat: 18.94, lon: 99.22 },
    { name: 'แม่แตง', lat: 19.18, lon: 98.86 },
    { name: 'แม่ริม', lat: 18.94, lon: 98.88 },
    { name: 'สะเมิง', lat: 18.91, lon: 98.64 },
    { name: 'ฝาง', lat: 19.88, lon: 99.17 },
    { name: 'แม่อาย', lat: 20.00, lon: 99.34 },
    { name: 'พร้าว', lat: 19.29, lon: 99.22 },
    { name: 'สันป่าตอง', lat: 18.61, lon: 98.88 },
    { name: 'สันกำแพง', lat: 18.74, lon: 99.16 },
    { name: 'สันทราย', lat: 18.95, lon: 99.03 },
    { name: 'หางดง', lat: 18.74, lon: 98.89 },
    { name: 'ฮอด', lat: 18.12, lon: 98.48 },
    { name: 'ดอยเต่า', lat: 17.90, lon: 98.66 },
    { name: 'อมก๋อย', lat: 17.69, lon: 98.34 },
    { name: 'สารภี', lat: 18.69, lon: 99.02 },
    { name: 'เวียงแหง', lat: 19.59, lon: 98.66 },
    { name: 'ไชยปราการ', lat: 19.68, lon: 99.18 },
    { name: 'แม่วาง', lat: 18.67, lon: 98.66 },
    { name: 'แม่ออน', lat: 18.74, lon: 99.30 },
    { name: 'ดอยหล่อ', lat: 18.53, lon: 98.76 },
    { name: 'กัลยาณิวัฒนา', lat: 19.07, lon: 98.29 }
  ],
  น่าน: [
    { name: 'เมืองน่าน', lat: 18.78, lon: 100.78 },
    { name: 'ภูเพียง', lat: 18.76, lon: 100.84 },
    { name: 'แม่จริม', lat: 18.70, lon: 101.00 },
    { name: 'บ้านหลวง', lat: 18.85, lon: 100.45 },
    { name: 'นาน้อย', lat: 18.32, lon: 100.72 },
    { name: 'นาหมื่น', lat: 18.19, lon: 100.66 },
    { name: 'เวียงสา', lat: 18.57, lon: 100.75 },
    { name: 'สันติสุข', lat: 18.93, lon: 100.94 },
    { name: 'ท่าวังผา', lat: 19.12, lon: 100.81 },
    { name: 'ปัว', lat: 19.18, lon: 100.91 },
    { name: 'บ่อเกลือ', lat: 19.15, lon: 101.16 },
    { name: 'เชียงกลาง', lat: 19.29, lon: 100.87 },
    { name: 'สองแคว', lat: 19.36, lon: 100.70 },
    { name: 'ทุ่งช้าง', lat: 19.39, lon: 100.88 },
    { name: 'เฉลิมพระเกียรติ', lat: 19.58, lon: 101.08 }
  ],
  พะเยา: [
    { name: 'เมืองพะเยา', lat: 19.14, lon: 99.87 },
    { name: 'จุน', lat: 19.37, lon: 100.15 },
    { name: 'เชียงคำ', lat: 19.47, lon: 100.34 },
    { name: 'เชียงม่วน', lat: 18.94, lon: 100.28 },
    { name: 'ดอกคำใต้', lat: 19.11, lon: 100.06 },
    { name: 'ปง', lat: 19.19, lon: 100.39 },
    { name: 'แม่ใจ', lat: 19.38, lon: 99.80 },
    { name: 'ภูซาง', lat: 19.62, lon: 100.37 },
    { name: 'ภูกามยาว', lat: 19.32, lon: 99.97 }
  ],
  แพร่: [
    { name: 'เมืองแพร่', lat: 18.11, lon: 100.25 },
    { name: 'ร้องกวาง', lat: 18.33, lon: 100.38 },
    { name: 'ลอง', lat: 18.13, lon: 99.89 },
    { name: 'สูงเม่น', lat: 18.04, lon: 100.13 },
    { name: 'เด่นชัย', lat: 17.92, lon: 100.02 },
    { name: 'สอง', lat: 18.58, lon: 100.22 },
    { name: 'วังชิ้น', lat: 17.86, lon: 99.64 },
    { name: 'หนองม่วงไข่', lat: 18.29, lon: 100.15 }
  ],
  แม่ฮ่องสอน: [
    { name: 'เมืองแม่ฮ่องสอน', lat: 19.28, lon: 98.02 },
    { name: 'ขุนยวม', lat: 18.83, lon: 97.90 },
    { name: 'ปาย', lat: 19.32, lon: 98.42 },
    { name: 'แม่สะเรียง', lat: 18.28, lon: 97.78 },
    { name: 'แม่ลาน้อย', lat: 18.48, lon: 97.99 },
    { name: 'สบเมย', lat: 17.91, lon: 97.97 },
    { name: 'ปางมะผ้า', lat: 19.61, lon: 98.21 }
  ],
  ลำปาง: [
    { name: 'เมืองลำปาง', lat: 18.41, lon: 99.54 },
    { name: 'แม่เมาะ', lat: 18.40, lon: 99.83 },
    { name: 'เกาะคา', lat: 18.14, lon: 99.35 },
    { name: 'เสริมงาม', lat: 18.09, lon: 99.16 },
    { name: 'งาว', lat: 18.75, lon: 99.93 },
    { name: 'แจ้ห่ม', lat: 18.74, lon: 99.65 },
    { name: 'วังเหนือ', lat: 19.14, lon: 99.64 },
    { name: 'เถิน', lat: 17.56, lon: 99.29 },
    { name: 'แม่พริก', lat: 17.50, lon: 99.06 },
    { name: 'แม่ทะ', lat: 18.11, lon: 99.58 },
    { name: 'สบปราบ', lat: 17.89, lon: 99.34 },
    { name: 'ห้างฉัตร', lat: 18.35, lon: 99.28 },
    { name: 'เมืองปาน', lat: 18.79, lon: 99.45 }
  ],
  ลำพูน: [
    { name: 'เมืองลำพูน', lat: 18.55, lon: 99.07 },
    { name: 'แม่ทา', lat: 18.39, lon: 99.09 },
    { name: 'บ้านโฮ่ง', lat: 18.26, lon: 98.83 },
    { name: 'ลี้', lat: 17.79, lon: 98.89 },
    { name: 'ทุ่งหัวช้าง', lat: 17.98, lon: 99.06 },
    { name: 'ป่าซาง', lat: 18.42, lon: 98.89 },
    { name: 'บ้านธิ', lat: 18.65, lon: 99.16 },
    { name: 'เวียงหนองล่อง', lat: 18.42, lon: 98.75 }
  ],
  อุตรดิตถ์: [
    { name: 'เมืองอุตรดิตถ์', lat: 17.69, lon: 100.18 },
    { name: 'ตรอน', lat: 17.46, lon: 100.12 },
    { name: 'ท่าปลา', lat: 17.86, lon: 100.47 },
    { name: 'น้ำปาด', lat: 17.70, lon: 100.73 },
    { name: 'ฟากท่า', lat: 18.00, lon: 100.89 },
    { name: 'บ้านโคก', lat: 18.15, lon: 101.07 },
    { name: 'พิชัย', lat: 17.30, lon: 100.13 },
    { name: 'ลับแล', lat: 17.65, lon: 100.02 },
    { name: 'ทองแสนขัน', lat: 17.50, lon: 100.39 }
  ]
}

function buildUrl() {
  // [เพิ่มใหม่] ดึงรายการอำเภอของจังหวัดที่เลือกอยู่ (selectedProvince.value) ออกมาจาก provinces เพื่อใช้สร้างลิงก์ API
  const districts = provinces[selectedProvince.value]
  const params = new URLSearchParams({
    latitude: districts.map(d => d.lat).join(','),
    longitude: districts.map(d => d.lon).join(','),
    current: 'temperature_2m,relative_humidity_2m,weather_code',
    timezone: 'Asia/Bangkok',
  })
  return 'https://api.open-meteo.com/v1/forecast?' + params
}

async function loadWeather() {
  loading.value = true
  error.value = ''

  try {
    const res = await fetch(buildUrl())
    if (!res.ok) throw new Error('HTTP ' + res.status)

    const data = await res.json()
    // [เพิ่มใหม่] ดึงรายการอำเภอของจังหวัดที่เลือกอยู่ มาจับคู่กับข้อมูลอากาศที่ API ส่งกลับมา
    const districts = provinces[selectedProvince.value]
    weather.value = districts.map((d, i) => ({
      ...d,
      ...data[i].current,
    }))
  } catch (e) {
    error.value = 'โหลดข้อมูลไม่สำเร็จ: ' + e.message
  } finally {
    loading.value = false
  }
}

function weatherText(code) {
  if (code === 0) return { text: 'ท้องฟ้าแจ่มใส', icon: '☀️' }
  if (code <= 2) return { text: 'มีเมฆบางส่วน', icon: '⛅' }
  if (code === 3) return { text: 'เมฆมาก', icon: '☁️' }
  if (code <= 48) return { text: 'หมอก', icon: '🌫️' }
  if (code <= 67) return { text: 'ฝนตก', icon: '🌧️' }
  if (code <= 82) return { text: 'ฝนตกเป็นช่วง ๆ', icon: '🌦️' }
  return { text: 'พายุฝนฟ้าคะนอง', icon: '⛈️' }
}

// [เพิ่มใหม่] ใช้ onMounted() สั่งให้เรียก loadWeather() ทันทีตอนเปิดหน้าเว็บ (ของเดิม import มาแต่ยังไม่ได้เรียกใช้)
onMounted(loadWeather)
</script>

<template>
  <h1>Weather</h1>

  <main class="page">
    <!-- [แก้ไข] เปลี่ยนจากคำว่า "จ.น่าน" แบบตายตัว มาแสดงชื่อจังหวัดตามตัวแปร selectedProvince -->
    <h1>สภาพอากาศ จ.{{ selectedProvince }}</h1>

    <!-- [เพิ่มใหม่] ใช้ <v-select> ของ Vuetify สร้าง dropdown เลือกจังหวัด
      - v-model="selectedProvince" : ผูกค่าที่ผู้ใช้เลือกไว้กับตัวแปร selectedProvince
      - :items="Object.keys(provinces)" : ใช้ Object.keys() ดึงชื่อจังหวัดทั้งหมดจาก provinces มาแสดงเป็นตัวเลือก
      - label="เลือกจังหวัด" : แสดงข้อความหัวข้อในช่อง dropdown
      - @update:model-value="loadWeather" : เมื่อผู้ใช้เลือกจังหวัดใหม่ ให้เรียก loadWeather() เพื่อโหลดอากาศของจังหวัดนั้นทันที -->
    <v-select
      v-model="selectedProvince"
      :items="Object.keys(provinces)"
      label="เลือกจังหวัด"
      @update:model-value="loadWeather"
    />
    <v-btn @click="loadWeather">รีเฟรช</v-btn>

    <p v-if="loading">กำลังโหลด...</p>
    <p v-else-if="error" class="error">{{ error }}</p>

    <div v-else class="grid">
      <div v-for="d in weather" :key="d.name" class="card">
        <h2>{{ d.name }}</h2>
        <p class="icon">{{ weatherText(d.weather_code).icon }}</p>
        <p class="temp">{{ d.temperature_2m }} °C</p>
        <p>ความชื้น {{ d.relative_humidity_2m }}%</p>
        <p>{{ weatherText(d.weather_code).text }}</p>
      </div>
    </div>
  </main>
</template>

<style scoped>
.page {
  max-width: 1100px;
  margin: 0 auto;
  padding: 24px;
}

.grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  gap: 16px;
}

.card {
  background: #eaf6ec;
  border-radius: 16px;
  padding: 16px;
  text-align: center;
}

.card h2 {
  color: #1f7a45;
  font-size: 20px;
}

.temp {
  font-size: 36px;
  font-weight: bold;
}

.error {
  color: #c0392b;
}
</style>
