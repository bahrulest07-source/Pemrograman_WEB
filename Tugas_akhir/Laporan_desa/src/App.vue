
<script setup lang="ts">
import { ref } from 'vue'
import './style.css'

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

