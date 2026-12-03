<script setup>
import { ref, computed, watch, onMounted, onBeforeUnmount, defineComponent, h } from 'vue'

// ============================================================================
// 1. ข้อมูลภูมิศาสตร์ประเทศไทยครบ 6 ภูมิภาค 77 จังหวัด
// ============================================================================
const regions = [
  { id: 'north', name: 'ภาคเหนือ', en: 'NORTH', provinces: ['เชียงราย', 'เชียงใหม่', 'น่าน', 'พะเยา', 'แพร่', 'แม่ฮ่องสอน', 'ลำปาง', 'ลำพูน', 'อุตรดิตถ์'] },
  { id: 'northeast', name: 'ภาคอีสาน', en: 'NORTHEAST', provinces: ['กาฬสินธุ์', 'ขอนแก่น', 'ชัยภูมิ', 'นครพนม', 'นครราชสีมา', 'บึงกาฬ', 'บุรีรัมย์', 'มหาสารคาม', 'มุกดาหาร', 'ยโสธร', 'ร้อยเอ็ด', 'เลย', 'ศรีสะเกษ', 'สกลนคร', 'สุรินทร์', 'หนองคาย', 'หนองบัวลำภู', 'อุดรธานี', 'อุบลราชธานี', 'อำนาจเจริญ'] },
  { id: 'central', name: 'ภาคกลาง', en: 'CENTRAL', provinces: ['กรุงเทพมหานคร', 'กำแพงเพชร', 'ชัยนาท', 'นครนายก', 'นครปฐม', 'นครสวรรค์', 'นนทบุรี', 'ปทุมธานี', 'พระนครศรีอยุธยา', 'พิจิตร', 'พิษณุโลก', 'เพชรบูรณ์', 'ลพบุรี', 'สมุทรปราการ', 'สมุทรสงคราม', 'สมุทรสาคร', 'สระบุรี', 'สิงห์บุรี', 'สุโขทัย', 'สุพรรณบุรี', 'อ่างทอง', 'อุทัยธานี'] },
  { id: 'east', name: 'ภาคตะวันออก', en: 'EAST', provinces: ['จันทบุรี', 'ฉะเชิงเทรา', 'ชลบุรี', 'ตราด', 'ปราจีนบุรี', 'ระยอง', 'สระแก้ว'] },
  { id: 'west', name: 'ภาคตะวันตก', en: 'WEST', provinces: ['กาญจนบุรี', 'ตาก', 'ประจวบคีรีขันธ์', 'เพชรบุรี', 'ราชบุรี'] },
  { id: 'south', name: 'ภาคใต้', en: 'SOUTH', provinces: ['กระบี่', 'ชุมพร', 'ตรัง', 'นครศรีธรรมราช', 'นราธิวาส', 'ปัตตานี', 'พังงา', 'พัทลุง', 'ภูเก็ต', 'ยะลา', 'ระนอง', 'สตูล', 'สงขลา', 'สุราษฎร์ธานี'] }
]

const d = (name, lat, lon) => ({ name, lat, lon })

const provinces = {
  // ภาคเหนือ (9 จังหวัด / 112 อำเภอครบเดิม)
  เชียงราย: [d('เมืองเชียงราย',19.92,99.79),d('เวียงชัย',19.87,100.00),d('เชียงของ',20.14,100.34),d('เทิง',19.69,100.20),d('พาน',19.57,99.76),d('ป่าแดด',19.51,99.98),d('แม่จัน',20.18,99.86),d('เชียงแสน',20.26,100.16),d('แม่สาย',20.36,99.92),d('แม่สรวย',19.69,99.48),d('เวียงป่าเป้า',19.29,99.44),d('พญาเม็งราย',19.87,100.16),d('เวียงแก่น',20.00,100.47),d('ขุนตาล',19.86,100.28),d('แม่ฟ้าหลวง',20.23,99.64),d('แม่ลาว',19.77,99.71),d('เวียงเชียงรุ้ง',20.02,100.07),d('ดอยหลวง',20.14,100.12)],
  เชียงใหม่: [d('เมืองเชียงใหม่',18.79,98.97),d('จอมทอง',18.37,98.61),d('แม่แจ่ม',18.67,98.31),d('เชียงดาว',19.51,98.91),d('ดอยสะเก็ด',18.94,99.22),d('แม่แตง',19.18,98.86),d('แม่ริม',18.94,98.88),d('สะเมิง',18.91,98.64),d('ฝาง',19.88,99.17),d('แม่อาย',20.00,99.34),d('พร้าว',19.29,99.22),d('สันป่าตอง',18.61,98.88),d('สันกำแพง',18.74,99.16),d('สันทราย',18.95,99.03),d('หางดง',18.74,98.89),d('ฮอด',18.12,98.48),d('ดอยเต่า',17.90,98.66),d('อมก๋อย',17.69,98.34),d('สารภี',18.69,99.02),d('เวียงแหง',19.59,98.66),d('ไชยปราการ',19.68,99.18),d('แม่วาง',18.67,98.66),d('แม่ออน',18.74,99.30),d('ดอยหล่อ',18.53,98.76),d('กัลยาณิวัฒนา',19.07,98.29)],
  น่าน: [d('เมืองน่าน',18.78,100.78),d('ภูเพียง',18.76,100.84),d('แม่จริม',18.70,101.00),d('บ้านหลวง',18.85,100.45),d('นาน้อย',18.32,100.72),d('นาหมื่น',18.19,100.66),d('เวียงสา',18.57,100.75),d('สันติสุข',18.93,100.94),d('ท่าวังผา',19.12,100.81),d('ปัว',19.18,100.91),d('บ่อเกลือ',19.15,101.16),d('เชียงกลาง',19.29,100.87),d('สองแคว',19.36,100.70),d('ทุ่งช้าง',19.39,100.88),d('เฉลิมพระเกียรติ',19.58,101.08)],
  พะเยา: [d('เมืองพะเยา',19.14,99.87),d('จุน',19.37,100.15),d('เชียงคำ',19.47,100.34),d('เชียงม่วน',18.94,100.28),d('ดอกคำใต้',19.11,100.06),d('ปง',19.19,100.39),d('แม่ใจ',19.38,99.80),d('ภูซาง',19.62,100.37),d('ภูกามยาว',19.32,99.97)],
  แพร่: [d('เมืองแพร่',18.11,100.25),d('ร้องกวาง',18.33,100.38),d('ลอง',18.13,99.89),d('สูงเม่น',18.04,100.13),d('เด่นชัย',17.92,100.02),d('สอง',18.58,100.22),d('วังชิ้น',17.86,99.64),d('หนองม่วงไข่',18.29,100.15)],
  แม่ฮ่องสอน: [d('เมืองแม่ฮ่องสอน',19.28,98.02),d('ขุนยวม',18.83,97.90),d('ปาย',19.32,98.42),d('แม่สะเรียง',18.28,97.78),d('แม่ลาน้อย',18.48,97.99),d('สบเมย',17.91,97.97),d('ปางมะผ้า',19.61,98.21)],
  ลำปาง: [d('เมืองลำปาง',18.41,99.54),d('แม่เมาะ',18.40,99.83),d('เกาะคา',18.14,99.35),d('เสริมงาม',18.09,99.16),d('งาว',18.75,99.93),d('แจ้ห่ม',18.74,99.65),d('วังเหนือ',19.14,99.64),d('เถิน',17.56,99.29),d('แม่พริก',17.50,99.06),d('แม่ทะ',18.11,99.58),d('สบปราบ',17.89,99.34),d('ห้างฉัตร',18.35,99.28),d('เมืองปาน',18.79,99.45)],
  ลำพูน: [d('เมืองลำพูน',18.55,99.07),d('แม่ทา',18.39,99.09),d('บ้านโฮ่ง',18.26,98.83),d('ลี้',17.79,98.89),d('ทุ่งหัวช้าง',17.98,99.06),d('ป่าซาง',18.42,98.89),d('บ้านธิ',18.65,99.16),d('เวียงหนองล่อง',18.42,98.75)],
  อุตรดิตถ์: [d('เมืองอุตรดิตถ์',17.69,100.18),d('ตรอน',17.46,100.12),d('ท่าปลา',17.86,100.47),d('น้ำปาด',17.70,100.73),d('ฟากท่า',18.00,100.89),d('บ้านโคก',18.15,101.07),d('พิชัย',17.30,100.13),d('ลับแล',17.65,100.02),d('ทองแสนขัน',17.50,100.39)],

  // ภาคอีสาน (20 จังหวัด)
  กาฬสินธุ์: [d('เมืองกาฬสินธุ์',16.43,103.51),d('ยางตลาด',16.40,103.37),d('สมเด็จ',16.70,103.75),d('กุฉินารายณ์',16.54,104.05),d('กมลาไสย',16.34,103.58)],
  ขอนแก่น: [d('เมืองขอนแก่น',16.43,102.83),d('ชุมแพ',16.54,102.10),d('บ้านไผ่',16.06,102.73),d('น้ำพอง',16.71,102.86),d('พล',15.81,102.60),d('อุบลรัตน์',16.75,102.63)],
  ชัยภูมิ: [d('เมืองชัยภูมิ',15.81,102.03),d('แก้งคร้อ',16.11,102.26),d('ภูเขียว',16.37,102.13),d('เทพสถิต',15.44,101.43),d('จัตุรัส',15.57,101.85)],
  นครพนม: [d('เมืองนครพนม',17.41,104.78),d('ธาตุพนม',16.94,104.72),d('ศรีสงคราม',17.63,104.24),d('ท่าอุเทน',17.57,104.61),d('นาแก',16.95,104.50)],
  นครราชสีมา: [d('เมืองนครราชสีมา',14.98,102.10),d('ปากช่อง (เขาใหญ่)',14.71,101.41),d('วังน้ำเขียว',14.37,101.88),d('พิมาย',15.22,102.49),d('บัวใหญ่',15.58,102.42),d('สีคิ้ว',14.89,101.72)],
  บึงกาฬ: [d('เมืองบึงกาฬ',18.36,103.65),d('เซกา',17.93,103.95),d('พรเจริญ',18.02,103.72),d('บึงโขงหลง',17.97,104.10)],
  บุรีรัมย์: [d('เมืองบุรีรัมย์',14.99,103.10),d('นางรอง',14.63,102.79),d('ประโคนชัย',14.61,103.12),d('สตึก',15.30,103.29),d('ละหานทราย',14.41,102.86)],
  มหาสารคาม: [d('เมืองมหาสารคาม',16.18,103.30),d('กันทรวิชัย',16.32,103.30),d('โกสุมพิสัย',16.25,103.07),d('พยัคฆภูมิพิสัย',15.51,103.19)],
  มุกดาหาร: [d('เมืองมุกดาหาร',16.54,104.72),d('คำชะอี',16.58,104.42),d('ดอนตาล',16.32,104.92),d('นิคมคำสร้อย',16.36,104.55)],
  ยโสธร: [d('เมืองยโสธร',15.80,104.14),d('เลิงนกทา',16.21,104.55),d('มหาชนะชัย',15.53,104.24),d('คำเขื่อนแก้ว',15.65,104.31)],
  ร้อยเอ็ด: [d('เมืองร้อยเอ็ด',16.05,103.65),d('เสลภูมิ',16.04,103.94),d('สุวรรณภูมิ',15.60,103.80),d('โพนทอง',16.30,103.98),d('เกษตรวิสัย',15.65,103.56)],
  เลย: [d('เมืองเลย',17.49,101.73),d('เชียงคาน',17.89,101.66),d('ภูเรือ',17.45,101.36),d('ภูกระดึง',16.88,101.88),d('ด่านซ้าย',17.28,101.15)],
  ศรีสะเกษ: [d('เมืองศรีสะเกษ',15.11,104.33),d('กันทรลักษ์',14.64,104.65),d('ขุขันธ์',14.71,104.20),d('ราษีไศล',15.34,104.15),d('อุทุมพรพิสัย',15.11,104.14)],
  สกลนคร: [d('เมืองสกลนคร',17.16,104.15),d('สว่างแดนดิน',17.47,103.46),d('พังโคน',17.39,103.72),d('วานรนิวาส',17.63,103.76),d('ภูพาน',16.92,103.91)],
  สุรินทร์: [d('เมืองสุรินทร์',14.88,103.49),d('ปราสาท',14.64,103.40),d('สังขะ',14.63,103.85),d('ศีขรภูมิ',14.94,103.79),d('ท่าตูม',15.32,103.68)],
  หนองคาย: [d('เมืองหนองคาย',17.88,102.74),d('ท่าบ่อ',17.85,102.58),d('โพนพิสัย',18.02,103.08),d('สังคม',18.06,102.27)],
  หนองบัวลำภู: [d('เมืองหนองบัวลำภู',17.20,102.44),d('ศรีบุญเรือง',16.97,102.28),d('สุวรรณคูหา',17.56,102.28),d('นากลาง',17.31,102.19)],
  อุดรธานี: [d('เมืองอุดรธานี',17.41,102.79),d('กุมภวาปี',17.11,103.02),d('บ้านผือ',17.69,102.47),d('บ้านดุง',17.70,103.26),d('หนองหาน',17.36,103.11)],
  อุบลราชธานี: [d('เมืองอุบลราชธานี',15.23,104.86),d('วารินชำราบ',15.19,104.86),d('เดชอุดม',14.90,105.08),d('พิบูลมังสาหาร',15.24,105.23),d('โขงเจียม',15.32,105.49),d('น้ำยืน',14.49,105.00)],
  อำนาจเจริญ: [d('เมืองอำนาจเจริญ',15.86,104.63),d('ชานุมาน',16.19,105.00),d('หัวตะพาน',15.67,104.51),d('พนา',15.69,104.84)],

  // ภาคกลาง (22 จังหวัด รวม กทม.)
  กรุงเทพมหานคร: [d('พระนคร',13.76,100.50),d('ปทุมวัน',13.74,100.53),d('จตุจักร',13.83,100.56),d('ดอนเมือง',13.91,100.60),d('บางนา',13.67,100.61),d('ลาดกระบัง',13.72,100.78),d('บางขุนเทียน',13.66,100.43),d('ธนบุรี',13.72,100.49)],
  กำแพงเพชร: [d('เมืองกำแพงเพชร',16.48,99.52),d('คลองลาน',16.18,99.28),d('ขาณุวรลักษบุรี',16.06,99.86),d('พรานกระต่าย',16.67,99.59)],
  ชัยนาท: [d('เมืองชัยนาท',15.19,100.13),d('มโนรมย์',15.31,100.10),d('หันคา',15.05,100.00),d('สรรคบุรี',15.04,100.17)],
  นครนายก: [d('เมืองนครนายก',14.20,101.21),d('บ้านนา',14.26,101.07),d('ปากพลี',14.16,101.27),d('องครักษ์',14.12,101.00)],
  นครปฐม: [d('เมืองนครปฐม',13.82,100.06),d('กำแพงแสน',14.00,99.98),d('สามพราน',13.73,100.22),d('นครชัยศรี',13.80,100.19)],
  นครสวรรค์: [d('เมืองนครสวรรค์',15.71,100.14),d('ตาคลี',15.26,100.34),d('ลาดยาว',15.75,99.79),d('ชุมแสง',15.89,100.30)],
  นนทบุรี: [d('เมืองนนทบุรี',13.86,100.51),d('ปากเกร็ด',13.91,100.50),d('บางใหญ่',13.84,100.41),d('บางบัวทอง',13.91,100.42)],
  ปทุมธานี: [d('เมืองปทุมธานี',14.02,100.53),d('คลองหลวง',14.06,100.64),d('ธัญบุรี',14.02,100.73),d('ลำลูกกา',13.94,100.75)],
  พระนครศรีอยุธยา: [d('พระนครศรีอยุธยา',14.35,100.57),d('บางปะอิน',14.23,100.58),d('วังน้อย',14.22,100.71),d('เสนา',14.33,100.40)],
  พิจิตร: [d('เมืองพิจิตร',16.44,100.35),d('ตะพานหิน',16.22,100.42),d('บางมูลนาก',16.03,100.38),d('สามง่าม',16.51,100.21)],
  พิษณุโลก: [d('เมืองพิษณุโลก',16.82,100.26),d('นครไทย',17.10,100.84),d('วังทอง',16.82,100.43),d('ชาติตระการ',17.28,100.60)],
  เพชรบูรณ์: [d('เมืองเพชรบูรณ์',16.42,101.15),d('เขาค้อ',16.63,100.99),d('หล่มสัก',16.78,101.24),d('หล่มเก่า (ภูทับเบิก)',16.89,101.23),d('วิเชียรบุรี',15.66,101.11)],
  ลพบุรี: [d('เมืองลพบุรี',14.80,100.63),d('ชัยบาดาล',15.20,101.13),d('พัฒนานิคม',14.85,100.99),d('โคกสำโรง',15.07,100.73)],
  สมุทรปราการ: [d('เมืองสมุทรปราการ',13.60,100.60),d('บางพลี',13.61,100.72),d('พระประแดง',13.66,100.53),d('บางบ่อ',13.58,100.84)],
  สมุทรสงคราม: [d('เมืองสมุทรสงคราม',13.41,100.00),d('อัมพวา',13.43,99.95),d('บางคนที',13.47,99.94)],
  สมุทรสาคร: [d('เมืองสมุทรสาคร',13.55,100.27),d('กระทุ่มแบน',13.65,100.26),d('บ้านแพ้ว',13.59,100.11)],
  สระบุรี: [d('เมืองสระบุรี',14.53,100.91),d('มวกเหล็ก',14.66,101.20),d('แก่งคอย',14.59,101.00),d('พระพุทธบาท',14.73,100.79)],
  สิงห์บุรี: [d('เมืองสิงห์บุรี',14.89,100.40),d('บางระจัน',14.89,100.32),d('อินทร์บุรี',15.01,100.33),d('พรหมบุรี',14.79,100.45)],
  สุโขทัย: [d('เมืองสุโขทัย',17.01,99.82),d('ศรีสัชนาลัย',17.52,99.76),d('สวรรคโลก',17.32,99.83),d('คีรีมาศ',16.83,99.80)],
  สุพรรณบุรี: [d('เมืองสุพรรณบุรี',14.47,100.12),d('อู่ทอง',14.37,99.89),d('ด่านช้าง',14.84,99.70),d('สองพี่น้อง',14.23,100.01)],
  อ่างทอง: [d('เมืองอ่างทอง',14.59,100.46),d('วิเศษชัยชาญ',14.59,100.34),d('โพธิ์ทอง',14.67,100.41),d('ป่าโมก',14.49,100.45)],
  อุทัยธานี: [d('เมืองอุทัยธานี',15.38,100.03),d('บ้านไร่',15.08,99.52),d('ลานสัก',15.45,99.58),d('หนองฉาง',15.39,99.84)],

  // ภาคตะวันออก (7 จังหวัด)
  จันทบุรี: [d('เมืองจันทบุรี',12.61,102.10),d('เขาคิชฌกูฏ',12.81,102.12),d('ท่าใหม่',12.62,102.01),d('โป่งน้ำร้อน',12.91,102.26),d('ขลุง',12.45,102.22)],
  ฉะเชิงเทรา: [d('เมืองฉะเชิงเทรา',13.69,101.07),d('บางปะกง',13.54,100.99),d('พนมสารคาม',13.75,101.36),d('สนามชัยเขต',13.65,101.44)],
  ชลบุรี: [d('เมืองชลบุรี',13.36,100.99),d('บางละมุง (พัทยา)',12.93,100.89),d('ศรีราชา',13.17,100.93),d('สัตหีบ',12.67,100.90),d('พนัสนิคม',13.45,101.18),d('เกาะสีชัง',13.15,100.81)],
  ตราด: [d('เมืองตราด',12.24,102.51),d('เกาะช้าง',12.05,102.33),d('เกาะกูด',11.66,102.54),d('คลองใหญ่',11.77,102.89),d('บ่อไร่',12.57,102.54)],
  ปราจีนบุรี: [d('เมืองปราจีนบุรี',14.06,101.37),d('กบินทร์บุรี',13.99,101.72),d('นาดี',14.13,101.79),d('ศรีมหาโพธิ',13.91,101.52)],
  ระยอง: [d('เมืองระยอง',12.68,101.28),d('แกลง',12.78,101.65),d('บ้านฉาง',12.73,101.05),d('ปลวกแดง',12.97,101.21)],
  สระแก้ว: [d('เมืองสระแก้ว',13.82,102.06),d('อรัญประเทศ',13.69,102.51),d('วังน้ำเย็น',13.50,102.18),d('ตาพระยา',14.00,102.80)],

  // ภาคตะวันตก (5 จังหวัด)
  กาญจนบุรี: [d('เมืองกาญจนบุรี',14.02,99.53),d('สังขละบุรี',15.15,98.45),d('ทองผาภูมิ',14.74,98.64),d('ไทรโยค',14.23,99.13),d('ศรีสวัสดิ์',14.66,99.12)],
  ตาก: [d('เมืองตาก',16.87,99.13),d('แม่สอด',16.71,98.57),d('อุ้มผาง',16.02,98.86),d('ท่าสองยาง',17.23,98.23),d('พบพระ',16.39,98.69)],
  ประจวบคีรีขันธ์: [d('เมืองประจวบคีรีขันธ์',11.81,99.80),d('หัวหิน',12.57,99.96),d('ปราณบุรี',12.39,99.91),d('สามร้อยยอด',12.23,99.88),d('บางสะพาน',11.21,99.51)],
  เพชรบุรี: [d('เมืองเพชรบุรี',13.11,99.95),d('ชะอำ',12.80,99.97),d('แก่งกระจาน',12.88,99.64),d('ท่ายาง',12.96,99.91)],
  ราชบุรี: [d('เมืองราชบุรี',13.54,99.82),d('สวนผึ้ง',13.54,99.34),d('บ้านโป่ง',13.82,99.88),d('ดำเนินสะดวก',13.52,99.95)],

  // ภาคใต้ (14 จังหวัด)
  กระบี่: [d('เมืองกระบี่',8.07,98.91),d('เกาะลันตา',7.58,99.04),d('อ่าวลึก',8.38,98.72),d('คลองท่อม',7.95,99.15)],
  ชุมพร: [d('เมืองชุมพร',10.49,99.18),d('หลังสวน',9.95,99.08),d('ปะทิว',10.71,99.32),d('พะโต๊ะ',9.79,98.78)],
  ตรัง: [d('เมืองตรัง',7.56,99.61),d('กันตัง',7.41,99.52),d('ห้วยยอด',7.79,99.64),d('ปะเหลียน',7.17,99.69)],
  นครศรีธรรมราช: [d('เมืองนครศรีธรรมราช',8.43,99.96),d('ทุ่งสง',8.16,99.68),d('ขนอม',9.20,99.86),d('ลานสกา',8.37,99.80),d('ปากพนัง',8.35,100.20)],
  นราธิวาส: [d('เมืองนราธิวาส',6.43,101.82),d('สุไหงโก-ลก',6.03,101.97),d('ตากใบ',6.26,102.05),d('แว้ง',5.93,101.89)],
  ปัตตานี: [d('เมืองปัตตานี',6.87,101.25),d('โคกโพธิ์',6.72,101.10),d('สายบุรี',6.70,101.62),d('ยะหริ่ง',6.86,101.37)],
  พังงา: [d('เมืองพังงา',8.45,98.53),d('ตะกั่วป่า',8.85,98.35),d('เกาะยาว',8.12,98.59),d('คุระบุรี',9.18,98.41)],
  พัทลุง: [d('เมืองพัทลุง',7.62,100.08),d('ควนขนุน',7.73,100.01),d('ปากพะยูน',7.35,100.32),d('กงหรา',7.40,99.97)],
  ภูเก็ต: [d('เมืองภูเก็ต',7.89,98.40),d('กะทู้ (ป่าตอง)',7.91,98.34),d('ถลาง',8.03,98.33)],
  ยะลา: [d('เมืองยะลา',6.55,101.29),d('เบตง',5.77,101.07),d('บันนังสตา',6.27,101.26),d('ธารโต',6.16,101.18)],
  ระนอง: [d('เมืองระนอง',9.96,98.64),d('กระบุรี',10.43,98.79),d('กะเปอร์',9.58,98.59),d('สุขสำราญ',9.35,98.44)],
  สตูล: [d('เมืองสตูล',6.62,100.07),d('ละงู',6.89,99.80),d('ควนโดน',6.78,100.07),d('ทุ่งหว้า',7.10,99.76)],
  สงขลา: [d('เมืองสงขลา',7.20,100.60),d('หาดใหญ่',7.01,100.47),d('สะเดา',6.64,100.42),d('ระโนด',7.77,100.32),d('จะนะ',6.91,100.74)],
  สุราษฎร์ธานี: [d('เมืองสุราษฎร์ธานี',9.14,99.33),d('เกาะสมุย',9.51,100.01),d('เกาะพะงัน',9.73,100.02),d('พนม (เขาสก)',8.86,98.78),d('ไชยา',9.39,99.20)]
}

