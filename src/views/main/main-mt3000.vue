<template>
  <div class="mt3000-container">
    <div class="page-header">
      <h2>曙光MT3000超算平台</h2>
    </div>

    <el-tabs v-model="activeTab" type="border-card" class="platform-tabs">
      <!-- 目前超算状态大页面 -->
      <el-tab-pane label="目前超算状态" name="status">
        <div class="tab-content">
          <h3>目前超算状态</h3>
          <el-card class="status-card">
            <div class="status-content">
              <p>这里是超算状态监控页面，显示MT3000平台的实时运行状态。</p>
              <el-row :gutter="20">
                <el-col :span="6">
                  <el-card shadow="hover">
                    <div class="stat-item">
                      <div class="stat-label">CPU使用率</div>
                      <div class="stat-value">75%</div>
                    </div>
                  </el-card>
                </el-col>
                <el-col :span="6">
                  <el-card shadow="hover">
                    <div class="stat-item">
                      <div class="stat-label">内存使用率</div>
                      <div class="stat-value">68%</div>
                    </div>
                  </el-card>
                </el-col>
                <el-col :span="6">
                  <el-card shadow="hover">
                    <div class="stat-item">
                      <div class="stat-label">网络带宽</div>
                      <div class="stat-value">45%</div>
                    </div>
                  </el-card>
                </el-col>
                <el-col :span="6">
                  <el-card shadow="hover">
                    <div class="stat-item">
                      <div class="stat-label">存储使用率</div>
                      <div class="stat-value">52%</div>
                    </div>
                  </el-card>
                </el-col>
              </el-row>
            </div>
          </el-card>
        </div>
      </el-tab-pane>

      <!-- 数据采集大页面 -->
      <el-tab-pane label="数据采集" name="collection">
        <div class="tab-content">
          <h3>数据采集</h3>

          <el-tabs v-model="collectionTab" type="card" class="nested-tabs">
            <el-tab-pane label="计算数据采集" name="compute">
              <div class="collection-content">
                <el-card>
                  <h4>计算数据采集</h4>
                  <p>这里显示计算数据采集的相关功能。</p>

                  <el-form :model="computeForm" label-width="150px">
                    <el-form-item label="采集类型">
                      <el-select v-model="computeForm.type" placeholder="请选择采集类型">
                        <el-option label="CPU计算数据" value="cpu"></el-option>
                        <el-option label="GPU计算数据" value="gpu"></el-option>
                      </el-select>
                    </el-form-item>

                    <el-form-item label="采集时间范围">
                      <el-date-picker
                        v-model="computeForm.dateRange"
                        type="datetimerange"
                        range-separator="至"
                        start-placeholder="开始时间"
                        end-placeholder="结束时间"
                      />
                    </el-form-item>

                    <el-form-item>
                      <el-button type="primary" @click="startCollection('compute')">开始采集</el-button>
                      <el-button @click="stopCollection('compute')">停止采集</el-button>
                    </el-form-item>
                  </el-form>
                </el-card>
              </div>
            </el-tab-pane>

            <el-tab-pane label="访存数据采集" name="memory">
              <div class="collection-content">
                <el-card>
                  <h4>访存数据采集</h4>
                  <p>这里显示访存数据采集的相关功能。</p>

                  <el-form :model="memoryForm" label-width="150px">
                    <el-form-item label="采集类型">
                      <el-select v-model="memoryForm.type" placeholder="请选择采集类型">
                        <el-option label="内存访问数据" value="access"></el-option>
                        <el-option label="缓存命中率" value="cache"></el-option>
                      </el-select>
                    </el-form-item>

                    <el-form-item label="采集时间范围">
                      <el-date-picker
                        v-model="memoryForm.dateRange"
                        type="datetimerange"
                        range-separator="至"
                        start-placeholder="开始时间"
                        end-placeholder="结束时间"
                      />
                    </el-form-item>

                    <el-form-item>
                      <el-button type="primary" @click="startCollection('memory')">开始采集</el-button>
                      <el-button @click="stopCollection('memory')">停止采集</el-button>
                    </el-form-item>
                  </el-form>
                </el-card>
              </div>
            </el-tab-pane>

            <el-tab-pane label="通信数据采集" name="communication">
              <div class="collection-content">
                <el-card>
                  <h4>通信数据采集</h4>
                  <p>这里显示通信数据采集的相关功能。</p>

                  <el-form :model="communicationForm" label-width="150px">
                    <el-form-item label="采集类型">
                      <el-select v-model="communicationForm.type" placeholder="请选择采集类型">
                        <el-option label="网络通信数据" value="network"></el-option>
                        <el-option label="进程间通信" value="ipc"></el-option>
                      </el-select>
                    </el-form-item>

                    <el-form-item label="采集时间范围">
                      <el-date-picker
                        v-model="communicationForm.dateRange"
                        type="datetimerange"
                        range-separator="至"
                        start-placeholder="开始时间"
                        end-placeholder="结束时间"
                      />
                    </el-form-item>

                    <el-form-item>
                      <el-button type="primary" @click="startCollection('communication')">开始采集</el-button>
                      <el-button @click="stopCollection('communication')">停止采集</el-button>
                    </el-form-item>
                  </el-form>
                </el-card>
              </div>
            </el-tab-pane>

            <!-- I/O数据采集：独立组件 -->
            <el-tab-pane label="I/O数据采集" name="io">
              <IoCollectionForm />
            </el-tab-pane>
          </el-tabs>
        </div>
      </el-tab-pane>

      <!-- 数据建模大页面 -->
      <el-tab-pane label="数据建模" name="modeling">
        <div class="tab-content">
          <h3>数据建模</h3>
          <el-card>
            <div class="modeling-content">
              <p>这里显示数据建模的相关功能。</p>

              <el-form :model="modelingForm" label-width="150px">
                <el-form-item label="模型类型">
                  <el-select v-model="modelingForm.modelType" placeholder="请选择模型类型">
                    <el-option label="性能预测模型" value="performance" />
                    <el-option label="资源使用模型" value="resource" />
                    <el-option label="负载均衡模型" value="loadbalance" />
                  </el-select>
                </el-form-item>

                <el-form-item label="训练数据">
                  <el-upload
                    class="upload-demo"
                    action="#"
                    :auto-upload="false"
                    :on-change="handleFileChange"
                    :file-list="modelingForm.fileList"
                  >
                    <el-button type="primary">选择文件</el-button>
                    <template #tip>
                      <div class="el-upload__tip">支持上传csv、txt等格式文件</div>
                    </template>
                  </el-upload>
                </el-form-item>

                <el-form-item>
                  <el-button type="primary" @click="startModeling">开始建模</el-button>
                  <el-button @click="resetModeling">重置</el-button>
                </el-form-item>
              </el-form>
            </div>
          </el-card>
        </div>
      </el-tab-pane>

      <!-- 数据调优大页面 -->
      <el-tab-pane label="数据调优" name="optimization">
        <div class="tab-content">
          <h3>数据调优</h3>
          <el-card>
            <div class="optimization-content">
              <p>这里显示数据调优的相关功能。</p>

              <el-form :model="optimizationForm" label-width="150px">
                <el-form-item label="调优目标">
                  <el-select v-model="optimizationForm.target" placeholder="请选择调优目标">
                    <el-option label="性能优化" value="performance" />
                    <el-option label="资源利用率优化" value="resource" />
                    <el-option label="能耗优化" value="energy" />
                  </el-select>
                </el-form-item>

                <el-form-item label="调优参数">
                  <el-input
                    v-model="optimizationForm.params"
                    type="textarea"
                    :rows="4"
                    placeholder="请输入调优参数，格式：key=value,每行一个"
                  />
                </el-form-item>

                <el-form-item>
                  <el-button type="primary" @click="startOptimization">开始调优</el-button>
                  <el-button @click="resetOptimization">重置</el-button>
                </el-form-item>
              </el-form>
            </div>
          </el-card>
        </div>
      </el-tab-pane>
    </el-tabs>
  </div>
