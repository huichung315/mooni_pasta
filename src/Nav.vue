<script setup></script>

<template>
    <nav>
        <img style="width: 45px; height: 45px; margin-right: 10px;" src="../public/icon.PNG" />
        <span class="heading1">Mooni 暮倪</span>
        <span class="contentS">義大利麵 | 燉飯</span>
        <span style="margin-left: auto;">
            <span class="heading2" style="margin-right: 30px;">美味菜單</span>
            <span class="heading2" style="margin-right: 30px;">關於我們</span>
            <span class="heading2" style="margin-right: 30px;">聯絡我們</span>
            <span class="heading2" style="color: #B5483D;">立即預約</span>
        </span>
    </nav>
</template>

<style scoped>
    nav {
        display: flex;
        align-items: center;
        background-color: #FDFBF7;
        padding: 0 50px;
    }
    .heading1 {
        font-size: 28px;
        font-weight: bold;
        line-height: 150%;
        margin-right: 10px;
    }
    .heading2 {
        font-size: 24px;
        font-weight: bold;
        line-height: 150%;
    }
    .contentS {
        font-size: 14px;
        line-height: 160%;
        align-self: flex-end;
        margin-bottom: 6px;
    }
</style>