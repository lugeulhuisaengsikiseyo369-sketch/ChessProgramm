HTML
<section id="git-cheatsheet" class="py-10 md:py-14">
  <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
    <div class="glass-panel rounded-3xl border border-amber-500/20 p-6 sm:p-8 lg:p-10 space-y-6">
      <div class="flex flex-col md:flex-row md:items-end justify-between gap-4">
        <div>
          <span class="text-xs font-bold uppercase tracking-widest text-gold-400">Шпаргалка перед сдачей</span>
          <h2 class="font-display text-2xl sm:text-3xl font-extrabold text-white mt-1">
            КОМАНДЫ GIT И <span class="text-emerald-400">NETLIFY</span>
          </h2>
        </div>

        <div class="flex flex-wrap items-center gap-2">
          <input
            id="repoUrlInput"
            type="text"
            value="https://github.com/ИМЯ/имя-репозитория.git"
            aria-label="Ссылка на репозиторий GitHub"
            class="bg-obsidian-950 border border-slate-700 focus:border-gold-400 rounded-xl px-3.5 py-2 text-xs sm:text-sm text-white font-mono w-72 focus:outline-none"
          />
          <button
            type="button"
            onclick="copyCheatSheet()"
            class="btn-gold px-4 py-2 rounded-xl font-bold text-xs sm:text-sm"
          >
            📋 Копировать
          </button>
        </div>
      </div>

      <!-- Быстрые команды (init / add / commit -m / push) -->
      <div class="flex flex-wrap items-center gap-2">
        <button type="button" onclick="appendGitCmd('git init')" class="px-3 py-1.5 rounded-xl bg-obsidian-950 border border-slate-700 hover:border-gold-400 font-mono text-xs text-gold-400 transition">
          + git init
        </button>
        <button type="button" onclick="appendGitCmd('git add .')" class="px-3 py-1.5 rounded-xl bg-obsidian-950 border border-slate-700 hover:border-gold-400 font-mono text-xs text-gold-400 transition">
          + git add .
        </button>
        <button type="button" onclick="appendGitCmd('git commit -m \"Первая версия\"')" class="px-3 py-1.5 rounded-xl bg-obsidian-950 border border-slate-700 hover:border-gold-400 font-mono text-xs text-gold-400 transition">
          + git commit -m
        </button>
        <button type="button" onclick="appendGitCmd('git push')" class="px-3 py-1.5 rounded-xl bg-obsidian-950 border border-slate-700 hover:border-emerald-400 font-mono text-xs text-emerald-400 transition">
          + git push
        </button>
      </div>

      <pre id="gitCheatSheetBox" class="rounded-2xl bg-obsidian-950 border border-slate-800 p-4 sm:p-5 font-mono text-xs sm:text-sm text-emerald-300 overflow-x-auto leading-relaxed"></pre>

      <div class="grid grid-cols-1 md:grid-cols-2 gap-4 text-xs sm:text-sm text-slate-300">
        <div class="rounded-2xl bg-obsidian-950/80 border border-slate-800 p-4 space-y-1.5">
          <div class="font-bold text-gold-400">Подписи к коммитам</div>
          <div>❌ <code class="text-rose-300">"update"</code>, <code class="text-rose-300">"фикс"</code>, <code class="text-rose-300">"asdf"</code>, <code class="text-rose-300">"."</code></div>
          <div>✅ <code class="text-emerald-300">"Добавил тёмную тему"</code>, <code class="text-emerald-300">"Поменял палитру на свою"</code>, <code class="text-emerald-300">"Починил вёрстку на мобилке"</code></div>
        </div>

        <div class="rounded-2xl bg-obsidian-950/80 border border-slate-800 p-4 space-y-1.5">
          <div class="font-bold text-emerald-400">Деплой на Netlify</div>
          <div><strong class="text-white">Способ 1:</strong> netlify.com → Add new site → Deploy manually → перетащить папку.</div>
          <div><strong class="text-white">Способ 2:</strong> войти через GitHub → выбрать репо → автообновление при push.</div>
        </div>
      </div>
    </div>
  </div>
</section>

<script>
  const extraGitCmds = [];

  function buildCheatSheetText() {
    const repoInput = document.getElementById('repoUrlInput');
    const repoUrl = (repoInput?.value || '').trim() || 'https://github.com/ИМЯ/имя-репозитория.git';

    const lines = [
    
    }

    return lines.join('\n');
  }

  function appendGitCmd(cmd) {
    extraGitCmds.push(cmd);
    renderCheatSheet();
  }

  function renderCheatSheet() {
    const box = document.getElementById('gitCheatSheetBox');
    if (box) box.textContent = buildCheatSheetText();
  }

  function copyCheatSheet() {
    const text = buildCheatSheetText();
    if (navigator.clipboard) {
      navigator.clipboard.writeText(text);
    }
  }

  document.getElementById('repoUrlInput')?.addEventListener('input', renderCheatSheet);
  renderCheatSheet();
</script>
