# Colab AI Video — Render GPU T4 Gratis

## video-gpu-t4-ananimatediff.ipynb
Render video AI pendek (2–4 detik) pakai **AnimateDiff-Lightning** + **epiCRealism** di Google Colab free (GPU T4).

### Cara Pakai
1. Buka notebook → **Runtime → Change runtime type → T4 GPU → Save**.
2. Run semua cell dari atas ke bawah.
3. Download `video.mp4` muncul di akhir.

### Spesifikasi
- Model: [AnimateDiff-Lightning-4step](https://huggingface.co/ByteDance/AnimateDiff-Lightning) + [epiCRealism](https://huggingface.co/emilianJR/epiCRealism)
- Output: 16 frames @ 8fps = 2 detik, 512x512
- Waktu render: ~1–2 menit di T4
