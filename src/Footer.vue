<script setup></script>

<template>
    <footer>
        <img style="width: 120px; height: 120px; margin-right: 20px;" src="/icon.PNG" />
        <div>
            <div class="link1">
                <a href="" class="contentM">線上點餐</a>
                <a href="" class="contentM">服務條款</a>
                <a href="" class="contentM">隱私權政策</a>
                <span class="contentM" style="margin-left: auto;">溫暖、真誠、美味 - 每一餐都是家的味道</span>
            </div>
            <div class="link2">
                <a href="https://line.me/R/ti/p/@062oljsi" target="_blank" rel="noopener noreferrer">
                    <img src="/LINE_icon.png" alt="LINE_icon" class="social_icon">
                </a>
                <a href="https://www.facebook.com/moonipasta" target="_blank" rel="noopener noreferrer">
                    <img src="/FB_icon.png" alt="FB_icon" class="social_icon">
                </a>
                <a href="https://www.instagram.com/moonipasta/" target="_blank" rel="noopener noreferrer">
                    <img src="/IG_icon.png" alt="IG_icon" class="social_icon">
                </a>
                <span class="contentS" style="margin-left: auto; align-self: flex-end;">© Mooni Web Design Workshop, 2025</span>
            </div>
        </div>
    </footer>
</template>

<style scoped>
    footer {
        display: flex;
        padding: 40px 50px;
        background-color: #EBEAE3;
    }
    footer > div {
        display: flex;
        flex-direction: column;
        gap: 50px;
        flex-grow: 1; /* 填滿所有剩餘的寬度 */
    }
    .contentM {
        font-size: 16px;
        line-height: 160%;
    }
    .contentS {
        font-size: 14px;
        line-height: 160%;
    }
    .social_icon {
        width: 45px;
        height: 45px;
    }
    .link1 {
        display: flex;
    }
    .link1 > a {
        text-decoration: none;
        color: black;
    }
    .link1 > a:hover {
        text-decoration: underline;
    }
    /* 包含連結的 div，維持 Flexbox 和 gap */
    .link1:first-of-type {
        display: flex;
        align-items: center;
        gap: 20px; /* 👈 調整項目之間的總間距 */
    }
    /* 針對 a 標籤本身設定 */
    .link1:first-of-type a {
        position: relative; /* 關鍵1：設定定位參考點 */
    }
    /* 針對「除了最後一個以外」的所有 a 標籤，在其後方加上偽元素（短線） */
    .link1:first-of-type a:not(:last-of-type)::after {
        content: ''; /* 偽元素必備 */
        position: absolute; /* 關鍵2：讓線可以被定位 */
        width: 1.5px;          /* 線的粗細 */
        height: 16px;        /* 🔥 線的長度！你可以改成 14px, 18px 等 */
        background-color: black;
        top: 50%; /* 從頂部 50% 的位置開始 */
        transform: translateY(-50%); /* 向上移動自身高度的 50%，達成完美垂直置中 */
        right: -10px; /* 🔥 把線放在右邊的 gap 中間 (gap 30px 的一半) */
    }
    .link2 {
        display: flex;
    }
    .link2 > a {
        margin-right: 15px;
    }
</style>