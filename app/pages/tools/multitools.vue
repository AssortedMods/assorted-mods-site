<template>
  <PartPage
    family="tools"
    part="multitools"
  >
    <p>
      Multitools are one combined tool to do all the work of the parts it is made out of. This will
      help save hotbar space so you only need one tool rather than 5.
    </p>
    <GalleryShot name="multitools" />
    <div class="grid grid-cols-1 lg:grid-cols-2 xl:grid-cols-3 gap-4">
      <Recipe id="assortedmultitools:wooden_multitool" />
      <Recipe id="assortedmultitools:stone_multitool" />
      <Recipe id="assortedmultitools:golden_multitool" />
      <Recipe id="assortedmultitools:iron_multitool" />
      <Recipe id="assortedmultitools:diamond_multitool" />
      <Recipe id="assortedmultitools:netherite_multitool" />
    </div>
    <p>
      You are able to upgrade from Diamond MultiTool to Netherite MultiTool using a block of
      Netherite.
    </p>
    <Recipe id="assortedmultitools:netherite_multitool_smithing" />

    <SectionHeading name="config">
      Config
    </SectionHeading>
    <p>
      A multitool lasts longer than a single tool of its material. Its durability is the material's
      <i>maxUses</i> times <i>multitools.&lt;material&gt;.durabilityModifier</i>, which is 4.5 by
      default. The five tools it is crafted from have 5 times between them, so half a tool of
      durability is the price of the hotbar space. That lives in the <i class="text-gray-600">assortedmultitools-common</i> config file.
      The material values themselves are shared by every Assorted mod and are explained on the
      <NuxtLink
        class="page-link"
        to="/tools/gear-sets"
      >
        Gear Sets
      </NuxtLink> page.
    </p>
  </PartPage>
</template>

<script setup lang="ts">
definePageMeta({
  pageTitle: 'Tools | Multitools'
})
</script>
