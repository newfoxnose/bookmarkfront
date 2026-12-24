<template>
  <RingLoading v-model:done="loadingdone" />
  <div class="blog-view-wrap">
    <h3 style="text-align: center;">
      <a-button style="display: none" type="primary" @click="showDrawer('新建笔记', 0, '', false)"><form-outlined />新建</a-button>
      <a-button type="primary" style="margin-left: 8px" @click="showDrawer('新建笔记（MarkDown）', 0, '', true)"><form-outlined />新建（MarkDown）</a-button>
    </h3>

    <a-tabs v-model:activeKey="activeKey" @tabClick="clicktab" class="blog-tabs">
      <a-tab-pane :key="0" tab="公开">
        <div>
          <a-image-preview-group>
            <div v-for="(item, index) in fileitems" class="blog-list-item" style="margin-bottom: 5px">
              <span class="ext">{{ index + 1 }}</span>
              <a
                class="item-title"
                style="margin-left: 20px"
                @click="showDrawer(item.title, item.id)"
                > {{ item.title }}</a
              >
              <eye-invisible-two-tone
                v-if="item.is_private == '1'"
                style="margin-left: 3px"
              />
              <like-two-tone
                v-if="item.is_recommend == '1'"
                style="margin-left: 3px"
              />

              <span class="item-time font-color-by-theme" style="margin-left: 20px">( {{ item.createtime }})</span>


              <a
                class="item-delete"
                style="margin-left: 20px"
                @click="showconfirmdelete(item.id,  '')"
                >删除</a
              >

            <!--
            <div style="margin-left: 50px"><a-image
              v-for="img in item.img_arr"
              :key="img.label"
              :width="200"
              :src="img"
            /></div>
            -->

          </div>
        </a-image-preview-group>
      </div>
      <div style="clear: both">
        <a-pagination
          v-model:current="currentpage"
          v-model:pageSize="pagesize"
          :total="total"
          @change="handlepagechange"
          show-less-items
        />
      </div>
    </a-tab-pane>
    <a-tab-pane :key="-1" tab="私有">
      <div v-if="show_private == true">
        <div>
          <a-image-preview-group>
            <div v-for="(item, index) in fileitems" class="blog-list-item" style="margin-bottom: 5px">
              <span class="ext">{{ index + 1 }}</span>

              <a
              class="item-title"
              style="margin-left: 20px"
              @click="
                  showDrawer(
                    item.title,
                    item.id,
                    privateCode
                  )
                "
              > {{ item.title }}</a
            >

              <eye-invisible-two-tone
                v-if="item.is_private == '1'"
                style="margin-left: 3px"
              />
              <like-two-tone
                v-if="item.is_recommend == '1'"
                style="margin-left: 3px"
              />
              <span class="item-time font-color-by-theme" style="margin-left: 20px">( {{ item.createtime }})</span>

              <a
                class="item-delete"
                style="margin-left: 20px"
                @click="
                  showconfirmdelete(
                    item.id, privateCode
                  )
                "
                >删除</a
              >
              <br /><a-image
                v-for="img in item.img_arr"
                :key="img.label"
                :width="200"
                :src="img"
                class="item-image"
              />
            </div>
          </a-image-preview-group>
        </div>
        <div style="clear: both">
          <a-pagination
            v-model:current="currentpage"
            v-model:pageSize="pagesize"
            :total="total"
            @change="handleprivatepagechange(privateCode)"
            show-less-items
          />
        </div>
      </div>
    </a-tab-pane>
  </a-tabs>
  </div>
  <a-modal
    v-model:visible="visible"
    :title="updatedDrawerTitle"
    width="100%"
    wrap-class-name="full-modal"
    :class="drawerclass"
    :footer="null"
    @close="onClose"
  >
    <div class="form-header">
      <a-form :model="formState">
        <a-row>
          <a-col :xs="24" :sm="24" :md="8" :lg="8">
            <p>
              <a-input
                v-model:value="formState.title"
                placeholder="请输入标题"
              /></p
          ></a-col>
          <a-col :xs="12" :sm="12" :md="4" :lg="4">
            <p style="padding-left: 20px">
              <a-select
                style="width: 100%"
                v-model:value="formState.folder_id"
                v-if="folder_list"
              >
                <a-select-option
                  v-for="item in folder_list"
                  :value="item.value"
                  :lv="item.lv"
                  :class="drawerclass"
                >
                  {{ item.name }}</a-select-option
                >
              </a-select>
            </p></a-col
          >
          <a-col :xs="12" :sm="12" :md="4" :lg="4">
            <p style="padding-left: 20px; white-space: nowrap">
              <a-checkbox v-model:checked="formState.is_recommend"
                >置顶</a-checkbox
              >
              <a-checkbox v-model:checked="formState.is_private">私密</a-checkbox>
            </p></a-col
          >
          <a-col :xs="24" :sm="24" :md="8" :lg="8" align="right" class="form-actions-col">
            <a-button
              type="primary"
              @click="save(privateCode)"
              :loading="iconLoading"
              >保存并关闭</a-button
            >
            <a-button
              type="primary"
              style="margin-left: 8px"
              @click="saveOnly(privateCode)"
              :loading="iconLoading"
              >保存（Ctrl+S）</a-button
            >
            &nbsp;
            <a-button style="margin-right: 8px" @click="onClose">取消</a-button></a-col
          >
        </a-row>
      </a-form>
    </div>
    <div class="editor-container">
      <!-- 根据is_markdown字段选择编辑器类型 -->
      <vue-ueditor-wrap
        v-if="!isMarkdownMode"
        v-model="valueHtml"
        :config="editorConfig"
        @ready="onEditorReady"
      ></vue-ueditor-wrap>
      
      <!-- Markdown编辑器 -->
      <md-editor
        v-else
        v-model="markdownContent"
        :toolbars="markdownToolbars"
        :preview="true"
        :code-theme="'github'"
        :language="'zh-CN'"
        style="height: 100%;"
      />
    </div>
  </a-modal>
  <a-modal
    v-model:visible="visible_inputpassword"
    title="请输入密码查看私密笔记"
    :class="drawerclass"
  >
    <a-form :model="formState_inputpassword">
      <a-form-item
        label="密码"
        name="password2"
        :rules="[{ required: true, message: '请输入密码' }]"
      >
        <a-input-password v-model:value="formState_inputpassword.password" />
      </a-form-item>
    </a-form>
    <template #footer>
      <a-button
        type="primary"
        @click="handleprivatepagechange(formState_inputpassword.password)"
        :loading="iconLoading"
        >提交</a-button
      >
      &nbsp;
      <a-button style="margin-right: 8px" @click="onClose">取消</a-button>
    </template>
  </a-modal>

  <!-- 虚拟数字键盘 -->
  <VirtualKeyboard
    v-model="privateCode"
    :visible="showKeyboard"
    :dark="$cookies.get('theme') === 'dark'"
    @confirm="confirmKeyboardInput"
    @close="closeKeyboard"
  />
