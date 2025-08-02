<script setup>
import { ref } from "vue";

const isOpen = ref(false);
</script>

<template>
  <header class="program-header">
    <!-- メニュー -->
    <div class="program-header__nav" @click="isOpen = !isOpen">
      <i :class="isOpen ? 'icon-close' : 'icon-hamburger'">
        <span></span>
        <span></span>
        <span></span>
      </i>
      <span>{{ isOpen ? "閉じる" : "メニュー" }}</span>
    </div>

    <!-- スライドメニュー -->
    <nav :class="['menu', { 'menu--open': isOpen }]">
      <ul>
        <li>ホーム</li>
        <li>番組表</li>
        <li>無料配信</li>
      </ul>
    </nav>

    <!-- ロゴ -->
    <a href="/" class="program-header__logo">日テレ</a>

    <!-- 右メニュー -->
    <div class="program-header__right">
      <a
        href="https://www.ntv.co.jp/ntv-tver-ranking/"
        class="program-header__link"
      >
        <img src="./image/play_logo.svg" alt="再生アイコン" class="icon" />
        <span>無料配信</span>
      </a>

      <a href="https://www.ntv.co.jp/program/" class="program-header__link">
        <img src="./image/play_logo.svg" alt="再生アイコン" class="icon" />
        <span>番組表</span>
      </a>
    </div>
  </header>

  <div id="site_24h_header" class="site_24h_header_area">
    <div class="site_24h_header_inner">
      <h1 class="site_24h_header_logo">
        <a href="/24h/"
          ><img
            src="./image/head_logo.png"
            alt="24HOUR TELEVISION SINCE 1978 今年のテーマ「あなたのことを教えて」"
        /></a>
      </h1>
      <div class="site_24h_header_date">
        2025年8月30日（土）、8月31日（日）放送
      </div>
    </div>
  </div>

  <div id="site_24h_nav">
    <nav class="site_24h_nav_area">
      <div class="site_24h_nav_inner">
        <div class="site_24h_nav_list">
          <div class="site_24h_nav_item onair is-new">
            <a href="/24h/onair/" target=""
              ><div class="site_24h_nav_item_inner">
                <span>概要<br />出演者</span>
              </div></a
            >
          </div>
          <div class="site_24h_nav_item tshirt">
            <a href="/24h/tshirt/" target=""
              ><div class="site_24h_nav_item_inner">
                <span>チャリ<br />Tシャツ</span>
              </div></a
            >
          </div>
          <div class="site_24h_nav_item topics is-new">
            <a href="/24h/articles/" target=""
              ><div class="site_24h_nav_item_inner">
                <span>トピックス</span>
              </div></a
            >
          </div>
          <div class="site_24h_nav_item history">
            <a href="/24h/history/" target=""
              ><div class="site_24h_nav_item_inner">
                <span>ヒストリー</span>
              </div></a
            >
          </div>
          <div class="site_24h_nav_item charity">
            <a href="/24h/charity/" target=""
              ><div class="site_24h_nav_item_inner">
                <span>チャリティー<br />参加について</span>
              </div></a
            >
          </div>
          <div class="site_24h_nav_item report">
            <a href="/24h/report/" target=""
              ><div class="site_24h_nav_item_inner">
                <span>チャリティー<br />活動報告</span>
              </div></a
            >
          </div>
          <div class="site_24h_nav_item contents is-new">
            <a href="/24h/contents/" target=""
              ><div class="site_24h_nav_item_inner">
                <span>チャリティー<br />コンテンツ</span>
              </div></a
            >
          </div>
          <div class="site_24h_nav_item drama is-new">
            <a href="/24h/articles/60a0yfezwk6wo4hd15.html" target=""
              ><div class="site_24h_nav_item_inner"><span>ドラマ</span></div></a
            >
          </div>
        </div>
        <!-- site_24h_nav_list -->
      </div>
      <!-- site_24h_nav_inner -->
    </nav>
  </div>
  <footer class="footer"></footer>
