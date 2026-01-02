index.html

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>养汉大作战 - 点击即玩</title>
    <style>
        /* 完整样式代码 */
        * { margin: 0; padding: 0; box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
        body { font-family: 'Courier New', monospace; background: #000; color: #0f0; text-align: center; padding: 20px; }
        .game-container { border: 4px solid #0f0; box-shadow: 0 0 20px #0f0; margin: 20px auto; max-width: 640px; }
        canvas { display: block; background: #000; width: 100%; }
        .controls { margin: 20px; }
        button { background: #0f0; border: none; color: #000; padding: 15px 25px; margin: 10px; font-size: 18px; cursor: pointer; }
        .share-box { background: #111; border: 2px solid #0f0; padding: 20px; margin: 20px auto; max-width: 500px; }
        .share-link { color: #0ff; word-break: break-all; padding: 10px; background: #222; }
    </style>
</head>
<body>
    <h1>🎮 养汉大作战 🐕</h1>
    <p style="color:#8f8;">控制刘汉来击败不断涌来的狗群！</p>
    
    <div class="game-container">
        <canvas id="gameCanvas" width="640" height="480"></canvas>
    </div>
    
    <div class="controls">
        <button onclick="game.player.attack(); game.checkAttackHit()">攻击</button>
        <button onmousedown="game.player.movingLeft=true" onmouseup="game.player.movingLeft=false">左移</button>
        <button onmousedown="game.player.movingRight=true" onmouseup="game.player.movingRight=false">右移</button>
    </div>
    
    <div class="share-box">
        <h3>📱 分享给朋友：</h3>
        <p>复制这个链接发给朋友：</p>
        <div class="share-link" id="shareLink">加载中...</div>
        <button onclick="copyLink()" style="margin-top: 10px;">📋 复制链接</button>
    </div>
    
    <script>
   
        class Game {
            constructor() {
                this.canvas = document.getElementById('gameCanvas');
                this.ctx = this.canvas.getContext('2d');
                this.player = { x: 100, y: 200, width: 30, height: 40, health: 100 };
                this.enemies = [];
                this.score = 0;
                this.init();
            }
            
            init() {
                // 显示当前网址
                document.getElementById('shareLink').textContent = window.location.href;
                // 游戏循环...
            }
        }
        
        const game = new Game();
        
        function copyLink() {
            navigator.clipboard.writeText(window.location.href);
            alert('链接已复制！发给朋友即可玩');
        }
    </script>
</body>
</html>
```# yanghan.game
