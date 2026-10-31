# World Direct Hub v5

**World Direct Hub** is the execution workspace built into Archives de Canada that allows users to launch, view, and inspect live news URLs directly inside an embedded iframe viewer.

---

## ⚙️ How Execution Works

1. **URL Validation:** The execution input validates that the target string starts with `http://` or `https://`.
2. **Iframe Mounting:** The DOM mounts the URL into `<iframe id="wd-iframe">`.
3. **History Logging:** The URL is prepended to the recent execution queue in `localStorage` (capped at the 8 most recent items).
4. **Fallback Handling:** An event listener detects frame loading errors or security blocks.

---

## 🛡 Handling `X-Frame-Options` Restrictions

Certain major news networks set HTTP response headers that restrict third-party embedding:
* `X-Frame-Options: DENY`
* `X-Frame-Options: SAMEORIGIN`
* `Content-Security-Policy: frame-ancestors 'self'`

### Automatic Fallback Mechanism
When a site enforces frame restriction policies:
1. The canvas displays the **External Security Policy Notice** modal.
2. The user is provided with a one-click **Open Direct** button to launch the article in a clean browser tab without breaking app state.

---

## 💻 Technical Implementation Snippet

```javascript
function executeWorldDirectLink(forcedUrl) {
    const urlInput = document.getElementById('wd-url-input');
    const targetUrl = forcedUrl || urlInput.value.trim();

    if (!targetUrl || (!targetUrl.startsWith('http://') && !targetUrl.startsWith('https://'))) {
        showToast('toastUrlInvalid');
        return;
    }

    urlInput.value = targetUrl;
    document.getElementById('wd-external-link').href = targetUrl;
    document.getElementById('wd-fallback-external').href = targetUrl;

    const iframe = document.getElementById('wd-iframe');
    const fallback = document.getElementById('wd-frame-fallback');
    
    iframe.src = targetUrl;
    fallback.classList.add('hidden');

    // Update History
    if (!wdHistory.includes(targetUrl)) {
        wdHistory.unshift(targetUrl);
        if (wdHistory.length > 8) wdHistory.pop();
        localStorage.setItem('archives_wd_history', JSON.stringify(wdHistory));
        renderWdHistory();
    }

    showToast('toastUrlExecuted');
}
```