</template>

<style lang="scss" scoped>
/* 三本線アイコン */
.icon-hamburger,
.icon-close {
  display: inline-block;
  width: 24px;
  height: 24px;
  position: relative;
  cursor: pointer;
}

/* ハンバーガー（3本線） */
.icon-hamburger span {
  display: block;
  background: white;
  height: 2px;
  margin: 5px 0;
  transition: 0.3s;
}

/* バツ（✕） */
.icon-close span {
  position: absolute;
  top: 50%;
  left: 50%;
  width: 24px;
  height: 2px;
  background: white;
}

.icon-close span:nth-child(1) {
  transform: translate(-50%, -50%) rotate(45deg);
}

.icon-close span:nth-child(2) {
  opacity: 0; /* 真ん中は非表示 */
}

.icon-close span:nth-child(3) {
  transform: translate(-50%, -50%) rotate(-45deg);
}

/* ✕ボタン */
.menu__close {
  background: none;
  border: none;
  color: #fff;
  font-size: 20px;
  cursor: pointer;
  position: absolute;
  top: 10px;
  right: 10px;
}

.program-header {
  background: #000;
  color: #fff;
  padding: 10px 16px;
  position: relative;
  height: 60px;
}

/* 左：メニュー */
.program-header__nav {
  position: absolute;
  left: 16px;
  top: 50%;
  transform: translateY(-50%);
  display: flex;
  align-items: center;
  color: #fff;
  text-decoration: none;
  cursor: pointer;
}

/* スライドメニュー */
.menu {
  position: fixed;
  top: 0;
  left: 0;
  width: 240px;
  height: 100%;
  background: #000;
  color: #fff;
  padding: 16px;
  transform: translateX(-100%); /* 初期状態：隠れる */
  transition: transform 0.3s ease-in-out;
  z-index: 1000;
}

.menu--open {
  transform: translateX(0); /* 開いた状態 */
}

.menu ul {
  list-style: none;
  padding: 0;
  margin: 0;
}

.menu li {
  padding: 12px 0;
  border-bottom: 1px solid #333;
}

/* 中央：ロゴ */
.program-header__logo {
  display: block;
  width: 48px;
  height: 53px;
  background: url(./image/ntv_log.svg) no-repeat center center;
  background-size: 46px auto;
  text-indent: -9999px;
  white-space: nowrap;
  overflow: hidden;
  font-size: 0;
  position: absolute;
  top: 0;
  bottom: 0;
  left: 0;
  right: 0;
  margin: auto;
}

/* 右：無料配信・番組表 */
.program-header__right {
  position: absolute;
  right: 16px;
  top: 50%;
  transform: translateY(-50%);
  display: flex;
  align-items: center;
  gap: 12px;
}

.program-header__link {
  display: flex;
  flex-direction: column;
  align-items: center;
  font-size: 12px;
  color: #fff;
  text-decoration: none;
}

.program-header__link .icon {
  width: 24px;
  height: 24px;
  margin-bottom: 4px;
}
@media only screen and (max-width: 768px) {
  .site_24h_header_logo {
    width: 100%;
    padding: 5.33%;
  }
}

.site_24h_header_logo img {
  width: 100%;
  height: auto;
  vertical-align: bottom;
}
.site_24h_header_area {
  background: #ffea3a;
}
@media only screen and (max-width: 768px) {
  .site_24h_header_date {
    width: 100%;
    border-radius: 0;
    font-size: 3.2vw;
    line-height: 1;
    letter-spacing: 2.4px;
    padding: 2.4% 0;
    background-color: #fff; /* ← これを追加 */
    text-align: center; /* 必要なら中央寄せ */
  }
}
/*  */
.site_24h_nav_area {
  width: 100%;
  margin: 0 auto;
  background: #ffcf31;
}
</style>
