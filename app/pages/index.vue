<template>
  <div class="min-h-screen">
    <NuxtPage />
    <div>
      <UHeader title="" toggle-side="left" class="p-20">
        <img class="w-15 sm:w-30 md:w-100" src="/assets/txt.webp" alt="header">
      </UHeader>
    </div>
    <div class="relative w-full">
      <img src="/assets/bg.jpg" alt="background" class="w-full h-screen object-cover">
      <div class="absolute inset-0 flex flex-col items-center justify-center text-center">
        <p class="text-gray-900 text-xl font-semibold">
          <span class="ms-13">MARCI METZGER - THE RIDGE REALTY GROUP</span>
        </p>
        <p class="text-gray-900 text-6xl font-bold mb-10">
          <span>Pahrump Realtor</span>
        </p>
        <UButton class="flex justify-center rounded-4xl h-15 w-30 font-bold bg-white hover:bg-white/50 text-gray-700 transition delay-150 duration-300 ease-in-out hover:-translate-y-1 hover:scale-110 cursor-pointer">CALL NOW</UButton>
      </div>
    </div>

    <div class="w-full bg-gray-900">
      <div class="flex flex-col items-center">
        <p class="font-semibold text-2xl text-white mt-10 mb-10">MARCI METZGER</p>
        <UAvatar src="https://img1.wsimg.com/isteam/ip/067a4d42-19e8-46d9-9bed-578bf62dd44e/photo-5db79f9.jpg/:/cr=t:14.65%25,l:0%25,w:100%25,h:66.64%25/rs=w:365,h:365,cg:true" class="h-70 w-70 mb-7" />
        <p class="font-semibold text-2xl text-white mb-7">REALTOR FOR NEARLY 3</p>
        <p class="text-xl text-white mb-15">206-919-6886</p>
      </div>

      <div class="bg-white">
        <p class="flex justify-center font-semibold text-2xl text-gray-900 pt-15 mb-15">GET IT SOLD</p>
        <div>
          <UContainer>
            <div class="flex mb-15">
              <img src="https://img1.wsimg.com/isteam/stock/3395/:/cr=t:11.02%25,l:0%25,w:100%25,h:77.95%25/rs=w:600,h:300,cg:true" alt="caption">
              <div class="flex-1 ms-10 mt-20">
                <p class="flex justify-center font-semibold text-xl text-gray-900 mb-10">Top Residential Sales Last 5 Years</p>
                <p class="text-center text-gray-900">We helped nearly 90 clients in 2021, and closed 28.5 million in sales! Our team works hard everyday to grow and learn, so that we may continue to excel in our market. Our clients deserve our best, & we want to make sure our best is better every year.</p>
              </div>
            </div>

            <div class="flex mb-15">
              <div class="flex-1 me-10 mt-20">
                <p class="flex justify-center font-semibold text-xl text-gray-900 mb-10">Don't Just List it...</p>
                <p class="text-center text-gray-900">Get it SOLD! We exhaust every avenue to ensure our listings are at the fingertips of every possible buyer, getting you top dollar for your home.</p>
              </div>
              <img src="https://img1.wsimg.com/isteam/stock/107927/:/rs=w:600,h:300,cg:true,m/cr=w:600,h:300" alt="caption-2">
            </div>

            <div class="flex mb-15">
              <img src="https://img1.wsimg.com/isteam/stock/771/:/cr=t:5.36%25,l:1.76%25,w:96.47%25,h:89.29%25/rs=w:600,h:300,cg:true,m" alt="caption-3">
              <div class="flex-1 ms-10 mt-20">
                <p class="flex justify-center font-semibold text-xl text-gray-900 mb-10">Guide to Buyers</p>
                <p class="text-center text-gray-900">Nobody knows the market like we do. Enjoy having a pro at your service. Market analysis, upgrades lists, contractors on speed dial, & more!</p>
              </div>
            </div>
          </UContainer>

          <div class="relative w-full">
            <img src="/assets/bg2.jpg" alt="background-2" class="w-full h-150 mb-10 object-cover">
            <p class="absolute inset-0 flex justify-center font-semibold text-4xl text-white mt-25">Find Your Dream Home</p>
            <UCard class="absolute inset-30 mt-20">
              <p class="text-gray-900 text-2xl font-semibold">Search Listings</p>
              <div class="flex mt-7">
                <div>
                  <UFormField label="Location" name="location" :ui="{label: 'text-gray-900'}">
                    <UInputMenu placeholder="Select location" :items="items" class="w-70" size="xl" :ui="{base: 'border-1 border-gray-300 focus:border-gray-900 focus:ring-0'}" style="box-shadow: none !important;" />
                  </UFormField>
                </div>

                <div>
                  <UFormField label="Type" name="type" class="ms-10" :ui="{label: 'text-gray-900'}">
                    <UInputMenu placeholder="Select" :items="type" class="w-70" size="xl" :ui="{base: 'border-1 border-gray-300 focus:border-gray-900 focus:ring-0'}" style="box-shadow: none !important;" />
                  </UFormField>
                </div>
                
                <div>
                  <UFormField label="Sort By" name="sort" class="ms-10" :ui="{label: 'text-gray-900'}">
                    <UInputMenu placeholder="Select" :items="sorts" class="w-70" size="xl" :ui="{base: 'border-1 border-gray-300 focus:border-gray-900 focus:ring-0'}" style="box-shadow: none !important;" />
                  </UFormField>
                </div>
              </div>

              <div class="flex mt-7">
                <div>
                  <UFormField label="Bedrooms" :ui="{label: 'text-gray-900'}">
                    <UInputMenu placeholder="Any Number" :items="room" class="w-32" size="lg" :ui="{base: 'border-1 border-gray-300 focus:border-gray-900 focus:ring-0'}" style="box-shadow: none !important;" />
                  </UFormField>
                </div>

                <div>
                  <UFormField label="Baths" class="ms-6" :ui="{label: 'text-gray-900'}">
                    <UInputMenu placeholder="Any Number" :items="bath" class="w-32" size="lg" :ui="{base: 'border-1 border-gray-300 focus:border-gray-900 focus:ring-0'}" style="box-shadow: none !important;" />
                  </UFormField>
                </div>

                <div>
                  <UFormField label="Min Price" name="price" class="ms-10" :ui="{ label: 'text-gray-900' }">
                    <UInput v-model="state.price" :ui="{ base: 'bg-transparent border-0 border-b-2 border-gray-300 focus:border-gray-900 focus:ring-0' }" style="box-shadow: none !important;" class="w-32" />
                  </UFormField>
                </div>

                <div>
                  <UFormField label="Max Price" name="max" class="ms-6" :ui="{ label: 'text-gray-900' }">
                    <UInput v-model="state.max" :ui="{ base: 'bg-transparent border-0 border-b-2 border-gray-300 focus:border-gray-900 focus:ring-0' }" style="box-shadow: none !important;" class="w-32" />
                  </UFormField>
                </div>

                <UButton class="flex justify-center rounded-4xl h-13 w-full ms-10 font-bold bg-gray-200 text-gray hover:bg-white/50 disabled:bg-gray-300" disabled>Search Now</UButton>
              </div>
            </UCard>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
const items = ref([''])
const type = ref([''])
const sorts = ref(['Newest', 'Oldest', 'Least Expensive to Most', 'Most Expensive to Least'])
const room = ref(['Studio', '1+', '2+', '3+', '4+', '5+', '6+'])
const bath = ref(['1+', '2+', '3+', '4+', '5+', '6+'])

const state = reactive({
  price: '',
  max: ''
})

  const errors = []
  if (!state.price) errors.push({ name: 'price', message: '' })
  if (!state.max) errors.push({ name: 'max', message: '' })

</script>