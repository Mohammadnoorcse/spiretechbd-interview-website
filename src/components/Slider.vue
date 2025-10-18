<script setup>
import { Swiper, SwiperSlide } from "swiper/vue";
import "swiper/css";
import "swiper/css/pagination";
import "swiper/css/navigation";

import { Pagination, Navigation, Autoplay } from "swiper/modules";

const modules = [Navigation, Autoplay, Pagination];

const slides = [
  { id: 1, img: 'https://tasmalifestyle.com/storage/57/conversions/Untitled-design-(21)-cover.png' },
  { id: 2, img: 'https://tasmalifestyle.com/storage/57/conversions/Untitled-design-(21)-cover.png' },
  { id: 3, img: 'https://tasmalifestyle.com/storage/57/conversions/Untitled-design-(21)-cover.png' },
];
</script>

<template>
  <div class="w-full h-[400px] mx-auto">
    <Swiper
      :direction="'vertical'"
      :loop="true"
      
      :navigation="true"
      :autoplay="{
        delay: 2500,
        disableOnInteraction: false,
        reverseDirection: true  
      }"
      :speed="800"
      :modules="modules"
      class="mySwiper h-full custom-swiper"
    >
      <SwiperSlide
        v-for="slide in slides"
        :key="slide.id"
        class="flex items-center justify-center"
      >
        <img :src="slide.img" alt="" class="w-full h-full object-cover" />
      </SwiperSlide>
    </Swiper>
  </div>
</template>

<style>
.custom-swiper .swiper-button-prev:after,
.custom-swiper .swiper-button-next::after {
  color: white !important;
  font-size: 16px !important;
  font-weight: bold !important;
}

.custom-swiper .swiper-button-prev:hover,
.custom-swiper .swiper-button-next:hover {
  color: #00bfff !important;
}
</style>