const provinceToRegion = {}
regions.forEach(reg => reg.provinces.forEach(p => { provinceToRegion[p] = reg.id }))

const allProvinceNames = regions.flatMap(r => r.provinces)
const allDistrictIndex = allProvinceNames.flatMap(prov =>
  provinces[prov].map(item => ({ ...item, province: prov, regionId: provinceToRegion[prov] }))
)

const landAnchors = allProvinceNames.flatMap(prov => {
  const list = provinces[prov]
  return list.length <= 4 ? list : [list[0], list[Math.floor(list.length / 2)], list[list.length - 1]]
})

// ============================================================================
// 2. Storage & Reactive State
// ============================================================================
function readStorage(key, fallback) {
  try {
    const raw = localStorage.getItem(key)
    return raw ? JSON.parse(raw) : fallback
  } catch { return fallback }
}
function writeStorage(key, value) {
  try { localStorage.setItem(key, JSON.stringify(value)) } catch {}
}

const savedProvince = readStorage('wg_province', 'น่าน')
const initialProvince = provinces[savedProvince] ? savedProvince : 'น่าน'
const selectedRegionId = ref(provinceToRegion[initialProvince] || 'north')
const selectedProvince = ref(initialProvince)
const selectedDistrictName = ref(provinces[initialProvince][0].name)

const unit = ref(readStorage('wg_unit', 'C'))
const isDark = ref(readStorage('wg_dark', true))
const viewMode = ref(readStorage('wg_view', 'grid'))
const pinnedDistricts = ref(readStorage('wg_pins', []))

// Preloader 2D Animation State
const showPreloader = ref(true)
const preloaderExiting = ref(false)
const preloaderProgress = ref(0)
const preloaderStatus = ref('CALIBRATING THAILAND METEOROLOGICAL GRID')
const preloaderCanvasRef = ref(null)
const initialBootDataReady = ref(false)
let preloaderRaf = 0
let preloaderStartTs = 0

// Weather & Search State
const allCapitalsWeather = ref({})
const districtsWeather = ref([])
const hourlyForecast = ref([])
const selectedHourIdx = ref(0)
const customDistrictInjections = ref({})

const loadingProvince = ref(true)
const loadingHourly = ref(false)
const locatingGps = ref(false)
const provinceError = ref('')
const locationNotice = ref('')
const lastUpdated = ref('')

const searchQuery = ref('')
const showSearchDropdown = ref(false)
const searchWrapperRef = ref(null)
const searchInputRef = ref(null)
const onlineSearchResults = ref([])
const searchingOnline = ref(false)
let geocodeTimer = 0
let geocodeAbort = null

const filterMode = ref('all')
const sortMode = ref('default')

// 3D Stage State
const sceneStageRef = ref(null)
const webglCanvasRef = ref(null)
const hudCanvasRef = ref(null)
const mapScope3D = ref('region')
const sceneMode3D = ref('temp')
const autoOrbit3D = ref(true)
const hovered3D = ref(null)
const isDragging3D = ref(false)
const webglReady = ref(true)

const animatedTempC = ref(null)
let tempAnimRaf = 0
const tiltMap = ref({})
let canTilt = false

const CACHE_TTL = 5 * 60 * 1000
const provinceCache = new Map()
const hourlyCache = new Map()
let latestProvinceReqId = 0
let latestHourlyReqId = 0

function drawRoundRect(ctx, x, y, w, h, r) {
  ctx.beginPath()
  if (typeof ctx.roundRect === 'function') ctx.roundRect(x, y, w, h, r)
  else ctx.rect(x, y, w, h)
}

// ============================================================================
// 3. 2D ANIMATION PRELOADER ENGINE (Vortex -> 77-Province Morph + Radar + Shockwaves)
// ============================================================================
const REGION_MILESTONES = [
  { threshold: 16, code: '01', th: 'เหนือ', lat: 18.85, lon: 99.45 },
  { threshold: 32, code: '02', th: 'อีสาน', lat: 16.45, lon: 103.50 },
  { threshold: 48, code: '03', th: 'กลาง', lat: 14.35, lon: 100.55 },
  { threshold: 64, code: '04', th: 'ตะวันออก', lat: 13.15, lon: 101.65 },
  { threshold: 80, code: '05', th: 'ตะวันตก', lat: 14.15, lon: 99.10 },
  { threshold: 94, code: '06', th: 'ใต้', lat: 8.35, lon: 99.55 }
]

let preParticles = []
let preShocks = []
let preBolts = []
let triggeredMilestones = new Set()
let preloaderExitTs = 0
let preLayout = null

function mapThailand2D(lat, lon, cx, cy, scale) {
  return { x: cx + (lon - 101.1) * scale * 0.94, y: cy - (lat - 13.15) * scale }
}

function buildPreloaderEntities(cssW, cssH) {
  const cx = cssW * 0.5
  const cy = cssH * 0.48
  const scale = Math.min(cssW * 0.048, cssH * 0.043, 30)

  const targets = allProvinceNames.map(prov => {
    const c = provinces[prov][0]
    return { ...mapThailand2D(c.lat, c.lon, cx, cy, scale), prov }
  })

  const links = []
  for (let i = 0; i < targets.length; i++) {
    for (let j = i + 1; j < targets.length; j++) {
      if (Math.hypot(targets[i].x - targets[j].x, targets[i].y - targets[j].y) < scale * 2.15) {
        links.push([i, j])
      }
    }
  }

  preParticles = []
  for (let i = 0; i < 260; i++) {
    const isAnchor = i < targets.length
    const angle = Math.random() * Math.PI * 2
    const radius = Math.max(cssW, cssH) * (0.42 + Math.random() * 0.45)
    const sx = cx + Math.cos(angle) * radius
    const sy = cy + Math.sin(angle) * radius
    preParticles.push({
      isAnchor,
      tx: isAnchor ? targets[i].x : cx + (Math.random() - 0.5) * cssW * 0.85,
      ty: isAnchor ? targets[i].y : cy + (Math.random() - 0.5) * cssH * 0.85,
      x: sx, y: sy, prevX: sx, prevY: sy,
      vx: -Math.sin(angle) * (2.5 + Math.random() * 4),
      vy: Math.cos(angle) * (2.5 + Math.random() * 4),
      size: isAnchor ? 2.4 : 0.9 + Math.random() * 1.4,
      hue: i % 5 === 0 ? '#fbbf24' : i % 3 === 0 ? '#38bdf8' : '#7dd3fc',
      phase: Math.random() * Math.PI * 2
    })
  }
  return { targets, links, cx, cy, scale }
}

function finishPreloader() {
  if (preloaderExiting.value || !showPreloader.value) return
  preloaderExiting.value = true
  preloaderExitTs = performance.now()
  preloaderProgress.value = 100
  preloaderStatus.value = 'ALL 77 PROVINCES ONLINE · ENTERING OBSERVATORY'
  setTimeout(() => {
    showPreloader.value = false
    preloaderExiting.value = false
    cancelAnimationFrame(preloaderRaf)
  }, 680)
}

function replayPreloader() {
  cancelAnimationFrame(preloaderRaf)
  showPreloader.value = true
  preloaderExiting.value = false
  preloaderProgress.value = 0
  preloaderStatus.value = 'CALIBRATING THAILAND METEOROLOGICAL GRID'
  preloaderStartTs = 0
  preloaderExitTs = 0
  preLayout = null
  preShocks = []
  preBolts = []
  triggeredMilestones = new Set()
  preloaderRaf = requestAnimationFrame(renderPreloaderLoop)
}

function renderPreloaderLoop(ts) {
  if (!showPreloader.value) return
  preloaderRaf = requestAnimationFrame(renderPreloaderLoop)

  const canvas = preloaderCanvasRef.value
  if (!canvas) return
  if (!preloaderStartTs) preloaderStartTs = ts
  const elapsed = (ts - preloaderStartTs) * 0.001

  const rect = canvas.getBoundingClientRect()
  const dpr = Math.min(window.devicePixelRatio || 1, 2)
  const cssW = Math.max(1, rect.width)
  const cssH = Math.max(1, rect.height)
  const targetW = Math.floor(cssW * dpr)
  const targetH = Math.floor(cssH * dpr)
  if (canvas.width !== targetW || canvas.height !== targetH || !preLayout) {
    canvas.width = targetW
    canvas.height = targetH
    preLayout = buildPreloaderEntities(cssW, cssH)
  }

  if (!preloaderExiting.value) {
    const rawPct = Math.min((elapsed / 2.35) * 100, 100)
    preloaderProgress.value = rawPct >= 96 && !initialBootDataReady.value && elapsed < 4.2
      ? 96 + Math.sin(elapsed * 6) * 0.5
      : Math.round(rawPct)

    if (preloaderProgress.value < 26) preloaderStatus.value = 'CALIBRATING SATELLITE COORDINATES · 77 PROVINCES'
    else if (preloaderProgress.value < 58) preloaderStatus.value = 'LOCKING REGIONAL TELEMETRY · 6 ZONES'
    else if (preloaderProgress.value < 88) preloaderStatus.value = 'SYNCHRONIZING OPEN-METEO ATMOSPHERIC GRID'
    else preloaderStatus.value = 'TERRAIN & AIR QUALITY MATRIX READY'

    for (const m of REGION_MILESTONES) {
      if (preloaderProgress.value >= m.threshold && !triggeredMilestones.has(m.code)) {
        triggeredMilestones.add(m.code)
        const pos = mapThailand2D(m.lat, m.lon, preLayout.cx, preLayout.cy, preLayout.scale)
        preShocks.push({ x: pos.x, y: pos.y, r: 4, alpha: 1, label: `${m.code} ${m.th}` })
        preBolts.push({ x1: preLayout.cx, y1: preLayout.cy, x2: pos.x, y2: pos.y, alpha: 1, seed: Math.random() * 100 })
      }
    }
    if (rawPct >= 100 && (initialBootDataReady.value || elapsed >= 4.2)) finishPreloader()
  }

  const ctx = canvas.getContext('2d')
  if (!ctx) return
  const { links, cx, cy, scale } = preLayout
  const progNorm = Math.min(Math.max(preloaderProgress.value / 100, 0), 1)
  const exitNorm = preloaderExiting.value ? Math.min((ts - preloaderExitTs) / 600, 1) : 0

  ctx.save()
  ctx.setTransform(dpr, 0, 0, dpr, 0, 0)
  ctx.fillStyle = 'rgba(3, 7, 18, 0.35)'
  ctx.fillRect(0, 0, cssW, cssH)

  // Grid
  ctx.strokeStyle = 'rgba(56, 189, 248, 0.05)'
  ctx.lineWidth = 1
  for (let gx = cx % 44; gx < cssW; gx += 44) {
    ctx.beginPath(); ctx.moveTo(gx, 0); ctx.lineTo(gx, cssH); ctx.stroke()
  }
  for (let gy = cy % 44; gy < cssH; gy += 44) {
    ctx.beginPath(); ctx.moveTo(0, gy); ctx.lineTo(cssW, gy); ctx.stroke()
  }

  // Concentric Azimuth Rings
  const ringMaxR = Math.min(cssW, cssH) * 0.42
  ;[0.56, 0.78, 0.98].forEach((mult, idx) => {
    const r = ringMaxR * mult
    ctx.save()
    ctx.translate(cx, cy)
    ctx.rotate(elapsed * (0.28 + idx * 0.14) * (idx % 2 === 0 ? 1 : -1))
    ctx.strokeStyle = idx === 1 ? 'rgba(56, 189, 248, 0.24)' : 'rgba(148, 163, 184, 0.14)'
    ctx.lineWidth = idx === 1 ? 1.5 : 1
    ctx.setLineDash(idx === 0 ? [12, 8] : idx === 2 ? [4, 10] : [])
    ctx.beginPath()
    ctx.arc(0, 0, r * (1 + exitNorm * 0.6), 0, Math.PI * 2 * Math.min(progNorm * 1.6 + 0.15, 1))
    ctx.stroke()
    ctx.setLineDash([])
    if (idx === 1) {
      for (let t = 0; t < 36; t++) {
        const a = (t / 36) * Math.PI * 2
        const inner = r - (t % 3 === 0 ? 9 : 4)
        ctx.strokeStyle = t % 9 === 0 ? 'rgba(251, 191, 36, 0.55)' : 'rgba(56, 189, 248, 0.25)'
        ctx.beginPath(); ctx.moveTo(Math.cos(a) * inner, Math.sin(a) * inner); ctx.lineTo(Math.cos(a) * r, Math.sin(a) * r); ctx.stroke()
      }
    }
    ctx.restore()
  })

  // Radar Conical Sweep
  ctx.save()
  ctx.translate(cx, cy)
  ctx.rotate(elapsed * 2.5)
  const wedgeGrad = ctx.createRadialGradient(0, 0, 10, 0, 0, ringMaxR)
  wedgeGrad.addColorStop(0, 'rgba(56, 189, 248, 0.22)')
  wedgeGrad.addColorStop(1, 'rgba(56, 189, 248, 0.0)')
  ctx.fillStyle = wedgeGrad
  ctx.beginPath(); ctx.moveTo(0, 0); ctx.arc(0, 0, ringMaxR, -0.45, 0); ctx.closePath(); ctx.fill()
  ctx.strokeStyle = 'rgba(56, 189, 248, 0.55)'; ctx.lineWidth = 1.4
  ctx.beginPath(); ctx.moveTo(0, 0); ctx.lineTo(ringMaxR, 0); ctx.stroke()
  ctx.restore()

  // Thailand 77-Province Neural Mesh
  if (progNorm > 0.22) {
    const meshAlpha = Math.min((progNorm - 0.22) / 0.45, 1) * (1 - exitNorm)
    ctx.strokeStyle = `rgba(56, 189, 248, ${0.28 * meshAlpha})`
    ctx.lineWidth = 1
    const maxLink = Math.floor(links.length * Math.min((progNorm - 0.2) * 1.4, 1))
    ctx.beginPath()
    for (let i = 0; i < maxLink; i++) {
      const pa = preParticles[links[i][0]]
      const pb = preParticles[links[i][1]]
      ctx.moveTo(pa.x, pa.y); ctx.lineTo(pb.x, pb.y)
    }
    ctx.stroke()
  }

  // Particles
  const lockStrength = Math.pow(Math.min(Math.max((progNorm - 0.08) / 0.58, 0), 1), 1.6)
  for (let i = 0; i < preParticles.length; i++) {
    const p = preParticles[i]
    p.prevX = p.x; p.prevY = p.y
    if (preloaderExiting.value) {
      const dx = p.x - cx, dy = p.y - cy, dist = Math.hypot(dx, dy) || 1
      p.x += (dx / dist) * (14 + exitNorm * 36)
      p.y += (dy / dist) * (14 + exitNorm * 36)
    } else if (p.isAnchor) {
      const dx = p.tx - p.x, dy = p.ty - p.y, swirl = (1 - lockStrength) * 0.22
      p.vx = p.vx * (0.88 - lockStrength * 0.12) + dx * (0.04 + lockStrength * 0.14) - dy * swirl * 0.12
      p.vy = p.vy * (0.88 - lockStrength * 0.12) + dy * (0.04 + lockStrength * 0.14) + dx * swirl * 0.12
      p.x += p.vx; p.y += p.vy
    } else {
      const dx = p.x - cx, dy = p.y - cy, dist = Math.hypot(dx, dy) || 1
      p.x += (-dy / dist) * 2.2 + Math.sin(elapsed * 2 + p.phase) * 0.9
      p.y += (dx / dist) * 2.2 + Math.cos(elapsed * 1.7 + p.phase) * 0.9
      if (dist > ringMaxR * 1.45) {
        p.x = cx + (Math.random() - 0.5) * ringMaxR
        p.y = cy + (Math.random() - 0.5) * ringMaxR
        p.prevX = p.x; p.prevY = p.y
      }
    }

    ctx.strokeStyle = p.hue
    ctx.globalAlpha = preloaderExiting.value ? 1 - exitNorm : p.isAnchor ? 0.92 : 0.45
    ctx.lineWidth = p.isAnchor ? 1.8 : 1.1
    ctx.beginPath(); ctx.moveTo(p.prevX, p.prevY); ctx.lineTo(p.x, p.y); ctx.stroke()
    if (p.isAnchor && lockStrength > 0.45 && !preloaderExiting.value) {
      ctx.fillStyle = p.hue
      ctx.beginPath(); ctx.arc(p.x, p.y, p.size, 0, Math.PI * 2); ctx.fill()
    }
  }
  ctx.globalAlpha = 1

  // Laser Scanline
  if (progNorm > 0.1 && progNorm < 0.98) {
    const topY = cy - scale * 8.2, botY = cy + scale * 8.2
    const scanY = topY + (botY - topY) * ((progNorm - 0.1) / 0.88)
    const sg = ctx.createLinearGradient(cx - 180, scanY, cx + 180, scanY)
    sg.addColorStop(0, 'rgba(56, 189, 248, 0)'); sg.addColorStop(0.5, 'rgba(56, 189, 248, 0.88)'); sg.addColorStop(1, 'rgba(56, 189, 248, 0)')
    ctx.strokeStyle = sg; ctx.lineWidth = 2
    ctx.beginPath(); ctx.moveTo(cx - 180, scanY); ctx.lineTo(cx + 180, scanY); ctx.stroke()
  }

  // Shockwaves & Lightning Arcs
  for (let i = preShocks.length - 1; i >= 0; i--) {
    const s = preShocks[i]
    s.r += 2.2; s.alpha *= 0.94
    if (s.alpha < 0.03) { preShocks.splice(i, 1); continue }
    ctx.strokeStyle = `rgba(251, 191, 36, ${s.alpha})`; ctx.lineWidth = 1.6
    ctx.beginPath(); ctx.arc(s.x, s.y, s.r, 0, Math.PI * 2); ctx.stroke()
    if (s.alpha > 0.25) {
      ctx.font = '700 10px "Space Grotesk", sans-serif'
      ctx.fillStyle = `rgba(254, 240, 138, ${s.alpha})`
      ctx.fillText(s.label, s.x + s.r * 0.5 + 6, s.y - 4)
    }
  }
  for (let i = preBolts.length - 1; i >= 0; i--) {
    const b = preBolts[i]
    b.alpha *= 0.86
    if (b.alpha < 0.04) { preBolts.splice(i, 1); continue }
    ctx.strokeStyle = `rgba(125, 211, 252, ${b.alpha})`; ctx.lineWidth = 1.8
    ctx.beginPath(); ctx.moveTo(b.x1, b.y1)
    for (let k = 1; k < 5; k++) {
      const t = k / 5
      ctx.lineTo(b.x1 + (b.x2 - b.x1) * t + Math.sin(b.seed + k * 7.3) * 18, b.y1 + (b.y2 - b.y1) * t + Math.cos(b.seed + k * 5.1) * 18)
    }
    ctx.lineTo(b.x2, b.y2); ctx.stroke()
  }
  ctx.restore()
}

// ============================================================================
// 4. SVG Weather Icon Component
// ============================================================================
function getIconKind(code, isDay = 1) {
  if (code === 0) return isDay ? 'clear-day' : 'clear-night'
  if (code === 1 || code === 2) return isDay ? 'partly-day' : 'partly-night'
  if (code === 3) return 'cloudy'
  if (code === 45 || code === 48) return 'fog'
  if ((code >= 51 && code <= 57) || code === 61 || code === 80) return 'drizzle'
  if (code === 63 || code === 66 || code === 81) return 'rain'
  if (code === 65 || code === 67 || code === 82) return 'heavy-rain'
  if ((code >= 71 && code <= 77) || code === 85 || code === 86) return 'snow'
  if (code >= 95) return 'thunder'
  return 'cloudy'
}

const WeatherIcon = defineComponent({
  name: 'WeatherIcon',
  props: { code: { type: Number, default: 0 }, isDay: { type: Number, default: 1 }, size: { type: Number, default: 40 } },
  setup(props) {
    return () => {
      const kind = getIconKind(props.code, props.isDay)
      const nodes = []
      const addSun = (cx, cy, r, ri, ro) => {
        nodes.push(h('circle', { cx, cy, r: r + 4, fill: '#fbbf24', opacity: '0.25' }))
        for (let i = 0; i < 8; i++) {
          const a = (i * Math.PI) / 4
          nodes.push(h('line', { x1: cx + Math.cos(a) * ri, y1: cy + Math.sin(a) * ri, x2: cx + Math.cos(a) * ro, y2: cy + Math.sin(a) * ro, stroke: '#f59e0b', 'stroke-width': '3', 'stroke-linecap': 'round' }))
        }
        nodes.push(h('circle', { cx, cy, r, fill: '#fbbf24', stroke: '#f59e0b', 'stroke-width': '1.2' }))
      }
      const addMoon = (cx, cy, s = 1) => {
        nodes.push(h('g', { transform: `translate(${cx},${cy}) scale(${s})` }, [
          h('circle', { cx: 0, cy: 0, r: 15, fill: '#fde047', opacity: '0.16' }),
          h('path', { d: 'M4 -11 A11 11 0 1 0 12 6 A8.8 8.8 0 1 1 4 -11 Z', fill: '#fde047', stroke: '#eab308', 'stroke-width': '1', 'stroke-linejoin': 'round' }),
          h('path', { d: 'M12 -10 L13 -7 L16 -6 L13 -5 L12 -2 L11 -5 L8 -6 L11 -7 Z', fill: '#fef08a' }),
          h('circle', { cx: -11, cy: -8, r: 1.5, fill: '#fef9c3' })
        ]))
      }
      const addCloud = (tx, ty, s, fill, stroke) => {
        nodes.push(h('path', { transform: `translate(${tx},${ty}) scale(${s})`, d: 'M16 44 H47 A9 9 0 0 0 48.5 26.2 A12 12 0 0 0 25.5 22.5 A9.5 9.5 0 0 0 16 44 Z', fill, stroke, 'stroke-width': '1.5', 'stroke-linejoin': 'round' }))
      }

      if (kind === 'clear-day') addSun(32, 32, 11.5, 16, 22)
      else if (kind === 'clear-night') addMoon(32, 32, 1.15)
      else if (kind === 'partly-day') { addSun(22, 23, 8.5, 12, 16); addCloud(2, 4, 0.96, '#f8fafc', '#cbd5e1') }
      else if (kind === 'partly-night') { addMoon(21, 22, 0.85); addCloud(2, 4, 0.96, '#e2e8f0', '#94a3b8') }
      else if (kind === 'cloudy') { addCloud(8, -4, 0.82, '#cbd5e1', '#94a3b8'); addCloud(-2, 4, 0.96, '#f1f5f9', '#cbd5e1') }
      else if (kind === 'fog') {
        addCloud(0, -3, 0.92, '#e2e8f0', '#cbd5e1')
        ;[44, 50, 56].forEach((y, i) => nodes.push(h('line', { x1: 14 + i * 3, y1: y, x2: 50 - i * 2, y2: y, stroke: '#94a3b8', 'stroke-width': '3', 'stroke-linecap': 'round' })))
      } else if (kind === 'drizzle' || kind === 'rain' || kind === 'heavy-rain') {
        const dark = kind === 'heavy-rain'
        addCloud(0, -4, 0.95, dark ? '#94a3b8' : '#e2e8f0', dark ? '#64748b' : '#cbd5e1')
        const drops = kind === 'drizzle' ? [[24,44,22,50],[38,44,36,50]] : kind === 'rain' ? [[20,44,17,52],[31,45,28,53],[42,44,39,52]] : [[18,43,14,54],[27,45,23,56],[36,43,32,54],[45,45,41,56]]
        drops.forEach(([x1, y1, x2, y2]) => nodes.push(h('line', { x1, y1, x2, y2, stroke: dark ? '#0ea5e9' : '#38bdf8', 'stroke-width': '3.2', 'stroke-linecap': 'round' })))
      } else if (kind === 'thunder') {
        addCloud(0, -5, 0.95, '#94a3b8', '#64748b')
        nodes.push(h('polygon', { points: '34,37 25,49 31,49 28,59 40,45 33,45', fill: '#fbbf24', stroke: '#f59e0b', 'stroke-width': '1', 'stroke-linejoin': 'round' }))
        nodes.push(h('line', { x1: 19, y1: 44, x2: 16, y2: 52, stroke: '#38bdf8', 'stroke-width': '2.8', 'stroke-linecap': 'round' }), h('line', { x1: 45, y1: 44, x2: 42, y2: 52, stroke: '#38bdf8', 'stroke-width': '2.8', 'stroke-linecap': 'round' }))
      } else if (kind === 'snow') {
        addCloud(0, -4, 0.95, '#e2e8f0', '#cbd5e1')
        ;[[21,49],[32,52],[43,49]].forEach(([cx, cy]) => nodes.push(h('circle', { cx, cy, r: '2.5', fill: '#7dd3fc' })))
      }

      return h('svg', { width: props.size, height: props.size, viewBox: '0 0 64 64', fill: 'none', 'aria-hidden': 'true', style: { flexShrink: 0, display: 'inline-block' } }, nodes)
    }
  }
})