</template>

<style lang="less">
.full-modal {
  .ant-modal {
    max-width: 100%;
    top: 0;
    padding-bottom: 0;
    margin: 0;
  }
  .ant-modal-content {
    display: flex;
    flex-direction: column;
    height: calc(100vh);
  }
  .ant-modal-body {
    flex: 1;
    position: relative;
    overflow: hidden;
  }
}

.form-header {
  position: sticky;
  top: 0;
  z-index: 10;
  background: var(--card-bg);

  border-bottom: 1px solid var(--border-color-light);
  margin-bottom: 16px;
}

.editor-container {
  height: calc(100vh - 120px);
  overflow-y: auto;
}

/* Markdown编辑器样式 */
.editor-container .md-editor {
  height: 100% !important;
  border: none !important;
}

.editor-container .md-editor .md-toolbar {
  border-bottom: 1px solid var(--border-color-light);
}

.editor-container .md-editor .md-content {
  height: calc(100% - 50px) !important;
}

/* 小屏设备：弹窗 body 改为 flex 列布局，编辑器自适应剩余高度，避免头部变高后底部被裁切 */
@media screen and (max-width: 768px) {
  .full-modal .ant-modal-body {
    display: flex;
    flex-direction: column;
  }
  .editor-container {
    flex: 1;
    min-height: 0;
    height: auto;
  }
  .form-header {
    margin-bottom: 8px;
  }
  .form-header .ant-col p {
    padding-left: 0 !important;
    margin-bottom: 8px;
  }
  .form-header .form-actions-col {
    text-align: left !important;
  }
  .form-header .form-actions-col .ant-btn {
    margin: 4px 8px 4px 0 !important;
  }
}
</style>
<style scoped>
.ext {
  text-align: center;
  display: inline-block;
  width: 40px;
  margin-right: 3px;
  color: coral;
  font-weight: bold;
  border-style: solid;
  border-width: thin;
  border-color: crimson;
  padding: 2px;
  margin: 3px;
  margin-right: 5px;
}

