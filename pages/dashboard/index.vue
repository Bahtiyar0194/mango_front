<template>
  <div class="col-span-12">
    <div class="btn-wrap">
      <button class="btn btn-primary" @click="openAddModal()">
        <i class="pi pi-plus"></i>
        {{ $t("pages.documents.agreement.new") }}
      </button>
    </div>
  </div>

  <modal
    :show="addModalIsVisible"
    :onClose="() => closeModal()"
    :loaderOpacityFull="true"
    :className="modalClass"
    :showLoader="pendingModal"
    :closeOnClickSelf="false"
  >
    <template v-slot:header_content>
      <h4>{{ $t("pages.documents.agreement.create") }}</h4>
    </template>
    <template v-slot:body_content>
      <steps :currentStep="currentStep" :steps="newDocumentSteps">
        <form
          @submit.prevent="createDocumentSubmit"
          class="mt-2"
          ref="createFormRef"
        >
          <div
            v-for="(step, index) in newDocumentSteps"
            :key="index"
            :class="currentStep === index + 1 ? 'block' : 'hidden'"
          >
            <component
              v-if="step.component"
              :is="step.component"
              v-bind="step.props"
            ></component>
          </div>

          <div class="btn-wrap mt-4">
            <button
              v-if="currentStep > 1"
              class="btn btn-light"
              @click="backToStep(currentStep - 1)"
              type="button"
            >
              <i class="pi pi-arrow-left"></i>
              {{ $t("back") }}
            </button>

            <button class="btn btn-primary" type="submit">
              <template v-if="currentStep !== newDocumentSteps.length">
                <i class="pi pi-arrow-right"></i>
                {{ $t("continue") }}
              </template>
              <template v-else>
                <i class="pi pi-check"></i>
                {{ $t("save") }}
              </template>
            </button>
          </div>
        </form>
      </steps>
    </template>
  </modal>
</template>

<script setup>
import modal from "@/components/ui/modal.vue";
import steps from "@/components/ui/steps.vue";
import firstStep from "@/components/documents/create/firstStep.vue";
import { useRouter } from "nuxt/app";

const router = useRouter();
const { t } = useI18n();
const { $axiosPlugin } = useNuxtApp();
const errors = ref([]);
const addModalIsVisible = ref(false);
const pendingDocuments = ref(false);
const pendingModal = ref(false);
const modalClass = ref("modal-lg");
const createFormRef = ref(null);
const locations = ref([]);

useHead({
  title: t("pages.dashboard.title"),
  meta: [{ name: "description", content: "My amazing site." }],
});

definePageMeta({
  layout: "dashboard",
  middleware: ["sanctum:auth"],
});

const openAddModal = () => {
  addModalIsVisible.value = true;
  currentStep.value = 1;
  modalClass.value = newDocumentSteps[0].modalSize;
};

const closeModal = () => {
  addModalIsVisible.value = false;
  pendingModal.value = false;
};

const newDocumentSteps = [
  {
    title: t("pages.documents.party_1"),
    component: firstStep,
    props: {
      errors,
      locations,
    },
    modalSize: "modal-4xl",
  },
];

const currentStep = ref(1);

const backToStep = (step) => {
  currentStep.value = step;
  modalClass.value = newDocumentSteps[step - 1].modalSize;
};

const getCities = async () => {
  await $axiosPlugin
    .get("/locations/get")
    .then((res) => {
      locations.value = res.data;
    })
    .catch((err) => {
      if (err.response) {
        router.push({
          path: "/error",
          query: {
            status: err.response.status,
            message: err.response.data.message,
            url: err.request.responseURL,
          },
        });
      } else {
        router.push("/error");
      }
    });
};

const createDocumentSubmit = () => {
  const formData = new FormData(createFormRef.value);
  console.log(formData)
}

onMounted(() => {
  getCities();
});
</script>
