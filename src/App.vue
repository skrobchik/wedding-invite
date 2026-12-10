<script setup lang="ts">

import { ref } from 'vue'
import Map from './components/Map.vue';
import Itinerary from './components/Itinerary.vue';
import Ticket from './components/Ticket.vue';

type TabKey = 'map' | 'itinerary' | 'ticket'
const activeTab = ref<TabKey>('ticket')
const inviteCode = ref('')

</script>

<template>
  <div v-show="inviteCode.length == 0">
    <form>
      <label for="invite-code">Codigo de invitacion:</label>
      <input type="text" id="invite-code" v-model="inviteCode" requred/>
      <input type="submit" value="Ingresar"> 
    </form>
  </div>
  <div v-show="inviteCode.length != 0">
    <div v-show="activeTab == 'ticket'">
      <Ticket />
    </div>
    <div v-show="activeTab == 'itinerary'">
      <Itinerary />
    </div>
    <div v-show="activeTab == 'map'">
      <Map />
    </div>
    <nav>
      <button @click="activeTab = 'ticket'">Boleto</button>
      <button @click="activeTab = 'itinerary'">Itinerario</button>
      <button @click="activeTab = 'map'">Asientos</button>
    </nav>
  </div>
</template>
