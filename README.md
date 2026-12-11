# Ai-storytelling-bot
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>AI Storytelling Bot: Multi-JSON &amp; LLM</title>
  <script src="https://cdn.tailwindcss.com/3.4.17"></script>
  <style>
    body {
      font-family: 'Inter', system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
    }
    pre {
      tab-size: 2;
    }
    .code-comment { color: #64748b; font-style: italic; }
    .code-keyword { color: #7c3aed; font-weight: 600; }
    .code-string { color: #059669; }
    .code-fn { color: #2563eb; }
  </style>
</head>
<body class="bg-slate-50 text-slate-900 min-h-screen flex flex-col">
  <!-- Header -->
  <header class="bg-white border-b border-slate-200 px-4 py-3 sm:px-6">
    <div class="max-w-7xl mx-auto flex flex-wrap items-center justify-between gap-3">
      <div>
        <h1 class="text-lg sm:text-xl font-bold text-slate-900">AI Storytelling Bot</h1>
        <p class="text-xs sm:text-sm text-slate-500">Switch between multiple JSON story packs, or compare keyword rules with a language model.</p>
      </div>
      <div class="flex items-center gap-2">
        <div class="inline-flex rounded-lg bg-slate-100 p-1 border border-slate-200" role="group" aria-label="Chatbot Mode">
          <button id="btn-mode-rule" type="button" class="px-3 py-1.5 text-xs sm:text-sm font-medium rounded-md bg-white text-slate-900 shadow-sm transition">
            Rule-Based
          </button>
          <button id="btn-mode-llm" type="button" class="px-3 py-1.5 text-xs sm:text-sm font-medium rounded-md text-slate-600 hover:text-slate-900 transition">
            LLM Mode (Simulated)
          </button>
        </div>
        <button id="btn-reset" type="button" class="px-3 py-1.5 text-xs sm:text-sm font-medium text-slate-600 hover:text-slate-900 bg-white border border-slate-200 rounded-lg hover:bg-slate-50 transition">
          Reset
        </button>
      </div>
    </div>
  </header>

  <!-- Main Workspace -->
  <main class="flex-1 max-w-7xl w-full mx-auto p-4 sm:p-6 grid grid-cols-1 lg:grid-cols-12 gap-5">
    <!-- Left Column: Interactive Story Chat -->
    <section class="lg:col-span-6 flex flex-col bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden min-h-[520px] lg:h-[calc(100vh-130px)]">
      <!-- Mode Banner + Story Pack Selector + System Instruction -->
      <div class="px-4 py-3 bg-slate-50 border-b border-slate-200 space-y-2.5">
        <div class="flex flex-wrap items-center justify-between gap-2">
          <span id="mode-badge" class="inline-flex items-center gap-1.5 px-2.5 py-0.5 rounded-full text-xs font-medium bg-amber-100 text-amber-800">
            <span class="w-1.5 h-1.5 rounded-full bg-amber-500"></span>
            Rule-Based: Matches story keywords only
          </span>
          <div class="flex items-center gap-2 text-xs text-slate-500">
            <span>Context: <strong id="token-count" class="text-slate-800">0</strong> est. tokens</span>
            <span>&middot;</span>
            <span><strong id="turn-count" class="text-slate-800">0</strong> turns</span>
          </div>
        </div>

        <!-- Multi-JSON Story Pack Selector -->
        <div class="flex flex-wrap items-center justify-between gap-2 pt-0.5">
          <label for="pack-select" class="text-xs font-semibold text-slate-700">
            Linked Story JSON:
          </label>
          <div class="flex flex-1 items-center gap-2 min-w-[200px]">
            <select id="pack-select" class="flex-1 text-xs px-2.5 py-1.5 rounded-md border border-slate-300 bg-white focus:outline-none focus:ring-2 focus:ring-indigo-500">
              <option value="fantasy">Fantasy Kingdom (./stories/fantasy.json)</option>
              <option value="scifi">Space Station (./stories/scifi.json)</option>
              <option value="mystery">Midnight Manor (./stories/mystery.json)</option>
            </select>
            <span id="pack-source-badge" class="text-[11px] px-2 py-0.5 rounded bg-slate-200 text-slate-700 font-mono">built-in</span>
          </div>
        </div>

        <!-- System Prompt Editor (active in LLM mode) -->
        <div id="system-prompt-box" class="hidden pt-0.5">
          <label for="system-prompt-input" class="block text-xs font-semibold text-slate-700 mb-1">
            System Instruction (sets the storyteller's style &amp; rules)
          </label>
          <div class="flex gap-2">
            <input id="system-prompt-input" type="text"
              value="You are an imaginative fantasy storyteller. Continue the tale in 2-3 vivid sentences based on the reader's choice."
              class="flex-1 text-xs px-2.5 py-1.5 rounded-md border border-slate-300 bg-white focus:outline-none focus:ring-2 focus:ring-indigo-500" />
          </div>
        </div>
      </div>

      <!-- Messages List -->
      <div id="chat-messages" class="flex-1 overflow-y-auto p-4 space-y-3 bg-white">
        <!-- Populated by JS -->
      </div>

      <!-- Starter Prompts -->
      <div id="starter-prompts" class="px-4 py-2 bg-slate-50 border-t border-slate-100 flex flex-wrap gap-1.5">
        <button type="button" data-prompt="Start a story" class="quick-prompt text-xs px-2.5 py-1 rounded-full bg-white border border-slate-200 text-slate-700 hover:bg-slate-100 transition">
          "Start a story"
        </button>
        <button type="button" data-prompt="Enter the dark forest" class="quick-prompt text-xs px-2.5 py-1 rounded-full bg-white border border-slate-200 text-slate-700 hover:bg-slate-100 transition">
          "Enter the dark forest"
        </button>
        <button type="button" data-prompt="Befriend the dragon" class="quick-prompt text-xs px-2.5 py-1 rounded-full bg-white border border-slate-200 text-slate-700 hover:bg-slate-100 transition">
          "Befriend the dragon"
        </button>
        <button type="button" data-prompt="What happened so far?" class="quick-prompt text-xs px-2.5 py-1 rounded-full bg-white border border-slate-200 text-slate-700 hover:bg-slate-100 transition">
          "What happened so far?"
        </button>
      </div>

      <!-- Input Form -->
      <form id="chat-form" class="p-3 bg-white border-t border-slate-200 flex gap-2">
        <input id="chat-input" type="text" placeholder="Tell the storyteller what happens next..." autocomplete="off"
          class="flex-1 px-3.5 py-2 text-sm rounded-lg border border-slate-300 focus:outline-none focus:ring-2 focus:ring-indigo-500" />
        <button type="submit" class="px-4 py-2 text-sm font-medium text-white bg-indigo-600 hover:bg-indigo-700 rounded-lg transition">
          Send
        </button>
      </form>
    </section>

    <!-- Right Column: Annotated Code & Live State -->
    <section class="lg:col-span-6 flex flex-col bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden min-h-[520px] lg:h-[calc(100vh-130px)]">
      <!-- Tabs -->
      <div class="flex items-center justify-between px-4 py-2.5 bg-slate-50 border-b border-slate-200 overflow-x-auto">
        <div class="flex gap-1 whitespace-nowrap" role="tablist">
          <button id="tab-rule-code" type="button" class="px-3 py-1.5 text-xs font-semibold rounded-md bg-white text-indigo-600 shadow-sm border border-slate-200">
            1. Rule-Based Code
          </button>
          <button id="tab-llm-code" type="button" class="px-3 py-1.5 text-xs font-semibold rounded-md text-slate-600 hover:text-slate-900">
            2. LLM API Code
          </button>
          <button id="tab-context" type="button" class="px-3 py-1.5 text-xs font-semibold rounded-md text-slate-600 hover:text-slate-900">
            3. Live Context
          </button>
          <button id="tab-json" type="button" class="px-3 py-1.5 text-xs font-semibold rounded-md text-slate-600 hover:text-slate-900">
            4. Story JSON
          </button>
        </div>
      </div>

      <!-- Tab Panels -->
      <div class="flex-1 overflow-y-auto p-4 bg-slate-900 text-slate-100 text-xs leading-relaxed font-mono">
        <!-- Panel 1: Rule-Based Code -->
        <div id="panel-rule-code" class="space-y-3">
          <div id="rule-match-banner" class="p-2.5 rounded-lg bg-slate-800 border border-slate-700 text-slate-300 font-sans text-xs">
            Send a story choice in <strong>Rule-Based</strong> mode to see which keyword rule matches.
          </div>
          <pre class="overflow-x-auto whitespace-pre-wrap"><span class="code-comment">// 1. Load rules from any linked JSON file (e.g. ./stories/fantasy.json).</span>
<span class="code-keyword">async function</span> <span class="code-fn">loadStoryPack</span>(jsonUrl) {
  <span class="code-keyword">const</span> res = <span class="code-keyword">await</span> <span class="code-fn">fetch</span>(jsonUrl);
  <span class="code-keyword">const</span> pack = <span class="code-keyword">await</span> res.json();
  rules = pack.rules;
  systemInstruction = pack.systemInstruction;
}

<span class="code-comment">// 2. Check the reader's message against each keyword list in the active pack.</span>
<span class="code-keyword">function</span> <span class="code-fn">getRuleBasedReply</span>(userText) {
  <span class="code-keyword">const</span> lower = userText.toLowerCase();

  <span class="code-keyword">for</span> (<span class="code-keyword">const</span> rule <span class="code-keyword">of</span> rules) {
    <span class="code-keyword">const</span> matched = rule.keywords.find(word =&gt; lower.includes(word));
    <span class="code-keyword">if</span> (matched) {
      <span class="code-keyword">return</span> rule.reply; <span class="code-comment">// Plays the fixed scene from the JSON pack!</span>
    }
  }

  <span class="code-comment">// 3. If the reader invents something not in the JSON, it gets stuck.</span>
  <span class="code-keyword">return</span> <span class="code-string">"The storyteller doesn't have a script for that!"</span>;
}</pre>
        </div>

        <!-- Panel 2: LLM Connection Code -->
        <div id="panel-llm-code" class="hidden space-y-3">
          <div class="p-2.5 rounded-lg bg-slate-800 border border-slate-700 text-slate-300 font-sans text-xs">
            To turn this into an open-ended AI storyteller, replace <code class="text-amber-300">getRuleBasedReply()</code> with an API call that sends your <strong>storyteller persona</strong> and the <strong>story so far</strong>.
          </div>
          <pre class="overflow-x-auto whitespace-pre-wrap"><span class="code-comment">// Keep every turn of the story in an array so the plot stays consistent.</span>
<span class="code-keyword">const</span> conversationHistory = [];

<span class="code-keyword">async function</span> <span class="code-fn">getLLMReply</span>(userText, systemPrompt) {
  <span class="code-comment">// 1. Add what the reader just did to the story history.</span>
  conversationHistory.push({ role: <span class="code-string">"user"</span>, content: userText });

  <span class="code-comment">// 2. Send the storyteller's instructions + full story so far to your server.</span>
  <span class="code-keyword">const</span> response = <span class="code-keyword">await</span> <span class="code-fn">fetch</span>(<span class="code-string">"/api/chat"</span>, {
    method: <span class="code-string">"POST"</span>,
    headers: { <span class="code-string">"Content-Type"</span>: <span class="code-string">"application/json"</span> },
    body: JSON.stringify({
      model: <span class="code-string">"gemini-2.5-flash"</span>,
      systemInstruction: systemPrompt, <span class="code-comment">// Loaded from active JSON pack</span>
      messages: conversationHistory,    <span class="code-comment">// Keeps characters &amp; plot in memory</span>
      temperature: 0.9                  <span class="code-comment">// Higher = more creative twists</span>
    })
  });

  <span class="code-keyword">const</span> data = <span class="code-keyword">await</span> response.json();

  <span class="code-comment">// 3. Save the new story beat so the next turn remembers what happened.</span>
  conversationHistory.push({ role: <span class="code-string">"assistant"</span>, content: data.reply });
  <span class="code-keyword">return</span> data.reply;
}</pre>
        </div>

        <!-- Panel 3: Live Context Inspector -->
        <div id="panel-context" class="hidden space-y-3">
          <div class="p-2.5 rounded-lg bg-slate-800 border border-slate-700 text-slate-300 font-sans text-xs">
            A language model doesn't remember earlier chapters by itself—your app sends this entire <code class="text-amber-300">messages</code> list on every turn so the plot continues smoothly.
          </div>
          <pre id="context-json" class="overflow-x-auto whitespace-pre-wrap text-emerald-300"></pre>
        </div>

        <!-- Panel 4: Multi-JSON Link & Editor -->
        <div id="panel-json" class="hidden space-y-3">
          <div class="p-2.5 rounded-lg bg-slate-800 border border-slate-700 text-slate-300 font-sans text-xs space-y-2">
            <div class="flex flex-wrap items-center justify-between gap-2">
              <span>Active file: <code id="active-json-path" class="text-amber-300">./stories/fantasy.json</code></span>
              <div class="flex gap-2">
                <button id="btn-apply-json" type="button" class="px-2.5 py-1 rounded bg-indigo-600 hover:bg-indigo-500 text-white text-xs font-medium transition">
                  Apply JSON
                </button>
                <button id="btn-copy-json" type="button" class="px-2.5 py-1 rounded bg-slate-700 hover:bg-slate-600 text-slate-100 text-xs font-medium transition">
                  Copy JSON
                </button>
              </div>
            </div>
            <!-- Link an external HTTPS JSON URL (e.g. GitHub raw URL) -->
            <div class="flex gap-2 pt-1">
              <input id="custom-json-url" type="url" placeholder="https://raw.githubusercontent.com/.../custom-story.json"
                class="flex-1 px-2.5 py-1.5 rounded bg-slate-900 border border-slate-700 text-slate-100 text-xs font-mono focus:outline-none focus:ring-2 focus:ring-indigo-500" />
              <button id="btn-load-url" type="button" class="px-2.5 py-1.5 rounded bg-emerald-700 hover:bg-emerald-600 text-white text-xs font-medium transition whitespace-nowrap">
                Load JSON URL
              </button>
            </div>
          </div>
          <div id="json-status" class="hidden font-sans text-xs px-2.5 py-1.5 rounded"></div>
          <textarea id="story-json-editor" rows="15" spellcheck="false"
            class="w-full p-3 rounded-lg bg-slate-950 border border-slate-700 text-emerald-300 font-mono text-xs focus:outline-none focus:ring-2 focus:ring-indigo-500"></textarea>
        </div>
      </div>
    </section>
  </main>

  <script>
    // --- Built-in Multi-JSON Story Packs (mirroring ./stories/*.json in GitHub) ---
    const BUILTIN_PACKS = {
      fantasy: {
        path: "./stories/fantasy.json",
        systemInstruction: "You are an imaginative fantasy storyteller. Continue the tale in 2-3 vivid sentences based on the reader's choice.",
        starters: ["Start a story", "Enter the dark forest", "Befriend the dragon", "What happened so far?"],
        rules: [
          {
            keywords: ["start", "begin", "hello", "hi"],
            reply: "You stand at the edge of an ancient kingdom. Ahead lies a dark forest and a distant castle."
          },
          {
            keywords: ["forest", "trees", "woods"],
            reply: "Tall pines block the sunlight. You spot glowing footprints leading toward a hidden cave."
          },
          {
            keywords: ["dragon", "cave", "befriend"],
            reply: "A silver dragon curls around a pile of old books—and offers you a cup of tea!"
          },
          {
            keywords: ["castle", "door", "king"],
            reply: "The castle gates creak open, revealing a quiet courtyard lit by floating lanterns."
          }
        ]
      },
      scifi: {
        path: "./stories/scifi.json",
        systemInstruction: "You are a sci-fi narrator aboard a deep-space station. Continue the story in 2-3 crisp sentences based on the reader's choice.",
        starters: ["Start a story", "Check the airlock", "Talk to the android", "What happened so far?"],
        rules: [
          {
            keywords: ["start", "begin", "hello", "hi"],
            reply: "Alarm lights pulse softly across Deck 7 of Orbital Station Vega. An unknown signal is coming from the airlock."
          },
          {
            keywords: ["airlock", "door", "signal"],
            reply: "Through the viewport, a tiny silver probe taps against the glass in a steady Morse-code rhythm."
          },
          {
            keywords: ["android", "robot", "ai"],
            reply: "The ship's android tilts its head: 'That frequency hasn't been used since the first Mars colony.'"
          },
          {
            keywords: ["nebula", "bridge", "engine"],
            reply: "Outside the bridge, violet nebula dust swirls around the solar sails like a silent storm."
          }
        ]
      },
      mystery: {
        path: "./stories/mystery.json",
        systemInstruction: "You are a cozy mystery storyteller set in a rainy manor. Continue the investigation in 2-3 intriguing sentences.",
        starters: ["Start a story", "Search the library", "Inspect the locked desk", "What happened so far?"],
        rules: [
          {
            keywords: ["start", "begin", "hello", "hi"],
            reply: "Rain taps against the tall windows of Blackwood Manor. The missing heirloom was last seen in the library."
          },
          {
            keywords: ["library", "book", "books"],
            reply: "One leather-bound volume sits slightly pulled out, revealing a faint brass keyhole behind the shelf."
          },
          {
            keywords: ["desk", "key", "lock"],
            reply: "Inside the desk drawer lies an old train ticket stamped with tonight's date and a torn note."
          },
          {
            keywords: ["detective", "clue", "butler"],
            reply: "The butler glances at the grandfather clock: 'Strange—it stopped at midnight, yet I wound it myself.'"
          }
        ]
      }
    };

    // --- State ---
    let mode = "rule"; // "rule" | "llm"
    let activePackKey = "fantasy";
    let activeJsonPath = BUILTIN_PACKS.fantasy.path;
    let rules = BUILTIN_PACKS.fantasy.rules.slice();
    let messages = []; // { role: "user" | "assistant", content: string, meta?: string }

    // --- DOM References ---
    const chatMessagesEl = document.getElementById("chat-messages");
    const chatForm = document.getElementById("chat-form");
    const chatInput = document.getElementById("chat-input");
    const btnModeRule = document.getElementById("btn-mode-rule");
    const btnModeLlm = document.getElementById("btn-mode-llm");
    const btnReset = document.getElementById("btn-reset");
    const modeBadge = document.getElementById("mode-badge");
    const packSelect = document.getElementById("pack-select");
    const packSourceBadge = document.getElementById("pack-source-badge");
    const starterPromptsEl = document.getElementById("starter-prompts");
    const systemPromptBox = document.getElementById("system-prompt-box");
    const systemPromptInput = document.getElementById("system-prompt-input");
    const tokenCountEl = document.getElementById("token-count");
    const turnCountEl = document.getElementById("turn-count");
    const ruleMatchBanner = document.getElementById("rule-match-banner");
    const contextJsonEl = document.getElementById("context-json");

    const tabRuleCode = document.getElementById("tab-rule-code");
    const tabLlmCode = document.getElementById("tab-llm-code");
    const tabContext = document.getElementById("tab-context");
    const tabJson = document.getElementById("tab-json");
    const panelRuleCode = document.getElementById("panel-rule-code");
    const panelLlmCode = document.getElementById("panel-llm-code");
    const panelContext = document.getElementById("panel-context");
    const panelJson = document.getElementById("panel-json");

    const activeJsonPathEl = document.getElementById("active-json-path");
    const storyJsonEditor = document.getElementById("story-json-editor");
    const customJsonUrlInput = document.getElementById("custom-json-url");
    const btnLoadUrl = document.getElementById("btn-load-url");
    const btnApplyJson = document.getElementById("btn-apply-json");
    const btnCopyJson = document.getElementById("btn-copy-json");
    const jsonStatusEl = document.getElementById("json-status");

    function applyPackData(pack, pathLabel, sourceLabel) {
      if (typeof pack.systemInstruction === "string" && pack.systemInstruction.trim()) {
        systemPromptInput.value = pack.systemInstruction.trim();
      }
      if (Array.isArray(pack.rules) && pack.rules.length > 0) {
        rules = pack.rules;
      }
      activeJsonPath = pathLabel;
      activeJsonPathEl.textContent = pathLabel;
      packSourceBadge.textContent = sourceLabel;
      if (Array.isArray(pack.starters) && pack.starters.length > 0) {
        renderStarterPrompts(pack.starters);
      }
      syncStoryJsonEditor();
      renderChat();
    }

    // Load a pack from its linked ./stories/<name>.json on GitHub Pages, falling back to built-in
    async function selectStoryPack(key) {
      activePackKey = key;
      const fallback = BUILTIN_PACKS[key] || BUILTIN_PACKS.fantasy;
      messages = [];
      ruleMatchBanner.innerHTML = 'Send a story choice in <strong>Rule-Based</strong> mode to see which keyword rule matches.';

      // Apply built-in immediately so UI updates without delay
      applyPackData(fallback, fallback.path, "built-in");

      // If hosted on GitHub Pages, fetch the linked JSON file to pick up any repo edits
      try {
        const res = await fetch(fallback.path);
        if (!res.ok) return;
        const remotePack = await res.json();
        if (activePackKey === key && Array.isArray(remotePack.rules)) {
          applyPackData(remotePack, fallback.path, "linked JSON");
        }
      } catch (_err) {
        // Standalone preview uses embedded fallback
      }
    }

    function renderStarterPrompts(starters) {
      starterPromptsEl.innerHTML = starters.map(text => `
        <button type="button" data-prompt="${escapeHtml(text)}" class="quick-prompt text-xs px-2.5 py-1 rounded-full bg-white border border-slate-200 text-slate-700 hover:bg-slate-100 transition">
          "${escapeHtml(text)}"
        </button>
      `).join("");
    }

    function syncStoryJsonEditor() {
      const config = {
        systemInstruction: systemPromptInput.value,
        rules
      };
      storyJsonEditor.value = JSON.stringify(config, null, 2);
    }

    function showJsonStatus(msg, isError) {
      jsonStatusEl.textContent = msg;
      jsonStatusEl.className = `font-sans text-xs px-2.5 py-1.5 rounded ${
        isError ? "bg-rose-950 text-rose-200 border border-rose-800" : "bg-emerald-950 text-emerald-200 border border-emerald-800"
      }`;
      jsonStatusEl.classList.remove("hidden");
    }

    // Rough token estimator (~4 characters per token in English)
    function estimateTokens(text) {
      if (!text) return 0;
      return Math.max(1, Math.ceil(text.trim().length / 4));
    }

    function getTotalContextTokens() {
      let total = mode === "llm" ? estimateTokens(systemPromptInput.value) : 0;
      for (const m of messages) {
        total += estimateTokens(m.content);
      }
      return total;
    }

    // Rule-based storytelling engine
    function getRuleBasedReply(userText) {
      const lower = userText.toLowerCase();
      for (const rule of rules) {
        const matched = Array.isArray(rule.keywords) && rule.keywords.find(k => lower.includes(String(k).toLowerCase()));
        if (matched) {
          return {
            reply: rule.reply,
            meta: `Matched keyword "${matched}" in ${activeJsonPath}`
          };
        }
      }
      const sample = rules.slice(0, 3).map(r => r.keywords && r.keywords[0]).filter(Boolean).map(w => `'${w}'`).join(", ");
      return {
        reply: `The storyteller doesn't have a script for that! Try ${sample || "'start'"}.`,
        meta: "No keyword matched (fallback)"
      };
    }

    // Simulated LLM storytelling engine
    function getSimulatedLLMReply(userText, systemPrompt, history) {
      const lower = userText.toLowerCase();
      const priorUserMessages = history.filter(m => m.role === "user").slice(0, -1);

      if (lower.includes("so far") || lower.includes("remember") || lower.includes("recap")) {
        if (priorUserMessages.length === 0) {
          return {
            reply: "Our tale hasn't begun yet! Tell me where your character starts, or click 'Start a story'.",
            meta: "Read messages[] (0 prior reader turns)"
          };
        }
        const steps = priorUserMessages.map(m => `"${m.content}"`).join(" → ");
        return {
          reply: `Story recap from your context memory: you began with ${steps}. Because the app re-sends earlier turns, I can weave your past choices into the next chapter!`,
          meta: `Read messages[] (${priorUserMessages.length} prior turn${priorUserMessages.length > 1 ? "s" : ""})`
        };
      }

      if (lower.includes("start") || lower.includes("begin")) {
        const firstRule = rules[0];
        return {
          reply: firstRule ? firstRule.reply + " What do you do next?" : "Your story begins at a quiet crossroads under a starlit sky. What do you do next?",
          meta: `Applied systemInstruction ("${systemPrompt.slice(0, 32)}...")`
        };
      }

      // Check if any rule keyword gives a thematic anchor, then expand creatively
      for (const rule of rules) {
        const matched = Array.isArray(rule.keywords) && rule.keywords.find(k => lower.includes(String(k).toLowerCase()));
        if (matched) {
          return {
            reply: `${rule.reply} Sensing your curiosity, the scene shifts around you—waiting for your next move.`,
            meta: `Blended pack theme ("${matched}") + systemInstruction`
          };
        }
      }

      const prevNote = priorUserMessages.length > 0
        ? `Building on your earlier choice ("${priorUserMessages[priorUserMessages.length - 1].content}"), `
        : "";

      return {
        reply: `${prevNote}your action ("${userText}") sends a ripple through the scene—revealing a clue you hadn't noticed before. What's your next move?`,
        meta: `Simulated LLM (${priorUserMessages.length} prior turn${priorUserMessages.length === 1 ? "" : "s"} in context)`
      };
    }

    function escapeHtml(str) {
      return String(str)
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;");
    }

    function renderChat() {
      if (messages.length === 0) {
        chatMessagesEl.innerHTML = `
          <div class="text-center py-10 px-4 text-slate-400 text-sm">
            <p class="font-medium text-slate-600 mb-1">Begin your interactive story</p>
            <p class="text-xs">Switch packs above to test different JSON files, or toggle to <strong>LLM Mode</strong> to steer the plot anywhere you like.</p>
          </div>
        `;
      } else {
        chatMessagesEl.innerHTML = messages.map(m => {
          const isUser = m.role === "user";
          return `
            <div class="flex flex-col ${isUser ? "items-end" : "items-start"}">
              <div class="max-w-[85%] rounded-2xl px-3.5 py-2.5 text-sm ${
                isUser
                  ? "bg-indigo-600 text-white rounded-br-sm"
                  : "bg-slate-100 text-slate-800 rounded-bl-sm"
              }">
                ${escapeHtml(m.content)}
              </div>
              ${m.meta ? `<span class="text-[11px] text-slate-400 mt-1 px-1">${escapeHtml(m.meta)}</span>` : ""}
            </div>
          `;
        }).join("");
        chatMessagesEl.scrollTop = chatMessagesEl.scrollHeight;
      }

      tokenCountEl.textContent = getTotalContextTokens();
      turnCountEl.textContent = messages.filter(m => m.role === "user").length;
      renderContextInspector();
    }

    function renderContextInspector() {
      const payload = {
        mode,
        storyPack: activeJsonPath,
        ...(mode === "llm" ? { systemInstruction: systemPromptInput.value } : {}),
        messages: messages.map(m => ({ role: m.role, content: m.content }))
      };
      contextJsonEl.textContent = JSON.stringify(payload, null, 2);
    }

    function setMode(newMode) {
      mode = newMode;
      if (mode === "rule") {
        btnModeRule.className = "px-3 py-1.5 text-xs sm:text-sm font-medium rounded-md bg-white text-slate-900 shadow-sm transition";
        btnModeLlm.className = "px-3 py-1.5 text-xs sm:text-sm font-medium rounded-md text-slate-600 hover:text-slate-900 transition";
        modeBadge.className = "inline-flex items-center gap-1.5 px-2.5 py-0.5 rounded-full text-xs font-medium bg-amber-100 text-amber-800";
        modeBadge.innerHTML = '<span class="w-1.5 h-1.5 rounded-full bg-amber-500"></span>Rule-Based: Matches story keywords only';
        systemPromptBox.classList.add("hidden");
        setActiveTab("rule");
      } else {
        btnModeLlm.className = "px-3 py-1.5 text-xs sm:text-sm font-medium rounded-md bg-white text-slate-900 shadow-sm transition";
        btnModeRule.className = "px-3 py-1.5 text-xs sm:text-sm font-medium rounded-md text-slate-600 hover:text-slate-900 transition";
        modeBadge.className = "inline-flex items-center gap-1.5 px-2.5 py-0.5 rounded-full text-xs font-medium bg-indigo-100 text-indigo-800";
        modeBadge.innerHTML = '<span class="w-1.5 h-1.5 rounded-full bg-indigo-600"></span>LLM Mode: Adapts to your story';
        systemPromptBox.classList.remove("hidden");
        setActiveTab("llm");
      }
      renderChat();
    }

    function setActiveTab(tab) {
      const activeClass = "px-3 py-1.5 text-xs font-semibold rounded-md bg-white text-indigo-600 shadow-sm border border-slate-200";
      const inactiveClass = "px-3 py-1.5 text-xs font-semibold rounded-md text-slate-600 hover:text-slate-900";

      tabRuleCode.className = tab === "rule" ? activeClass : inactiveClass;
      tabLlmCode.className = tab === "llm" ? activeClass : inactiveClass;
      tabContext.className = tab === "context" ? activeClass : inactiveClass;
      tabJson.className = tab === "json" ? activeClass : inactiveClass;

      panelRuleCode.classList.toggle("hidden", tab !== "rule");
      panelLlmCode.classList.toggle("hidden", tab !== "llm");
      panelContext.classList.toggle("hidden", tab !== "context");
      panelJson.classList.toggle("hidden", tab !== "json");
    }

    function sendMessage(text) {
      const trimmed = text.trim();
      if (!trimmed) return;

      messages.push({ role: "user", content: trimmed });

      if (mode === "rule") {
        const result = getRuleBasedReply(trimmed);
        messages.push({ role: "assistant", content: result.reply, meta: result.meta });
        ruleMatchBanner.innerHTML = `Last check: <strong class="text-amber-300">${escapeHtml(result.meta)}</strong>`;
      } else {
        const result = getSimulatedLLMReply(trimmed, systemPromptInput.value, messages);
        messages.push({ role: "assistant", content: result.reply, meta: result.meta });
      }

      chatInput.value = "";
      renderChat();
    }

    // --- Event Listeners ---
    chatForm.addEventListener("submit", (e) => {
      e.preventDefault();
      sendMessage(chatInput.value);
    });

    // Event delegation for dynamically rendered starter prompt buttons
    starterPromptsEl.addEventListener("click", (e) => {
      const btn = e.target.closest(".quick-prompt");
      if (btn) {
        sendMessage(btn.getAttribute("data-prompt"));
      }
    });

    packSelect.addEventListener("change", () => {
      selectStoryPack(packSelect.value);
    });

    btnModeRule.addEventListener("click", () => setMode("rule"));
    btnModeLlm.addEventListener("click", () => setMode("llm"));

    btnReset.addEventListener("click", () => {
      messages = [];
      ruleMatchBanner.innerHTML = 'Send a story choice in <strong>Rule-Based</strong> mode to see which keyword rule matches.';
      renderChat();
    });

    systemPromptInput.addEventListener("input", () => {
      tokenCountEl.textContent = getTotalContextTokens();
      syncStoryJsonEditor();
      renderContextInspector();
    });

    tabRuleCode.addEventListener("click", () => setActiveTab("rule"));
    tabLlmCode.addEventListener("click", () => setActiveTab("llm"));
    tabContext.addEventListener("click", () => setActiveTab("context"));
    tabJson.addEventListener("click", () => setActiveTab("json"));

    btnApplyJson.addEventListener("click", () => {
      try {
        const parsed = JSON.parse(storyJsonEditor.value);
        if (!Array.isArray(parsed.rules)) {
          showJsonStatus("JSON must include a 'rules' array.", true);
          return;
        }
        applyPackData(parsed, activeJsonPath, "edited");
        showJsonStatus("Updated rules & system instruction from JSON.", false);
      } catch (err) {
        showJsonStatus("Invalid JSON: " + err.message, true);
      }
    });

    btnLoadUrl.addEventListener("click", async () => {
      const url = customJsonUrlInput.value.trim();
      if (!url.startsWith("https://")) {
        showJsonStatus("Please enter a public https:// JSON URL (for example, a raw GitHub link).", true);
        return;
      }
      try {
        showJsonStatus("Loading JSON...", false);
        const res = await fetch(url);
        if (!res.ok) throw new Error(`HTTP ${res.status}`);
        const parsed = await res.json();
        if (!Array.isArray(parsed.rules)) {
          showJsonStatus("Loaded JSON must include a 'rules' array.", true);
          return;
        }
        messages = [];
        applyPackData(parsed, url, "remote URL");
        showJsonStatus("Loaded external JSON story pack.", false);
      } catch (err) {
        showJsonStatus("Could not load JSON URL: " + err.message, true);
      }
    });

    btnCopyJson.addEventListener("click", async () => {
      try {
        if (navigator.clipboard && navigator.clipboard.writeText) {
          await navigator.clipboard.writeText(storyJsonEditor.value);
        } else {
          storyJsonEditor.select();
          document.execCommand("copy");
        }
        showJsonStatus("Copied JSON to clipboard.", false);
      } catch (_err) {
        storyJsonEditor.select();
        document.execCommand("copy");
        showJsonStatus("Copied JSON to clipboard.", false);
      }
    });

    // Initial render
    selectStoryPack("fantasy");
  </script>
</body>
</html>
```
