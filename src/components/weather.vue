<script setup>
import { ref, computed, onMounted, onBeforeUnmount, defineComponent, h } from 'vue';

// ============================================================================
// 1. ข้อมูล 9 จังหวัดภาคเหนือ (112 อำเภอ ครบถ้วนตามต้นฉบับ)
// ============================================================================
const PROVINCES = [
  {
    name: 'เชียงใหม่',
    en: 'Chiang Mai',
    tagline: 'นครพิงค์ · ดอยสูงและหุบเขา',
    districts: [
      { name: 'เมืองเชียงใหม่', lat: 18.787, lon: 98.993 },
      { name: 'จอมทอง', lat: 18.417, lon: 98.675 },
      { name: 'แม่แจ่ม', lat: 18.499, lon: 98.363 },
      { name: 'เชียงดาว', lat: 19.365, lon: 98.965 },
      { name: 'ดอยสะเก็ด', lat: 18.875, lon: 99.138 },
      { name: 'แม่แตง', lat: 19.116, lon: 98.942 },
      { name: 'แม่ริม', lat: 18.918, lon: 98.943 },
      { name: 'สะเมิง', lat: 18.848, lon: 98.733 },
      { name: 'ฝาง', lat: 19.916, lon: 99.215 },
      { name: 'แม่อาย', lat: 20.028, lon: 99.297 },
      { name: 'พร้าว', lat: 19.365, lon: 99.202 },
      { name: 'สันป่าตอง', lat: 18.629, lon: 98.894 },
      { name: 'สันกำแพง', lat: 18.744, lon: 99.119 },
      { name: 'สันทราย', lat: 18.852, lon: 99.043 },
      { name: 'หางดง', lat: 18.687, lon: 98.919 },
      { name: 'ฮอด', lat: 18.190, lon: 98.608 },
      { name: 'ดอยเต่า', lat: 17.952, lon: 98.684 },
      { name: 'อมก๋อย', lat: 17.801, lon: 98.360 },
      { name: 'สารภี', lat: 18.714, lon: 99.035 },
      { name: 'เวียงแหง', lat: 19.550, lon: 98.647 },
      { name: 'ไชยปราการ', lat: 19.724, lon: 99.136 },
      { name: 'แม่วาง', lat: 18.614, lon: 98.770 },
      { name: 'แม่ออน', lat: 18.730, lon: 99.245 },
      { name: 'ดอยหล่อ', lat: 18.464, lon: 98.790 },
      { name: 'กัลยาณิวัฒนา', lat: 19.061, lon: 98.292 },
    ],
  },
  {
    name: 'เชียงราย',
    en: 'Chiang Rai',
    tagline: 'เหนือสุดแดนสยาม · สามเหลี่ยมทองคำ',
    districts: [
      { name: 'เมืองเชียงราย', lat: 19.907, lon: 99.831 },
      { name: 'เวียงชัย', lat: 19.884, lon: 100.056 },
      { name: 'เชียงของ', lat: 20.261, lon: 100.404 },
      { name: 'เทิง', lat: 19.671, lon: 100.194 },
      { name: 'พาน', lat: 19.551, lon: 99.741 },
      { name: 'ป่าแดด', lat: 19.505, lon: 100.197 },
      { name: 'แม่จัน', lat: 20.147, lon: 99.854 },
      { name: 'เชียงแสน', lat: 20.274, lon: 100.086 },
      { name: 'แม่สาย', lat: 20.433, lon: 99.881 },
      { name: 'แม่สรวย', lat: 19.657, lon: 99.542 },
      { name: 'เวียงป่าเป้า', lat: 19.350, lon: 99.508 },
      { name: 'พญาเม็งราย', lat: 19.850, lon: 100.153 },
      { name: 'เวียงแก่น', lat: 20.073, lon: 100.510 },
      { name: 'ขุนตาล', lat: 19.835, lon: 100.245 },
      { name: 'แม่ฟ้าหลวง', lat: 20.224, lon: 99.611 },
      { name: 'แม่ลาว', lat: 19.791, lon: 99.683 },
      { name: 'เวียงเชียงรุ้ง', lat: 19.977, lon: 100.045 },
      { name: 'ดอยหลวง', lat: 20.050, lon: 100.128 },
    ],
  },
  {
    name: 'น่าน',
    en: 'Nan',
    tagline: 'ขุนเขาล้อมเมือง · ทะเลหมอกตะวันออก',
    districts: [
      { name: 'เมืองน่าน', lat: 18.780, lon: 100.780 },
      { name: 'แม่จริม', lat: 18.700, lon: 101.000 },
      { name: 'บ้านหลวง', lat: 18.850, lon: 100.450 },
      { name: 'นาน้อย', lat: 18.320, lon: 100.720 },
      { name: 'ปัว', lat: 19.180, lon: 100.910 },
      { name: 'ท่าวังผา', lat: 19.120, lon: 100.810 },
      { name: 'เวียงสา', lat: 18.570, lon: 100.750 },
      { name: 'ทุ่งช้าง', lat: 19.390, lon: 100.880 },
      { name: 'เชียงกลาง', lat: 19.290, lon: 100.870 },
      { name: 'นาหมื่น', lat: 18.190, lon: 100.660 },
      { name: 'สันติสุข', lat: 18.930, lon: 100.940 },
      { name: 'บ่อเกลือ', lat: 19.150, lon: 101.160 },
      { name: 'สองแคว', lat: 19.360, lon: 100.700 },
      { name: 'ภูเพียง', lat: 18.760, lon: 100.840 },
      { name: 'เฉลิมพระเกียรติ', lat: 19.580, lon: 101.080 },
    ],
  },
  {
    name: 'พะเยา',
    en: 'Phayao',
    tagline: 'กว๊านพะเยา · ภูลังกา',
    districts: [
      { name: 'เมืองพะเยา', lat: 19.215, lon: 100.202 },
      { name: 'จุน', lat: 19.337, lon: 100.134 },
      { name: 'เชียงคำ', lat: 19.523, lon: 100.300 },
      { name: 'เชียงม่วน', lat: 18.887, lon: 100.300 },
      { name: 'ดอกคำใต้', lat: 19.162, lon: 100.003 },
      { name: 'ปง', lat: 19.150, lon: 100.280 },
      { name: 'แม่ใจ', lat: 19.351, lon: 99.819 },
      { name: 'ภูซาง', lat: 19.641, lon: 100.372 },
      { name: 'ภูกามยาว', lat: 19.267, lon: 100.315 },
    ],
  },
  {
    name: 'แพร่',
    en: 'Phrae',
    tagline: 'เมืองไม้สักงาม · ลุ่มน้ำยม',
    districts: [
      { name: 'เมืองแพร่', lat: 18.144, lon: 100.140 },
      { name: 'ร้องกวาง', lat: 18.340, lon: 100.317 },
      { name: 'ลอง', lat: 18.076, lon: 99.833 },
      { name: 'สูงเม่น', lat: 18.052, lon: 100.110 },
      { name: 'เด่นชัย', lat: 17.984, lon: 100.051 },
      { name: 'สอง', lat: 18.470, lon: 100.190 },
      { name: 'วังชิ้น', lat: 17.888, lon: 99.604 },
      { name: 'หนองม่วงไข่', lat: 18.260, lon: 100.170 },
    ],
  },
  {
    name: 'แม่ฮ่องสอน',
    en: 'Mae Hong Son',
    tagline: 'เมืองสามหมอก · แนวเทือกเขาถนนธงชัย',
    districts: [
      { name: 'เมืองแม่ฮ่องสอน', lat: 19.302, lon: 97.965 },
      { name: 'ขุนยวม', lat: 18.827, lon: 97.934 },
      { name: 'ปาย', lat: 19.358, lon: 98.440 },
      { name: 'แม่สะเรียง', lat: 18.165, lon: 97.932 },
      { name: 'แม่ลาน้อย', lat: 18.385, lon: 97.936 },
      { name: 'สบเมย', lat: 17.965, lon: 97.935 },
      { name: 'ปางมะผ้า', lat: 19.522, lon: 98.260 },
    ],
  },
  {
    name: 'ลำปาง',
    en: 'Lampang',
    tagline: 'เขลางค์นคร · แอ่งกระทะล้านนา',
    districts: [
      { name: 'เมืองลำปาง', lat: 18.288, lon: 99.490 },
      { name: 'แม่เมาะ', lat: 18.423, lon: 99.660 },
      { name: 'เกาะคา', lat: 18.197, lon: 99.392 },
      { name: 'เสริมงาม', lat: 18.070, lon: 99.245 },
      { name: 'งาว', lat: 18.755, lon: 99.978 },
      { name: 'แจ้ห่ม', lat: 18.715, lon: 99.555 },
      { name: 'วังเหนือ', lat: 19.146, lon: 99.619 },
      { name: 'เถิน', lat: 17.612, lon: 99.230 },
      { name: 'แม่พริก', lat: 17.447, lon: 99.126 },
      { name: 'แม่ทะ', lat: 18.090, lon: 99.516 },
      { name: 'สบปราบ', lat: 17.877, lon: 99.338 },
      { name: 'ห้างฉัตร', lat: 18.328, lon: 99.360 },
      { name: 'เมืองปาน', lat: 18.760, lon: 99.505 },
    ],
  },
  {
    name: 'ลำพูน',
    en: 'Lamphun',
    tagline: 'หริภุญชัย · หุบเขาดอยขุนตาล',
    districts: [
      { name: 'เมืองลำพูน', lat: 18.574, lon: 99.008 },
      { name: 'แม่ทา', lat: 18.464, lon: 99.143 },
      { name: 'บ้านโฮ่ง', lat: 18.325, lon: 98.817 },
      { name: 'ลี้', lat: 17.800, lon: 98.950 },
      { name: 'ทุ่งหัวช้าง', lat: 17.990, lon: 99.025 },
      { name: 'ป่าซาง', lat: 18.526, lon: 98.938 },
      { name: 'บ้านธิ', lat: 18.650, lon: 99.130 },
      { name: 'เวียงหนองล่อง', lat: 18.420, lon: 98.900 },
    ],
  },
  {
    name: 'อุตรดิตถ์',
    en: 'Uttaradit',
    tagline: 'เมืองลับแล · ประตูสู่ภาคเหนือ',
    districts: [
      { name: 'เมืองอุตรดิตถ์', lat: 17.620, lon: 100.099 },
      { name: 'ตรอน', lat: 17.492, lon: 100.114 },
      { name: 'ท่าปลา', lat: 17.787, lon: 100.380 },
      { name: 'น้ำปาด', lat: 17.728, lon: 100.690 },
      { name: 'ฟากท่า', lat: 17.998, lon: 100.881 },
      { name: 'บ้านโคก', lat: 18.022, lon: 100.950 },
      { name: 'พิชัย', lat: 17.283, lon: 100.087 },
      { name: 'ลับแล', lat: 17.650, lon: 100.040 },
      { name: 'ทองแสนขัน', lat: 17.469, lon: 100.306 },
    ],
  },
];

// ============================================================================
// 2. คอมโพเนนต์ไอคอนสภาพอากาศ SVG เคลื่อนไหวได้ (ไม่ต้องพึ่งแพ็กเกจภายนอก)
// ============================================================================
function mapWeatherMeta(code, isDay = 1) {
  const day = isDay !== 0;
  if (code === 0) {
    return {
      text: day ? 'ท้องฟ้าแจ่มใส' : 'กลางคืนฟ้าโปร่ง',
      short: day ? 'ฟ้าใส' : 'ฟ้าโปร่ง',
      type: 'clear',
      accent: day ? '#f59e0b' : '#818cf8',
    };
  }
  if (code <= 2) {
    return {
      text: code === 1 ? 'เมฆเล็กน้อย' : 'มีเมฆบางส่วน',
      short: 'เมฆบางส่วน',
      type: 'partly',
      accent: day ? '#38bdf8' : '#6366f1',
    };
  }
  if (code === 3) {
    return { text: 'มีเมฆมาก', short: 'เมฆมาก', type: 'cloudy', accent: '#94a3b8' };
  }
  if (code <= 48) {
    return { text: 'มีหมอก', short: 'หมอก', type: 'fog', accent: '#2dd4bf' };
  }
  if (code <= 57) {
    return { text: 'ฝนปรอยๆ', short: 'ฝนปรอย', type: 'drizzle', accent: '#38bdf8' };
  }
  if (code <= 67) {
    return { text: code >= 65 ? 'ฝนตกหนัก' : 'ฝนตก', short: 'ฝนตก', type: 'rain', accent: '#3b82f6' };
  }
  if (code <= 82) {
    return { text: 'ฝนตกเป็นช่วงๆ', short: 'ฝนกระจาย', type: 'showers', accent: '#60a5fa' };
  }
  return { text: 'พายุฝนฟ้าคะนอง', short: 'พายุฝน', type: 'storm', accent: '#a855f7' };
}

