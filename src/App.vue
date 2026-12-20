<script>
import IndexView from "./views/IndexView.vue";

import bookmarkitem from "./components/bookmarkitem.vue";
import subfolder from "./components/subfolder.vue";
import RingLoading from "./components/RingLoading.vue";
import CryptoJS from 'crypto-js';

import dayjs from "dayjs";
import "dayjs/locale/zh-cn";
dayjs.locale("zh-cn");
import { RouterLink, RouterView, useRoute, useRouter } from "vue-router";
import { message, Modal } from "ant-design-vue";
import { defineComponent, ref, watch, nextTick } from "vue";
import { onMounted, onUnmounted, reactive, getCurrentInstance, toRefs } from "vue";
import {
  SearchOutlined,
  CloseOutlined,
  StarOutlined,
  SyncOutlined,
  FormOutlined,
  DatabaseOutlined,
  CommentOutlined,
  ProfileOutlined,
  WifiOutlined,
  MoreOutlined,
  UserAddOutlined,
  LoginOutlined,
  CalendarOutlined,
  PlusOutlined,
  GlobalOutlined,
  ApiOutlined,
  KeyOutlined,
  FireOutlined,
  ReadOutlined,
  GroupOutlined,
  RightOutlined,
  DownOutlined,
  AppstoreOutlined,
  ScanOutlined,
  TranslationOutlined,
  MessageOutlined,
  LoadingOutlined,
  MenuUnfoldOutlined,
  MenuFoldOutlined,
} from "@ant-design/icons-vue";
import md5 from "js-md5";
import VirtualKeyboard from "./components/VirtualKeyboard.vue";
import PageLockOverlay from "./components/PageLockOverlay.vue";
import PageHeader from "./components/PageHeader.vue";
import create from "@ant-design/icons-vue/lib/components/IconFont";
// 在 App.vue 或父组件中提供刷新方法
import { provide } from "vue";
import Sortable from "sortablejs";

// 导航项本地存储 key
const NAV_ORDER_STORAGE_KEY = "nav_order_config";

// 默认主导航项（可直接显示的菜单）
const DEFAULT_NAV_MAIN = [
  { key: "1", icon: "StarOutlined", label: "书签", path: "/home" },
 // { key: "4", icon: "CommentOutlined", label: "CHATGPT", path: "/chat" },
  { key: "22", icon: "AppstoreOutlined", label: "插件广场", path: "/plugins" },
];

// 插件广场中的功能列表
const PLUGIN_ITEMS = [
  { key: "2", icon: "FormOutlined", label: "随手记", path: "/note" },
  { key: "3", icon: "DatabaseOutlined", label: "文件中转", path: "/file" },
  { key: "5", icon: "ProfileOutlined", label: "笔记", path: "/blog" },
  { key: "18", icon: "KeyOutlined", label: "密码管理", path: "/pwdmemo" },
  { key: "15", icon: "GlobalOutlined", label: "监控网站状态", path: "/monitoring" },
  { key: "17", icon: "ApiOutlined", label: "数据抓取", path: "/fetch" },
  { key: "20", icon: "ReadOutlined", label: "TXT电子书", path: "/txtreader" },
  { key: "19", icon: "FireOutlined", label: "热榜", path: "/hot" },
  { key: "21", icon: "GroupOutlined", label: "单词卡", path: "/flashcard" },
  { key: "6", icon: "WifiOutlined", label: "RSS阅读器", path: "/rss" },
  { key: "16", icon: "CalendarOutlined", label: "日历", path: "/calendar" },
  { key: "23", icon: "ScanOutlined", label: "OCR识别", path: "/ocr" },
];

// 默认「更多」的 key 集合，用于去重
const DEFAULT_MORE_KEYS = new Set(["8", "9", "10", "11", "12", "13", "14"]);

// 默认「更多」折叠菜单项
const DEFAULT_NAV_MORE = [
  { key: "8", icon: null, label: "管理目录", path: "/manage", showIf: null },
  { key: "9", icon: null, label: "个人设置", path: "/profile", showIf: "useremail" },
  { key: "10", icon: null, label: "清理七牛云无用图片", path: "/clear", showIf: "never" },
  { key: "11", icon: null, label: "导入书签", path: "/upload", showIf: null },
  { key: "12", icon: null, label: "导出书签至本地", path: "/export", showIf: null },
  { key: "13", icon: null, label: "发送书签至邮箱", path: "/email", showIf: "useremail" },
  { key: "14", icon: null, label: "退出", path: "/logout", showIf: null },
];

// 图标名称到组件的映射
const ICON_MAP = {
  StarOutlined,
  FormOutlined,
  DatabaseOutlined,
  CommentOutlined,
  ProfileOutlined,
  WifiOutlined,
  GlobalOutlined,
  ApiOutlined,
  KeyOutlined,
  CalendarOutlined,
  FireOutlined,
  ReadOutlined,
  GroupOutlined,
  AppstoreOutlined,
  ScanOutlined,
  TranslationOutlined,
  MessageOutlined,
};

