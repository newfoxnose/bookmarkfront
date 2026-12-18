<template>
  <div v-if="visible" class="virtual-keyboard-overlay" @click="handleOverlayClick">
    <div class="virtual-keyboard" :class="{ 'keyboard-dark': dark }" @click.stop>
      <div class="keyboard-header">
        <span class="keyboard-title">{{ title }}</span>
        <button class="close-btn" @click="closeKeyboard">×</button>
      </div>
      
      <div class="keyboard-display">
        <input
          ref="displayInput"
          v-model="inputValue"
          type="password"
          class="display-input"
          :class="{ 'input-error': errorMessage }"
          readonly
          placeholder="请输入口令"
        />
        <button class="clear-btn" @click="clearInput" v-if="inputValue && !loading">清空</button>
      </div>

      <!-- 错误提示：直接在键盘内展示，确保用户可见 -->
      <div v-if="errorMessage" class="keyboard-error">
        <span class="error-icon">!</span>
        <span class="error-text">{{ errorMessage }}</span>
      </div>

      <div class="keyboard-grid" :class="{ 'grid-disabled': loading }">
        <button
          v-for="number in numbers"
          :key="number"
          class="keyboard-key number-key"
          :disabled="loading"
          @click="addNumber(number)"
        >
          {{ number }}
        </button>
        <button class="keyboard-key action-key" :disabled="loading" @click="deleteLast">删除</button>
        <button class="keyboard-key action-key" :disabled="loading" @click="clearInput">清空</button>
        <button
          class="keyboard-key action-key confirm-key"
          :class="{ 'confirm-loading': loading }"
          :disabled="loading"
          @click="confirmInput"
        >
          <span v-if="loading" class="confirm-spinner"></span>
          <span v-else>确认</span>
        </button>
        <!-- 退出登录：仅 showLogout 时显示，grid 第3列（"清空"下方），第2列（"删除"下方）留空 -->
        <button
          v-if="showLogout"
          class="keyboard-key action-key logout-key"
          :disabled="loading"
          @click="handleLogout"
        >
          退出登录
        </button>
      </div>
    </div>
  </div>
</template>

<script>
import { defineComponent, ref, watch, nextTick } from 'vue'

export default defineComponent({
  name: 'VirtualKeyboard',
  props: {
    visible: {
      type: Boolean,
      default: false
    },
    modelValue: {
      type: String,
      default: ''
    },
    // 自定义标题，用于不同场景（如页面解锁）
    title: {
      type: String,
      default: '输入私有内容口令'
    },
    // 是否使用黑暗配色
    dark: {
      type: Boolean,
      default: false
    },
    // 确认中加载状态：按钮显示 spinner，禁用所有按键防止重复提交
    loading: {
      type: Boolean,
      default: false
    },
    // 错误提示文本：非空时在键盘内显示，便于用户区分密码错误/网络异常
    errorMessage: {
      type: String,
      default: ''
    },
    // 是否显示「退出登录」按钮（仅解锁等需要登出的场景开启）
    showLogout: {
      type: Boolean,
      default: false
    }
  },
  emits: ['update:modelValue', 'confirm', 'close', 'logout'],
  setup(props, { emit }) {
    const inputValue = ref(props.modelValue)
    const displayInput = ref(null)
    
    // 数字键盘布局
    const numbers = ['1', '2', '3', '4', '5', '6', '7', '8', '9', '0']
    
    // 监听外部值变化
    watch(() => props.modelValue, (newValue) => {
      inputValue.value = newValue
    })
    
    // 添加数字
    const addNumber = (number) => {
      inputValue.value += number
      emit('update:modelValue', inputValue.value)
    }
    
    // 删除最后一个字符
    const deleteLast = () => {
      if (inputValue.value.length > 0) {
        inputValue.value = inputValue.value.slice(0, -1)
        emit('update:modelValue', inputValue.value)
      }
    }
    
    // 清空输入
    const clearInput = () => {
      inputValue.value = ''
      emit('update:modelValue', inputValue.value)
    }
    
    // 确认输入：仅 emit，由父组件根据验证结果决定是否关闭键盘
    // 密码错误时父组件可保留键盘并显示错误，避免用户需重新唤起
    const confirmInput = () => {
      if (props.loading) return
      const val = inputValue.value
      emit('confirm', val)
    }
    
    // 关闭键盘
    const closeKeyboard = () => {
      emit('close')
    }

    // 退出登录：仅 emit，由父组件执行统一登出链路
    const handleLogout = () => {
      emit('logout')
    }
    
    // 点击遮罩层关闭键盘
    const handleOverlayClick = () => {
      closeKeyboard()
    }
    
    return {
      inputValue,
      displayInput,
      numbers,
      addNumber,
      deleteLast,
      clearInput,
      confirmInput,
      closeKeyboard,
      handleLogout,
      handleOverlayClick
    }
  }
})
</script>

