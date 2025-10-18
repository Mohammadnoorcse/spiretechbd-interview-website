<template>
  <div
    class="w-full border border-[#b0b0b0]  transform duration-300 transition-all mt-[6px] mb-[30px] hover:translate-y-[-5px] z-20 relative group"
  >
    <div class="h-[250px] overflow-hidden">
      <img
        :src="product.img"
        :alt="product.name"
        class="w-full h-full object-contain transform transition-transform duration-500 ease-in-out group-hover:scale-110"
      />
    </div>

    <div
      class="absolute top-[15px] right-[4px] w-[45px] h-[45px] bg-[#ff0018] rounded-full flex justify-center items-center"
    >
      <span class="text-[#fff] font-medium text-[10px]">
        <p>{{ product.discount }}%</p>
        ছাড়
      </span>
    </div>

    <div class="text-[#000] px-[13px] text-[15px] capitalize font-medium mt-2">
      <p>{{ product.name }}</p>
    </div>

    <div class="flex items-center gap-1 px-[13px] text-[#e98c1d] mt-1 text-[12px]">
      <i class="far fa-star"></i>
      <i class="far fa-star"></i>
      <i class="far fa-star"></i>
      <i class="far fa-star"></i>
      <i class="far fa-star"></i>
    </div>

    <div class="mt-[18px] mb-[5px] px-[13px]">
      <p class="text-[#000000] font-medium mt-[5px] text-[18px]">
        <del class="text-[#999] font-medium text-[14px] mr-[5px]">
          ৳ {{ product.current_price }}
        </del>
        ৳ {{ product.regular_price }}
      </p>
    </div>

    <button
      class="bg-[#ff0000] text-[#fff] py-[6px] text-[16px] uppercase w-full transform transition-all duration-300 ease-in-out hover:bg-[#d40000]"
    >
      অর্ডার করুন
    </button>
  </div>
</template>

<script setup>
defineProps({
  product: {
    type: Object,
    required: true,
  },
});
</script>
