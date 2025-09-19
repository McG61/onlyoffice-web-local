<template>
  <div class="home-container">
    <!-- 第一栏：背景图 + 文案 -->
    <section class="header-section">
      
    </section>

    <!-- 中间栏：标题 + 内容 -->
    <section class="middle-section">
      <div class="title">常用模块</div>
      
    </section>

    <!-- 第三栏：三列数据列表 -->
    <section class="data-section">
      <div v-for="(event, index) in events" :key="event.id" class="section-item">
        <el-divider v-if="index !== 0" direction="vertical" class="item-divider" />
        <div class="event-container">
          <div class="event-header">
            <span class="event-title">{{ event.title }}</span>
            <span>{{ event.title }}</span>
          </div>
          <section v-for="item in event.data" :key="item.id" class="event-list">
            <div class="item-content">
              <el-icon><IconDoc /></el-icon>
              <span class="text">{{ item.name }}</span>
              <span class="time">{{ formatTime(item.createdAt) }}</span>
            </div>
          </section>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import dayjs from 'dayjs'
import relativeTime from 'dayjs/plugin/relativeTime'
import 'dayjs/locale/zh-cn'
import IconDoc from '@/components/icons/IconDoc.vue'
import { Document, Folder, ChatDotSquare } from '@element-plus/icons-vue'
import { ElButton, ElCard, ElTable, ElTableColumn, ElProgress } from 'element-plus'
// 配置 dayjs，使用相对时间插件
dayjs.extend(relativeTime)
// 设置中文语言
dayjs.locale('zh-cn')

// 格式化时间函数
const formatTime = (timestamp: number | string) => {
  // 确保时间戳是有效的
  let time
  if (typeof timestamp === 'string') {
    // 如果是日期字符串，转换为 dayjs 对象
    time = dayjs(timestamp)
  } else {
    // 如果是数字，假设是时间戳（秒或毫秒）
    // 判断是否为毫秒时间戳（通常13位）
    time = dayjs(timestamp.toString().length > 10 ? timestamp : timestamp * 1000)
  }

  const now = dayjs()
  const todayStart = now.startOf('day')
  const yesterdayStart = todayStart.subtract(1, 'day')

  // 判断是否是今天
  if (time.isAfter(todayStart)) {
    return `今天${time.format('HH:mm')}`
  }
  // 判断是否是昨天
  else if (time.isAfter(yesterdayStart)) {
    return `昨天${time.format('HH:mm')}`
  }
  // 其他情况显示完整日期
  else {
    return time.format('YYYY-MM-DD')
  }
}
// 模拟数据 - 最近文档
const recentDocuments = ref([
  // 使用当前时间减去不同的天数来生成不同的时间戳
  { id: 1, name: '市场监督管理局食品安全.docx', createdAt: Date.now() - 0 },
  { id: 2, name: '市场监督管理局食品安全.docx', createdAt: Date.now() - 86400000 }, // 昨天
  { id: 3, name: '市场监督管理局食品安全.docx', createdAt: Date.now() - 172800000 }, // 前天
  { id: 4, name: '市场监督管理局食品安全.docx', createdAt: Date.now() - 604800000 } // 一周前
])

// 模拟数据 - 常用模板
const templates = ref([
  { id: 1, name: '市场监督管理局食品安全.docx', createdAt: Date.now() - 0 },
  { id: 2, name: '市场监督管理局食品安全.docx', createdAt: Date.now() - 86400000 },
  { id: 3, name: '市场监督管理局食品安全.docx', createdAt: Date.now() - 172800000 },
  { id: 4, name: '市场监督管理局食品安全.docx', createdAt: Date.now() - 604800000 }
])

// 模拟数据 - 常用模板
const templatess = ref([
  { id: 1, name: '市场监督管理局食品安全.docx', createdAt: Date.now() - 0 },
  { id: 2, name: '市场监督管理局食品安全.docx', createdAt: Date.now() - 86400000 },
  { id: 3, name: '市场监督管理局食品安全.docx', createdAt: Date.now() - 172800000 },
  { id: 4, name: '市场监督管理局食品安全.docx', createdAt: Date.now() - 604800000 }
])

const events = ref([
  { id: 1, title: '完成项目需求文档', data: recentDocuments },
  { id: 2, title: '创建季度报告', data: templates },
  { id: 3, title: '准备产品演示', data: templatess },
])

// 打开文档
const openDocument = (id: number) => {
  console.log('打开文档:', id)
  // 这里可以添加打开文档的逻辑
}

// 使用模板
const useTemplate = (id: number) => {
  console.log('使用模板:', id)
  // 这里可以添加使用模板的逻辑
}
</script>

<style scoped lang="less">
.home-container {
  width: 100%;
  min-height: 100vh;
  background-color: #f0f2f5;
}

.header-section,
.middle-section,
.data-section {
  display: flex;
  padding: 16px;
  background-color: #fff;
  border-radius: 8px;
}

.header-section {
  width: 100%;
  height: 280px;
}

/* 中间栏样式 */
.middle-section {
  width: 100%;
  height: 116px;
  margin: 16px 0;

  .title {
    height: 24px;
    font-size: 16px;
    font-weight: 600;
    line-height: 24px;
    color: #32374A;
  }
}


/* 第三栏样式 */
.data-section {
  display: flex;

  .section-item {
    display: flex;
    flex: 1;

    .item-divider {
      height: 100%;
      margin: 0;
    }
    .event-container {
      padding: 16px 24px;
      width: 100%;
      
      .event-header {
        margin-bottom: 16px;
        display: flex;
        align-items: center;
        justify-content: space-between;

        .event-title {
          font-size: 16px;
          font-weight: 600;
          line-height: 24px;
          color: #32374A;
        }
      }

      .item-content {
        display: flex;
        align-items: center;
        height: 38px;

        .text {
          flex: 1;
        }

        .time {
          width: 80px;
          text-align: right;
        }
      }
    }
  }
}

.data-columns {
  display: flex;
  gap: 24px;
}

.data-column {
  flex: 1;
  background-color: white;
  border-radius: 8px;
  padding: 20px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
}

.column-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 16px;
}

.column-header h3 {
  font-size: 18px;
  color: #1d2129;
  margin: 0;
}

/* 存储信息样式 */
.storage-info {
  margin-bottom: 24px;
}

.storage-details {
  text-align: right;
  color: #86909c;
  font-size: 14px;
  margin: 8px 0;
}

.storage-button {
  width: 100%;
  margin-top: 12px;
}

/* 文件统计样式 */
.file-stats {
  display: flex;
  justify-content: space-around;
  padding-top: 16px;
  border-top: 1px solid #e5e6eb;
}

.stat-item {
  text-align: center;
}

.stat-number {
  display: block;
  font-size: 24px;
  font-weight: 600;
  color: #409eff;
  margin-bottom: 4px;
}

.stat-label {
  font-size: 14px;
  color: #86909c;
}

/* 响应式调整 */
@media (max-width: 1200px) {
  .feature-cards {
    flex-wrap: wrap;
  }
  
  .data-columns {
    flex-wrap: wrap;
  }
  
  .data-column {
    flex: 0 0 calc(50% - 12px);
  }
}

@media (max-width: 768px) {
  .hero-section {
    height: 300px;
  }
  
  .hero-content h1 {
    font-size: 28px;
  }
  
  .hero-content p {
    font-size: 16px;
  }
  
  .feature-cards {
    flex-direction: column;
    align-items: center;
  }
  
  .feature-card {
    width: 100%;
    max-width: 320px;
  }
  
  .data-column {
    flex: 0 0 100%;
  }
}
</style>
