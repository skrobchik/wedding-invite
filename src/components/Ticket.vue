<script setup>
import { useQRCode
 } from '@vueuse/integrations/useQRCode'

 const qrcode = useQRCode('Hello World!')
</script>

<template>

This is the ticket

<img :src="qrcode" alt="Codigo QR" />

</template>