// ============================================================================
// 5. Meteorological Formatters
// ============================================================================
function weatherText(c) {
  if (c === 0) return 'ท้องฟ้าแจ่มใส'
  if (c === 1) return 'แจ่มใสเป็นส่วนใหญ่'
  if (c === 2) return 'มีเมฆบางส่วน'
  if (c === 3) return 'เมฆมาก'
  if (c === 45 || c === 48) return 'มีหมอก'
  if (c >= 51 && c <= 55) return 'ฝนปรอยๆ'
  if (c === 56 || c === 57) return 'ฝนปรอยเย็นจัด'
  if (c === 61 || c === 80) return 'ฝนตกเล็กน้อย'
  if (c === 63 || c === 81) return 'ฝนตกปานกลาง'
  if (c === 65 || c === 82) return 'ฝนตกหนัก'
  if (c === 66 || c === 67) return 'ฝนตกเย็นจัด'
  if ((c >= 71 && c <= 77) || c === 85 || c === 86) return 'ลูกเห็บ / น้ำค้างแข็ง'
  if (c === 95) return 'พายุฝนฟ้าคะนอง'
  if (c >= 96) return 'พายุฝนฟ้าคะนองและลูกเห็บ'
  return 'มีเมฆเป็นบางส่วน'
}

function ambientGlowClass(c, isDay) {
  if (!isDay && c <= 2) return 'amb-night'
  if (c >= 95) return 'amb-thunder'
  if ((c >= 51 && c <= 67) || (c >= 80 && c <= 82)) return 'amb-rain'
  if (c === 3 || c === 45 || c === 48) return 'amb-cloudy'
  if (!isDay) return 'amb-night'
  return c === 0 ? 'amb-clear' : 'amb-partly'
}

function formatTempNum(c, dec = 0) {
  if (c === null || c === undefined || Number.isNaN(c)) return '—'
  const val = unit.value === 'F' ? (c * 9) / 5 + 32 : c
  return dec > 0 ? val.toFixed(dec) : String(Math.round(val))
}

function formatTemp(c, dec = 0) {
  const num = formatTempNum(c, dec)
  return num === '—' ? '—' : `${num}°${unit.value}`
}

function windDirectionText(deg) {
  if (deg == null) return '—'
  const dirs = ['เหนือ', 'ตะวันออกเฉียงเหนือ', 'ตะวันออก', 'ตะวันออกเฉียงใต้', 'ใต้', 'ตะวันตกเฉียงใต้', 'ตะวันตก', 'ตะวันตกเฉียงเหนือ']
  return dirs[Math.round(((deg % 360) / 45)) % 8]
}

function aqiInfo(pm) {
  if (pm == null || Number.isNaN(pm)) return { label: 'ไม่มีข้อมูล', color: '#94a3b8' }
  if (pm <= 15) return { label: 'ดีมาก', color: '#38bdf8' }
  if (pm <= 25) return { label: 'ดี', color: '#22c55e' }
  if (pm <= 37.5) return { label: 'ปานกลาง', color: '#eab308' }
  if (pm <= 75) return { label: 'เริ่มมีผลกระทบ', color: '#f97316' }
  return { label: 'มีผลกระทบต่อสุขภาพ', color: '#ef4444' }
}

function uvInfo(uv) {
  if (uv == null) return { label: '—', color: '#94a3b8' }
  if (uv < 3) return { label: 'ต่ำ', color: '#22c55e' }
  if (uv < 6) return { label: 'ปานกลาง', color: '#eab308' }
  if (uv < 8) return { label: 'สูง', color: '#f97316' }
  if (uv < 11) return { label: 'สูงมาก', color: '#ef4444' }
  return { label: 'อันตราย', color: '#a855f7' }
}

function getSmartAdvice(item) {
  if (!item) return ''
  if (item.pm2_5 !== null && item.pm2_5 > 37.5) return 'ค่าฝุ่น PM2.5 เกินมาตรฐาน แนะนำสวมหน้ากาก N95 และลดกิจกรรมกลางแจ้ง'
  if (item.weather_code >= 95) return 'มีพายุฝนฟ้าคะนอง หลีกเลี่ยงที่โล่งแจ้งและระวังลมกระโชกแรง'
  if (item.todayRainProb >= 55 || item.precipitation > 0.2) return 'มีโอกาสฝนตก ควรพกร่มหรือเสื้อกันฝนและระวังถนนลื่น'
  if (item.temperature_2m <= 16) return 'อากาศหนาวเย็น ควรสวมเสื้อกันหนาวโดยเฉพาะช่วงเช้ามืดและกลางคืน'
  if (item.temperature_2m >= 35 || item.apparent_temperature >= 38) return 'อากาศร้อนจัด ดื่มน้ำให้เพียงพอและหลีกเลี่ยงแดดช่วงบ่าย'
  if (item.todayUvMax >= 8 && item.is_day) return 'รังสี UV สูงมาก แนะนำทาครีมกันแดด สวมหมวกหรือแว่นกันแดด'
  return 'สภาพอากาศโดยรวมปลอดโปร่ง เหมาะแก่การเดินทางและกิจกรรมกลางแจ้ง'
}

function formatDayLabel(iso, idx) {
  const [y, m, day] = iso.split('-').map(Number)
  const dt = new Date(Date.UTC(y, m - 1, day))
  const thD = ['อา.', 'จ.', 'อ.', 'พ.', 'พฤ.', 'ศ.', 'ส.']
  const thM = ['ม.ค.', 'ก.พ.', 'มี.ค.', 'เม.ย.', 'พ.ค.', 'มิ.ย.', 'ก.ค.', 'ส.ค.', 'ก.ย.', 'ต.ค.', 'พ.ย.', 'ธ.ค.']
  const shortDate = `${day} ${thM[m - 1]}`
  if (idx === 0) return { primary: 'วันนี้', date: shortDate }
  if (idx === 1) return { primary: 'พรุ่งนี้', date: shortDate }
  return { primary: thD[dt.getUTCDay()], date: shortDate }
}

function formatHour(iso) {
  return iso ? iso.split('T')[1].slice(0, 5) : ''
}

function formatNowTime() {
  return new Date().toLocaleTimeString('th-TH', { hour: '2-digit', minute: '2-digit' })
}

function haversineKm(lat1, lon1, lat2, lon2) {
  const toRad = x => (x * Math.PI) / 180
  const dLat = toRad(lat2 - lat1)
  const dLon = toRad(lon2 - lon1)
  const a = Math.sin(dLat / 2) ** 2 + Math.cos(toRad(lat1)) * Math.cos(toRad(lat2)) * Math.sin(dLon / 2) ** 2
  return 6371 * 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1 - a))
}

// ============================================================================
// 6. Open-Meteo Data Fetching (All 77 Provinces + District Details + Hourly)
// ============================================================================
async function loadAllThailandCapitals() {
  try {
    const half = Math.ceil(allProvinceNames.length / 2)
    const chunks = [allProvinceNames.slice(0, half), allProvinceNames.slice(half)]
    const results = await Promise.all(
      chunks.map(async chunkProvs => {
        const coords = chunkProvs.map(p => provinces[p][0])
        const params = new URLSearchParams({
          latitude: coords.map(x => x.lat).join(','),
          longitude: coords.map(x => x.lon).join(','),
          current: 'temperature_2m,weather_code,is_day',
          timezone: 'Asia/Bangkok'
        })
        const res = await fetch('https://api.open-meteo.com/v1/forecast?' + params)
        if (!res.ok) return []
        const raw = await res.json()
        const list = Array.isArray(raw) ? raw : [raw]
        return chunkProvs.map((prov, idx) => ({ prov, current: list[idx]?.current || null }))
      })
    )
    const nextMap = { ...allCapitalsWeather.value }
    results.flat().forEach(item => { if (item.current) nextMap[item.prov] = item.current })
    allCapitalsWeather.value = nextMap
  } catch {}
}

async function loadDistrictHourly(district, force = false) {
  if (!district) return
  const cacheKey = `${district.lat},${district.lon}`
  const cached = hourlyCache.get(cacheKey)
  if (!force && cached && Date.now() - cached.ts < CACHE_TTL) {
    hourlyForecast.value = cached.points
    selectedHourIdx.value = 0
    return
  }

  const reqId = ++latestHourlyReqId
  loadingHourly.value = true
  try {
    const params = new URLSearchParams({
      latitude: district.lat,
      longitude: district.lon,
      hourly: 'temperature_2m,apparent_temperature,relative_humidity_2m,precipitation_probability,precipitation,weather_code,wind_speed_10m,is_day',
      forecast_days: '2',
      timezone: 'Asia/Bangkok'
    })
    const res = await fetch('https://api.open-meteo.com/v1/forecast?' + params)
    if (!res.ok) throw new Error('HTTP ' + res.status)
    const data = await res.json()
    if (reqId !== latestHourlyReqId) return

    const hData = data.hourly
    const currentPrefix = (district.currentTime || '').slice(0, 13) + ':00'
    let startIdx = hData.time.findIndex(t => t >= currentPrefix)
    if (startIdx < 0) startIdx = 0

    const points = []
    for (let offset = 0; offset <= 24; offset += 3) {
      const idx = startIdx + offset
      if (idx < hData.time.length) {
        points.push({
          time: hData.time[idx],
          label: offset === 0 ? 'ตอนนี้' : formatHour(hData.time[idx]),
          temp: hData.temperature_2m[idx],
          apparent: hData.apparent_temperature[idx],
          humidity: hData.relative_humidity_2m[idx],
          rainProb: hData.precipitation_probability[idx] ?? 0,
          precipitation: hData.precipitation[idx] ?? 0,
          code: hData.weather_code[idx],
          wind: hData.wind_speed_10m[idx],
          isDay: hData.is_day[idx]
        })
      }
    }

    hourlyCache.set(cacheKey, { ts: Date.now(), points })
    hourlyForecast.value = points
    selectedHourIdx.value = 0
  } catch {
    if (reqId === latestHourlyReqId) hourlyForecast.value = []
  } finally {
    if (reqId === latestHourlyReqId) loadingHourly.value = false
  }
}

async function loadProvinceWeather(provinceName, targetDistrictName = null, force = false) {
  const baseDistricts = provinces[provinceName]
  if (!baseDistricts) return
  const extra = customDistrictInjections.value[provinceName]
  const districts = extra && !baseDistricts.some(x => x.name === extra.name) ? [extra, ...baseDistricts] : baseDistricts

  const reqId = ++latestProvinceReqId
  provinceError.value = ''

  const cached = provinceCache.get(provinceName)
  if (!force && !extra && cached && Date.now() - cached.ts < CACHE_TTL) {
    districtsWeather.value = cached.items
    lastUpdated.value = cached.updatedAt
    loadingProvince.value = false
    initialBootDataReady.value = true

    const nextName =
      targetDistrictName && cached.items.some(x => x.name === targetDistrictName)
        ? targetDistrictName
        : cached.items.some(x => x.name === selectedDistrictName.value)
          ? selectedDistrictName.value
          : cached.items[0].name
    selectedDistrictName.value = nextName
    const active = cached.items.find(x => x.name === nextName) || cached.items[0]
    loadDistrictHourly(active, false)
    syncTerrainWithData()
    flyCameraToDistrict(active)
    return
  }

  loadingProvince.value = true
  const latList = districts.map(x => x.lat).join(',')
  const lonList = districts.map(x => x.lon).join(',')

  const weatherParams = new URLSearchParams({
    latitude: latList,
    longitude: lonList,
    current: 'temperature_2m,relative_humidity_2m,apparent_temperature,is_day,precipitation,weather_code,cloud_cover,surface_pressure,wind_speed_10m,wind_direction_10m',
    daily: 'weather_code,temperature_2m_max,temperature_2m_min,precipitation_probability_max,precipitation_sum,uv_index_max,sunrise,sunset',
    forecast_days: '7',
    timezone: 'Asia/Bangkok'
  })

  const aqiParams = new URLSearchParams({
    latitude: latList,
    longitude: lonList,
    current: 'pm2_5,pm10,us_aqi',
    timezone: 'Asia/Bangkok'
  })

  try {
    const [weatherResult, aqiResult] = await Promise.allSettled([
      fetch('https://api.open-meteo.com/v1/forecast?' + weatherParams).then(r => { if (!r.ok) throw new Error('HTTP ' + r.status); return r.json() }),
      fetch('https://air-quality-api.open-meteo.com/v1/air-quality?' + aqiParams).then(r => { if (!r.ok) throw new Error('AQI HTTP ' + r.status); return r.json() })
    ])

    if (reqId !== latestProvinceReqId) return
    if (weatherResult.status !== 'fulfilled') throw weatherResult.reason || new Error('ไม่สามารถเชื่อมต่อข้อมูลอากาศได้')

    const wRaw = weatherResult.value
    const wList = Array.isArray(wRaw) ? wRaw : [wRaw]
    const aRaw = aqiResult.status === 'fulfilled' ? aqiResult.value : []
    const aList = Array.isArray(aRaw) ? aRaw : [aRaw]

    const merged = districts.map((item, i) => {
      const w = wList[i] || {}
      const cur = w.current || {}
      const daily = w.daily || {}
      const aqiCur = aList[i]?.current || {}
      const days = (daily.time || []).map((date, idx) => ({
        date,
        code: daily.weather_code?.[idx] ?? 0,
        max: daily.temperature_2m_max?.[idx] ?? null,
        min: daily.temperature_2m_min?.[idx] ?? null,
        rainProb: daily.precipitation_probability_max?.[idx] ?? 0,
        rainSum: daily.precipitation_sum?.[idx] ?? 0,
        uvMax: daily.uv_index_max?.[idx] ?? 0,
        sunrise: daily.sunrise?.[idx] ? daily.sunrise[idx].split('T')[1] : '—',
        sunset: daily.sunset?.[idx] ? daily.sunset[idx].split('T')[1] : '—'
      }))

      return {
        ...item,
        province: provinceName,
        elevation: w.elevation != null ? Math.round(w.elevation) : null,
        currentTime: cur.time || '',
        temperature_2m: cur.temperature_2m ?? null,
        apparent_temperature: cur.apparent_temperature ?? null,
        relative_humidity_2m: cur.relative_humidity_2m ?? null,
        is_day: cur.is_day ?? 1,
        precipitation: cur.precipitation ?? 0,
        weather_code: cur.weather_code ?? 0,
        cloud_cover: cur.cloud_cover ?? 0,
        surface_pressure: cur.surface_pressure != null ? Math.round(cur.surface_pressure) : null,
        wind_speed_10m: cur.wind_speed_10m ?? 0,
        wind_direction_10m: cur.wind_direction_10m ?? 0,
        todayMax: days[0]?.max ?? null,
        todayMin: days[0]?.min ?? null,
        todayRainProb: days[0]?.rainProb ?? 0,
        todayUvMax: days[0]?.uvMax ?? 0,
        sunrise: days[0]?.sunrise ?? '—',
        sunset: days[0]?.sunset ?? '—',
        daily: days,
        pm2_5: aqiCur.pm2_5 ?? null,
        pm10: aqiCur.pm10 ?? null,
        us_aqi: aqiCur.us_aqi ?? null
      }
    })

    const updatedAt = formatNowTime()
    if (!extra) provinceCache.set(provinceName, { ts: Date.now(), items: merged, updatedAt })
    districtsWeather.value = merged
    lastUpdated.value = updatedAt
    initialBootDataReady.value = true

    const capitalItem = merged.find(x => x.name === provinces[provinceName][0].name) || merged[0]
    if (capitalItem) {
      allCapitalsWeather.value = {
        ...allCapitalsWeather.value,
        [provinceName]: {
          temperature_2m: capitalItem.temperature_2m,
          weather_code: capitalItem.weather_code,
          is_day: capitalItem.is_day
        }
      }
    }

    const nextName = targetDistrictName && merged.some(x => x.name === targetDistrictName) ? targetDistrictName : merged[0].name
    selectedDistrictName.value = nextName
    const active = merged.find(x => x.name === nextName) || merged[0]
    loadDistrictHourly(active, force)

    pillarGrow = 0
    syncTerrainWithData()
    flyCameraToDistrict(active)
  } catch (e) {
    if (reqId === latestProvinceReqId) {
      provinceError.value = 'โหลดข้อมูลไม่สำเร็จ: ' + (e?.message || 'เกิดข้อผิดพลาดในการเชื่อมต่อ')
      initialBootDataReady.value = true
    }
  } finally {
    if (reqId === latestProvinceReqId) loadingProvince.value = false
  }
}

function refreshAll() {
  loadAllThailandCapitals()
  loadProvinceWeather(selectedProvince.value, selectedDistrictName.value, true)
}

// ============================================================================
// 7. Computed Properties
// ============================================================================
const currentRegion = computed(() => regions.find(r => r.id === selectedRegionId.value) || regions[0])
const regionProvinces = computed(() => currentRegion.value.provinces)

function regionAvgTempFor(reg) {
  const temps = reg.provinces.map(p => allCapitalsWeather.value[p]?.temperature_2m).filter(v => v != null)
  return temps.length ? temps.reduce((a, b) => a + b, 0) / temps.length : null
}

const activeDistrict = computed(() => districtsWeather.value.find(x => x.name === selectedDistrictName.value) || districtsWeather.value[0] || null)

watch(
  () => activeDistrict.value?.temperature_2m,
  newVal => {
    if (newVal == null) return
    if (animatedTempC.value === null) { animatedTempC.value = newVal; return }
    const startVal = animatedTempC.value
    const diff = newVal - startVal
    if (Math.abs(diff) < 0.05) { animatedTempC.value = newVal; return }
    cancelAnimationFrame(tempAnimRaf)
    const startTime = performance.now()
    const step = now => {
      const p = Math.min((now - startTime) / 420, 1)
      animatedTempC.value = startVal + diff * (1 - Math.pow(1 - p, 3))
      if (p < 1) tempAnimRaf = requestAnimationFrame(step)
    }
    tempAnimRaf = requestAnimationFrame(step)
  },
  { immediate: true }
)

const provinceStats = computed(() => {
  const list = districtsWeather.value.filter(x => x.temperature_2m !== null)
  if (!list.length) return null
  const avgTemp = list.reduce((sum, x) => sum + x.temperature_2m, 0) / list.length
  const coolest = list.reduce((b, x) => (x.temperature_2m < b.temperature_2m ? x : b), list[0])
  const warmest = list.reduce((b, x) => (x.temperature_2m > b.temperature_2m ? x : b), list[0])
  const withPm = list.filter(x => x.pm2_5 !== null)
  const highestPm = withPm.length ? withPm.reduce((b, x) => (x.pm2_5 > b.pm2_5 ? x : b), withPm[0]) : null
  return { avgTemp, coolest, warmest, highestPm }
})

const dailyRangeMeta = computed(() => {
  const days = activeDistrict.value?.daily || []
  if (!days.length) return { min: 0, max: 40, span: 40 }
  const mins = days.map(x => x.min).filter(v => v !== null)
  const maxs = days.map(x => x.max).filter(v => v !== null)
  const min = mins.length ? Math.min(...mins) : 0
  const max = maxs.length ? Math.max(...maxs) : 40
  return { min, max, span: Math.max(max - min, 1) }
})

function dayBarStyle(day) {
  if (day.min === null || day.max === null) return { left: '0%', width: '100%' }
  const { min, span } = dailyRangeMeta.value
  const left = ((day.min - min) / span) * 100
  const width = Math.max(((day.max - day.min) / span) * 100, 10)
  return { left: `${Math.min(Math.max(left, 0), 90)}%`, width: `${Math.min(width, 100 - left)}%` }
}

const hourlyChartData = computed(() => {
  const pts = hourlyForecast.value
  if (!pts.length) return { points: [], linePath: '', areaPath: '' }
  const width = 640, padX = 36, topY = 34, bottomY = 104
  const temps = pts.map(p => p.temp)
  const minT = Math.min(...temps), spanT = Math.max(Math.max(...temps) - minT, 2)
  const stepX = pts.length > 1 ? (width - padX * 2) / (pts.length - 1) : 0
  const points = pts.map((p, i) => ({
    ...p,
    x: padX + i * stepX,
    y: bottomY - ((p.temp - minT) / spanT) * (bottomY - topY),
    index: i
  }))

  let linePath = ''
  points.forEach((p, i) => {
    if (i === 0) linePath += `M ${p.x} ${p.y}`
    else {
      const prev = points[i - 1]
      const cp1x = prev.x + (p.x - prev.x) * 0.45
      const cp2x = p.x - (p.x - prev.x) * 0.45
      linePath += ` C ${cp1x} ${prev.y}, ${cp2x} ${p.y}, ${p.x} ${p.y}`
    }
  })
  const areaPath = `${linePath} L ${points[points.length - 1].x} 120 L ${points[0].x} 120 Z`
  return { points, linePath, areaPath }
})

const selectedHourPoint = computed(() => hourlyForecast.value[selectedHourIdx.value] || hourlyForecast.value[0] || null)

function pinKey(prov, name) { return `${prov}::${name}` }
function isPinned(prov, name) { return pinnedDistricts.value.includes(pinKey(prov, name)) }

const parsedPins = computed(() =>
  pinnedDistricts.value
    .map(key => { const [province, district] = key.split('::'); return { key, province, district } })
    .filter(item => provinces[item.province]?.some(x => x.name === item.district))
)

const filteredDistricts = computed(() => {
  let list = [...districtsWeather.value]
  if (filterMode.value === 'pinned') list = list.filter(x => isPinned(x.province, x.name))
  else if (filterMode.value === 'rain') list = list.filter(x => x.todayRainProb >= 35 || x.precipitation > 0)
  else if (filterMode.value === 'aqi') list = list.filter(x => x.pm2_5 !== null && x.pm2_5 > 25)

  const q = searchQuery.value.trim().toLowerCase()
  if (q && !showSearchDropdown.value) list = list.filter(x => x.name.toLowerCase().includes(q))

  if (sortMode.value === 'temp-asc') list.sort((a, b) => (a.temperature_2m ?? 999) - (b.temperature_2m ?? 999))
  else if (sortMode.value === 'temp-desc') list.sort((a, b) => (b.temperature_2m ?? -999) - (a.temperature_2m ?? -999))
  else if (sortMode.value === 'humidity-desc') list.sort((a, b) => (b.relative_humidity_2m ?? -1) - (a.relative_humidity_2m ?? -1))
  else if (sortMode.value === 'pm25-desc') list.sort((a, b) => (b.pm2_5 ?? -1) - (a.pm2_5 ?? -1))
  return list
})

const localSearchResults = computed(() => {
  const q = searchQuery.value.trim().toLowerCase()
  if (!q) return []
  return allDistrictIndex.filter(x => x.name.toLowerCase().includes(q) || x.province.toLowerCase().includes(q)).slice(0, 10)
})

