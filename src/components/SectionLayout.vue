<script setup>
import { ref, onMounted, onUnmounted, watch } from "vue";

const props = defineProps({
  title: {
    type: String,
    default: "Title",
  },
  offerEndTime: {
    type: String, 
    default: null,
  },
  view: {
    type: String, 
    default: null,
  },
});

// Timer state
const hours = ref("00");
const minutes = ref("00");
const seconds = ref("00");

let timerInterval = null;

function updateTimer() {
  if (!props.offerEndTime) return;

  const endTime = new Date(props.offerEndTime).getTime();
  const now = new Date().getTime();
  const distance = endTime - now;

  if (distance > 0) {
    hours.value = String(Math.floor(distance / (1000 * 60 * 60))).padStart(2, "0");
    minutes.value = String(Math.floor((distance % (1000 * 60 * 60)) / (1000 * 60))).padStart(2, "0");
    seconds.value = String(Math.floor((distance % (1000 * 60)) / 1000).toString()).padStart(2, "0");
  } else {
    hours.value = minutes.value = seconds.value = "00";
    clearInterval(timerInterval);
  }
}

onMounted(() => {
  if (props.offerEndTime) {
    updateTimer(); // initial call
    timerInterval = setInterval(updateTimer, 1000);
  }
});

onUnmounted(() => {
  clearInterval(timerInterval);
});
</script>

<template>
  <section class="py-[10px] mb-[10px] bg-[#fff]">
    <div class="max-w-[1200px] mx-auto px-[12px]">
      <div class="flex flex-col mt-4">
        <div class="w-full flex items-center justify-between border-b border-[#ececec] pb-[10px]">
          <h2 class=" text-[20px] font-medium capitalize">{{ title }}</h2>
          <!-- Show timer if offerEndTime is provided -->
          <div v-if="offerEndTime" class="flex items-center gap-1">
            <div class="w-[38px] h-[30px] text-white rounded-[5px] bg-[red] p-[10px] font-medium flex justify-center items-center">{{ hours }}</div>
            <div class="w-[38px] h-[30px] text-white rounded-[5px] bg-[red] p-[10px] font-medium flex justify-center items-center">{{ minutes }}</div>
            <div class="w-[38px] h-[30px] text-white rounded-[5px] bg-[red] p-[10px] font-medium flex justify-center items-center">{{ seconds }}</div>
            
          </div>
          <!-- button -->
          <div v-if="view" class="bg-[#1d2224] capitalize font-[15px] py-[10px] px-[15px] text-white">
            View More

          </div>
        </div>
        <div class="mt-4">
          <slot></slot> <!-- Main content -->
        </div>
      </div>
    </div>
  </section>
</template>