const WeatherIcon = defineComponent({
  name: 'WeatherIcon',
  props: {
    code: { type: Number, default: 0 },
    isDay: { type: Number, default: 1 },
    size: { type: Number, default: 44 },
  },
  setup(props) {
    return () => {
      const meta = mapWeatherMeta(props.code, props.isDay);
      const day = props.isDay !== 0;
      const children = [];

      // Sun or Moon base
      const renderSun = (cx = 32, cy = 32, r = 11) => [
        h('circle', { cx, cy, r: r + 7, class: 'wx-sun-glow' }),
        h('g', { class: 'wx-sun-rays', style: { transformOrigin: `${cx}px ${cy}px` } }, [
          ...[0, 45, 90, 135, 180, 225, 270, 315].map((deg) => {
            const rad = (deg * Math.PI) / 180;
            return h('line', {
              x1: cx + Math.cos(rad) * (r + 3.5),
              y1: cy + Math.sin(rad) * (r + 3.5),
              x2: cx + Math.cos(rad) * (r + 7.5),
              y2: cy + Math.sin(rad) * (r + 7.5),
              stroke: '#fbbf24',
              'stroke-width': 2.6,
              'stroke-linecap': 'round',
            });
          }),
        ]),
        h('circle', { cx, cy, r, fill: '#fbbf24', class: 'wx-sun-core' }),
      ];

      const renderMoon = (cx = 32, cy = 32) => [
        h('circle', { cx, cy, r: 16, class: 'wx-moon-glow' }),
        h('path', {
          d: `M ${cx + 5} ${cy - 11} A 11.5 11.5 0 1 0 ${cx + 12} ${cy + 5} A 9 9 0 1 1 ${cx + 5} ${cy - 11} Z`,
          fill: '#e0e7ff',
        }),
        h('circle', { cx: cx + 12, cy: cy - 10, r: 1.4, fill: '#fef08a', class: 'wx-twinkle' }),
        h('circle', { cx: cx - 12, cy: cy - 7, r: 1.1, fill: '#c7d2fe', class: 'wx-twinkle-delay' }),
      ];

      const renderCloud = (dx = 0, dy = 0, scale = 1, fill = '#e2e8f0', cls = 'wx-cloud-float') =>
        h('g', { class: cls, transform: `translate(${dx}, ${dy}) scale(${scale})` }, [
          h('path', {
            d: 'M18 44h27a9.5 9.5 0 0 0 1.4-18.9A13.5 13.5 0 0 0 20.6 22a10.5 10.5 0 0 0-2.6 22Z',
            fill,
          }),
        ]);

      if (meta.type === 'clear') {
        children.push(...(day ? renderSun(32, 32, 11.5) : renderMoon(32, 32)));
      } else if (meta.type === 'partly') {
        children.push(...(day ? renderSun(23, 24, 8.5) : renderMoon(23, 24)));
        children.push(renderCloud(3, 4, 0.96, '#f1f5f9'));
      } else if (meta.type === 'cloudy') {
        children.push(renderCloud(-3, -2, 0.85, '#94a3b8', 'wx-cloud-back'));
        children.push(renderCloud(2, 4, 1, '#e2e8f0', 'wx-cloud-float'));
      } else if (meta.type === 'fog') {
        children.push(renderCloud(1, -2, 0.92, '#cbd5e1', 'wx-cloud-back'));
        children.push(
          h('line', { x1: 12, y1: 41, x2: 52, y2: 41, class: 'wx-fog-line' }),
          h('line', { x1: 16, y1: 47, x2: 48, y2: 47, class: 'wx-fog-line-delay' }),
          h('line', { x1: 20, y1: 53, x2: 44, y2: 53, class: 'wx-fog-line' }),
        );
      } else if (meta.type === 'drizzle' || meta.type === 'rain' || meta.type === 'showers') {
        if (meta.type === 'showers' && day) {
          children.push(...renderSun(21, 21, 7.5));
        }
        children.push(renderCloud(1, -1, 0.95, meta.type === 'rain' ? '#cbd5e1' : '#e2e8f0'));
        const drops = meta.type === 'rain' ? [21, 29, 37, 44] : [24, 32, 40];
        drops.forEach((x, idx) => {
          children.push(
            h('line', {
              x1: x,
              y1: 44,
              x2: x - 3,
              y2: meta.type === 'drizzle' ? 50 : 54,
              class: idx % 2 === 0 ? 'wx-rain-drop' : 'wx-rain-drop-delay',
            }),
          );
        });
      } else {
        // Storm
        children.push(renderCloud(1, -2, 0.96, '#94a3b8'));
        children.push(
          h('polygon', {
            points: '34,40 27,50 32,50 28,59 40,47 34,47',
            class: 'wx-lightning',
          }),
        );
        children.push(
          h('line', { x1: 20, y1: 45, x2: 17, y2: 54, class: 'wx-rain-drop' }),
          h('line', { x1: 44, y1: 45, x2: 41, y2: 54, class: 'wx-rain-drop-delay' }),
        );
      }

      return h(
        'svg',
        {
          viewBox: '0 0 64 64',
          width: props.size,
          height: props.size,
          class: 'wx-svg',
          'aria-hidden': 'true',
        },
        children,
      );
    };
  },
});

// ============================================================================
// 3. State หลักของแอปพลิเคชัน
// ============================================================================
const STORAGE_FAV_KEY = 'lanna_weather_favorites_v1';
const STORAGE_THEME_KEY = 'lanna_weather_theme_v1';
const CACHE_TTL_MS = 3 * 60 * 1000;

const selectedProvinceName = ref('น่าน');
const weather = ref([]);
const loading = ref(true);
const refreshing = ref(false);
const error = ref('');
const lastUpdated = ref(null);
const hasAqiData = ref(false);

const searchQuery = ref('');
const sortBy = ref('default');
const conditionFilter = ref('all');
const viewMode = ref('grid'); // 'grid' | 'table'
const tempUnit = ref('C'); // 'C' | 'F'
const themeMode = ref('dark'); // 'dark' | 'light'
const favorites = ref([]);

// Modal & 24h Hourly state
const selectedDistrict = ref(null);
const hourlyData = ref(null);
const hourlyLoading = ref(false);
const hourlyError = ref('');
const activeHourIdx = ref(null);

const provinceCache = new Map();
let fetchController = null;
let hourlyController = null;

// Load saved preferences safely
try {
  const savedFavs = localStorage.getItem(STORAGE_FAV_KEY);
  if (savedFavs) favorites.value = JSON.parse(savedFavs);
  const savedTheme = localStorage.getItem(STORAGE_THEME_KEY);
  if (savedTheme === 'light' || savedTheme === 'dark') themeMode.value = savedTheme;
} catch {
  // Ignore storage restrictions
}

// ============================================================================
// 4. Helper Functions (อุณหภูมิ, คุณภาพอากาศ, ทิศทางลม, เวลา)
// ============================================================================
function convertTemp(c) {
  if (c === null || c === undefined || Number.isNaN(c)) return null;
  return tempUnit.value === 'F' ? (c * 9) / 5 + 32 : c;
}

function formatTemp(c, decimals = 1) {
  const val = convertTemp(c);
  if (val === null) return '--';
  return decimals === 0 ? `${Math.round(val)}°` : `${val.toFixed(decimals)}°`;
}

function aqiInfo(usAqi, pm25) {
  if (usAqi == null && pm25 == null) {
    return { label: 'ไม่มีข้อมูล', short: '--', color: '#94a3b8', bg: 'rgba(148,163,184,0.14)' };
  }
  const score = usAqi ?? Math.round((pm25 || 0) * 2.5);
  if (score <= 50) return { label: 'ดีมาก', short: 'ดี', color: '#10b981', bg: 'rgba(16,185,129,0.16)' };
  if (score <= 100) return { label: 'ปานกลาง', short: 'ปานกลาง', color: '#f59e0b', bg: 'rgba(245,158,11,0.16)' };
  if (score <= 150) return { label: 'เริ่มมีผลกระทบ', short: 'เฝ้าระวัง', color: '#f97316', bg: 'rgba(249,115,22,0.18)' };
  if (score <= 200) return { label: 'มีผลต่อสุขภาพ', short: 'ไม่ดี', color: '#ef4444', bg: 'rgba(239,68,68,0.18)' };
  return { label: 'อันตราย', short: 'วิกฤต', color: '#c084fc', bg: 'rgba(192,132,252,0.2)' };
}

function uvInfo(uv) {
  if (uv == null) return { label: '--', color: '#94a3b8' };
  if (uv < 3) return { label: 'ต่ำ', color: '#10b981' };
  if (uv < 6) return { label: 'ปานกลาง', color: '#f59e0b' };
  if (uv < 8) return { label: 'สูง', color: '#f97316' };
  if (uv < 11) return { label: 'สูงมาก', color: '#ef4444' };
  return { label: 'รุนแรง', color: '#a855f7' };
}

function windDirectionInfo(deg) {
  if (deg == null) return { short: '--', thai: 'ไม่ทราบ' };
  const dirs = [
    { short: 'N', thai: 'เหนือ' },
    { short: 'NE', thai: 'ตอ./เหนือ' },
    { short: 'E', thai: 'ตะวันออก' },
    { short: 'SE', thai: 'ตอ./ใต้' },
    { short: 'S', thai: 'ใต้' },
    { short: 'SW', thai: 'ตต./ใต้' },
    { short: 'W', thai: 'ตะวันตก' },
    { short: 'NW', thai: 'ตต./เหนือ' },
  ];
  const idx = Math.round(((deg % 360) / 45)) % 8;
  return dirs[idx];
}

function formatClock(isoStr) {
  if (!isoStr) return '--:--';
  const match = String(isoStr).match(/T(\d{2}:\d{2})/);
  return match ? match[1] : '--:--';
}

function formatUpdatedClock(date) {
  if (!date) return '';
  return new Intl.DateTimeFormat('th-TH', {
    hour: '2-digit',
    minute: '2-digit',
    timeZone: 'Asia/Bangkok',
  }).format(date);
}

function formatThaiToday() {
  return new Intl.DateTimeFormat('th-TH', {
    weekday: 'long',
    day: 'numeric',
    month: 'short',
    year: 'numeric',
    timeZone: 'Asia/Bangkok',
  }).format(new Date());
}

function formatDayLabel(isoDate, idx) {
  if (idx === 0) return 'วันนี้';
  if (idx === 1) return 'พรุ่งนี้';
  const d = new Date(`${isoDate}T12:00:00+07:00`);
  return new Intl.DateTimeFormat('th-TH', {
    weekday: 'short',
    day: 'numeric',
    month: 'short',
    timeZone: 'Asia/Bangkok',
  }).format(d);
}

function getFavKey(provinceName, districtName) {
  return `${provinceName}::${districtName}`;
}

function isFavorite(districtName) {
  return favorites.value.includes(getFavKey(selectedProvinceName.value, districtName));
}

function toggleFavorite(districtName) {
  const key = getFavKey(selectedProvinceName.value, districtName);
  if (favorites.value.includes(key)) {
    favorites.value = favorites.value.filter((k) => k !== key);
  } else {
    favorites.value = [...favorites.value, key];
  }
  try {
    localStorage.setItem(STORAGE_FAV_KEY, JSON.stringify(favorites.value));
  } catch {
    // Ignore storage error
  }
}

function toggleTheme() {
  themeMode.value = themeMode.value === 'dark' ? 'light' : 'dark';
  try {
    localStorage.setItem(STORAGE_THEME_KEY, themeMode.value);
  } catch {
    // Ignore storage error
  }
}

function buildNarrative(station) {
  if (!station) return '';
  const wx = mapWeatherMeta(station.weather_code, station.is_day).text;
  const temp = station.temperature_2m;
  let comfort = 'อุณหภูมิสบาย';
  if (temp <= 16) comfort = 'อากาศหนาวเย็นจัด';
  else if (temp <= 22) comfort = 'อากาศเย็นสบาย';
  else if (temp >= 34) comfort = 'อากาศร้อนอบอ้าว';
  else if (temp >= 30) comfort = 'อากาศค่อนข้างร้อน';

  const wind = windDirectionInfo(station.wind_direction_10m);
  return `${comfort} · ${wx} ลม${wind.thai} ${Math.round(station.wind_speed_10m || 0)} กม./ชม.`;
}

// ============================================================================
// 5. การดึงข้อมูลจาก Open-Meteo API
// ============================================================================
function buildForecastUrl(districtList) {
  const params = new URLSearchParams({
    latitude: districtList.map((d) => d.lat).join(','),
    longitude: districtList.map((d) => d.lon).join(','),
    current:
      'temperature_2m,relative_humidity_2m,apparent_temperature,is_day,precipitation,weather_code,cloud_cover,pressure_msl,wind_speed_10m,wind_direction_10m',
    daily: 'weather_code,temperature_2m_max,temperature_2m_min,sunrise,sunset,precipitation_probability_max',
    forecast_days: '5',
    timezone: 'Asia/Bangkok',
  });
  return `https://api.open-meteo.com/v1/forecast?${params}`;
}

function buildAirQualityUrl(districtList) {
  const params = new URLSearchParams({
    latitude: districtList.map((d) => d.lat).join(','),
    longitude: districtList.map((d) => d.lon).join(','),
    current: 'pm2_5,pm10,us_aqi,uv_index',
    timezone: 'Asia/Bangkok',
  });
  return `https://air-quality-api.open-meteo.com/v1/air-quality?${params}`;
}

async function loadWeather(provinceName = selectedProvinceName.value, forceRefresh = false) {
  const targetProvince = PROVINCES.find((p) => p.name === provinceName) || PROVINCES[2]; // default น่าน
  selectedProvinceName.value = targetProvince.name;
  error.value = '';

  const cached = provinceCache.get(targetProvince.name);
  if (!forceRefresh && cached && Date.now() - cached.timestamp < CACHE_TTL_MS) {
    weather.value = cached.items;
    hasAqiData.value = cached.hasAqi;
    lastUpdated.value = new Date(cached.timestamp);
    loading.value = false;
    return;
  }

  if (fetchController) fetchController.abort();
  fetchController = new AbortController();

  if (weather.value.length === 0 || !cached) {
    loading.value = true;
  } else {
    refreshing.value = true;
  }

  try {
    const [wxRes, aqiRes] = await Promise.allSettled([
      fetch(buildForecastUrl(targetProvince.districts), { signal: fetchController.signal }),
      fetch(buildAirQualityUrl(targetProvince.districts), { signal: fetchController.signal }),
    ]);

    if (wxRes.status === 'rejected') {
      if (wxRes.reason?.name === 'AbortError') return;
      throw wxRes.reason;
    }
    if (!wxRes.value.ok) throw new Error(`HTTP ${wxRes.value.status}`);

    const wxRaw = await wxRes.value.json();
    const wxList = Array.isArray(wxRaw) ? wxRaw : [wxRaw];

    let aqiList = null;
    if (aqiRes.status === 'fulfilled' && aqiRes.value.ok) {
      const aqiRaw = await aqiRes.value.json();
      aqiList = Array.isArray(aqiRaw) ? aqiRaw : [aqiRaw];
    }

    const merged = targetProvince.districts.map((d, i) => {
      const item = wxList[i] || {};
      const current = item.current || {};
      const dailyRaw = item.daily || {};
      const aqiCurrent = aqiList?.[i]?.current || null;

      const daily = (dailyRaw.time || []).map((date, idx) => ({
        date,
        weather_code: dailyRaw.weather_code?.[idx] ?? 0,
        tempMax: dailyRaw.temperature_2m_max?.[idx] ?? null,
        tempMin: dailyRaw.temperature_2m_min?.[idx] ?? null,
        rainProb: dailyRaw.precipitation_probability_max?.[idx] ?? 0,
        sunrise: dailyRaw.sunrise?.[idx] ?? null,
        sunset: dailyRaw.sunset?.[idx] ?? null,
      }));

      return {
        ...d,
        elevation: item.elevation ?? null,
        ...current,
        tempMin: daily[0]?.tempMin ?? current.temperature_2m,
        tempMax: daily[0]?.tempMax ?? current.temperature_2m,
        rainProbToday: daily[0]?.rainProb ?? 0,
        sunrise: daily[0]?.sunrise ?? null,
        sunset: daily[0]?.sunset ?? null,
        daily,
        pm2_5: aqiCurrent?.pm2_5 ?? null,
        pm10: aqiCurrent?.pm10 ?? null,
        us_aqi: aqiCurrent?.us_aqi ?? null,
        uv_index: aqiCurrent?.uv_index ?? null,
      };
    });

    const now = Date.now();
    weather.value = merged;
    hasAqiData.value = Boolean(aqiList);
    lastUpdated.value = new Date(now);
    provinceCache.set(targetProvince.name, {
      timestamp: now,
      items: merged,
      hasAqi: Boolean(aqiList),
    });
  } catch (e) {
    if (e?.name === 'AbortError') return;
    error.value = `ไม่สามารถดึงข้อมูลสภาพอากาศได้ (${e.message})`;
  } finally {
    loading.value = false;
    refreshing.value = false;
  }
}