watch(searchQuery, val => {
  clearTimeout(geocodeTimer)
  if (geocodeAbort) { geocodeAbort.abort(); geocodeAbort = null }
  const q = val.trim()
  if (q.length < 2) { onlineSearchResults.value = []; searchingOnline.value = false; return }

  searchingOnline.value = true
  geocodeTimer = setTimeout(async () => {
    try {
      geocodeAbort = new AbortController()
      const params = new URLSearchParams({ name: q, count: '6', language: 'th', countryCode: 'TH' })
      const res = await fetch('https://geocoding-api.open-meteo.com/v1/search?' + params, { signal: geocodeAbort.signal })
      if (!res.ok) return
      const json = await res.json()
      onlineSearchResults.value = (json.results || []).map(r => {
        let nearestProv = allProvinceNames[0], minD = Infinity
        for (const pName of allProvinceNames) {
          const cap = provinces[pName][0]
          const dist = haversineKm(r.latitude, r.longitude, cap.lat, cap.lon)
          if (dist < minD) { minD = dist; nearestProv = pName }
        }
        return { name: r.name, admin1: r.admin1 || nearestProv, province: nearestProv, lat: Number(r.latitude.toFixed(3)), lon: Number(r.longitude.toFixed(3)) }
      })
    } catch {} finally { searchingOnline.value = false }
  }, 300)
})

// ============================================================================
// 8. ALL-THAILAND ADAPTIVE 3D ENGINE (WebGL2 Terrain + Coastline + 77 Provinces)
// ============================================================================
const GRID_SIZE = 64
const TERRAIN_SPAN = 10.6

const regionBoundsCache = {}
regions.forEach(reg => {
  const pts = reg.provinces.flatMap(p => provinces[p])
  const lats = pts.map(x => x.lat), lons = pts.map(x => x.lon)
  const centerLat = (Math.min(...lats) + Math.max(...lats)) / 2
  const centerLon = (Math.min(...lons) + Math.max(...lons)) / 2
  const span = Math.max((Math.max(...lats) - Math.min(...lats)) * 1.15, (Math.max(...lons) - Math.min(...lons)) * 1.05, 2.5)
  regionBoundsCache[reg.id] = { centerLat, centerLon, scale: 6.2 / span }
})

function getProjectionParams() {
  if (mapScope3D.value === 'thailand') return { centerLat: 13.1, centerLon: 101.1, scale: 0.65 }
  return regionBoundsCache[selectedRegionId.value] || regionBoundsCache.north
}

function geoToWorld(lat, lon) {
  const { centerLat, centerLon, scale } = getProjectionParams()
  return { x: (lon - centerLon) * scale * 0.94, z: -(lat - centerLat) * scale }
}

function baseRegionRelief(wx, wz) {
  const r1 = Math.sin(wx * 0.9 + 0.5) * Math.cos(wz * 0.8 - 0.3) * 0.22
  const r2 = Math.sin(wx * 1.8 - wz * 1.4) * 0.11
  const r3 = Math.cos(wx * 2.7 + wz * 2.1) * 0.045
  let h = 0.24 + r1 + r2 + r3

  if (mapScope3D.value === 'thailand') {
    const northMass = Math.exp(-((wz + 3.4) ** 2) / 2.0 - ((wx + 0.9) ** 2) / 2.2) * 0.48
    const westSpine = Math.exp(-((wx + 1.55) ** 2) / 0.85 - ((wz - 0.2) ** 2) / 5.5) * 0.36
    const southSpine = Math.exp(-((wx + 0.85) ** 2) / 0.45 - ((wz - 3.3) ** 2) / 3.2) * 0.32
    const isanRim = Math.exp(-((wx - 1.4) ** 2) / 2.4 - ((wz + 1.1) ** 2) / 2.0) * 0.18
    h = 0.18 + r2 * 0.7 + r3 + northMass + westSpine + southSpine + isanRim
  } else if (selectedRegionId.value === 'north') {
    h += Math.exp(-((wx + 2.4) ** 2) / 2.5) * 0.38 + Math.exp(-((wx - 2.8) ** 2) / 2.0) * 0.4
  } else if (selectedRegionId.value === 'west') {
    h += Math.exp(-((wx + 1.2) ** 2) / 1.8) * 0.42
  } else if (selectedRegionId.value === 'south') {
    h += Math.exp(-(wx ** 2) / 1.1) * 0.32
  } else if (selectedRegionId.value === 'central') {
    h = 0.16 + r2 * 0.45 + Math.exp(-((wx - 2.2) ** 2) / 1.5 - ((wz + 1.5) ** 2) / 2.2) * 0.42
  }
  return Math.max(0.08, Math.min(1.28, h))
}

const cam = { yaw: -0.22, pitch: 0.66, dist: 7.8, tx: 0, tz: 0, targetYaw: -0.22, targetPitch: 0.66, targetDist: 7.8, targetTx: 0, targetTz: 0, velYaw: 0, velPitch: 0 }
let pillarGrow = 0, lightningFlash = 0, nextLightningAt = 3.0, activeLightningBolt = null
let terrainNodes = [], projectedLandAnchors = []
const terrainHeights = new Float32Array(GRID_SIZE * GRID_SIZE)
const terrainLandMask = new Float32Array(GRID_SIZE * GRID_SIZE)

function smoothstep(e0, e1, x) {
  const t = Math.max(0, Math.min(1, (x - e0) / (e1 - e0)))
  return t * t * (3 - 2 * t)
}

function sampleLandAt(wx, wz) {
  const needsCoast = mapScope3D.value === 'thailand' || ['south', 'east', 'west', 'central'].includes(selectedRegionId.value)
  if (!needsCoast || !projectedLandAnchors.length) return 1.0
  let minD2 = Infinity
  for (let i = 0; i < projectedLandAnchors.length; i++) {
    const dx = wx - projectedLandAnchors[i].x, dz = wz - projectedLandAnchors[i].z
    const d2 = dx * dx + dz * dz
    if (d2 < minD2) minD2 = d2
  }
  const rInner = mapScope3D.value === 'thailand' ? 0.24 : 0.72
  const rOuter = mapScope3D.value === 'thailand' ? 0.52 : 1.45
  return 1.0 - smoothstep(rInner, rOuter, Math.sqrt(minD2))
}

function sampleTerrainAt(wx, wz, landFactor = null) {
  const land = landFactor !== null ? landFactor : sampleLandAt(wx, wz)
  if (land < 0.02) return 0.0
  let h = baseRegionRelief(wx, wz)
  if (terrainNodes.length) {
    let wSum = 0, eSum = 0
    const decay = mapScope3D.value === 'thailand' ? 4.2 : 2.6
    for (let i = 0; i < terrainNodes.length; i++) {
      const n = terrainNodes[i], d2 = (wx - n.x) ** 2 + (wz - n.z) ** 2
      if (d2 < 2.2) { const w = Math.exp(-d2 * decay); wSum += w; eSum += n.elevNorm * w }
    }
    if (wSum > 0.001) {
      const blend = Math.min(wSum, 1) * 0.45
      h = h * (1 - blend) + Math.max(0.08, eSum / wSum) * blend
    }
  }
  return h * smoothstep(0.02, 0.38, land)
}

function sampleHeatAt(wx, wz) {
  if (!terrainNodes.length) return 0.45
  let wSum = 0.08, hSum = 0.45 * 0.08
  const decay = mapScope3D.value === 'thailand' ? 2.8 : 1.8
  for (let i = 0; i < terrainNodes.length; i++) {
    const n = terrainNodes[i], w = Math.exp(-((wx - n.x) ** 2 + (wz - n.z) ** 2) * decay)
    wSum += w; hSum += n.heatNorm * w
  }
  return Math.max(0, Math.min(1, hSum / wSum))
}

function flyCameraToDistrict(item) {
  if (!item) return
  const pos = geoToWorld(item.lat, item.lon)
  const damp = mapScope3D.value === 'thailand' ? 0.55 : 0.65
  cam.targetTx = pos.x * damp
  cam.targetTz = pos.z * damp
}

function resetCamera3D() {
  cam.targetYaw = -0.22; cam.targetPitch = 0.66
  cam.targetDist = mapScope3D.value === 'thailand' ? 8.6 : 7.6
  if (activeDistrict.value && mapScope3D.value === 'region') flyCameraToDistrict(activeDistrict.value)
  else { cam.targetTx = 0; cam.targetTz = 0 }
}

function overviewCamera3D() {
  mapScope3D.value = 'thailand'; cam.targetTx = 0; cam.targetTz = 0; cam.targetDist = 8.9; cam.targetPitch = 0.72
}

function zoomCamera3D(delta) {
  cam.targetDist = Math.max(4.4, Math.min(11.6, cam.targetDist + delta))
}

function mat4Perspective(fovy, aspect, near, far) {
  const f = 1.0 / Math.tan(fovy / 2), nf = 1 / (near - far), out = new Float32Array(16)
  out[0] = f / aspect; out[5] = f; out[10] = (far + near) * nf; out[11] = -1; out[14] = 2 * far * near * nf
  return out
}

function mat4LookAt(eye, center, up) {
  let zx = eye[0] - center[0], zy = eye[1] - center[1], zz = eye[2] - center[2]
  let len = Math.hypot(zx, zy, zz) || 1; zx /= len; zy /= len; zz /= len
  let xx = up[1] * zz - up[2] * zy, xy = up[2] * zx - up[0] * zz, xz = up[0] * zy - up[1] * zx
  len = Math.hypot(xx, xy, xz) || 1; xx /= len; xy /= len; xz /= len
  const yx = zy * xz - zz * xy, yy = zz * xx - zx * xz, yz = zx * xy - zy * xx
  const out = new Float32Array(16)
  out[0]=xx; out[1]=yx; out[2]=zx; out[4]=xy; out[5]=yy; out[6]=zy; out[8]=xz; out[9]=yz; out[10]=zz; out[15]=1
  out[12] = -(xx*eye[0] + xy*eye[1] + xz*eye[2])
  out[13] = -(yx*eye[0] + yy*eye[1] + yz*eye[2])
  out[14] = -(zx*eye[0] + zy*eye[1] + zz*eye[2])
  return out
}

function mat4Multiply(a, b) {
  const out = new Float32Array(16)
  for (let c = 0; c < 4; c++) {
    for (let r = 0; r < 4; r++) {
      out[c * 4 + r] = a[r]*b[c*4] + a[4+r]*b[c*4+1] + a[8+r]*b[c*4+2] + a[12+r]*b[c*4+3]
    }
  }
  return out
}

function projectPoint(mvp, x, y, z, width, height) {
  const cx = mvp[0]*x + mvp[4]*y + mvp[8]*z + mvp[12]
  const cy = mvp[1]*x + mvp[5]*y + mvp[9]*z + mvp[13]
  const cz = mvp[2]*x + mvp[6]*y + mvp[10]*z + mvp[14]
  const cw = mvp[3]*x + mvp[7]*y + mvp[11]*z + mvp[15]
  if (cw <= 0.15) return { sx: -999, sy: -999, depth: 999, visible: false }
  const nx = cx / cw, ny = cy / cw
  return { sx: (nx * 0.5 + 0.5) * width, sy: (1 - (ny * 0.5 + 0.5)) * height, depth: cz / cw, visible: nx >= -1.25 && nx <= 1.25 && ny >= -1.25 && ny <= 1.25 }
}

let gl = null, glProgram = null, glVao = null, glPosBuf = null, glNormBuf = null, glHeatBuf = null, glLandBuf = null, glIndexCount = 0, glUniforms = {}
let projectedNodesCache = [], weatherParticles = [], engineRaf = 0, stageResizeObserver = null

const VERT_SRC = `#version 300 es
precision highp float;
in vec3 aPosition; in vec3 aNormal; in float aHeat; in float aLand;
uniform mat4 uMvp;
out vec3 vWorldPos; out vec3 vNormal; out float vElev; out float vHeat; out float vLand;
void main() {
  vWorldPos = aPosition; vNormal = aNormal; vElev = aPosition.y; vHeat = aHeat; vLand = aLand;
  gl_Position = uMvp * vec4(aPosition, 1.0);
}`

const FRAG_SRC = `#version 300 es
precision highp float;
in vec3 vWorldPos; in vec3 vNormal; in float vElev; in float vHeat; in float vLand;
uniform float uTime; uniform float uIsDark; uniform float uIsDay; uniform float uFlash; uniform int uColorMode; uniform vec3 uCameraPos;
out vec4 fragColor;
void main() {
  vec3 N = normalize(vNormal), V = normalize(uCameraPos - vWorldPos), L = normalize(vec3(0.55, 0.85, 0.45));
  float diff = max(dot(N, L), 0.0), fresnel = pow(1.0 - max(dot(N, V), 0.0), 3.0);

  float sgX = abs(fract(vWorldPos.x * 1.4 - 0.5) - 0.5) / max(fwidth(vWorldPos.x * 1.4), 0.001);
  float sgZ = abs(fract(vWorldPos.z * 1.4 - 0.5) - 0.5) / max(fwidth(vWorldPos.z * 1.4), 0.001);
  float seaLine = 1.0 - min(smoothstep(0.0, 1.3, sgX), smoothstep(0.0, 1.3, sgZ));
  float wave = 0.5 + 0.5 * sin(vWorldPos.x * 3.5 + vWorldPos.z * 2.5 + uTime * 1.4);
  vec3 seaCol = mix(vec3(0.75, 0.87, 0.96), vec3(0.025, 0.065, 0.145), uIsDark);
  seaCol += mix(vec3(0.18, 0.48, 0.72), vec3(0.12, 0.42, 0.65), uIsDark) * seaLine * 0.22 + vec3(0.05, 0.22, 0.35) * wave * 0.08;

  float fMin = abs(fract(vElev / 0.10 - 0.5) - 0.5) / max(fwidth(vElev / 0.10), 0.0001);
  float lMin = 1.0 - smoothstep(0.0, 1.35, fMin);
  float fMaj = abs(fract(vElev / 0.40 - 0.5) - 0.5) / max(fwidth(vElev / 0.40), 0.0001);
  float lMaj = 1.0 - smoothstep(0.0, 1.65, fMaj);

  float hNorm = clamp(vElev / 1.2, 0.0, 1.0);
  vec3 baseCol = mix(mix(vec3(0.84,0.90,0.96), vec3(0.66,0.78,0.90), hNorm), mix(vec3(0.06,0.11,0.20), vec3(0.16,0.25,0.41), hNorm), uIsDark);
  vec3 landCol = baseCol * (mix(0.68, 0.44, uIsDark) + diff * mix(0.45, 0.68, uIsDark)) * mix(vec3(0.76,0.86,1.0), vec3(1.0,0.96,0.90), uIsDay);

  vec3 heatCol;
  if (uColorMode == 0) heatCol = vHeat < 0.5 ? mix(vec3(0.08,0.68,0.98), vec3(0.14,0.78,0.64), vHeat*2.0) : mix(vec3(0.14,0.78,0.64), vec3(0.98,0.56,0.16), (vHeat-0.5)*2.0);
  else if (uColorMode == 1) heatCol = vHeat < 0.5 ? mix(vec3(0.10,0.76,0.86), vec3(0.96,0.70,0.14), vHeat*2.0) : mix(vec3(0.96,0.70,0.14), vec3(0.95,0.26,0.26), (vHeat-0.5)*2.0);
  else heatCol = hNorm < 0.5 ? mix(vec3(0.12,0.68,0.56), vec3(0.22,0.68,0.96), hNorm*2.0) : mix(vec3(0.22,0.68,0.96), vec3(0.98,0.78,0.28), (hNorm-0.5)*2.0);

  landCol = mix(landCol, heatCol, mix(0.28, 0.36, uIsDark));
  vec3 contourCol = mix(vec3(0.16,0.42,0.68), vec3(0.32,0.78,0.99), uIsDark);
  landCol = mix(landCol, contourCol, lMin * mix(0.16, 0.24, uIsDark));
  landCol = mix(landCol, heatCol * 1.12 + vec3(0.14), lMaj * mix(0.32, 0.48, uIsDark));

  float landMask = smoothstep(0.06, 0.26, vLand);
  float shoreGlow = smoothstep(0.16, 0.0, abs(vLand - 0.15));
  vec3 lit = mix(seaCol, landCol, landMask) + vec3(0.22, 0.78, 0.98) * shoreGlow * mix(0.28, 0.45, uIsDark);

  float radial = length(vWorldPos.xz);
  lit += contourCol * smoothstep(0.18, 0.0, abs(radial - mod(uTime * 1.15, 7.2))) * mix(0.06, 0.14, uIsDark);
  lit += mix(vec3(0.32,0.68,0.96), vec3(0.38,0.82,1.0), uIsDark) * fresnel * mix(0.10, 0.22, uIsDark) * landMask;
  lit += vec3(0.76, 0.86, 1.0) * uFlash * (0.35 + diff * 0.65);

  float alpha = 1.0 - smoothstep(4.35, 5.55, radial);
  if (alpha < 0.01) discard;
  fragColor = vec4(lit, alpha);
}`

function compileShader(type, src) {
  const sh = gl.createShader(type)
  gl.shaderSource(sh, src); gl.compileShader(sh)
  if (!gl.getShaderParameter(sh, gl.COMPILE_STATUS)) { gl.deleteShader(sh); return null }
  return sh
}

function rebuildTerrainMeshBuffers() {
  projectedLandAnchors = landAnchors.map(a => geoToWorld(a.lat, a.lon))
  const N = GRID_SIZE, step = TERRAIN_SPAN / (N - 1), half = TERRAIN_SPAN / 2
  const positions = new Float32Array(N * N * 3), normals = new Float32Array(N * N * 3), heats = new Float32Array(N * N), lands = new Float32Array(N * N)

  for (let iz = 0; iz < N; iz++) {
    const wz = -half + iz * step
    for (let ix = 0; ix < N; ix++) {
      const wx = -half + ix * step, idx = iz * N + ix
      const land = sampleLandAt(wx, wz), h = sampleTerrainAt(wx, wz, land)
      terrainLandMask[idx] = land; terrainHeights[idx] = h
      positions[idx * 3] = wx; positions[idx * 3 + 1] = h; positions[idx * 3 + 2] = wz
      heats[idx] = sampleHeatAt(wx, wz); lands[idx] = land
    }
  }
  for (let iz = 0; iz < N; iz++) {
    for (let ix = 0; ix < N; ix++) {
      const idx = iz * N + ix
      const nx = terrainHeights[iz * N + Math.max(0, ix - 1)] - terrainHeights[iz * N + Math.min(N - 1, ix + 1)]
      const ny = 2.0 * step
      const nz = terrainHeights[Math.max(0, iz - 1) * N + ix] - terrainHeights[Math.min(N - 1, iz + 1) * N + ix]
      const len = Math.hypot(nx, ny, nz) || 1
      normals[idx * 3] = nx / len; normals[idx * 3 + 1] = ny / len; normals[idx * 3 + 2] = nz / len
    }
  }
  if (gl && glProgram) {
    gl.bindVertexArray(glVao)
    gl.bindBuffer(gl.ARRAY_BUFFER, glPosBuf); gl.bufferData(gl.ARRAY_BUFFER, positions, gl.STATIC_DRAW)
    gl.bindBuffer(gl.ARRAY_BUFFER, glNormBuf); gl.bufferData(gl.ARRAY_BUFFER, normals, gl.STATIC_DRAW)
    gl.bindBuffer(gl.ARRAY_BUFFER, glHeatBuf); gl.bufferData(gl.ARRAY_BUFFER, heats, gl.STATIC_DRAW)
    gl.bindBuffer(gl.ARRAY_BUFFER, glLandBuf); gl.bufferData(gl.ARRAY_BUFFER, lands, gl.STATIC_DRAW)
    gl.bindVertexArray(null)
  }
}

function syncTerrainWithData() {
  if (mapScope3D.value === 'thailand') {
    terrainNodes = allProvinceNames.map(prov => {
      const cap = provinces[prov][0], pos = geoToWorld(cap.lat, cap.lon), t = allCapitalsWeather.value[prov]?.temperature_2m ?? 28
      return { x: pos.x, z: pos.z, elevNorm: 0.35, heatNorm: Math.min(Math.max((t - 16) / 22, 0), 1) }
    })
  } else {
    terrainNodes = districtsWeather.value.map(item => {
      const pos = geoToWorld(item.lat, item.lon)
      const elevNorm = item.elevation != null ? Math.min(Math.max(item.elevation / 1100, 0.12), 1.35) : 0.35
      let heatNorm = 0.45
      if (sceneMode3D.value === 'temp' && item.temperature_2m != null) heatNorm = Math.min(Math.max((item.temperature_2m - 12) / 24, 0), 1)
      else if (sceneMode3D.value === 'pm25' && item.pm2_5 != null) heatNorm = Math.min(Math.max(item.pm2_5 / 75, 0), 1)
      else if (sceneMode3D.value === 'elev' && item.elevation != null) heatNorm = Math.min(Math.max((item.elevation - 150) / 1000, 0), 1)
      return { x: pos.x, z: pos.z, elevNorm, heatNorm }
    })
  }
  rebuildTerrainMeshBuffers()
}

watch([sceneMode3D, mapScope3D], () => {
  pillarGrow = 0
  syncTerrainWithData()
  if (mapScope3D.value === 'thailand') { cam.targetTx = 0; cam.targetTz = 0; cam.targetDist = 8.8 }
  else if (activeDistrict.value) { cam.targetDist = 7.6; flyCameraToDistrict(activeDistrict.value) }
})
watch(allCapitalsWeather, () => { if (mapScope3D.value === 'thailand') syncTerrainWithData() })

function initWebGLScene() {
  const canvas = webglCanvasRef.value
  if (!canvas) return
  gl = canvas.getContext('webgl2', { alpha: true, antialias: true, powerPreference: 'high-performance' })
  if (!gl) { webglReady.value = false; return }
  const vs = compileShader(gl.VERTEX_SHADER, VERT_SRC), fs = compileShader(gl.FRAGMENT_SHADER, FRAG_SRC)
  if (!vs || !fs) { webglReady.value = false; return }
  glProgram = gl.createProgram()
  gl.attachShader(glProgram, vs); gl.attachShader(glProgram, fs); gl.linkProgram(glProgram)
  if (!gl.getProgramParameter(glProgram, gl.LINK_STATUS)) { webglReady.value = false; return }

  const N = GRID_SIZE, indices = new Uint16Array((N - 1) * (N - 1) * 6)
  let ptr = 0
  for (let iz = 0; iz < N - 1; iz++) {
    for (let ix = 0; ix < N - 1; ix++) {
      const a = iz * N + ix, b = a + 1, c = a + N, e = c + 1
      indices[ptr++] = a; indices[ptr++] = c; indices[ptr++] = b; indices[ptr++] = b; indices[ptr++] = c; indices[ptr++] = e
    }
  }
  glIndexCount = indices.length
  glVao = gl.createVertexArray(); gl.bindVertexArray(glVao)
  const bindAttr = (bufRef, name, size) => {
    const loc = gl.getAttribLocation(glProgram, name)
    gl.bindBuffer(gl.ARRAY_BUFFER, bufRef); gl.enableVertexAttribArray(loc); gl.vertexAttribPointer(loc, size, gl.FLOAT, false, 0, 0)
  }
  glPosBuf = gl.createBuffer(); bindAttr(glPosBuf, 'aPosition', 3)
  glNormBuf = gl.createBuffer(); bindAttr(glNormBuf, 'aNormal', 3)
  glHeatBuf = gl.createBuffer(); bindAttr(glHeatBuf, 'aHeat', 1)
  glLandBuf = gl.createBuffer(); bindAttr(glLandBuf, 'aLand', 1)
  const idxBuf = gl.createBuffer(); gl.bindBuffer(gl.ELEMENT_ARRAY_BUFFER, idxBuf); gl.bufferData(gl.ELEMENT_ARRAY_BUFFER, indices, gl.STATIC_DRAW)
  gl.bindVertexArray(null)

  glUniforms = {
    uMvp: gl.getUniformLocation(glProgram, 'uMvp'),
    uTime: gl.getUniformLocation(glProgram, 'uTime'),
    uIsDark: gl.getUniformLocation(glProgram, 'uIsDark'),
    uIsDay: gl.getUniformLocation(glProgram, 'uIsDay'),
    uFlash: gl.getUniformLocation(glProgram, 'uFlash'),
    uColorMode: gl.getUniformLocation(glProgram, 'uColorMode'),
    uCameraPos: gl.getUniformLocation(glProgram, 'uCameraPos')
  }
  rebuildTerrainMeshBuffers()
}

