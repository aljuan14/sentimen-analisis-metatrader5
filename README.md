
Analisis Ulasan Google Play Store (Responsi PTP 7)

Repositori ini berisi notebook Jupyter untuk melakukan *scraping* data ulasan aplikasi dari Google Play Store, diikuti dengan pemrosesan teks dasar dan visualisasi data.

Deskripsi

Proyek ini adalah implementasi sederhana dari alur kerja analisis data teks. Notebook ini akan:
1.  Mengambil (scrape) data ulasan dari aplikasi tertentu di Google Play Store.
2.  Melakukan pemrosesan teks sederhana pada ulasan tersebut menggunakan library NLP Bahasa Indonesia.
3.  Membuat visualisasi *Word Cloud* (Awan Kata) untuk melihat kata-kata yang paling sering muncul dalam ulasan.

Fitur
* **Scraping Data:** Menggunakan `google-play-scraper` untuk mengambil ulasan langsung dari Google Play Store.
* **Text Processing:** Menggunakan `Sastrawi` untuk pemrosesan teks Bahasa Indonesia (kemungkinan besar *stemming* atau *stopword removal*).
* **Visualisasi:** Menggunakan `wordcloud` dan `matplotlib` untuk menampilkan kata-kata yang paling frekuen secara visual.
Kebutuhan Library (Requirements)

Untuk menjalankan notebook ini, Anda memerlukan library Python berikut:

* `google-play-scraper`
* `Sastrawi`
* `wordcloud`
* `pandas`
* `matplotlib`

Anda dapat menginstalnya menggunakan pip:
```bash
pip install google-play-scraper Sastrawi wordcloud pandas matplotlib
````

Atau, jika Anda menggunakan notebook ini di Google Colab, Anda bisa menjalankan perintah instalasi yang sudah ada di dalam notebook:

```bash
!pip install google-play-scraper
!pip install Sastrawi
!pip install wordcloud
```

Cara Menggunakan

1.  **Clone repositori ini (jika sudah di-upload ke GitHub):**
    ```bash
    git clone [URL_GITHUB_ANDA]
    ```
2.  **Buka file Notebook:**
    Buka file `.ipynb` (misalnya `ResponsiPTP7.ipynb`) menggunakan Jupyter Notebook, JupyterLab, atau Google Colab.
3.  **Jalankan Sel (Run Cells):**
    Jalankan sel-sel kode secara berurutan dari atas ke bawah.

