[player.html](https://github.com/user-attachments/files/36186125/player.html)
<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
<meta name="referrer" content="strict-origin-when-cross-origin">
<style>
  html, body { margin: 0; width: 100%; height: 100%; background: #000; overflow: hidden; }
  #player { position: absolute; inset: 0; width: 100%; height: 100%; }
  #idle {
    position: absolute; inset: 0; display: flex; align-items: center; justify-content: center;
    flex-direction: column; gap: 16px; color: #e8e8e8; font-family: sans-serif; z-index: 2;
    background: radial-gradient(circle at 50% 40%, #1d1d1d, #000);
  }
  #idle h1 { margin: 0; font-size: 72px; letter-spacing: 8px; }
  #idle p { margin: 0; font-size: 32px; opacity: .7; }
  .hidden { display: none !important; }
</style>
</head>
<body>
<div id="idle"><h1>ROPLAY CINEMA</h1><p id="msg">กำลังโหลด...</p></div>
<div id="player"></div>
<script>
  const idle = document.getElementById('idle');
  const msgEl = document.getElementById('msg');
  let player = null, ready = false, pending = null, curId = null;
  let targetVol = 0, curVol = 0;

  const tag = document.createElement('script');
  tag.src = 'https://www.youtube.com/iframe_api';
  document.head.appendChild(tag);

  function showIdle(text) { msgEl.textContent = text; idle.classList.remove('hidden'); }

  window.onYouTubeIframeAPIReady = function () {
    player = new YT.Player('player', {
      width: '100%', height: '100%',
      playerVars: { autoplay: 1, controls: 0, disablekb: 1, fs: 0, iv_load_policy: 3, rel: 0, playsinline: 1, modestbranding: 1 },
      events: {
        onReady: () => {
          ready = true;
          player.unMute();
          player.setVolume(0);
          if (pending) { handle(pending); pending = null; }
        },
        onStateChange: (e) => {
          if (e.data === YT.PlayerState.PLAYING) idle.classList.add('hidden');
          if (e.data === YT.PlayerState.ENDED) showIdle('จบแล้ว');
        },
        onError: (e) => showIdle('เล่นวิดีโอนี้ไม่ได้ (error ' + e.data + ')'),
      },
    });
  };

  // ปรับเสียงแบบนุ่ม ๆ ไม่กระตุก
  setInterval(() => {
    if (!ready) return;
    const diff = targetVol - curVol;
    if (Math.abs(diff) < 0.5) curVol = targetVol; else curVol += diff * 0.35;
    player.setVolume(Math.round(curVol));
  }, 100);

  function sync(d) {
    if (!curId) return;
    const st = player.getPlayerState();
    const t = player.getCurrentTime() || 0;
    const time = Math.max(0, Number(d.time) || 0);
    const drift = Number(d.drift) || 2;
    if (d.paused) {
      if (st === 1 || st === 3) player.pauseVideo();
      if (Math.abs(t - time) > 0.5) player.seekTo(time, true);
    } else {
      if (Math.abs(t - time) > drift) player.seekTo(time, true);
      if (st !== 1 && st !== 3 && st !== 0) player.playVideo();
    }
  }

  function handle(d) {
    switch (d.type) {
      case 'load':
        if (!/^[\w-]{11}$/.test(d.videoId)) return;
        curId = d.videoId;
        showIdle('กำลังโหลดวิดีโอ...');
        const opts = { videoId: d.videoId, startSeconds: Math.max(0, Number(d.time) || 0) };
        if (d.paused) { player.cueVideoById(opts); showIdle('หยุดชั่วคราว'); }
        else player.loadVideoById(opts);
        player.unMute();
        break;
      case 'sync': sync(d); break;
      case 'volume': targetVol = Math.max(0, Math.min(100, Number(d.v) || 0)); break;
      case 'stop': curId = null; player.stopVideo(); showIdle('ว่าง'); break;
    }
  }

  window.addEventListener('message', (e) => {
    let d = e.data;
    if (typeof d === 'string') { try { d = JSON.parse(d); } catch { return; } }
    if (!d || typeof d !== 'object') return;
    if (d.type === 'volume') targetVol = Math.max(0, Math.min(100, Number(d.v) || 0));
    if (!ready) { if (d.type === 'load' || d.type === 'stop') pending = d; return; }
    if (d.type !== 'volume') handle(d);
  });
</script>
</body>
</html>
