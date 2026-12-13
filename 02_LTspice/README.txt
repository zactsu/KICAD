Tim 08 - S2 - Pengukur Level Air Tangki (Ultrasonic Time-of-Flight)
Alfina Himmatus Tsuroyya (2406357160), Luqman Fathin (2406358554)

CARA MENJALANKAN
Buka file .asc di LTspice, lalu klik Run. Hasil .meas ada di View > SPICE Output Log (Ctrl+L).
Jangan pindahkan file .asc dari foldernya: file yang memakai CD4066 membaca ../model/model_S2.lib.
Model lain (LT317A, UniversalOpamp2, 2N3904, 2N3906, 1N4148) bawaan LTspice. Diuji di LTspice 26.0.2.

URUTAN DAN HASIL YANG DIHARAPKAN
blok/
 1. B1_regulator          VCC 9,107 V; VREF 4,554 V (Vin 12 V). Step beban 0-150 mA, Vin 11-14 V
 2. B2_oscillator_tala    36,27-42,97 kHz untuk Rp 2000-1 ohm; 40,01 kHz pada Rp 800 ohm; 8,99 Vpp
 3. B3_burst_trigger      t_high 0,269 ms; T_rep 18,9 ms
 4. B4_driver_tx          14,57 Vpp; arus Lm 18,22 mA puncak
 5. B5_rx_bpf             gain 65,4 dB di 40 kHz; f0 39,9 kHz; Q 6,6
                          (f0 dan q_tot di log tampil dalam dB: 92,0 dB = 39,9 kHz; 16,4 dB = 6,6)
 6. B5_bpf_montecarlo     100 run, R dan C 5%: f0 37,5-41,8 kHz; Q 4,99-6,76; gain minimum 62,9 dB
 7. B6_detektor_gema      VTH 4,814 V; ECHO muncul untuk amplitudo 1-4 V
                          (pada 0,5 V t_naik "FAILED" memang diharapkan: ECHO tidak muncul)
 8. B7_tvc                29,9 mV/cm, jarak 20-100 cm (nilai nominal)
 9. B7_tvc_montecarlo     galat < 2 cm: 33/50 run (Cint 5%), 50/50 run (Cint 1%). Sekitar 1 menit
sistem/  (baseline dan novelty ada di satu skematik, jadi kondisinya sama)
10. C2_1_sistem_jarak     jarak 20-100 cm: novelty V(tvc) 5,005-7,438 V, galat maksimum 0,90 cm;
                          baseline Vbase 3,824-0,454 V. Sekitar 1-2 menit
11. C2_2_sistem_redaman   d = 60 cm, pantulan 0,5-2 kali: d_est 60,87-60,93 cm; Vbase 0,317-2,414 V
12. C2_3_sistem_suhu      0-75 C: d_est 60,89 cm

Pesan "failed to find operating point" pada beberapa file tidak memengaruhi hasil. LTspice mencoba
metode titik kerja berikutnya, lalu simulasi transien tetap selesai.
