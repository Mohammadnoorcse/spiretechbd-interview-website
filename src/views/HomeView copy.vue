<script setup>
import { ref } from "vue";
import MenuItem from "../components/MenuItem.vue";
import Slider from "../components/Slider.vue";
import SectionLayout from "../components/SectionLayout.vue";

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
            src="https://demo.tasmalifestyle.com/public/uploads/banner/1740253498baner.png"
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
            <div class="w-full border border-[#b0b0b0] p-[13px] transform duration-300 transition-all mt-[6px] mb-[30px] hover:translate-y-[-5px] z-20 relative group">
              <div class="h-[200px] overflow-hidden">
                <img
                  :src="deal.img"
                  alt="image"
                  class="w-full h-full object-contain transform transition-transform duration-500 ease-in-out group-hover:scale-110"
                />
              </div>

              <div class="absolute top-[15px] right-[4px] w-[45px] h-[45px] bg-[#ff0018] rounded-full flex justify-center items-center">
                <span class="text-[#fff] font-medium text-[10px]">
                  <p>{{deal.discount}}%</p>
                  ছাড়
                </span>
              </div>

              <div class="text-[#000] text-[15px] capitalize font-medium mt-2">
                <p>{{deal.name}}</p>
              </div>

              <div class="flex items-center gap-1 text-[#e98c1d] mt-1 text-[12px]">
                <i class="far fa-star"></i>
                <i class="far fa-star"></i>
                <i class="far fa-star"></i>
                <i class="far fa-star"></i>
                <i class="far fa-star"></i>
              </div>

              <div class="mt-[18px] mb-[5px]">
                <p class="text-[#000000] font-medium mt-[5px] text-[18px]">
                  <del class="text-[#999] font-medium text-[14px] mr-[5px]"
                    >৳ {{deal.current_price}}</del
                  >
                  ৳ {{deal.regular_price}}
                </p>
              </div>

              <button class="bg-[#ff0000] text-[#fff] py-[6px] text-[16px] uppercase w-full transform transition-all duration-300 ease-in-out hover:bg-[#d40000]">
                অর্ডার করুন
              </button>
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
            <div class="w-full border border-[#b0b0b0] p-[13px] transform duration-300 transition-all mt-[6px] mb-[30px] hover:translate-y-[-5px] z-20 relative group"
            >
              <div class="h-[200px] overflow-hidden">
                <img :src="premium.img"
                  alt="image"
                  class="w-full h-full object-contain transform transition-transform duration-500 ease-in-out group-hover:scale-110"
                />
              </div>

              <div class="absolute top-[15px] right-[4px] w-[45px] h-[45px] bg-[#ff0018] rounded-full flex justify-center items-center">

                <span class="text-[#fff] font-medium text-[10px]">
                  <p>{{premium.discount}}%</p>
                  ছাড়
                </span>
              </div>

              <div class="text-[#000] text-[15px] capitalize font-medium mt-2">
                <p>{{premium.name}}</p>
              </div>

              <div
                class="flex items-center gap-1 text-[#e98c1d] mt-1 text-[12px]"
              >
                <i class="far fa-star"></i>
                <i class="far fa-star"></i>
                <i class="far fa-star"></i>
                <i class="far fa-star"></i>
                <i class="far fa-star"></i>
              </div>

              <div class="mt-[18px] mb-[5px]">
                <p class="text-[#000000] font-medium mt-[5px] text-[18px]">
                  <del class="text-[#999] font-medium text-[14px] mr-[5px]"
                    >৳ {{premium.current_price}}</del
                  >
                  ৳ {{premium.regular_price}}
                </p>
              </div>

              <button
                class="bg-[#ff0000] text-[#fff] py-[6px] text-[16px] uppercase w-full transform transition-all duration-300 ease-in-out hover:bg-[#d40000]"
              >
                অর্ডার করুন
              </button>
            </div>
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
            <div class="w-full border border-[#b0b0b0] p-[13px] transform duration-300 transition-all mt-[6px] mb-[30px] hover:translate-y-[-5px] z-20 relative group"
            >
              <div class="h-[200px] overflow-hidden">
                <img
                  :src="car.img"
                  alt="image"
                  class="w-full h-full object-contain transform transition-transform duration-500 ease-in-out group-hover:scale-110"
                />
              </div>

              <div
                class="absolute top-[15px] right-[4px] w-[45px] h-[45px] bg-[#ff0018] rounded-full flex justify-center items-center"
              >
                <span class="text-[#fff] font-medium text-[10px]">
                  <p>{{car.discount}}%</p>
                  ছাড়
                </span>
              </div>

              <div class="text-[#000] text-[15px] capitalize font-medium mt-2">
                <p>{{car.name}}</p>
              </div>

              <div
                class="flex items-center gap-1 text-[#e98c1d] mt-1 text-[12px]"
              >
                <i class="far fa-star"></i>
                <i class="far fa-star"></i>
                <i class="far fa-star"></i>
                <i class="far fa-star"></i>
                <i class="far fa-star"></i>
              </div>

              <div class="mt-[18px] mb-[5px]">
                <p class="text-[#000000] font-medium mt-[5px] text-[18px]">
                  <del class="text-[#999] font-medium text-[14px] mr-[5px]"
                    >৳ {{car.current_price}}</del
                  >
                  ৳ {{car.regular_price}}
                </p>
              </div>

              <button
                class="bg-[#ff0000] text-[#fff] py-[6px] text-[16px] uppercase w-full transform transition-all duration-300 ease-in-out hover:bg-[#d40000]"
              >
                অর্ডার করুন
              </button>
            </div>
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
            <div
              class="w-full border border-[#b0b0b0] p-[13px] transform duration-300 transition-all mt-[6px] mb-[30px] hover:translate-y-[-5px] z-20 relative group"
            >
              <div class="h-[200px] overflow-hidden">
                <img
                  :src="pc.img"
                  alt="image"
                  class="w-full h-full object-contain transform transition-transform duration-500 ease-in-out group-hover:scale-110"
                />
              </div>

              <div class="absolute top-[15px] right-[4px] w-[45px] h-[45px] bg-[#ff0018] rounded-full flex justify-center items-center"
              >
                <span class="text-[#fff] font-medium text-[10px]">
                  <p>{{pc.discount}}%</p>
                  ছাড়
                </span>
              </div>

              <div class="text-[#000] text-[15px] capitalize font-medium mt-2">
                <p>{{pc.name}}...</p>
              </div>

              <div
                class="flex items-center gap-1 text-[#e98c1d] mt-1 text-[12px]"
              >
                <i class="far fa-star"></i>
                <i class="far fa-star"></i>
                <i class="far fa-star"></i>
                <i class="far fa-star"></i>
                <i class="far fa-star"></i>
              </div>

              <div class="mt-[18px] mb-[5px]">
                <p class="text-[#000000] font-medium mt-[5px] text-[18px]">
                  <del class="text-[#999] font-medium text-[14px] mr-[5px]"
                    >৳ {{pc.current_price}}</del
                  >
                  ৳ {{pc.regular_price}}
                </p>
              </div>

              <button class="bg-[#ff0000] text-[#fff] py-[6px] text-[16px] uppercase w-full transform transition-all duration-300 ease-in-out hover:bg-[#d40000]"
              >
                অর্ডার করুন
              </button>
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
            src="https://demo.tasmalifestyle.com/public/uploads/banner/1740476760174025063801_PB_LP_Banner.webp"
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
				<img src="https://demo.tasmalifestyle.com/public/uploads/banner/173643113867575302_2472100143020289_2326622559207948288_n.jpg" alt="">
              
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
				<img src="https://demo.tasmalifestyle.com/public/uploads/banner/1740250618QCY-watch-banner-1024x302.webp" alt="" class="w-full h-full">
				<img src="https://demo.tasmalifestyle.com/public/uploads/banner/174025063801_PB_LP_Banner.webp" alt="" class="w-full h-full">

			</div>

		</div>

	</section>
  </div>
</template>