function selectProvince(name) {
  if (name === selectedProvinceName.value && weather.value.length > 0) return;
  searchQuery.value = '';
  conditionFilter.value = 'all';
  loadWeather(name);
}

// ============================================================================
// 6. Modal รายละเอียดอำเภอ + พยากรณ์ราย 24 ชั่วโมง
// ============================================================================
async function openDistrictModal(district) {
  selectedDistrict.value = district;
  hourlyData.value = null;
  hourlyError.value = '';
  hourlyLoading.value = true;
  activeHourIdx.value = null;

  if (hourlyController) hourlyController.abort();
  hourlyController = new AbortController();

  try {
    const params = new URLSearchParams({
      latitude: district.lat,
      longitude: district.lon,
      hourly: 'temperature_2m,precipitation_probability,weather_code,is_day',
      forecast_days: '2',
      timezone: 'Asia/Bangkok',
    });
    const res = await fetch(`https://api.open-meteo.com/v1/forecast?${params}`, {
      signal: hourlyController.signal,
    });
    if (!res.ok) throw new Error(`HTTP ${res.status}`);
    const data = await res.json();
    const hourly = data.hourly || {};
    const times = hourly.time || [];

    // หาชั่วโมงปัจจุบันในไทยเพื่อตัดเอา 24 ชั่วโมงข้างหน้า
    const nowBkk = new Date();
    const bkkHourStr = new Intl.DateTimeFormat('sv-SE', {
      timeZone: 'Asia/Bangkok',
      year: 'numeric',
      month: '2-digit',
      day: '2-digit',
      hour: '2-digit',
    })
      .format(nowBkk)
      .replace(' ', 'T');

    let startIdx = times.findIndex((t) => t >= bkkHourStr);
    if (startIdx < 0) startIdx = 0;

    hourlyData.value = times.slice(startIdx, startIdx + 24).map((t, idx) => ({
      time: t,
      hourLabel: idx === 0 ? 'ตอนนี้' : formatClock(t),
      temp: hourly.temperature_2m?.[startIdx + idx] ?? 0,
      rainProb: hourly.precipitation_probability?.[startIdx + idx] ?? 0,
      code: hourly.weather_code?.[startIdx + idx] ?? 0,
      isDay: hourly.is_day?.[startIdx + idx] ?? 1,
    }));
  } catch (e) {
    if (e?.name === 'AbortError') return;
    hourlyError.value = 'ไม่สามารถโหลดกราฟรายชั่วโมงได้';
  } finally {
    hourlyLoading.value = false;
  }
}

function closeDistrictModal() {
  selectedDistrict.value = null;
  if (hourlyController) hourlyController.abort();
}

function handleKeydown(e) {
  if (e.key === 'Escape' && selectedDistrict.value) {
    closeDistrictModal();
  }
}

onMounted(() => {
  loadWeather(selectedProvinceName.value);
  window.addEventListener('keydown', handleKeydown);
});

onBeforeUnmount(() => {
  window.removeEventListener('keydown', handleKeydown);
  if (fetchController) fetchController.abort();
  if (hourlyController) hourlyController.abort();
});

// ============================================================================
// 7. Computed Analytics & Bento Data
// ============================================================================
const currentProvinceMeta = computed(
  () => PROVINCES.find((p) => p.name === selectedProvinceName.value) || PROVINCES[2],
);

const heroStation = computed(() => weather.value[0] || null);

const ambientMood = computed(() => {
  const s = heroStation.value;
  if (!s) return 'mood-clear-day';
  const meta = mapWeatherMeta(s.weather_code, s.is_day);
  if (s.is_day === 0) {
    if (meta.type === 'rain' || meta.type === 'storm' || meta.type === 'showers') return 'mood-storm';
    return 'mood-night';
  }
  if (meta.type === 'storm' || meta.type === 'rain') return 'mood-rain';
  if (meta.type === 'fog') return 'mood-fog';
  if (meta.type === 'cloudy') return 'mood-cloudy';
  return 'mood-clear-day';
});

const provinceStats = computed(() => {
  const list = weather.value;
  if (!list.length) return null;

  let coldest = list[0];
  let hottest = list[0];
  let humidest = list[0];
  let windiest = list[0];
  let highestPm = list[0];

  let minTemp = Infinity;
  let maxTemp = -Infinity;
  let sumTemp = 0;
  let sumHum = 0;
  let rainyCount = 0;
  let sumPm = 0;
  let pmCount = 0;
  let maxUv = 0;

  for (const d of list) {
    if (d.temperature_2m < coldest.temperature_2m) coldest = d;
    if (d.temperature_2m > hottest.temperature_2m) hottest = d;
    if (d.relative_humidity_2m > humidest.relative_humidity_2m) humidest = d;
    if ((d.wind_speed_10m || 0) > (windiest.wind_speed_10m || 0)) windiest = d;

    if (d.tempMin < minTemp) minTemp = d.tempMin;
    if (d.tempMax > maxTemp) maxTemp = d.tempMax;

    sumTemp += d.temperature_2m || 0;
    sumHum += d.relative_humidity_2m || 0;
    if (d.weather_code >= 51) rainyCount++;

    if (d.pm2_5 != null) {
      sumPm += d.pm2_5;
      pmCount++;
      if ((d.pm2_5 || 0) > (highestPm.pm2_5 ?? -1)) highestPm = d;
    }
    if ((d.uv_index || 0) > maxUv) maxUv = d.uv_index;
  }

  return {
    minTemp,
    maxTemp,
    avgTemp: sumTemp / list.length,
    avgHumidity: Math.round(sumHum / list.length),
    rainyCount,
    avgPm25: pmCount > 0 ? sumPm / pmCount : null,
    maxUv,
    coldest,
    hottest,
    humidest,
    windiest,
    highestPm: pmCount > 0 ? highestPm : null,
  };
});

// คำนวณพิกัดดวงอาทิตย์บนโค้ง Quadratic Bezier (M 16 74 Q 100 8 184 74)
const sunArc = computed(() => {
  const s = heroStation.value;
  if (!s?.sunrise || !s?.sunset) return null;
  const start = new Date(`${s.sunrise}+07:00`).getTime();
  const end = new Date(`${s.sunset}+07:00`).getTime();
  const now = Date.now();
  const rawProgress = (now - start) / Math.max(end - start, 1);
  const t = Math.min(Math.max(rawProgress, 0), 1);
  const isDaylight = rawProgress >= 0 && rawProgress <= 1;

  const x = (1 - t) ** 2 * 16 + 2 * (1 - t) * t * 100 + t ** 2 * 184;
  const y = (1 - t) ** 2 * 74 + 2 * (1 - t) * t * 8 + t ** 2 * 74;

  const diffMin = Math.round((end - start) / 60000);
  const hrs = Math.floor(diffMin / 60);
  const mins = diffMin % 60;

  return {
    sunrise: formatClock(s.sunrise),
    sunset: formatClock(s.sunset),
    daylight: `${hrs} ชม. ${mins} น.`,
    progress: Math.round(t * 100),
    isDaylight,
    x,
    y,
  };
});

const pinnedInProvinceCount = computed(
  () => weather.value.filter((d) => isFavorite(d.name)).length,
);

const filteredDistricts = computed(() => {
  const q = searchQuery.value.trim().toLowerCase();
  let list = weather.value.filter((d) => {
    if (q && !d.name.toLowerCase().includes(q)) return false;

    const type = mapWeatherMeta(d.weather_code, d.is_day).type;
    if (conditionFilter.value === 'cool') return d.temperature_2m <= 20;
    if (conditionFilter.value === 'clear') return type === 'clear' || type === 'partly';
    if (conditionFilter.value === 'rain') return ['drizzle', 'rain', 'showers', 'storm'].includes(type);
    if (conditionFilter.value === 'fog') return type === 'fog';
    if (conditionFilter.value === 'pinned') return isFavorite(d.name);
    return true;
  });

  if (sortBy.value === 'temp-asc') {
    list = [...list].sort((a, b) => a.temperature_2m - b.temperature_2m);
  } else if (sortBy.value === 'temp-desc') {
    list = [...list].sort((a, b) => b.temperature_2m - a.temperature_2m);
  } else if (sortBy.value === 'humidity-desc') {
    list = [...list].sort((a, b) => b.relative_humidity_2m - a.relative_humidity_2m);
  } else if (sortBy.value === 'wind-desc') {
    list = [...list].sort((a, b) => (b.wind_speed_10m || 0) - (a.wind_speed_10m || 0));
  } else if (sortBy.value === 'pm25-desc') {
    list = [...list].sort((a, b) => (b.pm2_5 ?? -1) - (a.pm2_5 ?? -1));
  }
  return list;
});

function rangeBarMetrics(d) {
  const stats = provinceStats.value;
  if (!stats) return { left: 0, width: 100, dot: 50 };
  const span = Math.max(stats.maxTemp - stats.minTemp, 1);
  const left = Math.min(Math.max(((d.tempMin - stats.minTemp) / span) * 100, 0), 92);
  const width = Math.max(((d.tempMax - d.tempMin) / span) * 100, 8);
  const dot = Math.min(Math.max(((d.temperature_2m - stats.minTemp) / span) * 100, 3), 97);
  return { left, width: Math.min(width, 100 - left), dot };
}

// ============================================================================
// 8. SVG Smooth Area Chart สำหรับ 24h Hourly Forecast ใน Modal
// ============================================================================
const hourlyChart = computed(() => {
  const items = hourlyData.value;
  if (!items?.length) return null;

  const W = 680;
  const H = 190;
  const padL = 36;
  const padR = 16;
  const padT = 22;
  const padB = 34;
  const innerW = W - padL - padR;
  const innerH = H - padT - padB;

  const temps = items.map((i) => convertTemp(i.temp));
  const rawMin = Math.min(...temps);
  const rawMax = Math.max(...temps);
  const minT = Math.floor(rawMin - 1.5);
  const maxT = Math.ceil(rawMax + 1.5);
  const span = Math.max(maxT - minT, 2);

  const points = items.map((item, idx) => {
    const val = convertTemp(item.temp);
    const x = padL + (idx / Math.max(items.length - 1, 1)) * innerW;
    const y = padT + (1 - (val - minT) / span) * innerH;
    return { ...item, val, x, y, idx };
  });

  // สร้างเส้นโค้ง Catmull-Rom -> Cubic Bezier Smooth Path
  let linePath = `M ${points[0].x.toFixed(1)} ${points[0].y.toFixed(1)}`;
  for (let i = 0; i < points.length - 1; i++) {
    const p0 = points[Math.max(i - 1, 0)];
    const p1 = points[i];
    const p2 = points[i + 1];
    const p3 = points[Math.min(i + 2, points.length - 1)];

    const cp1x = p1.x + (p2.x - p0.x) / 6;
    const cp1y = Math.min(Math.max(p1.y + (p2.y - p0.y) / 6, padT), padT + innerH);
    const cp2x = p2.x - (p3.x - p1.x) / 6;
    const cp2y = Math.min(Math.max(p2.y - (p3.y - p1.y) / 6, padT), padT + innerH);

    linePath += ` C ${cp1x.toFixed(1)} ${cp1y.toFixed(1)}, ${cp2x.toFixed(1)} ${cp2y.toFixed(1)}, ${p2.x.toFixed(1)} ${p2.y.toFixed(1)}`;
  }

  const baseLineY = padT + innerH;
  const areaPath = `${linePath} L ${points[points.length - 1].x.toFixed(1)} ${baseLineY} L ${points[0].x.toFixed(1)} ${baseLineY} Z`;

  return {
    W,
    H,
    padL,
    padT,
    innerH,
    baseLineY,
    minLabel: `${Math.round(minT)}°`,
    midLabel: `${Math.round((minT + maxT) / 2)}°`,
    maxLabel: `${Math.round(maxT)}°`,
    points,
    linePath,
    areaPath,
  };
});
</script>

