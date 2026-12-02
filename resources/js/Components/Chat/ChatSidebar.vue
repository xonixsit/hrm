<script setup>
import { ref, computed, onMounted, onUnmounted, watch } from 'vue';
import { usePage } from '@inertiajs/vue3';
import { useTheme } from '@/composables/useTheme';
import { floatingWindows, openFloatingChat } from '@/composables/useFloatingChat';
import axios from 'axios';

const { isDark } = useTheme();
const page = usePage();

const currentUserId = computed(() => page.props.auth?.user?.id);

// Sidebar state
const isOpen = ref(true);
const activeTab = ref('conversations'); // 'conversations' | 'groups' | 'people'
const search = ref('');
const conversations = ref([]);
const users = ref([]);
const unreadCounts = ref({});
const loading = ref(true);
const startingChatWith = ref(null);

const tabs = [
    { key: 'conversations', label: 'Chats' },
    { key: 'groups', label: 'Groups' },
    { key: 'people', label: 'People' },
];

const normalize = (s) => (s || '').toString().toLowerCase().trim();

const filteredConversations = computed(() => {
    const q = normalize(search.value);
    return conversations.value
        .filter(c => c.type === 'private' || c.type === 'group')
        .filter(c => !q || normalize(c.name).includes(q)
            || normalize(c.other_user?.name).includes(q)
            || normalize(c.last_message?.message).includes(q));
});

const privateConversations = computed(() => filteredConversations.value.filter(c => c.type === 'private'));
const groupConversations = computed(() => filteredConversations.value.filter(c => c.type === 'group'));

const filteredUsers = computed(() => {
    const q = normalize(search.value);
    return users.value
        .filter(u => u.id !== currentUserId.value)
        .filter(u => !q || normalize(u.name).includes(q)
            || normalize(u.email).includes(q)
            || normalize(u.employee?.department).includes(q)
            || normalize(u.employee?.position).includes(q));
});

const visibleList = computed(() => {
    if (activeTab.value === 'people') return filteredUsers.value;
    return activeTab.value === 'groups' ? groupConversations.value : privateConversations.value;
});

const totalUnread = computed(() =>
    privateConversations.value.reduce((sum, c) => sum + (getUnreadCount(c.id) || c.unread_count || 0), 0)
);

// Load conversations, groups and users
const loadData = async () => {
    try {
        const res = await axios.get(route('team-messaging.index'), {
            headers: { 'Accept': 'application/json' },
        });
        const data = res.data || {};
        conversations.value = data.conversations || [];
        users.value = data.users || [];
        unreadCounts.value = Object.fromEntries(
            (data.conversations || [])
                .filter(c => (c.unread_count || 0) > 0)
                .map(c => [c.id, c.unread_count])
        );
        loading.value = false;
    } catch (e) {
        console.warn('[ChatSidebar] load failed:', e.message);
        loading.value = false;
    }
};

// Start a chat with a user (creates/reuses the private conversation)
const startChat = async (user) => {
    if (startingChatWith.value) return;
    startingChatWith.value = user.id;
    try {
        const res = await axios.post(route('team-messaging.store'), { user_id: user.id });
        const conversationId = res.data?.conversation_id;
        openFloatingChat({
            id: user.id,
            name: user.name,
            profile_picture: user.profile_picture,
        }, conversationId);
        await loadData();
    } catch (e) {
        console.warn('[ChatSidebar] start chat failed:', e.message);
    } finally {
        startingChatWith.value = null;
    }
};

// Get unread count for a conversation
const getUnreadCount = (conversationId) => {
    return unreadCounts.value[conversationId] || 0;
};

// Open chat window for a conversation
const openChat = (conversation) => {
    if (conversation.type === 'group') {
        // Groups are not supported in floating 1-on-1 chat windows
        return;
    }
    const other = conversation.other_user;
    if (!other) return;
    openFloatingChat({
        id: other.id,
        name: other.name,
        profile_picture: other.profile_picture,
    }, conversation.id);
};

// Toggle sidebar
const toggleSidebar = () => {
    isOpen.value = !isOpen.value;
};

// Display helpers
const initials = (name = '') =>
    name.split(' ').filter(Boolean).map(n => n[0]).join('').slice(0, 2).toUpperCase();

