<template>
  <base-dialog @cancel="cancelDialog" width="800px">
    <div slot="header">{{ $t('aice.llm_eval.gate') }}</div>
    <div slot="body">
      <dialog-selected-tips
        :name="$t('aice.llm_eval')"
        :count="params.data.length"
        :action="$t('aice.llm_eval.gate')" />
      <p class="mb-2">{{ $t('aice.llm_eval.gate.hint') }}</p>
      <dialog-table class="mb-3" :data="params.data" :columns="params.columns.slice(0, 3)" />

      <a-form-model ref="form" :model="form" :rules="rules" :label-col="{ span: 6 }" :wrapper-col="{ span: 18 }">
        <a-form-model-item :label="$t('aice.llm_eval.gate.baseline')" prop="baseline_eval_task_id">
          <base-select
            v-model="form.baseline_eval_task_id"
            resource="llm_eval_tasks"
            version="v1"
            filterable
            remote
            :params="baselineParams"
            :select-props="{ placeholder: $t('common.tips.select', [$t('aice.llm_eval.gate.baseline')]) }" />
          <template v-slot:extra>{{ $t('aice.llm_eval.gate.baseline_help') }}</template>
        </a-form-model-item>

        <a-form-model-item :label="$t('aice.llm_eval.gate.mode')" prop="mode">
          <a-radio-group v-model="form.mode">
            <a-radio-button value="same_precision">{{ $t('aice.llm_eval.gate.mode.same_precision') }}</a-radio-button>
            <a-radio-button value="quantized">{{ $t('aice.llm_eval.gate.mode.quantized') }}</a-radio-button>
          </a-radio-group>
          <template v-slot:extra>{{ modeHelp }}</template>
        </a-form-model-item>

        <a-form-model-item :label="$t('aice.llm_eval.gate.include_perf')">
          <a-switch v-model="form.include_perf" />
          <template v-slot:extra>{{ $t('aice.llm_eval.gate.include_perf_help') }}</template>
        </a-form-model-item>

        <template v-if="form.include_perf">
          <a-form-model-item :label="$t('aice.llm_eval.gate.baseline_benchmark')" prop="baseline_benchmark_id">
            <base-select
              v-model="form.baseline_benchmark_id"
              resource="llm_benchmarks"
              version="v1"
              filterable
              remote
              :params="benchmarkParams"
              :select-props="{ placeholder: $t('common.tips.select', [$t('aice.llm_eval.gate.baseline_benchmark')]) }" />
          </a-form-model-item>
          <a-form-model-item :label="$t('aice.llm_eval.gate.candidate_benchmark')" prop="candidate_benchmark_id">
            <base-select
              v-model="form.candidate_benchmark_id"
              resource="llm_benchmarks"
              version="v1"
              filterable
              remote
              :params="benchmarkParams"
              :select-props="{ placeholder: $t('common.tips.select', [$t('aice.llm_eval.gate.candidate_benchmark')]) }" />
          </a-form-model-item>
        </template>
      </a-form-model>

      <div v-if="result" class="gate-result mt-3">
        <a-alert
          :type="result.passed ? 'success' : 'error'"
          show-icon
          :message="resultVerdict"
          :description="result.message"
          class="mb-3" />
        <a-table
          size="small"
          :pagination="false"
          :columns="checkColumns"
          :data-source="result.checks || []"
          :row-key="record => record.name" />
      </div>
    </div>
    <div slot="footer">
      <a-button @click="cancelDialog">{{ $t('dialog.cancel') }}</a-button>
      <a-button type="primary" :loading="loading" class="ml-2" @click="handleConfirm">
        {{ result ? $t('aice.llm_eval.gate.rerun') : $t('aice.llm_eval.gate.run') }}
      </a-button>
    </div>
  </base-dialog>
</template>

<script>
import DialogMixin from '@/mixins/dialog'
import WindowsMixin from '@/mixins/windows'
import { validateModelForm } from '@/utils/validate'

const CHECK_STATUS = {
  ok: 'ok',
  fail: 'fail',
  skip: 'skip',
}

