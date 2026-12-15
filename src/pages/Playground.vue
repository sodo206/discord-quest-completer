<template>
    <div class="space-y-6">
        <section class="panel p-5">
            <div class="flex flex-wrap items-start justify-between gap-4">
                <div>
                    <span class="chip border-accent/30 bg-accent/10 text-[#c3b9ff]">
                        <span class="dot text-accent"></span>
                        Developer sandbox
                    </span>
                    <h2 class="mt-3 text-xl font-semibold tracking-tight text-ink">Playground</h2>
                    <p class="mt-1.5 max-w-lg text-sm leading-relaxed text-muted">
                        Poke the Discord RPC bridge with a hardcoded activity and watch what happens
                        in the live console below.
                    </p>
                </div>

                <button type="button" class="btn" :class="isConnected ? 'btn-danger' : 'btn-primary'"
                    @click="discordTest">
                    <span class="dot"></span>
                    {{ isConnected ? 'Disconnect' : 'Connect to Discord' }}
                </button>
            </div>

            <div class="mt-5 grid grid-cols-1 gap-3 sm:grid-cols-3">
                <div class="panel-soft p-3">
                    <div class="stat-label">Transport</div>
                    <div class="mt-1 text-sm font-semibold text-ink">IPC / RPC</div>
                </div>
                <div class="panel-soft p-3">
                    <div class="stat-label">App ID</div>
                    <div class="mt-1 font-mono text-sm font-semibold text-ink">1361728268088381706</div>
                </div>
                <div class="panel-soft p-3">
                    <div class="stat-label">State</div>
                    <div class="mt-1 flex items-center gap-1.5 text-sm font-semibold"
                        :class="isConnected ? 'text-success' : 'text-muted'">
                        <span class="dot" :class="isConnected ? 'animate-pulse-soft' : ''"></span>
                        {{ isConnected ? 'Connected' : 'Disconnected' }}
                    </div>
                </div>
            </div>
        </section>

        <!-- Logs Section -->
        <section class="panel overflow-hidden">
            <div class="flex items-center justify-between gap-3 border-b border-line/70 bg-surface-2/50 px-4 py-2.5">
                <div class="flex items-center gap-2">
                    <span class="h-2.5 w-2.5 rounded-full bg-danger/80"></span>
                    <span class="h-2.5 w-2.5 rounded-full bg-warning/80"></span>
                    <span class="h-2.5 w-2.5 rounded-full bg-success/80"></span>
                    <span class="ml-2 font-mono text-[0.7rem] text-faint">activity.log</span>
                </div>
                <div class="flex items-center gap-2">
                    <span class="chip !py-0.5 !text-[0.6rem]">{{ logs.length }} entries</span>
                    <button type="button"
                        class="btn btn-ghost !px-2.5 !py-1 !text-[0.66rem]"
                        @click="clearLogs">Clear</button>
                </div>
            </div>

            <div class="max-h-[24rem] min-h-[12rem] overflow-y-auto bg-void/60 p-4 font-mono text-[0.72rem] leading-relaxed">
                <div v-if="logs.length === 0" class="flex h-full min-h-[9rem] flex-col items-center justify-center gap-1 text-center">
                    <span class="text-faint">// no output yet</span>
                    <span class="text-[0.66rem] text-faint/70">Connect to Discord to see activity here.</span>
                </div>
                <ul v-else class="space-y-1">
                    <li v-for="(log, index) in logs" :key="index" class="flex gap-2">
                        <span class="shrink-0 text-faint">[{{ new Date(log.timestamp).toLocaleTimeString() }}]</span>
                        <span class="shrink-0 font-semibold" :class="{
                            'text-[#7aa2ff]': log.type === 'info',
                            'text-[#ff8fa3]': log.type === 'error',
                            'text-[#f6d38a]': log.type === 'warning',
                            'text-[#7ee7c0]': log.type === 'debug'
                        }">
                            {{ log.type.toUpperCase() }}
                        </span>
                        <span class="min-w-0 break-words text-muted">{{ log.message }}</span>
                    </li>
                </ul>
            </div>
        </section>
    </div>
</template>

<script setup lang="ts">
import { onMounted, ref } from 'vue';
import { invoke } from '@tauri-apps/api/core';
import { emit } from '@tauri-apps/api/event';
import { useGlobalState } from '@/composables/app-state';

const ActivityKind = {
    Playing: 0,
    Listening: 2,
    Watching: 3,
    Competing: 5
} as const;

const isConnected = ref(false);

const { logs, addLog, clearLogs } = useGlobalState();

function discordTest() {

    const appIdCode = '1361728268088381706';

    if (isConnected.value) {
        console.log('Disconnecting from Discord');
        emit('event_disconnect');
        isConnected.value = false;
        return;
    }

    invoke('connect_to_discord_rpc_3', {
        activity_json: JSON.stringify({
            app_id: appIdCode,
            details: 'Jhabol',
            // details: 'xmonad -> dwm -> spectrwm -> i3 -> bspwm -> qtile -> hyrpland -> xfce -> gnome -> sway',
            state: "/jhabol",
            activity_kind: ActivityKind.Watching,
            timestamp: createAgoTimestamp('1h 30m')
        }),
        action: 'connect',
    });
    isConnected.value = true;
}

// function to create timestamp behind current time.
// example: input is `4h 30m` means timestamp should start from 4 hours and 30 minutes behind current time.
function createAgoTimestamp(input: string) {
    const time = input.split(' ');
    let hours = 0;
    let minutes = 0;

    for (let i = 0; i < time.length; i++) {
        if (time[i].includes('h')) {
            hours = parseInt(time[i]);
        } else if (time[i].includes('m')) {
            minutes = parseInt(time[i]);
        }
    }

    const date = new Date();
    date.setHours(date.getHours() - hours);
    date.setMinutes(date.getMinutes() - minutes);

    return Math.floor(date.getTime() / 1000);
}


onMounted(() => {

})

</script>

<style scoped></style>