function initWeatherParticles() {
  weatherParticles = Array.from({ length: 92 }, () => ({
    x: (Math.random() - 0.5) * 8.4, y: Math.random() * 3.2 + 0.4, z: (Math.random() - 0.5) * 8.4,
    speed: 0.6 + Math.random() * 1.1, phase: Math.random() * Math.PI * 2, size: 0.7 + Math.random() * 1.4, ripple: 0
  }))
}

function resize3DCanvases() {
  const stage = sceneStageRef.value
  if (!stage) return
  const rect = stage.getBoundingClientRect(), dpr = Math.min(window.devicePixelRatio || 1, 2)
  const w = Math.max(1, Math.floor(rect.width * dpr)), h = Math.max(1, Math.floor(rect.height * dpr))
  if (webglCanvasRef.value && (webglCanvasRef.value.width !== w || webglCanvasRef.value.height !== h)) { webglCanvasRef.value.width = w; webglCanvasRef.value.height = h }
  if (hudCanvasRef.value && (hudCanvasRef.value.width !== w || hudCanvasRef.value.height !== h)) { hudCanvasRef.value.width = w; hudCanvasRef.value.height = h }
}

function metricPillarColor(item) {
  if (sceneMode3D.value === 'pm25') return aqiInfo(item.pm2_5).color
  if (sceneMode3D.value === 'elev') return (item.elevation ?? 300) > 800 ? '#fbbf24' : (item.elevation ?? 300) > 450 ? '#38bdf8' : '#10b981'
  const t = item.temperature_2m ?? 25
  return t <= 19 ? '#38bdf8' : t <= 26 ? '#10b981' : t <= 32 ? '#f59e0b' : '#f97316'
}

function metricPillarHeight(item) {
  if (sceneMode3D.value === 'pm25') return 0.25 + Math.min((item.pm2_5 ?? 12) / 75, 1) * 1.15
  if (sceneMode3D.value === 'elev') return 0.25 + Math.min((item.elevation ?? 250) / 1200, 1) * 1.2
  return 0.28 + Math.min(Math.max(((item.temperature_2m ?? 25) - 10) / 28, 0), 1) * 1.05
}

let lastFrameTs = 0
function render3DLoop(ts) {
  engineRaf = requestAnimationFrame(render3DLoop)
  const dt = lastFrameTs ? Math.min((ts - lastFrameTs) / 1000, 0.05) : 0.016
  lastFrameTs = ts
  const timeSec = ts * 0.001

  if (!isDragging3D.value) {
    if (autoOrbit3D.value) cam.targetYaw += dt * 0.085
    cam.targetYaw += cam.velYaw
    cam.targetPitch = Math.max(0.26, Math.min(1.22, cam.targetPitch + cam.velPitch))
    cam.velYaw *= 0.92; cam.velPitch *= 0.92
  }
  const ease = 1 - Math.exp(-dt * 7.5)
  cam.yaw += (cam.targetYaw - cam.yaw) * ease; cam.pitch += (cam.targetPitch - cam.pitch) * ease
  cam.dist += (cam.targetDist - cam.dist) * ease; cam.tx += (cam.targetTx - cam.tx) * ease; cam.tz += (cam.targetTz - cam.tz) * ease
  pillarGrow += (1 - pillarGrow) * (1 - Math.exp(-dt * 5.2))

  const active = activeDistrict.value, wCode = active?.weather_code ?? 0, isDay = active?.is_day ?? 1
  const isRain = (wCode >= 51 && wCode <= 67) || (wCode >= 80 && wCode <= 82) || wCode >= 95
  const isThunder = wCode >= 95, isFog = wCode === 45 || wCode === 48 || wCode === 3

  if (isThunder && timeSec > nextLightningAt) {
    lightningFlash = 1.0; nextLightningAt = timeSec + 2.5 + Math.random() * 4.5
    activeLightningBolt = { x: (Math.random() - 0.5) * 4.8, z: (Math.random() - 0.5) * 4.8, seed: Math.random() * 10 }
  }
  lightningFlash *= Math.exp(-dt * 8.0)

  const eyeX = cam.tx + Math.sin(cam.yaw) * Math.cos(cam.pitch) * cam.dist
  const eyeY = Math.sin(cam.pitch) * cam.dist + 0.35
  const eyeZ = cam.tz + Math.cos(cam.yaw) * Math.cos(cam.pitch) * cam.dist

  const hudCanvas = hudCanvasRef.value, glCanvas = webglCanvasRef.value
  if (!hudCanvas) return
  const dpr = Math.min(window.devicePixelRatio || 1, 2), cssW = hudCanvas.width / dpr, cssH = hudCanvas.height / dpr
  const mvp = mat4Multiply(mat4Perspective((42 * Math.PI) / 180, cssW / Math.max(cssH, 1), 0.2, 40), mat4LookAt([eyeX, eyeY, eyeZ], [cam.tx, 0.28, cam.tz], [0, 1, 0]))

  if (gl && glProgram && glCanvas) {
    gl.viewport(0, 0, glCanvas.width, glCanvas.height); gl.clearColor(0, 0, 0, 0)
    gl.clear(gl.COLOR_BUFFER_BIT | gl.DEPTH_BUFFER_BIT); gl.enable(gl.DEPTH_TEST); gl.enable(gl.BLEND)
    gl.blendFunc(gl.SRC_ALPHA, gl.ONE_MINUS_SRC_ALPHA); gl.useProgram(glProgram); gl.bindVertexArray(glVao)
    gl.uniformMatrix4fv(glUniforms.uMvp, false, mvp)
    gl.uniform1f(glUniforms.uTime, timeSec); gl.uniform1f(glUniforms.uIsDark, isDark.value ? 1.0 : 0.0)
    gl.uniform1f(glUniforms.uIsDay, isDay ? 1.0 : 0.0); gl.uniform1f(glUniforms.uFlash, lightningFlash)
    gl.uniform1i(glUniforms.uColorMode, sceneMode3D.value === 'temp' ? 0 : sceneMode3D.value === 'pm25' ? 1 : 2)
    gl.uniform3f(glUniforms.uCameraPos, eyeX, eyeY, eyeZ)
    gl.drawElements(gl.TRIANGLES, glIndexCount, gl.UNSIGNED_SHORT, 0); gl.bindVertexArray(null)
  }

  const ctx = hudCanvas.getContext('2d')
  if (!ctx) return
  ctx.save(); ctx.setTransform(dpr, 0, 0, dpr, 0, 0); ctx.clearRect(0, 0, cssW, cssH)

  // 3D Weather Particles
  for (let i = 0; i < weatherParticles.length; i++) {
    const pt = weatherParticles[i]
    if (isRain) {
      pt.y -= dt * (2.9 + pt.speed * 1.4); pt.x += dt * 0.25
      const groundY = sampleTerrainAt(pt.x, pt.z)
      if (pt.y <= groundY) { pt.ripple = 1.0; pt.y = 2.6 + Math.random() * 1.2; pt.x = (Math.random() - 0.5) * 7.8; pt.z = (Math.random() - 0.5) * 7.8 }
      const pT = projectPoint(mvp, pt.x, pt.y + 0.22, pt.z, cssW, cssH), pB = projectPoint(mvp, pt.x - 0.04, pt.y, pt.z, cssW, cssH)
      if (pT.visible && pB.visible) {
        ctx.strokeStyle = isDark.value ? 'rgba(125,211,252,0.55)' : 'rgba(2,132,199,0.45)'; ctx.lineWidth = 1.2
        ctx.beginPath(); ctx.moveTo(pT.sx, pT.sy); ctx.lineTo(pB.sx, pB.sy); ctx.stroke()
      }
      if (pt.ripple > 0.05) {
        pt.ripple *= Math.exp(-dt * 4.5)
        const rp = projectPoint(mvp, pt.x, groundY + 0.02, pt.z, cssW, cssH)
        if (rp.visible) {
          const r = (1 - pt.ripple) * 10 + 2
          ctx.strokeStyle = `rgba(56,189,248,${pt.ripple * 0.5})`; ctx.lineWidth = 1
          ctx.beginPath(); ctx.ellipse(rp.sx, rp.sy, r, r * 0.48, 0, 0, Math.PI * 2); ctx.stroke()
        }
      }
    } else if (isFog) {
      pt.x += dt * (0.14 + pt.speed * 0.08); if (pt.x > 4.4) pt.x = -4.4
      const p = projectPoint(mvp, pt.x, sampleTerrainAt(pt.x, pt.z) + 0.16 + (i % 4) * 0.09, pt.z, cssW, cssH)
      if (p.visible && i % 2 === 0) {
        const rad = 24 * pt.size, g = ctx.createRadialGradient(p.sx, p.sy, 1, p.sx, p.sy, rad)
        g.addColorStop(0, isDark.value ? 'rgba(203,213,225,0.11)' : 'rgba(255,255,255,0.25)'); g.addColorStop(1, 'rgba(255,255,255,0)')
        ctx.fillStyle = g; ctx.beginPath(); ctx.ellipse(p.sx, p.sy, rad * 1.5, rad * 0.6, 0, 0, Math.PI * 2); ctx.fill()
      }
    } else if (!isDay) {
      const p = projectPoint(mvp, pt.x * 1.2, 2.0 + (i % 7) * 0.26, pt.z * 1.2, cssW, cssH)
      if (p.visible) {
        ctx.fillStyle = `rgba(254,240,138,${(0.25 + 0.75 * Math.abs(Math.sin(timeSec * 1.5 + pt.phase))) * 0.75})`
        ctx.beginPath(); ctx.arc(p.sx, p.sy, pt.size * 0.9, 0, Math.PI * 2); ctx.fill()
      }
    } else {
      pt.y += Math.sin(timeSec * 0.9 + pt.phase) * dt * 0.12; pt.x += dt * 0.07; if (pt.x > 4.2) pt.x = -4.2
      const p = projectPoint(mvp, pt.x, Math.max(0.5, pt.y * 0.8), pt.z, cssW, cssH)
      if (p.visible) {
        const isHighPm = (active?.pm2_5 ?? 0) > 37.5
        ctx.fillStyle = isHighPm ? 'rgba(249,115,22,0.35)' : isDark.value ? 'rgba(253,224,71,0.32)' : 'rgba(245,158,11,0.35)'
        ctx.beginPath(); ctx.arc(p.sx, p.sy, pt.size * (isHighPm ? 1.4 : 1.0), 0, Math.PI * 2); ctx.fill()
      }
    }
  }

  if (isThunder && lightningFlash > 0.25 && activeLightningBolt) {
    const b = activeLightningBolt, groundY = sampleTerrainAt(b.x, b.z), pts = []
    for (let s = 0; s <= 5; s++) {
      const t = s / 5
      pts.push(projectPoint(mvp, b.x + (s === 0 || s === 5 ? 0 : Math.sin(b.seed + s * 4.2) * 0.24), 2.7 * (1 - t) + groundY * t, b.z + (s === 0 || s === 5 ? 0 : Math.cos(b.seed + s * 3.1) * 0.24), cssW, cssH))
    }
    if (pts.every(p => p.visible)) {
      ctx.strokeStyle = `rgba(224,242,254,${lightningFlash})`; ctx.lineWidth = 2.4
      ctx.beginPath(); pts.forEach((p, idx) => (idx === 0 ? ctx.moveTo(p.sx, p.sy) : ctx.lineTo(p.sx, p.sy))); ctx.stroke()
    }
  }

  const projected = []
  if (mapScope3D.value === 'thailand') {
    for (let i = 0; i < allProvinceNames.length; i++) {
      const prov = allProvinceNames[i], cap = provinces[prov][0], w = allCapitalsWeather.value[prov], t = w?.temperature_2m ?? 28
      const wp = geoToWorld(cap.lat, cap.lon), wy = sampleTerrainAt(wp.x, wp.z)
      const pH = (0.22 + Math.min(Math.max((t - 12) / 26, 0), 1) * 0.72) * pillarGrow
      const base = projectPoint(mvp, wp.x, wy + 0.01, wp.z, cssW, cssH), top = projectPoint(mvp, wp.x, wy + pH, wp.z, cssW, cssH)
      if (!base.visible && !top.visible) continue
      projected.push({
        kind: 'province', key: prov, name: prov, province: prov, temp: w?.temperature_2m ?? null, pm2_5: null, elevation: null,
        base, top, color: t <= 20 ? '#38bdf8' : t <= 27 ? '#10b981' : t <= 32 ? '#f59e0b' : '#f97316',
        isSelected: prov === selectedProvince.value, isHovered: hovered3D.value?.key === prov
      })
    }
  } else {
    currentRegion.value.provinces.forEach(prov => {
      if (prov === selectedProvince.value) return
      const cap = provinces[prov][0], wp = geoToWorld(cap.lat, cap.lon), p = projectPoint(mvp, wp.x, sampleTerrainAt(wp.x, wp.z) + 0.02, wp.z, cssW, cssH)
      if (!p.visible) return
      ctx.beginPath(); ctx.arc(p.sx, p.sy, 2.5, 0, Math.PI * 2)
      ctx.fillStyle = isDark.value ? 'rgba(148,163,184,0.45)' : 'rgba(15,23,42,0.35)'; ctx.fill()
    })

    for (let i = 0; i < districtsWeather.value.length; i++) {
      const item = districtsWeather.value[i], wp = geoToWorld(item.lat, item.lon), wy = sampleTerrainAt(wp.x, wp.z)
      const pH = metricPillarHeight(item) * pillarGrow
      const base = projectPoint(mvp, wp.x, wy + 0.01, wp.z, cssW, cssH), top = projectPoint(mvp, wp.x, wy + pH, wp.z, cssW, cssH)
      if (!base.visible && !top.visible) continue
      projected.push({
        kind: 'district', key: item.name, name: item.name, province: item.province, temp: item.temperature_2m, pm2_5: item.pm2_5, elevation: item.elevation,
        base, top, color: metricPillarColor(item), isSelected: item.name === selectedDistrictName.value, isHovered: hovered3D.value?.key === item.name
      })
    }
  }

  projected.sort((a, b) => b.top.depth - a.top.depth)
  projectedNodesCache = projected

  const isNational = mapScope3D.value === 'thailand'
  for (let i = 0; i < projected.length; i++) {
    const { base, top, color, isSelected, isHovered } = projected[i]
    if (isSelected || isHovered) {
      const pulseR = isSelected ? 12 + Math.sin(timeSec * 3.5) * 3 : 10
      ctx.strokeStyle = color; ctx.lineWidth = isSelected ? 2 : 1.5
      ctx.beginPath(); ctx.ellipse(base.sx, base.sy, pulseR, pulseR * 0.45, 0, 0, Math.PI * 2); ctx.stroke()
    }
    ctx.fillStyle = color
    ctx.beginPath(); ctx.ellipse(base.sx, base.sy, isNational ? 3.2 : 4.5, isNational ? 1.6 : 2.2, 0, 0, Math.PI * 2); ctx.fill()

    const g = ctx.createLinearGradient(base.sx, base.sy, top.sx, top.sy)
    g.addColorStop(0, `${color}22`); g.addColorStop(1, color)
    ctx.strokeStyle = g; ctx.lineWidth = isSelected || isHovered ? 3.4 : isNational ? 1.6 : 2.2; ctx.lineCap = 'round'
    ctx.beginPath(); ctx.moveTo(base.sx, base.sy); ctx.lineTo(top.sx, top.sy); ctx.stroke()

    const r = isSelected ? 6.2 : isHovered ? 5.5 : isNational ? 3.1 : 4.0
    ctx.fillStyle = color; ctx.beginPath(); ctx.arc(top.sx, top.sy, r, 0, Math.PI * 2); ctx.fill()
    if (isSelected || isHovered) { ctx.strokeStyle = '#ffffff'; ctx.lineWidth = 2; ctx.stroke() }
  }

  const drawCallout = (item, primary = false) => {
    const valStr = item.kind === 'province'
      ? formatTemp(item.temp, 1)
      : sceneMode3D.value === 'pm25' ? (item.pm2_5 != null ? `PM ${item.pm2_5.toFixed(0)}` : 'PM —')
      : sceneMode3D.value === 'elev' ? (item.elevation != null ? `${item.elevation} ม.` : '—')
      : formatTemp(item.temp, 1)
    const label = `${item.kind === 'province' ? 'จ.' : ''}${item.name} · ${valStr}`
    ctx.font = primary ? '600 12px "IBM Plex Sans Thai", sans-serif' : '500 11.5px "IBM Plex Sans Thai", sans-serif'
    const boxW = ctx.measureText(label).width + 20, boxH = 24
    const bx = Math.min(Math.max(item.top.sx - boxW / 2, 10), cssW - boxW - 10)
    let by = item.top.sy - boxH - 12
    if (by < 10) by = item.top.sy + 14

    ctx.strokeStyle = primary ? '#ffffff' : item.color; ctx.lineWidth = 1.2
    ctx.beginPath(); ctx.moveTo(item.top.sx, item.top.sy); ctx.lineTo(item.top.sx, by > item.top.sy ? by : by + boxH); ctx.stroke()

    ctx.fillStyle = isDark.value ? 'rgba(15, 23, 42, 0.88)' : 'rgba(255, 255, 255, 0.94)'
    ctx.strokeStyle = primary ? item.color : 'rgba(148, 163, 184, 0.45)'; ctx.lineWidth = primary ? 1.5 : 1
    drawRoundRect(ctx, bx, by, boxW, boxH, 12); ctx.fill(); ctx.stroke()

    ctx.fillStyle = isDark.value ? '#f8fafc' : '#0f172a'; ctx.textBaseline = 'middle'
    ctx.fillText(label, bx + 10, by + boxH / 2 + 0.5)
  }

  const selItem = projected.find(p => p.isSelected), hovItem = projected.find(p => p.isHovered && !p.isSelected)
  if (selItem) drawCallout(selItem, true)
  if (hovItem) drawCallout(hovItem, false)
  ctx.restore()
}

// ============================================================================
// 9. 3D Pointer & Tactile Tilt Handlers
// ============================================================================
let lastPointerX = 0, lastPointerY = 0, pointerMovedDist = 0

function findNodeAtPointer(clientX, clientY) {
  const hud = hudCanvasRef.value
  if (!hud || !projectedNodesCache.length) return null
  const rect = hud.getBoundingClientRect(), px = clientX - rect.left, py = clientY - rect.top
  let closest = null, minD = 26
  for (let i = projectedNodesCache.length - 1; i >= 0; i--) {
    const item = projectedNodesCache[i]
    const dist = Math.min(Math.hypot(item.top.sx - px, item.top.sy - py), Math.hypot(item.base.sx - px, item.base.sy - py))
    if (dist < minD) { minD = dist; closest = item }
  }
  return closest
}

function on3DPointerDown(e) {
  isDragging3D.value = true; lastPointerX = e.clientX; lastPointerY = e.clientY; pointerMovedDist = 0
  cam.velYaw = 0; cam.velPitch = 0; e.currentTarget.setPointerCapture?.(e.pointerId)
}

function on3DPointerMove(e) {
  if (isDragging3D.value) {
    const dx = e.clientX - lastPointerX, dy = e.clientY - lastPointerY
    pointerMovedDist += Math.hypot(dx, dy); lastPointerX = e.clientX; lastPointerY = e.clientY
    const dyaw = -dx * 0.0068, dpitch = dy * 0.0055
    cam.targetYaw += dyaw; cam.targetPitch = Math.max(0.26, Math.min(1.22, cam.targetPitch + dpitch))
    cam.velYaw = dyaw * 0.6; cam.velPitch = dpitch * 0.6; hovered3D.value = null
  } else {
    const hit = findNodeAtPointer(e.clientX, e.clientY)
    hovered3D.value = hit ? { key: hit.key, name: hit.name, province: hit.province, temp: hit.temp } : null
  }
}

function on3DPointerUp(e) {
  if (!isDragging3D.value) return
  isDragging3D.value = false
  if (pointerMovedDist < 7) {
    const hit = findNodeAtPointer(e.clientX, e.clientY)
    if (hit) hit.kind === 'province' ? selectProvince(hit.province) : selectDistrict(hit.name)
  }
}

function on3DPointerLeave() { isDragging3D.value = false; hovered3D.value = null }

function onTiltMove(e, key, maxDeg = 4.5) {
  if (!canTilt) return
  const rect = e.currentTarget.getBoundingClientRect()
  const nx = (e.clientX - rect.left) / rect.width, ny = (e.clientY - rect.top) / rect.height
  tiltMap.value = {
    ...tiltMap.value,
    [key]: { rx: (-(ny - 0.5) * maxDeg * 2).toFixed(2), ry: ((nx - 0.5) * maxDeg * 2).toFixed(2), gx: `${(nx * 100).toFixed(1)}%`, gy: `${(ny * 100).toFixed(1)}%`, active: true }
  }
}
function onTiltLeave(key) {
  if (!tiltMap.value[key]) return
  tiltMap.value = { ...tiltMap.value, [key]: { rx: 0, ry: 0, gx: '50%', gy: '50%', active: false } }
}
function getTiltStyle(key) {
  const t = tiltMap.value[key]
  return !t || !t.active
    ? { transform: 'perspective(1100px) rotateX(0deg) rotateY(0deg)', '--gx': '50%', '--gy': '50%' }
    : { transform: `perspective(1100px) rotateX(${t.rx}deg) rotateY(${t.ry}deg)`, '--gx': t.gx, '--gy': t.gy }
}

// ============================================================================
// 10. Actions & Lifecycle
// ============================================================================
function selectRegion(regionId) {
  const reg = regions.find(r => r.id === regionId)
  if (!reg) return
  selectedRegionId.value = regionId
  if (!reg.provinces.includes(selectedProvince.value)) selectProvince(reg.provinces[0])
  else syncTerrainWithData()
}

function selectProvince(provinceName, targetDistrictName = null) {
  if (!provinces[provinceName]) return
  selectedRegionId.value = provinceToRegion[provinceName] || 'north'
  selectedProvince.value = provinceName
  writeStorage('wg_province', provinceName)
  filterMode.value = 'all'
  loadProvinceWeather(provinceName, targetDistrictName, false)
}

function selectDistrict(districtName, { scrollToHero = false } = {}) {
  selectedDistrictName.value = districtName
  const active = districtsWeather.value.find(x => x.name === districtName)
  if (active) { loadDistrictHourly(active, false); flyCameraToDistrict(active) }
  if (scrollToHero) {
    const heroEl = document.getElementById('observatory-stage')
    if (heroEl) {
      const rect = heroEl.getBoundingClientRect()
      if (rect.top < 12 || rect.top > window.innerHeight * 0.5) heroEl.scrollIntoView({ behavior: 'smooth', block: 'start' })
    }
  }
}

function jumpToLocation(provinceName, districtName, customItem = null) {
  searchQuery.value = ''; showSearchDropdown.value = false
  if (customItem) {
    customDistrictInjections.value = { ...customDistrictInjections.value, [provinceName]: { name: customItem.name, lat: customItem.lat, lon: customItem.lon } }
    selectProvince(provinceName, customItem.name)
    return
  }
  provinceName === selectedProvince.value ? selectDistrict(districtName, { scrollToHero: true }) : selectProvince(provinceName, districtName)
}

function togglePin(prov, name) {
  const key = pinKey(prov, name)
  pinnedDistricts.value = pinnedDistricts.value.includes(key) ? pinnedDistricts.value.filter(k => k !== key) : [...pinnedDistricts.value, key]
  writeStorage('wg_pins', pinnedDistricts.value)
}

function toggleUnit() { unit.value = unit.value === 'C' ? 'F' : 'C'; writeStorage('wg_unit', unit.value) }
function toggleTheme() { isDark.value = !isDark.value; writeStorage('wg_dark', isDark.value) }
function setViewMode(mode) { viewMode.value = mode; writeStorage('wg_view', mode) }

