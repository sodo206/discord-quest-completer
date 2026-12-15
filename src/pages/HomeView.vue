<script setup lang="ts">
import { ref, computed, useTemplateRef, shallowRef, provide, nextTick, triggerRef } from 'vue';
// import gameListData from '../assets/gamelist.json';
import { onClickOutside, refDebounced, tryOnMounted } from '@vueuse/core';
import { useFuse } from '@vueuse/integrations/useFuse'
import { invoke } from '@tauri-apps/api/core';
import { randomString } from '@/utils/random-string';
import { GameActionsProvider, GameExecutable, type Game } from '@/types/types';
import IconVerified from '@/components/IconVerified.vue';
import { isEmpty } from 'lodash-es';
import GameExecutables from '@/components/GameExecutables.vue';
import { GameActionsKey } from '@/constants/constants';
import { path } from '@tauri-apps/api';
import { emit } from '@tauri-apps/api/event';
import { useFetchGameList } from '@/composables/fetch-gamelist';
import { UseFuseOptions } from '@vueuse/integrations';
import Fuse from 'fuse.js';
import { useGlobalState } from '@/composables/app-state';
import TimedNotification from '@/components/TimedNotification.vue';

type DialogKey =
    'none' | 
    'rpc_message_1'|
    'no_game_selected';;

// Game list from JSON file
// const gameDB = ref<Game[]>([]);

const {
    gameDB,
    isLoadingBundled,
    isLoadingDiscord,
    isLoadingGH,
    fetchGameList,
    isReadyGH,
    isReadyBundled,
    isReadyDiscord,
    allFetchDone,
} = useFetchGameList()
const { addLog } = useGlobalState();
const shouldShowNotificationContainer = computed(() => {
    return isLoadingGH.value || isLoadingDiscord.value || isLoadingBundled.value ||
           (isReadyGH.value || isReadyDiscord.value || isReadyBundled.value);
});

const dialogRef = useTemplateRef<HTMLDialogElement>('dialogRef');
const searchResultContainerRef = useTemplateRef<HTMLElement>('searchResultContainerRef')
const dialogMessage = ref('');
const isDialogOpen = ref(false);
const dialogKey = ref<DialogKey>('none')
const isConnectedToRPC = ref(false);
const isConnecting = ref(false);

// Search functionality
const searchQuery = shallowRef('');
const debouncedSearchQuery = refDebounced(searchQuery, 300)

const searchResultsIsOpen = ref(false);
const isOnSearchResults = ref(false);

// Game status
const currentlyPlaying = ref<string | null>(null);


onClickOutside(searchResultContainerRef, () => {
    searchResultsIsOpen.value = false;
})

// const searchResults = computed(() => {
//     if (!debouncedSearchQuery.value) return [];
//     const query = debouncedSearchQuery.value.toLowerCase();
//     return gameDB.value.filter(game =>
//         game.name.toLowerCase().includes(query) ||
//         game.aliases?.some(alias => alias.toLowerCase().includes(query))
//     );
// });

const COPYRIGHT_SYMBOL = '\u00A9';
const TRADEMARK_SYMBOL = '\u2122';
const REGISTERED_SYMBOL = '\u00AE';
const ignoredSymbols = [COPYRIGHT_SYMBOL, TRADEMARK_SYMBOL, REGISTERED_SYMBOL];
const ignoredSymbolsRegex = new RegExp(`[${ignoredSymbols.join('')}]`, 'g');
const fuseOptions = computed<UseFuseOptions<Game>>(() => ({
    fuseOptions: {
        // Prioritize name and aliases for searching, then lastly executables
        keys: [
            { name: 'name', weight: 0.7 },
            { name: 'aliases', weight: 0.2 },
            { name: 'executables.name', weight: 0.1 },
        ],
        getFn: (obj: any, path: string[] | string) => {
            const value = Fuse.config.getFn(obj, path);
            return typeof value === "string"
            ? value.replace(ignoredSymbolsRegex, "")
            : value;
        },
        isCaseSensitive: false,
        threshold: 0.5,        
        // A score of 0indicates a perfect match, while a score of 1 indicates a complete mismatch
        includeScore: true,
        includeMatches: false
    },
    resultLimit: 12,
    matchAllWhenSearchEmpty: false,
}));

