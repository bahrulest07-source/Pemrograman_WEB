
<script setup lang="ts">
import { ref } from 'vue'

const masalah = ref('')
const daftarPengaduan = ref<string[]>([])
const pesan = ref('')

function kirimPengaduan() {
  if (masalah.value.trim() === '') {
    pesan.value = 'Silakan tuliskan masalah terlebih dahulu.'
    return
  }

  daftarPengaduan.value.push(masalah.value)
  masalah.value = ''
  pesan.value = 'Pengaduan berhasil dikirim!'
}

</script>

<template>
  <div class="container">

    <!-- Navbar -->
    <nav class="navbar">
      <h2>LaporDesa</h2>

      <div class="menu">
        <a href="#beranda">Beranda</a>
        <a href="#tentang">Tentang</a>
        <a href="#pengaduan">Pengaduan</a>
      </div>
    </nav>

    <!-- Halaman Utama -->
    <section class="hero" id="beranda">
      <div class="isi">
        <h1>Suara Masyarakat, Kemajuan Desa</h1>

        <p>
          Sampaikan pengaduan mengenai masalah yang terjadi
          di lingkungan desa agar dapat segera ditindaklanjuti.
        </p>

        <a href="#pengaduan" class="tombol-link">
          Buat Pengaduan
        </a>
      </div>

      <div class="gambar">
        <img src="./assets/desa.jpg" alt="Suasana desa">
      </div>
    </section>

    <!-- Tentang -->
    <section class="tentang" id="tentang">
      <h2>Tentang LaporDesa</h2>

      <p>
        LaporDesa merupakan aplikasi pengaduan masyarakat
        untuk menyampaikan berbagai permasalahan yang terjadi
        di lingkungan desa agar dapat ditangani oleh pihak desa.
      </p>
    </section>

    <!-- Form Pengaduan -->
    <section class="pengaduan" id="pengaduan">
      <h2>Sampaikan Pengaduan</h2>

      <p>
        Temukan masalah di lingkungan desa?
        Silakan sampaikan pengaduan di bawah ini.
      </p>

      <textarea
        v-model="masalah"
        placeholder="Tuliskan masalah yang ingin Anda laporkan..."
      ></textarea>

      <button @click="kirimPengaduan">
        Kirim Pengaduan
      </button>

      <p class="pesan">{{ pesan }}</p>

      <!-- Daftar Laporan -->
      <div class="daftar-laporan" v-if="daftarPengaduan.length > 0">
        <h3>Daftar Pengaduan</h3>

        <div
          class="item-laporan"
          v-for="(laporan, index) in daftarPengaduan"
          :key="index"
        >
          <p>{{ index + 1 }}. {{ laporan }}</p>
          <span>Menunggu</span>
        </div>
      </div>
    </section>

    <!-- Footer -->
    <footer class="footer">
      <h3>LaporDesa</h3>
      <p>Layanan pengaduan masyarakat desa.</p>
      <p>© 2026 LaporDesa. Semua Hak Dilindungi.</p>
    </footer>

  </div>
</template>

<style scoped>
.container {
  font-family: Arial, sans-serif;
  background-color: #fff7ed;
  color: #713b32;
  scroll-behavior: smooth;
}

/* Navbar */
.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 15px 40px;
  background: linear-gradient(90deg, #c2410c, #f97316);
  color: white;
}

.navbar h2 {
  margin: 0;
}

.menu {
  display: flex;
  gap: 25px;
}

.menu a {
  color: white;
  text-decoration: none;
}

.menu a:hover {
  color: #ffedd5;
}

/* Halaman utama */
.hero {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 70px 50px;
  gap: 30px;
  background: linear-gradient(120deg, #ffedd5, #fed7aa);
}

.isi {
  flex: 1;
}

.isi h1 {
  font-size: 38px;
  color: #9a3412;
}

.isi p {
  line-height: 1.6;
}

.tombol-link {
  display: inline-block;
  background-color: #ea580c;
  color: white;
  padding: 12px 25px;
  border-radius: 5px;
  text-decoration: none;
}

.tombol-link:hover {
  background-color: #c2410c;
}

/* Gambar */
.gambar {
  flex: 1;
}

.gambar img {
  width: 100%;
  border-radius: 12px;
}

/* Tentang */
.tentang {
  text-align: center;
  padding: 50px;
  background-color: #fff7ed;
}

.tentang h2,
.pengaduan h2 {
  color: #c2410c;
  font-size: 28px;
}

.tentang p {
  line-height: 1.6;
  max-width: 700px;
  margin: auto;
}

/* Pengaduan */
.pengaduan {
  text-align: center;
  padding: 50px;
  background-color: #ffedd5;
}

.pengaduan textarea {
  display: block;
  width: 80%;
  height: 120px;
  margin: 20px auto;
  padding: 12px;
  border: 1px solid #fdba74;
  border-radius: 8px;
  font-family: Arial, sans-serif;
}

button {
  background-color: #ea580c;
  color: white;
  border: none;
  padding: 12px 25px;
  border-radius: 5px;
  cursor: pointer;
}

button:hover {
  background-color: #c2410c;
}

.pesan {
  color: #9a3412;
  font-weight: bold;
}

/* Daftar laporan */
.daftar-laporan {
  max-width: 700px;
  margin: 30px auto 0;
  text-align: left;
}

.item-laporan {
  background-color: white;
  padding: 12px;
  margin-top: 10px;
  border-radius: 8px;
  border-left: 4px solid #ea580c;
}

.item-laporan span {
  color: #c2410c;
  font-size: 13px;
}

/* Footer */
.footer {
  background: linear-gradient(90deg, #7c2d12, #c2410c);
  color: white;
  text-align: center;
  padding: 25px;
}

.footer p {
  font-size: 14px;
}
</style>