export default defineComponent({
  components: {
    IndexView,
    StarOutlined,
    FormOutlined,
    DatabaseOutlined,
    CommentOutlined,
    ProfileOutlined,
    WifiOutlined,
    MoreOutlined,
    UserAddOutlined,
    LoginOutlined,
    CalendarOutlined,
    PlusOutlined,
    CloseOutlined,
    SearchOutlined, SyncOutlined, GlobalOutlined, ApiOutlined, KeyOutlined, FireOutlined, ReadOutlined, GroupOutlined, ScanOutlined,
    TranslationOutlined, MessageOutlined, LoadingOutlined,
    MenuUnfoldOutlined,
    MenuFoldOutlined,
    RightOutlined,
    DownOutlined,
    AppstoreOutlined,
    VirtualKeyboard,
    PageLockOverlay,
    PageHeader,
    RingLoading,
  },
  setup() {
    const route = useRoute();
    const router = useRouter();
    const refreshKey = ref(0); // 刷新令牌：递增后强制当前页面重新加载（绕过 keep-alive 缓存）
    const items = ref([]);    // 书签列表
    const loadingdone = ref(false);   //书签列表加载完成
    const logourl = ref("../images/logo-white.png");
    const contenttheme = ref("content-dark-theme");
    const footertheme = ref("footer-dark-theme");
    const collapsetheme = ref("collapse-dark-theme");
    const state = reactive({
      theme: $cookies.get("theme"),
      selectedKeys: [$cookies.get("selectedkey")],
      openKeys: [$cookies.get("openkey")],
      collapsed: Boolean($cookies.get("collapsed") == 1),
    });
    const { proxy } = getCurrentInstance();
    const todo_items = ref([]);
    const newtodosummary = ref("");
    const useremail = ref("");
    const activeKey = ref(["xx"]);
    const badge_type = ref("#666");
    const breakpoint_active = ref(false);
    const showTodoInSidebar = ref(localStorage.getItem('show_todo_in_sidebar') !== 'false');

    // 可拖拽导航：主导航列表与「更多」列表，支持互相拖动
    const navMain = ref([]);
    const navMore = ref([]);
    const navMainListRef = ref(null);
    const navMoreListRef = ref(null);

    /** 合并本地配置与默认配置：以本地顺序为准，缺失项用默认补齐 */
    const mergeNavWithDefault = (saved, defaults) => {
      const defaultMap = new Map(defaults.map((d) => [d.key, d]));
      const result = [];
      const seen = new Set();
      for (const s of saved) {
        const key = typeof s === "object" ? s.key : s;
        const def = defaultMap.get(key);
        if (def) {
          result.push({ ...def });
          seen.add(key);
        } else {
          result.push(typeof s === "object" ? s : { key, icon: null, label: String(key), path: "/" });
        }
      }
      for (const d of defaults) {
        if (!seen.has(d.key)) result.push({ ...d });
      }
      return result;
    };

    /** 从本地存储加载导航顺序，若无则使用默认配置（同步执行，确保首屏即有数据） */
    const loadNavOrder = () => {
      try {
        const saved = localStorage.getItem(NAV_ORDER_STORAGE_KEY);
        if (saved) {
          const parsed = JSON.parse(saved);
          if (Array.isArray(parsed.main) && Array.isArray(parsed.more)) {
            let main = mergeNavWithDefault(parsed.main, DEFAULT_NAV_MAIN);
            let more = mergeNavWithDefault(parsed.more, DEFAULT_NAV_MORE);
            const moreKeys = new Set(more.map((it) => it.key));
            navMain.value = main.filter((it) => !moreKeys.has(it.key));
            const mainKeys = new Set(navMain.value.map((it) => it.key));
            navMore.value = more.filter((it) => !mainKeys.has(it.key));
            return;
          }
        }
      } catch (e) {
        console.warn("加载导航配置失败，使用默认顺序", e);
      }
      navMain.value = [...DEFAULT_NAV_MAIN];
      navMore.value = [...DEFAULT_NAV_MORE];
    };

    // 首屏即加载导航配置，避免菜单空白
    loadNavOrder();

    /** 保存导航顺序到本地存储 */
    const saveNavOrder = () => {
      try {
        const config = {
          main: navMain.value.map((it) => ({ key: it.key, icon: it.icon, label: it.label, path: it.path })),
          more: navMore.value.map((it) => ({ key: it.key, icon: it.icon, label: it.label, path: it.path, showIf: it.showIf })),
        };
        localStorage.setItem(NAV_ORDER_STORAGE_KEY, JSON.stringify(config));
      } catch (e) {
        console.warn("保存导航配置失败", e);
      }
    };

    /** 导航顺序变化时保存 */
    watch([navMain, navMore], () => saveNavOrder(), { deep: true });

    let sortableMainInst = null;
    let sortableMoreInst = null;

    /** 从 DOM 同步顺序回 navMain/navMore */
    const syncNavFromDom = () => {
      const rootUl = navMainListRef.value;
      if (!rootUl) return;
      const pathToItem = new Map();
      for (const it of [...navMain.value, ...navMore.value]) pathToItem.set(it.path, it);
      const mainItems = [];
      const moreItems = [];
      // 支持 data-nav-path（当前 span 点击）或 a[href]（兼容 RouterLink）
      const getItemFromLi = (li) => {
        const content = li.querySelector("[data-nav-path]") || li.querySelector("a[href]");
        if (!content) return null;
        const path =
          (content.getAttribute("data-nav-path") || content.getAttribute("href") || "")
            .replace(/^#/, "")
            .split("?")[0];
        return pathToItem.get(path) || [...pathToItem.values()].find((x) => path === x.path || path.endsWith("/" + x.path));
      };
      for (const li of Array.from(rootUl.children).filter((n) => n.tagName === "LI")) {
        const subUl = li.querySelector("ul.ant-menu-sub");
        if (subUl) {
          for (const subLi of Array.from(subUl.children).filter((n) => n.tagName === "LI")) {
            const it = getItemFromLi(subLi);
            if (it) moreItems.push(it);
          }
        } else {
          const it = getItemFromLi(li);
          if (it) mainItems.push(it);
        }
      }
      // 去重：每个 key 只能在一个列表中，默认「更多」项优先保留在 more
      const moreKeys = new Set(moreItems.map((it) => it.key));
      navMain.value = mainItems.filter((it) => !moreKeys.has(it.key));
      const mainKeys = new Set(navMain.value.map((it) => it.key));
      navMore.value = moreItems.filter((it) => !mainKeys.has(it.key));
    };

    /** 初始化 Sortable */
    const initSortable = () => {
      if (sortableMainInst) {
        sortableMainInst.destroy();
        sortableMainInst = null;
      }
      if (sortableMoreInst) {
        sortableMoreInst.destroy();
        sortableMoreInst = null;
      }
      const rootUl = navMainListRef.value;
      if (!rootUl) return;
      sortableMainInst = Sortable.create(rootUl, {
        group: "nav",
        draggable: "li.ant-menu-item",
        handle: ".nav-drag-handle",
        animation: 150,
        ghostClass: "nav-ghost",
        chosenClass: "nav-chosen",
        delay: 150,
        delayOnTouchOnly: true,
        onEnd: () => {
          syncNavFromDom();
          saveNavOrder();
        },
      });
      const moreUl = navMoreListRef.value;
      if (moreUl) {
        sortableMoreInst = Sortable.create(moreUl, {
          group: "nav",
          handle: ".nav-drag-handle",
          animation: 150,
          ghostClass: "nav-ghost",
          chosenClass: "nav-chosen",
          delay: 150,
          delayOnTouchOnly: true,
          onEnd: () => {
            syncNavFromDom();
            saveNavOrder();
          },
        });
      }
    };

    const isMoreOpen = ref(Boolean(state.openKeys && state.openKeys.includes("sub1")));
    watch(
      () => route.path,
      (path) => {
        const main = navMain.value.find((it) => it.path === path);
        const more = navMore.value.find((it) => it.path === path);
        const key = main?.key || more?.key;
        if (key) state.selectedKeys = [key];
      },
      { immediate: true }
    );
    watch(
      () => state.openKeys,
      (val) => {
        isMoreOpen.value = Array.isArray(val) && val.includes("sub1");
        nextTick(() => initSortable());
      },
      { deep: true }
    );
    const toggleMoreOpen = () => {
      isMoreOpen.value = !isMoreOpen.value;
      if (isMoreOpen.value) {
        if (!state.openKeys) state.openKeys = [];
        if (!state.openKeys.includes("sub1")) state.openKeys = [...state.openKeys, "sub1"];
      } else {
        state.openKeys = (state.openKeys || []).filter((k) => k !== "sub1");
      }
      $cookies.set("openkey", state.openKeys?.[0] || "", "720h");
    };

    watch(state, (val) => {
      if (val.collapsed == true) {
        $cookies.set("collapsed", 1, "720h");
      } else {
        $cookies.set("collapsed", 0, "720h");
      }
    });
    const showconfirmdelete = (editId) => {
      Modal.confirm({
        title: "确认删除该项目吗？",
        content: "点击OK删除且无法找回, 点击cancel取消",
        onOk() {
          addBookmark(editId, "删除");
        },
        // eslint-disable-next-line @typescript-eslint/no-empty-function
        onCancel() { },
      });
    };
    /** 监听 localStorage 变化，实现导航菜单、自动锁屏状态的实时更新 */
    const handleStorageChange = (e) => {
      if (e.key === NAV_ORDER_STORAGE_KEY) {
        loadNavOrder();
        return;
      }
      // 锁定状态跨标签页同步：一个标签页锁定/解锁后，其他标签页跟随
      if (e.key === 'pageLocked') {
        if (e.newValue === '1') {
          isPageLocked.value = true;
          applyLockUi();
        } else {
          // 由 isPageLocked 的监听器重新开始闲置计时
          isPageLocked.value = false;
        }
        return;
      }
      // 自动锁定时间变更时，按新值重新计时
      if (e.key === 'lock_timeout_minutes') {
        resetIdleTimer();
      }
    };

    /** 监听插件广场的导航配置变更事件 */
    const handleNavConfigChanged = () => {
      loadNavOrder();
    };

    const handleShowTodoChanged = () => {
      showTodoInSidebar.value = localStorage.getItem('show_todo_in_sidebar') !== 'false';
    };

    // Google AdSense 客户端 ID
    const ADSENSE_CLIENT = "ca-pub-6721623848988004";
    let adsenseScriptPromise = null;

    /** 懒加载 AdSense 脚本：只注入一次，返回加载完成的 Promise */
    const ensureAdsenseScript = () => {
      if (adsenseScriptPromise) return adsenseScriptPromise;
      adsenseScriptPromise = new Promise((resolve) => {
        if (document.querySelector('script[src*="adsbygoogle.js"]')) {
          resolve();
          return;
        }
        const s = document.createElement("script");
        s.async = true;
        s.crossOrigin = "anonymous";
        s.src = `https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=${ADSENSE_CLIENT}`;
        s.onload = () => resolve();
        s.onerror = () => resolve();
        document.head.appendChild(s);
      });
      return adsenseScriptPromise;
    };

    /** 左侧菜单底部广告位推送（同一 ins 只推送一次） */
    const pushSidebarAd = () => {
      nextTick(() => {
        const adEl = document.querySelector(".sidebar-ad .adsbygoogle");
        if (!adEl || adEl.dataset.adLoaded === "1") return;
        try {
          (window.adsbygoogle = window.adsbygoogle || []).push({});
          adEl.dataset.adLoaded = "1";
        } catch (e) {}
      });
    };

    /**
     * 把广告脚本的下载推迟到 window load 之后的空闲时机，
     * 避免与应用首屏的 JS/CSS/接口竞争带宽和 CPU。
     */
    const loadAndPushAd = () => {
      const run = () => ensureAdsenseScript().then(() => pushSidebarAd());
      const schedule = () => {
        if (window.requestIdleCallback) {
          window.requestIdleCallback(run, { timeout: 3000 });
        } else {
          setTimeout(run, 0);
        }
      };
      if (document.readyState === "complete") {
        schedule();
      } else {
        window.addEventListener("load", schedule, { once: true });
      }
    };

    // 侧边栏展开时广告位才会渲染，展开后补一次加载与推送
    watch(() => state.collapsed, (val) => {
      if (!val) loadAndPushAd();
    });

    onMounted(() => {
      // 小屏幕（< lg / 992px）默认折叠侧边栏；后续窗口尺寸变化由 antd breakpoint 自动接管
      if (typeof window !== "undefined" && window.innerWidth < 992) {
        state.collapsed = true;
      }
      // 监听 localStorage 变化（跨标签页）
      window.addEventListener("storage", handleStorageChange);
      // 监听自定义事件（同标签页）
      window.addEventListener("navConfigChanged", handleNavConfigChanged);
      window.addEventListener("showTodoInSidebarChanged", handleShowTodoChanged);

      if (state.theme == "dark") {
        changeTheme(true);
      } else {
        changeTheme(false);
      }
      // 左侧菜单底部广告位：仅登录布局存在广告位，且延迟到页面加载完成后再加载，避免影响首屏
      if ($cookies.get("token")) {
        loadAndPushAd();
      }

      let params = new URLSearchParams(); //post内容必须这样传递，不然后台获取不到
      params.append("token", $cookies.get("token"));
      params.append("timestamp", new Date().getTime());

      proxy.$http.post("/ajax/toggle_todo_ajax", params).then((res) => {
        if (res.data.code == "401") {
          $cookies.set("token", "", "-720h");
        } else {
          console.log(res.data.data.email);
          useremail.value = res.data.data.email;
          toggleTodo();
        }
      });



      if ($cookies.get('token') != null && $cookies.get('token') != '') {

        // 应用用户自定义的浏览器标签标题（留空则保持默认标题）
        proxy.$http.post("/ajax/get_profile_ajax/", params).then((profile_res) => {
          const customTitle = profile_res.data && profile_res.data.data && profile_res.data.data.custom_title;
          if (customTitle && customTitle.trim()) {
            document.title = customTitle.trim();
          }
        });

        proxy.$http.post("/ajax/get_folder_ajax/", params).then((folder_res) => {
          if (folder_res.data.code == "401") {
            //不在登陆状态跳转到首页
            window.location.href = "/";
          }
          folder_list.value = folder_res.data.data.data;
          folder_id.value = folder_res.data.data.data[0].value;
        });


        proxy.$http.post("/ajax/home_stream_ajax/0/", params).then((res) => {
          items.value = res.data.data;
          if (res.data.data.next_folder_index != -1) {
            home_stream_ajax(0);
          }
        });
      }
      nextTick(() => initSortable());
    });
    const home_stream_ajax = (folder_index) => {
      let params = new URLSearchParams(); //post内容必须这样传递，不然后台获取不到
      params.append("timestamp", new Date().getTime());
      params.append("token", $cookies.get("token"));
      params.append("folder_md5", localStorage.getItem(folder_index + 'md5'));
      proxy.$http
        .post("/ajax/home_stream_ajax/0/" + folder_index, params)
        .then((res) => {


          //console.log("recevied folder_index ",res.data.data.folder_index,"recevied local_folder_md5 ",res.data.data.local_folder_md5,"received server_folder_md5 ",res.data.data.server_folder_md5);
          //console.log("localstorage md5 is ",localStorage.getItem(folder_index+'md5'));
          if (res.data.data.next_folder_index != -1) {
            if (res.data.data.is_same == 1) {
              items.value.folder[folder_index] = JSON.parse(localStorage.getItem(folder_index));
              console.log("same folder, no need to update");
            } else {
              let temp = res.data.data.server_folder_json;
              localStorage.setItem(folder_index, temp);
              localStorage.setItem(folder_index + 'md5', CryptoJS.MD5(temp).toString());
              items.value.folder[folder_index] = res.data.data.folder[folder_index];
              console.log("different folder, need to update");
            }

            home_stream_ajax(res.data.data.next_folder_index);
          } else {
            loadingdone.value = true;
            proxy.$http.post("/ajax/update_http_code/", params).then((res) => {
              //console.log(res.data);
            });
          }
        });
    };


    const toggleTodo = (id) => {
      let params = new URLSearchParams(); //post内容必须这样传递，不然后台获取不到
      params.append("token", $cookies.get("token"));
      params.append("timestamp", new Date().getTime());
      params.append("id", id);
      proxy.$http.post("/ajax/toggle_todo_ajax", params).then((res) => {
        todo_items.value = res.data.data.todo;
        for (let i = 0; i < todo_items.value.length; i++) {
          if (todo_items.value[i].is_done == "1") {
            todo_items.value[i].is_done = true;
          } else {
            todo_items.value[i].is_done = false;
          }
        }
      });
    };
    const createTodo = (value) => {
      if (value != "") {
        let params = new URLSearchParams(); //post内容必须这样传递，不然后台获取不到
        params.append("token", $cookies.get("token"));
        params.append("timestamp", new Date().getTime());
        params.append("newtodosummary", value);
        params.append("badge_type", badge_type.value);
        proxy.$http.post("/ajax/create_todo_ajax", params).then((res) => {
          console.log(res.data.data.todo);
          todo_items.value = res.data.data.todo;
          for (let i = 0; i < todo_items.value.length; i++) {
            if (todo_items.value[i].is_done == "1") {
              todo_items.value[i].is_done = true;
            } else {
              todo_items.value[i].is_done = false;
            }
          }
        });
        newtodosummary.value = "";
      } else {
        message.info("内容不能为空");
      }
    };
    const changeTheme = (checked) => {
      state.theme = checked ? "dark" : "light";
      // 同步给 html 根元素设置 data-theme，供全局 CSS 变量（Token）切换使用
      document.documentElement.setAttribute("data-theme", state.theme);
      if (state.theme == "dark") {
        $cookies.set("theme", "dark", "720h");
        logourl.value = "../images/logo-white.png";
        contenttheme.value = "content-dark-theme";
        footertheme.value = "footer-dark-theme";
        collapsetheme.value = "collapse-dark-theme";
      } else {
        $cookies.set("theme", "light", "720h");
        logourl.value = "../images/logo.png";
        contenttheme.value = "content-light-theme";
        footertheme.value = "footer-light-theme";
        collapsetheme.value = "collapse-light-theme";
      }
    };
    const onBreakpoint = (broken) => {
      //console.log(broken);
      breakpoint_active.value = broken;
    };
    const handleClick = () => {
      if (breakpoint_active.value == true) {
        state.collapsed = true;
      }
    };
    /** 点击菜单项：立即高亮 + 加载反馈，再导航 + 收起侧栏（移动端） */
    const navPending = ref(false);      // 路由跳转中（模块懒加载可能较慢）
    const navPendingPath = ref("");     // 正在跳转的目标路径
    const navFlashPath = ref("");       // 点击瞬间的高亮反馈
    let navPendingSeq = 0;
    let navFlashTimer = null;

    const clearNavPending = () => {
      navPending.value = false;
      navPendingPath.value = "";
    };

    /** 点击瞬间给出反馈，即使目标路由已缓存或重复点击也能感知 */
    const flashNavItem = (path) => {
      navFlashPath.value = path;
      if (navFlashTimer) clearTimeout(navFlashTimer);
      navFlashTimer = setTimeout(() => {
        navFlashPath.value = "";
      }, 600);
    };

    const navTo = (item) => {
      handleClick();
      const path = item.path;
      // 立即选中，不等路由确认，避免“点了没反应”的错觉
      if (item.key) state.selectedKeys = [item.key];
      flashNavItem(path);

      navPendingSeq += 1;
      const seq = navPendingSeq;
      // 同一路由不会触发跳转，只保留短暂点击反馈
      if (route.path === path) {
        setTimeout(() => {
          if (seq === navPendingSeq) clearNavPending();
        }, 500);
        return;
      }

      navPendingPath.value = path;
      navPending.value = true;
      router
        .push(path)
        .catch(() => {})
        .finally(() => {
          if (seq !== navPendingSeq) return;
          nextTick(() => {
            if (seq === navPendingSeq) clearNavPending();
          });
        });
    };
    //弹出编辑书签抽屉
    const drawerclass = ref("");
    const url = ref(String);
    const title = ref(String);
    const folder_id = ref(String);
    const iconLoading = ref(false);
    const visible = ref(false);
    const drawer2visible = ref(false);
    const is_private = ref(false);
    const is_published = ref(false);
    const is_recommend = ref(false);
    const is_friendlink = ref(false);
    const folder_list = ref([]);
    const updatedDrawerTitle = ref(String);
    const showDrawer = (drawerTitle) => {
      drawerclass.value = "drawer-" + $cookies.get("theme") + "-theme";
      visible.value = true;
      updatedDrawerTitle.value = drawerTitle;
    };
    const onClose = () => {
      iconLoading.value = false;
      visible.value = false;
    };

    const onClose2 = () => {
      iconLoading.value = false;
      drawer2visible.value = false;
    };

    const addBookmark = (id, action) => {
      if (url.value != "" && title.value != "" && folder_id.value != "") {
        iconLoading.value = true;
        let params = new URLSearchParams(); //post内容必须这样传递，不然后台获取不到
        params.append("url", url.value);
        params.append("title", title.value);
        params.append("folder_id", folder_id.value);
        if (is_private.value == true) {
          params.append("is_private", 1);
        } else {
          params.append("is_private", 0);
        }
        if (is_published.value == true) {
          params.append("is_published", 1);
        } else {
          params.append("is_published", 0);
        }
        if (is_recommend.value == true) {
          params.append("is_recommend", 1);
        } else {
          params.append("is_recommend", 0);
        }
        if (is_friendlink.value == true) {
          params.append("is_friendlink", 1);
        } else {
          params.append("is_friendlink", 0);
        }
        params.append("timestamp", new Date().getTime());
        params.append("token", $cookies.get("token"));
        let ajax_url = "";
        if (id != "" && action == "删除") {
          params.append("id", id);
          ajax_url = "/ajax/delete_bookmark_ajax";
        } else if (id != "") {
          params.append("id", id);
          ajax_url = "/ajax/edit_bookmark_ajax";
        } else {
          ajax_url = "/ajax/add_bookmark_ajax";
        }
        const { data: res } = proxy.$http
          .post(ajax_url, params)
          .then((res) => {
            iconLoading.value = false;
            //console.log(res.data);
            // obj.success ? obj.success(res) : null
            message.info(res.data.msg);
            if (res.data.data != null) {
              let temp_item = res.data.data;
              let folder_path = res.data.data.folder_path;
              if (id != "" && action == "删除") {
                console.log(
                  "start to delete item,folder_path is " + folder_path
                );
                items.value = proxy.$func.insert_item(
                  items.value,
                  folder_path,
                  temp_item,
                  "delete"
                );
                //document.querySelector("[itemid='" + id + "']").remove();
              } else if (id != "") {
                let old_folder_path = res.data.data.old_folder_path;
                items.value = proxy.$func.insert_item(
                  items.value,
                  old_folder_path,
                  temp_item,
                  "delete"
                ); //删除旧的
                if (is_private.value == false) {
                  items.value = proxy.$func.insert_item(
                    items.value,
                    folder_path,
                    temp_item
                  ); //插入新的
                }
              } else {
                if (is_private.value == false) {
                  items.value = proxy.$func.insert_item(
                    items.value,
                    folder_path,
                    temp_item
                  );
                }
              }
              proxy.$http
                .post("/ajax/latest_stream_ajax", params)
                .then((res) => {
                  //console.log(folder_index);
                  items.value.latest_bookmarks = res.data.data.latest_bookmarks;
                  items.value.popular_bookmarks = res.data.data.popular_bookmarks;
                });
              onClose();
            }
          })
          .catch((error) => {
            //obj.error ? obj.error(error) : null;
            console.log(error);
            message.info("出错了，请刷新");
            onClose();
          });
      } else {
        message.info("请填写必要项目");
      }
    };
    //弹出新建书签抽屉

    //搜索结果
    const search = ref("");
    const inputRef = ref(null);
    const DrawerinputRef = ref(null);
    const visibleSearch = ref(false);
    const activeTabKey = ref('1');
    const searchBlogResults = ref([]); // 添加笔记搜索结果变量
    const blog_id = ref(""); // 添加博客ID
    const valueHtml = ref(""); // 添加HTML内容
    const formState = ref({ // 添加表单状态
      title: "",
      folder_id: -1,
      is_private: false,
      is_recommend: false
    });

    // 修改为笔记专用的变量名
    const blogFormState = ref({
      blog_title: "",
      blog_folder_id: -1,
      blog_is_private: false,
      blog_is_recommend: false
    });

    const clearQuestion = () => {
      search.value = "";
      visibleSearch.value = false;
    };
    const handleSearchOk = e => {
      console.log(e);
      visibleSearch.value = false;
    };
    watch(search, (newVal) => {
      if (newVal) {
        drawerclass.value = "drawer-" + $cookies.get("theme") + "-theme";
        visibleSearch.value = true;
        nextTick(() => {
          setTimeout(() => {
            DrawerinputRef.value.focus();
            console.log("search is ", newVal);
            // 发起笔记搜索请求
            const getStringLength = (str) => {
              let length = 0;
              for (let i = 0; i < str.length; i++) {
                if (/[\u4e00-\u9fa5]/.test(str[i])) {
                  length += 2; // 中文字符长度计为2
                } else {
                  length += 1; // 其他字符长度计为1
                }
              }
              return length;
            };

            if (getStringLength(newVal) >= 4) {
              let params = new URLSearchParams();
              params.append("token", $cookies.get("token"));
              params.append("timestamp", new Date().getTime());
              params.append("searchstring", newVal);
              proxy.$http.post("/ajax/search_blog_ajax", params).then((res) => {
                console.log("search blog ajax res is ", res.data);
                if (res.data.code == "200") {
                  searchBlogResults.value = res.data.data.blog;
                }
              });
            } else {
              searchBlogResults.value = []; // 清空搜索结果
            }
          }, 30);
        });
      }
      else {
        visibleSearch.value = false;
        nextTick(() => {
          inputRef.value.focus();
        });
      }
    });


    const showDrawer2 = (drawerTitle, id) => {
      drawerclass.value = "drawer-" + $cookies.get("theme") + "-theme";
      updatedDrawerTitle.value = drawerTitle;
      if (id != 0) {
        blog_id.value = id;
        let params = new URLSearchParams();
        params.append("token", $cookies.get("token"));
        params.append("timestamp", new Date().getTime());
        params.append("blog_id", blog_id.value);
        proxy.$http.post("/ajax/get_blog_ajax/", params).then((res) => {
          console.log(res.data);
          if (res.data.code == "201") {
            message.error("密码错误");
          } else {
            drawer2visible.value = true;
            valueHtml.value = res.data.data.blog.content;
            loadingdone.value = true;
            blogFormState.value.blog_title = res.data.data.blog.title;
            blogFormState.value.blog_folder_id = res.data.data.blog.folder_id;
            if (res.data.data.blog.is_private == 1) {
              blogFormState.value.blog_is_private = true;
            } else {
              blogFormState.value.blog_is_private = false;
            }
            if (res.data.data.blog.is_recommend == 1) {
              blogFormState.value.blog_is_recommend = true;
            } else {
              blogFormState.value.blog_is_recommend = false;
            }
          }
        });
      } else {
        drawer2visible.value = true;
        blogFormState.value.blog_title = "无标题";
        blogFormState.value.blog_folder_id = -1;
        blogFormState.value.blog_is_private = false;
        blogFormState.value.blog_is_recommend = false;
        valueHtml.value = "<p>写点什么呢？</p>";
      }
    };
    const save = () => {
      iconLoading.value = true;
      if (
        proxy.$func.getVarType(blogFormState.value.blog_title) == "undefined" ||
        blogFormState.value.blog_title == ""
      ) {
        message.info("标题不能为空");
        iconLoading.value = false;
      } else {
        let params = new URLSearchParams();
        params.append("token", $cookies.get("token"));
        params.append("timestamp", new Date().getTime());
        params.append("content", valueHtml.value);
        params.append("title", blogFormState.value.blog_title);
        params.append("folder_id", blogFormState.value.blog_folder_id);
        if (blog_id.value != 0) {
          params.append("post_id", blog_id.value);
        }
        if (blogFormState.value.blog_is_private == true) {
          params.append("is_private", 1);
        } else {
          params.append("is_private", 0);
        }
        if (blogFormState.value.blog_is_recommend == true) {
          params.append("is_recommend", 1);
        } else {
          params.append("is_recommend", 0);
        }
        proxy.$http
          .post("/ajax/save_blog_ajax/", params)
          .then((res) => {
            message.info(res.data.msg);
            iconLoading.value = false;
            onClose2();
          })
          .catch((error) => {
            message.info("无法正常保存");
            iconLoading.value = false;
            console.log(error);
          });
      }
    };

    /** 强制刷新当前路由页面：递增 refreshKey 使组件 key 变化，触发重新挂载 */
    const refreshPage = () => { refreshKey.value++; };

    //搜索结果
    provide("reloadtodo", toggleTodo); //向其他组件提供刷新方法，要在本页函数初始化之后
    provide("refreshPage", refreshPage); // 供 PageHeader 调用，用于强制重新加载当前页面
    provide('sharedItems', items);
    provide('folder_list', folder_list);

    // ========== 页面锁定功能 ==========
    /** 自动锁定时长（分钟）的存储键，0 表示禁用 */
    const LOCK_TIMEOUT_KEY = 'lock_timeout_minutes';
    const DEFAULT_LOCK_TIMEOUT = 5;
    /** 最后活动时间戳存储键：关闭浏览器/电脑后重开时，据此判断是否超时锁屏 */
    const LAST_ACTIVITY_KEY = 'page_last_activity';
    /** 是否存在登录 token：未登录（落地页/注册页等）不启用自动锁屏 */
    const hasLoginToken = () => {
      const token = $cookies.get('token');
      return token != null && token !== '';
    };

    // 锁定状态：从 localStorage 恢复（刷新后保持锁定）
    // 未登录时忽略并清理残留的锁定标记，避免登录后一进站就被锁屏
    const isPageLocked = ref(false);
    if (hasLoginToken()) {
      const wasLocked = localStorage.getItem('pageLocked') === '1';
      let shouldLock = wasLocked;
      // 未锁定时关闭浏览器/电脑重开：根据最后活动时间与锁屏时长比较，超时则锁屏
      if (!wasLocked) {
        const lastActivity = parseInt(localStorage.getItem(LAST_ACTIVITY_KEY) || '0', 10);
        if (lastActivity > 0) {
          const minutes = parseInt(localStorage.getItem(LOCK_TIMEOUT_KEY) || String(DEFAULT_LOCK_TIMEOUT), 10);
          if (minutes > 0 && Date.now() - lastActivity > minutes * 60 * 1000) {
            shouldLock = true;
            localStorage.setItem('pageLocked', '1');
          }
        }
      }
      isPageLocked.value = shouldLock;
    } else {
      localStorage.removeItem('pageLocked');
      localStorage.removeItem(LAST_ACTIVITY_KEY);
    }
    const showUnlockKeyboard = ref(false);
    const unlockCode = ref('');
    const unlockLoading = ref(false);
    // 解锁错误提示：直接显示在键盘内，便于区分密码错误与网络异常
    const unlockError = ref('');

    /** 锁屏后的统一处理：退出全屏并暂停音视频/朗读，避免锁屏后内容仍可见或继续播放 */
    const applyLockUi = () => {
      // 全屏时遮罩不在全屏元素内会不可见，锁屏前先退出全屏
      if (document.fullscreenElement) {
        document.exitFullscreen().catch(() => {});
      }
      document.querySelectorAll('video, audio').forEach((el) => {
        try {
          el.pause();
        } catch (e) {
          // 忽略个别媒体元素的暂停异常
        }
      });
      if (window.speechSynthesis) window.speechSynthesis.cancel();
      if (idleTimerRef.current) {
        clearTimeout(idleTimerRef.current);
        idleTimerRef.current = null;
      }
    };

    /** 进入锁定状态（闲置触发、手动锁定、其他标签页同步） */
    const enterLockedState = () => {
      isPageLocked.value = true;
      localStorage.setItem('pageLocked', '1');
      applyLockUi();
    };

    /** 解除锁定状态：清除持久化标记，由 isPageLocked 监听器重新开始计时 */
    const exitLockedState = () => {
      isPageLocked.value = false;
      localStorage.removeItem('pageLocked');
    };

    /** 手动锁定页面 */
    const lockPage = () => {
      enterLockedState();
    };

    /** 侧边栏锁定开关：开启立即锁定，关闭则唤起口令解锁 */
    const togglePageLock = (checked) => {
      if (checked) lockPage();
      else handleUnlockClick();
    };

    /** 点击壁纸唤起解锁键盘 */
    const handleUnlockClick = () => {
      showUnlockKeyboard.value = true;
      unlockCode.value = '';
      unlockError.value = '';
    };

    /** 关闭解锁键盘 */
    const closeUnlockKeyboard = () => {
      showUnlockKeyboard.value = false;
      unlockCode.value = '';
      unlockError.value = '';
    };

    /** 解锁键盘内退出登录：关闭键盘、解除锁屏，复用 /logout 统一登出链路 */
    const handleLogout = () => {
      closeUnlockKeyboard();
      exitLockedState();
      window.location.href = '/logout';
    };

    /** 验证私有口令并解锁：调用 unlock_screen_ajax 接口 */
    const verifyAndUnlock = (password) => {
      if (unlockLoading.value) return;
      unlockLoading.value = true;
      unlockError.value = '';
      const params = new URLSearchParams();
      params.append('timestamp', new Date().getTime());
      params.append('token', $cookies.get('token'));
      params.append('password', md5(password));
      // 设置 10s 超时，避免网络差时一直挂起无反馈
      proxy.$http.post('/ajax/unlock_screen_ajax', params, { timeout: 10000 }).then((res) => {
        unlockLoading.value = false;
        if (res.data.code === 200) {
          exitLockedState();
          closeUnlockKeyboard();
        } else if (res.data.code === 401) {
          // 登录状态已失效：清除锁定与失效 token，回到登录页，避免被永久锁在遮罩后
          exitLockedState();
          closeUnlockKeyboard();
          $cookies.set('token', '', '-720h');
          message.warning('登录状态已失效，请重新登录');
          window.location.href = '/';
        } else {
          // 口令错误：保留键盘、清空输入、在键盘内显示明确提示
          unlockError.value = '口令错误，请重新输入';
          unlockCode.value = '';
        }
      }).catch((err) => {
        unlockLoading.value = false;
        // 区分超时与其他网络异常，给出明确反馈
        if (err && err.code === 'ECONNABORTED') {
          unlockError.value = '网络超时，请检查网络后重试';
        } else {
          unlockError.value = '网络异常，请稍后重试';
        }
        unlockCode.value = '';
      });
    };

    /** 闲置自动锁定：超时无操作则锁定 */
    const idleTimerRef = { current: null };

    const resetIdleTimer = () => {
      if (idleTimerRef.current) clearTimeout(idleTimerRef.current);
      // 未登录或已锁定时不启动计时，避免落地页/注册页等处写入锁定状态
      if (!hasLoginToken() || isPageLocked.value) return;
      const minutes = parseInt(localStorage.getItem(LOCK_TIMEOUT_KEY) || String(DEFAULT_LOCK_TIMEOUT), 10);
      if (minutes <= 0 || isPageLocked.value) return;
      // 记录最后活动时间：关闭浏览器/电脑后重开时，据此判断是否超过锁屏时长
      localStorage.setItem(LAST_ACTIVITY_KEY, String(Date.now()));
      idleTimerRef.current = setTimeout(() => {
        enterLockedState();
      }, minutes * 60 * 1000);
    };

    let cleanupIdleLock = null;
    let iframeBindTimer = null;
    // 记录 iframe 已绑定活动监听的文档，文档被替换后需要重新绑定
    const boundIframeDocs = new WeakMap();
    onMounted(() => {
      // wheel/touchmove：仅用滚轮或手指滑动时也能算作活动，避免阅读页误锁
      const events = ['mousedown', 'mousemove', 'keydown', 'scroll', 'wheel', 'touchstart', 'touchmove'];
      events.forEach((ev) => window.addEventListener(ev, resetIdleTimer, { passive: true }));

      // 同源 iframe（如 UEditor 富文本编辑器）内的事件不会冒泡到父窗口，需要单独绑定
      const bindIframeActivity = () => {
        document.querySelectorAll('iframe').forEach((frame) => {
          const doc = frame.contentDocument;
          if (!doc) return; // 跨域 iframe 无法访问文档，跳过
          if (boundIframeDocs.get(frame) === doc) return;
          boundIframeDocs.set(frame, doc);
          events.forEach((ev) => doc.addEventListener(ev, resetIdleTimer, true));
        });
      };
      bindIframeActivity();
      // 编辑器等 iframe 是异步插入的，定期扫描新出现的 iframe
      iframeBindTimer = setInterval(bindIframeActivity, 3000);

      // 自动锁定时间被修改后立即按新值重新计时
      window.addEventListener('lockTimeoutChanged', resetIdleTimer);

      resetIdleTimer();
      cleanupIdleLock = () => {
        events.forEach((ev) => window.removeEventListener(ev, resetIdleTimer));
        if (iframeBindTimer) clearInterval(iframeBindTimer);
        window.removeEventListener('lockTimeoutChanged', resetIdleTimer);
        if (idleTimerRef.current) clearTimeout(idleTimerRef.current);
      };
    });
    onUnmounted(() => {
      if (typeof cleanupIdleLock === 'function') cleanupIdleLock();
      // 移除 localStorage 监听器
      window.removeEventListener("storage", handleStorageChange);
      // 移除自定义事件监听器
      window.removeEventListener("navConfigChanged", handleNavConfigChanged);
      window.removeEventListener("showTodoInSidebarChanged", handleShowTodoChanged);
    });

    // 解锁成功后重新开始闲置计时，否则解锁后不再产生输入时页面将永远不会自动锁定
    watch(isPageLocked, (locked) => {
      if (!locked) resetIdleTimer();
    });

    return {
      ...toRefs(state),
      changeTheme,
      logourl,
      contenttheme,
      footertheme,
      collapsetheme,
      todo_items,
      showTodoInSidebar,
      toggleTodo,
      newtodosummary,
      createTodo,
      activeKey,
      badge_type,
      useremail,
      handleClick,
      navTo,
      navPending,
      navPendingPath,
      navFlashPath,
      onBreakpoint,
      breakpoint_active,
      showDrawer,
      showDrawer2,
      visible,
      drawer2visible,
      url,
      title,
      folder_id,
      onClose,
      onClose2,
      iconLoading,
      drawerclass,
      is_private,
      is_published,
      is_recommend,
      is_friendlink,
      folder_list,
      addBookmark,
      visibleSearch,
      handleSearchOk,
      items,
      DrawerinputRef,
      inputRef,
      search,
      clearQuestion,
      loadingdone,
      updatedDrawerTitle,
      showconfirmdelete,
      activeTabKey,
      searchBlogResults,
      blog_id,
      valueHtml,
      blogFormState,
      save,
      // 页面锁定
      isPageLocked,
      showUnlockKeyboard,
      unlockCode,
      unlockLoading,
      unlockError,
      lockPage,
      togglePageLock,
      handleUnlockClick,
      closeUnlockKeyboard,
      verifyAndUnlock,
      handleLogout,
      route,
      refreshKey,
      // 可拖拽导航
      navMain,
      navMore,
      ICON_MAP,
      saveNavOrder,
      isMoreOpen,
      toggleMoreOpen,
      navMainListRef,
      navMoreListRef,
    };
  },

  data() {
    return {
      editable: "yes",
      clicked: false,
      new_folder: "",
      new_folder_clicked: false,
    };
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
          'simpleupload', 'insertimage', 'emotion', 'insertvideo', 'attachment', '|',
          'insertframe', 'insertcode', 'pagebreak', 'template', 'background', '|',
          'horizontal', 'date', 'time', 'spechars', 'snapscreen', '|',
          'inserttable', 'deletetable', 'insertparagraphbeforetable', 'insertrow', 'deleterow', 'insertcol', 'deletecol', 'mergecells', 'mergeright', 'mergedown', 'splittocells', 'splittorows', 'splittocols', '|',
          'print', 'preview', 'searchreplace'
        ]
      ],
      //*/
      UEDITOR_HOME_URL: "/UEditor/", // 访问 UEditor 静态资源的根路径，可参考常见问题1
      lang: "zh-cn",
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
  methods: {
    fatherMethod(
      drawerTitle,
      id,
      url,
      title,
      folder_id,
      is_private,
      is_published,
      is_recommend,
      is_friendlink
    ) {
      if (drawerTitle == "编辑书签") {
        this.showDrawer(drawerTitle);
        this.editId = id;
        this.url = url;
        this.title = title;
        if (is_private == 1) {
          this.is_private = true;
        } else {
          this.is_private = false;
        }
        if (is_published == 1) {
          this.is_published = true;
        } else {
          this.is_published = false;
        }
        if (is_recommend == 1) {
          this.is_recommend = true;
        } else {
          this.is_recommend = false;
        }
        if (is_friendlink == 1) {
          this.is_friendlink = true;
        } else {
          this.is_friendlink = false;
        }
        if (folder_id == -1) {
          this.folder_id = this.folder_list[0].value;
        } else {
          this.folder_id = folder_id;
        }
        let params = new URLSearchParams(); //post内容必须这样传递，不然后台获取不到
        params.append("token", $cookies.get("token"));
        params.append("timestamp", new Date().getTime());
        params.append("id", id);
        this.$http.post("/ajax/list_urlshot_ajax/", params).then((res) => {
          //console.log(res.data);
          if (res.data.code == "200") {
            if (res.data.data != null) {
              this.urlshot_items = res.data.data.urlshot;
            }
          }
        });
      } else {
        this.showDrawer("新建书签");
        this.editId = "";
        this.url = "";
        this.title = "";
        this.folder_id = this.folder_list[0].value;
        this.is_private = false;
        this.is_published = false;
        this.is_recommend = false;
        this.is_friendlink = false;
      }
    },
    getUrl() {
      let theurl = this.url.toLowerCase();
      if (theurl == "") {
        message.info("网址不能为空");
      } else if (
        theurl.substring(0, 7) != "http://" &&
        theurl.substring(0, 8) != "https://"
      ) {
        message.info("网址必须以http://或https://开头");
      } else {
        if (this.clicked == false) {
          this.clicked = true;
          message.info("自动获取网页标题中，请稍等");
          let params = new URLSearchParams(); //post内容必须这样传递，不然后台获取不到
          params.append("url", theurl);
          params.append("token", $cookies.get("token"));
          params.append("timestamp", new Date().getTime());
          const { data: res } = this.$http
            .post("/ajax/url_title", params)
            .then((res) => {
              console.log(res.data);
              // obj.success ? obj.success(res) : null
              if (res.data.msg == "请求成功") {
                message.info("成功获取网页标题");
                this.title = res.data.data.title;
              } else {
                message.info("未获取到网页标题，但仍可以直接添加网址");
                this.title = res.data.data.title;
              }
              this.clicked = false;
            })
            .catch((error) => {
              // obj.error ? obj.error(error) : null;
              console.log(error);
              this.clicked = false;
            });
        } else {
          message.info("正在请求数据，请勿重复点击");
        }
      }
    },
    newFolder() {
      if (this.new_folder == "") {
        message.info("新目录名称不能为空");
      } else {
        if (this.new_folder_clicked == false) {
          this.new_folder_clicked = true;
          message.info("创建新目录中，请稍等");
          let params = new URLSearchParams(); //post内容必须这样传递，不然后台获取不到
          params.append("new_folder", this.new_folder);
          params.append("folder_id", this.folder_id);
          params.append("token", $cookies.get("token"));
          params.append("timestamp", new Date().getTime());
          const { data: res } = this.$http
            .post("/ajax/new_folder_ajax", params)
            .then((res) => {
              // obj.success ? obj.success(res) : null
              console.log(res.data);
              if (res.data.msg == "新建目录成功") {
                message.info("新建目录成功");
                this.folder_list = res.data.select_folder;
                this.folder_id = String(res.data.inserted_id);
                let temp_folder = res.data.data;
                let folder_path = temp_folder.folder_path;
                folder_path.pop();
                items.value = this.$func.insert_item(
                  items.value,
                  folder_path,
                  temp_folder,
                  "newfolder"
                );
              } else {
                message.info(res.data.msg);
              }
              this.new_folder_clicked = false;
            })
            .catch((error) => {
              // obj.error ? obj.error(error) : null;
              console.log(error);
              this.new_folder_clicked = false;
            });
        } else {
          message.info("正在请求数据，请勿重复点击");
        }
      }
    },
    highlightKeyword(text, keyword) {
      if (!text || !keyword) return text;
      const reg = new RegExp(keyword, 'gi');
      return text.replace(reg, match => `<span style="color: #1890FF; font-weight: bold;">${match}</span>`);
    },
    getContextWithHighlight(content, keyword) {
      if (!content || !keyword) return '';

      // 找到关键词的位置
      const index = content.toLowerCase().indexOf(keyword.toLowerCase());
      if (index === -1) return '';

      // 计算截取的起始和结束位置
      let start = Math.max(0, index - 20);
      let end = Math.min(content.length, index + keyword.length + 20);

      // 如果不是从开头截取，加上省略号
      let result = start > 0 ? '...' : '';

      // 获取上下文
      result += content.substring(start, end);

      // 如果不是截取到结尾，加上省略号
      result += end < content.length ? '...' : '';

      // 高亮关键词
      return this.highlightKeyword(result, keyword);
    }
  },
});
</script>