<template>
  <div class="wx-shell" :class="[`theme-${themeMode}`, ambientMood]">
    <!-- Atmospheric Ambient Orbs -->
    <div class="ambient-layer" aria-hidden="true">
      <div class="orb orb-1"></div>
      <div class="orb orb-2"></div>
      <div class="orb orb-3"></div>
      <div class="noise-overlay"></div>
    </div>

    <!-- Top Glass Observatory Bar -->
    <header class="topbar">
      <div class="topbar-inner">
        <div class="brand">
          <div class="brand-logo" aria-hidden="true">
            <svg viewBox="0 0 32 32" width="22" height="22">
              <circle cx="16" cy="16" r="12" fill="none" stroke="currentColor" stroke-width="1.8" opacity="0.35" />
              <circle cx="16" cy="16" r="7" fill="none" stroke="currentColor" stroke-width="1.8" opacity="0.7" />
              <circle cx="16" cy="16" r="2.6" fill="currentColor" />
              <path d="M16 4v5M16 23v5M4 16h5M23 16h5" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" />
            </svg>
          </div>
          <div>
            <div class="brand-title">LANNA METEO</div>
            <div class="brand-sub">เครือข่ายตรวจอากาศ 9 จังหวัดภาคเหนือ</div>
          </div>
        </div>

        <div class="topbar-actions">
          <div v-if="lastUpdated" class="live-pill" title="เวลาอัปเดตล่าสุด">
            <span class="live-dot"></span>
            <span>อัปเดต {{ formatUpdatedClock(lastUpdated) }} น.</span>
          </div>

          <button
            type="button"
            class="icon-pill"
            @click="tempUnit = tempUnit === 'C' ? 'F' : 'C'"
            :aria-label="`สลับหน่วยอุณหภูมิเป็น ${tempUnit === 'C' ? 'ฟาเรนไฮต์' : 'เซลเซียส'}`"
            title="สลับหน่วย °C / °F"
          >
            °{{ tempUnit }}
          </button>

          <button
            type="button"
            class="icon-pill"
            @click="toggleTheme"
            :aria-label="themeMode === 'dark' ? 'เปลี่ยนเป็นโหมดสว่าง' : 'เปลี่ยนเป็นโหมดมืด'"
            :title="themeMode === 'dark' ? 'โหมดสว่าง' : 'โหมดมืด'"
          >
            <svg v-if="themeMode === 'dark'" viewBox="0 0 24 24" width="17" height="17" fill="none" stroke="currentColor" stroke-width="2">
              <circle cx="12" cy="12" r="4" />
              <path d="M12 2v2M12 20v2M4.93 4.93l1.41 1.41M17.66 17.66l1.41 1.41M2 12h2M20 12h2M6.34 17.66l-1.41 1.41M19.07 4.93l-1.41 1.41" stroke-linecap="round" />
            </svg>
            <svg v-else viewBox="0 0 24 24" width="17" height="17" fill="none" stroke="currentColor" stroke-width="2">
              <path d="M21 12.79A9 9 0 1 1 11.21 3 7 7 0 0 0 21 12.79Z" stroke-linecap="round" stroke-linejoin="round" />
            </svg>
          </button>

          <button
            type="button"
            class="refresh-btn"
            :class="{ 'is-spinning': loading || refreshing }"
            :disabled="loading || refreshing"
            @click="loadWeather(selectedProvinceName, true)"
          >
            <svg viewBox="0 0 24 24" width="16" height="16" fill="none" stroke="currentColor" stroke-width="2.2">
              <path d="M21 12a9 9 0 1 1-2.64-6.36" stroke-linecap="round" />
              <polyline points="21 3 21 9 15 9" stroke-linecap="round" stroke-linejoin="round" />
            </svg>
            <span>{{ refreshing ? 'กำลังอัปเดต' : 'รีเฟรช' }}</span>
          </button>
        </div>
      </div>

      <!-- Province Pill Switcher -->
      <nav class="province-nav" aria-label="เลือกจังหวัดภาคเหนือ">
        <div class="province-scroll">
          <button
            v-for="p in PROVINCES"
            :key="p.name"
            type="button"
            class="province-chip"
            :class="{ active: p.name === selectedProvinceName }"
            @click="selectProvince(p.name)"
          >
            <span class="prov-name">{{ p.name }}</span>
            <span class="prov-count">{{ p.districts.length }}</span>
          </button>
        </div>
      </nav>
    </header>

    <main class="container">
      <!-- Error State -->
      <section v-if="error && !loading" class="glass-panel error-state">
        <div class="error-icon">!</div>
        <h2>เกิดข้อผิดพลาดในการเชื่อมต่อข้อมูล</h2>
        <p>{{ error }}</p>
        <button type="button" class="primary-btn" @click="loadWeather(selectedProvinceName, true)">
          ลองเชื่อมต่อใหม่อีกครั้ง
        </button>
      </section>

      <!-- Skeleton Loading State -->
      <template v-else-if="loading">
        <section class="hero-grid">
          <div class="glass-panel skeleton hero-skeleton"></div>
          <div class="bento-stats">
            <div v-for="n in 4" :key="n" class="glass-panel skeleton stat-skeleton"></div>
          </div>
        </section>
        <section class="cards-grid mt-24">
          <div v-for="n in 8" :key="n" class="glass-panel skeleton card-skeleton"></div>
        </section>
      </template>

      <!-- Main Weather Content -->
      <template v-else-if="heroStation">
        <!-- 1. Provincial Executive Hero & Bento Telemetry -->
        <section class="hero-grid">
          <!-- Primary Hero Anchor -->
          <div class="glass-panel hero-main" @click="openDistrictModal(heroStation)" role="button" tabindex="0" @keydown.enter="openDistrictModal(heroStation)">
            <div class="hero-top">
              <div>
                <div class="eyebrow">
                  <span>{{ currentProvinceMeta.en.toUpperCase() }}</span>
                  <span class="sep">•</span>
                  <span>{{ currentProvinceMeta.districts.length }} อำเภอ</span>
                </div>
                <h1 class="province-heading">จังหวัด{{ selectedProvinceName }}</h1>
                <p class="province-tagline">{{ currentProvinceMeta.tagline }} · {{ formatThaiToday() }}</p>
              </div>
              <div class="anchor-badge">
                <span>สถานีหลัก: อ.{{ heroStation.name }}</span>
              </div>
            </div>

            <div class="hero-body">
              <div class="hero-temp-wrap">
                <div class="wx-icon-box hero-wx-icon">
                  <WeatherIcon :code="heroStation.weather_code" :is-day="heroStation.is_day" :size="96" />
                </div>
                <div>
                  <div class="hero-temp">{{ formatTemp(heroStation.temperature_2m, 1) }}</div>
                  <div class="hero-cond">{{ mapWeatherMeta(heroStation.weather_code, heroStation.is_day).text }}</div>
                </div>
              </div>

              <div class="hero-meta-pills">
                <div class="meta-pill">
                  <span class="meta-k">รู้สึกเหมือน</span>
                  <span class="meta-v">{{ formatTemp(heroStation.apparent_temperature, 1) }}</span>
                </div>
                <div class="meta-pill">
                  <span class="meta-k">ต่ำ / สูง วันนี้</span>
                  <span class="meta-v">{{ formatTemp(heroStation.tempMin, 0) }} / {{ formatTemp(heroStation.tempMax, 0) }}</span>
                </div>
                <div class="meta-pill">
                  <span class="meta-k">ความชื้น</span>
                  <span class="meta-v">{{ heroStation.relative_humidity_2m }}%</span>
                </div>
              </div>
            </div>

            <div class="hero-footer">
              <p class="hero-narrative">{{ buildNarrative(heroStation) }}</p>
              <span class="inspect-cta">ดูกราฟ 24 ชม. →</span>
            </div>
          </div>

          <!-- 4 Bento Telemetry Cards -->
          <div v-if="provinceStats" class="bento-stats">
            <!-- Card 1: Province Thermal Spread -->
            <div class="glass-panel stat-card">
              <div class="stat-head">
                <span class="stat-label">ช่วงอุณหภูมิทั้งจังหวัด</span>
                <span class="stat-sub">เฉลี่ย {{ formatTemp(provinceStats.avgTemp, 1) }}</span>
              </div>
              <div class="spread-values">
                <button type="button" class="spread-point cool" @click="openDistrictModal(provinceStats.coldest)">
                  <span class="tag">หนาวสุด</span>
                  <strong>{{ formatTemp(provinceStats.coldest.temperature_2m, 1) }}</strong>
                  <small>อ.{{ provinceStats.coldest.name }}</small>
                </button>
                <div class="spread-bar-v"></div>
                <button type="button" class="spread-point warm" @click="openDistrictModal(provinceStats.hottest)">
                  <span class="tag">ร้อนสุด</span>
                  <strong>{{ formatTemp(provinceStats.hottest.temperature_2m, 1) }}</strong>
                  <small>อ.{{ provinceStats.hottest.name }}</small>
                </button>
              </div>
            </div>

            <!-- Card 2: Air Quality & UV -->
            <div class="glass-panel stat-card">
              <div class="stat-head">
                <span class="stat-label">คุณภาพอากาศ & UV</span>
                <span class="stat-sub">แบบจำลอง CAMS</span>
              </div>
              <div v-if="hasAqiData && provinceStats.avgPm25 !== null" class="aqi-summary">
                <div class="aqi-row">
                  <div>
                    <div class="aqi-big">{{ provinceStats.avgPm25.toFixed(1) }} <small>µg/m³</small></div>
                    <div class="aqi-caption">PM2.5 เฉลี่ยจังหวัด</div>
                  </div>
                  <span
                    class="aqi-badge"
                    :style="{
                      color: aqiInfo(null, provinceStats.avgPm25).color,
                      background: aqiInfo(null, provinceStats.avgPm25).bg,
                    }"
                  >
                    {{ aqiInfo(null, provinceStats.avgPm25).label }}
                  </span>
                </div>
                <div class="uv-row">
                  <span>ดัชนี UV สูงสุด</span>
                  <strong :style="{ color: uvInfo(provinceStats.maxUv).color }">
                    {{ provinceStats.maxUv.toFixed(1) }} ({{ uvInfo(provinceStats.maxUv).label }})
                  </strong>
                </div>
              </div>
              <div v-else class="aqi-fallback">
                <span>ความชื้นเฉลี่ย {{ provinceStats.avgHumidity }}%</span>
                <small>มีฝน {{ provinceStats.rainyCount }} / {{ weather.length }} อำเภอ</small>
              </div>
            </div>

            <!-- Card 3: Sun Arc Telemetry -->
            <div v-if="sunArc" class="glass-panel stat-card">
              <div class="stat-head">
                <span class="stat-label">ดวงอาทิตย์วันนี้</span>
                <span class="stat-sub">{{ sunArc.daylight }}</span>
              </div>
              <div class="sun-arc-wrap">
                <svg viewBox="0 0 200 84" class="sun-arc-svg" aria-hidden="true">
                  <line x1="10" y1="74" x2="190" y2="74" stroke="currentColor" stroke-opacity="0.16" stroke-dasharray="3 3" />
                  <path d="M 16 74 Q 100 8 184 74" fill="none" stroke="currentColor" stroke-opacity="0.22" stroke-width="2" />
                  <path d="M 16 74 Q 100 8 184 74" fill="none" stroke="#fbbf24" stroke-width="2.2" stroke-opacity="0.65" :stroke-dasharray="`${sunArc.progress * 2.1} 300`" />
                  <circle v-if="sunArc.isDaylight" :cx="sunArc.x" :cy="sunArc.y" r="10" fill="#fbbf24" opacity="0.24" />
                  <circle
                    :cx="sunArc.x"
                    :cy="sunArc.y"
                    r="5.5"
                    :fill="sunArc.isDaylight ? '#fbbf24' : '#818cf8'"
                    stroke="#fff"
                    stroke-width="1.5"
                  />
                </svg>
                <div class="sun-times">
                  <span>ขึ้น {{ sunArc.sunrise }} น.</span>
                  <span>ตก {{ sunArc.sunset }} น.</span>
                </div>
              </div>
            </div>

            <!-- Card 4: Wind & Pressure -->
            <div class="glass-panel stat-card">
              <div class="stat-head">
                <span class="stat-label">ลมและความกดอากาศ</span>
                <span class="stat-sub">อ.{{ heroStation.name }}</span>
              </div>
              <div class="wind-bento">
                <div class="compass-ring" aria-hidden="true">
                  <span class="c-n">N</span>
                  <div
                    class="compass-needle"
                    :style="{ transform: `rotate(${heroStation.wind_direction_10m || 0}deg)` }"
                  >
                    <svg viewBox="0 0 24 24" width="22" height="22">
                      <path d="M12 2L16 14L12 11.5L8 14L12 2Z" fill="#38bdf8" />
                      <path d="M12 22L15 14L12 11.5L9 14L12 22Z" fill="currentColor" opacity="0.3" />
                    </svg>
                  </div>
                </div>
                <div class="wind-metrics">
                  <div class="wind-speed">{{ Math.round(heroStation.wind_speed_10m || 0) }} <small>กม./ชม.</small></div>
                  <div class="wind-dir">ทิศ{{ windDirectionInfo(heroStation.wind_direction_10m).thai }} ({{ windDirectionInfo(heroStation.wind_direction_10m).short }})</div>
                  <div class="pressure-val">ความกดอากาศ {{ Math.round(heroStation.pressure_msl || 1013) }} hPa</div>
                </div>
              </div>
            </div>
          </div>
        </section>

        <!-- 2. Highlight Extremes Strip -->
        <section v-if="provinceStats" class="extremes-strip" aria-label="ไฮไลต์สภาพอากาศระดับอำเภอ">
          <button type="button" class="extreme-chip" @click="openDistrictModal(provinceStats.coldest)">
            <span class="ex-dot cool"></span>
            <span>หนาวสุด: <strong>อ.{{ provinceStats.coldest.name }}</strong> ({{ formatTemp(provinceStats.coldest.temperature_2m, 1) }})</span>
          </button>
          <button type="button" class="extreme-chip" @click="openDistrictModal(provinceStats.hottest)">
            <span class="ex-dot warm"></span>
            <span>ร้อนสุด: <strong>อ.{{ provinceStats.hottest.name }}</strong> ({{ formatTemp(provinceStats.hottest.temperature_2m, 1) }})</span>
          </button>
          <button type="button" class="extreme-chip" @click="openDistrictModal(provinceStats.humidest)">
            <span class="ex-dot humid"></span>
            <span>ชื้นสุด: <strong>อ.{{ provinceStats.humidest.name }}</strong> ({{ provinceStats.humidest.relative_humidity_2m }}%)</span>
          </button>
          <button type="button" class="extreme-chip" @click="openDistrictModal(provinceStats.windiest)">
            <span class="ex-dot wind"></span>
            <span>ลมแรงสุด: <strong>อ.{{ provinceStats.windiest.name }}</strong> ({{ Math.round(provinceStats.windiest.wind_speed_10m || 0) }} กม./ชม.)</span>
          </button>
          <button v-if="provinceStats.highestPm" type="button" class="extreme-chip" @click="openDistrictModal(provinceStats.highestPm)">
            <span class="ex-dot" :style="{ background: aqiInfo(null, provinceStats.highestPm.pm2_5).color }"></span>
            <span>PM2.5 สูงสุด: <strong>อ.{{ provinceStats.highestPm.name }}</strong> ({{ provinceStats.highestPm.pm2_5.toFixed(1) }} µg/m³)</span>
          </button>
        </section>

        <!-- 3. Filter, Search & View Controls Toolbar -->
        <section class="toolbar glass-panel">
          <div class="toolbar-left">
            <div class="search-box">
              <svg viewBox="0 0 24 24" width="16" height="16" fill="none" stroke="currentColor" stroke-width="2" class="search-ico">
                <circle cx="11" cy="11" r="7" />
                <path d="m20 20-3.5-3.5" stroke-linecap="round" />
              </svg>
              <input
                v-model="searchQuery"
                type="search"
                placeholder="ค้นหาอำเภอ..."
                aria-label="ค้นหาอำเภอ"
              />
              <button v-if="searchQuery" type="button" class="clear-search" @click="searchQuery = ''" aria-label="ล้างคำค้นหา">
                ✕
              </button>
            </div>

            <div class="filter-chips" role="tablist" aria-label="ตัวกรองสภาพอากาศ">
              <button type="button" class="filter-chip" :class="{ active: conditionFilter === 'all' }" @click="conditionFilter = 'all'">
                ทั้งหมด ({{ weather.length }})
              </button>
              <button type="button" class="filter-chip" :class="{ active: conditionFilter === 'cool' }" @click="conditionFilter = 'cool'">
                อากาศเย็น ≤20°C
              </button>
              <button type="button" class="filter-chip" :class="{ active: conditionFilter === 'clear' }" @click="conditionFilter = 'clear'">
                ฟ้าโปร่ง
              </button>
              <button type="button" class="filter-chip" :class="{ active: conditionFilter === 'fog' }" @click="conditionFilter = 'fog'">
                มีหมอก
              </button>
              <button type="button" class="filter-chip" :class="{ active: conditionFilter === 'rain' }" @click="conditionFilter = 'rain'">
                ฝนตก
              </button>
              <button type="button" class="filter-chip" :class="{ active: conditionFilter === 'pinned' }" @click="conditionFilter = 'pinned'">
                ★ ปักหมุด ({{ pinnedInProvinceCount }})
              </button>
            </div>
          </div>

          <div class="toolbar-right">
            <select v-model="sortBy" class="sort-select" aria-label="เรียงลำดับอำเภอ">
              <option value="default">เรียงตามลำดับอำเภอ</option>
              <option value="temp-asc">อุณหภูมิ: หนาว → ร้อน</option>
              <option value="temp-desc">อุณหภูมิ: ร้อน → หนาว</option>
              <option value="humidity-desc">ความชื้น: มาก → น้อย</option>
              <option value="wind-desc">ความเร็วลม: แรง → เบา</option>
              <option v-if="hasAqiData" value="pm25-desc">PM2.5: สูง → ต่ำ</option>
            </select>

            <div class="view-switch" role="group" aria-label="รูปแบบการแสดงผล">
              <button type="button" :class="{ active: viewMode === 'grid' }" @click="viewMode = 'grid'" title="มุมมองการ์ด">
                <svg viewBox="0 0 24 24" width="16" height="16" fill="none" stroke="currentColor" stroke-width="2">
                  <rect x="3" y="3" width="7" height="7" rx="1.5" />
                  <rect x="14" y="3" width="7" height="7" rx="1.5" />
                  <rect x="3" y="14" width="7" height="7" rx="1.5" />
                  <rect x="14" y="14" width="7" height="7" rx="1.5" />
                </svg>
              </button>
              <button type="button" :class="{ active: viewMode === 'table' }" @click="viewMode = 'table'" title="มุมมองตารางข้อมูล">
                <svg viewBox="0 0 24 24" width="16" height="16" fill="none" stroke="currentColor" stroke-width="2">
                  <path d="M4 6h16M4 12h16M4 18h16" stroke-linecap="round" />
                </svg>
              </button>
            </div>
          </div>
        </section>

        <!-- Empty Filtered State -->
        <section v-if="filteredDistricts.length === 0" class="glass-panel empty-state">
          <div class="empty-emoji">🔍</div>
          <h3>ไม่พบอำเภอที่ตรงกับเงื่อนไข</h3>
          <p>ลองเปลี่ยนคำค้นหา หรือล้างตัวกรองเพื่อดูอำเภอทั้งหมดใน จ.{{ selectedProvinceName }}</p>
          <button
            type="button"
            class="primary-btn"
            @click="searchQuery = ''; conditionFilter = 'all'"
          >
            แสดงอำเภอทั้งหมด
          </button>
        </section>

        <!-- 4A. District Cards Grid -->
        <section v-else-if="viewMode === 'grid'" class="cards-grid">
          <article
            v-for="d in filteredDistricts"
            :key="d.name"
            class="glass-panel district-card"
            :style="{ '--card-accent': mapWeatherMeta(d.weather_code, d.is_day).accent }"
            @click="openDistrictModal(d)"
            role="button"
            tabindex="0"
            @keydown.enter="openDistrictModal(d)"
          >
            <div class="card-accent-line"></div>

            <div class="card-header">
              <div>
                <h2 class="district-name">{{ d.name }}</h2>
                <span class="district-cond">{{ mapWeatherMeta(d.weather_code, d.is_day).text }}</span>
              </div>
              <button
                type="button"
                class="star-btn"
                :class="{ pinned: isFavorite(d.name) }"
                @click.stop="toggleFavorite(d.name)"
                :aria-label="isFavorite(d.name) ? `ยกเลิกปักหมุด ${d.name}` : `ปักหมุด ${d.name}`"
                title="ปักหมุดอำเภอ"
              >
                <svg viewBox="0 0 24 24" width="17" height="17" :fill="isFavorite(d.name) ? 'currentColor' : 'none'" stroke="currentColor" stroke-width="2">
                  <polygon points="12 2 15.09 8.26 22 9.27 17 14.14 18.18 21.02 12 17.77 5.82 21.02 7 14.14 2 9.27 8.91 8.26 12 2" stroke-linejoin="round" />
                </svg>
              </button>
            </div>

            <div class="card-main">
              <div class="card-temp-block">
                <div class="card-temp">{{ formatTemp(d.temperature_2m, 1) }}</div>
                <div class="card-feels">รู้สึก {{ formatTemp(d.apparent_temperature, 0) }}</div>
              </div>
              <div class="wx-icon-box">
                <WeatherIcon :code="d.weather_code" :is-day="d.is_day" :size="52" />
              </div>
            </div>

            <!-- Apple Weather-style Thermal Range Bar -->
            <div class="range-wrap">
              <span class="range-num">{{ formatTemp(d.tempMin, 0) }}</span>
              <div class="range-track">
                <div
                  class="range-fill"
                  :style="{
                    left: `${rangeBarMetrics(d).left}%`,
                    width: `${rangeBarMetrics(d).width}%`,
                  }"
                ></div>
                <div
                  class="range-dot"
                  :style="{ left: `${rangeBarMetrics(d).dot}%` }"
                ></div>
              </div>
              <span class="range-num">{{ formatTemp(d.tempMax, 0) }}</span>
            </div>

            <div class="card-footer">
              <span class="mini-stat" title="ความชื้นสัมพัทธ์">
                <svg viewBox="0 0 24 24" width="13" height="13" fill="none" stroke="currentColor" stroke-width="2.1">
                  <path d="M12 2.69l5.66 5.66a8 8 0 1 1-11.31 0z" />
                </svg>
                {{ d.relative_humidity_2m }}%
              </span>
              <span class="mini-stat" title="ความเร็วลม">
                <svg viewBox="0 0 24 24" width="13" height="13" fill="none" stroke="currentColor" stroke-width="2.1">
                  <path d="M9.59 4.59A2 2 0 1 1 11 8H2m10.59 11.41A2 2 0 1 0 14 16H2m15.73-8.27A2.5 2.5 0 1 1 19.5 12H2" stroke-linecap="round" />
                </svg>
                {{ Math.round(d.wind_speed_10m || 0) }} กม./ชม.
              </span>
              <span
                v-if="d.pm2_5 != null"
                class="pm-pill"
                :style="{
                  color: aqiInfo(d.us_aqi, d.pm2_5).color,
                  background: aqiInfo(d.us_aqi, d.pm2_5).bg,
                }"
                title="ฝุ่นละออง PM2.5"
              >
                PM {{ Math.round(d.pm2_5) }}
              </span>
              <span v-else-if="d.elevation != null" class="mini-stat" title="ความสูงจากระดับน้ำทะเล">
                ▲ {{ Math.round(d.elevation) }} ม.
              </span>
            </div>
          </article>
        </section>

        <!-- 4B. Meteorological Matrix Table View -->
        <section v-else class="glass-panel table-panel">
          <div class="table-scroll">
            <table class="wx-table">
              <thead>
                <tr>
                  <th>อำเภอ</th>
                  <th>สภาพอากาศ</th>
                  <th class="num">อุณหภูมิ</th>
                  <th class="num">รู้สึกเหมือน</th>
                  <th class="num">ต่ำ / สูง</th>
                  <th class="num">ความชื้น</th>
                  <th class="num">ลม</th>
                  <th v-if="hasAqiData" class="num">PM2.5</th>
                  <th class="num">ความสูง</th>
                </tr>
              </thead>
              <tbody>
                <tr v-for="d in filteredDistricts" :key="d.name" @click="openDistrictModal(d)">
                  <td class="td-district">
                    <button
                      type="button"
                      class="star-inline"
                      :class="{ pinned: isFavorite(d.name) }"
                      @click.stop="toggleFavorite(d.name)"
                    >
                      ★
                    </button>
                    <span>{{ d.name }}</span>
                  </td>
                  <td>
                    <div class="td-cond">
                      <div class="wx-icon-box">
                        <WeatherIcon :code="d.weather_code" :is-day="d.is_day" :size="26" />
                      </div>
                      <span>{{ mapWeatherMeta(d.weather_code, d.is_day).text }}</span>
                    </div>
                  </td>
                  <td class="num strong">{{ formatTemp(d.temperature_2m, 1) }}</td>
                  <td class="num muted">{{ formatTemp(d.apparent_temperature, 1) }}</td>
                  <td class="num muted">{{ formatTemp(d.tempMin, 0) }} / {{ formatTemp(d.tempMax, 0) }}</td>
                  <td class="num">{{ d.relative_humidity_2m }}%</td>
                  <td class="num">{{ Math.round(d.wind_speed_10m || 0) }} กม./ชม. {{ windDirectionInfo(d.wind_direction_10m).short }}</td>
                  <td v-if="hasAqiData" class="num">
                    <span
                      v-if="d.pm2_5 != null"
                      class="pm-pill"
                      :style="{
                        color: aqiInfo(d.us_aqi, d.pm2_5).color,
                        background: aqiInfo(d.us_aqi, d.pm2_5).bg,
                      }"
                    >
                      {{ d.pm2_5.toFixed(1) }}
                    </span>
                    <span v-else>--</span>
                  </td>
                  <td class="num muted">{{ d.elevation != null ? `${Math.round(d.elevation)} ม.` : '--' }}</td>
                </tr>
              </tbody>
            </table>
          </div>
        </section>
      </template>

      <footer class="app-footer">
        <span>แหล่งข้อมูลอุตุนิยมวิทยา: Open-Meteo Forecast &amp; CAMS Air Quality API</span>
        <span>โซนเวลา: Asia/Bangkok (UTC+7)</span>
      </footer>
    </main>

    <!-- 5. District Deep-Dive Modal -->
    <Teleport to="body">
      <div
        v-if="selectedDistrict"
        class="modal-backdrop"
        :class="`theme-${themeMode}`"
        @click.self="closeDistrictModal"
        role="dialog"
        aria-modal="true"
        :aria-label="`รายละเอียดสภาพอากาศ อำเภอ${selectedDistrict.name}`"
      >
        <div class="modal-sheet">
          <div class="modal-header">
            <div class="modal-title-group">
              <div class="modal-badges">
                <span class="modal-prov-tag">จ.{{ selectedProvinceName }}</span>
                <span v-if="selectedDistrict.elevation != null" class="modal-elev-tag">
                  ▲ ความสูง ~{{ Math.round(selectedDistrict.elevation) }} ม. รทก.
                </span>
                <span class="modal-coord-tag">
                  {{ selectedDistrict.lat.toFixed(3) }}°N, {{ selectedDistrict.lon.toFixed(3) }}°E
                </span>
              </div>
              <h2>อำเภอ{{ selectedDistrict.name }}</h2>
              <p>{{ buildNarrative(selectedDistrict) }}</p>
            </div>
            <button type="button" class="modal-close" @click="closeDistrictModal" aria-label="ปิดหน้าต่าง">
              ✕
            </button>
          </div>

          <div class="modal-hero-strip">
            <div class="modal-hero-left">
              <div class="wx-icon-box">
                <WeatherIcon :code="selectedDistrict.weather_code" :is-day="selectedDistrict.is_day" :size="72" />
              </div>
              <div>
                <div class="modal-big-temp">{{ formatTemp(selectedDistrict.temperature_2m, 1) }}</div>
                <div class="modal-cond-text">{{ mapWeatherMeta(selectedDistrict.weather_code, selectedDistrict.is_day).text }}</div>
              </div>
            </div>
            <div class="modal-hero-right">
              <div><span>ต่ำ / สูง วันนี้</span><strong>{{ formatTemp(selectedDistrict.tempMin, 1) }} / {{ formatTemp(selectedDistrict.tempMax, 1) }}</strong></div>
              <div><span>โอกาสฝนวันนี้</span><strong>{{ selectedDistrict.rainProbToday }}%</strong></div>
              <div><span>ปริมาณฝนขณะนี้</span><strong>{{ (selectedDistrict.precipitation || 0).toFixed(1) }} มม.</strong></div>
            </div>
          </div>

          <!-- 24-Hour Interactive SVG Chart -->
          <div class="modal-section">
            <div class="section-title-row">
              <h3>พยากรณ์ 24 ชั่วโมงข้างหน้า</h3>
              <span v-if="activeHourIdx !== null && hourlyData?.[activeHourIdx]" class="hover-readout">
                {{ hourlyData[activeHourIdx].hourLabel }} น. ·
                <strong>{{ formatTemp(hourlyData[activeHourIdx].temp, 1) }}</strong> ·
                โอกาสฝน {{ hourlyData[activeHourIdx].rainProb }}%
              </span>
              <span v-else class="section-hint">เลื่อนเมาส์หรือแตะบนกราฟเพื่อดูค่ารายชั่วโมง</span>
            </div>

            <div v-if="hourlyLoading" class="skeleton chart-skeleton"></div>
            <div v-else-if="hourlyError" class="hourly-err">{{ hourlyError }}</div>
            <div v-else-if="hourlyChart" class="chart-wrap">
              <svg
                :viewBox="`0 0 ${hourlyChart.W} ${hourlyChart.H}`"
                class="hourly-svg"
                @mouseleave="activeHourIdx = null"
              >
                <defs>
                  <linearGradient id="tempAreaGrad" x1="0" y1="0" x2="0" y2="1">
                    <stop offset="0%" stop-color="#38bdf8" stop-opacity="0.42" />
                    <stop offset="100%" stop-color="#38bdf8" stop-opacity="0.02" />
                  </linearGradient>
                  <linearGradient id="tempLineGrad" x1="0" y1="0" x2="1" y2="0">
                    <stop offset="0%" stop-color="#38bdf8" />
                    <stop offset="50%" stop-color="#818cf8" />
                    <stop offset="100%" stop-color="#f59e0b" />
                  </linearGradient>
                </defs>

                <!-- Horizontal Reference Lines -->
                <line :x1="hourlyChart.padL" :y1="hourlyChart.padT" :x2="hourlyChart.W - 16" :y2="hourlyChart.padT" class="grid-line" />
                <line :x1="hourlyChart.padL" :y1="hourlyChart.padT + hourlyChart.innerH / 2" :x2="hourlyChart.W - 16" :y2="hourlyChart.padT + hourlyChart.innerH / 2" class="grid-line" />
                <line :x1="hourlyChart.padL" :y1="hourlyChart.baseLineY" :x2="hourlyChart.W - 16" :y2="hourlyChart.baseLineY" class="grid-line" />

                <text x="6" :y="hourlyChart.padT + 4" class="axis-label">{{ hourlyChart.maxLabel }}</text>
                <text x="6" :y="hourlyChart.padT + hourlyChart.innerH / 2 + 4" class="axis-label">{{ hourlyChart.midLabel }}</text>
                <text x="6" :y="hourlyChart.baseLineY + 4" class="axis-label">{{ hourlyChart.minLabel }}</text>

                <!-- Rain Probability Mini Bars along bottom -->
                <rect
                  v-for="pt in hourlyChart.points"
                  :key="`rain-${pt.idx}`"
                  :x="pt.x - 5"
                  :y="hourlyChart.baseLineY - (pt.rainProb / 100) * 32"
                  width="10"
                  :height="(pt.rainProb / 100) * 32"
                  rx="2"
                  fill="#60a5fa"
                  opacity="0.28"
                />

                <!-- Area & Curve -->
                <path :d="hourlyChart.areaPath" fill="url(#tempAreaGrad)" />
                <path :d="hourlyChart.linePath" fill="none" stroke="url(#tempLineGrad)" stroke-width="2.8" stroke-linecap="round" />

                <!-- Active Hover Indicator -->
                <template v-if="activeHourIdx !== null && hourlyChart.points[activeHourIdx]">
                  <line
                    :x1="hourlyChart.points[activeHourIdx].x"
                    :y1="hourlyChart.padT"
                    :x2="hourlyChart.points[activeHourIdx].x"
                    :y2="hourlyChart.baseLineY"
                    stroke="currentColor"
                    stroke-opacity="0.35"
                    stroke-dasharray="3 3"
                  />
                  <circle
                    :cx="hourlyChart.points[activeHourIdx].x"
                    :cy="hourlyChart.points[activeHourIdx].y"
                    r="6"
                    fill="#38bdf8"
                    stroke="#fff"
                    stroke-width="2"
                  />
                </template>

                <!-- X Axis Time Ticks (Every 3 hours) -->
                <template v-for="pt in hourlyChart.points" :key="`lbl-${pt.idx}`">
                  <text
                    v-if="pt.idx % 3 === 0"
                    :x="pt.x"
                    :y="hourlyChart.H - 8"
                    text-anchor="middle"
                    class="axis-label"
                  >
                    {{ pt.hourLabel }}
                  </text>
                </template>

                <!-- Invisible Hit Targets -->
                <rect
                  v-for="pt in hourlyChart.points"
                  :key="`hit-${pt.idx}`"
                  :x="pt.x - 13"
                  y="0"
                  width="26"
                  :height="hourlyChart.H"
                  fill="transparent"
                  @mouseenter="activeHourIdx = pt.idx"
                  @touchstart.passive="activeHourIdx = pt.idx"
                />
              </svg>
            </div>
          </div>

          <!-- 5-Day Outlook -->
          <div v-if="selectedDistrict.daily?.length" class="modal-section">
            <h3>พยากรณ์ 5 วันล่วงหน้า</h3>
            <div class="forecast-list">
              <div v-for="(day, idx) in selectedDistrict.daily" :key="day.date" class="forecast-row">
                <span class="f-day">{{ formatDayLabel(day.date, idx) }}</span>
                <div class="f-cond">
                  <div class="wx-icon-box">
                    <WeatherIcon :code="day.weather_code" :is-day="1" :size="28" />
                  </div>
                  <span class="f-rain" v-if="day.rainProb >= 15">💧 {{ day.rainProb }}%</span>
                </div>
                <span class="f-desc">{{ mapWeatherMeta(day.weather_code, 1).short }}</span>
                <div class="f-temps">
                  <span class="f-min">{{ formatTemp(day.tempMin, 0) }}</span>
                  <div class="f-bar"></div>
                  <span class="f-max">{{ formatTemp(day.tempMax, 0) }}</span>
                </div>
              </div>
            </div>
          </div>

          <!-- Detailed Telemetry Grid -->
          <div class="modal-telemetry">
            <div class="tel-box">
              <span>รู้สึกเหมือน</span>
              <strong>{{ formatTemp(selectedDistrict.apparent_temperature, 1) }}</strong>
            </div>
            <div class="tel-box">
              <span>ความชื้นสัมพัทธ์</span>
              <strong>{{ selectedDistrict.relative_humidity_2m }}%</strong>
            </div>
            <div class="tel-box">
              <span>ลม &amp; ทิศทาง</span>
              <strong>{{ Math.round(selectedDistrict.wind_speed_10m || 0) }} กม./ชม. ({{ windDirectionInfo(selectedDistrict.wind_direction_10m).thai }})</strong>
            </div>
            <div class="tel-box">
              <span>ความกดอากาศ</span>
              <strong>{{ Math.round(selectedDistrict.pressure_msl || 1013) }} hPa</strong>
            </div>
            <div class="tel-box">
              <span>เมฆปกคลุม</span>
              <strong>{{ selectedDistrict.cloud_cover ?? 0 }}%</strong>
            </div>
            <div class="tel-box">
              <span>ดวงอาทิตย์ขึ้น / ตก</span>
              <strong>{{ formatClock(selectedDistrict.sunrise) }} / {{ formatClock(selectedDistrict.sunset) }}</strong>
            </div>
            <div v-if="selectedDistrict.pm2_5 != null" class="tel-box">
              <span>PM2.5 / PM10</span>
              <strong :style="{ color: aqiInfo(selectedDistrict.us_aqi, selectedDistrict.pm2_5).color }">
                {{ selectedDistrict.pm2_5.toFixed(1) }} / {{ (selectedDistrict.pm10 ?? 0).toFixed(0) }} µg/m³
              </strong>
            </div>
            <div v-if="selectedDistrict.us_aqi != null" class="tel-box">
              <span>US AQI / UV Index</span>
              <strong>
                AQI {{ Math.round(selectedDistrict.us_aqi) }} · UV {{ (selectedDistrict.uv_index ?? 0).toFixed(1) }}
              </strong>
            </div>
          </div>
        </div>
      </div>
    </Teleport>
  </div>
