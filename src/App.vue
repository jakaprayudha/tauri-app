<script setup>
import { invoke } from "@tauri-apps/api/core"

async function sayHello() {
  const message = await invoke("greet", { name: "Zack" })
  alert(message)
}
</script>

<template>
  <div style="padding: 20px">
    <h1>Tauri + Vue</h1>
    <button @click="sayHello">Say Hello Imzack Developer</button>
  </div>
</template>