<template>
  <a-layout style="min-height: 100vh" v-if="$cookies.get('token') != null && $cookies.get('token') != ''">
    <!-- 顶部进度条：路由跳转（含懒加载模块下载）期间常驻可见，明确告知点击已生效 -->
    <div class="route-progress" v-show="navPending">
      <div class="route-progress-bar"></div>
    </div>
    <RingLoading v-model:done="loadingdone" />
    <a-layout-content :class="contenttheme">
      <a-layout>

        <a-layout-sider v-model:collapsed="collapsed" :theme="theme" breakpoint="lg" :collapsed-width="64"
          @breakpoint="onBreakpoint">
          <!-- 整体折叠触发按钮：仅切换侧边栏宽度，不影响各菜单内部展开/选中状态 -->
          <div class="sider-collapse-trigger" @click="collapsed = !collapsed"
            :title="collapsed ? '展开导航' : '折叠导航'">
            <menu-unfold-outlined v-if="collapsed" />
            <menu-fold-outlined v-else />
          </div>
          <div class="logo" :theme="theme" style="display:none">
            <img :src="logourl" height="30" />
          </div>
                  
          <a-collapse v-model:activeKey="activeKey" :class="collapsetheme" v-if="collapsed == false && showTodoInSidebar">
            <a-collapse-panel key="xx" header="待办">
              <p v-for="item in todo_items">
                <a-checkbox v-if="item.is_done == 0" @change="toggleTodo(item.id)" v-model:checked="item.is_done"><span
                    :style="{ color: item.badge_type }">{{ item.summary }}</span></a-checkbox>
                <a-checkbox v-else @change="toggleTodo(item.id)" v-model:checked="item.is_done"><a-typography-text
                    delete @change="toggleTodo(item.id)">
                    <span :style="{ color: item.badge_type }">{{ item.summary }}</span>
                  </a-typography-text></a-checkbox>
              </p>
              <div class="search">
                <a-input v-model:value="newtodosummary">

                  <template #addonBefore>
                    <a-select :showArrow=false ref="select" v-model:value="badge_type" style="width: 32px">
                      <a-select-option value="#666"><a-badge color="#666" class="big-dot" /></a-select-option>
                      <a-select-option value="red"><a-badge color="red" class="big-dot" /></a-select-option>
                      <a-select-option value="orange"><a-badge color="orange" class="big-dot" /></a-select-option>
                      <a-select-option value="green"><a-badge color="green" class="big-dot" /></a-select-option>
                      <a-select-option value="blue"><a-badge color="blue" class="big-dot" /></a-select-option>
                      <a-select-option value="purple"><a-badge color="purple" class="big-dot" /></a-select-option>
                    </a-select>
                  </template>
                  <template #addonAfter>
                    <plus-outlined @click="createTodo(newtodosummary)" />
                  </template>
                </a-input>
              </div>
            </a-collapse-panel>

          </a-collapse>
          <!-- 自定义可拖拽菜单 -->
          <ul
            ref="navMainListRef"
            class="nav-menu-custom ant-menu ant-menu-inline ant-menu-root"
            :class="theme === 'dark' ? 'ant-menu-dark' : 'ant-menu-light'"
          >
            <li
              v-for="element in navMain"
              :key="element.key"
              class="ant-menu-item nav-draggable-item"
              :class="{
                'ant-menu-item-selected': selectedKeys && selectedKeys[0] === element.key,
                'nav-item-pending': navPending && navPendingPath === element.path,
                'nav-item-flash': navFlashPath === element.path,
              }"
              @click="navTo(element)"
            >
              <span class="nav-drag-handle" title="拖动此处调整顺序" @click.stop>⋮⋮</span>
              <span class="nav-menu-item-content" :data-nav-path="element.path">
                <component v-if="element.icon && ICON_MAP[element.icon]" :is="ICON_MAP[element.icon]" />
                <span class="nav-menu-label">{{ element.label }}</span>
                <loading-outlined v-if="navPending && navPendingPath === element.path" class="nav-pending-icon" />
              </span>
            </li>
            <li
              class="ant-menu-submenu"
              :class="{ 'ant-menu-submenu-open': isMoreOpen }"
            >
              <div class="ant-menu-submenu-title" @click="toggleMoreOpen">
                <right-outlined v-if="!isMoreOpen" class="nav-submenu-arrow" />
                <down-outlined v-else class="nav-submenu-arrow" />
                <span>更多</span>
              </div>
              <ul ref="navMoreListRef" v-show="isMoreOpen" class="ant-menu-sub">
                <li
                  v-for="element in navMore"
                  v-show="element.showIf === 'never' ? false : (element.showIf === 'useremail' ? useremail != 'test@test.com' : true)"
                  :key="element.key"
                  class="ant-menu-item nav-draggable-item"
                  :class="{
                    'ant-menu-item-selected': selectedKeys && selectedKeys[0] === element.key,
                    'nav-item-pending': navPending && navPendingPath === element.path,
                    'nav-item-flash': navFlashPath === element.path,
                  }"
                  @click="navTo(element)"
                >
                  <span class="nav-drag-handle" title="拖动此处调整顺序" @click.stop>⋮⋮</span>
                  <span class="nav-menu-item-content" :data-nav-path="element.path">
                    <span class="nav-menu-label">{{ element.label }}</span>
                    <loading-outlined v-if="navPending && navPendingPath === element.path" class="nav-pending-icon" />
                  </span>
                </li>
              </ul>
            </li>
          </ul>
          <div class="sider-switch-row" style="text-align: center; padding-top: 10px">
            <a-switch :checked="theme == 'dark'" checked-children="Dark" un-checked-children="Light"
              @change="changeTheme" />
          </div>
          <div class="sider-switch-row" style="text-align: center; padding-top: 12px; padding-bottom: 12px">
            <a-switch
              :checked="isPageLocked"
              checked-children="锁定"
              un-checked-children="解锁"
              @change="togglePageLock"
            />
          </div>
          <!-- 左侧菜单底部广告位（200x200） -->
          <div class="sidebar-ad" v-if="!collapsed">
            <ins
              class="adsbygoogle"
              style="display: inline-block; width: 200px; height: 200px"
              data-ad-client="ca-pub-6721623848988004"
              data-ad-slot="3001409339"
            ></ins>
          </div>

        </a-layout-sider>
        <a-layout-content :class="[contenttheme, { 'has-page-header': route.meta?.title }]" style="padding-bottom: 80px;padding-right:10px;">
          <!-- 页面标题栏：标题在左、刷新图标在右，仅对配置了 meta.title 的路由显示 -->
          <PageHeader v-if="route.meta?.title" :title="route.meta.title" />
          <!-- 根据路由 meta.keepAlive 决定是否缓存；key 含 refreshKey 以便点击刷新时强制重新挂载 -->
          <div class="page-content-wrap">
            <RouterView v-slot="{ Component }">
              <keep-alive v-if="route.meta?.keepAlive" :max="20">
                <component :is="Component" :key="`${route.path}_${refreshKey}`" />
              </keep-alive>
              <component v-else :is="Component" :key="`${route.path}_${refreshKey}`" />
            </RouterView>
          </div>
        </a-layout-content>
      </a-layout>
    </a-layout-content>
    <!-- 页面锁定遮罩：锁定后显示壁纸，点击唤起解锁 -->
    <page-lock-overlay
      :locked="isPageLocked"
      :theme-class="contenttheme"
      @unlock="handleUnlockClick"
    />
    <!-- 解锁用虚拟数字键盘：确认时传递输入值并调用校验接口 -->
    <virtual-keyboard
      v-model="unlockCode"
      :visible="showUnlockKeyboard"
      :dark="contenttheme && contenttheme.includes('dark')"
      :loading="unlockLoading"
      :error-message="unlockError"
      title="解锁页面"
      :show-logout="true"
      @confirm="(v) => verifyAndUnlock(v || unlockCode)"
      @close="closeUnlockKeyboard"
      @logout="handleLogout"
    />

    <a-layout-footer style="text-align: center" :class="contenttheme">
      <div class="search-div" v-if="search == ''">
        <div class="bookmark-search">
          <a-input v-model:value="search" ref="inputRef">
            <template #addonBefore>
              <star-outlined @click="fatherMethod('新建书签')" />
            </template>
            <template #addonAfter>
              <close-outlined @click="clearQuestion" />
            </template>
          </a-input>
        </div>
      </div>
    </a-layout-footer>
  </a-layout>
  <a-layout v-else>
    <IndexView />
  </a-layout>




  <a-drawer v-model:visible="visibleSearch" :title="`关键词${search}的搜索结果`" @ok="handleSearchOk" placement="bottom"
    :class="drawerclass" :footer="null" height="100%" @close="clearQuestion">
    <a-tabs v-model:activeKey="activeTabKey">
      <a-tab-pane key="1" tab="书签">
        <h3>根目录</h3>
        <bookmarkitem v-for="bookmarkitem in items.root_bookmarks" :id="bookmarkitem.id"
          :folder_id="bookmarkitem.folder_id" :url="bookmarkitem.url" :title="bookmarkitem.title"
          :pinyin="bookmarkitem.pinyin" :short_title="bookmarkitem.short_title" :is_private="bookmarkitem.is_private"
          :is_published="bookmarkitem.is_published" :is_recommend="bookmarkitem.is_recommend"
          :is_friendlink="bookmarkitem.is_friendlink" :http_code="bookmarkitem.http_code"
          :icon="bookmarkitem.icon_display" :search="search" :editable="editable" @editbookmark="fatherMethod">
        </bookmarkitem>
        <div v-for="item in items.folder">
          <subfolder :folder_name="item.folder_name" :folder_id="item.id" :folder_bookmark="item.bookmarks"
            :subfolderx="item.subfolder" :search="search" :editable="editable" :display_offset="item.display_offset"
            :fatherMethod="fatherMethod">
          </subfolder>
        </div>
      </a-tab-pane>
      <a-tab-pane key="2" tab="笔记">
        <div v-if="searchBlogResults && searchBlogResults.length > 0">
          <div v-for="blog in searchBlogResults" :key="blog.id" style="margin-bottom: 20px;">
            <h3>
              <a style="margin-left: 20px" @click="showDrawer2(blog.title, blog.id)"><span
                  v-html="highlightKeyword(blog.title, search)"></span></a>
              <template v-if="blog.content">
                <span style="font-size: 14px; font-weight: normal; margin-left: 10px; color: var(--text-secondary);"
                  v-html="getContextWithHighlight(blog.content, search)"></span>
              </template>
            </h3>
            <div style="color: var(--text-secondary); font-size: 12px; margin-top: 5px;">
              {{ blog.created_at }}
            </div>
          </div>
        </div>
        <div v-else>
          <a-empty description="暂无匹配的笔记" />
        </div>
      </a-tab-pane>
    </a-tabs>
    <div class="search-div" v-if="search != ''">
      <div class="bookmark-search">
        <a-input v-model:value="search" ref="DrawerinputRef">
          <template #addonBefore>
            <star-outlined @click="fatherMethod('新建书签')" />
          </template>
          <template #addonAfter>
            <close-outlined @click="clearQuestion" />
          </template>
        </a-input>
      </div>
    </div>
  </a-drawer>

  <a-drawer :width="500" :title="updatedDrawerTitle" :class="drawerclass" placement="bottom" :visible="visible"
    @close="onClose">
    <template #extra v-if="updatedDrawerTitle == '编辑书签'">
      <a-button type="primary" danger @click="showconfirmdelete(editId)" :loading="iconLoading">删除</a-button>
    </template>
    <p>
      <a-input v-model:value="url" placeholder="网址">
        <template #addonAfter>
          <search-outlined @click="getUrl" v-if="!clicked" />
          <a-spin size="small" v-if="clicked" />
        </template>
      </a-input>
    </p>
    <p>
      <a-input v-model:value="title" placeholder="标题" />
    </p>
    <p>
      <a-select style="width: 100%" v-model:value="folder_id" v-if="folder_list">
        <a-select-option v-for="item in folder_list" :value="item.value" :lv="item.lv" :class="drawerclass">
          {{ item.name }}</a-select-option>
      </a-select>
    </p>
    <p>
      <a-input v-model:value="new_folder" placeholder="在当前位置创建新目录" style="width: 100%">
        <template #addonAfter>
          <plus-outlined @click="newFolder" v-if="!new_folder_clicked" />
          <a-spin size="small" v-if="new_folder_clicked" />
        </template>
      </a-input>
    </p>
    <p>
      <a-checkbox v-model:checked="is_private">私有</a-checkbox>
      <a-checkbox v-model:checked="is_recommend">推荐</a-checkbox>
    </p>
    <p>
      <a-button type="primary" @click="addBookmark(editId)" :loading="iconLoading">提交</a-button>
      &nbsp;
      <a-button style="margin-right: 8px" @click="onClose">取消</a-button>
    </p>
  </a-drawer>


  <a-modal v-model:visible="drawer2visible" :title="updatedDrawerTitle" width="100%" wrap-class-name="full-modal"
    :class="drawerclass" :footer="null" @close="onClose2">
    <a-form :model="blogFormState">
      <a-row>
        <a-col :span="8">
          <p>
            <a-input v-model:value="blogFormState.blog_title" placeholder="请输入标题" />
          </p>
        </a-col>
        <a-col :span="8">
          <p style="padding-left: 20px">
            <a-select style="width: 100%" v-model:value="blogFormState.blog_folder_id" v-if="folder_list">
              <a-select-option v-for="item in folder_list" :value="item.value" :lv="item.lv" :class="drawerclass">
                {{ item.name }}</a-select-option>
            </a-select>
          </p>
        </a-col>
        <a-col :span="4">
          <p style="padding-left: 20px; white-space: nowrap">
            <a-checkbox v-model:checked="blogFormState.blog_is_recommend">置顶</a-checkbox>
            <a-checkbox v-model:checked="blogFormState.blog_is_private">私密</a-checkbox>
          </p>
        </a-col>
        <a-col :span="4" align="right">
          <a-button type="primary" @click="save()" :loading="iconLoading">保存</a-button>
          &nbsp;
          <a-button style="margin-right: 8px" @click="onClose2">取消</a-button></a-col>
      </a-row>
    </a-form>
    <vue-ueditor-wrap v-model="valueHtml" :config="editorConfig" editor-id="editor-demo-02"></vue-ueditor-wrap>
  </a-modal>
