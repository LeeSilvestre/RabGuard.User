<script>
import { computed } from 'vue'
import { useRoute } from 'vue-router'
import { collapsed } from './state'

export default {
  props: {
    to: { type: String, required: true },
    icon: { type: String, required: true }
  },
  setup(props) {
    const route = useRoute()
    const isActive = computed(() => route.path === props.to)
    return { isActive, collapsed }
  }
}
</script>

<template>
  <router-link :to="to" class="link" :class="{ active: isActive }">
    <i class="icon" :class="icon" />
    <transition name="fade">
      <span v-if="!collapsed">
        <slot />
      </span>
    </transition>
  </router-link>
</template>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Quicksand:wght@300;400;500;600;700&display=swap');

.link {
  display: flex;
  align-items: center;
  cursor: pointer;
  position: relative;
  font-weight: 500;
  user-select: none;
  margin: 0.4em 0.8em;
  padding: 1.3em 1em;
  border-radius: 10px;
  height: 3.2em;
  color: white;
  text-decoration: none;
  transition: all 0.3s ease;
  font-family: 'Quicksand', sans-serif;
  text-align: left;
  width: calc(100% - 1.6em);
}

 .link::before {
  content: "";
  position: absolute;
  left: 0;
  width: 4px;
  height: 70%;
  background-color: white;
  transform: scaleY(0);
  transition: transform 0.3s ease;
  border-radius: 0 2px 2px 0;
  top: 15%;
}

.link:hover::before {
  transform: scaleY(1);
}

.link:hover {
  background-color: rgba(255, 255, 255, 0.1);
}

.link:hover .icon,
.link:hover span {
  transform: translateX(3px);
  transition: transform 0.3s ease;
}

.link.active {
  background-color: rgba(255, 255, 255, 0.15);
}

.link.active::before {
  transform: scaleY(1);
}

.link .icon {
  flex-shrink: 0;
  width: 24px;
  margin-right: 14px;
  transition: transform 0.3s ease;
  font-size: 1.2em;
  text-align: center;
}

.link span {
  transition: transform 0.3s ease;
  font-size: 1.1em;
  letter-spacing: 0.3px;
  text-align: left;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>
