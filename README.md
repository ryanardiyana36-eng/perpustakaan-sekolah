<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Login - Perpustakaan Sekolah</title>
    <style>
        * { box-sizing: border-box; font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; }
        body { background: linear-gradient(135deg, #1e40af 0%, #3b82f6 100%); min-height: 100vh; display: flex; justify-content: center; align-items: center; margin: 0; }
        .login-box { background: white; padding: 2.5rem; border-radius: 16px; box-shadow: 0 10px 40px rgba(0,0,0,0.2); width: 100%; max-width: 420px; }
        .login-box h2 { text-align: center; color: #1e40af; margin-bottom: 1.5rem; }
        .form-group { margin-bottom: 1.2rem; }
        label { display: block; margin-bottom: 0.5rem; font-weight: 600; color: #374151; }
        input { width: 100%; padding: 0.85rem; border: 1px solid #d1d5db; border-radius: 8px; font-size: 1rem; transition: border 0.3s; }
        input:focus { outline: none; border-color: #2563eb; }
        button { width: 100%; padding: 0.85rem; background: #2563eb; color: white; border: none; border-radius: 8px; font-size: 1rem; font-weight: 600; cursor: pointer; transition: background 0.3s; }
        button:hover { background: #1d4ed8; }
        .message { margin-top: 1rem; padding: 0.8rem; border-radius: 8px; display: none; text-align: center; }
        .error { background: #fee2e2; color: #dc2626; display: block; }
        .success { background: #d1fae5; color: #065f46; display: block; }
    </style>
</head>
<body>
    <div class="login-box">
        <h2>📚 Perpustakaan Sekolah</h2>
        <form id="loginForm">
            <div class="form-group">
                <label>Username</label>
                <input type="text" id="username" required autocomplete="off">
            </div>
            <div class="form-group">
                <label>Kata Sandi</label>
                <input type="password" id="password" required>
            </div>
            <button type="submit">Masuk</button>
            <div id="message" class="message"></div>
        </form>
    </div>

    <script>
        const form = document.getElementById('loginForm');
        const messageBox = document.getElementById('message');

        form.addEventListener('submit', async function(e) {
            e.preventDefault();
            messageBox.className = 'message';
            messageBox.textContent = '';

            const loginData = {
                username: document.getElementById('username').value,
                password: document.getElementById('password').value
            };

            try {
                const response = await fetch('api/login.php', {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify(loginData)
                });

                const result = await response.json();

                if (result.sukses) {
                    messageBox.textContent = '✅ Berhasil masuk! Mengalihkan...';
                    messageBox.classList.add('success');
                    setTimeout(() => window.location.href = 'index.php', 1200);
                } else {
                    messageBox.textContent = '❌ ' + result.pesan;
                    messageBox.classList.add('error');
                }
            } catch (error) {
                messageBox.textContent = '❌ Kesalahan jaringan: ' + error.message;
                messageBox.classList.add('error');
            }
        });
    </script>
</body>
</html>
