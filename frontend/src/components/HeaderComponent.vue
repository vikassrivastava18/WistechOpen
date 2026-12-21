<template>
  <div class="head-section" id="headerContainer">
    <router-link class="brand-link" to="/" aria-label="WistechOpen home">
      <img
        class="brand-logo"
        src="../assets/logo1.png"
        alt="WistechOpen"
      />
    </router-link>
  </div>
</template>

<style scoped>
#headerContainer {
  display: flex;
  align-items: center;
  justify-content: center;
  min-height: 112px;
  padding: 14px 24px;
  background: linear-gradient(180deg, #ffffff 0%, #fbfcfd 100%);
  border-bottom: 1px solid #e8edf2;
}

.brand-link {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  border-radius: 8px;
  transition:
    transform 180ms ease,
    filter 180ms ease;
}

.brand-link:hover {
  transform: translateY(-1px);
  filter: drop-shadow(0 4px 8px rgba(31, 77, 110, 0.12));
}

.brand-link:focus-visible {
  outline: 3px solid rgba(52, 128, 181, 0.25);
  outline-offset: 6px;
}

.brand-logo {
  display: block;
  width: min(400px, 70vw);
  height: auto;
  max-height: 84px;
  object-fit: contain;
}

@media (max-width: 576px) {
  #headerContainer {
    min-height: 88px;
    padding: 12px 16px;
  }

  .brand-logo {
    width: min(300px, 78vw);
  }
}
</style>