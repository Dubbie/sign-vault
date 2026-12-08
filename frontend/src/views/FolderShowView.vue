<script setup lang="ts">
import { computed, onMounted, onUnmounted, ref, watch } from 'vue'
import { useRoute, useRouter } from 'vue-router'

import {
  createVariant as createVariantRequest,
  deleteVariant as deleteVariantRequest,
  updateVariant as updateVariantRequest,
} from '@/lib/folders'
import { gridBackgroundPresetOptions } from '@/lib/grid-background-presets'
import { useFoldersStore } from '@/stores/folders'
import { useSignsStore } from '@/stores/signs'
import type { GridBackgroundPreset } from '@/types/grid-background'
import type { SignColumnRatio } from '@/types/sign'
import type { Variant } from '@/types/folder'

import FolderAuthorsInline from '@/components/folders/FolderAuthorsInline.vue'
import UiErrorBanner from '@/components/ui/UiErrorBanner.vue'
import UiAlert from '@/components/ui/UiAlert.vue'
import UiButton from '@/components/ui/UiButton.vue'
import UiSelect from '@/components/ui/UiSelect.vue'
import UiDropdown from '@/components/ui/UiDropdown.vue'
import UiModal from '@/components/ui/UiModal.vue'
import UiFormField from '@/components/ui/UiFormField.vue'
import UiInput from '@/components/ui/UiInput.vue'
import UiBreadcrumbs from '@/components/ui/UiBreadcrumbs.vue'
import SignGrid from '@/components/signs/SignGrid.vue'
import UploadSignsModal from '@/components/signs/UploadSignsModal.vue'
import MoveSignsModal from '@/components/signs/MoveSignsModal.vue'
import EditFolderModal from '@/components/folders/EditFolderModal.vue'
import { EllipsisVertical, Link, Plus, Wrench } from '@lucide/vue'

const foldersStore = useFoldersStore()
const signsStore = useSignsStore()
const route = useRoute()
const router = useRouter()
const COLUMN_RATIOS: SignColumnRatio[] = [6, 4, 2, 1]

const folderId = computed(() => Number(route.params.id))
const folder = computed(() => foldersStore.currentFolder)

const variants = computed<Variant[]>(() =>
  [...(folder.value?.variants ?? [])].sort((a, b) => {
    if (a.is_default !== b.is_default) return a.is_default ? -1 : 1
    return (a.name ?? 'Unnamed').localeCompare(b.name ?? 'Unnamed')
  }),
)
const showVariantTabs = computed(() => variants.value.length > 1)
const activeVariantContentKey = computed(() => activeVariant()?.id ?? 0)
const breadcrumbs = computed(() =>
  folder.value
    ? [
        { label: 'My folders', to: { name: 'folders' } },
        { label: folder.value.name, to: { name: 'folders-show', params: { id: folder.value.id } } },
      ]
    : [{ label: 'My folders', to: { name: 'folders' } }],
)
const variantCreateActionLabel = computed(() =>
  showVariantTabs.value ? 'Add variant' : 'Make variant',
)
const variantOptions = computed(() =>
  variants.value.map((variant) => ({
    value: String(variant.id),
    label: variantSelectLabel(variant),
  })),
)
const changeVariantOptions = computed(() =>
  variants.value
    .filter((variant) => activeVariant()?.id !== variant.id)
    .map((variant) => ({
      value: String(variant.id),
      label: variantDisplayLabel(variant),
    })),
)
const selectedVariantSelectValue = computed({
  get() {
    return String(activeVariant()?.id ?? '')
  },
  set(value: string) {
    if (!value) return
    const variant = variants.value.find((candidate) => String(candidate.id) === value)
    if (!variant) return
    void handleVariantSelect(variant)
  },
})
const activeVariantRecord = computed(() => activeVariant())

function isDefaultVariant(variant: Variant) {
  return variant.is_default
}

function variantDisplayLabel(variant: Variant | null) {
  if (!variant) return 'Default'
  if (isDefaultVariant(variant)) return variant.name ?? folder.value?.name ?? 'Default'
  return variant.name ?? 'Unnamed'
}

