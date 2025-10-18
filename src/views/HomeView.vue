<script setup>
import { ref } from "vue";
import MenuItem from "../components/MenuItem.vue";
import Slider from "../components/Slider.vue";
import SectionLayout from "../components/SectionLayout.vue";
import ProductCard from "../components/ProductCard.vue"
import Video from "../components/Video.vue"


import { Swiper, SwiperSlide } from "swiper/vue";
import "swiper/css";
import "swiper/css/navigation";
import "swiper/css/pagination";

import { Navigation, Pagination, Autoplay } from "swiper/modules";

const modules = [Navigation, Pagination, Autoplay];
import { menuData, categories, deals, premiumGadgetz, carAccessories, pcAccessories } from "../data/data.js";


</script>

<template>
  <div class="w-full bg-[#ececec]">
    <!-- slider-section -->
    <section class="py-[10px] w-full bg-[#ececec]">
      <div class="max-w-[1200px] mx-auto px-[12px]">
        <div class="w-full flex gap-2">
          <div class="w-3/12 sm:block hidden">
            <ul class="md:block hidden bg-[#fff] rounded-[5px]">
              <menu-item
                v-for="(item, index) in menuData"
                :key="index"
                :item="item"
              />
            </ul>
          </div>
          <!-- slider -->
          <div class="sm:w-9/12 w-full">
            <slider />
          </div>
        </div>
      </div>
    </section>

    <!-- bottoads_area -->
    <section class="bg-[#fff] py-[30px] mb-[10px]"></section>

    <!-- product section -->
    <section-layout title="Categories" >
      <div class="w-full mt-4">
        <Swiper
          :slides-per-view="7"
          :space-between="10"
          :loop="true"
          :autoplay="{ delay: 2500, disableOnInteraction: false }"
          :modules="modules"
          :breakpoints="{
            320: { slidesPerView: 2, spaceBetween: 10 },
            480: { slidesPerView: 3, spaceBetween: 10 },
            640: { slidesPerView: 4, spaceBetween: 10 },
            768: { slidesPerView: 5, spaceBetween: 10 },
            1024: { slidesPerView: 6, spaceBetween: 10 },
            1280: { slidesPerView: 7, spaceBetween: 10 },
          }"
          class="categorySwiper"
        >
          <SwiperSlide v-for="category in categories" :key="category.id">
            <div
              class="h-[127px] border border-[#ddd] p-[4px] rounded-tl-[15px] rounded-br-[15px] flex flex-col justify-center items-center"
            >
              <img :src="category.img" alt="" class="w-[80px] h-[80px]" />
              <span class="py-[5px] capitalize text-center text-[12px]">{{
                category.name
              }}</span>
            </div>
          </SwiperSlide>
        </Swiper>
      </div>
    </section-layout>

    <!-- add section -->
    <section class="pt-1">
      <div class="max-w-[1200px] mx-auto px-[12px]">
        <div>
          <img
            src="https://tasmalifestyle.com/storage/108/conversions/1-preview.png"
            alt=""
          />
        </div>
      </div>
    </section>

    <!-- product section -->
    <section-layout title="Hot Deal" offerEndTime="2025-08-31 23:59:59">
      <div class="w-full mt-4">
        <Swiper
          :slides-per-view="5"
          :space-between="10"
          :loop="true"
          :autoplay="{ delay: 2000, disableOnInteraction: false }"
          :modules="modules"
          :breakpoints="{
            320: { slidesPerView: 1, spaceBetween: 10 },
            480: { slidesPerView: 2, spaceBetween: 10 },
            640: { slidesPerView: 3, spaceBetween: 10 },
            768: { slidesPerView: 3, spaceBetween: 10 },
            1024: { slidesPerView: 4, spaceBetween: 10 },
            1280: { slidesPerView: 5, spaceBetween: 10 },
          }"
          class="categorySwiper"
        >
          <SwiperSlide v-for="deal in deals" :key="deal.id">
            <ProductCard :product="deal" />
          </SwiperSlide>
        </Swiper>
      </div>
    </section-layout>

    <!-- add section -->
    <section class="pt-1">
      <div class="max-w-[1200px] mx-auto px-[12px]">
        <div>
          <img
            src="https://demo.tasmalifestyle.com/public/uploads/banner/1740253803aSsQbiCEfTO54DI4whMLqeBXc1BTiX7waEYuU4v3.png"
            alt=""
          />
        </div>
      </div>
    </section>

    <!-- product section -->
    <section-layout title="Premium Gadgetz" view="View More" class="mb-[10px]">
      <div class="w-full mt-4">
        <Swiper
          :slides-per-view="5"
          :space-between="10"
          :loop="true"
          :autoplay="{ delay: 3000, disableOnInteraction: false }"
          :modules="modules"
          :breakpoints="{
            320: { slidesPerView: 1, spaceBetween: 10 },
            480: { slidesPerView: 2, spaceBetween: 10 },
            640: { slidesPerView: 3, spaceBetween: 10 },
            768: { slidesPerView: 3, spaceBetween: 10 },
            1024: { slidesPerView: 4, spaceBetween: 10 },
            1280: { slidesPerView: 5, spaceBetween: 10 },
          }"
          class="categorySwiper"
        >
          <SwiperSlide v-for="premium in premiumGadgetz" :key="premium.id">
            <ProductCard :product="premium" />
          </SwiperSlide>
        </Swiper>
      </div>
    </section-layout>
    <!-- product section -->
    <section-layout title="video" view="View More" class="mb-[10px]">
      <div class="w-full mt-4">
        <Swiper
          :slides-per-view="5"
          :space-between="10"
          :loop="true"
          :navigation="true"
          :modules="modules"
          :breakpoints="{
            320: { slidesPerView: 1, spaceBetween: 10 },
            480: { slidesPerView: 2, spaceBetween: 10 },
            640: { slidesPerView: 3, spaceBetween: 10 },
            768: { slidesPerView: 3, spaceBetween: 10 },
            1024: { slidesPerView: 4, spaceBetween: 10 },
            
          }"
          class="categorySwiper video-swiper"
        >
          <SwiperSlide v-for="premium in premiumGadgetz" :key="premium.id">
            <Video/>
          </SwiperSlide>
        </Swiper>
      </div>
    </section-layout>
    <!-- product section -->
    <section-layout title="Car Accessories" view="View More" class="mb-[10px]">
      <div class="w-full mt-4">
        <Swiper
          :slides-per-view="5"
          :space-between="10"
          :loop="true"
          :autoplay="{ delay: 2500, disableOnInteraction: false }"
          :modules="modules"
          :breakpoints="{
            320: { slidesPerView: 1, spaceBetween: 10 },
            480: { slidesPerView: 2, spaceBetween: 10 },
            640: { slidesPerView: 3, spaceBetween: 10 },
            768: { slidesPerView: 3, spaceBetween: 10 },
            1024: { slidesPerView: 4, spaceBetween: 10 },
            1280: { slidesPerView: 5, spaceBetween: 10 },
          }"
          class="categorySwiper"
        >
          <SwiperSlide v-for="car in carAccessories" :key="car.id">
            <ProductCard :product="car" />
          </SwiperSlide>
        </Swiper>
      </div>
    </section-layout>
    <!-- product section -->
    <section-layout title="PC Accessories" view="View More">
      <div class="w-full mt-4">
        <Swiper
          :slides-per-view="5"
          :space-between="10"
          :loop="true"
          :autoplay="{ delay: 3500, disableOnInteraction: false }"
          :modules="modules"
          :breakpoints="{
            320: { slidesPerView: 1, spaceBetween: 10 },
            480: { slidesPerView: 2, spaceBetween: 10 },
            640: { slidesPerView: 3, spaceBetween: 10 },
            768: { slidesPerView: 3, spaceBetween: 10 },
            1024: { slidesPerView: 4, spaceBetween: 10 },
            1280: { slidesPerView: 5, spaceBetween: 10 },
          }"
          class="categorySwiper"
        >
          <SwiperSlide v-for="pc in pcAccessories" :key="pc.id">
            <ProductCard :product="pc" />
          </SwiperSlide>
        </Swiper>
      </div>
    </section-layout>

    <!-- add section -->
    <section class="pt-1">
      <div class="max-w-[1200px] mx-auto px-[12px]">
        <div>
          <img
            src="https://tasmalifestyle.com/storage/110/conversions/2-preview.png"
            alt=""
          />
        </div>
      </div>
    </section>

    <!-- review section -->
    <section class="py-2 w-full bg-[white] mb-[10px]">
      <div class="max-w-[1200px] mx-auto px-[12px]">
        <div class="mb-[10px] bg-[#1d2224] w-full py-[0.5rem] text-center">
          <h5 class="text-[1.25rem] font-medium text-white">
            Positive reviews from valued customers
          </h5>
          
        </div>

          <div class="w-full">
                <Swiper
                    :slides-per-view="5"
                    :space-between="10"
                    :loop="true"
                    :autoplay="{ delay: 2500, disableOnInteraction: false }"
                    :modules="modules"
                    :breakpoints="{
                      320: { slidesPerView: 1, spaceBetween: 10 },
                      480: { slidesPerView: 2, spaceBetween: 10 },
                      640: { slidesPerView: 3, spaceBetween: 10 },
                      768: { slidesPerView: 3, spaceBetween: 10 },
                      1024: { slidesPerView: 4, spaceBetween: 10 },
                      1280: { slidesPerView: 5, spaceBetween: 10 },
                    }"
                    class="categorySwiper"
                  >
                    <SwiperSlide v-for="category in categories" :key="category.id">
                      <div class="w-full border border-[#b0b0b0]  transform duration-300 transition-all mt-[6px] mb-[30px] hover:translate-y-[-5px] z-20 relative group"
                      >
                      <img src="https://birdeye.com/blog/wp-content/uploads/restaurant.png" alt="">
                    
                      </div>
                    </SwiperSlide>
                </Swiper>
          </div>
      </div>
    </section>

	<!-- footer_top_ads_area -->
	<section class="bg-[#fff] mb-[10px] py-[30px]">
		<div class="max-w-[1200px] mx-auto px-[12px]">
			<div class="grid gap-[10px] grid-cols-2">
				<img src="https://tasmalifestyle.com/storage/109/conversions/3-preview.png" alt="" class="w-full h-full">
				<img src="https://tasmalifestyle.com/storage/110/conversions/2-preview.png" alt="" class="w-full h-full">

			</div>

		</div>

	</section>
  </div>
</template>



<style>
.video-swiper .swiper-button-prev:after,
.video-swiper .swiper-button-next::after {
  color: #FF0018 !important;
  font-size: 16px !important;
  font-weight: bold !important;
}

.video-swiper .swiper-button-prev:hover,
.video-swiper .swiper-button-next:hover {
  color: #FF0018 !important;
}
</style>