/* 小屏设备：列表行由单行内联改为 flex 换行，避免标题/时间/删除相互挤压溢出 */
@media screen and (max-width: 768px) {
  .blog-view-wrap {
    padding: 0 12px;
  }
  .blog-list-item {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 4px 8px;
    padding: 8px 2px;
    border-bottom: 1px solid var(--border-color-light);
  }
  .blog-list-item .ext {
    width: 26px;
    margin: 0;
    padding: 1px 2px;
    font-size: 12px;
  }
  .blog-list-item .item-title {
    flex: 1 1 62%;
    margin-left: 0 !important;
    min-width: 0;
    word-break: break-word;
    font-size: 15px;
    line-height: 1.4;
  }
  .blog-list-item .item-time,
  .blog-list-item .item-delete {
    margin-left: 0 !important;
  }
  .blog-list-item .item-time {
    margin-left: auto !important;
    font-size: 12px;
  }
  .blog-list-item .item-delete {
    font-size: 13px;
  }
  .blog-list-item .item-image {
    max-width: 100%;
    height: auto;
  }
}
</style>
<script>
import { message, Modal } from "ant-design-vue";
import md5 from 'js-md5';
import {
  CloseOutlined,
  InboxOutlined,
  EyeInvisibleTwoTone,
  LikeTwoTone,
  StarOutlined,
  FormOutlined,
  SearchOutlined
} from "@ant-design/icons-vue";
import { onMounted, onBeforeUnmount, getCurrentInstance, defineComponent, ref } from "vue";
import * as qiniu from "qiniu-js";
import { Base64 } from "js-base64";
import { useRouter } from "vue-router";
// 导入md-editor-v3
import { MdEditor } from 'md-editor-v3';
import 'md-editor-v3/lib/style.css';
// 导入虚拟键盘组件
import VirtualKeyboard from '@/components/VirtualKeyboard.vue';
import RingLoading from '@/components/RingLoading.vue';