</template>

<style scoped>
.nav-menu-custom {
  list-style: none;
  margin: 0;
  padding: 0;
  border-right: 1px solid rgba(5, 5, 5, 0.06);
}
.nav-menu-custom .ant-menu-item {
  padding: 0 16px;
  height: 40px;
  line-height: 40px;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 0;
  overflow: visible;
  position: relative;
}
/* 左侧菜单底部广告位：宽度受侧边栏限制，避免撑破布局 */
.sidebar-ad {
  margin-top: 12px;
  padding-bottom: 12px;
  text-align: center;
  overflow: hidden;
}
.sidebar-ad .adsbygoogle {
  max-width: 100%;
}
/* 菜单内容区：整个区域可点击 */
.nav-menu-item-content {
  flex: 1;
  min-width: 0;
  display: flex;
  align-items: center;
  padding-left: 8px;
  position: relative;
  z-index: 1;
  text-decoration: none;
  color: inherit;
  cursor: pointer;
  align-self: stretch;
}
.nav-menu-item-content:hover {
  color: inherit;
}
.nav-menu-label {
  padding-left: 8px;
}
.nav-menu-custom.ant-menu-dark .ant-menu-item {
  color: rgba(255, 255, 255, 0.65);
}
.nav-menu-custom.ant-menu-dark .ant-menu-item:hover,
.nav-menu-custom.ant-menu-dark .ant-menu-item-selected {
  color: #fff;
}
.nav-menu-custom.ant-menu-light .ant-menu-item {
  color: rgba(0, 0, 0, 0.88);
}
.nav-menu-custom.ant-menu-light .ant-menu-item:hover,
.nav-menu-custom.ant-menu-light .ant-menu-item-selected {
  color: #1677ff;
  background: rgba(0, 0, 0, 0.04);
}
/* 更多子菜单内的激活状态 */
.nav-menu-custom.ant-menu-dark .ant-menu-sub .ant-menu-item-selected {
  color: #fff;
  background: rgba(255, 255, 255, 0.08);
}
.nav-menu-custom.ant-menu-light .ant-menu-sub .ant-menu-item-selected {
  color: #1677ff;
  background: rgba(0, 0, 0, 0.04);
}
.nav-submenu-arrow {
  font-size: 10px;
  margin-right: 8px;
}
.nav-draggable-item{
  padding-left: 0 !important;
}
/* 拖动手柄：提升层级避免被 ant-menu-item 覆盖，确保可接收鼠标事件 */
.nav-drag-handle {
  flex-shrink: 0;
  position: relative;
  z-index: 10;
  cursor: move;
  padding-right: 10px;
  padding-left: 10px;
  opacity: 0.5;
  user-select: none;
  pointer-events: auto;
  -webkit-user-select: none;
}
.nav-drag-handle:hover {
  opacity: 1;
  cursor: move;
  background: rgba(0, 0, 0, 0.06);
}
.nav-menu-custom.ant-menu-dark .nav-drag-handle:hover {
  background: rgba(255, 255, 255, 0.08);
}
.nav-ghost {
  opacity: 0.4;
}
.nav-chosen {
  background: rgba(24, 144, 255, 0.08);
}