function variantSelectLabel(variant: Variant) {
  const label = variantDisplayLabel(variant)
  return variant.is_default ? `${label} (default)` : label
}

function activeVariant(): Variant | null {
  if (selectedVariantId.value) {
    return variants.value.find((v) => v.id === selectedVariantId.value) ?? null
  }
  return variants.value.find((v) => v.is_default) ?? null
}

async function handleVariantSelect(variant: Variant, close?: () => void) {
  if (activeVariant()?.id === variant.id) {
    close?.()
    return
  }
  close?.()
  clearSelection()
  selectedVariantId.value = variant.id
  await signsStore.fetchFolderSigns(folderId.value, variant.id)
}

async function refreshActiveVariantSigns(currentFolderId: number) {
  selectedColumnSignIds.value = {}
  await signsStore.fetchFolderSigns(currentFolderId, selectedVariantId.value ?? undefined)
}

const showUploadModal = ref(false)
const showMoveModal = ref(false)
const showEditModal = ref(false)
const showDeleteConfirm = ref(false)
const showChangeVariantModal = ref(false)
const changeVariantSelectValue = ref('')
const showVariantActions = ref(false)
const copiedSignId = ref<number | null>(null)
const selectedSignIds = ref<number[]>([])
const selectedColumnSignIds = ref<Partial<Record<SignColumnRatio, number[]>>>({})
const selectingColumns = ref<SignColumnRatio[]>([])
const selectedColumns = computed(() =>
  COLUMN_RATIOS.filter((ratio) => {
    const ids = selectedColumnSignIds.value[ratio]
    return (
      ids !== undefined && ids.length > 0 && ids.every((id) => selectedSignIds.value.includes(id))
    )
  }),
)
const isDeleting = ref(false)
const selectedVariantId = ref<number | null>(null)
const variantError = ref<string | null>(null)
const newVariantName = ref('')
const isCreatingVariant = ref(false)
const isUpdatingGridBackgroundPreset = ref(false)
const renamingVariant = ref<{ id: number; name: string } | null>(null)
const showDeleteVariantConfirm = ref<number | null>(null)
const showCreateVariantInput = ref(false)

function visibilityLabel(visibility: string) {
  return visibility.charAt(0).toUpperCase() + visibility.slice(1)
}

const publicFolderPath = computed(() => `/public/folders/${folder.value?.public_slug ?? ''}`)

function canShareFolder() {
  return folder.value?.visibility !== 'private'
}

async function loadFolder() {
  const id = folderId.value
  if (!Number.isFinite(id)) {
    await router.replace({
      name: 'not-found',
      query: { from: route.fullPath },
    })
    return
  }

  const loadedFolder = await foldersStore.fetchFolder(id)
  if (!loadedFolder) {
    if (foldersStore.errorStatus !== 404) {
      return
    }

    await router.replace({
      name: 'not-found',
      query: { from: route.fullPath },
    })
    return
  }

  document.title = `SignVault - ${loadedFolder.name}`

  const variantParam = route.query.variant
  if (variantParam) {
    const parsed = Number(variantParam)
    const found = loadedFolder.variants.find((v) => v.id === parsed)
    if (found) {
      selectedVariantId.value = found.id
      await signsStore.fetchFolderSigns(id, found.id)
      return
    }
  }

  await signsStore.fetchFolderSigns(id)
}

onMounted(loadFolder)

onUnmounted(() => {
  foldersStore.clearCurrentFolder()
  signsStore.clearCurrentSign()
  signsStore.signs = []
})

watch(folderId, () => {
  foldersStore.clearCurrentFolder()
  signsStore.clearCurrentSign()
  signsStore.signs = []
  copiedSignId.value = null
  clearSelection()
  selectedVariantId.value = null
  void loadFolder()
})

