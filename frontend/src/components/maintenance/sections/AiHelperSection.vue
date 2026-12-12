<template>
  <AiHelper :busy="busy" :stale="stale" @applied="applied" />
</template>

<script setup>
// The Doctor's AI helper, in its own Maintenance section. It needs the
// Doctor's state (a job running, sections out of date after a repair):
// read once on open and after each applied suggestion, which also tells
// the Doctor section to read again.
import { onMounted, ref } from 'vue'

import AiHelper from '/src/components/maintenance/doctor/AiHelper.vue'
import API from '/src/model/api'
import { doctorChanged } from '/src/model/doctorEvents'

const busy = ref(false)
const stale = ref([])

async function readDoctor() {
  try {
    const { data } = await API.doctorStatus()
    busy.value = data?.job?.state === 'running'
    stale.value = data?.stale || []
  } catch {
    // Kept as they were: the server checks again on Apply.
  }
}

function applied() {
  doctorChanged()
  readDoctor()
}

onMounted(readDoctor)
</script>