export default {
  components: {
    CloseOutlined,
    InboxOutlined,
    EyeInvisibleTwoTone,
    LikeTwoTone,
    StarOutlined,
    FormOutlined,
    SearchOutlined,
    MdEditor,
    VirtualKeyboard,
    RingLoading
  },
  setup() {
    $cookies.set("selectedkey", "5", "720h");
    $cookies.set("openkey", "");
    const formState = ref([]);
    formState.value.title = "";
    formState.value.is_private = false;
    formState.value.is_recommend = false;
    const folder_list = ref([]);
    const router = useRouter();
    const iconLoading = ref(false);

    // 内容 HTML
    const valueHtml = ref("<p>写点什么呢？</p>");
    
    // Markdown内容
    const markdownContent = ref("# 写点什么呢？");
    
    // 是否为Markdown模式
    const isMarkdownMode = ref(false);

    const loadingdone = ref(false);
    const currentpage = ref(1);
    const pagesize = ref(10);
    const total = ref(1);
    const uid = ref('');

    const { proxy } = getCurrentInstance();

    const file_key = ref("");
    const fileitems = ref([]);

    const updatedDrawerTitle = ref(String);
    const visible = ref(false);
    const blog_id = ref(0);
    const drawerclass = ref("");

    const visible_inputpassword = ref(false);
    const formState_inputpassword = ref([]);
    const private_blog = ref([]);

    const activeKey = ref(0);
    const show_private = ref(false);
    const searchstring = ref("");
    const isSaving = ref(false);
    const saveRetryCount = ref(0);
    const MAX_RETRIES = 3;

    // 虚拟键盘相关状态
    const showKeyboard = ref(false);
    const privateCode = ref('');

    // Markdown编辑器工具栏配置
    const markdownToolbars = [
      'bold', 'underline', 'italic', 'strikethrough', 'title', 'sub', 'sup', 'quote', 'unordered-list', 'ordered-list', 'task-list', '-',
      'code', 'code-block', 'link', 'image', 'table', 'mermaid', 'katex', '-',
      'preview', 'fullscreen', 'content'
    ];

    const clicktab = (key) => {
      currentpage.value=1;
      if (key == -1) {
        // 显示虚拟键盘输入私有内容口令
        showKeyboard.value = true;
        privateCode.value = '';
      } else {
        show_private.value = false;
        visible_inputpassword.value = false;
        formState_inputpassword.value.password = "";
        showKeyboard.value = false;
        privateCode.value = '';
        handlepagechange(1);
      }
    };

    // 虚拟键盘相关方法
    const openKeyboard = () => {
      showKeyboard.value = true;
    };
    
    // 关闭虚拟键盘
    const closeKeyboard = () => {
      showKeyboard.value = false;
    };
    
    // 确认虚拟键盘输入
    const confirmKeyboardInput = (value) => {
      privateCode.value = value;
      // 使用虚拟键盘输入的口令调用私有内容加载
      handleprivatepagechange(value);
      closeKeyboard();
    };

    const showDrawer = (drawerTitle, id, password, isMarkdown) => {
      drawerclass.value = "drawer-" + $cookies.get("theme") + "-theme";
      updatedDrawerTitle.value = drawerTitle;
      
      // 如果是新建操作，清除本地存储的blog_id
      if (id === 0) {
        localStorage.removeItem('current_blog_id');
        visible.value = true;
        formState.value.title = "无标题";
        formState.value.folder_id = -1;
        formState.value.is_private = false;
        formState.value.is_recommend = false;
        
        // 根据isMarkdown参数决定使用哪种编辑器
        if (isMarkdown) {
          isMarkdownMode.value = true;
          markdownContent.value = "# 写点什么呢？\n\n开始你的 Markdown 笔记...";
        } else {
          isMarkdownMode.value = false;
          valueHtml.value = "<p>写点什么呢？</p>";
        }
        return;
      }
      
      if (id != 0) {
        blog_id.value = id;
        let params = new URLSearchParams();
        params.append("token", $cookies.get("token"));
        params.append("timestamp", new Date().getTime());
        params.append("blog_id", blog_id.value);
        params.append("password", password ? md5(password) : '');
        proxy.$http.post("/ajax/get_blog_ajax/", params).then((res) => {
          console.log(res.data);
          if (res.data.code == "201") {
            message.error("密码错误");
          } else {
            visible.value = true;
            visible_inputpassword.value = false;
            
            // 根据is_markdown字段决定使用哪种编辑器
            if (res.data.data.blog.is_markdown == 1) {
              isMarkdownMode.value = true;
              markdownContent.value = res.data.data.blog.content;
            } else {
              isMarkdownMode.value = false;
              valueHtml.value = res.data.data.blog.content;
            }

            loadingdone.value = true;
            formState.value.title = res.data.data.blog.title;
            formState.value.folder_id = res.data.data.blog.folder_id;
            if (res.data.data.blog.is_private == 1) {
              formState.value.is_private = true;
            } else {
              formState.value.is_private = false;
            }
            if (res.data.data.blog.is_recommend == 1) {
              formState.value.is_recommend = true;
            } else {
              formState.value.is_recommend = false;
            }
          }
        });
      }
    };

    const showconfirmdelete = (editId,  password) => {
      Modal.confirm({
        title: "确认删除该项目吗？",
        content: "点击OK删除且无法找回, 点击cancel取消",
        onOk() {
          deletepost(editId, password);
        },
        // eslint-disable-next-line @typescript-eslint/no-empty-function
        onCancel() {},
      });
    };
    const onClose = () => {
      iconLoading.value = false;
      visible.value = false;
      visible_inputpassword.value = false;
      blog_id.value = 0;
      // 注意：不要在此处重置 isMarkdownMode，否则关闭弹窗后 ueditor 会在隐藏状态下重新挂载初始化，
      // 初始化中途若切换为 Markdown 笔记会触发 UEditor destroy 异常，残留僵尸实例导致后续编辑器无法显示。
      // 每次打开弹窗时 showDrawer 都会显式设置编辑器模式，无需在此重置。
      // 重置虚拟键盘状态
      showKeyboard.value = false;
    };

    onMounted(() => {
      let params = new URLSearchParams(); //post内容必须这样传递，不然后台获取不到
      params.append("token", $cookies.get("token"));
      params.append("timestamp", new Date().getTime());
      proxy.$http.post("/ajax/get_folder_ajax/", params).then((res) => {
        if (res.data.code == "401") {
          //不在登陆状态
          window.location.href = "/";
        }
        folder_list.value = res.data.data.data;
        formState.value.folder_id = res.data.data.data[0].value;
      });
      handlepagechange(1);
      window.addEventListener("keydown", handleEvent); //监听按键事件
    });
    const handleEvent = (event) => {
        // 仅在编辑弹窗打开时响应 Ctrl+S，避免在列表页或其他页面误触发保存、产生垃圾笔记
        if (!visible.value) {
          return;
        }
        if (event.ctrlKey && (event.key === 's' || event.keyCode === 83)) {
          event.preventDefault();
          event.returnValue = false;
          saveOnly();
        }
    };
    onBeforeUnmount(() => {
      window.removeEventListener("keydown", handleEvent);
    });
    const handlepagechange = (page) => {
      if (page != 1) {
        page = currentpage.value;
      }
      let params = new URLSearchParams(); //post内容必须这样传递，不然后台获取不到
      params.append("token", $cookies.get("token"));
      params.append("timestamp", new Date().getTime());
      params.append("pagesize", pagesize.value);
      proxy.$http.post("/ajax/list_blog_ajax/" + page, params).then((res) => {
        //console.log(res.data);
        fileitems.value = res.data.data.blog;
        pagesize.value = Number(res.data.data.pagesize);
        total.value = res.data.data.total;
        uid.value = res.data.data.uid;
        loadingdone.value = true;
      });
    };

    const handleprivatepagechange = (password) => {
      let params = new URLSearchParams(); //post内容必须这样传递，不然后台获取不到
      params.append("token", $cookies.get("token"));
      params.append("timestamp", new Date().getTime());
      params.append("password", md5(password));
      params.append("pagesize", pagesize.value);
      proxy.$http
        .post("/ajax/list_private_blog_ajax/" + currentpage.value, params)
        .then((res) => {
          console.log(res.data);
          if (res.data.code == 200) {
            fileitems.value = res.data.data.blog;
            total.value = res.data.data.total;
            loadingdone.value = true;
            visible_inputpassword.value = false;
            show_private.value = true;
          } else {
            message.error("密码错误");
          }
        });
    };
    const deletepost = (id, password) => {
      let params = new URLSearchParams(); //post内容必须这样传递，不然后台获取不到
      params.append("token", $cookies.get("token"));
      params.append("timestamp", new Date().getTime());
      params.append("id_b64", proxy.$func.urlsafe_b64encode(Base64.encode(id)));
      params.append("password", md5(password));
      params.append("page", currentpage.value);
      params.append("pagesize", pagesize.value);
      //params.append("is_private", 0);   //博客都为公开
      proxy.$http.post("/ajax/delete_blog_ajax/", params).then((res) => {
        fileitems.value = res.data.data.blog;
        pagesize.value = res.data.data.pagesize;
        total.value = res.data.data.total;
        loadingdone.value = true;
      });
    };
    const save = (password) => {
      // 防重复提交检查
      if (isSaving.value) {
        message.info("正在保存中，请稍候...");
        return;
      }

      // blog_id 验证
      if (!blog_id.value && !updatedDrawerTitle.value.includes("新建笔记")) {
        message.error("保存失败：博客ID丢失");
        return;
      }

      isSaving.value = true;
      iconLoading.value = true;

      if (!formState.value.title) {
        message.info("标题不能为空");
        isSaving.value = false;
        iconLoading.value = false;
        return;
      }

      let params = new URLSearchParams();
      params.append("token", $cookies.get("token"));
      params.append("timestamp", new Date().getTime());
      
      // 根据编辑器类型获取内容
      const content = isMarkdownMode.value ? markdownContent.value : valueHtml.value;
      params.append("content", content);
      params.append("title", formState.value.title);
      params.append("folder_id", formState.value.folder_id);
      params.append("password", password ? md5(password) : '');
      
      // 保存当前 blog_id 到本地存储
      if (blog_id.value !== 0) {
        localStorage.setItem('current_blog_id', blog_id.value);
        params.append("post_id", blog_id.value);
      }

      params.append("is_private", formState.value.is_private ? 1 : 0);
      params.append("is_recommend", formState.value.is_recommend ? 1 : 0);
      // 添加is_markdown字段
      params.append("is_markdown", isMarkdownMode.value ? 1 : 0);

      const trySave = () => {
        proxy.$http
          .post("/ajax/save_blog_ajax/", params)
          .then((res) => {
            if (res.data.code === 200) {
              // 如果是新建操作，更新 blog_id
              if (blog_id.value === 0 && res.data.data.blog_id) {
                blog_id.value = res.data.data.blog_id;
                localStorage.setItem('current_blog_id', res.data.data.blog_id);
              }
              message.info(res.data.msg);
              if (show_private.value == false) {
                handlepagechange();
              } else {
                handleprivatepagechange(password);
              }
              onClose();
            } else {
              message.error(res.data.msg || "保存失败");
            }
            isSaving.value = false;
            iconLoading.value = false;
            saveRetryCount.value = 0;
          })
          .catch((error) => {
            console.error("保存失败:", error);
            if (saveRetryCount.value < MAX_RETRIES) {
              saveRetryCount.value++;
              message.info(`保存失败，正在重试(${saveRetryCount.value}/${MAX_RETRIES})...`);
              setTimeout(trySave, 1000);
            } else {
              message.error("保存失败，请稍后重试");
              isSaving.value = false;
              iconLoading.value = false;
              saveRetryCount.value = 0;
            }
          });
      };

      trySave();
    };
    const saveOnly = (password) => {
      // 防重复提交检查
      if (isSaving.value) {
        message.info("正在保存中，请稍候...");
        return;
      }

      // blog_id 验证
      if (!blog_id.value && !updatedDrawerTitle.value.includes("新建笔记")) {
        message.error("保存失败：博客ID丢失");
        return;
      }

      isSaving.value = true;
      iconLoading.value = true;

      if (!formState.value.title) {
        message.info("标题不能为空");
        isSaving.value = false;
        iconLoading.value = false;
        return;
      }

      let params = new URLSearchParams();
      params.append("token", $cookies.get("token"));
      params.append("timestamp", new Date().getTime());
      
      // 根据编辑器类型获取内容
      const content = isMarkdownMode.value ? markdownContent.value : valueHtml.value;
      params.append("content", content);
      params.append("title", formState.value.title);
      params.append("folder_id", formState.value.folder_id);
      params.append("password", password ? md5(password) : '');
      
      // 保存当前 blog_id 到本地存储
      if (blog_id.value !== 0) {
        localStorage.setItem('current_blog_id', blog_id.value);
        params.append("post_id", blog_id.value);
      }

      params.append("is_private", formState.value.is_private ? 1 : 0);
      params.append("is_recommend", formState.value.is_recommend ? 1 : 0);
      // 添加is_markdown字段
      params.append("is_markdown", isMarkdownMode.value ? 1 : 0);

      const trySave = () => {
        proxy.$http
          .post("/ajax/save_blog_ajax/", params)
          .then((res) => {
            if (res.data.code === 200) {
              // 如果是新建操作，更新 blog_id
              if (blog_id.value === 0 && res.data.data.blog_id) {
                blog_id.value = res.data.data.blog_id;
                localStorage.setItem('current_blog_id', res.data.data.blog_id);
              }
              message.info(res.data.msg);
              if (show_private.value == false) {
                handlepagechange();
              } else {
                handleprivatepagechange(password);
              }
            } else {
              message.error(res.data.msg || "保存失败");
            }
            isSaving.value = false;
            iconLoading.value = false;
            saveRetryCount.value = 0;
          })
          .catch((error) => {
            console.error("保存失败:", error);
            if (saveRetryCount.value < MAX_RETRIES) {
              saveRetryCount.value++;
              message.info(`保存失败，正在重试(${saveRetryCount.value}/${MAX_RETRIES})...`);
              setTimeout(trySave, 1000);
            } else {
              message.error("保存失败，请稍后重试");
              isSaving.value = false;
              iconLoading.value = false;
              saveRetryCount.value = 0;
            }
          });
      };

      trySave();
    };
    const search = () => {
      iconLoading.value = true;
      if (
        searchstring.value == ""
      ) {
        message.info("搜索内容不能为空");
        iconLoading.value = false;
      } else {
        let params = new URLSearchParams(); //post内容必须这样传递，不然后台获取不到
        params.append("token", $cookies.get("token"));
        params.append("timestamp", new Date().getTime());
        params.append("searchstring", searchstring.value);
        params.append("pagesize", pagesize.value);
        proxy.$http
          .post("/ajax/search_blog_ajax/", params)
          .then((res) => {
            //console.log(res.data.msg);
            message.info(res.data.msg);
            iconLoading.value = false;
            fileitems.value = res.data.data.blog;
        pagesize.value = res.data.data.pagesize;
        total.value = res.data.data.total;
        loadingdone.value = true;
          })
          .catch((error) => {
            message.info("无法正常保存");
            iconLoading.value = false;
            console.log(error);
          });
      }
    };
    return {
      formState,
      folder_list,
      valueHtml,
      markdownContent,
      isMarkdownMode,
      markdownToolbars,
      save,
      iconLoading,
      file_key,
      fileitems,
      deletepost,
      fileList: ref([]),
      loadingdone,
      handlepagechange,
      currentpage,
      pagesize,
      total,
      visible,
      showDrawer,
      onClose,
      updatedDrawerTitle,
      blog_id,
      showconfirmdelete,
      drawerclass,
      visible_inputpassword,
      formState_inputpassword,
      private_blog,
      activeKey,
      clicktab,
      show_private,
      handleprivatepagechange,
      search,
      searchstring,
      uid,
      saveOnly,
      isSaving,
      saveRetryCount,
      MAX_RETRIES,
      // 虚拟键盘相关
      showKeyboard,
      privateCode,
      openKeyboard,
      closeKeyboard,
      confirmKeyboardInput
    };
  },
  watch: {
    searchstring(newQuestion) {
      if (newQuestion==''){
        this.handlepagechange();
      }
    },
  },
  created() {
    // 更多 UEditor 配置，参考 http://fex.baidu.com/ueditor/#start-config
    this.editorConfig = {
      ///*
      toolbars: [
        [
            'fullscreen', 'undo', 'redo', '|',
            'bold', 'italic', 'underline', 'strikethrough', 'superscript', 'subscript', '|', 'forecolor', 'backcolor', '|', 'removeformat', '|',
            'insertorderedlist', 'insertunorderedlist', 'selectall', 'cleardoc', '|',
            'rowspacingtop', 'rowspacingbottom', 'lineheight', '|',
            'paragraph', 'fontfamily', 'fontsize', '|',
            'directionalityltr', 'directionalityrtl', '|',
            'justifyleft', 'justifycenter', 'justifyright', 'justifyjustify', '|',
            'link', 'unlink', 'anchor', '|',
            'imagenone', 'imageleft', 'imageright', 'imagecenter', '|',
            'simpleupload', 'insertimage', 'emotion','insertvideo',  'attachment',  '|',
            'insertframe', 'insertcode',  'pagebreak', 'template', 'background', '|',
            'horizontal', 'date', 'time', 'spechars', 'snapscreen', '|',
            'inserttable', 'deletetable', 'insertparagraphbeforetable', 'insertrow', 'deleterow', 'insertcol', 'deletecol', 'mergecells', 'mergeright', 'mergedown', 'splittocells', 'splittorows', 'splittocols', '|',
            'print', 'preview', 'searchreplace'
        ]
    ],
      //*/
      UEDITOR_HOME_URL: "/UEditor/", // 访问 UEditor 静态资源的根路径，可参考常见问题1
      lang: "zh-cn",
      // 编辑区域 iframe 自定义样式（支持暗黑模式）
      iframeCssUrl: "/UEditor/themes/iframe.css",
      // 初始容器高度
      initialFrameHeight: 300,
      serverUrl:
        this.$remoteDomain +
        "/ueditor/controller.php?token=" +
        $cookies.get("token") +
        "&timestamp=" +
        new Date().getTime(), // 服务端接口
    };
  },
  data() {
    return {
      go_url: this.$remoteDomain  +  "/post/",
      ueInstance: null,
      themeObserver: null,
      ueKeydownDoc: null,
      ueKeydownHandler: null,
    };
  },
  methods: {
    onEditorReady(editorInstance) {
      this.ueInstance = editorInstance;
      this.bindEditorShortcut(editorInstance);
      this.applyThemeToEditor();
      // 重新挂载前先断开旧的观察者，避免累积泄漏
      if (this.themeObserver) {
        this.themeObserver.disconnect();
      }
      // 监听全局主题切换，同步到编辑器 iframe
      this.themeObserver = new MutationObserver(() => {
        this.applyThemeToEditor();
      });
      this.themeObserver.observe(document.documentElement, {
        attributes: true,
        attributeFilter: ["data-theme"],
      });
    },
    applyThemeToEditor() {
      if (!this.ueInstance) return;
      const theme = document.documentElement.getAttribute("data-theme") || "light";
      const doc = this.ueInstance.document;
      if (doc && doc.body) {
        doc.body.setAttribute("data-theme", theme);
      }
    },
    /**
     * UEditor 的编辑区域在 iframe 内，按键事件不会冒泡到父页面，
     * 因此针对 iframe 文档单独绑定 Ctrl+S，否则富文本模式下无法保存。
     */
    bindEditorShortcut(editor) {
      this.unbindEditorShortcut();
      const doc = editor && editor.document;
      if (!doc) return;
      this.ueKeydownDoc = doc;
      this.ueKeydownHandler = (event) => {
        if (event.ctrlKey && (event.key === 's' || event.keyCode === 83)) {
          event.preventDefault();
          event.returnValue = false;
          this.saveOnly();
        }
      };
      doc.addEventListener('keydown', this.ueKeydownHandler, true);
    },
    unbindEditorShortcut() {
      if (this.ueKeydownDoc && this.ueKeydownHandler) {
        this.ueKeydownDoc.removeEventListener('keydown', this.ueKeydownHandler, true);
      }
      this.ueKeydownDoc = null;
      this.ueKeydownHandler = null;
    },
  },
  beforeUnmount() {
    this.unbindEditorShortcut();
    if (this.themeObserver) {
      this.themeObserver.disconnect();
      this.themeObserver = null;
    }
  }
};
</script>