<style scoped>
/* 遮罩层 */
.virtual-keyboard-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(0, 0, 0, 0.5);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 9999;
}

/* 键盘容器 */
.virtual-keyboard {
  background: var(--card-bg);
  border-radius: 12px;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.3);
  padding: 20px;
  min-width: 320px;
  max-width: 400px;
  width: 90%;
}

/* 键盘头部 */
.keyboard-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
  padding-bottom: 10px;
  border-bottom: 1px solid var(--border-color-light);
}

.keyboard-title {
  font-size: 18px;
  font-weight: 600;
  color: var(--text-primary);
}

.close-btn {
  background: none;
  border: none;
  font-size: 24px;
  color: var(--text-secondary);
  cursor: pointer;
  padding: 0;
  width: 30px;
  height: 30px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 50%;
  transition: background-color 0.2s;
}

.close-btn:hover {
  background-color: var(--hover-bg);
}

/* 显示区域 */
.keyboard-display {
  margin-bottom: 20px;
  position: relative;
}

.display-input {
  width: 100%;
  height: 50px;
  border: 2px solid var(--input-border);
  border-radius: 8px;
  padding: 0 15px;
  font-size: 18px;
  text-align: center;
  letter-spacing: 2px;
  background-color: var(--input-bg);
  outline: none;
  transition: border-color 0.2s;
}

.display-input:focus {
  border-color: #1890ff;
}

/* 输入框错误态：红色边框提示 */
.display-input.input-error {
  border-color: #ff4d4f;
  background-color: #fff1f0;
}

/* 错误提示行 */
.keyboard-error {
  display: flex;
  align-items: center;
  gap: 6px;
  margin: -8px 0 16px 0;
  padding: 6px 10px;
  font-size: 13px;
  color: #ff4d4f;
  background-color: #fff1f0;
  border-radius: 6px;
  line-height: 1.4;
}

.keyboard-error .error-icon {
  flex-shrink: 0;
  width: 18px;
  height: 18px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  border-radius: 50%;
  background-color: #ff4d4f;
  color: var(--text-primary);
  font-weight: 700;
  font-size: 12px;
}

.clear-btn {
  position: absolute;
  right: 10px;
  top: 50%;
  transform: translateY(-50%);
  background: none;
  border: none;
  color: #1890ff;
  cursor: pointer;
  font-size: 14px;
  padding: 5px 10px;
  border-radius: 4px;
  transition: background-color 0.2s;
}

.clear-btn:hover {
  background-color: #e6f7ff;
}

/* 键盘网格 */
.keyboard-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 12px;
}

/* 键盘按键 */
.keyboard-key {
  height: 50px;
  border: 1px solid var(--border-color);
  border-radius: 8px;
  background: var(--card-bg);
  font-size: 18px;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.2s;
  display: flex;
  align-items: center;
  justify-content: center;
  user-select: none;
}

.keyboard-key:hover {
  background-color: var(--hover-bg);
  border-color: #40a9ff;
}