const formatTime = (iso) => {
    if (!iso) return '';
    const d = new Date(iso);
    if (Number.isNaN(d.getTime())) return '';
    const diff = Date.now() - d.getTime();
    if (diff < 60000) return 'now';
    if (diff < 3600000) return `${Math.floor(diff / 60000)}m`;
    if (diff < 86400000) return `${Math.floor(diff / 3600000)}h`;
    return d.toLocaleDateString(undefined, { month: 'short', day: 'numeric' });
};

const truncate = (text = '', n = 40) =>
    text.length > n ? text.slice(0, n - 1) + '…' : text;

// Watch for floating window changes to update unread counts
watch(floatingWindows, (wins) => {
    wins.forEach(win => {
        if (win.minimized && win.unread > 0) {
            unreadCounts.value[win.conversationId || 0] = win.unread;
        }
    });
}, { deep: true });

// Poll for unread counts (every 30 seconds)
let pollInterval = null;

onMounted(() => {
    loadData();

    pollInterval = setInterval(async () => {
        if (!isOpen.value) return;
        try {
            const res = await axios.get(route('team-messaging.unread-counts'));
            unreadCounts.value = res.data.unread_counts || {};
        } catch (e) {
            console.warn('[ChatSidebar] unread poll failed:', e.message);
        }
    }, 30000);
});

onUnmounted(() => {
    if (pollInterval) clearInterval(pollInterval);
});
</script>

