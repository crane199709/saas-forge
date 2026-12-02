<script setup lang="ts">
import { onMounted, ref } from 'vue'
import { useI18n } from 'vue-i18n'
import { ErrorAlert, PageHeader, overlaySize, type ErrorTip } from '@crane199709/ui'
import { errorTip } from '../error-tip'
import type { PlatformRole, PlatformRoleApi } from '../role/platform-role-api'
import type { Operator, OperatorApi } from './operator-api'

// roleApi 只用于读取可分配的平台角色；角色本身在平台角色面板中维护
// canResetMfa：「重置 MFA」只对超级管理员开放，接口仍由服务端校验
const props = defineProps<{ api: OperatorApi; roleApi: PlatformRoleApi; canResetMfa: boolean }>()
const { t } = useI18n()
const operators = ref<Operator[]>([])
const roles = ref<PlatformRole[]>([])
const busy = ref(false)
const error = ref<ErrorTip | null>(null)
const refreshError = ref<ErrorTip | null>(null)

// 新建与编辑共用一个对话框：editing 为 null 时新建；账号与初始密码只在新建时填写。
const dialogOpen = ref(false)
const editing = ref<Operator | null>(null)
const profileSaved = ref(false)
const emptyDraft = () => ({
  account: '',
  displayName: '',
  password: '',
  region: '',
  roleIds: [] as string[],
})
const draft = ref(emptyDraft())

const passwordTarget = ref<Operator | null>(null)
const newPassword = ref('')

const mfaTarget = ref<Operator | null>(null)
const mfaResetName = ref<string | null>(null)

const roleNames = (ids: string[]) =>
  ids
    .map((id) => roles.value.find((role) => role.id === id)?.name)
    .filter((name) => name !== undefined)
    .join('、')

async function run(action: () => Promise<void>) {
  if (busy.value) return false
  busy.value = true
  error.value = null
  try {
    await action()
    return true
  } catch (cause) {
    error.value = errorTip(cause, t)
    return false
  } finally {
    busy.value = false
  }
}

// 写入已确认成功，列表读取失败不能重新开放同一次提交。
async function refreshList() {
  await run(async () => {
    refreshError.value = null
    try {
      await fetchOperators()
    } catch (cause) {
      const tip = errorTip(cause, t)
      refreshError.value = {
        ...tip,
        message: t('result.savedRefreshFailed', { reason: tip.message }),
      }
    }
  })
}

async function fetchOperators() {
  operators.value = await props.api.list()
}

function open(operator: Operator | null) {
  error.value = null
  profileSaved.value = false
  editing.value = operator
  draft.value = operator
    ? {
        account: operator.account,
        displayName: operator.displayName,
        password: '',
        region: operator.region ?? '',
        roleIds: [...operator.roleIds],
      }
    : emptyDraft()
  dialogOpen.value = true
}

const sameRoles = (a: string[], b: string[]) =>
  a.length === b.length && a.every((id) => b.includes(id))

async function save() {
  if (busy.value) return
  const operator = editing.value
  const { account, displayName, password, region, roleIds } = draft.value
  const done = await run(async () => {
    const content = { displayName: displayName.trim(), region: region.trim() || undefined }
    if (operator) {
      if (!profileSaved.value) {
        await props.api.update(operator.id, content)
        profileSaved.value = true
      }
      // 角色变化即时生效：该运营人员的旧 Token 失效，刷新后按新权限处理
      if (profileSaved.value && !sameRoles(operator.roleIds, roleIds))
        await props.api.assignRoles(operator.id, roleIds)
    } else {
      await props.api.create({ account: account.trim(), password, roleIds, ...content })
    }
  })
  if (!done && profileSaved.value && error.value) {
    error.value = {
      ...error.value,
      message: t('operator.rolesFailed', { reason: error.value.message }),
    }
  }
  if (done) {
    dialogOpen.value = false
    await refreshList()
  }
}

