<template>
    <div class="content-layout">
        <!-- 左侧文档内容区域 -->
        <div class="content-left">
            <Editor />
        </div>
        <!-- 右侧聊天对话框区域 -->
        <div class="content-right" v-if="!isFullscreen">
            <div class="chat-container">
                <div class="chat-header">
                    <h3>聊天助手</h3>
                </div>
                <div class="chat-messages">
                    <!-- 聊天消息列表 -->
                    <div class="message message-system">
                        <p>你好！我是文档助手，有什么可以帮你的？</p>
                    </div>
                </div>
                <div class="chat-input">
                    <el-input v-model="chatMessage" placeholder="输入消息..." clearable />
                    <el-button type="primary" @click="sendChatMessage">发送</el-button>
                </div>
            </div>
        </div>
    </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import Editor from '@/components/Editor.vue'

const props = defineProps<{
  isFullscreen: boolean
}>()

// 聊天消息
const chatMessage = ref('')

// 发送聊天消息
const sendChatMessage = () => {
    if (chatMessage.value.trim()) {
        console.log('发送聊天消息:', chatMessage.value)
        // 这里可以添加聊天消息发送逻辑
        chatMessage.value = ''
    }
}
</script>

<style scoped lang="less">
.content-layout {
    width: 100%;
    height: 100%;
    display: flex;
}

.content-left {
    flex: 1;
    height: 100%;
    background-color: #ffffff;
}

.content-right {
    width: 320px;
    height: 100%;
    background-color: #ffffff;
    border-left: 1px solid #e5e6eb;
    display: flex;
    flex-direction: column;
}

.chat-container {
    flex: 1;
    display: flex;
    flex-direction: column;
}

.chat-header {
    padding: 16px;
    border-bottom: 1px solid #e5e6eb;
    text-align: center;
}

.chat-header h3 {
    margin: 0;
    font-size: 16px;
    font-weight: 500;
    color: #1d2129;
}

.chat-messages {
    flex: 1;
    padding: 16px;
    overflow-y: auto;
}

.message {
    margin-bottom: 16px;
    padding: 8px 12px;
    border-radius: 4px;
}

.message-system {
    background-color: #f0f2f5;
    color: #86909c;
    text-align: center;
}

.chat-input {
    padding: 16px;
    border-top: 1px solid #e5e6eb;
    display: flex;
    gap: 8px;
}

.chat-input .el-input {
    flex: 1;
}
</style>