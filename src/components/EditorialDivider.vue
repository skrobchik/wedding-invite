<template>
  <div aria-hidden="true" class="editorial-divider">
    <span class="editorial-divider__line editorial-divider__line--left" />
    <span class="editorial-divider__diamond" />
    <span class="editorial-divider__line editorial-divider__line--right" />
  </div>
</template>

<style scoped>
.editorial-divider {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 1rem;
}

.editorial-divider__line {
  height: 1px;
  width: 4rem;
}

.editorial-divider__line--left {
  background: linear-gradient(to right, transparent, var(--line));
}

.editorial-divider__line--right {
  background: linear-gradient(to left, transparent, var(--line));
}

.editorial-divider__diamond {
  height: 0.25rem;
  width: 0.25rem;
  transform: rotate(45deg);
  background-color: rgba(125, 116, 107, 0.4);
}
</style>