.keyboard-key:active {
  transform: scale(0.95);
  background-color: #e6f7ff;
}

/* 数字键样式 */
.number-key {
  color: var(--text-primary);
}

/* 功能键样式 */
.action-key {
  color: var(--text-secondary);
  font-size: 16px;
}

/* 确认键特殊样式 */
.confirm-key {
  background-color: #1890ff;
  color: var(--text-primary);
  border-color: #1890ff;
}

.confirm-key:hover {
  background-color: #40a9ff;
  border-color: #40a9ff;
}

/* 确认键加载态：保持蓝色背景，居中显示 spinner */
.confirm-key.confirm-loading {
  cursor: not-allowed;
  opacity: 0.85;
}

.confirm-spinner {
  display: inline-block;
  width: 18px;
  height: 18px;
  border: 2px solid rgba(255, 255, 255, 0.4);
  border-top-color: var(--text-primary);
  border-radius: 50%;
  animation: spin 0.7s linear infinite;
}

@keyframes spin {
  to {
    transform: rotate(360deg);
  }
}

/* 加载中禁用所有按键 */
.grid-disabled button {
  cursor: not-allowed;
  opacity: 0.6;
}

.grid-disabled button:hover {
  background-color: inherit;
  border-color: inherit;
}

/* 黑暗配色 */
.virtual-keyboard.keyboard-dark {
  background: var(--card-bg);
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.6);
}

.keyboard-dark .keyboard-header {
  border-bottom-color: var(--border-color);
}

.keyboard-dark .keyboard-title {
  color: var(--text-primary);
}

.keyboard-dark .close-btn {
  color: var(--text-secondary);
}

.keyboard-dark .close-btn:hover {
  background-color: var(--text-primary);
}

.keyboard-dark .display-input {
  border-color: var(--border-color);
  background-color: var(--panel-bg);
  color: var(--text-primary);
}

.keyboard-dark .display-input::placeholder {
  color: var(--text-secondary);
}

.keyboard-dark .display-input:focus {
  border-color: #1890ff;
}

.keyboard-dark .display-input.input-error {
  border-color: #ff4d4f;
  background-color: #2a1215;
}

.keyboard-dark .keyboard-error {
  color: #ff7875;
  background-color: #2a1215;
}

.keyboard-dark .clear-btn {
  color: #1890ff;
}

.keyboard-dark .clear-btn:hover {
  background-color: rgba(24, 144, 255, 0.15);
}

.keyboard-dark .keyboard-key {
  border-color: var(--border-color);
  background: var(--panel-bg);
  color: var(--text-primary);
}

.keyboard-dark .keyboard-key:hover {
  background-color: var(--border-color);
  border-color: #1890ff;
}

.keyboard-dark .keyboard-key:active {
  background-color: rgba(24, 144, 255, 0.2);
}

.keyboard-dark .number-key {
  color: var(--text-primary);
}

.keyboard-dark .action-key {
  color: var(--text-secondary);
}

.keyboard-dark .confirm-key {
  background-color: #1890ff;
  color: var(--text-primary);
  border-color: #1890ff;
}

.keyboard-dark .confirm-key:hover {
  background-color: #40a9ff;
  border-color: #40a9ff;
}

/* 退出登录键：位于"清空"下方（grid 第3列），"删除"下方（第2列）自动留空；
   尺寸继承 .keyboard-key/.action-key，与"清空"完全一致，仅文字用红色区分危险操作 */
.logout-key {
  grid-column: 3;
  color: #ff4d4f;
}

.logout-key:hover {
  color: #ff7875;
}

/* 响应式设计 */
@media (max-width: 480px) {
  .virtual-keyboard {
    margin: 20px;
    min-width: auto;
    width: calc(100% - 40px);
  }
  
  .keyboard-key {
    height: 45px;
    font-size: 16px;
  }
  
  .display-input {
    height: 45px;
    font-size: 16px;
  }
}
</style>
