<template>
  <!-- <RouterLink to="/">Home</RouterLink>
        <RouterLink to="/about">About</RouterLink> -->
  <div class="w-full py-4 sticky top-0 z-50 bg-[#FFFFFF]">
    <div class="max-w-[1200px] mx-auto px-[12px] flex flex-col gap-2">
      <div class="w-full flex justify-between items-center">
        <!-- show only mobaile view -->
        <span
          @click="menuOpen = true"
          class="text-[22px] font-bold md:hidden flex"
          ><i class="fa-solid fa-bars"></i
        ></span>
        <!-- menu -->
        <img
          src="https://tasmalifestyle.com/storage/26/ChatGPT_Image_Jul_25__2025__10_22_38_PM-removebg-preview.png"
          alt=""
        />
        <!-- descktop search option -->
        <div
          class="lg:min-w-[612px] min-w-[450px] md:flex hidden h-[37px] border border-[#1d2224] rounded-md"
        >
          <form action="" class="w-[90%]">
            <input
              type="text"
              placeholder="Search Product..."
              class="w-full h-full outline-none text-[12px] font-bold px-[5px] bg-[#f7f7f7] rounded-l-md"
            />
          </form>
          <div
            class="w-[10%] h-full bg-[#FF0000] rounded-r-md flex justify-center items-center text-white"
          >
            <i class="fa-solid fa-magnifying-glass"></i>
          </div>
        </div>

        <div class="flex items-center gap-4 relative">
          <!-- Track Order -->
          <div class="md:flex hidden items-center text-[15px] text-[#000]">
            <i class="fa fa-truck"></i>
            Track Order
          </div>

          <!-- Cart Icon with Dropdown -->
          <div class="text-[15px] relative group cursor-pointer">
            <i class="fa-solid fa-cart-shopping"></i>
            <span
              class="absolute top-[-8px] right-[-12px] w-[18px] h-[18px] rounded-full bg-[#ff0000] text-white text-[12px] flex justify-center items-center"
            >
              0
            </span>

            <!-- Dropdown -->
            <div
              class="w-[390px] max-h-[500px] absolute top-[55px] right-0 z-50 bg-white p-[10px] shadow-[0px_0px_5px_1px_#ddd] transition-all duration-300 flex flex-col justify-center items-center opacity-0 invisible group-hover:opacity-100 group-hover:visible"
            >
              <strong class="my-[8px] mt-[8px] text-[15px]"
                >সর্বমোট : ৳0.00</strong
              >
              <a
                href="#"
                class="w-full py-[10px] mt-[5px] bg-[#ff0018] text-center rounded-md text-white"
              >
                অর্ডার করুন
              </a>
            </div>
          </div>
        </div>
      </div>

      <!-- mobile searching -->

      <!-- descktop search option -->
      <div
        class="w-full flex md:hidden h-[37px] border border-[#1d2224] rounded-md"
      >
        <form action="" class="w-[90%]">
          <input
            type="text"
            placeholder="Search Product..."
            class="w-full h-full outline-none text-[12px] font-bold px-[5px] bg-[#f7f7f7] rounded-l-md"
          />
        </form>
        <div
          class="w-[10%] h-full bg-[#FF0000] rounded-r-md flex justify-center items-center text-white"
        >
          <i class="fa-solid fa-magnifying-glass"></i>
        </div>
      </div>
    </div>

    <!-- sidebar -->
    <div
      v-if="menuOpen"
      class="md:hidden fixed top-0 left-0 w-[300px] h-[100vh] z-50 bg-white transition-all duration-300 ease-in-out overflow-auto"
    >
      <!-- Logo -->
      <div
        class="flex items-center justify-between border-b border-[#ddd] py-[10px] px-[15px]"
      >
        <img
          src="https://tasmalifestyle.com/storage/26/ChatGPT_Image_Jul_25__2025__10_22_38_PM-removebg-preview.png"
          alt="mobile"
          class="w-auto h-[40px]"
        />
        <span
          @click="menuOpen = false"
          class="text-[22px] font-bold cursor-pointer"
          ><i class="fa-solid fa-xmark"></i
        ></span>
      </div>

      <!-- Menu -->
      <ul>
        <li v-for="(item, index) in menu" :key="index" class="block">
          <!-- Parent item -->
          <div
            class="flex justify-between items-center pr-[5px] py-[10px] capitalize font-[600px] text-[#222] cursor-pointer"
            @click="toggle(index)"
          >
            <div class="flex gap-2 items-center">
              <img
                v-if="item.icon"
                :src="item.icon"
                alt=""
                class="w-[20px] h-auto"
              />
              {{ item.name }}
            </div>

            <!-- Show arrow if has children -->
            <span v-if="item.children && item.children.length">
              <i
                :class="
                  openIndex === index
                    ? 'fa-solid fa-angle-up'
                    : 'fa-solid fa-angle-down'
                "
              ></i>
            </span>
          </div>

          <!-- Subitems -->
          <ul
            v-if="item.children && item.children.length && openIndex === index"
            class="pl-[2.5rem]"
          >
            <li
              v-for="(child, cIndex) in item.children"
              :key="cIndex"
              class="py-2 text-[#555] hover:text-red-500 cursor-pointer"
            >
              {{ child }}
            </li>
          </ul>
        </li>
      </ul>
    </div>
  </div>