async function toggleColumnSelection(ratio: SignColumnRatio) {
  if (selectingColumns.value.includes(ratio)) return

  const requestedFolderId = folderId.value
  const requestedVariantId = selectedVariantId.value ?? undefined
  selectingColumns.value = [...selectingColumns.value, ratio]

  try {
    let ids = selectedColumnSignIds.value[ratio]

    if (!ids) {
      const fetchedIds = await signsStore.fetchAllSignIdsForColumn(
        requestedFolderId,
        ratio,
        requestedVariantId,
      )

      if (
        fetchedIds === null ||
        requestedFolderId !== folderId.value ||
        requestedVariantId !== (selectedVariantId.value ?? undefined)
      ) {
        return
      }

      ids = fetchedIds
      selectedColumnSignIds.value = { ...selectedColumnSignIds.value, [ratio]: ids }
    }

    if (ids.length === 0) return

    const allSelected = ids.every((id) => selectedSignIds.value.includes(id))
    const columnIds = new Set(ids)

    selectedSignIds.value = allSelected
      ? selectedSignIds.value.filter((id) => !columnIds.has(id))
      : [...new Set([...selectedSignIds.value, ...ids])]
  } finally {
    selectingColumns.value = selectingColumns.value.filter((column) => column !== ratio)
  }
}

async function handleCopy(signId: number) {
  const sign = signsStore.signs.find((s) => s.id === signId)
  if (!sign) return

  const copied = await signsStore.copySignUrl(sign)
  if (!copied) return

  copiedSignId.value = signId
  window.setTimeout(() => {
    if (copiedSignId.value === signId) copiedSignId.value = null
  }, 1500)
}

async function handleDeleteSelected() {
  isDeleting.value = true
  try {
    await signsStore.deleteSigns(selectedSignIds.value)
    clearSelection()
    showDeleteConfirm.value = false
  } catch {
    // error is set in the store
  } finally {
    isDeleting.value = false
  }
}

async function handleCreateVariant() {
  if (!folder.value || !newVariantName.value.trim()) return
  isCreatingVariant.value = true
  variantError.value = null

  try {
    const created = await createVariantRequest(folder.value.id, {
      name: newVariantName.value.trim(),
    })
    newVariantName.value = ''
    showCreateVariantInput.value = false
    await foldersStore.fetchFolder(folder.value.id)
    selectedVariantId.value = created.id
    await signsStore.fetchFolderSigns(folder.value.id, created.id)
  } catch {
    variantError.value = 'Failed to create variant.'
  } finally {
    isCreatingVariant.value = false
  }
}

function openRenameVariant(variant: Variant, close?: () => void) {
  close?.()
  renamingVariant.value = {
    id: variant.id,
    name: variant.name ?? folder.value?.name ?? '',
  }
}

function closeRenameVariant() {
  renamingVariant.value = null
}

async function handleConfirmRenameVariant() {
  if (!renamingVariant.value) return

  await handleRenameVariant(renamingVariant.value.id, renamingVariant.value.name)
}

function openDeleteVariant(variantId: number, close?: () => void) {
  close?.()
  showDeleteVariantConfirm.value = variantId
}

function closeDeleteVariant() {
  showDeleteVariantConfirm.value = null
}

async function handleConfirmDeleteVariant() {
  if (showDeleteVariantConfirm.value === null) return

  await handleDeleteVariant(showDeleteVariantConfirm.value)
}

async function handleRenameVariant(variantId: number, newName: string) {
  if (!folder.value || !newName.trim()) return
  variantError.value = null

  try {
    await updateVariantRequest(folder.value.id, variantId, {
      name: newName.trim(),
    })
    renamingVariant.value = null
    await foldersStore.fetchFolder(folder.value.id)
  } catch {
    variantError.value = 'Failed to rename variant.'
  }
}

async function handleSetDefault(variantId: number, close?: () => void) {
  close?.()
  if (!folder.value) return
  variantError.value = null

  try {
    await updateVariantRequest(folder.value.id, variantId, {
      is_default: true,
    })
    await foldersStore.fetchFolder(folder.value.id)
    selectedVariantId.value = variantId
    await refreshActiveVariantSigns(folderId.value)
  } catch {
    variantError.value = 'Failed to set default variant.'
  }
}