<template>
    <!-- Collapsible right sidebar (split-pane layout) -->
    <aside
        class="transition-all duration-300 ease-in-out flex-shrink-0 overflow-hidden"
        :class="isOpen ? 'w-full h-full' : 'w-0'"
        aria-label="Team chat"
    >
        <div class="flex flex-col h-full bg-white dark:bg-gray-900 border border-gray-200/80 dark:border-gray-700/60 shadow-2xl shadow-gray-900/5 dark:shadow-black/30 rounded-2xl overflow-hidden">
            <!-- Header -->
            <header
                class="relative flex items-center justify-between px-4 py-3.5 flex-shrink-0 overflow-hidden"
            >
                <div class="absolute inset-0 bg-gradient-to-br from-teal-700 via-teal-600 to-cyan-500"></div>
                <div class="absolute -top-10 -right-10 w-32 h-32 rounded-full bg-white/10 blur-xl"></div>
                <h2 class="relative text-white font-semibold text-[15px] tracking-tight flex items-center gap-2.5">
                    <span class="flex items-center justify-center w-8 h-8 rounded-xl bg-white/15 backdrop-blur-sm border border-white/20">
                        <svg class="w-[18px] h-[18px]" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 12h.01M12 12h.01M16 12h.01M21 12c0 4.418-4.03 8-9 8a9.863 9.863 0 01-4.255-.949L3 20l1.395-3.72C3.512 15.042 3 13.574 3 12c0-4.418 4.03-8 9-8s9 3.582 9 8z"/>
                        </svg>
                    </span>
                    Messages
                </h2>
                <div class="relative flex items-center gap-1.5">
                    <span
                        v-if="totalUnread > 0"
                        class="flex items-center justify-center min-w-[20px] h-5 px-1.5 rounded-full bg-white/25 text-white text-[11px] font-bold"
                        aria-label="Unread messages"
                    >
                        {{ totalUnread > 99 ? '99+' : totalUnread }}
                    </span>
                    <button
                        @click="toggleSidebar"
                        class="p-2 rounded-xl hover:bg-white/20 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-white/70 text-white transition-all duration-200"
                        :title="isOpen ? 'Collapse sidebar' : 'Expand sidebar'"
                        :aria-expanded="isOpen"
                        aria-controls="chat-sidebar-body"
                    >
                        <svg v-if="isOpen" class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24" aria-hidden="true">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M6 18L18 6M6 6l12 12"/>
                        </svg>
                        <svg v-else class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24" aria-hidden="true">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M6 18L18 6M6 6l12 12"/>
                        </svg>
                    </button>
                </div>
            </header>

            <div id="chat-sidebar-body" class="flex flex-col flex-1 min-h-0">
                <!-- Search -->
                <div class="px-3 pt-3 pb-1.5 flex-shrink-0">
                    <label class="relative block">
                        <span class="sr-only">Search chats, groups and people</span>
                        <svg class="absolute left-3 top-1/2 -translate-y-1/2 w-4 h-4 text-gray-400 dark:text-gray-500 pointer-events-none" fill="none" stroke="currentColor" viewBox="0 0 24 24" aria-hidden="true">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-4.35-4.35M17 10a7 7 0 11-14 0 7 7 0 0114 0z"/>
                        </svg>
                        <input
                            v-model="search"
                            type="search"
                            placeholder="Search…"
                            class="w-full h-9 pl-9 pr-3 rounded-xl text-sm text-gray-800 dark:text-gray-100 placeholder:text-gray-400 dark:placeholder:text-gray-500 bg-gray-100/80 dark:bg-gray-800 border border-transparent focus:border-teal-500/50 focus:bg-white dark:focus:bg-gray-800 focus:ring-2 focus:ring-teal-500/25 focus:outline-none transition-all duration-200"
                        />
                    </label>
                </div>

                <!-- Segmented tab control -->
                <div
                    class="flex gap-1 mx-3 my-2 p-1 rounded-xl bg-gray-100 dark:bg-gray-800 flex-shrink-0"
                    role="tablist"
                    aria-label="Chat sections"
                >
                    <button
                        v-for="tab in tabs"
                        :key="tab.key"
                        :id="`chat-tab-${tab.key}`"
                        role="tab"
                        :aria-selected="activeTab === tab.key"
                        :aria-controls="`chat-panel-${tab.key}`"
                        @click="activeTab = tab.key"
                        class="flex-1 py-1.5 text-[13px] font-medium rounded-lg transition-all duration-200 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-teal-500/50"
                        :class="activeTab === tab.key
                            ? 'bg-white dark:bg-gray-700 text-teal-700 dark:text-teal-300 shadow-sm'
                            : 'text-gray-500 dark:text-gray-400 hover:text-gray-700 dark:hover:text-gray-200'"
                    >
                        {{ tab.label }}
                    </button>
                </div>

                <!-- List -->
                <div
                    class="flex-1 overflow-y-auto px-3 pb-3"
                    :id="`chat-panel-${activeTab}`"
                    :role="activeTab === 'people' ? undefined : 'tabpanel'"
                    :aria-labelledby="activeTab === 'people' ? undefined : `chat-tab-${activeTab}`"
                    tabindex="0"
                >
                    <!-- Loading skeleton -->
                    <div v-if="loading" class="space-y-1" aria-live="polite" aria-label="Loading chats">
                        <div
                            v-for="i in 6"
                            :key="i"
                            class="flex items-center gap-3 p-2.5 animate-pulse"
                        >
                            <div class="w-11 h-11 rounded-2xl bg-gray-200 dark:bg-gray-700"></div>
                            <div class="flex-1 space-y-2">
                                <div class="h-3 rounded-full bg-gray-200 dark:bg-gray-700 w-2/3"></div>
                                <div class="h-2.5 rounded-full bg-gray-200/70 dark:bg-gray-700/70 w-4/5"></div>
                            </div>
                        </div>
                    </div>

                    <!-- Empty states -->
                    <div
                        v-else-if="visibleList.length === 0"
                        class="flex flex-col items-center justify-center py-14 px-6 text-center"
                    >
                        <div class="flex items-center justify-center w-16 h-16 rounded-3xl bg-teal-50 dark:bg-teal-900/30 text-teal-500 dark:text-teal-300 mb-4">
                            <svg class="w-7 h-7" fill="none" stroke="currentColor" viewBox="0 0 24 24" aria-hidden="true">
                                <path v-if="activeTab === 'people'" stroke-linecap="round" stroke-linejoin="round" stroke-width="1.75" d="M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0zm6 3a2 2 0 11-4 0 2 2 0 014 0zM7 10a2 2 0 11-4 0 2 2 0 014 0z"/>
                                <path v-else stroke-linecap="round" stroke-linejoin="round" stroke-width="1.75" d="M8 12h.01M12 12h.01M16 12h.01M21 12c0 4.418-4.03 8-9 8a9.863 9.863 0 01-4.255-.949L3 20l1.395-3.72C3.512 15.042 3 13.574 3 12c0-4.418 4.03-8 9-8s9 3.582 9 8z"/>
                            </svg>
                        </div>
                        <p class="text-sm font-medium text-gray-700 dark:text-gray-300">
                            {{ search
                                ? 'No results found'
                                : activeTab === 'people'
                                    ? 'No people available'
                                    : activeTab === 'groups'
                                        ? 'No groups yet'
                                        : 'No conversations yet' }}
                        </p>
                        <p class="text-xs text-gray-400 dark:text-gray-500 mt-1 max-w-[220px]">
                            {{ search
                                ? 'Try a different name or keyword.'
                                : activeTab === 'people'
                                    ? 'Colleagues will appear here once they join.'
                                    : 'Switch to the People tab to start a new chat.' }}
                        </p>
                    </div>

                    <!-- People list -->
                    <ul v-else-if="activeTab === 'people'" class="space-y-1" aria-label="People">
                        <li
                            v-for="user in filteredUsers"
                            :key="user.id"
                        >
                            <button
                                class="w-full flex items-center gap-3 p-2.5 rounded-2xl text-left hover:bg-gray-50 dark:hover:bg-gray-800/70 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-teal-500/50 transition-all duration-200 group"
                                :class="startingChatWith === user.id ? 'opacity-50 pointer-events-none' : ''"
                                :disabled="startingChatWith === user.id"
                                :aria-busy="startingChatWith === user.id"
                                @click="startChat(user)"
                            >
                                <div class="relative flex-shrink-0">
                                    <img
                                        v-if="user.profile_picture"
                                        :src="user.profile_picture"
                                        :alt="`${user.name} avatar`"
                                        class="w-11 h-11 rounded-2xl object-cover ring-2 ring-transparent group-hover:ring-teal-300 dark:group-hover:ring-teal-700 transition-all"
                                    />
                                    <span
                                        v-else
                                        class="flex items-center justify-center w-11 h-11 rounded-2xl text-[13px] font-semibold text-white shadow-inner"
                                        :style="{ backgroundColor: isDark ? '#374151' : '#00a9b4' }"
                                        aria-hidden="true"
                                    >{{ initials(user.name) }}</span>
                                </div>
                                <div class="flex-1 min-w-0">
                                    <p class="text-sm font-medium text-gray-900 dark:text-gray-100 truncate">{{ user.name }}</p>
                                    <p class="text-xs text-gray-500 dark:text-gray-400 truncate">
                                        {{ user.employee?.position || user.employee?.department || user.email }}
                                    </p>
                                </div>
                                <svg
                                    class="w-4 h-4 text-gray-300 dark:text-gray-600 group-hover:text-teal-500 transition-colors flex-shrink-0"
                                    fill="none" stroke="currentColor" viewBox="0 0 24 24" aria-hidden="true"
                                >
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 12h.01M12 12h.01M16 12h.01M21 12c0 4.418-4.03 8-9 8a9.863 9.863 0 01-4.255-.949L3 20l1.395-3.72C3.512 15.042 3 13.574 3 12c0-4.418 4.03-8 9-8s9 3.582 9 8z"/>
                                </svg>
                            </button>
                        </li>
                    </ul>

                    <!-- Conversations / groups list -->
                    <ul v-else class="space-y-1" aria-label="Conversations">
                        <li
                            v-for="conv in visibleList"
                            :key="conv.id"
                        >
                            <button
                                class="w-full flex items-center gap-3 p-2.5 rounded-2xl text-left hover:bg-gray-50 dark:hover:bg-gray-800/70 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-teal-500/50 transition-all duration-200 group"
                                :title="conv.type === 'group'
                                    ? 'Group chats open in the full messaging page'
                                    : 'Open conversation'"
                                @click="openChat(conv)"
                            >
                                <!-- Avatar -->
                                <div class="relative flex-shrink-0">
                                    <img
                                        v-if="conv.type !== 'group' && conv.other_user?.profile_picture"
                                        :src="conv.other_user.profile_picture"
                                        :alt="`${conv.other_user.name} avatar`"
                                        class="w-11 h-11 rounded-2xl object-cover ring-2 ring-transparent group-hover:ring-teal-300 dark:group-hover:ring-teal-700 transition-all"
                                    />
                                    <span
                                        v-else-if="conv.type === 'group'"
                                        class="flex items-center justify-center w-11 h-11 rounded-2xl bg-gradient-to-br from-teal-500 to-cyan-500 text-white shadow-inner"
                                        aria-hidden="true"
                                    >
                                        <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.75" d="M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0zm6 3a2 2 0 11-4 0 2 2 0 014 0zM7 10a2 2 0 11-4 0 2 2 0 014 0z"/>
                                        </svg>
                                    </span>
                                    <span
                                        v-else
                                        class="flex items-center justify-center w-11 h-11 rounded-2xl text-[13px] font-semibold text-white"
                                        :style="{ backgroundColor: isDark ? '#374151' : '#00a9b4' }"
                                        aria-hidden="true"
                                    >{{ initials(conv.other_user?.name || conv.name) }}</span>
                                    <span
                                        v-if="conv.type !== 'group'"
                                        class="absolute bottom-0 right-0 w-3.5 h-3.5 rounded-full border-2 border-white dark:border-gray-900 bg-emerald-400"
                                        role="img"
                                        aria-label="Online"
                                    ></span>
                                </div>

                                <!-- Info -->
                                <div class="flex-1 min-w-0">
                                    <div class="flex items-center justify-between gap-2 mb-0.5">
                                        <p class="text-sm font-medium text-gray-900 dark:text-gray-100 truncate">
                                            {{ conv.type === 'group' ? conv.name : (conv.other_user?.name || conv.name) }}
                                        </p>
                                        <span class="flex items-center gap-1.5 flex-shrink-0">
                                            <span class="text-[10px] text-gray-400 dark:text-gray-500 tabular-nums">
                                                {{ formatTime(conv.last_message?.created_at) }}
                                            </span>
                                            <span
                                                v-if="(getUnreadCount(conv.id) || conv.unread_count) > 0"
                                                class="flex items-center justify-center min-w-[18px] h-[18px] px-1.5 rounded-full bg-teal-500 text-white text-[10px] font-bold shadow-sm"
                                            >
                                                {{ (getUnreadCount(conv.id) || conv.unread_count) > 99
                                                    ? '99+'
                                                    : (getUnreadCount(conv.id) || conv.unread_count) }}
                                            </span>
                                        </span>
                                    </div>
                                    <p class="text-xs text-gray-500 dark:text-gray-400 truncate">
                                        <template v-if="conv.type === 'group'">
                                            Group · {{ conv.participant_count }} members
                                        </template>
                                        <template v-else>
                                            {{ truncate(conv.last_message?.message || 'No messages yet') }}
                                        </template>
                                    </p>
                                </div>
                            </button>
                        </li>
                    </ul>
                </div>

                <!-- Footer -->
                <footer class="px-4 py-2 border-t border-gray-100 dark:border-gray-800 bg-gray-50/80 dark:bg-gray-900/60 flex-shrink-0">
                    <p class="text-[11px] text-center text-gray-400 dark:text-gray-500">
                        Press a contact to start chatting
                    </p>
                </footer>
            </div>
        </div>
    </aside>
</template>

<style scoped>
/* Refined scrollbar */
.overflow-y-auto {
    scrollbar-width: thin;
    scrollbar-color: rgb(209 213 219) transparent;
}
.dark .overflow-y-auto {
    scrollbar-color: rgb(75 85 99) transparent;
}
.overflow-y-auto::-webkit-scrollbar {
    width: 5px;
}
.overflow-y-auto::-webkit-scrollbar-track {
    background: transparent;
}
.overflow-y-auto::-webkit-scrollbar-thumb {
    background-color: #d1d5db;
    border-radius: 9999px;
}
.dark .overflow-y-auto::-webkit-scrollbar-thumb {
    background-color: #4b5563;
}

/* Smooth entrance for list items */
ul li {
    animation: fade-slide-in 200ms ease-out both;
}
@keyframes fade-slide-in {
    from {
        opacity: 0;
        transform: translateY(4px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}

/* Respect reduced motion */
@media (prefers-reduced-motion: reduce) {
    ul li,
    .transition-all,
    .animate-pulse {
        animation: none !important;
        transition: none !important;
    }
}
</style>
