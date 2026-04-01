<div class="container">
    <div class="password-section" id="passwordSection">
        <h1>🎂 特别生日祝福 🎂</h1>
        <p>请输入密码查看专门为你准备的生日惊喜！</p>
        <p><small>提示：密码是你的生日日期（8位数字，例如：20231126）</small></p>
        
        <div class="password-form">
            <div class="input-group">
                <input type="password" id="passwordInput" placeholder="请输入密码..." autocomplete="off">
            </div>
            <div class="error-message" id="errorMessage"></div>
            <button id="submitBtn">解锁祝福</button>
        </div>
        
        <p class="footer-note">仅限寿星本人查看</p>
    </div>
    
    <div class="message-section" id="messageSection">
        <div class="message-content">
            <h1>🎉 生日快乐呀！ 🎉</h1>
            
            <div class="birthday-cake">
                <div class="flame"></div>
                <div class="candle"></div>
                <div class="icing"></div>
                <div class="cake"></div>
            </div>
            
            <p>注意备注是否要去冰!</p>
            <p>不要用量杯直接去沫！</p>
            <p>打包外卖记得放吸管，</p>
            <p>水果不能直接放地上！</p>
            <p>新的一岁，新的开始，</p>
            <p>愿所有的美好都如期而至！</p>
            
            <div class="birthday-wish">
                <p>🎈 永远年轻，永远热泪盈眶 🎈</p>
                <p>✨ 愿你拥有最美好的一年！好好做奶茶！ ✨</p>
            </div>
            
            <p class="footer-note">这份祝福专属于你，再次祝你生日快乐！多做奶茶</p>
        </div>
    </div>
</div>

<script>
    document.addEventListener('DOMContentLoaded', function() {
        const passwordSection = document.getElementById('passwordSection');
        const messageSection = document.getElementById('messageSection');
        const passwordInput = document.getElementById('passwordInput');
        const submitBtn = document.getElementById('submitBtn');
        const errorMessage = document.getElementById('errorMessage');
        
        // 正确的密码 - 这里设置为20231126（可以根据需要修改）
        const correctPassword = '19981117';
        
        submitBtn.addEventListener('click', function() {
            const enteredPassword = passwordInput.value.trim();
            
            if (enteredPassword === correctPassword) {
                // 密码正确，显示祝福
                passwordSection.style.display = 'none';
                messageSection.style.display = 'block';
                
                // 淡入效果
                setTimeout(() => {
                    messageSection.style.opacity = '1';
                    createHearts();
                    createConfetti();
                }, 100);
                
            } else {
                // 密码错误
                errorMessage.textContent = '密码错误，请再试一次！';
                passwordInput.value = '';
                passwordInput.focus();
                
                // 添加错误动画
                passwordInput.style.animation = 'shake 0.5s';
                setTimeout(() => {
                    passwordInput.style.animation = '';
                }, 500);
            }
        });
        
        // 添加键盘事件支持
        passwordInput.addEventListener('keypress', function(e) {
            if (e.key === 'Enter') {
                submitBtn.click();
            }
        });
        
        // 创建漂浮爱心效果
        function createHearts() {
            const container = document.querySelector('.container');
            for (let i = 0; i < 20; i++) {
                const heart = document.createElement('div');
                heart.classList.add('heart');
                heart.innerHTML = '❤️';
                heart.style.left = Math.random() * 100 + '%';
                heart.style.top = Math.random() * 100 + '%';
                heart.style.animation = `floatHeart ${5 + Math.random() * 5}s infinite`;
                container.appendChild(heart);
                
                // 淡入效果
                setTimeout(() => {
                    heart.style.opacity = '0.7';
                }, i * 100);
            }
            
            // 添加爱心动画
            const style = document.createElement('style');
            style.innerHTML = `
                @keyframes floatHeart {
                    0% { transform: translateY(0) translateX(0) rotate(0); opacity: 0.7; }
                    50% { transform: translateY(-30px) translateX(${Math.random() > 0.5 ? 20 : -20}px) rotate(${Math.random() > 0.5 ? 20 : -20}deg); opacity: 1; }
                    100% { transform: translateY(-60px) translateX(0) rotate(0); opacity: 0; }
                }
            `;
            document.head.appendChild(style);
        }
        
        // 创建五彩纸屑效果
        function createConfetti() {
            const colors = ['#ff9a9e', '#ffde59', '#a7e9af', '#a8dadc', '#ffb347'];
            
            for (let i = 0; i < 150; i++) {
                const confetti = document.createElement('div');
                confetti.classList.add('confetti');
                confetti.style.backgroundColor = colors[Math.floor(Math.random() * colors.length)];
                confetti.style.left = Math.random() * 100 + 'vw';
                confetti.style.top = '-10px';
                confetti.style.opacity = '0.8';
                confetti.style.transform = `rotate(${Math.random() * 360}deg)`;
                document.body.appendChild(confetti);
                
                // 动画设置
                const animation = confetti.animate([
                    { transform: `translateY(0) translateX(${Math.random() * 20 - 10}px) rotate(0deg)`, opacity: 0.8 },
                    { transform: `translateY(${window.innerHeight}px) translateX(${Math.random() * 100 - 50}px) rotate(${Math.random() * 360}deg)`, opacity: 0 }
                ], {
                    duration: 3000 + Math.random() * 3000,
                    easing: 'cubic-bezier(0.1, 0.8, 0.2, 1)'
                });
                
                // 动画结束后移除元素
                animation.onfinish = () => {
                    confetti.remove();
                };
            }
        }
    });
</script>