async function handleDeleteVariant(variantId: number) {
  if (!folder.value) return
  variantError.value = null

  try {
    await deleteVariantRequest(folder.value.id, variantId)
    showDeleteVariantConfirm.value = null
    if (selectedVariantId.value === variantId) {
      selectedVariantId.value = null
    }
    await foldersStore.fetchFolder(folder.value.id)
    await refreshActiveVariantSigns(folderId.value)
  } catch {
    variantError.value = 'Failed to delete variant.'
  }
}

async function handleGridBackgroundPresetChange(value: string) {
  if (!folder.value || !activeVariantRecord.value) return

  const nextPreset = value as GridBackgroundPreset
  const currentPreset = activeVariantRecord.value.grid_background_preset ?? 'darkest'

  if (nextPreset === currentPreset) return

  isUpdatingGridBackgroundPreset.value = true
  variantError.value = null

  try {
    await updateVariantRequest(folder.value.id, activeVariantRecord.value.id, {
      grid_background_preset: nextPreset,
    })
    await foldersStore.fetchFolder(folder.value.id)
  } catch {
    variantError.value = 'Failed to update grid background.'
  } finally {
    isUpdatingGridBackgroundPreset.value = false
  }
}

function clearSelection() {
  selectedSignIds.value = []
  selectedColumnSignIds.value = {}
}

async function handleChangeVariantSubmit() {
  if (!folder.value || !changeVariantSelectValue.value) return

  const targetVariantId = Number(changeVariantSelectValue.value)
  await signsStore.changeSignVariant(selectedSignIds.value, targetVariantId)
  clearSelection()
  showChangeVariantModal.value = false
  await refreshActiveVariantSigns(folderId.value)
}

async function handleMoveSaved() {
  clearSelection()
  await refreshActiveVariantSigns(folderId.value)
}

watch(
  () => showChangeVariantModal.value,
  (open) => {
    if (open) {
      changeVariantSelectValue.value = changeVariantOptions.value[0]?.value ?? ''
    } else {
      changeVariantSelectValue.value = ''
    }
  },
)
</script>