</template>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Noto+Sans+Thai:wght@400;500;600;700;800&family=Plus+Jakarta+Sans:wght@500;600;700;800&display=swap');

/* ==========================================================================
   Theme Variables & Atmospheric Moods
   ========================================================================== */
.wx-shell {
  --font-sans: 'Plus Jakarta Sans', 'Noto Sans Thai', system-ui, -apple-system, sans-serif;
  --bg-base: #070b14;
  --bg-gradient: radial-gradient(circle at 18% 12%, rgba(56, 189, 248, 0.2), transparent 44%),
    radial-gradient(circle at 84% 18%, rgba(245, 158, 11, 0.14), transparent 42%),
    linear-gradient(160deg, #070b14 0%, #0d1629 52%, #09101d 100%);
  --glass-bg: rgba(17, 25, 44, 0.62);
  --glass-bg-hover: rgba(24, 35, 61, 0.78);
  --glass-border: rgba(255, 255, 255, 0.1);
  --glass-border-hover: rgba(255, 255, 255, 0.22);
  --text-primary: #f8fafc;
  --text-secondary: #94a3b8;
  --text-muted: #64748b;
  --chip-bg: rgba(255, 255, 255, 0.06);
  --chip-active-bg: rgba(56, 189, 248, 0.18);
  --chip-active-border: rgba(56, 189, 248, 0.55);
  --shadow-lg: 0 20px 50px rgba(0, 0, 0, 0.45);
  --accent: #38bdf8;
  --orb-1: rgba(56, 189, 248, 0.24);
  --orb-2: rgba(245, 158, 11, 0.16);
  --orb-3: rgba(99, 102, 241, 0.18);

  position: relative;
  min-height: 100vh;
  font-family: var(--font-sans);
  color: var(--text-primary);
  background: var(--bg-base);
  background-image: var(--bg-gradient);
  overflow-x: hidden;
  font-variant-numeric: tabular-nums;
  transition: background 0.5s ease, color 0.3s ease;
}

.wx-shell.theme-light {
  --bg-base: #eef4fb;
  --bg-gradient: radial-gradient(circle at 18% 12%, rgba(56, 189, 248, 0.22), transparent 46%),
    radial-gradient(circle at 86% 14%, rgba(251, 191, 36, 0.2), transparent 44%),
    linear-gradient(165deg, #f3f7fc 0%, #e5eef9 55%, #edf3fa 100%);
  --glass-bg: rgba(255, 255, 255, 0.72);
  --glass-bg-hover: rgba(255, 255, 255, 0.94);
  --glass-border: rgba(15, 23, 42, 0.08);
  --glass-border-hover: rgba(14, 165, 233, 0.35);
  --text-primary: #0f172a;
  --text-secondary: #475569;
  --text-muted: #64748b;
  --chip-bg: rgba(15, 23, 42, 0.05);
  --chip-active-bg: rgba(14, 165, 233, 0.14);
  --chip-active-border: rgba(14, 165, 233, 0.45);
  --shadow-lg: 0 18px 42px rgba(15, 23, 42, 0.08);
  --accent: #0284c7;
  --orb-1: rgba(56, 189, 248, 0.22);
  --orb-2: rgba(251, 191, 36, 0.18);
  --orb-3: rgba(99, 102, 241, 0.12);
}

/* Dynamic Weather Moods */
.wx-shell.theme-dark.mood-night {
  --orb-1: rgba(99, 102, 241, 0.24);
  --orb-2: rgba(30, 64, 175, 0.22);
}
.wx-shell.theme-dark.mood-fog {
  --orb-1: rgba(45, 212, 191, 0.2);
  --orb-2: rgba(148, 163, 184, 0.16);
}
.wx-shell.theme-dark.mood-rain,
.wx-shell.theme-dark.mood-storm {
  --orb-1: rgba(59, 130, 246, 0.24);
  --orb-2: rgba(139, 92, 246, 0.22);
}

/* Ambient Layer */
.ambient-layer {
  position: fixed;
  inset: 0;
  pointer-events: none;
  z-index: 0;
  overflow: hidden;
}
.orb {
  position: absolute;
  border-radius: 999px;
  filter: blur(85px);
  animation: orbDrift 18s ease-in-out infinite alternate;
}
.orb-1 {
  width: 460px;
  height: 460px;
  top: -120px;
  left: -80px;
  background: var(--orb-1);
}
.orb-2 {
  width: 400px;
  height: 400px;
  top: 10%;
  right: -110px;
  background: var(--orb-2);
  animation-delay: -6s;
}
.orb-3 {
  width: 380px;
  height: 380px;
  bottom: -140px;
  left: 35%;
  background: var(--orb-3);
  animation-delay: -11s;
}
@keyframes orbDrift {
  0% { transform: translate(0, 0) scale(1); }
  100% { transform: translate(28px, 22px) scale(1.08); }
}

/* ==========================================================================
   Top Observatory Bar & Province Navigation
   ========================================================================== */
.topbar {
  position: sticky;
  top: 0;
  z-index: 30;
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  background: color-mix(in srgb, var(--bg-base) 76%, transparent);
  border-bottom: 1px solid var(--glass-border);
}
.topbar-inner {
  max-width: 1320px;
  margin: 0 auto;
  padding: 14px 24px 10px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  flex-wrap: wrap;
}
.brand {
  display: flex;
  align-items: center;
  gap: 12px;
}
.brand-logo {
  width: 40px;
  height: 40px;
  border-radius: 12px;
  display: grid;
  place-items: center;
  color: var(--accent);
  background: var(--chip-active-bg);
  border: 1px solid var(--chip-active-border);
}
.brand-title {
  font-size: 15px;
  font-weight: 800;
  letter-spacing: 0.08em;
}
.brand-sub {
  font-size: 12px;
  color: var(--text-secondary);
}

.topbar-actions {
  display: flex;
  align-items: center;
  gap: 8px;
}
.live-pill {
  display: inline-flex;
  align-items: center;
  gap: 7px;
  padding: 7px 12px;
  border-radius: 999px;
  font-size: 12px;
  color: var(--text-secondary);
  background: var(--chip-bg);
  border: 1px solid var(--glass-border);
}
.live-dot {
  width: 7px;
  height: 7px;
  border-radius: 50%;
  background: #10b981;
  box-shadow: 0 0 0 3px rgba(16, 185, 129, 0.25);
  animation: pulseDot 2s infinite;
}
@keyframes pulseDot {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.45; }
}

.icon-pill,
.refresh-btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 7px;
  height: 36px;
  padding: 0 12px;
  border-radius: 10px;
  border: 1px solid var(--glass-border);
  background: var(--chip-bg);
  color: var(--text-primary);
  font-family: inherit;
  font-size: 13px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s ease;
}
.icon-pill:hover,
.refresh-btn:hover:not(:disabled) {
  background: var(--glass-bg-hover);
  border-color: var(--glass-border-hover);
  transform: translateY(-1px);
}
.refresh-btn {
  background: var(--chip-active-bg);
  border-color: var(--chip-active-border);
  padding: 0 14px;
}
.refresh-btn:disabled {
  opacity: 0.65;
  cursor: wait;
}
.refresh-btn.is-spinning svg {
  animation: spin 0.9s linear infinite;
}
@keyframes spin {
  to { transform: rotate(360deg); }
}