</template>

<script setup>
import { ref } from "vue";

// Sample menu data
const menu = ref([
  {
    name: "Premium Gadgetz",
    icon: "https://demo.tasmalifestyle.com/public/uploads/category/1740306733-gadget-png-pic.webp",
    children: [
      "Smart Lamp & Lights",
      "Premium Backpack & bag",
      "Trendy & Smart Gadget",
      "Fashion & Life Style",
      "Health Care Gadgetz",
      "Toys",
    ],
  },
  {
    name: "Car Accessories",
    icon: "https://demo.tasmalifestyle.com/public/uploads/category/1740306792-automobile-car-accessories-transparent-images.webp",
    children: [
      "Car Dash Camera",
      "Car Jump Starter",
      "Car Tire Inflator",
      "Car Vacuum Cleaner",
    ],
  },
  {
    name: "Music Accessories",
    icon: "https://demo.tasmalifestyle.com/public/uploads/category/1740306909-pngimg.com---headphones_png101980.webp",
    children: ["TWS", "Bluetooth Neckband Earphone", "Bluetooth Speaker"],
  },
  {
    name: "Mobile Accessories",
    icon: "https://demo.tasmalifestyle.com/public/uploads/category/1740307041-download.webp",
    children: ["Charging Cable", "Charger Adapter", "Screen Protector"],
  },
  {
    name: "Multifunctional Hub",
    icon: "https://demo.tasmalifestyle.com/public/uploads/category/1740307131-pngtree-usb-docking-station-widely-compatible-png-image_13280168.webp",
    children: [],
  },
  {
    name: "Power Bank",
    icon: "https://demo.tasmalifestyle.com/public/uploads/category/1740307192-pngtree-metal-portable-power-bank-png-image_13261164.webp",
    children: [],
  },
  {
    name: " Smart Watch",
    icon: "https://demo.tasmalifestyle.com/public/uploads/category/1740307265-pngtree-the-smartwatch-banner-png-image_14878614.webp",
    children: [],
  },
  {
    name: "PC Accessories",
    icon: "https://demo.tasmalifestyle.com/public/uploads/category/1740307343-computer-mouse-152249_640.webp",
    children: [],
  },
  {
    name: "Laptop & Computer",
    icon: "https://demo.tasmalifestyle.com/public/uploads/category/1740307427-gaming-computer-png-image.webp",
    children: [],
  },
  {
    name: "Bike & Car",
    icon: "https://demo.tasmalifestyle.com/public/uploads/category/1740307578-car.webp",
    children: [],
  },
  {
    name: "Solor & Eelectric",
    icon: "https://demo.tasmalifestyle.com/public/uploads/category/1740308847-solar-panel-cell-lxnrgb6-600.webp",
    children: [],
  },
]);

const menuOpen = ref(false);

// Track which parent is open
const openIndex = ref(null);

function toggle(index) {
  openIndex.value = openIndex.value === index ? null : index;
}

// menu close
const closeMenu = () => {
  menuOpen.value = false;
};
</script>