<template>
  <div>
    <div v-if="foldersStore.error && !folder" class="mt-3">
      <UiErrorBanner>{{ foldersStore.error }}</UiErrorBanner>
    </div>

    <p v-if="foldersStore.isLoading && !folder" class="mt-3 text-zinc-400">Loading folder...</p>

    <div v-else-if="folder" class="mt-3">
      <header class="mb-6 flex flex-col gap-6 md:flex-row md:items-end md:justify-between">
        <div>
          <UiBreadcrumbs :items="breadcrumbs" class="mb-4" />

          <div class="flex items-center gap-4">
            <h1 class="text-headline-xl text-on-surface">{{ folder.name }}</h1>
            <span
              class="block rounded bg-primary/10 border border-primary/20 px-2 py-0.5 text-primary"
            >
              {{ visibilityLabel(folder.visibility) }}
            </span>
          </div>

          <p class="mt-2 text-body-lg text-on-surface-variant">
            <span class="font-mono text-sm text-on-surface">{{ folder.slug }}</span>
            <span class="mx-2 text-outline">•</span>
            {{ signsStore.signs.length }} loaded sign{{ signsStore.signs.length === 1 ? '' : 's' }}
            <template v-if="variants.length">
              <span class="mx-2 text-outline">•</span>
              {{ variants.length }} variant{{ variants.length === 1 ? '' : 's' }}
            </template>
          </p>

          <p v-if="folder.authors.length" class="mt-2 text-sm text-on-surface-variant">
            <FolderAuthorsInline :authors="folder.authors" />
          </p>
        </div>

        <div class="flex flex-wrap items-center gap-3">
          <UiButton v-if="canShareFolder()" variant="tertiary" :to="publicFolderPath">
            <Link class="size-5" />
            Open public folder
          </UiButton>

          <UiButton variant="secondary" type="button" @click="showEditModal = true">
            <Wrench class="size-5" />
            Edit folder
          </UiButton>

          <UiButton variant="primary" type="button" @click="showUploadModal = true">
            <Plus class="size-5" />
            Upload signs
          </UiButton>
        </div>
      </header>

      <section>
        <template v-if="showVariantTabs">
          <div
            class="mt-3 grid gap-3 lg:grid-cols-[minmax(12rem,14rem)_minmax(0,1fr)_auto] lg:items-end"
          >
            <div v-if="activeVariantRecord" class="grid gap-[0.4rem] min-w-0">
              <div class="flex items-center justify-between gap-3">
                <p class="text-xs font-semibold text-on-surface">Grid background</p>
                <p class="text-[11px] text-on-surface-variant">
                  {{ isUpdatingGridBackgroundPreset ? 'Saving...' : 'This variant only' }}
                </p>
              </div>

              <UiSelect
                :model-value="activeVariantRecord.grid_background_preset ?? 'darkest'"
                name="grid_background_preset"
                :options="gridBackgroundPresetOptions"
                @update:model-value="handleGridBackgroundPresetChange"
              />
            </div>

            <div class="grid gap-[0.4rem] min-w-0">
              <div class="flex items-center justify-between gap-3">
                <h2 class="text-xs font-semibold text-on-surface">Current variant</h2>
                <p class="text-[11px] text-on-surface-variant">{{ variants.length }} total</p>
              </div>
              <UiSelect
                v-model="selectedVariantSelectValue"
                name="variant"
                :options="variantOptions"
              />
            </div>

            <div class="flex items-end justify-end gap-2 lg:self-end">
              <UiDropdown
                v-if="activeVariantRecord"
                v-model="showVariantActions"
                placement="bottom-end"
                trigger-class="inline-flex"
              >
                <template #trigger="{ toggle }">
                  <button
                    type="button"
                    class="inline-flex size-10 items-center justify-center rounded-lg border border-white/10 bg-background/60 text-zinc-300 transition hover:border-white/20 hover:bg-surface hover:text-zinc-100 focus:outline-none focus:bg-surface focus:border-emerald-400"
                    :aria-label="`Variant actions for ${variantDisplayLabel(activeVariantRecord)}`"
                    @click="toggle"
                  >
                    <EllipsisVertical class="size-5" />
                  </button>
                </template>

                <template #default="{ close }">
                  <div>
                    <button
                      type="button"
                      class="flex w-full items-center rounded px-3 py-2 text-left text-sm text-zinc-300 transition hover:bg-white/5 hover:text-zinc-100"
                      @click="openRenameVariant(activeVariantRecord, close)"
                    >
                      Rename
                    </button>
                    <button
                      v-if="activeVariantRecord && !activeVariantRecord.is_default"
                      type="button"
                      class="flex w-full items-center rounded px-3 py-2 text-left text-sm text-zinc-300 transition hover:bg-white/5 hover:text-zinc-100"
                      @click="handleSetDefault(activeVariantRecord.id, close)"
                    >
                      Make default
                    </button>
                    <button
                      v-if="activeVariantRecord && !activeVariantRecord.is_default"
                      type="button"
                      class="flex w-full items-center rounded px-3 py-2 text-left text-sm text-red-400 transition hover:bg-red-500/10"
                      @click="openDeleteVariant(activeVariantRecord.id, close)"
                    >
                      Delete
                    </button>
                  </div>
                </template>
              </UiDropdown>

              <UiButton type="button" @click="showCreateVariantInput = true">
                {{ variantCreateActionLabel }}
              </UiButton>
            </div>
          </div>
        </template>

        <template v-else-if="activeVariantRecord">
          <UiAlert tone="info">
            <p class="text-headline-md text-on-surface">Need some variety?</p>
            <p class="text-on-surface-variant">
              Variants let you keep separate sign sets inside the same folder. Create one when you
              want a different version without duplicating the folder.
            </p>
            <template #actions>
              <UiButton variant="link" type="button" @click="showCreateVariantInput = true">
                Make variant
              </UiButton>
            </template>
          </UiAlert>

          <div class="mt-3 grid max-w-64 gap-[0.4rem]">
            <div class="flex items-center justify-between gap-3">
              <p class="text-xs font-semibold text-on-surface">Grid background</p>
              <p class="text-[11px] text-on-surface-variant">
                {{ isUpdatingGridBackgroundPreset ? 'Saving...' : 'This variant only' }}
              </p>
            </div>

            <UiSelect
              :model-value="activeVariantRecord.grid_background_preset ?? 'darkest'"
              name="grid_background_preset"
              :options="gridBackgroundPresetOptions"
              @update:model-value="handleGridBackgroundPresetChange"
            />
          </div>
        </template>

        <div v-if="showCreateVariantInput" class="mt-3 flex flex-wrap items-center gap-2">
          <UiInput
            v-model="newVariantName"
            placeholder="Variant name..."
            class="min-w-48 flex-1"
            @keyup.enter="handleCreateVariant"
            @keyup.escape="((showCreateVariantInput = false), (newVariantName = ''))"
          />
          <UiButton
            variant="primary"
            type="button"
            :disabled="!newVariantName.trim() || isCreatingVariant"
            @click="handleCreateVariant"
          >
            Create
          </UiButton>
          <UiButton
            variant="secondary"
            type="button"
            @click="((showCreateVariantInput = false), (newVariantName = ''))"
          >
            Cancel
          </UiButton>
        </div>
      </section>

      <UiErrorBanner v-if="variantError">
        {{ variantError }}
      </UiErrorBanner>

      <UiErrorBanner v-if="signsStore.error && folder" class="mt-4">
        {{ signsStore.error }}
      </UiErrorBanner>

      <div class="mt-6">
        <Transition name="variant-content" mode="out-in">
          <div :key="activeVariantContentKey" class="grid gap-2">
            <p v-if="signsStore.isLoading" class="text-zinc-400">Loading signs...</p>
            <p v-else-if="signsStore.signs.length === 0" class="text-zinc-400">
              No signs uploaded yet.
            </p>
            <SignGrid
              v-else
              class="mb-13"
              :signs="signsStore.signs"
              :copied-sign-id="copiedSignId"
              :has-more="signsStore.hasMore"
              :has-more-by-ratio="signsStore.hasMoreByColumn"
              :is-loading-more="signsStore.isLoadingMore"
              :selected-columns="selectedColumns"
              :loading-columns="selectingColumns"
              :background-preset="activeVariantRecord?.grid_background_preset ?? null"
              v-model="selectedSignIds"
              @copy="handleCopy"
              @toggle-column="toggleColumnSelection"
              @load-more="signsStore.fetchMoreSigns(folderId, selectedVariantId ?? undefined)"
            />
          </div>
        </Transition>
      </div>
    </div>

    <UploadSignsModal
      v-if="folder"
      v-model="showUploadModal"
      :folder-id="folder.id"
      :variants="variants"
      :selected-variant-id="selectedVariantId"
      @saved="refreshActiveVariantSigns(folder.id)"
    />

    <MoveSignsModal
      v-if="folder"
      v-model="showMoveModal"
      :folder-id="folder.id"
      :sign-ids="selectedSignIds"
      @saved="handleMoveSaved"
    />

    <EditFolderModal v-if="folder" v-model="showEditModal" :folder-id="folder.id" />

    <Transition name="toolbar">
      <div v-if="selectedSignIds.length > 0" class="fixed flex flex-col bottom-0 top-0 left-2 z-40">
        <div
          class="bg-background/60 backdrop-blur border border-outline-variant/30 shadow-2xl p-3 rounded-xl my-auto flex flex-col max-w-3xl items-center justify-between"
        >
          <p class="text-sm text-zinc-300 mb-6">
            <span class="font-semibold text-on-surface">{{ selectedSignIds.length }}</span>
            selected
          </p>

          <div class="flex flex-col items-center gap-3">
            <UiButton class="w-full" variant="secondary" type="button" @click="clearSelection">
              Clear
            </UiButton>

            <UiButton class="w-full" variant="primary" type="button" @click="showMoveModal = true">
              Move
            </UiButton>

            <UiButton
              v-if="showVariantTabs"
              class="w-full"
              variant="secondary"
              type="button"
              @click="showChangeVariantModal = true"
            >
              Change Variant
            </UiButton>

            <UiButton
              class="w-full"
              variant="danger"
              type="button"
              @click="showDeleteConfirm = true"
            >
              Delete
            </UiButton>
          </div>
        </div>
      </div>
    </Transition>

    <UiModal v-model="showDeleteConfirm" title="Delete signs">
      <p class="text-zinc-300 text-sm">
        Are you sure you want to delete
        <span class="font-semibold text-zinc-100">{{ selectedSignIds.length }}</span>
        sign{{ selectedSignIds.length === 1 ? '' : 's' }}? This action cannot be undone.
      </p>

      <div class="mt-6 flex justify-end gap-3">
        <UiButton variant="secondary" type="button" @click="showDeleteConfirm = false">
          Cancel
        </UiButton>

        <UiButton
          variant="danger"
          type="button"
          :disabled="isDeleting"
          @click="handleDeleteSelected"
        >
          {{ isDeleting ? 'Deleting...' : 'Delete' }}
        </UiButton>
      </div>
    </UiModal>

    <UiModal v-model="showChangeVariantModal" title="Change variant">
      <p class="text-sm text-on-surface-variant mb-4">
        Move
        <span class="font-semibold text-on-surface">{{ selectedSignIds.length }}</span>
        sign{{ selectedSignIds.length === 1 ? '' : 's' }} to a different variant.
      </p>

      <div class="grid gap-2">
        <UiSelect
          v-model="changeVariantSelectValue"
          name="change-variant"
          :options="changeVariantOptions"
        />

        <p v-if="changeVariantOptions.length === 0" class="text-sm text-on-surface-variant">
          No other variants available.
        </p>
      </div>

      <div class="mt-6 flex justify-end gap-3">
        <UiButton variant="secondary" type="button" @click="showChangeVariantModal = false">
          Cancel
        </UiButton>
        <UiButton
          variant="primary"
          type="button"
          :disabled="!changeVariantSelectValue"
          @click="handleChangeVariantSubmit"
        >
          Change
        </UiButton>
      </div>
    </UiModal>

    <UiModal
      :model-value="renamingVariant !== null"
      title="Rename variant"
      @update:model-value="closeRenameVariant"
    >
      <div v-if="renamingVariant">
        <UiFormField label="Variant name" name="variant-name">
          <UiInput
            v-model="renamingVariant.name"
            placeholder="Variant name..."
            @keyup.enter="handleConfirmRenameVariant"
            @keyup.escape="closeRenameVariant"
          />
        </UiFormField>

        <div class="mt-6 flex justify-end gap-3">
          <UiButton variant="secondary" type="button" @click="closeRenameVariant">
            Cancel
          </UiButton>
          <UiButton
            variant="primary"
            type="button"
            :disabled="!renamingVariant.name.trim()"
            @click="handleConfirmRenameVariant"
          >
            Save
          </UiButton>
        </div>
      </div>
    </UiModal>

    <UiModal
      :model-value="showDeleteVariantConfirm !== null"
      title="Delete variant"
      @update:model-value="closeDeleteVariant"
    >
      <div v-if="showDeleteVariantConfirm !== null">
        <p class="text-sm text-on-surface-variant">
          Delete this variant? Signs in it will remain in the folder, but the variant itself will be
          removed.
        </p>

        <div class="mt-6 flex justify-end gap-3">
          <UiButton variant="secondary" type="button" @click="closeDeleteVariant">
            Cancel
          </UiButton>
          <UiButton variant="danger" type="button" @click="handleConfirmDeleteVariant">
            Delete
          </UiButton>
        </div>
      </div>
    </UiModal>
  </div>
</template>

<style scoped>
.variant-content-enter-active {
  transition:
    opacity 0.18s ease-out,
    transform 0.18s ease-out;
}

.variant-content-leave-active {
  transition:
    opacity 0.14s ease-in,
    transform 0.14s ease-in;
}

.variant-content-enter-from,
.variant-content-leave-to {
  opacity: 0;
  transform: translateY(8px);
}

.toolbar-enter-active {
  transition: transform 0.25s ease-out;
}

.toolbar-leave-active {
  transition: transform 0.2s ease-in;
}

.toolbar-enter-from,
.toolbar-leave-to {
  transform: translateX(-100%);
}
</style>
