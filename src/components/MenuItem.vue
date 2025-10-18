<script setup>
import { ref } from "vue";

const props = defineProps({
  item: {
    type: Object,
    required: true,
  },
});

const isOpen = ref(false);
</script>

<template>
  <li class="relative group">
    <!-- Parent item -->
    <div class="px-[15px] py-[10px] font-[500] capitalize leading-[18px] text-[15px] flex justify-between items-center cursor-pointer hover:bg-[#E1FFF7] hover:text-[red]"
      @mouseenter="isOpen = true"
      @mouseleave="isOpen = false"
    >
      {{ item.name }}
      <span  class="ml-2">
        <i class="fa-solid fa-chevron-right text-xs"></i>
      </span>
    </div>

    <!-- Children -->
    <ul v-if="item.children" class="absolute top-0 left-full w-full bg-white z-10 py-[10px] font-[500] capitalize leading-[18px] text-[15px]   rounded-md hidden group-hover:block">
      <MenuItem v-for="(child, index) in item.children" :key="index" :item="child" />
    </ul>
  </li>
</template>