export default {
  name: 'LlmEvalGateDialog',
  mixins: [DialogMixin, WindowsMixin],
  data () {
    return {
      loading: false,
      result: null,
      form: {
        baseline_eval_task_id: undefined,
        mode: 'same_precision',
        include_perf: false,
        baseline_benchmark_id: undefined,
        candidate_benchmark_id: undefined,
      },
      rules: {
        baseline_eval_task_id: [{ required: true, validator: this.validateBaseline }],
        mode: [{ required: true }],
        baseline_benchmark_id: [{ validator: this.validateBaselineBenchmark }],
        candidate_benchmark_id: [{ validator: this.validateCandidateBenchmark }],
      },
    }
  },
  computed: {
    candidate () {
      return this.params.data[0] || {}
    },
    baselineParams () {
      return {
        scope: this.$store.getters.scope,
        details: true,
        state: 'completed',
        limit: 20,
      }
    },
    benchmarkParams () {
      return {
        scope: this.$store.getters.scope,
        details: true,
        state: 'completed',
        limit: 20,
      }
    },
    modeHelp () {
      const key = `aice.llm_eval.gate.mode.${this.form.mode}_help`
      return this.$te(key) ? this.$t(key) : ''
    },
    resultVerdict () {
      if (!this.result) return ''
      return this.result.passed
        ? this.$t('aice.llm_eval.gate.passed')
        : this.$t('aice.llm_eval.gate.failed')
    },
    checkColumns () {
      return [
        {
          title: this.$t('aice.llm_eval.gate.check'),
          dataIndex: 'name',
          key: 'name',
          customRender: (name) => this.formatCheckName(name),
        },
        {
          title: this.$t('common.status'),
          key: 'status',
          width: 90,
          customRender: (_, record) => this.renderCheckStatus(record),
        },
        {
          title: this.$t('aice.llm_eval.gate.message'),
          dataIndex: 'message',
          key: 'message',
          ellipsis: true,
        },
      ]
    },
  },
  methods: {
    validateBaseline (rule, value, callback) {
      if (!value) {
        callback(new Error(this.$t('common.tips.select', [this.$t('aice.llm_eval.gate.baseline')])))
        return
      }
      if (value === this.candidate.id) {
        callback(new Error(this.$t('aice.llm_eval.gate.baseline_same')))
        return
      }
      callback()
    },
    validateBaselineBenchmark (rule, value, callback) {
      if (!this.form.include_perf) {
        callback()
        return
      }
      if (!value) {
        callback(new Error(this.$t('common.tips.select', [this.$t('aice.llm_eval.gate.baseline_benchmark')])))
        return
      }
      callback()
    },
    validateCandidateBenchmark (rule, value, callback) {
      if (!this.form.include_perf) {
        callback()
        return
      }
      if (!value) {
        callback(new Error(this.$t('common.tips.select', [this.$t('aice.llm_eval.gate.candidate_benchmark')])))
        return
      }
      callback()
    },
    formatCheckName (name) {
      const key = `aice.llm_eval.gate.check.${name}`
      return this.$te(key) ? this.$t(key) : name
    },
    checkStatus (record) {
      if (record.skipped) return CHECK_STATUS.skip
      return record.passed ? CHECK_STATUS.ok : CHECK_STATUS.fail
    },
    renderCheckStatus (record) {
      const status = this.checkStatus(record)
      const color = {
        [CHECK_STATUS.ok]: 'green',
        [CHECK_STATUS.fail]: 'red',
        [CHECK_STATUS.skip]: 'orange',
      }[status]
      const label = this.$t(`aice.llm_eval.gate.status.${status}`)
      return this.$createElement('a-tag', { props: { color } }, label)
    },
    buildPayload () {
      const payload = {
        baseline_eval_task_id: this.form.baseline_eval_task_id,
        mode: this.form.mode,
      }
      if (this.form.include_perf) {
        payload.baseline_benchmark_id = this.form.baseline_benchmark_id
        payload.candidate_benchmark_id = this.form.candidate_benchmark_id
      }
      return payload
    },
    unwrapResult (data) {
      if (!data || typeof data !== 'object') return null
      if (data.checks || data.passed !== undefined) return data
      if (data.llm_eval_task && typeof data.llm_eval_task === 'object') {
        const nested = data.llm_eval_task
        if (nested.checks || nested.passed !== undefined) return nested
      }
      return data
    },
    async handleConfirm () {
      await validateModelForm(this.$refs.form)
      this.loading = true
      try {
        const manager = new this.$Manager('llm_eval_tasks')
        const { data } = await manager.performAction({
          id: this.candidate.id,
          action: 'gate',
          data: this.buildPayload(),
        })
        this.result = this.unwrapResult(data)
        if (!this.result) {
          this.$message.error(this.$t('aice.llm_eval.gate.empty_result'))
        }
      } finally {
        this.loading = false
      }
    },
  },
}
</script>

<style scoped>
.gate-result {
  border-top: 1px solid #f0f0f0;
  padding-top: 12px;
}
</style>
