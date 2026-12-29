<!doctype html>
<html lang="es">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Mi Estudio de Vídeos</title>
<style>
:root{--bg:#0e0f13;--card:#181a21;--line:#2a2d38;--txt:#eef0f5;--mut:#9aa0ae;--acc:#7c5cff;--ok:#2ecc71;--err:#ff5c7a}
*{box-sizing:border-box}
body{margin:0 auto;max-width:620px;background:var(--bg);color:var(--txt);font:15px/1.5 system-ui,sans-serif;padding:14px 14px 60px}
h1{font-size:19px;margin:6px 0 4px}
.sub{font-size:12px;color:var(--mut);margin:0 0 14px}
.card{background:var(--card);border:1px solid var(--line);border-radius:14px;padding:13px;margin-bottom:12px}
label{display:block;font-size:12px;color:var(--mut);margin:0 0 5px;text-transform:uppercase}
input,textarea,select{width:100%;background:#0b0c10;color:var(--txt);border:1px solid var(--line);border-radius:10px;padding:11px;font:inherit;font-size:16px}
textarea{min-height:100px}
.row{display:flex;gap:10px}
.row>*{flex:1;min-width:0}
button{border:0;border-radius:11px;padding:13px;font:inherit;font-weight:700;color:#fff;background:var(--acc);width:100%}
button.sec{background:#242733;color:var(--txt)}
button:disabled{opacity:.5}
.chk{display:flex;align-items:center;gap:9px;font-size:14px}
.chk input{width:20px;height:20px;flex:none}
.hint{font-size:12px;color:var(--mut);margin-top:7px}
.precio{font-size:12px;color:var(--ok);margin-top:8px;font-weight:700}
#log{font-size:13px;white-space:pre-wrap;word-break:break-word;color:var(--mut);margin-top:10px;max-height:170px;overflow:auto}
#log .e{color:var(--err)}
#log .o{color:var(--ok)}
video{width:100%;border-radius:12px;margin-top:10px;background:#000}
a.dl{display:block;text-align:center;margin-top:8px;color:var(--ok);font-weight:700}
</style>
</head>
<body>

<h1>Mi Estudio de Vídeos</h1>
<p class="sub">Escribes la idea, eliges estilo y te devuelve el vídeo.</p>

<div class="card">
  <label>Clave API de Venice</label>
  <input id="key" type="password" placeholder="pega aquí tu clave">
  <div class="row" style="margin-top:8px">
    <button class="sec" onclick="saveKey()">Guardar clave</button>
    <button class="sec" onclick="borrarClave()">Borrar</button>
  </div>
  <p class="hint">Se guarda solo en tu teléfono.</p>
</div>

<div class="card">
  <label>Tu idea o guión</label>
  <textarea id="idea" placeholder="Ej: en este pueblo todos se bañan excepto yo"></textarea>
  <div class="row" style="margin-top:10px">
    <div>
      <label>Estilo</label>
      <select id="style">
        <option value="roblox">Roblox</option>
        <option value="minecraft">Minecraft</option>
        <option value="anime">Anime</option>
        <option value="3d">3D tipo Pixar</option>
        <option value="real">Realista cine</option>
        <option value="terror">Terror found-footage</option>
      </select>
    </div>
    <div>
      <label>Formato</label>
      <select id="ar">
        <option value="9:16">Vertical 9:16</option>
        <option value="16:9">Horizontal 16:9</option>
        <option value="1:1">Cuadrado 1:1</option>
      </select>
    </div>
  </div>
  <div class="row" style="margin-top:10px">
    <div>
      <label>Duración</label>
      <select id="dur">
        <option value="5" selected>5 s</option>
        <option value="8">8 s</option>
        <option value="10">10 s</option>
      </select>
    </div>
    <div>
      <label>Modelo</label>
      <select id="model" onchange="pintarPrecio()"></select>
    </div>
  </div>
  <div class="chk" style="margin-top:12px">
    <input id="dial" type="checkbox" checked>
    <span>Añadir diálogos y subtítulos</span>
  </div>
  <p class="precio" id="precio"></p>
  <button style="margin-top:12px" id="go" onclick="generar()">Generar vídeo</button>
  <button class="sec" style="margin-top:8px" onclick="copiarPrompt()">Copiar prompt (para pegarlo en Venice)</button>
  <div id="log"></div>
</div>

<div class="card">
  <label>Resultado</label>
  <div id="out"><p class="hint">Aquí saldrá tu vídeo.</p></div>
</div>

<script>
var $ = function(id){ return document.getElementById(id); };
var API = 'https://api.venice.ai/api/v1';

var MODELOS = [
  { id:'longcat-distilled-text-to-video',        nom:'Longcat Distilled',  pps:0.0177 },
  { id:'grok-imagine-1-5-lite-text-to-video',    nom:'Grok Lite',          pps:0.024  },
  { id:'minimax-h3-hyper-text-to-video',         nom:'MiniMax Hyper',      pps:0.0305 },
  { id:'pixverse-c1-text-to-video',              nom:'PixVerse C1',        pps:0.0333 },
  { id:'minimax-h3-chili-text-to-video',         nom:'MiniMax Chili',      pps:0.0347 },
  { id:'minimax-h3-max-text-to-video',           nom:'MiniMax H3 Max',     pps:0.06   },
  { id:'kling-v4-5-preview-text-to-video',       nom:'Kling 4.5',          pps:0.0613 },
  { id:'wan-3-0-text-to-video',                  nom:'Wan 3.0',            pps:0.065  },
  { id:'seedance-2-5-flash-text-to-video-basic', nom:'Seedance 2.5 Flash', pps:0.0879 },
  { id:'veo3.1-fast-text-to-video',              nom:'Veo 3.1 Fast',       pps:0.11   }
];

var ESTILOS = {
  roblox:'Estilo Roblox: personajes blocky con cabeza cúbica, extremidades rectangulares, ojos y boca 2D, render 3D limpio tipo Roblox Studio, colores saturados, animación cartoon fluida.',
  minecraft:'Estilo Minecraft: voxels cuadrados, texturas pixeladas, iluminación por bloques, animación tipo videojuego.',
  anime:'Estilo anime moderno: líneas limpias, cel shading, colores vivos, expresiones exageradas, fondos detallados.',
  '3d':'Estilo 3D tipo Pixar: personajes redondeados, materiales suaves, iluminación cinematográfica cálida, gran detalle.',
  real:'Estilo realista de cine: lente 35mm, profundidad de campo corta, luz natural, color grading teal-orange.',
  terror:'Estilo found-footage de terror: cámara en mano inestable, grano, VHS, luz tenue, sombras profundas.'
};

MODELOS.forEach(function(m, i){
  var o = document.createElement('option');
  o.value = m.id;
  o.textContent = m.nom;
  if (i === 1) o.selected = true;
  $('model').appendChild(o);
});

$('key').value = localStorage.getItem('vk') || '';
$('dur').onchange = pintarPrecio;
pintarPrecio();

function pintarPrecio(){
  var m = MODELOS.filter(function(x){ return x.id === $('model').value; })[0];
  var p = m ? m.pps * Number($('dur').value) : 0;
  $('precio').textContent = 'Coste aprox. de esta toma: $' + p.toFixed(3);
}
function saveKey(){ localStorage.setItem('vk', $('key').value.trim()); log('Clave guardada.', 'o'); }
function borrarClave(){ localStorage.removeItem('vk'); $('key').value = ''; log('Clave borrada.'); }

function log(t, cls){
  var d = document.createElement('div');
  if (cls) d.className = cls;
  d.textContent = t;
  $('log').appendChild(d);
  $('log').scrollTop = 999999;
}

function buildPrompt(){
  var idea = $('idea').value.trim();
  var dur = Number($('dur').value);
  var st = ESTILOS[$('style').value];
  var ar = $('ar').value;
  var dial = $('dial').checked;
  var m = [0, .15, .4, .7, 1].map(function(p){ return Math.round(dur * p); });
  return [
    'IDEA: ' + idea,
    '',
    'ESTILO VISUAL: ' + st,
    'FORMATO: ' + ar + ', ' + dur + ' segundos, ritmo rápido.',
    'EDICIÓN: cortes secos al ritmo de la música, whip pan, zooms de impacto, texto grande en pantalla, color saturado.',
    '',
    'ESTRUCTURA:',
    m[0] + 's-' + m[1] + 's: GANCHO. Plano general rápido del pueblo, la cámara entra volando, texto grande con la premisa.',
    m[1] + 's-' + m[2] + 's: DESARROLLO. Vecinos bañándose felices en tinas exteriores; el protagonista pasa sucio y orgulloso.',
    m[2] + 's-' + m[3] + 's: GAG. Reacción de asco de los vecinos, primer plano del protagonista encogiéndose de hombros.',
    m[3] + 's-' + m[4] + 's: REMATE. El protagonista se aleja por la calle, texto final y freeze frame.',
    '',
    dial ? 'DIÁLOGO: frases cortas en español, naturales y graciosas, con subtítulos grandes centrados abajo.' : 'SIN diálogo: solo música y efectos.',
    'AUDIO: música alegre, salpicaduras, pasos y ambiente del pueblo.',
    'SIN marcas de agua, personajes consistentes en todos los planos.'
  ].join('\n');
}

function copiarPrompt(){
  var p = buildPrompt();
  if (navigator.clipboard && navigator.clipboard.writeText) {
    navigator.clipboard.writeText(p).then(function(){ log('Prompt copiado.', 'o'); }, function(){ log('No se pudo copiar:\n' + p); });
  } else {
    log('Copia a mano:\n' + p);
  }
}

function presupuesto(model){
  return fetch(API + '/video/quote', {
    method:'POST',
    headers:{'Content-Type':'application/json'},
    body: JSON.stringify({ model: model, duration: $('dur').value + 's', aspect_ratio: $('ar').value })
  }).then(function(r){
    if (!r.ok) return null;
    return r.json().then(function(j){ return typeof j.quote === 'number' ? j.quote : null; });
  }).catch(function(){ return null; });
}

function encolar(model, prompt, key){
  return fetch(API + '/video/queue', {
    method:'POST',
    headers:{'Content-Type':'application/json','Authorization':'Bearer ' + key},
    body: JSON.stringify({
      model: model,
      prompt: prompt,
      duration: $('dur').value + 's',
      aspect_ratio: $('ar').value
    })
  }).then(function(r){
    return r.text().then(function(txt){
      var j = {};
      try { j = JSON.parse(txt); } catch(e){}
      if (!r.ok) {
        var err = new Error((j && (j.error || j.message)) || ('Error ' + r.status));
        err.status = r.status;
        throw err;
      }
      return j;
    });
  });
}

function esperar(model, queue_id, download_url, key){
  var intento = 0;
  function paso(){
    intento++;
    if (intento > 90) return Promise.reject(new Error('Tardó demasiado.'));
    return new Promise(function(res){ setTimeout(res, 6000); }).then(function(){
      return fetch(API + '/video/retrieve', {
        method:'POST',
        headers:{'Content-Type':'application/json','Authorization':'Bearer ' + key},
        body: JSON.stringify({ model: model, queue_id: queue_id })
      });
    }).then(function(r){
      var ct = r.headers.get('content-type') || '';
      if (r.ok && ct.indexOf('video/') === 0) {
        return r.blob().then(function(b){ return { blob: b }; });
      }
      return r.text().then(function(txt){
        var j = {};
        try { j = JSON.parse(txt); } catch(e){}
        var st = String(j.status || j.state || '').toUpperCase();
        if (st === 'COMPLETED' && (j.download_url || download_url)) {
          var u = j.download_url || download_url;
          return fetch(u).then(function(g){
            if (g.ok) return g.blob().then(function(b){ return { blob: b }; });
            return { url: u };
          }).catch(function(){ return { url: u }; });
        }
        if (st) log('  ' + st.toLowerCase() + '…');
        if (st === 'FAILED' || st === 'ERROR' || st === 'CANCELLED') throw new Error('Falló: ' + txt);
        if (!r.ok && r.status !== 429 && r.status !== 502 && r.status !== 503) throw new Error('Falló: ' + txt);
        return paso();
      });
    });
  }
  return paso();
}

function mostrar(blob, url, nombre){
  var src = url || URL.createObjectURL(blob);
  $('out').innerHTML = '';
  var v = document.createElement('video');
  v.src = src; v.controls = true; v.playsInline = true; v.autoplay = true;
  $('out').appendChild(v);
  var a = document.createElement('a');
  a.className = 'dl'; a.href = src; a.download = 'video.mp4'; a.target = '_blank';
  a.textContent = 'Descargar vídeo';
  $('out').appendChild(a);
  log('Listo con ' + nombre + '.', 'o');
}

function generar(){
  var key = $('key').value.trim();
  var idea = $('idea').value.trim();
  if (!key) { log('Pega tu clave API arriba y dale a Guardar.', 'e'); return; }
  if (!idea) { log('Escribe primero tu idea.', 'e'); return; }

  $('go').disabled = true;
  $('log').innerHTML = '';
  $('out').innerHTML = '<p class="hint">Generando… puede tardar un par de minutos.</p>';

  var prompt = buildPrompt();
  var iElegido = 0;
  MODELOS.forEach(function(m, i){ if (m.id === $('model').value) iElegido = i; });

  var cadena = [MODELOS[iElegido]].concat(MODELOS.slice(0, iElegido).reverse());
  var ultimoError = null;
  var idx = 0;

  function siguiente(){
    if (idx >= cadena.length) {
      $('go').disabled = false;
      $('out').innerHTML = '<p class="hint">No salió esta vez. Prueba otra vez o usa "Copiar prompt".</p>';
      if (ultimoError && !/Insufficient|balance/i.test(ultimoError.message)) log('Último error: ' + ultimoError.message, 'e');
      return;
    }
    var m = cadena[idx++];
    log('Probando ' + m.nom + '…');

    presupuesto(m.id).then(function(real){
      if (real !== null) log('  coste $' + real.toFixed(3));
      return encolar(m.id, prompt, key);
    }).then(function(job){
      var qid = job.queue_id || job.id || job.request_id;
      if (!qid) throw new Error('Respuesta sin identificador.');
      log('En cola con ' + m.nom + '. Esperando…', 'o');
      return esperar(m.id, qid, job.download_url, key).then(function(res){
        mostrar(res.blob, res.url, m.nom);
        $('go').disabled = false;
      });
    }).catch(function(e){
      ultimoError = e;
      if (e.status === 402) log('  sin saldo para este, bajo a uno más barato.', 'e');
      else if (e.status === 404) log('  modelo no disponible, pruebo otro.', 'e');
      else log('  ' + e.message, 'e');
      siguiente();
    });
  }

  siguiente();
}
</script>
</body>
</html>
