<input id="url" type="url" placeholder="Input url tiktok">
<button id="convertBtn">Convert</button>

<div id="result"></div>

<script>
  const input = document.getElementById('url');
  const result = document.getElementById('result');
  const btn = document.getElementById('convertBtn');

  btn.addEventListener('click', async () => {
    const url = input.value.trim();
    if (!url) {
      alert("Mana link TikTok nya??");
      return;
    }

    btn.textContent = "Converting...";
    btn.disabled = true;

    try {
      // 🔹 API TikTok downloader tanpa watermark
      const api = `https://www.tikwm.com/api/?url=${encodeURIComponent(url)}`;
      const res = await fetch(api);
      const data = await res.json();

      if (!data.data) throw new Error("Gagal ambil video");

      const videoUrl = data.data.play;   // link video
      const audioUrl = data.data.music;  // link audio

      result.innerHTML = `
        <p>Hasil konversi:</p>
        <a href="${videoUrl}" download="tiktok-video.mp4">⬇️ Download Video</a><br>
        <a href="${audioUrl}" download="tiktok-audio.mp3">⬇️ Download Audio</a>
      `;
    } catch (err) {
      result.textContent = err.message;
    } finally {
      btn.textContent = "Convert";
      btn.disabled = false;
    }
  });
</script>
