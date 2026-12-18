<template>
  <div class="dtm">
    <header>
      <div class="wrap top">
        <a
          href="#home"
          class="brand"
        ><img
          src="/assets/determina/determina.png"
          alt="Determina"
        ></a>
        <button
          class="menu"
          :aria-expanded="menuOpen"
          :aria-label="menuOpen ? 'ปิดเมนู' : 'เปิดเมนู'"
          @click="menuOpen = !menuOpen"
        >
          {{ menuOpen ? 'ปิด' : 'เมนู' }}
        </button>
        <nav :class="{ open: menuOpen }">
          <a
            class="active"
            href="#home"
            @click="menuOpen = false"
          >หน้าแรก</a>
          <a
            v-for="item in nav"
            :key="item.href"
            :href="item.href"
            @click="menuOpen = false"
          >{{ item.label }}</a>
        </nav>
      </div>
    </header>

    <main id="home">
      <section class="hero">
        <div class="wrap hero-grid">
          <div class="hero-copy">
            <div class="eyebrow">
              DETERMINA CO., LTD.
            </div>
            <h1>ผู้ถือใบอนุญาต<br>บริการการชำระเงิน<br>ภายใต้การกำกับ</h1>
            <p>Determina เป็นผู้ถือใบอนุญาตประกอบธุรกิจบริการการชำระเงิน โดยบริษัท มานะ 2018 จำกัด เป็นผู้ดำเนินงานบริการ Mana Wallet</p>
            <div class="actions">
              <a
                class="button primary"
                href="#licenses"
              >ตรวจสอบใบอนุญาต</a>
              <a
                class="button outline"
                href="#mana"
              >รู้จัก Mana Wallet</a>
            </div>
          </div>
          <div class="hero-image">
            <img
              src="/assets/determina/mana-hero.png"
              alt="ผู้ใช้งานเปิดแอปพลิเคชัน Mana Wallet บนโทรศัพท์"
            >
          </div>
        </div>
      </section>

      <section
        id="licenses"
        class="license-band"
      >
        <div class="wrap section">
          <span class="kicker">ข้อมูลบริษัท</span>
          <h2>ใบอนุญาต</h2>
          <p class="intro">
            บริษัท ดีเทอร์มิน่า จำกัด ได้รับอนุญาตให้ประกอบธุรกิจบริการการชำระเงินภายใต้การกำกับ ในประเภทต่อไปนี้
          </p>
          <ul class="license-items">
            <li
              v-for="item in licenses"
              :key="item"
            >
              {{ item }}
            </li>
          </ul>
          <a
            class="button outline bot-link"
            href="https://app.bot.or.th/BOTLicenseCheck/License/ViewDetail?id=184"
            target="_blank"
            rel="noreferrer"
          >ตรวจสอบข้อมูลกับธนาคารแห่งประเทศไทย</a>
        </div>
      </section>

      <section
        id="mana"
        class="section wrap"
      >
        <span class="kicker">ความร่วมมือ</span>
        <div class="partner">
          <div>
            <h2>Determina และ Mana Wallet</h2>
            <p>
              Determina เป็นผู้ถือใบอนุญาตบริการการชำระเงินที่เกี่ยวข้อง<br><br>
              Mana Wallet ดำเนินงานโดยบริษัท มานะ 2018 จำกัด ภายใต้ความร่วมมือกับ Determina
            </p>
            <a
              href="https://mana2018.co.th/"
              target="_blank"
              rel="noreferrer"
              class="text-link"
            >ทำความรู้จัก Mana Wallet</a>
          </div>
          <div class="logos">
            <img
              src="/assets/determina/determina.png"
              alt="Determina"
            >
            <span />
            <img
              src="/assets/determina/mana.png"
              alt="Mana"
            >
          </div>
        </div>
      </section>

      <section
        id="contact"
        class="wrap section contact"
      >
        <div>
          <span class="kicker">ติดต่อเรา</span>
          <h2>ติดต่อเรา</h2>
          <strong>บริษัท ดีเทอร์มิน่า จำกัด</strong>
          <p>450/10 ซอยพหลโยธิน 35 ถนนพหลโยธิน<br>แขวงลาดยาว เขตจตุจักร กรุงเทพมหานคร 10900</p>
        </div>
        <div class="contact-detail">
          <strong>สอบถามเกี่ยวกับ Mana Wallet</strong>
          <div class="line-qr">
            <img
              src="/assets/determina/line-qr.png"
              alt="QR Code LINE Official Account @manawallet"
            >
            <div>
              <strong>LINE: @manawallet</strong>
              <p>สแกน QR Code หรือกดเพื่อติดต่อ</p>
              <a
                class="text-link"
                href="https://line.me/R/ti/p/%40manawallet"
                target="_blank"
                rel="noreferrer"
              >ติดต่อผ่าน LINE</a>
            </div>
          </div>
        </div>
      </section>
    </main>

    <footer>
      <div class="wrap foot">
        <span>© Determina Co., Ltd.</span>
      </div>
    </footer>
  </div>