/* Province Pills */
.province-nav {
  max-width: 1320px;
  margin: 0 auto;
  padding: 4px 24px 12px;
}
.province-scroll {
  display: flex;
  gap: 8px;
  overflow-x: auto;
  scrollbar-width: none;
  padding-bottom: 2px;
}
.province-scroll::-webkit-scrollbar {
  display: none;
}
.province-chip {
  flex: 0 0 auto;
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 8px 14px;
  border-radius: 999px;
  border: 1px solid var(--glass-border);
  background: var(--chip-bg);
  color: var(--text-secondary);
  font-family: inherit;
  font-size: 13.5px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s cubic-bezier(0.2, 0.8, 0.2, 1);
}
.province-chip:hover {
  color: var(--text-primary);
  border-color: var(--glass-border-hover);
  transform: translateY(-1px);
}
.province-chip.active {
  color: var(--text-primary);
  background: var(--chip-active-bg);
  border-color: var(--chip-active-border);
  box-shadow: 0 6px 20px rgba(56, 189, 248, 0.16);
}
.prov-count {
  font-size: 11px;
  font-weight: 700;
  padding: 1px 7px;
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.1);
}
.theme-light .prov-count {
  background: rgba(15, 23, 42, 0.08);
}

/* ==========================================================================
   Container & Glass Panels
   ========================================================================== */