const toggle = (operator: Operator) =>
  run(async () => {
    if (operator.status === 'active') await props.api.disable(operator.id)
    else await props.api.enable(operator.id)
    await fetchOperators()
  })

function openPassword(operator: Operator) {
  error.value = null
  passwordTarget.value = operator
  newPassword.value = ''
}

async function resetPassword() {
  const operator = passwordTarget.value
  if (!operator) return
  const done = await run(async () => {
    await props.api.resetPassword(operator.id, newPassword.value)
  })
  if (done) passwordTarget.value = null
}

function openMfaReset(operator: Operator) {
  error.value = null
  mfaResetName.value = null
  mfaTarget.value = operator
}

async function resetMfa() {
  const operator = mfaTarget.value
  if (!operator) return
  const done = await run(() => props.api.resetMfa(operator.id).then(() => undefined))
  if (done) mfaResetName.value = operator.displayName
  mfaTarget.value = null
}

onMounted(() =>
  run(async () => {
    const [list, roleList] = await Promise.all([props.api.list(), props.roleApi.list()])
    operators.value = list
    roles.value = roleList
  }),
)
</script>

<template>
  <section :aria-label="t('operator.title')">
    <PageHeader :title="t('operator.title')">
      <template #actions>
        <el-button
          type="primary"
          :loading="busy"
          data-testid="operator-create"
          @click="open(null)"
          >{{ t('operator.create') }}</el-button
        >
      </template>
    </PageHeader>
    <ErrorAlert v-if="error && !dialogOpen && !passwordTarget" class="page-error" :tip="error" />
    <el-alert
      v-if="mfaResetName"
      class="page-error"
      type="success"
      :closable="false"
      :title="t('operator.resetMfaDone', { name: mfaResetName })"
    />

    <div v-if="refreshError" class="page-error">
      <ErrorAlert :tip="refreshError" />
      <el-button :loading="busy" data-testid="list-refresh-retry" @click="refreshList">{{
        t('result.retryList')
      }}</el-button>
    </div>

    <el-table :data="operators" row-key="id" :empty-text="t('operator.empty')">
      <el-table-column
        prop="account"
        :label="t('operator.account')"
        min-width="140"
        show-overflow-tooltip
      />
      <el-table-column
        prop="displayName"
        :label="t('operator.displayName')"
        min-width="120"
        show-overflow-tooltip
      />
      <el-table-column :label="t('operator.region')" width="96">
        <template #default="{ row }">{{ row.region ?? t('operator.noRegion') }}</template>
      </el-table-column>
      <el-table-column :label="t('operator.roles')" min-width="160" show-overflow-tooltip>
        <template #default="{ row }">{{ roleNames(row.roleIds) || '—' }}</template>
      </el-table-column>
      <el-table-column :label="t('operator.status')" width="88">
        <template #default="{ row }">
          <el-tag size="small" :type="row.status === 'active' ? 'success' : 'info'">{{
            t(`operator.statuses.${row.status}`)
          }}</el-tag>
        </template>
      </el-table-column>
      <el-table-column
        :label="t('operator.actions')"
        :width="canResetMfa ? 320 : 240"
        fixed="right"
      >
        <template #default="{ row }">
          <el-button
            link
            type="primary"
            :disabled="busy"
            :data-testid="`operator-edit-${row.account}`"
            @click="open(row as Operator)"
            >{{ t('operator.edit') }}</el-button
          >
          <el-button
            link
            :type="row.status === 'active' ? 'danger' : 'primary'"
            :disabled="busy"
            :data-testid="`operator-toggle-${row.account}`"
            @click="toggle(row as Operator)"
            >{{ row.status === 'active' ? t('operator.disable') : t('operator.enable') }}</el-button
          >
          <el-button
            link
            type="primary"
            :disabled="busy"
            :data-testid="`operator-password-${row.account}`"
            @click="openPassword(row as Operator)"
            >{{ t('operator.resetPassword') }}</el-button
          >
          <el-button
            v-if="canResetMfa"
            link
            type="danger"
            :disabled="busy"
            :data-testid="`operator-mfa-reset-${row.account}`"
            @click="openMfaReset(row as Operator)"
            >{{ t('operator.resetMfa') }}</el-button
          >
        </template>
      </el-table-column>
    </el-table>

    <el-dialog
      v-model="dialogOpen"
      :close-on-click-modal="!busy"
      :close-on-press-escape="!busy"
      :show-close="!busy"
      :width="overlaySize.dialogMd"
      :title="
        editing ? t('operator.editTitle', { name: editing.displayName }) : t('operator.create')
      "
    >
      <ErrorAlert v-if="error" :tip="error" />
      <el-form label-position="top" @submit.prevent="save">
        <el-form-item :label="t('operator.account')" for="operator-account">
          <el-input
            id="operator-account"
            v-model="draft.account"
            :disabled="editing !== null"
            maxlength="120"
            required
          />
        </el-form-item>
        <el-form-item :label="t('operator.displayName')" for="operator-display-name">
          <el-input
            id="operator-display-name"
            :disabled="profileSaved || busy"
            v-model="draft.displayName"
            maxlength="120"
            required
          />
        </el-form-item>
        <el-form-item v-if="!editing" :label="t('operator.password')" for="operator-password">
          <el-input
            id="operator-password"
            v-model="draft.password"
            type="password"
            minlength="8"
            maxlength="72"
            required
          />
        </el-form-item>
        <el-form-item :label="t('operator.region')" for="operator-region">
          <el-input
            id="operator-region"
            :disabled="profileSaved || busy"
            v-model="draft.region"
            :placeholder="t('operator.regionHint')"
            maxlength="64"
          />
        </el-form-item>
        <el-form-item :label="t('operator.roles')">
          <el-checkbox-group v-model="draft.roleIds" data-testid="operator-roles">
            <el-checkbox v-for="role in roles" :key="role.id" :value="role.id">{{
              role.name
            }}</el-checkbox>
          </el-checkbox-group>
        </el-form-item>
        <el-button native-type="submit" type="primary" :loading="busy">{{
          profileSaved ? t('operator.retryRoles') : t('operator.save')
        }}</el-button>
      </el-form>
    </el-dialog>

    <el-dialog
      :model-value="passwordTarget !== null"
      :width="overlaySize.dialogSm"
      :title="t('operator.resetPasswordTitle', { name: passwordTarget?.displayName ?? '' })"
      @close="passwordTarget = null"
    >
      <ErrorAlert v-if="error" :tip="error" />
      <p class="hint">{{ t('operator.resetPasswordHint') }}</p>
      <el-form label-position="top" @submit.prevent="resetPassword">
        <el-form-item :label="t('operator.newPassword')" for="operator-new-password">
          <el-input
            id="operator-new-password"
            v-model="newPassword"
            type="password"
            minlength="8"
            maxlength="72"
            required
          />
        </el-form-item>
        <el-button native-type="submit" type="primary" :loading="busy">{{
          t('operator.resetPassword')
        }}</el-button>
      </el-form>
    </el-dialog>

    <el-dialog
      :model-value="mfaTarget !== null"
      :width="overlaySize.dialogSm"
      :title="t('operator.resetMfaTitle', { name: mfaTarget?.displayName ?? '' })"
      @close="mfaTarget = null"
    >
      <p>{{ t('operator.resetMfaHint') }}</p>
      <template #footer>
        <el-button
          type="danger"
          :loading="busy"
          data-testid="operator-mfa-reset-confirm"
          @click="resetMfa"
          >{{ t('operator.resetMfa') }}</el-button
        >
      </template>
    </el-dialog>
  </section>
</template>

<style scoped>
.page-error {
  margin-bottom: var(--forge-space-3);
}
.hint {
  margin: var(--forge-space-1) 0 0;
  color: var(--el-text-color-secondary);
}
</style>
