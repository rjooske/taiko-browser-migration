<script lang="ts">
  import songsNew from "$lib/songs-new.json";
  import songsJsonOld from "$lib/songs.json";

  type ResultV1 = {
    version: undefined;
    score: number;
    good: number;
    ok: number;
    badOrMiss: number;
    roll: number;
    tjaPath: string;
    difficulty: number;
  };

  type ResultV2 = {
    version: 2;
    score: number;
    good: number;
    ok: number;
    badOrMiss: number;
    roll: number;
    cleared: boolean;
    tjaPath: string;
    difficulty: number;
  };

  type Storage = [string, ResultV1 | ResultV2][];

  type SongsJsonChart = { difficulty: number; level: number };
  type SongsJsonEntry = { title: string; charts: SongsJsonChart[] };
  type SongsJson = Record<string, SongsJsonEntry>;

  type NewSongEntry = {
    tjaPath: string;
    audioPath: string;
    title: string;
    subtitle?: string;
    charts: SongsJsonChart[];
  };

  const songsOld: SongsJson = songsJsonOld;
  const songsNewData: NewSongEntry[] = songsNew;

  let storageOldInput = $state("");
  let favoritesInput = $state("");
  let results: {
    id: number;
    key: string;
    dirname: string;
    difficulty: string;
    oldTitle: string;
    result: ResultV1 | ResultV2 | undefined;
    candidates: {
      tjaPath: string;
      title: string;
      subtitle?: string;
      distance: number;
    }[];
    isFavorite?: boolean;
  }[] = $state([]);

  function levenshtein(a: string, b: string): number {
    const arrA = Array.from(a);
    const arrB = Array.from(b);
    const m = arrA.length;
    const n = arrB.length;

    if (m === 0) return n;
    if (n === 0) return m;

    let prev = Array.from({ length: n + 1 }, (_, i) => i);
    let curr = new Array(n + 1);

    for (let i = 1; i <= m; i++) {
      curr[0] = i;
      for (let j = 1; j <= n; j++) {
        if (arrA[i - 1] === arrB[j - 1]) {
          curr[j] = prev[j - 1];
        } else {
          curr[j] = 1 + Math.min(prev[j - 1], prev[j], curr[j - 1]);
        }
      }
      [prev, curr] = [curr, prev];
    }
    return prev[n];
  }

  function getTitleFromOldDirname(dirname: string): string {
    return songsOld[dirname]?.title ?? dirname;
  }

  function findClosestTitles(
    query: string,
    count: number = 3,
  ): { tjaPath: string; title: string; subtitle?: string; distance: number }[] {
    const scored = songsNewData.map((song) => ({
      tjaPath: song.tjaPath,
      title: song.title,
      subtitle: song.subtitle,
      distance: levenshtein(query.toLowerCase(), song.title.toLowerCase()),
    }));
    scored.sort((a, b) => a.distance - b.distance);
    return scored.slice(0, count);
  }

  let selectedTjaPaths: Record<number, string> = $state({});
  let discarded: Record<number, boolean> = $state({});
  let customSearches: Record<number, string> = $state({});
  let processing = $state(false);
  let showOnlyUnprocessed = $state(false);
  let candidateCount = $state(5);

  function migrate() {
    processing = true;
    setTimeout(() => {
      try {
        const storageData: Storage = storageOldInput
          ? JSON.parse(storageOldInput)
          : [];
        const favoritesData: string[] = favoritesInput
          ? JSON.parse(favoritesInput)
          : [];

        const processed: typeof results = [];
        selectedTjaPaths = {};
        discarded = {};
        customSearches = {};

        for (const [key, result] of storageData) {
          const [dirname, difficulty] = key.split("/");
          const oldTitle = getTitleFromOldDirname(dirname);
          const candidates = findClosestTitles(oldTitle, candidateCount);

          const item = {
            id: processed.length,
            key,
            dirname,
            difficulty,
            oldTitle,
            result,
            candidates,
          };
          processed.push(item);

          const perfectMatches = candidates.filter((c) => c.distance === 0);
          if (perfectMatches.length === 1) {
            selectedTjaPaths[item.id] = perfectMatches[0].tjaPath;
          }
        }

        for (const fav of favoritesData) {
          const [dirname, difficulty] = fav.includes("/")
            ? fav.split("/")
            : [fav, ""];
          const oldTitle = getTitleFromOldDirname(dirname);
          const candidates = findClosestTitles(oldTitle, candidateCount);

          const item = {
            id: processed.length,
            key: fav,
            dirname,
            difficulty,
            oldTitle,
            result: undefined,
            candidates,
            isFavorite: true,
          };
          processed.push(item);

          const perfectMatches = candidates.filter((c) => c.distance === 0);
          if (perfectMatches.length === 1) {
            selectedTjaPaths[item.id] = perfectMatches[0].tjaPath;
          }
        }

        results = processed;
      } catch (e) {
        console.error("解析エラー:", e);
      } finally {
        processing = false;
      }
    }, 50);
  }

  function searchCandidates(idx: number) {
    const query = customSearches[idx] || results[idx].oldTitle;
    const candidates = findClosestTitles(query, candidateCount);
    results[idx].candidates = candidates;
  }

  function generateOutput(): string {
    const favorites: string[] = [];
    const convertedResults: any[] = [];

    for (const r of results) {
      if (discarded[r.id]) continue;
      const tjaPath = customSearches[r.id] || selectedTjaPaths[r.id];
      if (!tjaPath) continue;

      if (r.isFavorite) {
        favorites.push(tjaPath);
      } else if (r.result) {
        if (r.result.version === 2) {
          const res = r.result as ResultV2;
          convertedResults.push({
            score: res.score,
            good: res.good,
            ok: res.ok,
            badOrMiss: res.badOrMiss,
            roll: res.roll,
            version: 2,
            cleared: res.cleared,
            tjaPath,
            difficulty: parseInt(r.difficulty),
          });
        } else {
          convertedResults.push({
            ...r.result,
            version: 1,
            tjaPath,
            difficulty: parseInt(r.difficulty),
          });
        }
      }
    }

    const output = {
      version: 1,
      favorites,
      results: convertedResults,
    };

    return `localStorage.setItem("taiko", JSON.stringify(${JSON.stringify(output, null, 2)}));`;
  }

  function getStats() {
    const resultsCount = results.filter((r) => !r.isFavorite).length;
    const favoritesCount = results.filter((r) => r.isFavorite).length;
    const resultsDone = results.filter(
      (r) =>
        !r.isFavorite &&
        !discarded[r.id] &&
        selectedTjaPaths[r.id] !== undefined,
    ).length;
    const favoritesDone = results.filter(
      (r) =>
        r.isFavorite &&
        !discarded[r.id] &&
        selectedTjaPaths[r.id] !== undefined,
    ).length;
    return { resultsDone, resultsCount, favoritesDone, favoritesCount };
  }

  let overview = $derived(getStats());
  let filteredResults = $derived(
    showOnlyUnprocessed
      ? results.filter((_, idx) => !discarded[idx] && !selectedTjaPaths[idx])
      : results,
  );