const { results: searchResults } = useFuse(debouncedSearchQuery, gameDB, fuseOptions)

// Selected games list
const gameList = ref<Game[]>([]);
// const selectedGame = ref<Game | null>(null);
const selectedGameId = ref<string | null | undefined>(null);

const selectedGame = computed(() => {
    if (!selectedGameId.value) return null;
    const found = gameList.value.find(g => g.uid === selectedGameId.value);
    console.log('selectedGame computed - selectedGameId:', selectedGameId.value, 'found:', found);
    return found || null;
});

const runningCount = computed(() => gameList.value.filter(game => game.is_running).length);

function closeSearchResults() {
    searchResultsIsOpen.value = false;
}
function openSearchResults() {
    searchResultsIsOpen.value = true;
}

// Function to add a game to the selected list
function addGameToList(game: Game) {
    if (!gameList.value.some(g => g.id === game.id)) {
        gameList.value.push({
            uid: randomString(),
            ...game
        });
    }

    closeSearchResults();
}

const forceRerenderKey = ref(0); 
// Function to remove a game from the selected list
function removeGameFromList(game: Game) {
    const gameId = game.uid;
    gameList.value = gameList.value.filter(game => game.uid !== gameId);
    if (selectedGame.value?.uid === gameId) { 
        // selectedGame.value = null;
        selectedGameId.value = null;
        forceRerenderKey.value++; 
    }
}

function selectGame(game: Game) {
    // selectedGame.value = game;
    selectedGameId.value = game?.uid;
    searchResultsIsOpen.value = false;
}

function canCreateDummyGame(game: Game | null) {
    if (!game) {
        return false;
    }
    // we can only create a dummy game if the game is not installed or game is not running
    return !game.is_installed
}

function canPlayGame(game: Game | null) {
    if (!game) {
        return false;
    }
    // we can only play a game if the game is installed and not running
    return (game.is_installed && !game.is_running) ?? false;
}

function isExecutableRunning(executable: GameExecutable) {
    // Check if the executable is running
    return executable.is_running ?? false;
}
function isGameExecutableInstalled(executable: GameExecutable) {
    // Check if the executable is installed
    return executable.is_installed ?? false;
}

function isGameInstalled(game: Game | null) {
    if (!game) {
        return false;
    }
    // we can only play a game if the game is installed and not running
    return game.is_installed ?? false;
}


// Create a dummy game
async function createDummyGame(game: Game | null, executable: GameExecutable) {
    if (!game) {
        return;
    }
    const gameUid = game.uid;
    const gameToInstall = gameList.value.find(g => g.uid === gameUid);
    const executableItem = gameToInstall?.executables.find(exe => exe.name === executable.name);
    if (gameToInstall && executableItem) {
        const payload =  { 
            path: executable.path,
            executable_name: executable.filename,
            path_len: executable.segments,
            app_id: Number(gameToInstall.id),
            display_name: gameToInstall.name,
        }
        console.log(payload);
        const result = await invoke('create_fake_game', payload)
        console.log('Game created:', result);
        gameToInstall.is_installed = true;
        executableItem.is_installed = true;
        return true;
    }
}