.container {
  position: relative;
  z-index: 1;
  max-width: 1320px;
  margin: 0 auto;
  padding: 24px 24px 48px;
}
.glass-panel {
  background: var(--glass-bg);
  backdrop-filter: blur(18px);
  -webkit-backdrop-filter: blur(18px);
  border: 1px solid var(--glass-border);
  border-radius: 22px;
  box-shadow: var(--shadow-lg);
}

/* ==========================================================================
   Hero Grid (Executive Province Overview + 4 Bento Cards)
   ========================================================================== */
.hero-grid {
  display: grid;
  grid-template-columns: 1.15fr 1fr;
  gap: 16px;
}
.hero-main {
  padding: 26px 28px;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  gap: 20px;
  cursor: pointer;
  transition: transform 0.25s ease, border-color 0.25s ease, background 0.25s ease;
}
.hero-main:hover {
  transform: translateY(-2px);
  border-color: var(--glass-border-hover);
  background: var(--glass-bg-hover);
}
.hero-top {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 12px;
  flex-wrap: wrap;
}
.eyebrow {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 11.5px;
  font-weight: 700;
  letter-spacing: 0.12em;
  color: var(--accent);
}
.province-heading {
  margin: 4px 0 4px;
  font-size: clamp(1.75rem, 3vw, 2.35rem);
  font-weight: 800;
  letter-spacing: -0.02em;
  line-height: 1.15;
}
.province-tagline {
  margin: 0;
  font-size: 13.5px;
  color: var(--text-secondary);
}
.anchor-badge {
  padding: 6px 12px;
  border-radius: 999px;
  font-size: 12px;
  font-weight: 600;
  color: var(--text-primary);
  background: var(--chip-bg);
  border: 1px solid var(--glass-border);
}

.hero-body {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 20px;
  flex-wrap: wrap;
}
.hero-temp-wrap {
  display: flex;
  align-items: center;
  gap: 16px;
}
.hero-temp {
  font-size: clamp(3rem, 5vw, 4.35rem);
  font-weight: 800;
  line-height: 1;
  letter-spacing: -0.04em;
}
.hero-cond {
  margin-top: 6px;
  font-size: 16px;
  font-weight: 600;
  color: var(--text-secondary);
}
.hero-meta-pills {
  display: grid;
  grid-template-columns: repeat(3, auto);
  gap: 10px;
}
.meta-pill {
  padding: 10px 14px;
  border-radius: 14px;
  background: var(--chip-bg);
  border: 1px solid var(--glass-border);
  display: flex;
  flex-direction: column;
  gap: 2px;
}
.meta-k {
  font-size: 11.5px;
  color: var(--text-secondary);
}
.meta-v {
  font-size: 15px;
  font-weight: 700;
}

.hero-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 12px;
  padding-top: 14px;
  border-top: 1px solid var(--glass-border);
}
.hero-narrative {
  margin: 0;
  font-size: 13.5px;
  color: var(--text-secondary);
}
.inspect-cta {
  font-size: 13px;
  font-weight: 700;
  color: var(--accent);
  white-space: nowrap;
}

/* Bento Telemetry Cards */
.bento-stats {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 14px;
}
.stat-card {
  padding: 18px 20px;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  gap: 12px;
}
.stat-head {
  display: flex;
  justify-content: space-between;
  align-items: baseline;
  gap: 8px;
}
.stat-label {
  font-size: 12.5px;
  font-weight: 700;
  color: var(--text-secondary);
}
.stat-sub {
  font-size: 11.5px;
  color: var(--text-muted);
}

.spread-values {
  display: flex;
  align-items: stretch;
  gap: 10px;
}
.spread-point {
  flex: 1;
  text-align: left;
  padding: 10px 12px;
  border-radius: 14px;
  border: 1px solid var(--glass-border);
  background: var(--chip-bg);
  color: var(--text-primary);
  font-family: inherit;
  cursor: pointer;
  display: flex;
  flex-direction: column;
  gap: 2px;
  transition: transform 0.18s ease, border-color 0.18s ease;
}
.spread-point:hover {
  transform: translateY(-2px);
  border-color: var(--glass-border-hover);
}
.spread-point .tag {
  font-size: 11px;
  font-weight: 700;
}
.spread-point.cool .tag { color: #38bdf8; }
.spread-point.warm .tag { color: #f59e0b; }
.spread-point strong { font-size: 20px; font-weight: 800; }
.spread-point small { font-size: 11.5px; color: var(--text-secondary); }
.spread-bar-v {
  width: 1px;
  background: var(--glass-border);
}

.aqi-summary {
  display: flex;
  flex-direction: column;
  gap: 12px;
}
.aqi-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 8px;
}
.aqi-big {
  font-size: 26px;
  font-weight: 800;
  line-height: 1.1;
}
.aqi-big small {
  font-size: 12px;
  font-weight: 600;
  color: var(--text-secondary);
}
.aqi-caption {
  font-size: 11.5px;
  color: var(--text-secondary);
}
.aqi-badge {
  padding: 5px 10px;
  border-radius: 999px;
  font-size: 12px;
  font-weight: 700;
}
.uv-row {
  display: flex;
  justify-content: space-between;
  font-size: 12.5px;
  padding-top: 8px;
  border-top: 1px solid var(--glass-border);
  color: var(--text-secondary);
}
.aqi-fallback {
  display: flex;
  flex-direction: column;
  gap: 4px;
  font-size: 15px;
  font-weight: 700;
}
.aqi-fallback small {
  font-size: 12px;
  font-weight: 500;
  color: var(--text-secondary);
}

.sun-arc-wrap {
  display: flex;
  flex-direction: column;
  gap: 4px;
}
.sun-arc-svg {
  width: 100%;
  height: 76px;
}
.sun-times {
  display: flex;
  justify-content: space-between;
  font-size: 12px;
  font-weight: 600;
  color: var(--text-secondary);
}

.wind-bento {
  display: flex;
  align-items: center;
  gap: 14px;
}
.compass-ring {
  position: relative;
  width: 60px;
  height: 60px;
  border-radius: 50%;
  border: 1.5px solid var(--glass-border-hover);
  background: var(--chip-bg);
  display: grid;
  place-items: center;
  flex-shrink: 0;
}
.c-n {
  position: absolute;
  top: 3px;
  font-size: 9px;
  font-weight: 800;
  color: var(--text-muted);
}
.compass-needle {
  transition: transform 0.5s ease;
  display: grid;
  place-items: center;
}
.wind-speed {
  font-size: 22px;
  font-weight: 800;
  line-height: 1.1;
}
.wind-speed small {
  font-size: 12px;
  font-weight: 600;
  color: var(--text-secondary);
}
.wind-dir {
  font-size: 12.5px;
  font-weight: 600;
  color: var(--accent);
  margin-top: 2px;
}
.pressure-val {
  font-size: 11.5px;
  color: var(--text-secondary);
  margin-top: 2px;
}

/* ==========================================================================
   Extremes Strip & Toolbar
   ========================================================================== */
.extremes-strip {
  margin-top: 16px;
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}
.extreme-chip {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 8px 13px;
  border-radius: 999px;
  background: var(--glass-bg);
  border: 1px solid var(--glass-border);
  color: var(--text-secondary);
  font-family: inherit;
  font-size: 12.5px;
  cursor: pointer;
  transition: all 0.2s ease;
}
.extreme-chip strong {
  color: var(--text-primary);
}
.extreme-chip:hover {
  border-color: var(--glass-border-hover);
  transform: translateY(-1px);
}
.ex-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
}
.ex-dot.cool { background: #38bdf8; }
.ex-dot.warm { background: #f59e0b; }
.ex-dot.humid { background: #2dd4bf; }
.ex-dot.wind { background: #818cf8; }

.toolbar {
  margin-top: 18px;
  padding: 12px 16px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 12px;
  flex-wrap: wrap;
  border-radius: 18px;
}
.toolbar-left {
  display: flex;
  align-items: center;
  gap: 10px;
  flex-wrap: wrap;
  flex: 1;
}
.search-box {
  position: relative;
  display: flex;
  align-items: center;
  min-width: 210px;
}
.search-ico {
  position: absolute;
  left: 12px;
  color: var(--text-muted);
  pointer-events: none;
}
.search-box input {
  width: 100%;
  height: 36px;
  padding: 0 30px 0 36px;
  border-radius: 10px;
  border: 1px solid var(--glass-border);
  background: var(--chip-bg);
  color: var(--text-primary);
  font-family: inherit;
  font-size: 13px;
  outline: none;
  transition: border-color 0.2s ease;
}
.search-box input:focus {
  border-color: var(--chip-active-border);
}
.clear-search {
  position: absolute;
  right: 8px;
  border: none;
  background: transparent;
  color: var(--text-muted);
  cursor: pointer;
  font-size: 12px;
}

.filter-chips {
  display: flex;
  gap: 6px;
  flex-wrap: wrap;
}
.filter-chip {
  height: 34px;
  padding: 0 12px;
  border-radius: 10px;
  border: 1px solid transparent;
  background: var(--chip-bg);
  color: var(--text-secondary);
  font-family: inherit;
  font-size: 12.5px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.18s ease;
}
.filter-chip:hover {
  color: var(--text-primary);
}
.filter-chip.active {
  color: var(--text-primary);
  background: var(--chip-active-bg);
  border-color: var(--chip-active-border);
}

.toolbar-right {
  display: flex;
  align-items: center;
  gap: 8px;
}
.sort-select {
  height: 36px;
  padding: 0 12px;
  border-radius: 10px;
  border: 1px solid var(--glass-border);
  background: var(--chip-bg);
  color: var(--text-primary);
  font-family: inherit;
  font-size: 12.5px;
  font-weight: 600;
  outline: none;
  cursor: pointer;
}
.sort-select option {
  background: #0f172a;
  color: #f8fafc;
}
.theme-light .sort-select option {
  background: #ffffff;
  color: #0f172a;
}

.view-switch {
  display: inline-flex;
  padding: 3px;
  border-radius: 10px;
  background: var(--chip-bg);
  border: 1px solid var(--glass-border);
}
.view-switch button {
  width: 32px;
  height: 28px;
  border-radius: 7px;
  border: none;
  background: transparent;
  color: var(--text-secondary);
  display: grid;
  place-items: center;
  cursor: pointer;
  transition: all 0.18s ease;
}
.view-switch button.active {
  background: var(--chip-active-bg);
  color: var(--accent);
}

/* ==========================================================================
   District Cards Grid
   ========================================================================== */
.cards-grid {
  margin-top: 18px;
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(242px, 1fr));
  gap: 14px;
}
.mt-24 { margin-top: 24px; }

.district-card {
  position: relative;
  padding: 18px 18px 16px;
  border-radius: 20px;
  overflow: hidden;
  cursor: pointer;
  display: flex;
  flex-direction: column;
  gap: 14px;
  transition: transform 0.24s cubic-bezier(0.2, 0.8, 0.2, 1), border-color 0.24s ease, background 0.24s ease;
}
.district-card:hover {
  transform: translateY(-4px);
  border-color: var(--glass-border-hover);
  background: var(--glass-bg-hover);
}
.card-accent-line {
  position: absolute;
  top: 0;
  left: 20px;
  right: 20px;
  height: 2.5px;
  border-radius: 0 0 4px 4px;
  background: var(--card-accent, var(--accent));
  opacity: 0.72;
}
.card-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 8px;
}
.district-name {
  margin: 0;
  font-size: 16.5px;
  font-weight: 700;
  line-height: 1.25;
}
.district-cond {
  font-size: 12px;
  color: var(--text-secondary);
}
.star-btn {
  width: 30px;
  height: 30px;
  border-radius: 8px;
  border: 1px solid transparent;
  background: transparent;
  color: var(--text-muted);
  display: grid;
  place-items: center;
  cursor: pointer;
  transition: all 0.18s ease;
}
.star-btn:hover {
  background: var(--chip-bg);
  color: #fbbf24;
}
.star-btn.pinned {
  color: #fbbf24;
}

.card-main {
  display: flex;
  justify-content: space-between;
  align-items: center;
}
.card-temp {
  font-size: 36px;
  font-weight: 800;
  letter-spacing: -0.03em;
  line-height: 1;
}
.card-feels {
  margin-top: 4px;
  font-size: 12px;
  color: var(--text-secondary);
}

/* Apple-style Thermal Range Bar */
.range-wrap {
  display: flex;
  align-items: center;
  gap: 8px;
}
.range-num {
  font-size: 11.5px;
  font-weight: 600;
  color: var(--text-secondary);
  min-width: 26px;
}
.range-num:last-child {
  text-align: right;
}
.range-track {
  position: relative;
  flex: 1;
  height: 5px;
  border-radius: 999px;
  background: rgba(148, 163, 184, 0.22);
}
.range-fill {
  position: absolute;
  top: 0;
  bottom: 0;
  border-radius: 999px;
  background: linear-gradient(90deg, #38bdf8, #fbbf24);
}
.range-dot {
  position: absolute;
  top: 50%;
  width: 9px;
  height: 9px;
  border-radius: 50%;
  background: #ffffff;
  border: 2px solid #0f172a;
  transform: translate(-50%, -50%);
  box-shadow: 0 0 6px rgba(255, 255, 255, 0.6);
}

.card-footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  padding-top: 10px;
  border-top: 1px solid var(--glass-border);
  font-size: 12px;
  color: var(--text-secondary);
}
.mini-stat {
  display: inline-flex;
  align-items: center;
  gap: 4px;
}
.pm-pill {
  padding: 2px 8px;
  border-radius: 999px;
  font-size: 11px;
  font-weight: 700;
}

/* ==========================================================================
   Table View
   ========================================================================== */
.table-panel {
  margin-top: 18px;
  overflow: hidden;
}
.table-scroll {
  overflow-x: auto;
}
.wx-table {
  width: 100%;
  border-collapse: collapse;
  font-size: 13.5px;
}
.wx-table th {
  text-align: left;
  padding: 14px 16px;
  font-size: 12px;
  font-weight: 700;
  color: var(--text-secondary);
  border-bottom: 1px solid var(--glass-border);
  white-space: nowrap;
}
.wx-table td {
  padding: 13px 16px;
  border-bottom: 1px solid var(--glass-border);
  white-space: nowrap;
}
.wx-table tbody tr {
  cursor: pointer;
  transition: background 0.16s ease;
}
.wx-table tbody tr:hover {
  background: var(--chip-bg);
}
.wx-table .num { text-align: right; }
.wx-table .strong { font-weight: 800; font-size: 15px; }
.wx-table .muted { color: var(--text-secondary); }
.td-district {
  display: flex;
  align-items: center;
  gap: 8px;
  font-weight: 700;
}
.star-inline {
  border: none;
  background: transparent;
  color: var(--text-muted);
  cursor: pointer;
  font-size: 15px;
  padding: 0;
}
.star-inline.pinned { color: #fbbf24; }
.td-cond {
  display: inline-flex;
  align-items: center;
  gap: 8px;
}

/* ==========================================================================
   States: Error, Empty, Skeleton
   ========================================================================== */
.error-state,
.empty-state {
  padding: 48px 24px;
  text-align: center;
  margin-top: 18px;
}
.error-icon {
  width: 48px;
  height: 48px;
  margin: 0 auto 12px;
  border-radius: 50%;
  background: rgba(239, 68, 68, 0.18);
  color: #ef4444;
  display: grid;
  place-items: center;
  font-size: 24px;
  font-weight: 800;
}
.empty-emoji {
  font-size: 36px;
  margin-bottom: 8px;
}
.primary-btn {
  margin-top: 14px;
  padding: 10px 20px;
  border-radius: 12px;
  border: 1px solid var(--chip-active-border);
  background: var(--chip-active-bg);
  color: var(--text-primary);
  font-family: inherit;
  font-size: 13.5px;
  font-weight: 700;
  cursor: pointer;
}

.skeleton {
  position: relative;
  overflow: hidden;
}
.skeleton::after {
  content: '';
  position: absolute;
  inset: 0;
  background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.08), transparent);
  transform: translateX(-100%);
  animation: shimmer 1.4s infinite;
}
@keyframes shimmer {
  100% { transform: translateX(100%); }
}
.hero-skeleton { min-height: 270px; }
.stat-skeleton { min-height: 128px; }
.card-skeleton { min-height: 205px; }
.chart-skeleton { height: 190px; border-radius: 16px; background: var(--chip-bg); }

/* ==========================================================================
   Footer
   ========================================================================== */
.app-footer {
  margin-top: 34px;
  padding-top: 18px;
  border-top: 1px solid var(--glass-border);
  display: flex;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 10px;
  font-size: 12px;
  color: var(--text-muted);
}

/* ==========================================================================
   District Deep-Dive Modal
   ========================================================================== */
.modal-backdrop {
  --font-sans: 'Plus Jakarta Sans', 'Noto Sans Thai', system-ui, sans-serif;
  --modal-bg: #0c1425;
  --modal-border: rgba(255, 255, 255, 0.14);
  --chip-bg: rgba(255, 255, 255, 0.06);
  --text-primary: #f8fafc;
  --text-secondary: #94a3b8;
  --accent: #38bdf8;

  position: fixed;
  inset: 0;
  z-index: 9999;
  background: rgba(3, 7, 18, 0.72);
  backdrop-filter: blur(10px);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 20px;
  font-family: var(--font-sans);
  color: var(--text-primary);
  font-variant-numeric: tabular-nums;
}
.modal-backdrop.theme-light {
  --modal-bg: #ffffff;
  --modal-border: rgba(15, 23, 42, 0.12);
  --chip-bg: rgba(15, 23, 42, 0.05);
  --text-primary: #0f172a;
  --text-secondary: #475569;
  --accent: #0284c7;
}
.modal-sheet {
  width: 100%;
  max-width: 760px;
  max-height: 90vh;
  overflow-y: auto;
  background: var(--modal-bg);
  border: 1px solid var(--modal-border);
  border-radius: 26px;
  padding: 26px;
  box-shadow: 0 32px 70px rgba(0, 0, 0, 0.55);
  animation: modalIn 0.24s cubic-bezier(0.2, 0.8, 0.2, 1);
}
@keyframes modalIn {
  from { opacity: 0; transform: translateY(14px) scale(0.98); }
  to { opacity: 1; transform: translateY(0) scale(1); }
}

.modal-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 12px;
}
.modal-badges {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
  margin-bottom: 8px;
}
.modal-badges span {
  font-size: 11.5px;
  font-weight: 600;
  padding: 3px 9px;
  border-radius: 999px;
  background: var(--chip-bg);
  color: var(--text-secondary);
}
.modal-badges .modal-prov-tag {
  color: var(--accent);
}
.modal-header h2 {
  margin: 0;
  font-size: 26px;
  font-weight: 800;
}
.modal-header p {
  margin: 4px 0 0;
  font-size: 13.5px;
  color: var(--text-secondary);
}
.modal-close {
  width: 36px;
  height: 36px;
  border-radius: 50%;
  border: 1px solid var(--modal-border);
  background: var(--chip-bg);
  color: var(--text-primary);
  cursor: pointer;
  font-size: 15px;
  flex-shrink: 0;
}

