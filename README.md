<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>TermBot | Termos e Condições</title>
<style>
  :root { color-scheme: dark; --bg:#0b1020; --panel:#131b30; --panel2:#19243d; --line:#293653; --text:#edf2ff; --muted:#a7b3cc; --accent:#8b7cff; --good:#61d6a6; }
  * { box-sizing:border-box }
  body { margin:0; min-height:100vh; font-family:Inter,system-ui,Segoe UI,sans-serif; background:radial-gradient(circle at 15% 0%,#20264b 0,transparent 35%),var(--bg); color:var(--text); }
  header { display:flex; align-items:center; justify-content:space-between; gap:16px; padding:22px clamp(18px,5vw,64px); border-bottom:1px solid #ffffff12; }
  .brand { font-size:20px; font-weight:800; letter-spacing:.3px } .brand span { color:var(--accent) }
  .tag { color:var(--muted); font-size:13px; border:1px solid var(--line); padding:7px 11px; border-radius:99px }
  main { width:min(1100px,92vw); margin:42px auto 70px }
  .intro { margin-bottom:28px } h1 { font-size:clamp(28px,5vw,42px); margin:0 0 10px } .intro p { color:var(--muted); margin:0; line-height:1.6 }
  .layout { display:grid; grid-template-columns:1.05fr .95fr; gap:20px; align-items:start }
  .card { background:linear-gradient(180deg,#17213a,#111a2e); border:1px solid var(--line); border-radius:18px; padding:22px; box-shadow:0 18px 55px #0003 }
  h2 { margin:0 0 8px; font-size:19px } .hint { color:var(--muted); font-size:13px; line-height:1.5; margin:0 0 16px }
  label { display:block; font-size:13px; font-weight:700; margin:14px 0 8px; color:#dce5fa }
  textarea { width:100%; min-height:270px; resize:vertical; background:#0b1325; color:var(--text); border:1px solid #344363; border-radius:12px; padding:14px; font:14px/1.6 inherit; outline:none }
  textarea:focus { border-color:var(--accent); box-shadow:0 0 0 3px #8b7cff22 }
  input[type=text] { width:100%; background:#0b1325; color:var(--text); border:1px solid #344363; border-radius:10px; padding:12px; font:inherit }
  .actions { display:flex; flex-wrap:wrap; gap:10px; margin-top:14px }
  button { border:0; border-radius:10px; padding:11px 15px; font-weight:750; cursor:pointer; color:white; background:var(--accent) }
  button.secondary { background:#273552; color:#e4ebff } button:hover { filter:brightness(1.12) }
  .status { color:var(--good); font-size:12px; min-height:18px; margin-top:10px }
  .bot { background:#0d1629; border:1px solid var(--line); border-radius:14px; overflow:hidden }
  .bothead { display:flex; align-items:center; gap:10px; padding:14px; background:#1a2743; border-bottom:1px solid var(--line) }
  .avatar { width:34px;height:34px;display:grid;place-items:center;background:#8b7cff2b;border-radius:11px;font-size:18px }
  .bothead small { display:block;color:var(--muted);margin-top:2px }
  .chat { padding:16px; min-height:250px; max-height:410px; overflow:auto; display:flex; flex-direction:column; gap:12px }
  .bubble { max-width:95%; padding:12px 14px; border-radius:13px; background:#202d49; color:#e8eeff; font-size:14px; line-height:1.55; white-space:pre-wrap }
  .bubble.user { align-self:flex-end; background:#5146a5 }
  .terms-preview { max-height:230px; overflow:auto; border:1px solid var(--line); border-radius:10px; padding:12px; color:#cbd5eb; white-space:pre-wrap; font-size:13px; line-height:1.6; margin-top:12px }
  .accept { display:flex; gap:10px; align-items:flex-start; color:var(--muted); font-size:13px; line-height:1.5; margin-top:15px }
  .accept input { margin-top:3px; accent-color:var(--accent) }
  .foot { color:#7f8ca8; font-size:12px; text-align:center; margin-top:25px }
  @media(max-width:800px){ .layout{grid-template-columns:1fr} main{margin-top:28px} header{padding:18px 4vw} }
</style>
</head>
<body>
<header>
  <div class="brand">✦ Term<span>Bot</span></div>
  <div class="tag">Painel de demonstração</div>
</header>
<main>
  <section class="intro">
    <h1>Configure seus termos e condições</h1>
    <p>Edite o texto no painel à esquerda e veja como o bot apresenta os termos aos visitantes. O conteúdo fica salvo neste navegador.</p>
  </section>
  <section class="layout">
    <div class="card">
      <h2>Área para colocar os termos</h2>
      <p class="hint">Cole ou escreva seus termos e condições no campo abaixo. Este é o local principal que você pediu para editar.</p>
      <label for="siteName">Nome do serviço ou comunidade</label>
      <input id="siteName" type="text" placeholder="Ex.: Minha Comunidade" value="Minha Comunidade">
      <label for="termsInput">SEUS TERMOS E CONDIÇÕES</label>
      <textarea id="termsInput" placeholder="Cole aqui os seus termos e condições...

Exemplo:
1. Respeito entre os membros.
2. Não é permitido spam.
3. O uso do serviço implica concordância com estas regras."></textarea>
      <div class="actions">
        <button id="saveBtn">Salvar e atualizar bot</button>
        <button class="secondary" id="sampleBtn">Carregar exemplo</button>
        <button class="secondary" id="clearBtn">Limpar campo</button>
      </div>
      <div class="status" id="status" aria-live="polite"></div>
    </div>
    <div class="card">
      <h2>Prévia do bot</h2>
      <p class="hint">É assim que os visitantes verão a mensagem e poderão confirmar que leram os termos.</p>
      <div class="bot">
        <div class="bothead"><div class="avatar">✦</div><div><strong id="botTitle">Assistente de Termos</strong><small>● Online para apresentar as regras</small></div></div>
        <div class="chat" id="chat">
          <div class="bubble" id="welcome">Olá! Antes de continuar, confira os termos e condições abaixo.</div>
          <div class="bubble" id="termsBubble">Seus termos aparecerão aqui quando você salvar.</div>
        </div>
      </div>
      <div class="terms-preview" id="preview">A prévia dos termos aparecerá aqui.</div>
      <label class="accept"><input type="checkbox" id="acceptCheck"> Li e compreendi os termos e condições apresentados.</label>
      <div class="actions"><button id="continueBtn">Confirmar leitura</button></div>
      <div class="status" id="visitorStatus" aria-live="polite"></div>
    </div>
  </section>
  <p class="foot">TermBot é um modelo demonstrativo. A confirmação é local e não constitui assinatura eletrônica nem validação jurídica.</p>
</main>
<script>
const termsInput = document.getElementById('termsInput');
const siteName = document.getElementById('siteName');
const statusEl = document.getElementById('status');
const visitorStatus = document.getElementById('visitorStatus');
const sample = `1. Respeito: todos os usuários devem tratar os demais com respeito.\\n\\n2. Uso adequado: não utilize o serviço para atividades ilegais, abusivas ou que prejudiquem outras pessoas.\\n\\n3. Privacidade: não compartilhe informações pessoais de terceiros sem autorização.\\n\\n4. Atualizações: estes termos podem ser atualizados. Consulte esta página periodicamente.\\n\\n5. Concordância: ao continuar, você confirma que leu e aceita estes termos.`;
function updateBot() {
  const name = siteName.value.trim() || 'Meu serviço';
  const terms = termsInput.value.trim();
  document.getElementById('botTitle').textContent = `Assistente de ${name}`;
  document.getElementById('welcome').textContent = `Olá! Bem-vindo(a) a ${name}. Antes de continuar, leia os termos e condições apresentados.`;
  document.getElementById('termsBubble').textContent = terms || 'Nenhum termo foi adicionado ainda. Use a área de edição à esquerda.';
  document.getElementById('preview').textContent = terms || 'A prévia dos termos aparecerá aqui.';
  document.getElementById('acceptCheck').checked = false;
  visitorStatus.textContent = '';
}
document.getElementById('saveBtn').addEventListener('click', () => {
  localStorage.setItem('termbot_terms', termsInput.value);
  localStorage.setItem('termbot_name', siteName.value);
  updateBot();
  statusEl.textContent = '✓ Termos salvos neste navegador e prévia atualizada.';
});
document.getElementById('sampleBtn').addEventListener('click', () => {
  termsInput.value = sample;
  updateBot();
  statusEl.textContent = 'Exemplo carregado. Edite o texto e clique em salvar.';
});
document.getElementById('clearBtn').addEventListener('click', () => {
  termsInput.value = '';
  updateBot();
  statusEl.textContent = 'Campo limpo. Clique em salvar para atualizar a prévia.';
});
document.getElementById('continueBtn').addEventListener('click', () => {
  if (!termsInput.value.trim()) {
    visitorStatus.textContent = 'Adicione e salve os termos antes de confirmar.';
  } else if (!document.getElementById('acceptCheck').checked) {
    visitorStatus.textContent = 'Marque a caixa para confirmar que leu os termos.';
  } else {
    visitorStatus.textContent = '✓ Leitura confirmada nesta demonstração.';
  }
});
const savedTerms = localStorage.getItem('termbot_terms');
const savedName = localStorage.getItem('termbot_name');
if (savedTerms !== null) termsInput.value = savedTerms;
if (savedName) siteName.value = savedName;
updateBot();
</script>
</body>
</html>
