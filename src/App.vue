<script setup>
import AssessmentResult from './components/AssessmentResult.vue'

function handleView(payload) {
  // payload: { index, item, open }
  console.log('Detail toggled:', payload)
}
</script>

<template>
  <main style="padding:20px; background:#ffffff; min-height:100vh;">
    <AssessmentResult @view="handleView" />
  </main>
</template>
