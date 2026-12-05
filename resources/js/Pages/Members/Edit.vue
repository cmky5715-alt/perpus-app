<script setup>
import AuthenticatedLayout from '@/Layouts/AuthenticatedLayout.vue';
import { useForm, Link } from '@inertiajs/vue3';
import { ref, watch, onBeforeUnmount } from 'vue';
import axios from 'axios';

const props = defineProps({
    member: Object,
});

const form = useForm({
    _method: 'put',
    nama: props.member.nama,
    nis_nim: props.member.nis_nim,
    no_hp: props.member.no_hp,
    foto: null,
});

const pratinjau = ref(null);

function pilihFoto(event) {
    const berkas = event.target.files[0];
    form.foto = berkas ?? null;
    if (pratinjau.value) {
        URL.revokeObjectURL(pratinjau.value);
    }
    pratinjau.value = berkas ? URL.createObjectURL(berkas) : null;
}

// ---------- Validasi realtime NIS/NIM ----------
// statusNis berisi salah satu dari: '' (belum diperiksa), 'memeriksa', 'tersedia',
// 'terpakai', 'gagal'
const statusNis = ref('');
// timerNis = hitungan mundur debounce; permintaanNis = pembatal untuk permintaan
// Axios yang sedang berjalan
let timerNis = null;
let permintaanNis = null;

// Bertanya ke server: apakah NIS/NIM yang sedang diketik sudah dipakai anggota
// lain?
async function periksaNis() {
    // Batalkan permintaan sebelumnya yang belum selesai
    if (permintaanNis) {
        permintaanNis.abort();
    }
    permintaanNis = new AbortController();

    statusNis.value = 'memeriksa';

    try {
        const respons = await axios.get('/members/cek-nis', {
            params: {
                nis_nim: form.nis_nim.trim(),
                // abaikan = id anggota ini sendiri, agar NIS/NIM miliknya tidak
                // dianggap "sudah dipakai"
                abaikan: props.member.id,
            },
            signal: permintaanNis.signal,
        });
        // Server membalas {"tersedia": true} atau {"tersedia": false}
        statusNis.value = respons.data.tersedia ? 'tersedia' : 'terpakai';
    } catch (error) {
        // Permintaan yang sengaja dibatalkan bukan kesalahan
        if (axios.isCancel(error)) {
            return;
        }
        statusNis.value = 'gagal';
    }
}

// Dijalankan setiap kali isi kolom NIS/NIM berubah
watch(() => form.nis_nim, (nilai) => {
    clearTimeout(timerNis);

    // Kolom dikosongkan: batalkan permintaan dan hapus pesan
    if (!nilai || nilai.trim() === '') {
        if (permintaanNis) {
            permintaanNis.abort();
        }
        statusNis.value = '';
        return;
    }

    // Tunggu 500 milidetik setelah ketikan terakhir, baru bertanya ke server
    timerNis = setTimeout(periksaNis, 500);
});

function submit() {
    form.post(`/members/${props.member.id}`);
}

// Saat halaman ditinggalkan, hentikan timer dan permintaan yang masih berjalan
onBeforeUnmount(() => {
    clearTimeout(timerNis);
    if (permintaanNis) {
        permintaanNis.abort();
    }
    if (pratinjau.value) {
        URL.revokeObjectURL(pratinjau.value);
    }
});
</script>

<template>
    <AuthenticatedLayout>
        <div class="p-4">
            <h1 class="text-xl font-bold">Edit Anggota</h1>

            <form @submit.prevent="submit" class="mt-3 space-y-3 max-w-md">
                <div>
                    <label class="block">Nama</label>
                    <input v-model="form.nama" type="text" class="border w-full px-2 py-1">
                    <div v-if="form.errors.nama" class="text-red-600 text-sm">{{ form.errors.nama }}</div>
                </div>

                <div>
                    <label class="block">NIS/NIM</label>
                    <input v-model="form.nis_nim" type="text" class="border w-full px-2 py-1">

                    <!-- Pesan hasil pemeriksaan realtime; hanya satu yang tampil sesuai statusNis -->
                    <div v-if="statusNis === 'memeriksa'" class="text-gray-500 text-sm mt-1">
                        Memeriksa NIS/NIM...
                    </div>
                    <div v-else-if="statusNis === 'tersedia'" class="text-green-700 text-sm mt-1">
                        NIS/NIM ini tersedia.
                    </div>
                    <div v-else-if="statusNis === 'terpakai'" class="text-red-600 text-sm mt-1">
                        NIS/NIM ini sudah terdaftar. Gunakan nomor lain.
                    </div>
                    <div v-else-if="statusNis === 'gagal'" class="text-yellow-700 text-sm mt-1">
                        Pemeriksaan otomatis gagal. Anda tetap dapat menyimpan; server akan memeriksa ulang.
                    </div>

                    <div v-if="form.errors.nis_nim" class="text-red-600 text-sm mt-1">
                        {{ form.errors.nis_nim }}
                    </div>
                </div>

                <div>
                    <label class="block">No. HP</label>
                    <input v-model="form.no_hp" type="text" class="border w-full px-2 py-1">
                    <div v-if="form.errors.no_hp" class="text-red-600 text-sm">{{ form.errors.no_hp }}</div>
                </div>

                <div>
                    <label class="block">Foto Saat Ini</label>
                    <img
                        v-if="member.foto"
                        :src="`/storage/${member.foto}`"
                        alt="Foto saat ini"
                        class="h-32 w-32 object-cover mt-1"
                    >
                    <span v-else class="text-gray-500 text-sm">Belum ada foto</span>
                </div>

                <div>
                    <label class="block">Ganti Foto (kosongkan jika tidak ingin mengganti)</label>
                    <input type="file" accept="image/png, image/jpeg" @change="pilihFoto" class="block mt-1">
                    <div v-if="form.errors.foto" class="text-red-600 text-sm">{{ form.errors.foto }}</div>
                    <img
                        v-if="pratinjau"
                        :src="pratinjau"
                        alt="Pratinjau foto baru"
                        class="mt-2 h-32 w-32 object-cover"
                    >
                </div>

                <div class="pt-2 flex items-center gap-3">
                    <button
                        type="submit"
                        :disabled="form.processing || statusNis === 'terpakai'"
                        class="bg-blue-600 text-white px-4 py-1 rounded disabled:opacity-50"
                    >
                        Simpan Perubahan
                    </button>
                    <Link href="/members" class="text-gray-600">Batal</Link>
                </div>
            </form>
        </div>
    </AuthenticatedLayout>
</template>