async function installAndPlay({game, executable}: {game: Game, executable: GameExecutable}) {
    if (!game) {
        return;
    }
    const gameCreated = await createDummyGame(game, executable);
    if (gameCreated) {
        playGame({game, executable});
    } else {
        console.error('Failed to create game');
        addLog('error', 'Failed to create game');
    }
}
// Play game function
async function playGame({game, executable}: {game: Game, executable: GameExecutable}) {
    if (!game) {
        return;
    }
    const gameUid = game.uid;
    try {
        console.log(`Playing game: ${gameUid}`);
        addLog('info', `Playing game: ${game.name}`);
        addLog('info', `Executable: ${executable.name}`);
        currentlyPlaying.value = game.id;
        // find the game in the list
        const gameToPlay = gameList.value.find(g => g.uid === gameUid);
        const executableItem = gameToPlay?.executables.find(exe => exe.name === executable.name);
        if (gameToPlay && executableItem) {
            const payload =  { 
                name: game.name,
                path: executable.path,
                executable_name: executable.filename,
                path_len: executable.segments,
                app_id: Number(gameToPlay.id),
                exec_path: path.join(executable.path!, executable.filename!),
            } 
            await invoke('run_background_process', payload);
            gameToPlay.is_running = true;
            executableItem.is_running = true; 
        }
        // In a real app, this would invoke a Tauri command to launch the game
       
    } catch (error) {
        console.error('Failed to launch game:', error);
    }
}

// Stop playing
async function stopPlaying({game, executable}: {game: Game, executable: GameExecutable}) {
    if (!game) {
        return;
    }
    console.log('Stopped playing game');
    const gameUid = game.uid;
    
    currentlyPlaying.value = null;

    const gameToPlay = gameList.value.find(g => g.uid === gameUid);
    const executableItem = gameToPlay?.executables.find(exe => exe.name === executable.name);
    if (gameToPlay && executableItem) {
        try {
            await invoke('stop_process', {
                exec_name: executable.filename!
            })
            addLog('info', `Stopped game process: ${game.name}`);
            addLog('info', `Stopped Executable: ${executable.name}`);
        } catch (error) {
            console.error('Failed to stop game process:', error);
            const errorMessage = (error instanceof Error) ? error.message : String(error);
            addLog('error', 'Failed to stop game process' + errorMessage);
            // Even if stopping fails, we still update the state
            gameToPlay.is_running = false;
            executableItem.is_running = false;
        } finally {
            gameToPlay.is_running = false;
            executableItem.is_running = false;
        }
    }
}

function getExecutables(game: Game) {
    return game.executables.map(exe => exe.name)
}

async function handleTestRPC(game: Game | null) {
    let state = isConnectedToRPC.value ? 'disconnect' : 'connect';

    console.log('Testing RPC for game:', game);
    if (!game && state === 'connect') {
        showDialog('no_game_selected');
        return;
    }
    if (state === 'disconnect' || isConnecting.value) {
        // await invoke('connect_to_discord_rpc_2', { app_id: "0", discord_state: "disconnect" })
        // invoke('connect_to_discord_rpc_3', {
        //     activity_json: JSON.stringify({
        //         app_id: selectedGame.value?.id
        //     }),
        //     action: 'disconnect',
        // })
        emit('event_disconnect');
        
        isConnectedToRPC.value = false;
        game!.is_running = false;
        currentlyPlaying.value = null;
        isConnecting.value = false;
        return;
    }
    showDialog('rpc_message_1');
}

async function continueRPCRisk(game: Game | null) {
    if (!game) {
        return;
    }
    const gameUid = game.uid;
    const gameToTest = gameList.value.find(g => g.uid === gameUid);
    if (gameToTest) {
        console.log('Testing RPC for game:', gameToTest);
        isConnecting.value = true;
        // invoke('connect_to_discord_rpc_2', { app_id: gameToTest.id, discord_state: "connect" })
        invoke('connect_to_discord_rpc_3', {
            activity_json: JSON.stringify({
                app_id: gameToTest.id,
            }),
            action: 'connect',
        })
        .then(() => {
            isConnectedToRPC.value = true;
            gameToTest.is_running = true;
            currentlyPlaying.value = gameToTest.id;
            isConnecting.value = false;
        })

        hideDialog();
    }
}

