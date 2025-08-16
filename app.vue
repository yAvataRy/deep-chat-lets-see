<template>
  <h1>Deep Chat</h1>
  <!-- demo/textInput are examples of passing an object directly into a property (if this does not work refer to data values like in the history example) -->
  <!-- history is an example of passing a data object into a property -->
  <deep-chat
    v-if="isLoaded"
    :demo="true"
    :textInput="{ placeholder: { text: 'Welcome to the demo!' } }"
    :history="history"
  />
</template>

<script lang="ts">
export default {
  async mounted() {
    if (process.client) {
      // dynamically import the component and conditionally render it via isLoaded
      // when it has finished importing
      await import('deep-chat');
      this.isLoaded = true;
    }
  },
  data() {
    return {
      history: [
        { role: 'user', text: 'Hey, how are you today?' },
        { role: 'ai', text: 'I am doing very well!' },
        { role: 'ai', text: 'And you?' },
      ],
      isLoaded: false,
    };
  },
};
</script>

<style>
div {
  font-family: sans-serif;
  text-align: center;
  justify-content: center;
  display: grid;
}
</style>
