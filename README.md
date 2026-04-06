
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ProxyHub.io - Free Web Proxy to Unblock Any Site</title>
    <meta name="description" content="Free web proxy to unblock TikTok, Instagram, Twitter, Reddit, OnlyFans and any blocked website. Fast and no registration.">
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body { font-family: 'Segoe UI', Arial, sans-serif; background: linear-gradient(135deg, #0a0e27 0%, #1a2347 100%); color: #e0e0e0; min-height: 100vh; }
        .container { max-width: 1100px; margin: 0 auto; padding: 0 15px; }
        header { text-align: center; padding: 70px 20px 50px; background: rgba(10, 14, 39, 0.95); }
        h1 { font-size: 3.6rem; background: linear-gradient(90deg, #00f5ff, #ff00cc); -webkit-background-clip: text; -webkit-text-fill-color: transparent; margin-bottom: 10px; }
        .tagline { font-size: 1.35rem; color: #99aaff; margin-bottom: 35px; }
        .proxy-form { max-width: 720px; margin: 0 auto; display: flex; box-shadow: 0 15px 40px rgba(0, 245, 255, 0.3); border-radius: 12px; overflow: hidden; }
        .proxy-input { flex: 1; padding: 22px 25px; font-size: 1.15rem; border: none; background: #131a38; color: white; }
        .proxy-btn { padding: 0 55px; background: #00f5ff; color: #000; font-weight: bold; border: none; cursor: pointer; font-size: 1.1rem; }
        .proxy-btn:hover { background: #00d5e5; }
        .ad { background: #1c2540; border: 2px dashed #555; padding: 25px; margin: 30px 0; text-align: center; color: #777; border-radius: 10px; }
        h2 { color: #00f5ff; text-align: center; margin: 50px 0 25px; font-size: 2.2rem; }
        .btn-group { text-align: center; margin: 30px 0 50px; }
        .use-btn { background: #00f5ff; color: black; border: none; padding: 12px 24px; border-radius: 8px; cursor: pointer; font-size: 1rem; margin: 6px; font-weight: 600; }
        .use-btn:hover { background: #00d5e5; transform: translateY(-2px); box-shadow: 0 5px 15px rgba(0, 245, 255, 0.4); transition: all 0.3s ease; }
        table { width: 100%; border-collapse: collapse; background: #16213e; border-radius: 12px; overflow: hidden; margin: 20px 0 40px; }
        th, td { padding: 18px 20px; text-align: left; border-bottom: 1px solid #2a3555; }
        th { background: #00f5ff; color: black; font-size: 1.1rem; }
        tr:hover { background-color: rgba(255, 255, 255, 0.05); }
        footer { text-align: center; padding: 60px 20px; color: #aaa; font-size: 0.95rem; border-top: 1px solid #2a3555; margin-top: 40px; }
    </style>
</head>
<body>
    <header>
        <div class="container">
            <h1>ProxyHub.io</h1>
            <p class="tagline">Free Web Proxy · Unblock Any Website</p>
            <form class="proxy-form" onsubmit="goProxy(event)">
                <input type="text" id="urlInput" class="proxy-input" placeholder="Enter any website URL (e.g. instagram.com)" required>
                <button type="submit" class="proxy-btn">GO</button>
            </form>
        </div>
    </header>
    <div class="container">
        <div class="ad">[AD SPACE - 728x90 Header Banner]</div>

        <h2>Popular Countries</h2>
        <div class="btn-group">
            <button class="use-btn" onclick="quick('https://www.instagram.com')">🇺🇸 USA (Instagram)</button>
            <button class="use-btn" onclick="quick('https://www.tiktok.com')">🇮🇩 Indonesia (TikTok)</button>
            <button class="use-btn" onclick="quick('https://twitter.com')">🇮🇳 India (Twitter)</button>
            <button class="use-btn" onclick="quick('https://www.youtube.com')">🇧🇷 Brazil (YouTube)</button>
        </div>

        <div class="ad">[AD SPACE - 300x250 Advertisement]</div>

        <h2>Free Proxy List 2025</h2>
        <table>
            <tr><th>Proxy Address</th><th>Country</th><th>Speed</th><th>Action</th></tr>
            <tr><td>45.79.112.45:8080</td><td>USA</td><td>Fast</td><td><button class="use-btn" onclick="useProxy()">Use</button></td></tr>
            <tr><td>103.147.184.22:3128</td><td>Indonesia</td><td>Good</td><td><button class="use-btn" onclick="useProxy()">Use</button></td></tr>
            <tr><td>154.16.202.45:80</td><td>Brazil</td><td>Fast</td><td><button class="use-btn" onclick="useProxy()">Use</button></td></tr>
            <tr><td>185.199.108.153:3128</td><td>Germany</td><td>Medium</td><td><button class="use-btn" onclick="useProxy()">Use</button></td></tr>
            <tr><td>47.243.134.89:8080</td><td>Singapore</td><td>Fast</td><td><button class="use-btn" onclick="useProxy()">Use</button></td></tr>
        </table>

        <div class="ad">[AD SPACE - Popup Ad Position]</div>

        <footer>
            <div class="container">
                <p>ProxyHub.io © 2025 - Free Web Proxy Service</p>
                <p style="margin-top: 15px; color: #888;">Support: support@proxyhub.io | This is a demo site for educational purposes.</p>
            </div>
        </footer>
    </div>

    <script>
        function goProxy(e) {
            e.preventDefault();
            let input = document.getElementById("urlInput").value.trim();
            if (!input) { alert("Please enter a website URL"); return; }
            if (!input.startsWith("http")) { input = "https://" + input; }
            const proxy = "https://corsproxy.io/?";
            window.open(proxy + encodeURIComponent(input), "_blank");
        }
        function useProxy() {
            alert("Proxy selected! Paste the website URL above and click GO.");
            document.getElementById("urlInput").focus();
        }
        function quick(url) {
            document.getElementById("urlInput").value = url;
            window.scrollTo(0, 0);
        }
        setTimeout(() => {
            if (confirm("Want faster and more stable proxies? Click OK for special offer!")) {
                window.open("https://propellerads.com", "_blank");
            }
        }, 10000);
    </script>
</body>
</html>