.modal-hero-strip {
  margin-top: 18px;
  padding: 16px 18px;
  border-radius: 18px;
  background: var(--chip-bg);
  border: 1px solid var(--modal-border);
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 16px;
  flex-wrap: wrap;
}
.modal-hero-left {
  display: flex;
  align-items: center;
  gap: 14px;
}
.modal-big-temp {
  font-size: 42px;
  font-weight: 800;
  line-height: 1;
}
.modal-cond-text {
  font-size: 14px;
  color: var(--text-secondary);
  margin-top: 4px;
}
.modal-hero-right {
  display: flex;
  gap: 18px;
  flex-wrap: wrap;
}
.modal-hero-right > div {
  display: flex;
  flex-direction: column;
  gap: 2px;
}
.modal-hero-right span {
  font-size: 11.5px;
  color: var(--text-secondary);
}
.modal-hero-right strong {
  font-size: 14.5px;
}

.modal-section {
  margin-top: 22px;
}
.modal-section h3 {
  margin: 0 0 12px;
  font-size: 14.5px;
  font-weight: 700;
}
.section-title-row {
  display: flex;
  justify-content: space-between;
  align-items: baseline;
  gap: 8px;
  flex-wrap: wrap;
  margin-bottom: 10px;
}
.section-title-row h3 {
  margin: 0;
}
.section-hint {
  font-size: 11.5px;
  color: var(--text-secondary);
}
.hover-readout {
  font-size: 12.5px;
  color: var(--accent);
}

.chart-wrap {
  padding: 12px;
  border-radius: 16px;
  background: var(--chip-bg);
  border: 1px solid var(--modal-border);
}
.hourly-svg {
  width: 100%;
  height: auto;
  display: block;
}
.grid-line {
  stroke: currentColor;
  stroke-opacity: 0.12;
  stroke-dasharray: 3 3;
}
.axis-label {
  fill: var(--text-secondary);
  font-size: 11px;
  font-weight: 600;
}
.hourly-err {
  font-size: 13px;
  color: #f87171;
}

/* 5-day forecast */
.forecast-list {
  border-radius: 16px;
  background: var(--chip-bg);
  border: 1px solid var(--modal-border);
  overflow: hidden;
}
.forecast-row {
  display: grid;
  grid-template-columns: 105px 86px 1fr 120px;
  align-items: center;
  gap: 10px;
  padding: 10px 14px;
  border-bottom: 1px solid var(--modal-border);
  font-size: 13px;
}
.forecast-row:last-child { border-bottom: none; }
.f-day { font-weight: 700; }
.f-cond { display: flex; align-items: center; gap: 6px; }
.f-rain { font-size: 11px; color: #60a5fa; font-weight: 700; }
.f-desc { color: var(--text-secondary); }
.f-temps { display: flex; align-items: center; gap: 8px; justify-content: flex-end; }
.f-min { color: var(--text-secondary); }
.f-max { font-weight: 700; }
.f-bar {
  width: 44px;
  height: 4px;
  border-radius: 999px;
  background: linear-gradient(90deg, #38bdf8, #fbbf24);
}

.modal-telemetry {
  margin-top: 20px;
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(160px, 1fr));
  gap: 10px;
}
.tel-box {
  padding: 12px 14px;
  border-radius: 14px;
  background: var(--chip-bg);
  border: 1px solid var(--modal-border);
  display: flex;
  flex-direction: column;
  gap: 4px;
}
.tel-box span {
  font-size: 11.5px;
  color: var(--text-secondary);
}
.tel-box strong {
  font-size: 14px;
}

/* ==========================================================================
   Animated SVG Weather Icon CSS (:deep เพื่อจับ SVG ที่สร้างจาก h())
   ========================================================================== */
.wx-icon-box {
  display: inline-flex;
  align-items: center;
  justify-content: center;
}
.wx-icon-box :deep(.wx-sun-rays) {
  animation: wxSpin 20s linear infinite;
}
.wx-icon-box :deep(.wx-sun-glow) {
  fill: rgba(251, 191, 36, 0.2);
  animation: wxPulse 3s ease-in-out infinite;
}
.wx-icon-box :deep(.wx-moon-glow) {
  fill: rgba(129, 140, 248, 0.16);
}
.wx-icon-box :deep(.wx-cloud-float) {
  animation: wxFloat 4.2s ease-in-out infinite;
}
.wx-icon-box :deep(.wx-cloud-back) {
  animation: wxFloat 5.6s ease-in-out infinite reverse;
}
.wx-icon-box :deep(.wx-fog-line),
.wx-icon-box :deep(.wx-fog-line-delay) {
  stroke: #94a3b8;
  stroke-width: 2.8;
  stroke-linecap: round;
  animation: wxFog 3.2s ease-in-out infinite;
}
.wx-icon-box :deep(.wx-fog-line-delay) {
  animation-delay: -1.4s;
}
.wx-icon-box :deep(.wx-rain-drop),
.wx-icon-box :deep(.wx-rain-drop-delay) {
  stroke: #60a5fa;
  stroke-width: 2.4;
  stroke-linecap: round;
  animation: wxRain 1.1s linear infinite;
}
.wx-icon-box :deep(.wx-rain-drop-delay) {
  animation-delay: -0.55s;
}
.wx-icon-box :deep(.wx-lightning) {
  fill: #facc15;
  animation: wxFlash 2.2s ease-in-out infinite;
}
.wx-icon-box :deep(.wx-twinkle),
.wx-icon-box :deep(.wx-twinkle-delay) {
  animation: wxTwinkle 2.4s ease-in-out infinite;
}
.wx-icon-box :deep(.wx-twinkle-delay) {
  animation-delay: -1.2s;
}

@keyframes wxSpin { to { transform: rotate(360deg); } }
@keyframes wxPulse { 0%, 100% { transform: scale(1); opacity: 0.2; } 50% { transform: scale(1.09); opacity: 0.35; } }
@keyframes wxFloat { 0%, 100% { transform: translateY(0); } 50% { transform: translateY(-2px); } }
@keyframes wxFog { 0%, 100% { transform: translateX(-2px); opacity: 0.6; } 50% { transform: translateX(3px); opacity: 1; } }
@keyframes wxRain {
  0% { transform: translate(0, -3px); opacity: 0; }
  30% { opacity: 1; }
  100% { transform: translate(-2px, 5px); opacity: 0; }
}
@keyframes wxFlash {
  0%, 60%, 100% { opacity: 0.3; }
  66%, 76% { opacity: 1; filter: drop-shadow(0 0 6px #facc15); }
}
@keyframes wxTwinkle {
  0%, 100% { opacity: 0.35; }
  50% { opacity: 1; }
}

/* ==========================================================================
   Responsive Breakpoints
   ========================================================================== */
@media (max-width: 1024px) {
  .hero-grid {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 680px) {
  .topbar-inner,
  .province-nav,
  .container {
    padding-left: 16px;
    padding-right: 16px;
  }
  .live-pill {
    display: none;
  }
  .bento-stats {
    grid-template-columns: 1fr;
  }
  .hero-meta-pills {
    grid-template-columns: repeat(3, 1fr);
    width: 100%;
  }
  .forecast-row {
    grid-template-columns: 82px 72px 1fr 96px;
    font-size: 12px;
    padding: 10px;
  }
  .f-bar {
    width: 24px;
  }
  .modal-sheet {
    padding: 18px;
  }
}
</style>