</template>

<script setup>
import { ref, reactive, onMounted } from "vue";
import { useRoute } from "vue-router";
import { ElMessage } from "element-plus";

// 关键：引入你抽出来的 I/O 组件
import IoCollectionForm from "@/components/IO/IoCollectionForm.vue";

const route = useRoute();
const activeTab = ref("status");
const collectionTab = ref("compute");

const computeForm = reactive({
  type: "",
  dateRange: [],
});

const memoryForm = reactive({
  type: "",
  dateRange: [],
});

const communicationForm = reactive({
  type: "",
  dateRange: [],
});

const modelingForm = reactive({
  modelType: "",
  fileList: [],
});

const optimizationForm = reactive({
  target: "",
  params: "",
});

// 数据采集相关方法（I/O 由 IoCollectionForm 组件自己处理，这里只处理其它类型）
const startCollection = (type) => {
  ElMessage.success(`开始${type}数据采集`);
};

const stopCollection = (type) => {
  ElMessage.info(`停止${type}数据采集`);
};

// 建模相关
const handleFileChange = (file, fileList) => {
  modelingForm.fileList = fileList;
};

const startModeling = () => {
  ElMessage.success("开始数据建模");
};

const resetModeling = () => {
  modelingForm.modelType = "";
  modelingForm.fileList = [];
  ElMessage.info("已重置建模表单");
};

// 调优相关
const startOptimization = () => {
  ElMessage.success("开始数据调优");
};

const resetOptimization = () => {
  optimizationForm.target = "";
  optimizationForm.params = "";
  ElMessage.info("已重置调优表单");
};

onMounted(() => {
  const platform = route.query.platform;
  if (platform) console.log("当前平台:", platform);
});
</script>

<style scoped>
.mt3000-container {
  padding: 20px;
  background-color: #f0f2f5;
  min-height: calc(100vh - 70px);
}

.page-header {
  margin-bottom: 20px;
}

.page-header h2 {
  margin: 0;
  color: #003f88;
  font-size: 28px;
  font-weight: bold;
}

.platform-tabs {
  background-color: white;
  border-radius: 8px;
}

.tab-content {
  padding: 20px;
}

.tab-content h3 {
  margin-top: 0;
  margin-bottom: 20px;
  color: #003f88;
  font-size: 24px;
}

.status-card {
  margin-top: 20px;
}

.status-content {
  padding: 10px;
}

.stat-item {
  text-align: center;
  padding: 20px;
}

.stat-label {
  font-size: 14px;
  color: #666;
  margin-bottom: 10px;
}

.stat-value {
  font-size: 32px;
  font-weight: bold;
  color: #003f88;
}

.nested-tabs {
  margin-top: 20px;
}

.collection-content,
.modeling-content,
.optimization-content {
  padding: 20px;
}

.collection-content h4,
.modeling-content h4,
.optimization-content h4 {
  margin-top: 0;
  margin-bottom: 20px;
  color: #003f88;
}

.upload-demo {
  width: 100%;
}
</style>