</template>

<script setup lang="ts">
definePageMeta({ standalone: true })

useHead({
  title: 'Determina | บริษัท ดีเทอร์มิน่า จำกัด',
  htmlAttrs: { lang: 'th', style: 'scroll-behavior:smooth;scroll-padding-top:90px' }
})

useSeoMeta({
  description: 'ข้อมูลบริษัท ใบอนุญาต และความร่วมมือกับ Mana'
})

const menuOpen = ref(false)

const nav = [
  { label: 'ใบอนุญาต', href: '#licenses' },
  { label: 'เกี่ยวกับ Mana Wallet', href: '#mana' },
  { label: 'ติดต่อเรา', href: '#contact' }
]

const licenses = [
  'การให้บริการเงินอิเล็กทรอนิกส์',
  'การให้บริการรับชำระเงินแทน',
  'การให้บริการโอนเงินด้วยวิธีการทางอิเล็กทรอนิกส์'
]
</script>

<style scoped>
.dtm { font-family: 'IBM Plex Sans Thai', sans-serif; color: #122746; background: #fff; font-size: 16px; line-height: 1.7 }
.dtm * { box-sizing: border-box }
.wrap { max-width: 1200px; margin: auto; padding-left: 32px; padding-right: 32px }
header { position: sticky; top: 0; background: #fff; z-index: 40; border-bottom: 1px solid #e8f0f2 }
.top { height: 86px; display: flex; align-items: center; justify-content: space-between }
.brand { height: 80px; width: 165px; overflow: hidden; display: flex; align-items: center }
.brand img { width: 160px; height: 160px; max-width: none; object-fit: contain }
nav { display: flex; gap: 31px; align-items: center }
a { color: inherit; text-decoration: none }
nav a { font-size: 15px; font-weight: 600 }
nav a:hover, .active { color: #008b92 }
.menu { display: none; min-width: 64px; min-height: 44px; font: inherit; font-weight: 600 }
a:focus-visible, button:focus-visible { outline: 3px solid #1ba4aa; outline-offset: 3px }

h1, h2, h3, p { margin-top: 0 }
h1 { font-size: clamp(35px, 3.3vw, 50px); line-height: 1.25; margin: 22px 0; color: #112947; letter-spacing: -.02em; font-weight: 700 }
h2 { font-size: 32px; line-height: 1.3; margin: 9px 0 12px; font-weight: 700 }
p { color: #465769; margin-bottom: 1em }
strong { font-weight: 700 }

.hero { background: #f5fafb; overflow: hidden }
.hero-grid { display: grid; grid-template-columns: 1fr 1fr; min-height: 490px; align-items: center; gap: 28px }
.hero-copy { padding: 54px 0 }
.hero-copy p { max-width: 550px; font-size: 18px }
.eyebrow, .kicker { font-size: 13px; letter-spacing: .11em; color: #008c94; font-weight: 700 }
.eyebrow { color: #102747 }
.hero-image { height: 100%; min-height: 490px; background: #e5f4f4; overflow: hidden; display: flex }
.hero-image img { display: block; width: 100%; height: 100%; max-width: none; object-fit: cover; object-position: center }

.actions { display: flex; gap: 12px; flex-wrap: wrap; margin-top: 25px }
.button { display: inline-block; padding: 12px 22px; border: 1px solid #0e7c85; border-radius: 6px; font-weight: 600 }
.primary { background: #122d50; color: #fff; border-color: #122d50 }
.outline { background: #fff; color: #122d50 }

.section { padding-top: 80px; padding-bottom: 80px }
.intro { font-size: 17px }
.license-band { background: #eef8f9 }
.license-items { list-style: none; padding: 0; margin: 28px 0; border-top: 1px solid #cddfe2; max-width: 850px }
.license-items li { border-bottom: 1px solid #cddfe2; padding: 17px 0; font-weight: 600; color: #122746 }
.bot-link { max-width: 100%; text-align: center }

.partner { display: grid; grid-template-columns: 1fr 1fr; align-items: center; gap: 50px }
.partner p { max-width: 550px; font-size: 17px }
.logos { display: flex; align-items: center; justify-content: center; gap: 24px }
.logos img { width: 190px; height: 125px; object-fit: contain }
.logos span { height: 64px; border-left: 1px solid #d9e4e8 }
.text-link { color: #007f87; font-weight: 700; border-bottom: 1px solid #52c8c7 }

.contact { display: grid; grid-template-columns: 1fr 1fr; gap: 70px }
.contact > div > strong { display: block; margin-top: 20px }
.contact > div > p { margin-top: 10px }
.contact-detail { border-left: 2px solid #6ccccc; padding-left: 28px }
.contact-detail > strong { display: block }
.line-qr { display: flex; align-items: center; gap: 18px; margin-top: 20px }
.line-qr img { display: block; width: 120px; height: 120px; flex: none }
.line-qr strong { font-size: 16px }
.line-qr p { margin: 3px 0 6px; font-size: 14px }
.line-qr a { display: inline-block; padding: 4px 0 }

footer { background: #102b4b; color: #d7e7eb }
.foot { display: flex; justify-content: space-between; padding-top: 25px; padding-bottom: 25px; font-size: 14px }

@media (max-width: 760px) {
  .wrap { padding-left: 22px; padding-right: 22px }
  .top { height: 70px }
  .brand { height: 68px; width: 140px }
  .brand img { width: 140px; height: 140px }
  .menu { display: block; background: #fff; border: 1px solid #c8dcdf; padding: 8px 14px; border-radius: 5px; color: #122746 }
  nav { display: none; position: absolute; top: 70px; left: 0; right: 0; background: #fff; padding: 20px 24px; box-shadow: 0 5px 12px #18345018; flex-direction: column; align-items: flex-start; gap: 14px }
  nav.open { display: flex }
  nav.open a { display: block; width: 100%; padding: 9px 0 }
  .hero-grid { grid-template-columns: 1fr; gap: 0 }
  .hero-copy { padding: 38px 0 32px }
  .hero-copy h1 { font-size: clamp(32px, 8.5vw, 42px); margin: 15px 0 }
  .hero-copy p { font-size: 16px }
  .hero-image { height: 280px; min-height: 280px; margin: 0 -22px }
  .actions { display: grid; grid-template-columns: 1fr; gap: 10px }
  .button { min-height: 48px; text-align: center }
  .section { padding-top: 48px; padding-bottom: 48px }
  .partner, .contact { grid-template-columns: 1fr; gap: 15px }
  .logos { gap: 16px; justify-content: center }
  .logos img { width: min(38vw, 150px); height: 100px }
  .contact-detail { margin-top: 15px; padding-left: 18px }
  .bot-link { display: block; width: 100%; white-space: normal }
  .license-items li { padding: 14px 0 }
  .foot { gap: 15px; flex-direction: column }
  h2 { font-size: 27px }
}

@media (max-width: 400px) {
  .line-qr { gap: 12px }
  .line-qr img { width: 104px; height: 104px }
}
</style>
