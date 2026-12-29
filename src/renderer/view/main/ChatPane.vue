
<script setup lang="ts">
import { ref, nextTick } from "vue";

interface ChatMessage {
  role: "user" | "assistant";
  content: string;
}

const props = withDefaults(
  defineProps<{
    messages?: ChatMessage[];
  }>(),
  {
    messages: () => [],
  },
);

const emit = defineEmits<{
  send: [message: string];
}>();

const inputText = ref("");
const inputArea = ref<HTMLTextAreaElement | null>(null);
const sending = ref(false);

async function sendMessage() {
  const message = inputText.value.trim();

  if (!message || sending.value) return;

  sending.value = true;
  inputText.value = "";

  emit("send", message);

  await nextTick();
  inputArea.value?.focus();

  sending.value = false;
}
</script>

<template>
  <section class="chat-pane">
    <header class="chat-header">
      <strong>縁側将棋</strong>
      <span>対局しながらお話ししましょう</span>
    </header>

    <div class="chat-messages">
      <div v-if="props.messages.length === 0" class="welcome">
        <strong>こんにちは！</strong>
        <p>
          今日も一局、楽しく指しましょう。
          将棋の相談も雑談もどうぞ。
        </p>
      </div>

      <div
        v-for="(message, index) in props.messages"
        :key="index"
        class="message"
        :class="message.role"
      >
        <div class="message-name">
          {{ message.role === "user" ? "あなた" : "ChatGPT" }}
        </div>
        <div class="message-content">
          {{ message.content }}
        </div>
      </div>
    </div>

    <form class="chat-input" @submit.prevent="sendMessage">
      <textarea
        ref="inputArea"
        v-model="inputText"
        placeholder="ここにメッセージを入力..."
        rows="2"
        @keydown.enter.exact.prevent="sendMessage"
      />

      <button
        type="submit"
        :disabled="!inputText.trim() || sending"
      >
        送信
      </button>
    </form>
  </section>
</template>

<style scoped>
.chat-pane {
  display: flex;
  flex-direction: column;
  width: 100%;
  height: 100%;
  min-height: 260px;
  background: var(--background-color, #ffffff);
  color: var(--text-color, #222222);
}

.chat-header {
  padding: 12px;
  border-bottom: 1px solid #cccccc;
}

.chat-header strong {
  display: block;
  font-size: 17px;
}

.chat-header span {
  display: block;
  margin-top: 4px;
  font-size: 12px;
  opacity: 0.7;
}

.chat-messages {
  flex: 1;
  min-height: 100px;
  overflow-y: auto;
  padding: 12px;
}

.welcome {
  padding: 16px;
  border-radius: 10px;
  background: #f1f1f1;
}

.welcome p {
  margin-bottom: 0;
}

.message {
  max-width: 85%;
  margin-bottom: 12px;
  padding: 10px;
  border-radius: 10px;
  white-space: pre-wrap;
  overflow-wrap: anywhere;
}

.message.user {
  margin-left: auto;
  background: #dcebdc;
}

.message.assistant {
  margin-right: auto;
  background: #eeeeee;
}

.message-name {
  margin-bottom: 5px;
  font-size: 12px;
  font-weight: bold;
}

.message-content {
  font-size: 14px;
  line-height: 1.5;
}

.chat-input {
  display: flex;
  align-items: stretch;
  gap: 8px;
  padding: 10px;
  border-top: 1px solid #cccccc;
}

.chat-input textarea {
  flex: 1;
  min-width: 0;
  resize: none;
  padding: 10px;
  border: 1px solid #bbbbbb;
  border-radius: 8px;
  font-size: 14px;
}

.chat-input button {
  min-width: 65px;
  border: none;
  border-radius: 8px;
  background: #477b52;
  color: white;
  font-size: 14px;
  font-weight: bold;
}

.chat-input button:disabled {
  opacity: 0.5;
}
</style>