function locateNearestDistrict() {
  if (!('geolocation' in navigator)) { locationNotice.value = 'เบราว์เซอร์นี้ไม่รองรับการระบุตำแหน่ง GPS'; return }
  locatingGps.value = true; locationNotice.value = ''
  navigator.geolocation.getCurrentPosition(
    pos => {
      locatingGps.value = false
      const { latitude, longitude } = pos.coords
      let nearest = allDistrictIndex[0], minDist = Infinity
      for (const item of allDistrictIndex) {
        const dist = haversineKm(latitude, longitude, item.lat, item.lon)
        if (dist < minDist) { minDist = dist; nearest = item }
      }
      locationNotice.value = `พบตำแหน่งใกล้ที่สุด: ${nearest.name} จ.${nearest.province} (ห่าง ${minDist < 1 ? 'น้อยกว่า 1 กม.' : `${minDist.toFixed(1)} กม.`})`
      jumpToLocation(nearest.province, nearest.name)
    },
    () => { locatingGps.value = false; locationNotice.value = 'ไม่สามารถเข้าถึงตำแหน่งได้ กรุณาอนุญาต GPS หรือพิมพ์ค้นหาพื้นที่แทน' },
    { enableHighAccuracy: false, timeout: 8000 }
  )
}

function handleSearchKeydown(e) {
  if (e.key === 'Escape') { showSearchDropdown.value = false; searchInputRef.value?.blur() }
  else if (e.key === 'Enter') {
    if (localSearchResults.value.length) jumpToLocation(localSearchResults.value[0].province, localSearchResults.value[0].name)
    else if (onlineSearchResults.value.length) jumpToLocation(onlineSearchResults.value[0].province, onlineSearchResults.value[0].name, onlineSearchResults.value[0])
  }
}

function handleGlobalKeydown(e) {
  if (e.key === '/' && document.activeElement?.tagName !== 'INPUT' && document.activeElement?.tagName !== 'SELECT') {
    e.preventDefault(); searchInputRef.value?.focus()
  }
}

function handleDocumentClick(e) {
  if (searchWrapperRef.value && !searchWrapperRef.value.contains(e.target)) showSearchDropdown.value = false
}

onMounted(() => {
  canTilt = window.matchMedia?.('(pointer: fine)').matches ?? false
  document.addEventListener('click', handleDocumentClick)
  document.addEventListener('keydown', handleGlobalKeydown)

  if (showPreloader.value) preloaderRaf = requestAnimationFrame(renderPreloaderLoop)

  initWeatherParticles()
  initWebGLScene()
  resize3DCanvases()
  if (sceneStageRef.value && typeof ResizeObserver !== 'undefined') {
    stageResizeObserver = new ResizeObserver(() => resize3DCanvases())
    stageResizeObserver.observe(sceneStageRef.value)
  }
  engineRaf = requestAnimationFrame(render3DLoop)

  loadAllThailandCapitals()
  loadProvinceWeather(selectedProvince.value)
})

onBeforeUnmount(() => {
  document.removeEventListener('click', handleDocumentClick)
  document.removeEventListener('keydown', handleGlobalKeydown)
  cancelAnimationFrame(preloaderRaf)
  cancelAnimationFrame(engineRaf)
  cancelAnimationFrame(tempAnimRaf)
  clearTimeout(geocodeTimer)
  geocodeAbort?.abort()
  stageResizeObserver?.disconnect()
})
</script>

<template>
  <div
    class="wg-shell"
    :class="[{ 'wg-dark': isDark }, ambientGlowClass(activeDistrict?.weather_code ?? 0, activeDistrict?.is_day ?? 1)]"
  >
    <!-- ======================== 2D ANIMATION PRELOADER GATE ======================== -->
    <div v-if="showPreloader" class="wg-preloader" :class="{ 'is-exiting': preloaderExiting }" role="status" aria-live="polite">
      <div class="wg-curtain wg-curtain-top"></div>
      <div class="wg-curtain wg-curtain-bot"></div>
      <canvas ref="preloaderCanvasRef" class="wg-preloader-canvas"></canvas>

      <div class="wg-preloader-hud">
        <div class="wg-pre-top">
          <div class="wg-pre-brand"><span class="wg-pre-dot"></span><span>WEATHERGRAM · THAILAND SPATIAL OS</span></div>
          <span class="wg-pre-scope">6 REGIONS · 77 PROVINCES</span>
        </div>

        <div class="wg-pre-center-mark">
          <div class="wg-pre-pct">
            <span class="wg-pre-num">{{ String(Math.min(100, Math.round(preloaderProgress))).padStart(2, '0') }}</span>
            <span class="wg-pre-unit">%</span>
          </div>
          <p class="wg-pre-status">{{ preloaderStatus }}</p>
          <div class="wg-pre-bar"><div class="wg-pre-bar-fill" :style="{ width: `${Math.min(100, preloaderProgress)}%` }"></div></div>
        </div>

        <div class="wg-pre-bottom">
          <div class="wg-pre-regions">
            <span v-for="m in REGION_MILESTONES" :key="m.code" class="wg-pre-reg-chip" :class="{ 'is-locked': preloaderProgress >= m.threshold }">
              <em>{{ m.code }}</em> {{ m.th }}
            </span>
          </div>
          <button type="button" class="wg-skip-btn" @click="finishPreloader">ข้ามอินโทร (SKIP) →</button>
        </div>
      </div>
    </div>

    <div class="wg-ambient-bg" aria-hidden="true"></div>

    <!-- ======================== TOP HUD BAR ======================== -->
    <header class="wg-header">
      <div class="wg-container wg-header-inner">
        <div class="wg-brand">
          <div class="wg-logo"><WeatherIcon :code="activeDistrict?.weather_code ?? 0" :is-day="activeDistrict?.is_day ?? 1" :size="28" /></div>
          <div>
            <div class="wg-brand-top">
              <h1 class="wg-brand-title">WEATHERGRAM</h1>
              <span class="wg-live-badge"><i class="wg-live-dot"></i> 77 จ. LIVE</span>
            </div>
            <p class="wg-brand-sub">Thailand 3D Weather Observatory · ครบทุกภาค</p>
          </div>
        </div>

        <div ref="searchWrapperRef" class="wg-search-box">
          <svg class="wg-search-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <circle cx="11" cy="11" r="7" /><path d="M20 20l-3.5-3.5" stroke-linecap="round" />
          </svg>
          <input
            ref="searchInputRef"
            v-model="searchQuery"
            type="search"
            class="wg-search-input"
            placeholder="ค้นหาจังหวัด/อำเภอ/เกาะทั่วไทย เช่น ปาย, พัทยา, ภูเก็ต... (กด /)"
            aria-label="ค้นหาจังหวัดหรืออำเภอทั่วประเทศไทย"
            @focus="showSearchDropdown = true"
            @input="showSearchDropdown = true"
            @keydown="handleSearchKeydown"
          />
          <button type="button" class="wg-gps-btn" :disabled="locatingGps" title="ค้นหาพื้นที่ใกล้ตำแหน่งปัจจุบัน" @click="locateNearestDistrict">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" :class="{ 'wg-spin': locatingGps }">
              <path d="M12 21s-6-5.3-6-10a6 6 0 1 1 12 0c0 4.7-6 10-6 10z" /><circle cx="12" cy="11" r="2.2" />
            </svg>
            <span class="wg-hide-sm">{{ locatingGps ? 'กำลังหา...' : 'ใกล้ฉัน' }}</span>
          </button>

          <div v-if="showSearchDropdown && searchQuery.trim()" class="wg-search-dropdown">
            <template v-if="localSearchResults.length">
              <div class="wg-search-group-label">ฐานข้อมูลประเทศไทย</div>
              <button v-for="item in localSearchResults" :key="item.province + item.name" type="button" class="wg-search-item" @click="jumpToLocation(item.province, item.name)">
                <span class="wg-search-name">{{ item.name }}</span>
                <span class="wg-search-prov">จ.{{ item.province }}</span>
              </button>
            </template>

            <template v-if="onlineSearchResults.length">
              <div class="wg-search-group-label">ผลการค้นหาพิกัดทั่วไทย</div>
              <button v-for="(item, idx) in onlineSearchResults" :key="item.name + idx" type="button" class="wg-search-item" @click="jumpToLocation(item.province, item.name, item)">
                <span class="wg-search-name">{{ item.name }}</span>
                <span class="wg-search-prov">{{ item.admin1 }} (ใกล้ จ.{{ item.province }})</span>
              </button>
            </template>

            <div v-if="!localSearchResults.length && !onlineSearchResults.length" class="wg-search-empty">
              {{ searchingOnline ? 'กำลังค้นหาพิกัดทั่วไทย...' : `ไม่พบพื้นที่ที่ตรงกับ "${searchQuery}"` }}
            </div>
          </div>
        </div>

        <div class="wg-actions">
          <button type="button" class="wg-icon-btn" title="เล่นหน้าโหลด 2D Animation อีกครั้ง" aria-label="เล่นหน้าโหลดอีกครั้ง" @click="replayPreloader">▶</button>
          <button type="button" class="wg-icon-btn" :title="`เปลี่ยนเป็น °${unit === 'C' ? 'F' : 'C'}`" @click="toggleUnit">°{{ unit }}</button>
          <button type="button" class="wg-icon-btn" :title="isDark ? 'สลับเป็นโหมดสว่าง' : 'สลับเป็นโหมดมืด'" @click="toggleTheme">
            <svg v-if="isDark" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <circle cx="12" cy="12" r="4" /><path d="M12 2v2m0 16v2M4.93 4.93l1.41 1.41m11.32 11.32 1.41 1.41M2 12h2m16 0h2M4.93 19.07l1.41-1.41m11.32-11.32 1.41-1.41" stroke-linecap="round" />
            </svg>
            <svg v-else viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <path d="M21 12.79A9 9 0 1 1 11.21 3 7 7 0 0 0 21 12.79z" stroke-linejoin="round" />
            </svg>
          </button>
          <button type="button" class="wg-refresh-btn" :disabled="loadingProvince" title="อัปเดตข้อมูลล่าสุด" @click="refreshAll">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" :class="{ 'wg-spin': loadingProvince }">
              <path d="M21 12a9 9 0 1 1-2.64-6.36" stroke-linecap="round" /><path d="M21 3v6h-6" stroke-linecap="round" stroke-linejoin="round" />
            </svg>
            <span class="wg-hide-sm">รีเฟรช</span>
          </button>
        </div>
      </div>
    </header>

    <main class="wg-container wg-main">
      <div v-if="locationNotice" class="wg-notice">
        <span>{{ locationNotice }}</span>
        <button type="button" class="wg-notice-close" aria-label="ปิดการแจ้งเตือน" @click="locationNotice = ''">✕</button>
      </div>

      <!-- ======================== 6 REGIONS + 77 PROVINCES SELECTOR ======================== -->
      <section class="wg-geo-nav" aria-label="เลือกภูมิภาคและจังหวัดทั่วประเทศไทย">
        <div class="wg-regions-row">
          <button
            v-for="reg in regions"
            :key="reg.id"
            type="button"
            class="wg-region-tab"
            :class="{ 'is-active': reg.id === selectedRegionId }"
            @click="selectRegion(reg.id)"
          >
            <span class="wg-reg-name">{{ reg.name }}</span>
            <span class="wg-reg-meta">{{ reg.provinces.length }} จ.</span>
            <span v-if="regionAvgTempFor(reg) !== null" class="wg-reg-temp">{{ formatTemp(regionAvgTempFor(reg), 0) }}</span>
          </button>
        </div>

        <div class="wg-provinces-scroll">
          <button
            v-for="prov in regionProvinces"
            :key="prov"
            type="button"
            class="wg-prov-pill"
            :class="{ 'is-active': prov === selectedProvince }"
            @click="selectProvince(prov)"
          >
            <WeatherIcon v-if="allCapitalsWeather[prov]" :code="allCapitalsWeather[prov].weather_code" :is-day="allCapitalsWeather[prov].is_day" :size="20" />
            <span class="wg-prov-name">{{ prov }}</span>
            <span v-if="allCapitalsWeather[prov]" class="wg-prov-temp">{{ formatTemp(allCapitalsWeather[prov].temperature_2m, 0) }}</span>
          </button>
        </div>

        <div v-if="parsedPins.length" class="wg-pins-bar">
          <span class="wg-pins-label">★ ปักหมุดไว้:</span>
          <button
            v-for="pin in parsedPins"
            :key="pin.key"
            type="button"
            class="wg-pin-chip"
            :class="{ 'is-current': pin.province === selectedProvince && pin.district === selectedDistrictName }"
            @click="jumpToLocation(pin.province, pin.district)"
          >
            {{ pin.district }} <small>({{ pin.province }})</small>
          </button>
        </div>
      </section>

      <!-- ======================== 3D OBSERVATORY & HERO TELEMETRY ======================== -->
      <section id="observatory-stage" class="wg-observatory-grid">
        <div class="wg-stage-card">
          <div class="wg-stage-hud-top">
            <div class="wg-stage-title">
              <span class="wg-stage-kicker">3D TOPOGRAPHIC TELEMETRY</span>
              <span class="wg-stage-coords">
                {{ mapScope3D === 'thailand' ? 'ประเทศไทย (77 จังหวัด)' : `${currentRegion.name} · จ.${selectedProvince}` }}
                <template v-if="activeDistrict"> · {{ activeDistrict.lat.toFixed(2) }}°N {{ activeDistrict.lon.toFixed(2) }}°E</template>
              </span>
            </div>

            <div class="wg-stage-controls-top">
              <div class="wg-stage-modes" role="group" aria-label="ขอบเขต 3D">
                <button type="button" class="wg-mode-pill" :class="{ 'is-active': mapScope3D === 'region' }" @click="mapScope3D = 'region'">ระดับภาค</button>
                <button type="button" class="wg-mode-pill" :class="{ 'is-active': mapScope3D === 'thailand' }" @click="mapScope3D = 'thailand'">ทั้งไทย 77 จ.</button>
              </div>

              <div v-if="mapScope3D === 'region'" class="wg-stage-modes" role="group" aria-label="โหมดข้อมูล 3D">
                <button type="button" class="wg-mode-pill" :class="{ 'is-active': sceneMode3D === 'temp' }" @click="sceneMode3D = 'temp'">อุณหภูมิ</button>
                <button type="button" class="wg-mode-pill" :class="{ 'is-active': sceneMode3D === 'pm25' }" @click="sceneMode3D = 'pm25'">PM2.5</button>
                <button type="button" class="wg-mode-pill" :class="{ 'is-active': sceneMode3D === 'elev' }" @click="sceneMode3D = 'elev'">ความสูง</button>
              </div>
            </div>
          </div>

          <div
            ref="sceneStageRef"
            class="wg-canvas-stage"
            :class="{ 'is-grabbing': isDragging3D, 'is-pointing': !!hovered3D }"
            @pointerdown="on3DPointerDown"
            @pointermove="on3DPointerMove"
            @pointerup="on3DPointerUp"
            @pointercancel="on3DPointerUp"
            @pointerleave="on3DPointerLeave"
          >
            <canvas ref="webglCanvasRef" class="wg-canvas-webgl"></canvas>
            <canvas ref="hudCanvasRef" class="wg-canvas-hud"></canvas>
            <div v-if="!webglReady" class="wg-webgl-fallback">อุปกรณ์นี้ปิดใช้งาน WebGL2 — แสดงผลโหมดพิกัด 3D แบบลดรูป</div>
          </div>

          <div class="wg-stage-hud-bottom">
            <span class="wg-stage-hint">ลากเพื่อหมุน 3D · คลิกเสาแสงเพื่อ{{ mapScope3D === 'thailand' ? 'สลับจังหวัด' : 'เลือกอำเภอ' }}</span>
            <div class="wg-stage-cam-btns">
              <button type="button" class="wg-cam-btn" :class="{ 'is-active': autoOrbit3D }" @click="autoOrbit3D = !autoOrbit3D">{{ autoOrbit3D ? '⏸ หมุนอัตโนมัติ' : '▶ หมุนอัตโนมัติ' }}</button>
              <button type="button" class="wg-cam-btn" title="ซูมเข้า" @click="zoomCamera3D(-1.0)">＋</button>
              <button type="button" class="wg-cam-btn" title="ซูมออก" @click="zoomCamera3D(1.0)">－</button>
              <button type="button" class="wg-cam-btn" @click="overviewCamera3D">ภาพรวมทั้งไทย</button>
              <button type="button" class="wg-cam-btn" @click="resetCamera3D">รีเซ็ต</button>
            </div>
          </div>
        </div>

        <!-- RIGHT: 3D TILTED HERO TELEMETRY HUD -->
        <div v-if="loadingProvince" class="wg-skeleton wg-skel-hero"></div>
        <div v-else-if="provinceError" class="wg-error-box">
          <p class="wg-error-title">ไม่สามารถโหลดข้อมูลสภาพอากาศได้</p>
          <p class="wg-error-desc">{{ provinceError }}</p>
          <button type="button" class="wg-retry-btn" @click="refreshAll">ลองใหม่อีกครั้ง</button>
        </div>
        <div
          v-else-if="activeDistrict"
          class="wg-hero-glass wg-tilt-surface"
          :style="getTiltStyle('hero')"
          @mousemove="onTiltMove($event, 'hero', 4)"
          @mouseleave="onTiltLeave('hero')"
        >
          <div class="wg-hero-depth">
            <div class="wg-hero-top">
              <div>
                <div class="wg-hero-loc-row">
                  <span class="wg-hero-prov-badge">{{ currentRegion.name }} · จ.{{ selectedProvince }}</span>
                  <span v-if="activeDistrict.elevation !== null" class="wg-hero-elev">⛰️ {{ activeDistrict.elevation }} ม.</span>
                </div>
                <div class="wg-hero-title-row">
                  <h2 class="wg-hero-district">{{ activeDistrict.name }}</h2>
                  <select class="wg-hero-select" :value="selectedDistrictName" aria-label="เลือกพื้นที่ในจังหวัด" @change="selectDistrict($event.target.value)">
                    <option v-for="item in districtsWeather" :key="item.name" :value="item.name">{{ item.name }}</option>
                  </select>
                </div>
              </div>
              <button type="button" class="wg-pin-btn" :class="{ 'is-pinned': isPinned(selectedProvince, activeDistrict.name) }" @click="togglePin(selectedProvince, activeDistrict.name)">
                {{ isPinned(selectedProvince, activeDistrict.name) ? '★ ปักหมุดแล้ว' : '☆ ปักหมุด' }}
              </button>
            </div>

            <div class="wg-hero-main">
              <div class="wg-hero-temp-wrap wg-z-pop">
                <WeatherIcon :code="activeDistrict.weather_code" :is-day="activeDistrict.is_day" :size="72" />
                <div>
                  <div class="wg-hero-temp">{{ formatTemp(animatedTempC ?? activeDistrict.temperature_2m, 1) }}</div>
                  <div class="wg-hero-cond">{{ weatherText(activeDistrict.weather_code) }}</div>
                </div>
              </div>
              <div class="wg-hero-sub-temps">
                <span>รู้สึกเหมือน <strong>{{ formatTemp(activeDistrict.apparent_temperature, 1) }}</strong></span>
                <span>สูงสุด <strong>{{ formatTemp(activeDistrict.todayMax, 0) }}</strong> · ต่ำสุด <strong>{{ formatTemp(activeDistrict.todayMin, 0) }}</strong></span>
                <span v-if="lastUpdated" class="wg-hero-updated">อัปเดต {{ lastUpdated }} น.</span>
              </div>
            </div>

            <div class="wg-advice-banner"><span class="wg-advice-dot"></span><span>{{ getSmartAdvice(activeDistrict) }}</span></div>

            <div class="wg-metrics-grid">
              <div class="wg-metric-tile">
                <span class="wg-m-label">ความชื้นสัมพัทธ์</span>
                <strong class="wg-m-value">{{ activeDistrict.relative_humidity_2m }}%</strong>
                <span class="wg-m-sub">เมฆ {{ activeDistrict.cloud_cover }}%</span>
              </div>
              <div class="wg-metric-tile">
                <span class="wg-m-label">ลมและทิศทาง</span>
                <strong class="wg-m-value">
                  <svg class="wg-wind-arrow" viewBox="0 0 24 24" fill="currentColor" :style="{ transform: `rotate(${(activeDistrict.wind_direction_10m + 180) % 360}deg)` }"><path d="M12 2l5 16-5-3.5L7 18l5-16z" /></svg>
                  {{ Math.round(activeDistrict.wind_speed_10m) }} <small>กม./ชม.</small>
                </strong>
                <span class="wg-m-sub">ทิศ{{ windDirectionText(activeDistrict.wind_direction_10m) }}</span>
              </div>
              <div class="wg-metric-tile">
                <span class="wg-m-label">โอกาสฝนวันนี้</span>
                <strong class="wg-m-value">{{ activeDistrict.todayRainProb }}%</strong>
                <span class="wg-m-sub">สะสม {{ activeDistrict.precipitation }} มม.</span>
              </div>
              <div class="wg-metric-tile">
                <span class="wg-m-label">ดัชนี UV สูงสุด</span>
                <strong class="wg-m-value">{{ activeDistrict.todayUvMax.toFixed(1) }} <span class="wg-badge-dot" :style="{ backgroundColor: uvInfo(activeDistrict.todayUvMax).color }"></span></strong>
                <span class="wg-m-sub">ระดับ{{ uvInfo(activeDistrict.todayUvMax).label }}</span>
              </div>
              <div class="wg-metric-tile">
                <span class="wg-m-label">คุณภาพอากาศ (PM2.5)</span>
                <strong class="wg-m-value">{{ activeDistrict.pm2_5 !== null ? activeDistrict.pm2_5.toFixed(1) : '—' }} <small v-if="activeDistrict.pm2_5 !== null">µg/m³</small></strong>
                <span class="wg-m-sub"><span class="wg-badge-dot" :style="{ backgroundColor: aqiInfo(activeDistrict.pm2_5).color }"></span> {{ aqiInfo(activeDistrict.pm2_5).label }}</span>
              </div>
              <div class="wg-metric-tile">
                <span class="wg-m-label">ดวงอาทิตย์ &amp; ความกดฯ</span>
                <strong class="wg-m-value wg-m-sun">{{ activeDistrict.sunrise }} / {{ activeDistrict.sunset }}</strong>
                <span class="wg-m-sub">{{ activeDistrict.surface_pressure ?? '—' }} hPa</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- ======================== FORECAST BENTO (24H + 7D) ======================== -->
      <template v-if="!loadingProvince && !provinceError && activeDistrict">
        <section class="wg-forecast-bento">
          <div class="wg-glass-card">
            <div class="wg-fc-header">
              <h3>แนวโน้ม 24 ชั่วโมงข้างหน้า</h3>
              <div v-if="selectedHourPoint" class="wg-hour-pill">
                <strong>{{ selectedHourPoint.label }}</strong> · {{ formatTemp(selectedHourPoint.temp, 1) }} · ฝน {{ selectedHourPoint.rainProb }}% · ลม {{ Math.round(selectedHourPoint.wind) }} กม./ชม.
              </div>
            </div>
            <div v-if="loadingHourly && !hourlyForecast.length" class="wg-skeleton wg-skel-chart"></div>
            <div v-else-if="hourlyChartData.points.length" class="wg-chart-wrap">
              <svg class="wg-chart-svg" viewBox="0 0 640 164" preserveAspectRatio="none">
                <defs>
                  <linearGradient id="wgTempAreaGrad" x1="0" y1="0" x2="0" y2="1">
                    <stop offset="0%" stop-color="#38bdf8" stop-opacity="0.36" /><stop offset="100%" stop-color="#38bdf8" stop-opacity="0.02" />
                  </linearGradient>
                </defs>
                <path :d="hourlyChartData.areaPath" fill="url(#wgTempAreaGrad)" />
                <path :d="hourlyChartData.linePath" fill="none" stroke="#38bdf8" stroke-width="2.8" stroke-linecap="round" />
                <g v-for="pt in hourlyChartData.points" :key="pt.time" class="wg-chart-col" @mouseenter="selectedHourIdx = pt.index" @click="selectedHourIdx = pt.index">
                  <rect :x="pt.x - 28" y="0" width="56" height="164" fill="transparent" />
                  <line v-if="selectedHourIdx === pt.index" :x1="pt.x" :y1="pt.y" :x2="pt.x" y2="122" stroke="#38bdf8" stroke-dasharray="3 3" stroke-opacity="0.6" />
                  <circle :cx="pt.x" :cy="pt.y" :r="selectedHourIdx === pt.index ? 5.5 : 3.8" :fill="selectedHourIdx === pt.index ? '#38bdf8' : '#0f172a'" stroke="#38bdf8" stroke-width="2.2" />
                  <text :x="pt.x" :y="pt.y - 11" text-anchor="middle" class="wg-svg-temp">{{ formatTempNum(pt.temp, 0) }}°</text>
                  <text v-if="pt.rainProb > 0" :x="pt.x" y="137" text-anchor="middle" class="wg-svg-rain">💧{{ pt.rainProb }}%</text>
                  <text :x="pt.x" y="154" text-anchor="middle" class="wg-svg-time" :class="{ 'is-selected': selectedHourIdx === pt.index }">{{ pt.label }}</text>
                </g>
              </svg>
            </div>
            <div v-else class="wg-chart-empty">ไม่พบข้อมูลรายชั่วโมงในขณะนี้</div>
          </div>

          <div class="wg-glass-card">
            <div class="wg-fc-header">
              <h3>พยากรณ์ 7 วันล่วงหน้า</h3>
              <span class="wg-fc-sub">{{ activeDistrict.name }}</span>
            </div>
            <div class="wg-daily-list">
              <div v-for="(day, idx) in activeDistrict.daily" :key="day.date" class="wg-daily-row">
                <div class="wg-daily-day">
                  <strong>{{ formatDayLabel(day.date, idx).primary }}</strong>
                  <span>{{ formatDayLabel(day.date, idx).date }}</span>
                </div>
                <div class="wg-daily-cond">
                  <WeatherIcon :code="day.code" :is-day="1" :size="24" />
                  <span class="wg-daily-rain">{{ day.rainProb >= 15 ? `💧${day.rainProb}%` : '' }}</span>
                </div>
                <div class="wg-daily-temps">
                  <span class="wg-t-min">{{ formatTempNum(day.min, 0) }}°</span>
                  <div class="wg-range-track"><div class="wg-range-fill" :style="dayBarStyle(day)"></div></div>
                  <span class="wg-t-max">{{ formatTempNum(day.max, 0) }}°</span>
                </div>
              </div>
            </div>
          </div>
        </section>

        <!-- ======================== PROVINCE HIGHLIGHTS ======================== -->
        <section v-if="provinceStats" class="wg-stats-grid" aria-label="สรุปภาพรวมจังหวัด">
          <div class="wg-stat-card wg-tilt-surface" :style="getTiltStyle('stat0')" @mousemove="onTiltMove($event, 'stat0', 6)" @mouseleave="onTiltLeave('stat0')">
            <span class="wg-stat-label">อุณหภูมิเฉลี่ย จ.{{ selectedProvince }}</span>
            <strong class="wg-stat-val">{{ formatTemp(provinceStats.avgTemp, 1) }}</strong>
            <span class="wg-stat-sub">จากจุดตรวจวัด {{ districtsWeather.length }} แห่ง</span>
          </div>
          <button type="button" class="wg-stat-card is-clickable wg-tilt-surface" :style="getTiltStyle('stat1')" @mousemove="onTiltMove($event, 'stat1', 6)" @mouseleave="onTiltLeave('stat1')" @click="selectDistrict(provinceStats.coolest.name, { scrollToHero: true })">
            <span class="wg-stat-label">เย็นที่สุดในจังหวัด</span>
            <strong class="wg-stat-val wg-cool">{{ formatTemp(provinceStats.coolest.temperature_2m, 1) }}</strong>
            <span class="wg-stat-sub">{{ provinceStats.coolest.name }} →</span>
          </button>
          <button type="button" class="wg-stat-card is-clickable wg-tilt-surface" :style="getTiltStyle('stat2')" @mousemove="onTiltMove($event, 'stat2', 6)" @mouseleave="onTiltLeave('stat2')" @click="selectDistrict(provinceStats.warmest.name, { scrollToHero: true })">
            <span class="wg-stat-label">อุ่น/ร้อนที่สุดในจังหวัด</span>
            <strong class="wg-stat-val wg-warm">{{ formatTemp(provinceStats.warmest.temperature_2m, 1) }}</strong>
            <span class="wg-stat-sub">{{ provinceStats.warmest.name }} →</span>
          </button>
          <button v-if="provinceStats.highestPm" type="button" class="wg-stat-card is-clickable wg-tilt-surface" :style="getTiltStyle('stat3')" @mousemove="onTiltMove($event, 'stat3', 6)" @mouseleave="onTiltLeave('stat3')" @click="selectDistrict(provinceStats.highestPm.name, { scrollToHero: true })">
            <span class="wg-stat-label">ฝุ่น PM2.5 สูงสุด</span>
            <strong class="wg-stat-val">{{ provinceStats.highestPm.pm2_5.toFixed(1) }} <small>µg/m³</small></strong>
            <span class="wg-stat-sub"><span class="wg-badge-dot" :style="{ backgroundColor: aqiInfo(provinceStats.highestPm.pm2_5).color }"></span> {{ provinceStats.highestPm.name }} ({{ aqiInfo(provinceStats.highestPm.pm2_5).label }})</span>
          </button>
          <div v-else class="wg-stat-card">
            <span class="wg-stat-label">คุณภาพอากาศเฉลี่ย</span>
            <strong class="wg-stat-val">—</strong>
            <span class="wg-stat-sub">ไม่มีข้อมูลฝุ่นในขณะนี้</span>
          </div>
        </section>

        <!-- ======================== ALL DISTRICTS EXPLORER ======================== -->
        <section class="wg-districts-section">
          <div class="wg-toolbar">
            <div class="wg-toolbar-title">
              <h2>พื้นที่ตรวจวัดใน จ.{{ selectedProvince }}</h2>
              <span class="wg-count-badge">{{ filteredDistricts.length }} / {{ districtsWeather.length }} แห่ง</span>
            </div>

            <div class="wg-toolbar-controls">
              <div class="wg-filter-chips">
                <button type="button" class="wg-chip" :class="{ 'is-active': filterMode === 'all' }" @click="filterMode = 'all'">ทั้งหมด</button>
                <button type="button" class="wg-chip" :class="{ 'is-active': filterMode === 'pinned' }" @click="filterMode = 'pinned'">★ ปักหมุด</button>
                <button type="button" class="wg-chip" :class="{ 'is-active': filterMode === 'rain' }" @click="filterMode = 'rain'">มีโอกาสฝน</button>
                <button type="button" class="wg-chip" :class="{ 'is-active': filterMode === 'aqi' }" @click="filterMode = 'aqi'">PM2.5 &gt; 25</button>
              </div>
              <div class="wg-sort-view">
                <select v-model="sortMode" class="wg-sort-select" aria-label="เรียงลำดับพื้นที่">
                  <option value="default">เรียงตามพื้นที่</option>
                  <option value="temp-asc">อุณหภูมิ: ต่ำ → สูง</option>
                  <option value="temp-desc">อุณหภูมิ: สูง → ต่ำ</option>
                  <option value="humidity-desc">ความชื้น: สูง → ต่ำ</option>
                  <option value="pm25-desc">PM2.5: สูง → ต่ำ</option>
                </select>
                <div class="wg-view-toggle" role="group" aria-label="สลับมุมมอง">
                  <button type="button" class="wg-view-btn" :class="{ 'is-active': viewMode === 'grid' }" @click="setViewMode('grid')">การ์ด</button>
                  <button type="button" class="wg-view-btn" :class="{ 'is-active': viewMode === 'table' }" @click="setViewMode('table')">ตาราง</button>
                </div>
              </div>
            </div>
          </div>

          <div v-if="!filteredDistricts.length" class="wg-empty-filter">
            <p>ไม่พบพื้นที่ที่ตรงกับเงื่อนไขที่เลือก</p>
            <button type="button" class="wg-chip is-active" @click="filterMode = 'all'">แสดงทั้งหมด</button>
          </div>

          <div v-else-if="viewMode === 'grid'" class="wg-district-grid">
            <article
              v-for="item in filteredDistricts"
              :key="item.name"
              class="wg-district-card wg-tilt-surface"
              :class="{ 'is-selected': item.name === selectedDistrictName }"
              :style="getTiltStyle('dc-' + item.name)"
              @mousemove="onTiltMove($event, 'dc-' + item.name, 5)"
              @mouseleave="onTiltLeave('dc-' + item.name)"
              @click="selectDistrict(item.name, { scrollToHero: true })"
            >
              <div class="wg-dc-top">
                <div>
                  <h3 class="wg-dc-name">{{ item.name }}</h3>
                  <span class="wg-dc-cond">{{ weatherText(item.weather_code) }}</span>
                </div>
                <button type="button" class="wg-dc-star" :class="{ 'is-pinned': isPinned(item.province, item.name) }" @click.stop="togglePin(item.province, item.name)">
                  {{ isPinned(item.province, item.name) ? '★' : '☆' }}
                </button>
              </div>
              <div class="wg-dc-mid">
                <WeatherIcon :code="item.weather_code" :is-day="item.is_day" :size="44" />
                <div class="wg-dc-temp-block">
                  <span class="wg-dc-temp">{{ formatTemp(item.temperature_2m, 1) }}</span>
                  <span class="wg-dc-hl">↑{{ formatTempNum(item.todayMax, 0) }}° ↓{{ formatTempNum(item.todayMin, 0) }}°</span>
                </div>
              </div>
              <div class="wg-dc-meta">
                <span>💧 {{ item.relative_humidity_2m }}%</span>
                <span>💨 {{ Math.round(item.wind_speed_10m) }} กม./ชม.</span>
                <span><span class="wg-badge-dot" :style="{ backgroundColor: aqiInfo(item.pm2_5).color }"></span> {{ item.pm2_5 !== null ? `PM ${item.pm2_5.toFixed(0)}` : 'PM —' }}</span>
              </div>
            </article>
          </div>

          <div v-else class="wg-table-wrap">
            <table class="wg-table">
              <thead>
                <tr>
                  <th class="wg-col-sticky">พื้นที่</th>
                  <th>สภาพอากาศ</th>
                  <th>อุณหภูมิ</th>
                  <th>ต่ำสุด / สูงสุด</th>
                  <th>ความชื้น</th>
                  <th>ลม</th>
                  <th>โอกาสฝน</th>
                  <th>PM2.5</th>
                  <th>ปักหมุด</th>
                </tr>
              </thead>
              <tbody>
                <tr v-for="item in filteredDistricts" :key="item.name" :class="{ 'is-selected': item.name === selectedDistrictName }" @click="selectDistrict(item.name, { scrollToHero: true })">
                  <td class="wg-col-sticky wg-td-name">{{ item.name }}</td>
                  <td><div class="wg-td-cond"><WeatherIcon :code="item.weather_code" :is-day="item.is_day" :size="24" /><span>{{ weatherText(item.weather_code) }}</span></div></td>
                  <td class="wg-td-temp">{{ formatTemp(item.temperature_2m, 1) }}</td>
                  <td>{{ formatTempNum(item.todayMin, 0) }}° / {{ formatTempNum(item.todayMax, 0) }}°</td>
                  <td>{{ item.relative_humidity_2m }}%</td>
                  <td>{{ Math.round(item.wind_speed_10m) }} กม./ชม.</td>
                  <td>{{ item.todayRainProb }}%</td>
                  <td><span class="wg-td-aqi"><span class="wg-badge-dot" :style="{ backgroundColor: aqiInfo(item.pm2_5).color }"></span> {{ item.pm2_5 !== null ? `${item.pm2_5.toFixed(1)} µg/m³` : '—' }}</span></td>
                  <td><button type="button" class="wg-dc-star" :class="{ 'is-pinned': isPinned(item.province, item.name) }" @click.stop="togglePin(item.province, item.name)">{{ isPinned(item.province, item.name) ? '★' : '☆' }}</button></td>
                </tr>
              </tbody>
            </table>
          </div>
        </section>
      </template>
    </main>

    <footer class="wg-footer">
      <div class="wg-container wg-footer-inner">
        <span>WeatherGram Thailand 3D · ครอบคลุมครบ 6 ภูมิภาค 77 จังหวัด</span>
        <span>ข้อมูลโดย <a href="https://open-meteo.com/" target="_blank" rel="noopener noreferrer">Open-Meteo</a><template v-if="lastUpdated"> · อัปเดตล่าสุด {{ lastUpdated }} น.</template></span>
      </div>
    </footer>
  </div>
