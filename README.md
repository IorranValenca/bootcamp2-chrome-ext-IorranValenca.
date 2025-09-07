# Bootcamp Helper — Quick Notes & Highlight (MV3)

Extensão **Manifest V3** de exemplo para o Bootcamp II. Ela demonstra:
- **Popup** com _ping_ ao background e **notas rápidas** salvas em `chrome.storage`.
- **Service Worker** com **menu de contexto** para **alternar o destaque de links** na página (via content script).
- **Content script** simples para manipular o DOM (outline nos links).
- **Opções** para limpar dados salvos.

> Princípio do menor privilégio: usamos apenas `storage`, `tabs` (para enviar mensagem à aba ativa) e `contextMenus`. Os `host_permissions` estão limitados a `developer.chrome.com` e `github.com` para facilitar os testes.

## 🧩 Arquitetura

```
src/
  popup/ (UI do popup)
  background/ (service worker)
  content/ (manipulação do DOM)
  options/ (página de opções)
  assets/ (logo svg)
  styles/
icons/ (16, 32, 48, 128)
docs/ (landing do GitHub Pages)
manifest.json
```

## ⚙️ Instalação (modo desenvolvedor)

1. Vá em `chrome://extensions` e ative **Developer mode**.
2. Clique em **Load unpacked** e selecione a pasta do projeto.
3. Fixe a extensão na barra de ferramentas e abra o **popup**.
4. Acesse uma página elegível (ex.: `https://developer.chrome.com/`), clique com o botão direito e use **“Alternar destaque de links”**.

## 🚀 Uso

- **Ping background**: verifica se o Service Worker está ativo.
- **Notas rápidas**: textarea com salvamento automático em `chrome.storage.local`.
- **Menu de contexto**: alterna o **outline** nos links da página.
- **Opções**: limpar as notas salvas.

## 🔒 Permissões

- `"storage"` — salvar notas localmente.
- `"tabs"` — enviar mensagens para a aba ativa.
- `"contextMenus"` — criar o menu de contexto.
- `host_permissions` — restritos a domínios de teste.

## 🧪 Testes rápidos

- Abra DevTools no popup (botão direito → Inspect) para ver logs após **Ping background**.
- Em páginas correspondentes ao **matches** do content script, use o menu de contexto e veja os links destacados.

## 🧱 Empacotamento

Crie um `.zip` da pasta com os arquivos de produção e publique na aba **Releases** do GitHub.

## 📝 License

MIT — veja [`LICENSE`](./LICENSE).
