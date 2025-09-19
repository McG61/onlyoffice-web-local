<template>
  <div class="home-container">
    <!-- 顶部展示栏 -->
    <header class="top-header" v-if="!isFullscreen">
      <div class="header-left">
        <img :src="headerLogo" alt="Logo" class="logo">
      </div>
      <div class="header-right">
        <span class="user-info">欢迎，用户</span>
        <el-button type="text" :icon="UserFilled">个人中心</el-button>
      </div>
    </header>

    <div class="main-content">
      <!-- 左侧菜单栏 -->
      <aside class="side-menu" v-if="!isFullscreen">
        <el-menu
          mode="vertical"
          v-model:default-active="selectedKeys[0]"
          :style="{ height: '100%', borderRight: 0 }"
          @select="handleMenuSelect"
        >
          <el-menu-item
            v-for="menuItem in menuItems"
            :key="menuItem.index"
            :index="menuItem.index"
          >
            <el-icon><component :is="menuItem.icon" /></el-icon>
            <span>{{ menuItem.label }}</span>
          </el-menu-item>
        </el-menu>
      </aside>

      <!-- 右侧内容区域 - 动态渲染组件 -->
      <main class="content-area">

        <div v-if="currentComponent && currentComponentOptions?.showFullScreen" class="fullscreen-toggle">
          <el-button 
            type="text" 
            :icon="isFullscreen ? Close : FullScreen" 
            @click="toggleFullscreen"
            :title="isFullscreen ? '退出全屏' : '全屏展示'"
          />
          <el-button 
            type="text" 
            :icon="Download" 
            @click="handleDownload"
            title="导出"
          />
        </div>
        <component v-if="currentComponent" :is="currentComponent" :is-fullscreen="isFullscreen" />
        <div v-else>
          <EmptyComponent />
        </div>
      </main>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue'
import IconHome from '@/components/icons/IconHome.vue'
import headerLogo from '@/assets/header_left.svg'
import {
  HomeFilled,
  ChatDotSquare,
  Document,
  Download,
  Folder,
  CollectionTag,
  Delete,
  UserFilled,
  FullScreen,
  Close,
} from '@element-plus/icons-vue'
import Editor from '@/components/Editor.vue'
import EmptyComponent from '@/components/EmptyComponent.vue'
import InterrogationRecords from '@/views/interrogation_records/index.vue'
import Home from '@/views/home/index.vue'

// 控制是否全屏展示
const isFullscreen = ref(false)

// 当前选中的菜单
const selectedKeys = ref<string[]>(['1'])

// 菜单配置列表
const menuItems = [
  {
    index: '1',
    label: '首页',
    icon: IconHome,
    component: Home,
    options: {
      showFullScreen: false,
    }
  },
  {
    index: '2',
    label: '案件来源登记表生成',
    icon: ChatDotSquare,
    component: EmptyComponent,
    options: {
      showFullScreen: false,
    }
  },
  {
    index: '3',
    label: '立案审批表',
    icon: Document,
    component: EmptyComponent,
    options: {
      showFullScreen: false,
    }
  },
  {
    index: '4',
    label: '询问笔录生成',
    icon: Document,
    component: InterrogationRecords,
    options: {
      showFullScreen: true,
    }
  },
  {
    index: '5',
    label: '证据清单生成',
    icon: Document,
    component: Editor,
    options: {
      showFullScreen: true,
    }
  },
  {
    index: '6',
    label: '立案依据参考',
    icon: Delete,
    component: EmptyComponent,
    options: {
      showFullScreen: false,
    }
  },
  {
    index: '7',
    label: '案件终结报告生成',
    icon: Delete,
    component: EmptyComponent,
    options: {
      showFullScreen: false,
    }
  },
  {
    index: '8',
    label: '行政处罚听证告知书',
    icon: Delete,
    component: EmptyComponent,
    options: {
      showFullScreen: false,
    }
  },
  {
    index: '9',
    label: '行政处罚决定书',
    icon: Delete,
    component: EmptyComponent,
    options: {
      showFullScreen: false,
    }
  },
  {
    index: '10',
    label: '不予处罚决定书',
    icon: Delete,
    component: EmptyComponent,
    options: {
      showFullScreen: false,
    }
  },
  {
    index: '11',
    label: '行政处罚告知书',
    icon: Delete,
    component: EmptyComponent,
    options: {
      showFullScreen: false,
    }
  },
  {
    index: '12',
    label: '办案文书审批',
    icon: Delete,
    component: EmptyComponent,
    options: {
      showFullScreen: false,
    }
  },
]
const currentComponent = computed(() => {
  const currentMenuItem = menuItems.find(item => item.index === selectedKeys.value[0])
  return currentMenuItem?.component || null
})