</template>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=IBM+Plex+Sans+Thai:wght@400;500;600;700&family=Space+Grotesk:wght@500;700&display=swap');

.wg-shell {
  --bg-page: #edf3f9;
  --bg-surface: rgba(255, 255, 255, 0.78);
  --bg-surface-strong: rgba(255, 255, 255, 0.92);
  --bg-surface-soft: rgba(241, 245, 249, 0.76);
  --border-subtle: rgba(15, 23, 42, 0.1);
  --text-main: #0f172a;
  --text-muted: #334155;
  --text-soft: #64748b;
  --accent: #0284c7;
  --accent-soft: rgba(2, 132, 199, 0.12);
  --shadow-sm: 0 2px 10px rgba(15, 23, 42, 0.05);
  --shadow-md: 0 18px 42px -12px rgba(15, 23, 42, 0.14);
  --amb-1: rgba(56, 189, 248, 0.25);
  --amb-2: rgba(59, 130, 246, 0.18);

  position: relative;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  background: var(--bg-page);
  color: var(--text-main);
  font-family: 'IBM Plex Sans Thai', 'Space Grotesk', system-ui, -apple-system, sans-serif;
  font-variant-numeric: tabular-nums;
  line-height: 1.5;
  overflow-x: clip;
  transition: background-color 0.35s ease, color 0.35s ease;
}

.wg-shell.wg-dark {
  --bg-page: #050a14;
  --bg-surface: rgba(13, 21, 38, 0.74);
  --bg-surface-strong: rgba(16, 26, 46, 0.92);
  --bg-surface-soft: rgba(24, 36, 62, 0.7);
  --border-subtle: rgba(148, 163, 184, 0.16);
  --text-main: #f1f5f9;
  --text-muted: #cbd5e1;
  --text-soft: #94a3b8;
  --accent: #38bdf8;
  --accent-soft: rgba(56, 189, 248, 0.15);
  --shadow-sm: 0 4px 16px rgba(0, 0, 0, 0.35);
  --shadow-md: 0 22px 50px -12px rgba(0, 0, 0, 0.65);
}

.wg-shell *, .wg-shell *::before, .wg-shell *::after { box-sizing: border-box; }

/* ---------------- 2D PRELOADER GATE ---------------- */
.wg-preloader {
  position: fixed;
  inset: 0;
  z-index: 9999;
  overflow: hidden;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  color: #f8fafc;
}

.wg-curtain {
  position: absolute;
  left: 0;
  right: 0;
  height: 50%;
  background: #030712;
  transition: transform 0.68s cubic-bezier(0.77, 0, 0.175, 1);
  z-index: 1;
}
.wg-curtain-top { top: 0; border-bottom: 1px solid rgba(56, 189, 248, 0.25); }
.wg-curtain-bot { bottom: 0; border-top: 1px solid rgba(56, 189, 248, 0.25); }
.wg-preloader.is-exiting .wg-curtain-top { transform: translateY(-102%); }
.wg-preloader.is-exiting .wg-curtain-bot { transform: translateY(102%); }

.wg-preloader-canvas {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  z-index: 2;
  transition: opacity 0.45s ease;
}
.wg-preloader.is-exiting .wg-preloader-canvas { opacity: 0; }

.wg-preloader-hud {
  position: relative;
  z-index: 3;
  height: 100%;
  padding: 24px 28px;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  pointer-events: none;
  transition: opacity 0.35s ease, transform 0.4s ease;
}
.wg-preloader.is-exiting .wg-preloader-hud { opacity: 0; transform: scale(1.04); }