</script>

<main>
  <h1>太鼓データ移行ツール</h1>

  <div class="inputs">
    <div class="input-group">
      <label for="storage-old">プレイ結果</label>
      <textarea
        id="storage-old"
        bind:value={storageOldInput}
        placeholder="プレイ結果のJSONデータを貼り付け..."
        rows="10"
      ></textarea>
    </div>

    <div class="input-group">
      <label for="favorites">お気に入り</label>
      <textarea
        id="favorites"
        bind:value={favoritesInput}
        placeholder="お気に入りのJSONデータを貼り付け..."
        rows="10"
      ></textarea>
    </div>
  </div>

  <div class="controls">
    <label>
      <input type="number" bind:value={candidateCount} min="1" max="10" />
      件表示
    </label>
    <button class="action-btn" onclick={migrate} disabled={processing}>
      {processing ? "処理中..." : "処理"}
    </button>
  </div>

  {#if results.length > 0}
    <div class="overview">
      <span>プレイ結果: {overview.resultsDone} / {overview.resultsCount}</span>
      <span>
        お気に入り: {overview.favoritesDone} / {overview.favoritesCount}
      </span>
      <label class="filter-label">
        <input type="checkbox" bind:checked={showOnlyUnprocessed} />
        未処理のみ表示
      </label>
    </div>

    <div class="results">
      {#each filteredResults as item (item.id)}
        <div
          class="result-item"
          class:favorite={item.isFavorite}
          class:discarded={discarded[item.id]}
        >
          <div class="header">
            <span class="key">{item.key}</span>
            {#if item.isFavorite}
              <span class="badge">お気に入り</span>
            {/if}
            <label class="discard-label">
              <input type="checkbox" bind:checked={discarded[item.id]} />
              破棄
            </label>
          </div>
          <div class="title-row">
            <span class="old-title">旧: {item.oldTitle}</span>
            <input
              type="text"
              class="custom-query"
              placeholder="カスタム検索..."
              bind:value={customSearches[item.id]}
              disabled={discarded[item.id]}
              oninput={() => searchCandidates(item.id)}
            />
          </div>
          <div class="matches">
            {#each item.candidates as c}
              <label class="match-option" class:disabled={discarded[item.id]}>
                <div class="match-content">
                  <input
                    type="radio"
                    name="match-{item.id}"
                    value={c.tjaPath}
                    checked={selectedTjaPaths[item.id] === c.tjaPath}
                    disabled={discarded[item.id]}
                    onchange={() => (selectedTjaPaths[item.id] = c.tjaPath)}
                  />
                  {c.title}
                  {#if c.subtitle?.trim()}
                    <span class="subtitle">- {c.subtitle}</span>
                  {/if}
                </div>
                <span class="distance">(距離: {c.distance})</span>
              </label>
            {/each}
          </div>
        </div>
      {/each}
    </div>

    <div class="output-section">
      <div class="output-header">
        <span>変換結果</span>
        <button
          class="copy-btn"
          onclick={() => navigator.clipboard.writeText(generateOutput())}
        >
          コピー
        </button>
      </div>
      <pre>{generateOutput()}</pre>
    </div>
  {/if}
</main>

<style lang="scss">
  @use "$lib/variables" as *;

  main {
    max-width: 900px;
    margin: 0 auto;
    padding: $spacing-xl;
    font-family: system-ui, sans-serif;
  }

  h1 {
    margin-bottom: $spacing-lg;
  }

  .inputs {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: $spacing-md;
    margin-bottom: $spacing-md;
  }

  .input-group {
    display: flex;
    flex-direction: column;

    label {
      font-weight: bold;
      margin-bottom: $spacing-sm;
    }

    textarea {
      font-family: monospace;
      font-size: $font-size-base;
      padding: $spacing-sm;
      border: $border-width-sm solid $color-border-input;
      border-radius: $border-radius-sm;
      resize: vertical;
    }
  }

  .controls {
    display: flex;
    gap: $spacing-md;
    align-items: center;
    margin-bottom: $spacing-lg;

    input[type="number"] {
      padding: $spacing-sm $spacing-md;
      font-size: $font-size-base;
      border: 1px solid $color-border;
      border-radius: $border-radius-sm;
      width: 60px;

      &:focus {
        outline: none;
        border-color: $color-primary;
      }
    }
  }

  .action-btn {
    padding: $spacing-md $spacing-lg;
    font-size: $font-size-lg;
    background: $color-primary;
    color: $color-white;
    border: none;
    border-radius: $border-radius-sm;
    cursor: pointer;

    &:hover:not(:disabled) {
      background: $color-primary-hover;
    }

    &:disabled {
      background: $color-primary-disabled;
      cursor: not-allowed;
    }
  }

  .output-section {
    margin-top: $spacing-xl;

    .output-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: $spacing-sm;
      font-weight: bold;
    }

    .copy-btn {
      padding: $spacing-xs $spacing-sm;
      font-size: $font-size-sm;
      background: $color-primary;
      color: $color-white;
      border: none;
      border-radius: $border-radius-sm;
      cursor: pointer;

      &:hover {
        background: $color-primary-hover;
      }
    }

    pre {
      background: $color-bg;
      border: $border-width-sm solid $color-border;
      border-radius: $border-radius-sm;
      padding: $spacing-md;
      overflow-x: auto;
      font-family: monospace;
      font-size: $font-size-base;
      max-height: 400px;
    }
  }

  .overview {
    position: sticky;
    top: 0;
    z-index: 10;
    margin: $spacing-md 0;
    padding: $spacing-md $spacing-sm;
    background: $color-bg-input;
    border-radius: $border-radius-sm;
    display: flex;
    gap: $spacing-xl;
    align-items: center;
    font-weight: bold;

    .filter-label {
      margin-left: auto;
      font-weight: normal;
      cursor: pointer;
    }
  }

  .results {
    margin-top: $spacing-xl;
  }

  .result-item {
    border: $border-width-sm solid $color-border;
    border-radius: $border-radius-md;
    padding: $spacing-md;
    margin-bottom: $spacing-md;
    background: $color-bg;

    &.favorite {
      border-left: 4px solid $color-favorite;
    }

    &.discarded {
      opacity: 0.5;
    }

    .header {
      display: flex;
      align-items: center;
      gap: $spacing-sm;
      margin-bottom: $spacing-sm;

      .key {
        font-family: monospace;
        font-weight: bold;
        font-size: $font-size-xl;
      }

      .badge {
        background: $color-favorite;
        color: $color-white;
        padding: 3px $spacing-sm;
        border-radius: $border-radius-sm;
        font-size: $font-size-sm;
      }

      .discard-label {
        margin-left: auto;
        font-size: $font-size-sm;
        color: $color-text-muted;
        cursor: pointer;

        input {
          margin-right: $spacing-xs;
        }
      }
    }

    .title-row {
      display: flex;
      align-items: center;
      gap: $spacing-md;
      margin-bottom: $spacing-sm;

      .old-title {
        color: $color-text-muted;
      }

      .custom-query {
        padding: 6px $spacing-sm;
        font-size: $font-size-md;
        border: $border-width-sm solid $color-border-input;
        border-radius: $border-radius-sm;
        width: 250px;
      }
    }

    .matches {
      display: flex;
      flex-direction: column;
      gap: $spacing-xs;

      .match-option {
        padding: 6px $spacing-sm;
        background: $color-white;
        border: $border-width-sm solid $color-border-input;
        border-radius: $border-radius-sm;
        cursor: pointer;
        font-size: $font-size-md;
        display: flex;
        justify-content: space-between;
        align-items: center;

        .match-content {
          display: flex;
          align-items: center;
          gap: $spacing-xs;
        }

        &:hover:not(.disabled) {
          background: $color-bg-input;
        }

        &.disabled {
          cursor: not-allowed;
          opacity: 0.6;
        }

        input {
          margin-right: $spacing-sm;
        }

        .distance {
          color: $color-text-light;
          font-size: $font-size-sm;
        }

        .subtitle {
          color: $color-text-muted;
          font-size: $font-size-sm;
          font-style: italic;
        }
      }
    }
  }
</style>