const currentComponentOptions = computed(() => {
  const currentMenuItem = menuItems.find(item => item.index === selectedKeys.value[0])
  return currentMenuItem?.options || null
})

// 切换全屏状态
const toggleFullscreen = () => {
  isFullscreen.value = !isFullscreen.value
}

// 处理下载
const handleDownload = () => {
  // 这里可以添加下载逻辑
  console.log('导出文档')
}

// 处理菜单选择
const handleMenuSelect = (key: string, keyPath: string[]) => {
  selectedKeys.value = [key]
  // 这里可以根据选中的菜单项执行不同的操作
}
</script>

<style scoped lang="less">
/* 样式保持不变 */
.home-container {
  width: 100%;
  height: 100vh;
  display: flex;
  flex-direction: column;
  background-color: #f0f2f5;
}

/* 顶部展示栏样式 */
.top-header {
  height: 64px;
  background-color: #ffffff;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 24px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  background: url('@/assets/header_bg.png') no-repeat;
  background-size: auto 100%;
}

.header-left {
  display: flex;
  align-items: center;
  gap: 16px;

  .logo {
    // width: 44px;
    height: 48px;
  }
}


.header-title {
  margin: 0;
  font-size: 20px;
  font-weight: 600;
  color: #1d2129;
}

.header-right {
  display: flex;
  align-items: center;
  gap: 16px;
}

.user-info {
  color: #4e5969;
}

/* 主内容区域样式 */
.main-content {
  flex: 1;
  display: flex;
  overflow: hidden;
}

/* 左侧菜单栏样式 */
.side-menu {
  width: 200px;
  background-color: #ffffff;
  border-right: 1px solid #e5e6eb;
}

/* 添加以下样式调整el-menu-item高度 */
.side-menu .el-menu-item {
  height: 40px;
  line-height: 40px;
}

/* 右侧内容区域样式 */
.content-area {
  flex: 1;
  padding: 24px;
  overflow-y: auto;
}

.content-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 24px;
}

.content-header h2 {
  margin: 0;
  font-size: 24px;
  color: #1d2129;
}

/* 文档列表样式 */
.document-list {
  margin-bottom: 32px;
}

.document-list h3 {
  margin-bottom: 16px;
  font-size: 18px;
  color: #1d2129;
}

.document-cards {
  display: flex;
  gap: 16px;
}

.document-card {
  width: 240px;
  height: 120px;
  background-color: #ffffff;
  border-radius: 8px;
  padding: 16px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
  display: flex;
  flex-direction: column;
  justify-content: space-between;
}

.card-header {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 8px;
}

.file-icon {
  color: #409eff;
  font-size: 24px;
}

.file-name {
  font-size: 14px;
  color: #1d2129;
  font-weight: 500;
}

.card-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.file-date {
  font-size: 12px;
  color: #86909c;
}

/* 存储信息样式 */
.storage-info {
  background-color: #ffffff;
  border-radius: 8px;
  padding: 24px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
}

.storage-info h3 {
  margin: 0 0 16px 0;
  font-size: 18px;
  color: #1d2129;
}

.storage-info p {
  margin: 8px 0 0 0;
  font-size: 14px;
  color: #86909c;
  text-align: right;
}
</style>