<html>
<body>
<!--StartFragment--><html><head></head><body><h1>⚙️ How to Use / Cách sử dụng</h1><p>This guide explains how to effectively use <strong>Pilo Masterkit</strong> to initialize, control, and operate your AI-powered development workflow.</p><p>Tài liệu này hướng dẫn cách sử dụng <strong>Pilo Masterkit</strong> để khởi tạo, điều khiển và vận hành quy trình phát triển với AI.</p><hr><h2>🚀 1. Installation / Cài đặt</h2><p>Run the CLI using <code inline="">npx</code> (no installation required):</p><pre><code class="language-bash">npx @heyai-rules/pilo-masterkit@latest init
</code></pre><hr><h2>🧭 2. Interactive Setup (Recommended)</h2><p>The CLI will guide you through a configuration wizard:</p><h3>You will select:</h3><ul><li><p><strong>Language</strong>: <code inline="">English</code> / <code inline="">Tiếng Việt</code></p></li><li><p><strong>Product Type</strong>:</p><ul><li><p>Landing Page</p></li><li><p>Web App</p></li><li><p>Mobile App</p></li><li><p>Desktop App</p></li><li><p>API / SDK</p></li><li><p>Research Project</p></li></ul></li><li><p><strong>Deployment Target</strong>:</p><ul><li><p>Vercel</p></li><li><p>GitHub Pages</p></li><li><p>Docker</p></li><li><p>Custom</p></li></ul></li><li><p><strong>AI Host</strong>:</p><ul><li><p>Claude</p></li><li><p>Gemini</p></li><li><p>Generic Agents</p></li></ul></li><li><p><strong>Agent Name (Optional)</strong>:</p><ul><li><p>Used for personalized command triggers</p></li></ul></li></ul><hr><h2>⚙️ 3. Output Structure / Cấu trúc sau khi tạo</h2><p>After setup, the system generates:</p><pre><code>project-root/
│
├── docs/
│   ├── tasks/
│   ├── plans/
│   └── knowledge/
│
├── .agent/
│   └── workflows/
│
├── PILO_WIKI.md
├── AGENTS.md / CLAUDE.md / GEMINI.md
</code></pre><hr><h2>🎮 4. Operating the AI / Cách vận hành AI</h2><p>Pilo Masterkit uses a <strong>Slash Command System</strong> to control AI behavior.</p><h3>Core workflow:</h3><ol><li><p>Define objective</p></li><li><p>Run <code inline="">/plan</code></p></li><li><p>Execute with <code inline="">/create</code> or <code inline="">/enhance</code></p></li><li><p>Validate with <code inline="">/test</code> or <code inline="">/verify</code></p></li><li><p>Deploy with <code inline="">/deploy</code></p></li></ol><hr><h2>🧠 5. Example Workflow</h2><h3>Step-by-step:</h3><pre><code class="language-text">/plan build authentication system
/create implement login API
/tdd write auth test cases
/debug fix token validation issue
/deploy production
</code></pre><hr><h2>📚 6. Using Documentation</h2><ul><li><p><code inline="">docs/tasks/</code> → Task execution tracking</p></li><li><p><code inline="">docs/plans/</code> → Planning &amp; architecture</p></li><li><p><code inline="">docs/knowledge/</code> → Persistent knowledge base</p></li></ul><hr><h2>🔄 7. Non-Interactive Mode</h2><h3>Select specific stack:</h3><pre><code class="language-bash">npx @heyai-rules/pilo-masterkit@latest --stack=typescript,python --ai=claude --locale=en
</code></pre><h3>Full auto setup:</h3><pre><code class="language-bash">npx @heyai-rules/pilo-masterkit@latest --profile all
</code></pre><hr><h2>🛠 8. Best Practices</h2><ul><li><p>Always start with <code inline="">/plan</code></p></li><li><p>Use <code inline="">/tdd</code> for critical systems</p></li><li><p>Run <code inline="">/code-review</code> before commit</p></li><li><p>Use <code inline="">/clean-memory</code> to avoid context overload</p></li><li><p>Keep docs updated inside <code inline="">docs/</code></p></li></ul><hr><h2>⚠️ 9. Common Mistakes</h2>
Issue | Cause | Fix
-- | -- | --
AI output inconsistent | Skipping /plan | Always plan first
Context loss | Too many tasks in one session | Use /clean-memory
Poor code quality | No validation step | Use /verify + /code-review

<hr><h2>📌 Summary</h2><p>Pilo Masterkit is most effective when used as:</p><ul><li><p>A <strong>command-driven workflow system</strong></p></li><li><p>A <strong>structured AI orchestration layer</strong></p></li><li><p>A <strong>discipline enforcement tool</strong></p></li></ul><hr><h2>📌 Version</h2><p><strong>v2.2.0-latest</strong></p></body></html><!--EndFragment-->
</body>
</html>