/* 菜单点击与路由跳转反馈 */
.nav-menu-custom .ant-menu-item:active {
  background: rgba(24, 144, 255, 0.2) !important;
}
.nav-menu-custom .ant-menu-item.nav-item-pending {
  background: rgba(24, 144, 255, 0.12);
}
.nav-menu-custom.ant-menu-dark .ant-menu-item.nav-item-pending {
  color: #fff;
  background: rgba(24, 144, 255, 0.3);
}
.nav-menu-custom .ant-menu-item.nav-item-flash {
  animation: nav-click-flash 0.6s ease-out;
}
@keyframes nav-click-flash {
  0% {
    background: rgba(24, 144, 255, 0.28);
  }
  100% {
    background: transparent;
  }
}
.nav-pending-icon {
  margin-left: 8px;
  font-size: 12px;
  animation: nav-spin 1s linear infinite;
}
@keyframes nav-spin {
  from {
    transform: rotate(0deg);
  }
  to {
    transform: rotate(360deg);
  }
}
/* 顶部路由进度条：点击菜单后立即出现，跳转完成即消失 */
.route-progress {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  height: 3px;
  z-index: 2000;
  overflow: hidden;
  pointer-events: none;
  background: rgba(24, 144, 255, 0.12);
}
.route-progress-bar {
  height: 100%;
  width: 40%;
  background: linear-gradient(90deg, #1890ff, #87d068);
  animation: route-progress-move 0.9s ease-in-out infinite;
}
@keyframes route-progress-move {
  0% {
    transform: translateX(-100%);
  }
  100% {
    transform: translateX(350%);
  }
}

.search-div {
  display: flex;
  flex-direction: column;
}

.bookmark-search {
  align-self: center;
  position: fixed;
  bottom: 0;
  z-index: 2;
  display: inline;
  width: 200px;
}

.search-div button {
  height: 34px !important;
}

#search {
  border-color: #4cae4c;
  border-width: 2px;
}
</style>