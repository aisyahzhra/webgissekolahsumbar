# Pemetaan Spasial dan Analisis Kepadatan Persebaran Sekolah di Sumatera Barat Berbasis WebGIS

Tugas Besar Intern Laboratorium RDBI, Departemen Sistem Informasi, Universitas Andalas.

**Nama:** Aisyah Zahira
**NIM:** 2511522037
**Topik:** GIS (Pendidikan)

## Link
- Web: https://aisyahzh.ra.github.io/webgis-sekolah-sumbar/

## Deskripsi
WebGIS interaktif untuk melihat sebaran dan kepadatan 5.488 sekolah di 19 kabupaten/kota Sumatera Barat.

## Fitur
- Pencarian sekolah berdasarkan nama atau NPSN
- Filter jenjang, status (negeri/swasta), dan kabupaten/kota
- Layer titik sekolah, heatmap, kepadatan heksagon 10 km, dan jangkauan SMA/SMK 5 km
- Pencarian sekolah terdekat (lokasi saya atau titik di peta)
- Pilihan peta dasar: OSM, citra satelit, peta gelap

## Data 
- Sumber: [School Dataset IDN](https://www.kaggle.com/datasets/greegtitan/school-dataset-idn) oleh greegtitan (Kaggle), data sekolah seluruh wilayah Indonesia
- Data difilter untuk provinsi Sumatera Barat (5.488 sekolah)
- Atribut yang dipakai: NPSN, nama sekolah, jenjang, status, kabupaten/kota, kecamatan, alamat, dan koordinat
- Diakses: Desember 2026

## Metode
- Analisis di QGIS: reproject ke EPSG:32647, grid heksagon 10 km, Count Points in Polygon, buffer 5 km SMA/SMK
- Hasil analisis diekspor ke GeoJSON dan ditampilkan dengan Leaflet.js

## Teknologi
QGIS, Leaflet.js, Leaflet.markercluster, Leaflet.heat, Chart.js