.wg-pre-top {
  display: flex;
  align-items: center;
  justify-content: space-between;
  font-family: 'Space Grotesk', sans-serif;
  font-size: 12px;
  letter-spacing: 0.14em;
  color: #94a3b8;
}
.wg-pre-brand { display: flex; align-items: center; gap: 9px; color: #e2e8f0; font-weight: 700; }
.wg-pre-dot { width: 8px; height: 8px; border-radius: 50%; background: #38bdf8; box-shadow: 0 0 12px #38bdf8; animation: wgPulse 1.3s infinite; }

.wg-pre-center-mark {
  align-self: center;
  text-align: center;
  margin-top: auto;
  margin-bottom: 24px;
  width: min(460px, 90vw);
  background: rgba(3, 7, 18, 0.52);
  backdrop-filter: blur(8px);
  border: 1px solid rgba(56, 189, 248, 0.22);
  border-radius: 18px;
  padding: 16px 22px;
}
.wg-pre-pct { font-family: 'Space Grotesk', sans-serif; line-height: 1; }
.wg-pre-num { font-size: clamp(44px, 7vw, 68px); font-weight: 700; letter-spacing: -0.04em; color: #ffffff; }
.wg-pre-unit { font-size: 20px; color: #38bdf8; margin-left: 4px; font-weight: 700; }
.wg-pre-status { margin: 8px 0 12px; font-family: 'Space Grotesk', sans-serif; font-size: 11px; letter-spacing: 0.16em; color: #7dd3fc; }
.wg-pre-bar { width: 100%; height: 4px; border-radius: 999px; background: rgba(148, 163, 184, 0.2); overflow: hidden; }
.wg-pre-bar-fill { height: 100%; background: linear-gradient(90deg, #0284c7, #38bdf8, #fbbf24); transition: width 0.12s linear; }

.wg-pre-bottom {
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 12px;
}
.wg-pre-regions { display: flex; flex-wrap: wrap; gap: 6px; }
.wg-pre-reg-chip {
  font-size: 11.5px;
  padding: 4px 10px;
  border-radius: 999px;
  border: 1px solid rgba(148, 163, 184, 0.22);
  background: rgba(15, 23, 42, 0.65);
  color: #64748b;
  transition: all 0.28s ease;
}
.wg-pre-reg-chip em { font-style: normal; font-family: 'Space Grotesk', sans-serif; margin-right: 4px; opacity: 0.7; }
.wg-pre-reg-chip.is-locked {
  border-color: #38bdf8;
  color: #f8fafc;
  background: rgba(2, 132, 199, 0.28);
  box-shadow: 0 0 14px rgba(56, 189, 248, 0.25);
}

.wg-skip-btn {
  pointer-events: auto;
  border: 1px solid rgba(148, 163, 184, 0.35);
  background: rgba(15, 23, 42, 0.75);
  color: #e2e8f0;
  border-radius: 999px;
  padding: 7px 16px;
  font: inherit;
  font-size: 12.5px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s ease;
}
.wg-skip-btn:hover { border-color: #38bdf8; color: #38bdf8; }

/* ---------------- AMBIENT BACKDROP & LAYOUT ---------------- */
.wg-ambient-bg {
  position: fixed;
  inset: 0;
  pointer-events: none;
  z-index: 0;
  background:
    radial-gradient(60% 45% at 18% 8%, var(--amb-1), transparent 70%),
    radial-gradient(50% 45% at 86% 18%, var(--amb-2), transparent 70%);
  transition: background 1s ease;
}
.amb-clear { --amb-1: rgba(56, 189, 248, 0.28); --amb-2: rgba(251, 191, 36, 0.16); }
.amb-partly { --amb-1: rgba(56, 189, 248, 0.24); --amb-2: rgba(99, 102, 241, 0.16); }
.amb-cloudy { --amb-1: rgba(148, 163, 184, 0.24); --amb-2: rgba(71, 85, 105, 0.18); }
.amb-rain { --amb-1: rgba(14, 165, 233, 0.24); --amb-2: rgba(20, 184, 166, 0.2); }
.amb-thunder { --amb-1: rgba(99, 102, 241, 0.28); --amb-2: rgba(168, 85, 247, 0.2); }
.amb-night { --amb-1: rgba(30, 58, 138, 0.34); --amb-2: rgba(79, 70, 229, 0.2); }

.wg-container { position: relative; z-index: 2; width: 100%; max-width: 1280px; margin: 0 auto; padding-left: 20px; padding-right: 20px; }

/* ---------------- HEADER ---------------- */
.wg-header {
  position: sticky;
  top: 0;
  z-index: 50;
  background: color-mix(in srgb, var(--bg-surface-strong) 84%, transparent);
  backdrop-filter: blur(18px);
  border-bottom: 1px solid var(--border-subtle);
}
.wg-header-inner { display: flex; align-items: center; justify-content: space-between; gap: 16px; padding-top: 11px; padding-bottom: 11px; }
.wg-brand { display: flex; align-items: center; gap: 11px; flex-shrink: 0; }
.wg-logo { width: 40px; height: 40px; border-radius: 12px; background: var(--accent-soft); border: 1px solid color-mix(in srgb, var(--accent) 30%, transparent); display: flex; align-items: center; justify-content: center; }
.wg-brand-top { display: flex; align-items: center; gap: 8px; }
.wg-brand-title { margin: 0; font-family: 'Space Grotesk', 'IBM Plex Sans Thai', sans-serif; font-size: 17px; font-weight: 700; letter-spacing: 0.04em; line-height: 1.2; }
.wg-live-badge { display: inline-flex; align-items: center; gap: 5px; font-size: 10px; font-weight: 700; letter-spacing: 0.06em; padding: 2px 7px; border-radius: 999px; background: var(--accent-soft); color: var(--accent); }
.wg-live-dot { width: 6px; height: 6px; border-radius: 50%; background: #22c55e; box-shadow: 0 0 8px #22c55e; animation: wgPulse 1.8s infinite; }
.wg-brand-sub { margin: 1px 0 0; font-size: 11.5px; color: var(--text-soft); }

.wg-search-box { position: relative; flex: 1; max-width: 480px; display: flex; align-items: center; background: var(--bg-surface-soft); border: 1px solid var(--border-subtle); border-radius: 12px; padding: 4px 6px 4px 12px; transition: border-color 0.2s ease, box-shadow 0.2s ease; }
.wg-search-box:focus-within { border-color: var(--accent); box-shadow: 0 0 0 3px var(--accent-soft); }
.wg-search-icon { width: 17px; height: 17px; color: var(--text-soft); flex-shrink: 0; }
.wg-search-input { width: 100%; border: none; outline: none; background: transparent; color: var(--text-main); font: inherit; font-size: 13.5px; padding: 6px 10px; }
.wg-search-input::placeholder { color: var(--text-soft); }

.wg-gps-btn { display: inline-flex; align-items: center; gap: 5px; background: var(--bg-surface); color: var(--text-muted); border: 1px solid var(--border-subtle); border-radius: 8px; padding: 6px 10px; font: inherit; font-size: 12.5px; font-weight: 500; cursor: pointer; flex-shrink: 0; transition: all 0.2s ease; }
.wg-gps-btn svg { width: 15px; height: 15px; }
.wg-gps-btn:hover:not(:disabled) { color: var(--accent); border-color: var(--accent); }

.wg-search-dropdown { position: absolute; top: calc(100% + 8px); left: 0; right: 0; background: var(--bg-surface-strong); backdrop-filter: blur(16px); border: 1px solid var(--border-subtle); border-radius: 14px; box-shadow: var(--shadow-md); max-height: 320px; overflow-y: auto; padding: 6px; z-index: 60; }
.wg-search-group-label { font-size: 11px; font-weight: 700; color: var(--text-soft); padding: 6px 12px 3px; }
.wg-search-item { width: 100%; display: flex; justify-content: space-between; align-items: center; border: none; background: transparent; color: var(--text-main); font: inherit; font-size: 13.5px; padding: 8px 12px; border-radius: 9px; cursor: pointer; text-align: left; }
.wg-search-item:hover { background: var(--accent-soft); }
.wg-search-prov { font-size: 12px; color: var(--text-soft); }
.wg-search-empty { padding: 14px; text-align: center; font-size: 13px; color: var(--text-soft); }

.wg-actions { display: flex; align-items: center; gap: 7px; flex-shrink: 0; }
.wg-icon-btn, .wg-refresh-btn { display: inline-flex; align-items: center; justify-content: center; gap: 6px; height: 38px; border-radius: 10px; border: 1px solid var(--border-subtle); background: var(--bg-surface-soft); color: var(--text-main); font: inherit; font-size: 13.5px; font-weight: 600; cursor: pointer; transition: all 0.2s ease; }
.wg-icon-btn { width: 38px; }
.wg-icon-btn svg, .wg-refresh-btn svg { width: 18px; height: 18px; }
.wg-refresh-btn { padding: 0 14px; background: var(--accent); border-color: var(--accent); color: #ffffff; }
.wg-icon-btn:hover { border-color: var(--accent); color: var(--accent); }
.wg-refresh-btn:hover:not(:disabled) { filter: brightness(1.08); }
.wg-refresh-btn:disabled { opacity: 0.65; cursor: wait; }

/* ---------------- MAIN & REGIONS / PROVINCES ---------------- */
.wg-main { flex: 1; padding-top: 16px; padding-bottom: 48px; display: flex; flex-direction: column; gap: 18px; }
.wg-notice { display: flex; align-items: center; justify-content: space-between; gap: 12px; background: var(--accent-soft); border: 1px solid color-mix(in srgb, var(--accent) 35%, transparent); border-radius: 12px; padding: 10px 14px; font-size: 13.5px; }
.wg-notice-close { border: none; background: transparent; color: var(--text-muted); cursor: pointer; font-size: 14px; }

.wg-geo-nav { display: flex; flex-direction: column; gap: 10px; }
.wg-regions-row { display: flex; flex-wrap: wrap; gap: 8px; }
.wg-region-tab {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 8px 14px;
  border-radius: 12px;
  border: 1px solid var(--border-subtle);
  background: var(--bg-surface);
  backdrop-filter: blur(12px);
  color: var(--text-muted);
  font: inherit;
  font-size: 13.5px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s ease;
}
.wg-region-tab:hover { border-color: var(--accent); color: var(--text-main); }
.wg-region-tab.is-active {
  background: linear-gradient(135deg, var(--accent), color-mix(in srgb, var(--accent) 70%, #6366f1));
  border-color: transparent;
  color: #ffffff;
  box-shadow: 0 8px 22px -6px color-mix(in srgb, var(--accent) 55%, transparent);
}
.wg-reg-meta { font-size: 11.5px; opacity: 0.78; font-weight: 500; }
.wg-reg-temp { font-family: 'Space Grotesk', sans-serif; font-size: 12.5px; padding: 1px 7px; border-radius: 999px; background: rgba(255, 255, 255, 0.16); }

.wg-provinces-scroll { display: flex; gap: 8px; overflow-x: auto; padding-bottom: 4px; scrollbar-width: thin; }
.wg-prov-pill {
  display: inline-flex; align-items: center; gap: 7px; padding: 7px 12px; border-radius: 999px;
  border: 1px solid var(--border-subtle); background: var(--bg-surface); backdrop-filter: blur(12px);
  color: var(--text-muted); font: inherit; font-size: 13px; font-weight: 500; white-space: nowrap; cursor: pointer;
  box-shadow: var(--shadow-sm); transition: all 0.2s ease;
}
.wg-prov-pill:hover { border-color: var(--accent); color: var(--text-main); transform: translateY(-1px); }
.wg-prov-pill.is-active { background: var(--accent); border-color: var(--accent); color: #ffffff; font-weight: 600; }
.wg-prov-temp { font-size: 12px; opacity: 0.9; }

.wg-pins-bar { display: flex; align-items: center; flex-wrap: wrap; gap: 8px; }
.wg-pins-label { font-size: 12.5px; font-weight: 600; color: var(--text-soft); }
.wg-pin-chip { border: 1px solid var(--border-subtle); background: var(--bg-surface); color: var(--text-muted); border-radius: 999px; padding: 4px 11px; font: inherit; font-size: 12.5px; cursor: pointer; transition: all 0.18s ease; }
.wg-pin-chip:hover, .wg-pin-chip.is-current { border-color: var(--accent); color: var(--accent); background: var(--accent-soft); }

/* ---------------- 3D OBSERVATORY STAGE & HERO ---------------- */
.wg-observatory-grid { display: grid; grid-template-columns: minmax(0, 1.25fr) minmax(0, 1fr); gap: 18px; align-items: stretch; }
.wg-stage-card { position: relative; display: flex; flex-direction: column; border-radius: 24px; border: 1px solid var(--border-subtle); background: var(--bg-surface); backdrop-filter: blur(18px); box-shadow: var(--shadow-md); overflow: hidden; min-height: 465px; }
.wg-stage-hud-top { display: flex; align-items: center; justify-content: space-between; flex-wrap: wrap; gap: 10px; padding: 14px 18px 8px; z-index: 4; }
.wg-stage-title { display: flex; flex-direction: column; }
.wg-stage-kicker { font-family: 'Space Grotesk', sans-serif; font-size: 10.5px; font-weight: 700; letter-spacing: 0.12em; color: var(--accent); }
.wg-stage-coords { font-size: 13px; font-weight: 600; color: var(--text-main); }
.wg-stage-controls-top { display: flex; flex-wrap: wrap; gap: 6px; }
.wg-stage-modes { display: inline-flex; background: var(--bg-surface-soft); border: 1px solid var(--border-subtle); border-radius: 999px; padding: 3px; gap: 2px; }
.wg-mode-pill { border: none; background: transparent; color: var(--text-soft); font: inherit; font-size: 12px; font-weight: 600; padding: 4px 10px; border-radius: 999px; cursor: pointer; transition: all 0.2s ease; }
.wg-mode-pill.is-active { background: var(--accent); color: #ffffff; }

.wg-canvas-stage { position: relative; flex: 1; min-height: 360px; cursor: grab; touch-action: none; user-select: none; }
.wg-canvas-stage.is-grabbing { cursor: grabbing; }
.wg-canvas-stage.is-pointing { cursor: pointer; }
.wg-canvas-webgl, .wg-canvas-hud { position: absolute; inset: 0; width: 100%; height: 100%; display: block; }
.wg-canvas-hud { pointer-events: none; }
.wg-webgl-fallback { position: absolute; top: 12px; left: 14px; font-size: 11.5px; padding: 4px 10px; border-radius: 999px; background: var(--bg-surface-strong); color: var(--text-soft); }

.wg-stage-hud-bottom { display: flex; align-items: center; justify-content: space-between; flex-wrap: wrap; gap: 8px; padding: 8px 18px 14px; z-index: 4; }
.wg-stage-hint { font-size: 12px; color: var(--text-soft); }
.wg-stage-cam-btns { display: flex; align-items: center; flex-wrap: wrap; gap: 5px; }
.wg-cam-btn { border: 1px solid var(--border-subtle); background: var(--bg-surface-soft); color: var(--text-muted); font: inherit; font-size: 11.5px; font-weight: 600; padding: 4px 9px; border-radius: 8px; cursor: pointer; transition: all 0.18s ease; }
.wg-cam-btn:hover, .wg-cam-btn.is-active { border-color: var(--accent); color: var(--accent); background: var(--accent-soft); }

/* ---------------- 3D TILT & HERO GLASS ---------------- */
.wg-tilt-surface { position: relative; transform-style: preserve-3d; transition: transform 0.24s cubic-bezier(0.22, 1, 0.36, 1), border-color 0.2s ease, box-shadow 0.2s ease; will-change: transform; }
.wg-tilt-surface::after { content: ''; position: absolute; inset: 0; border-radius: inherit; pointer-events: none; opacity: 0; background: radial-gradient(380px circle at var(--gx, 50%) var(--gy, 50%), rgba(255, 255, 255, 0.16), transparent 65%); transition: opacity 0.25s ease; }
.wg-tilt-surface:hover::after { opacity: 1; }

.wg-hero-glass { border-radius: 24px; padding: 22px; background: var(--bg-surface); backdrop-filter: blur(20px); border: 1px solid var(--border-subtle); box-shadow: var(--shadow-md); display: flex; flex-direction: column; }
.wg-hero-depth { transform-style: preserve-3d; display: flex; flex-direction: column; justify-content: space-between; gap: 16px; height: 100%; }
.wg-z-pop { transform: translateZ(24px); }
.wg-hero-top { display: flex; justify-content: space-between; align-items: flex-start; gap: 12px; }
.wg-hero-loc-row { display: flex; align-items: center; gap: 8px; margin-bottom: 4px; }
.wg-hero-prov-badge, .wg-hero-elev { font-size: 12px; padding: 2px 9px; border-radius: 999px; background: var(--accent-soft); color: var(--accent); font-weight: 600; }
.wg-hero-elev { background: var(--bg-surface-soft); color: var(--text-muted); }
.wg-hero-title-row { display: flex; align-items: center; flex-wrap: wrap; gap: 10px; }
.wg-hero-district { margin: 0; font-size: 25px; font-weight: 700; line-height: 1.2; }
.wg-hero-select { border: 1px solid var(--border-subtle); background: var(--bg-surface-soft); color: var(--text-main); border-radius: 8px; padding: 4px 8px; font: inherit; font-size: 13px; cursor: pointer; }
.wg-pin-btn { border: 1px solid var(--border-subtle); background: var(--bg-surface-soft); color: var(--text-muted); border-radius: 999px; padding: 6px 12px; font: inherit; font-size: 12.5px; font-weight: 600; cursor: pointer; white-space: nowrap; transition: all 0.2s ease; }
.wg-pin-btn.is-pinned { background: rgba(245, 158, 11, 0.16); border-color: #f59e0b; color: #f59e0b; }

.wg-hero-main { display: flex; align-items: center; justify-content: space-between; flex-wrap: wrap; gap: 14px; }
.wg-hero-temp-wrap { display: flex; align-items: center; gap: 14px; }
.wg-hero-temp { font-family: 'Space Grotesk', 'IBM Plex Sans Thai', sans-serif; font-size: 48px; font-weight: 700; line-height: 1; letter-spacing: -0.03em; }
.wg-hero-cond { font-size: 16px; font-weight: 500; margin-top: 4px; color: var(--text-muted); }
.wg-hero-sub-temps { display: flex; flex-direction: column; align-items: flex-end; gap: 3px; font-size: 13.5px; color: var(--text-muted); }
.wg-hero-updated { font-size: 11.5px; color: var(--text-soft); }

.wg-advice-banner { display: flex; align-items: center; gap: 9px; background: var(--bg-surface-soft); border: 1px solid var(--border-subtle); border-radius: 12px; padding: 9px 13px; font-size: 13px; }
.wg-advice-dot { width: 8px; height: 8px; border-radius: 50%; background: #fbbf24; box-shadow: 0 0 8px #fbbf24; flex-shrink: 0; }

.wg-metrics-grid { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 10px; }
.wg-metric-tile { background: var(--bg-surface-soft); border: 1px solid var(--border-subtle); border-radius: 14px; padding: 10px 12px; display: flex; flex-direction: column; gap: 2px; }
.wg-m-label { font-size: 11.5px; color: var(--text-soft); }
.wg-m-value { font-size: 16.5px; font-weight: 700; display: inline-flex; align-items: center; gap: 5px; }
.wg-m-value small { font-size: 11.5px; font-weight: 500; color: var(--text-soft); }
.wg-m-sun { font-size: 14px; }
.wg-m-sub { font-size: 11.5px; color: var(--text-muted); display: inline-flex; align-items: center; gap: 5px; }
.wg-wind-arrow { width: 14px; height: 14px; color: var(--accent); transition: transform 0.3s ease; }
.wg-badge-dot { width: 8px; height: 8px; border-radius: 50%; display: inline-block; flex-shrink: 0; }

/* ---------------- FORECAST BENTO ---------------- */
.wg-forecast-bento { display: grid; grid-template-columns: minmax(0, 1.15fr) minmax(0, 1fr); gap: 18px; }
.wg-glass-card { background: var(--bg-surface); backdrop-filter: blur(18px); border: 1px solid var(--border-subtle); border-radius: 22px; padding: 20px; box-shadow: var(--shadow-sm); display: flex; flex-direction: column; gap: 12px; }
.wg-fc-header { display: flex; align-items: center; justify-content: space-between; flex-wrap: wrap; gap: 8px; }
.wg-fc-header h3 { margin: 0; font-size: 15.5px; font-weight: 700; }
.wg-fc-sub { font-size: 12.5px; color: var(--text-soft); }
.wg-hour-pill { font-size: 12px; background: var(--accent-soft); color: var(--accent); padding: 3px 10px; border-radius: 999px; }

.wg-chart-wrap { width: 100%; overflow-x: auto; }

/* แทนที่ .wg-chart-svg เดิม (ลบ min-width: 480px ออก กราฟจะได้ย่อพอดีจอไม่ล้น) */
.wg-chart-svg {
  width: 100%;
  height: auto;
  max-height: 175px;
  display: block;
}

/* ปรับ Scrollbar ของตารางและ dropdown ให้กลืนไปกับธีม ไม่ขาวจ้า */
.wg-table-wrap,
.wg-search-dropdown,
.wg-chart-wrap {
  scrollbar-width: thin;
  scrollbar-color: rgba(148, 163, 184, 0.32) transparent;
}
.wg-table-wrap::-webkit-scrollbar,
.wg-search-dropdown::-webkit-scrollbar,
.wg-chart-wrap::-webkit-scrollbar {
  width: 6px;
  height: 6px;
}
.wg-table-wrap::-webkit-scrollbar-track,
.wg-search-dropdown::-webkit-scrollbar-track,
.wg-chart-wrap::-webkit-scrollbar-track {
  background: transparent;
}
.wg-table-wrap::-webkit-scrollbar-thumb,
.wg-search-dropdown::-webkit-scrollbar-thumb,
.wg-chart-wrap::-webkit-scrollbar-thumb {
  background: rgba(148, 163, 184, 0.32);
  border-radius: 999px;
}

/* แทนที่ .wg-provinces-scroll เดิม */
.wg-provinces-scroll {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

@media (max-width: 640px) {
  .wg-provinces-scroll {
    flex-wrap: nowrap;
    overflow-x: auto;
    scrollbar-width: none;
    -ms-overflow-style: none;
    -webkit-overflow-scrolling: touch;
  }
  .wg-provinces-scroll::-webkit-scrollbar {
    display: none;
  }
}

.wg-chart-col { cursor: pointer; }
.wg-svg-temp { font-size: 12.5px; font-weight: 700; fill: var(--text-main); }
.wg-svg-rain { font-size: 10.5px; fill: var(--accent); font-weight: 600; }
.wg-svg-time { font-size: 11px; fill: var(--text-soft); }
.wg-svg-time.is-selected { fill: var(--accent); font-weight: 700; }
.wg-chart-empty { padding: 24px; text-align: center; font-size: 13px; color: var(--text-soft); background: var(--bg-surface-soft); border-radius: 12px; }

.wg-daily-list { display: flex; flex-direction: column; gap: 5px; }
.wg-daily-row { display: grid; grid-template-columns: 96px 86px 1fr; align-items: center; gap: 10px; padding: 4px 6px; border-radius: 10px; }
.wg-daily-row:hover { background: var(--bg-surface-soft); }
.wg-daily-day { display: flex; align-items: baseline; gap: 6px; font-size: 13.5px; }
.wg-daily-day span { font-size: 11.5px; color: var(--text-soft); }
.wg-daily-cond { display: flex; align-items: center; gap: 6px; }
.wg-daily-rain { font-size: 11.5px; color: var(--accent); font-weight: 600; }
.wg-daily-temps { display: flex; align-items: center; gap: 8px; }
.wg-t-min, .wg-t-max { font-size: 13px; width: 28px; }
.wg-t-min { text-align: right; color: var(--text-soft); }
.wg-t-max { font-weight: 700; }
.wg-range-track { position: relative; flex: 1; height: 6px; border-radius: 999px; background: var(--bg-surface-soft); border: 1px solid var(--border-subtle); overflow: hidden; }
.wg-range-fill { position: absolute; top: 0; bottom: 0; border-radius: 999px; background: linear-gradient(90deg, #38bdf8, #f59e0b, #ef4444); }

/* ---------------- STATS & EXPLORER ---------------- */
.wg-stats-grid { display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); gap: 12px; }
.wg-stat-card { background: var(--bg-surface); backdrop-filter: blur(16px); border: 1px solid var(--border-subtle); border-radius: 18px; padding: 15px 17px; display: flex; flex-direction: column; gap: 3px; text-align: left; font: inherit; color: var(--text-main); box-shadow: var(--shadow-sm); }
.wg-stat-card.is-clickable { cursor: pointer; }
.wg-stat-card.is-clickable:hover { border-color: var(--accent); }
.wg-stat-label { font-size: 12px; color: var(--text-soft); }
.wg-stat-val { font-family: 'Space Grotesk', 'IBM Plex Sans Thai', sans-serif; font-size: 22px; font-weight: 700; }
.wg-stat-val small { font-size: 12.5px; font-weight: 500; color: var(--text-soft); }
.wg-cool { color: #38bdf8; }
.wg-warm { color: #fb923c; }
.wg-stat-sub { font-size: 12.5px; color: var(--text-muted); display: inline-flex; align-items: center; gap: 6px; }

.wg-districts-section { display: flex; flex-direction: column; gap: 14px; }
.wg-toolbar { display: flex; align-items: center; justify-content: space-between; flex-wrap: wrap; gap: 12px; }
.wg-toolbar-title { display: flex; align-items: center; gap: 10px; }
.wg-toolbar-title h2 { margin: 0; font-size: 19px; font-weight: 700; }
.wg-count-badge { font-size: 12.5px; padding: 2px 10px; border-radius: 999px; background: var(--bg-surface); border: 1px solid var(--border-subtle); color: var(--text-soft); }
.wg-toolbar-controls { display: flex; align-items: center; flex-wrap: wrap; gap: 10px; }
.wg-filter-chips { display: flex; flex-wrap: wrap; gap: 6px; }
.wg-chip { border: 1px solid var(--border-subtle); background: var(--bg-surface); color: var(--text-muted); border-radius: 999px; padding: 6px 12px; font: inherit; font-size: 12.5px; font-weight: 500; cursor: pointer; transition: all 0.18s ease; }
.wg-chip.is-active { background: var(--accent-soft); border-color: var(--accent); color: var(--accent); font-weight: 600; }

.wg-sort-view { display: flex; align-items: center; gap: 8px; }
.wg-sort-select { border: 1px solid var(--border-subtle); background: var(--bg-surface); color: var(--text-main); border-radius: 10px; padding: 6px 10px; font: inherit; font-size: 13px; cursor: pointer; }
.wg-view-toggle { display: inline-flex; background: var(--bg-surface); border: 1px solid var(--border-subtle); border-radius: 10px; padding: 2px; }
.wg-view-btn { border: none; background: transparent; color: var(--text-soft); font: inherit; font-size: 12.5px; font-weight: 600; padding: 5px 10px; border-radius: 8px; cursor: pointer; }
.wg-view-btn.is-active { background: var(--accent); color: #ffffff; }

.wg-district-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(230px, 1fr)); gap: 14px; }
.wg-district-card { background: var(--bg-surface); backdrop-filter: blur(14px); border: 1px solid var(--border-subtle); border-radius: 18px; padding: 16px; display: flex; flex-direction: column; gap: 12px; box-shadow: var(--shadow-sm); cursor: pointer; }
.wg-district-card:hover { border-color: var(--accent); box-shadow: var(--shadow-md); }
.wg-district-card.is-selected { border-color: var(--accent); box-shadow: 0 0 0 2px var(--accent-soft); }
.wg-dc-top { display: flex; justify-content: space-between; align-items: flex-start; gap: 8px; }
.wg-dc-name { margin: 0; font-size: 16px; font-weight: 700; }
.wg-dc-cond { font-size: 12.5px; color: var(--text-soft); }
.wg-dc-star { border: none; background: transparent; font-size: 18px; line-height: 1; color: var(--text-soft); cursor: pointer; padding: 2px 4px; }
.wg-dc-star.is-pinned { color: #f59e0b; }
.wg-dc-mid { display: flex; align-items: center; justify-content: space-between; }
.wg-dc-temp-block { text-align: right; display: flex; flex-direction: column; }
.wg-dc-temp { font-family: 'Space Grotesk', 'IBM Plex Sans Thai', sans-serif; font-size: 26px; font-weight: 700; line-height: 1.1; }
.wg-dc-hl { font-size: 12px; color: var(--text-soft); }
.wg-dc-meta { display: flex; align-items: center; justify-content: space-between; gap: 6px; padding-top: 10px; border-top: 1px solid var(--border-subtle); font-size: 12px; color: var(--text-muted); }
.wg-dc-meta span { display: inline-flex; align-items: center; gap: 4px; }

.wg-table-wrap { background: var(--bg-surface); backdrop-filter: blur(14px); border: 1px solid var(--border-subtle); border-radius: 18px; overflow-x: auto; box-shadow: var(--shadow-sm); }
.wg-table { width: 100%; border-collapse: collapse; font-size: 13.5px; white-space: nowrap; }
.wg-table th, .wg-table td { padding: 12px 14px; text-align: left; border-bottom: 1px solid var(--border-subtle); }
.wg-table th { font-size: 12px; font-weight: 600; color: var(--text-soft); background: var(--bg-surface-soft); }
.wg-table tbody tr { cursor: pointer; transition: background-color 0.15s ease; }
.wg-table tbody tr:hover { background: var(--bg-surface-soft); }
.wg-table tbody tr.is-selected { background: var(--accent-soft); }
.wg-col-sticky { position: sticky; left: 0; background: inherit; }
.wg-table th.wg-col-sticky { background: var(--bg-surface-soft); }
.wg-table tbody tr:not(.is-selected) .wg-col-sticky { background: var(--bg-surface-strong); }
.wg-td-name { font-weight: 700; }
.wg-td-temp { font-weight: 700; font-size: 15px; }
.wg-td-cond, .wg-td-aqi { display: inline-flex; align-items: center; gap: 7px; }

/* ---------------- SKELETON, ERROR & FOOTER ---------------- */
.wg-skeleton { border-radius: 22px; background: linear-gradient(90deg, var(--bg-surface) 25%, var(--bg-surface-soft) 50%, var(--bg-surface) 75%); background-size: 200% 100%; animation: wgShimmer 1.4s infinite linear; border: 1px solid var(--border-subtle); }
.wg-skel-hero { min-height: 465px; }
.wg-skel-chart { height: 156px; border-radius: 12px; }
.wg-error-box, .wg-empty-filter { background: var(--bg-surface); border: 1px solid var(--border-subtle); border-radius: 20px; padding: 36px 20px; text-align: center; display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 10px; }
.wg-error-title { margin: 0; font-size: 18px; font-weight: 700; color: #f87171; }
.wg-error-desc { margin: 0; font-size: 14px; color: var(--text-soft); }
.wg-retry-btn { border: none; background: var(--accent); color: #ffffff; font: inherit; font-weight: 600; padding: 9px 18px; border-radius: 10px; cursor: pointer; }

.wg-footer { position: relative; z-index: 2; border-top: 1px solid var(--border-subtle); background: var(--bg-surface); backdrop-filter: blur(12px); padding: 16px 0; font-size: 12.5px; color: var(--text-soft); }
.wg-footer-inner { display: flex; align-items: center; justify-content: space-between; flex-wrap: wrap; gap: 8px; }
.wg-footer a { color: var(--accent); text-decoration: none; font-weight: 600; }
.wg-footer a:hover { text-decoration: underline; }

@keyframes wgShimmer { 0% { background-position: 200% 0; } 100% { background-position: -200% 0; } }
@keyframes wgPulse { 0%, 100% { opacity: 1; transform: scale(1); } 50% { opacity: 0.45; transform: scale(0.85); } }
.wg-spin { animation: wgSpin 0.9s linear infinite; }
@keyframes wgSpin { from { transform: rotate(0deg); } to { transform: rotate(360deg); } }

@media (max-width: 1024px) {
  .wg-observatory-grid, .wg-forecast-bento { grid-template-columns: 1fr; }
  .wg-stage-card { min-height: 400px; }
  .wg-canvas-stage { min-height: 300px; }
  .wg-stats-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); }
}

@media (max-width: 720px) {
  .wg-header-inner { flex-wrap: wrap; gap: 10px; }
  .wg-brand { order: 1; }
  .wg-actions { order: 2; }
  .wg-search-box { order: 3; max-width: 100%; flex-basis: 100%; }
  .wg-metrics-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); }
  .wg-hero-sub-temps { align-items: flex-start; }
  .wg-preloader-hud { padding: 16px; }
}

@media (max-width: 520px) {
  .wg-container { padding-left: 14px; padding-right: 14px; }
  .wg-hide-sm { display: none; }
  .wg-hero-glass, .wg-glass-card { padding: 16px; }
  .wg-hero-temp { font-size: 40px; }
  .wg-stats-grid { grid-template-columns: 1fr; }
  .wg-daily-row { grid-template-columns: 82px 72px 1fr; gap: 6px; }
}
</style>
