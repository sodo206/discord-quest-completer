<template>
    <div>
        <p v-if="isMac" class="mb-3 rounded-lg border border-line-soft bg-surface-2/50 px-3 py-2 text-[0.68rem] leading-relaxed text-muted">
            A small game window opens while playing. Discord on macOS usually only detects apps with a visible window.
        </p>

        <div class="mb-2 flex items-center justify-between gap-2">
            <span class="label !text-[0.6rem]">Executables</span>
            <span v-if="filteredExecutables.length > 0" class="text-[0.64rem] text-faint">
                Pick one to launch
            </span>
        </div>

        <p v-if="usingCrossPlatformFallback" class="mb-2 rounded-lg border border-warning/25 bg-warning/10 px-3 py-2 text-[0.68rem] leading-relaxed text-[#f6d38a]">
            No macOS executable is registered for this game. Using the Windows executable name as a fallback.
        </p>

        <p v-if="filteredExecutables.length === 0" class="rounded-lg border border-dashed border-line bg-surface-2/30 px-3 py-4 text-center text-[0.72rem] leading-relaxed text-muted">
            Discord has not registered any launchable executables for this game,
            or none are available for your platform ({{ currentPlatform }}).
        </p>

        <div v-else class="space-y-2">
            <div v-for="(executable) in filteredExecutables" :key="executable.name"
                class="flex items-center gap-2 rounded-xl border border-line-soft bg-surface-2/40 p-2 transition-colors hover:border-line hover:bg-surface-2/70">
                <span class="shrink-0 rounded-md border border-line-soft bg-surface-3/80 px-1.5 py-0.5 font-mono text-[0.58rem] uppercase tracking-wide text-muted">
                    {{ executable.os }}
                </span>

                <!-- Sections / Breadcrumbs must fade when too long -->
                <div class="relative min-w-0 flex-1 overflow-hidden">
                    <div class="fade-right flex flex-nowrap gap-1 overflow-x-auto scrollbar-none max-w-full pr-4">
                        <span v-for="(section, i) in splitExecutableName(executable)" :key="i"
                            class="whitespace-nowrap rounded-md border border-line-soft bg-surface-3/50 px-1.5 py-0.5 font-mono text-[0.64rem] text-muted">
                            {{ section }}
                        </span>
                    </div>
                </div>

                <button type="button" class="btn shrink-0 !px-3 !py-1 !text-[0.68rem]"
                    :class="gameActions?.isExecutableRunning(executable) ? 'btn-danger' : 'btn-primary'"
                    @click="handleLaunch(executable)">
                    <span class="dot"></span>
                    {{ gameActions?.isExecutableRunning(executable) ? 'Stop' : 'Play' }}
                </button>
            </div>
        </div>
    </div>
</template>

<script setup lang="ts">
import { EXECUTABLE_OS, GameActionsKey, getCurrentOS, isMacOS } from '@/constants/constants';
import { GameActionsProvider, type Game, type GameExecutable } from '@/types/types';
import { path } from '@tauri-apps/api';
import { computed, inject } from 'vue';

const props = defineProps<{
    game: Game
}>();

const emit = defineEmits<{
    play: [{game: Game, executable: GameExecutable}]
    stop: [{game: Game, executable: GameExecutable}]
    install_and_play: [{game: Game, executable: GameExecutable}]
}>();

const gameActions = inject<GameActionsProvider>(GameActionsKey);

function isValidPath(name: string) {
    const illegalChars = ['>', '<', ':', '"', '|', '?', '*'];
    return !illegalChars.some(char => name.includes(char));
}

const validExecutables = computed(() =>
    props.game.executables.filter(executable => isValidPath(executable.name))
);

const currentPlatform = getCurrentOS();

const isMac = isMacOS();

const filteredExecutables = computed(() => {
    const platformMatches = validExecutables.value.filter(
        executable => executable.os === currentPlatform
    );

    if (platformMatches.length > 0) {
        return platformMatches;
    }

    return validExecutables.value;
});

const usingCrossPlatformFallback = computed(() => {
    if (validExecutables.value.length === 0) {
        return false;
    }

    return !validExecutables.value.some(executable => executable.os === currentPlatform);
    // return props.game.executables.filter(executable => {
    //     // Filter for current platform only
    //     return executable.os === currentPlatform && !isValidPath(executable.name);
    // });
});

function splitExecutableName(executable: GameExecutable) {
    const allSections = executable.name.split(/\\|\//);
    
    const last = executable.name.split(/\\|\//).pop();
    // remove file extension if there was none, just return the last section
    const name = last?.split('.').slice(0, -1).join('.') || last;
    return [
        ...allSections.slice(0, -1),
        name,
    ];
}

function getExecutablePath(executable: GameExecutable) {
    const allSections = executable.name.split(/\\|\//);
    const last = executable.name.split(/\\|\//).pop();
    // remove file extension if there was none, just return the last section
    const name = last?.split('.').slice(0, -1).join('.') || last;
    return [
        ...allSections.slice(0, -1)
    ].join(path.sep())
}

function getFilename(executable: GameExecutable) {
    const last = executable.name.split(/\\|\//).pop();
    // remove file extension if there was none, just return the last section
    return last;
}

function handleLaunch(executable: GameExecutable) {
    // Handle the launch logic here
    console.log('Launching game:', props.game);
    if(executable.is_running) {
        emit('stop', {
            game: props.game,
            executable: {
                path: getExecutablePath(executable),
                segments: splitExecutableName(executable).length,
                filename: getFilename(executable),
                ...executable
            },
        });
    } else {
        if (!gameActions?.isGameExecutableInstalled(executable)) {
            emit('install_and_play', {
                game: props.game,
                executable: {
                    path: getExecutablePath(executable),
                    segments: splitExecutableName(executable).length,
                    filename: getFilename(executable),
                    ...executable
                },
            });
        } else {
            emit('play', {
                game: props.game,
                executable: {
                    path: getExecutablePath(executable),
                    segments: splitExecutableName(executable).length,
                    filename: getFilename(executable),
                    ...executable
                },
            });
        }
      
    }
    
}

</script>

<style scoped>
.fade-right {
    -webkit-mask-image: linear-gradient(to right, black 85%, transparent 100%);
    mask-image: linear-gradient(to right, black 85%, transparent 100%);
}

.scrollbar-none {
    scrollbar-width: none;
    -ms-overflow-style: none;
}

.scrollbar-none::-webkit-scrollbar {
    display: none;
}
</style>