function handleSearchBlur() {
    setTimeout(() => {
        if (!isOnSearchResults.value) {
            searchResultsIsOpen.value = false;
        }
    }, 200);
}

function showDialog(message: DialogKey) {
    isDialogOpen.value = true;
    dialogMessage.value = message;
    dialogKey.value = message;
    if(!isEmpty(message)) {
        dialogRef.value?.showModal();
    }
}

function hideDialog() {
    dialogRef.value?.close(); 
    dialogMessage.value = '';
    isDialogOpen.value = false;
}


provide<GameActionsProvider>(GameActionsKey, {
    canPlayGame,
    isGameInstalled,
    isExecutableRunning,
    isGameExecutableInstalled,
});
</script>

<template>
    <div class="relative">
        <!-- Center dialog -->
        <dialog id="dialog" ref="dialogRef"
            class="dialogStyle m-auto w-[min(92vw,30rem)] rounded-2xl border border-line bg-surface p-0 text-ink shadow-2xl shadow-black/70">
            <div class="p-6">
                <div class="flex items-start gap-3">
                    <div class="grid h-10 w-10 shrink-0 place-items-center rounded-xl border border-warning/25 bg-warning/10 text-warning">
                        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"
                            stroke-linecap="round" stroke-linejoin="round" class="h-5 w-5" aria-hidden="true">
                            <path d="M12 9v4m0 4h.01M10.3 3.86 1.82 18a2 2 0 0 0 1.71 3h16.94a2 2 0 0 0 1.71-3L13.7 3.86a2 2 0 0 0-3.4 0Z" />
                        </svg>
                    </div>
                    <div class="min-w-0">
                        <h3 class="text-base font-semibold text-ink">
                            {{ dialogKey === 'rpc_message_1' ? 'Experimental feature' : 'Heads up' }}
                        </h3>
                        <p class="mt-0.5 text-xs text-faint">
                            {{ dialogKey === 'rpc_message_1'
                                ? 'Read this before connecting to the Discord gateway.'
                                : 'You need to pick a game first.' }}
                        </p>
                    </div>
                </div>

                <div class="mt-4 space-y-2.5 text-sm leading-relaxed text-muted">
                    <template v-if="dialogKey === 'rpc_message_1'">
                        <p>This is only a feature in development.</p>
                        <p>
                            It works, but it tricks Discord into thinking you are playing a game by sending an RPC
                            using an actual game ID instead of letting Discord detect a running game.
                        </p>
                        <p class="rounded-lg border border-danger/25 bg-danger/10 px-3 py-2 text-[0.8rem] text-[#ffc2ca]">
                            This may flag your account as suspicious for self-botting.
                        </p>
                    </template>

                    <template v-else-if="dialogKey === 'no_game_selected'">
                        <p>No game selected. Please select a game from your list first.</p>
                    </template>
                </div>

                <div class="mt-6 flex justify-end gap-2">
                    <button type="button" class="btn btn-ghost" @click="hideDialog()">
                        {{ dialogKey === 'rpc_message_1' ? 'Cancel' : 'OK' }}
                    </button>
                    <button v-if="dialogKey === 'rpc_message_1'" type="button" class="btn btn-primary"
                        @click="continueRPCRisk(selectedGame)">
                        Accept risk &amp; continue
                    </button>
                </div>
            </div>
        </dialog>

        <!-- Game list fetch status -->
        <div class="fixed bottom-20 right-6 z-40 w-80 space-y-2" v-if="shouldShowNotificationContainer && !allFetchDone">
            <div class="panel-soft space-y-2 p-3 text-[0.72rem] text-muted shadow-xl shadow-black/50">
                <div class="label !text-[0.6rem]">Syncing game list</div>

                <div class="flex items-center gap-2">
                    <span v-if="isLoadingGH" class="dot animate-pulse-soft text-accent"></span>
                    <span v-else class="dot text-success"></span>
                    <Transition enter-active-class="transition-opacity duration-300" leave-active-class="transition-opacity duration-300"
                        enter-from-class="opacity-0" leave-to-class="opacity-0">
                        <span v-if="isLoadingGH">Fetching from GitHub mirror...</span>
                    </Transition>
                    <TimedNotification :is-ready="isReadyGH" :duration="1500" container-class="text-success">
                        Mirror fetched
                    </TimedNotification>
                </div>

                <div class="flex items-center gap-2">
                    <span v-if="isLoadingDiscord" class="dot animate-pulse-soft text-accent"></span>
                    <span v-else class="dot text-faint"></span>
                    <Transition enter-active-class="transition-opacity duration-300" leave-active-class="transition-opacity duration-300"
                        enter-from-class="opacity-0" leave-to-class="opacity-0">
                        <span v-if="isLoadingDiscord">Fetching from Discord...</span>
                    </Transition>
                    <TimedNotification :is-ready="isReadyDiscord" :duration="1500" container-class="text-success">
                        Discord fetched
                    </TimedNotification>
                </div>

                <div class="flex items-center gap-2">
                    <span v-if="isLoadingBundled" class="dot animate-pulse-soft text-accent"></span>
                    <span v-else class="dot text-faint"></span>
                    <Transition enter-active-class="transition-opacity duration-300" leave-active-class="transition-opacity duration-300"
                        enter-from-class="opacity-0" leave-to-class="opacity-0">
                        <span v-if="isLoadingBundled">Loading bundled list...</span>
                    </Transition>
                    <TimedNotification :is-ready="isReadyBundled" :duration="1500" container-class="text-success">
                        Bundle loaded
                    </TimedNotification>
                </div>
            </div>
        </div>

        <!-- Hero -->
        <section class="mb-8 flex flex-wrap items-end justify-between gap-6">
            <div class="max-w-xl">
                <span class="chip border-accent/30 bg-accent/10 text-[#c3b9ff]">
                    <span class="dot text-success"></span>
                    Discord verified library
                </span>
                <h2 class="mt-4 text-[2.05rem] font-semibold leading-[1.08] tracking-tight sm:text-[2.5rem]">
                    Complete quests.<br />
                    <span class="text-gradient">Skip the downloads.</span>
                </h2>
                <p class="mt-3 max-w-lg text-sm leading-relaxed text-muted">
                    Launch lightweight stand-ins for verified games, keep Discord's presence happy
                    and finish quests without installing gigabytes of game files.
                </p>
            </div>

            <div class="flex flex-wrap gap-3">
                <div class="stat">
                    <div class="stat-value">{{ gameDB.length.toLocaleString() }}</div>
                    <div class="stat-label">Games</div>
                </div>
                <div class="stat">
                    <div class="stat-value">{{ gameList.length }}</div>
                    <div class="stat-label">In list</div>
                </div>
                <div class="stat">
                    <div class="stat-value" :class="runningCount > 0 ? 'text-success' : 'text-muted'">{{ runningCount }}</div>
                    <div class="stat-label">Running</div>
                </div>
            </div>
        </section>

        <!-- Search Bar -->
        <section class="mb-7">
            <div class="relative" ref="searchResultContainerRef">
                <div class="relative">
                    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"
                        stroke-linejoin="round" aria-hidden="true"
                        class="pointer-events-none absolute left-4 top-1/2 h-4 w-4 -translate-y-1/2 text-faint">
                        <circle cx="11" cy="11" r="7" />
                        <path d="m20 20-3.2-3.2" />
                    </svg>
                    <input v-model="searchQuery" type="text" placeholder="Search Discord verified games..."
                        class="field pl-11 pr-[9.5rem]"
                        @focus="openSearchResults" @blur="handleSearchBlur" />

                    <div class="absolute right-2 top-1/2 flex -translate-y-1/2 items-center gap-2">
                        <span class="hidden text-[0.65rem] text-faint lg:block">fuzzy search</span>
                        <button type="button" @click="fetchGameList()"
                            class="btn btn-ghost !px-3 !py-1.5 !text-[0.7rem]">
                            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"
                                stroke-linecap="round" stroke-linejoin="round" class="h-3.5 w-3.5" aria-hidden="true">
                                <path d="M21 12a9 9 0 1 1-2.64-6.36" />
                                <path d="M21 3v6h-6" />
                            </svg>
                            Refetch
                        </button>
                    </div>
                </div>

                <div v-if="searchResultsIsOpen" @click="isOnSearchResults = true"
                    class="panel absolute z-50 mt-2 max-h-[22rem] w-full overflow-y-auto !rounded-xl p-0 shadow-2xl shadow-black/60">
                    <template v-if="searchResults.length > 0">
                        <div v-for="result in searchResults" :key="result.item.id"
                            class="flex items-center gap-3 border-b border-line-soft px-4 py-3 last:border-b-0 hover:bg-white/[0.03]">
                            <div class="min-w-0 flex-1">
                                <div class="flex items-center gap-1.5">
                                    <span class="truncate text-sm font-semibold text-ink">{{ result.item.name }}</span>
                                    <IconVerified class="h-3.5 w-3.5 shrink-0 text-accent" />
                                </div>
                                <div class="mt-0.5 font-mono text-[0.66rem] text-faint">ID {{ result.item.id }}</div>
                                <div class="mt-1.5 flex flex-wrap gap-1">
                                    <span v-for="exe in result.item.executables.slice(0, 4)" :key="exe.name"
                                        class="rounded-md border border-line-soft bg-surface-3/60 px-1.5 py-0.5 font-mono text-[0.62rem] text-muted">
                                        {{ exe.name }}
                                    </span>
                                    <span v-if="result.item.executables.length > 4"
                                        class="rounded-md border border-line-soft bg-surface-3/60 px-1.5 py-0.5 font-mono text-[0.62rem] text-faint">
                                        +{{ result.item.executables.length - 4 }}
                                    </span>
                                </div>
                            </div>
                            <button type="button" @click="addGameToList(result.item)"
                                class="btn btn-primary !px-3 !py-1.5 !text-[0.7rem]">
                                Add
                            </button>
                        </div>
                    </template>

                    <div v-else class="flex items-start gap-3 px-4 py-5 text-sm text-muted">
                        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"
                            stroke-linecap="round" stroke-linejoin="round" class="mt-0.5 h-4 w-4 shrink-0 text-faint"
                            aria-hidden="true">
                            <circle cx="12" cy="12" r="9" />
                            <path d="M12 8h.01M11 12h1v4h1" />
                        </svg>
                        <p>
                            Start typing a game name to search the Discord verified library.<br />
                            Press <span class="font-semibold text-ink">Add</span> to keep it in your list.
                        </p>
                    </div>
                </div>
            </div>
        </section>

        <!-- Two-Column Layout -->
        <div class="grid grid-cols-1 gap-6 lg:grid-cols-12">
            <!-- Left Column: Selected Games -->
            <section class="panel p-5 lg:col-span-7">
                <div class="mb-4 flex items-center justify-between gap-3">
                    <div class="flex items-center gap-2">
                        <h2 class="text-sm font-semibold tracking-tight text-ink">Your games</h2>
                        <span class="chip !py-0.5 !text-[0.62rem]">{{ gameList.length }}</span>
                    </div>
                    <span v-if="gameList.length > 0" class="text-[0.68rem] text-faint">Click a game to configure it</span>
                </div>

                <div v-if="gameList.length === 0"
                    class="flex flex-col items-center justify-center gap-3 rounded-xl border border-dashed border-line bg-surface-2/30 px-6 py-12 text-center">
                    <div class="grid h-12 w-12 place-items-center rounded-2xl border border-line bg-surface-2 text-faint">
                        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6"
                            stroke-linecap="round" stroke-linejoin="round" class="h-6 w-6" aria-hidden="true">
                            <path d="M6 11h4m-2-2v4m9-1h.01M18.5 8.5h.01" />
                            <path d="M7.5 18h9a5 5 0 0 0 4.9-4l.5-4a3 3 0 0 0-5.2-2.3L15 9.5H9L7.3 7.7A3 3 0 0 0 2.1 10l.5 4a5 5 0 0 0 4.9 4Z" />
                        </svg>
                    </div>
                    <div>
                        <p class="text-sm font-medium text-ink">No games yet</p>
                        <p class="mt-1 text-xs text-muted">Search above and add a verified game to get started.</p>
                    </div>
                </div>

                <div v-else class="space-y-2.5">
                    <div v-for="game in gameList" :key="game.id" role="button" tabindex="0"
                        class="group flex w-full items-center gap-3 rounded-xl border p-3 text-left transition-all duration-150"
                        :class="selectedGame?.uid === game.uid
                            ? 'border-accent/60 bg-accent/[0.08] ring-glow'
                            : 'border-line-soft bg-surface-2/40 hover:border-line hover:bg-surface-2'"
                        @click="selectGame(game)" @keydown.enter="selectGame(game)">
                        <div class="grid h-9 w-9 shrink-0 place-items-center rounded-lg border border-white/5 bg-gradient-to-br from-accent/25 to-accent-2/10 text-[#b9b0ff]">
                            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7"
                                stroke-linecap="round" stroke-linejoin="round" class="h-4.5 w-4.5" aria-hidden="true">
                                <path d="M6 11h4m-2-2v4m9-1h.01M18.5 8.5h.01" />
                                <path d="M7.5 18h9a5 5 0 0 0 4.9-4l.5-4a3 3 0 0 0-5.2-2.3L15 9.5H9L7.3 7.7A3 3 0 0 0 2.1 10l.5 4a5 5 0 0 0 4.9 4Z" />
                            </svg>
                        </div>

                        <div class="min-w-0 flex-1">
                            <div class="flex items-center gap-1.5">
                                <span class="truncate text-sm font-semibold text-ink">{{ game.name }}</span>
                                <IconVerified class="h-3.5 w-3.5 shrink-0 text-accent" />
                            </div>
                            <div class="mt-0.5 flex flex-wrap items-center gap-2 text-[0.66rem] text-faint">
                                <span class="font-mono">ID {{ game.id }}</span>
                                <span v-if="game.is_running" class="inline-flex items-center gap-1 text-success">
                                    <span class="dot"></span> running
                                </span>
                                <span v-else-if="game.is_installed" class="inline-flex items-center gap-1 text-muted">
                                    <span class="dot"></span> installed
                                </span>
                            </div>
                        </div>

                        <button v-if="!game.is_running" type="button" @click.stop="removeGameFromList(game)"
                            class="btn btn-danger !px-2.5 !py-1 !text-[0.66rem] opacity-0 transition-opacity focus:opacity-100 group-hover:opacity-100"
                            title="Remove game from list">
                            Remove
                        </button>
                    </div>
                </div>
            </section>

            <!-- Right Column: Game Actions -->
            <aside class="space-y-5 self-start lg:sticky lg:top-2 lg:col-span-5">
                <section class="panel p-5" :key="forceRerenderKey">
                    <div class="mb-4 flex items-center justify-between">
                        <h2 class="text-sm font-semibold tracking-tight text-ink">Game actions</h2>
                        <span class="chip !py-0.5 !text-[0.62rem]">
                            <span class="dot" :class="isConnectedToRPC ? 'text-success' : 'text-faint'"></span>
                            {{ isConnectedToRPC ? 'RPC connected' : 'RPC idle' }}
                        </span>
                    </div>

                    <div v-if="!selectedGame" class="rounded-xl border border-dashed border-line bg-surface-2/30 px-4 py-6 text-center text-xs text-muted">
                        Select a game from the list to launch executables and manage its presence.
                    </div>

                    <template v-else>
                        <div class="rounded-xl border border-line-soft bg-surface-2/50 p-3.5">
                            <div class="flex items-start justify-between gap-3">
                                <div class="min-w-0">
                                    <div class="flex items-center gap-1.5">
                                        <h3 class="truncate text-base font-semibold text-ink">{{ selectedGame.name }}</h3>
                                        <IconVerified class="h-4 w-4 shrink-0 text-accent" />
                                    </div>
                                    <div class="mt-1 font-mono text-[0.66rem] text-faint">App ID {{ selectedGame.id }}</div>
                                </div>
                                <span class="chip shrink-0" :class="selectedGame.is_running ? 'border-success/30 bg-success/10 text-success' : ''">
                                    <span class="dot"></span>
                                    {{ selectedGame.is_running ? 'Running' : (selectedGame.is_installed ? 'Installed' : 'Not installed') }}
                                </span>
                            </div>

                            <div v-if="selectedGame.aliases && selectedGame.aliases.length > 0" class="mt-3 flex flex-wrap gap-1.5">
                                <span v-for="alias in selectedGame.aliases" :key="alias"
                                    class="rounded-md border border-line-soft bg-surface-3/60 px-1.5 py-0.5 font-mono text-[0.62rem] text-muted">
                                    {{ alias }}
                                </span>
                            </div>
                        </div>

                        <button type="button" @click="handleTestRPC(selectedGame)"
                            class="btn mt-3 w-full"
                            :class="isConnectedToRPC ? 'btn-danger' : 'btn-ghost'">
                            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"
                                stroke-linecap="round" stroke-linejoin="round" class="h-4 w-4" aria-hidden="true">
                                <path d="M8 12h8m-3-3 3 3-3 3" />
                                <circle cx="12" cy="12" r="9" />
                            </svg>
                            {{ isConnecting || isConnectedToRPC ? 'Disconnect from Discord Gateway' : 'Test Rich Presence' }}
                        </button>

                        <div class="my-4 h-px bg-line/70"></div>

                        <GameExecutables :game="selectedGame"
                            @play="playGame"
                            @stop="stopPlaying"
                            @install_and_play="installAndPlay"
                        />
                    </template>

                    <div class="my-4 h-px bg-line/70"></div>

                    <div class="rounded-xl border border-line-soft bg-surface-2/40 p-3.5">
                        <div class="mb-1.5 flex items-center gap-2">
                            <span class="label !text-[0.6rem]">Status</span>
                            <span v-if="currentlyPlaying" class="inline-flex items-center gap-1 text-[0.66rem] font-semibold text-success">
                                <span class="dot animate-pulse-soft"></span> live
                            </span>
                        </div>
                        <p class="text-[0.72rem] leading-relaxed text-faint">
                            Check Discord to confirm it shows you are playing a game.
                        </p>
                        <p v-if="currentlyPlaying" class="mt-2 text-sm text-muted">
                            Currently playing:
                            <span class="font-semibold text-success">{{ gameList.find(g => g.id === currentlyPlaying)?.name }}</span>
                        </p>
                        <p v-else class="mt-2 text-sm text-muted">Not playing any game</p>
                    </div>
                </section>
            </aside>
        </div>
    </div>
</template>

<style scoped>
.dialogStyle::backdrop {
    background: rgba(3, 6, 12, 0.72);
    backdrop-filter: blur(8px);
}

.dialogStyle[open] {
    animation: dialog-in 180ms ease-out;
}

@keyframes dialog-in {
    from {
        opacity: 0;
        transform: translateY(8px) scale(0.98);
    }
    to {
        opacity: 1;
        transform: translateY(0) scale(1);
    }
}
</style>
